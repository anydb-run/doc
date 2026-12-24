# anydb_pg_server

Stroj stavov relácií PostgreSQL 19 v anydb: overenie prihlásenia, rozlíšenie protokolov SQL a replikácie, päť typov časových limitov a pozastavenie nečinných pripojení.

## Aký problém rieši

`pg/net` zodpovedá iba za odosielanie a prijímanie bajtov a TLS handshake, engine vystavuje iba rozhrania SQL a replikácie – medzi nimi stále chýba vrstva protokolového stavového automatu. Tento crate túto vrstvu dopĺňa: analyzuje `StartupMessage` na prihlasovaciu požiadavku, cez organizačné smerovanie dokončí overenie SCRAM-SHA-256 a ďalšie správy podľa syntaxe rozdeľuje do `SqlSessionSpi` alebo `ReplHandlerSpi`.

Relácia počas celej doby zostáva na tom istom jadre `hio`, ktoré prijalo pripojenie. Počas prevádzky nedochádza k zamykaniu medzi jadrami, atomickým operáciám ani zdieľaniu stavu relácie; nečinné pripojenia si neuchovávajú ani úlohy či časovače.

## Architektúra

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadáta organizácií, databáz a rolí
      |
      +-- SqlSessionSpi      jednoduché dotazy, rozšírené dotazy, vykonávanie a odvolanie transakcií
      +-- ReplHandlerSpi     príkazy replication=database a prúdy CopyBoth
```

`Server<S, R, A>` používa tri generické SPI: `S` vykonáva SQL, `R` spracúva replikáciu a `A` analyzuje metadáta prihlásenia a overuje kvóty pripojení. `SessionOpenSpi` navyše po úspešnom overení vytvorí inštancie `S` a `R`.

`Server::stat()` vracia `ServerStat` pre dané jadro, pričom `active()` udáva počet registrovaných relácií a `idle()` počet pozastavených pripojení; obe hodnoty sú počítadlá typu `Cell`, ktoré môže správcovský kód na tom istom reactori priamo čítať.

## Odstavenie bez prerušenia

Po aktivácii `stop` sa úloha na prijímanie ukončí a `Server::run` postupne:

1. vezme každé pripojenie z tabuľky nečinných, odošle `FATAL 57P01` (`terminating connection due to administrator command`), zatvorí ho a uvoľní slot;
2. počas `ServerCfg::shutdown_grace` (predvolene 30 sekúnd) čaká, kým aktívne relácie dokončia svoju činnosť;
3. po vypršaní času zavolá `CancelRegistry::abort_all` na stále registrované relácie, aby vykonávače odvolali transakcie;
4. relácie počas čakania medzi dvoma snímkami zároveň počúvajú tokeny zrušenia, takže odstavenie alebo zrušenie dokáže prebudiť čakanie na čítanie a najprv vykonať odvolanie transakcie; stále zablokované relácie sa následne zrušia pomocou handlera úloh, aby odstavenie nečakalo donekonečna.

## Použitie

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Konštruuje sa raz na každé jadro; CancelCfg je voliteľný a slúži na CancelRequest medzi jadrami.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_org: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // listener konfiguruje a viaže volajúci pomocou net; pozri príklady a integračné testy.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` mení `Disabled` na „žiadny certifikát, `SSLRequest` odpovie `N`" a odďaľuje zamietnutie pri `Require` až na fázu štartovacieho balíka, takže klientovi možno vrátiť `28000` namiesto okamžitého odpojenia.

## Spustenie a prihlásenie

`StartupMessage` podporuje `user`, `database`, `options`, `org` a `replication=database`.

Hlavná verzia musí byť 3; ak je vedľajšia verzia vyššia než 3.2, prejde sa na 3.2 a najprv sa odošle `NegotiateProtocolVersion`. Neznáme štartovacie parametre začínajúce `_pq_.` sa rovnako oznamujú touto správou, takže klient podľa nich určí, ktoré rozšírenia protokolu neboli prijaté.

Zdroj organizácie sa rieši podľa priorít:

1. TLS SNI `<org>.domain`;
2. `options -c org=...` alebo `-c anydb.org=...`;
3. kompozitné meno roly `<role>@<org>`;
4. výchozia organizácia pri nasadení s jednou organizáciou alebo vstavanom režime.

`EngineAuthSpi` podľa `(org_id, name)` vráta organizáciou izolované roly, databázy a horné hranice časových limitov; následne overí `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` a pri prekročení vráta `53300`.

Overenie vždy používa SCRAM-SHA-256; overovací token pochádza z `OrgRole.credential` príslušnej roly. Ak `rolvaliduntil` roly (`OrgRole.valid_until_us`) už prekročilo platnosť, pripojenie sa rovnako odmietne s kódom `28P01` – klient nedokáže podľa toho rozlíšiť chybné heslo od vypršania poverení. Po úspechu sa v poradí PG 19 odošlú `server_version=19.0`, `server_version_num=190000`, kódovanie, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` a `is_superuser`, po čom nasledujú `BackendKeyData` a prvý `ReadyForQuery`.

`SessionIdentity` sa počas overenia zapíše jednorazovo a medzi aktívnymi a pozastavenými reláciami sa zdieľa ako `Rc<SessionIdentity>`; názov databázy v ňom je prostý názov, zhodný s `pg_database.datname` v adresári.

## Protokol dotazov

Jednoduché dotazy sa rozdeľujú podľa bodkočiarky na najvyššej úrovni pomocou lexikára `anydb_parser`, takže bodkočiarky v úvodzovkách, dolárkových referenciách, komentároch a eskapovaných reťazciach nevedú k nesprávnemu rozdeleniu. Ak sa jedna inštrukcia skončí chybou, ďalšie sa už nevykonajú.

Rozšírené dotazy podporujú `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` a `Sync`. Po chybe sa správy ignorujú až do `Sync`; ak `Execute` dosiahne `max_row`, vráti sa `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` mimo bloku transakcie vráti `25001`, zatiaľ čo vnútri transakcie sa odovzdá vykonávaču na prepojenie so snímkom celého klastra.

## Rozlíšenie replikácie

Pripojenie s `replication=database` sa celé nepredáva vrstve replikácie. Každý jednoduchý fragment dopytu sa najprv preskúma, či ide o replikačný príkaz: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` a pod. prechádzajú do `ReplHandlerSpi`, ostatné zostávajú SQL. Na rovnakom pripojení možno po sebe vykonať `BEGIN`, `COPY ... TO STDOUT` a `START_REPLICATION`, čo zabezpečuje kompatibilitu s `CreateSubscription` a tablesync v PG 19.

Vrátený tok z `START_REPLICATION` sa kóduje cez `CopyBothResponse`, `CopyData`, `CopyDone` a `CommandComplete`, pričom sa súčasne čítajú `StandbyStatusUpdate` od odberateľskej strany.

## Časový limit

Všetkých päť GUC sa vypočítava cez `EffectiveTimeout::resolve(session, org, database, role)`, na každej úrovni sa berie najmenšia nenulová hodnota. `0` znamená iba, že daná úroveň nie je nastavená, a nemôže vypnúť hornú hranicu vyššej úrovne; globálna pevná horná hranica počas prevádzky neexistuje.

| GUC | SQLSTATE | Úroveň |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, meria sa iba počas skutočného čakania na zámok; ak vyprší súčasne so statementom, má prednosť |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Časový limit, zrušenie aj odpojenie najprv spustia `AbortToken`, potom zavolajú `abort_and_rollback()` na uvoľnenie pesimistických zámkov a neodovzdaných transakcií.

Horné hranice organizácie, databázy a roly sa pri prihlásení zapíšu do nemenného `SessionIdentity`; po každom `SET` sa na základe týchto hraníc nanovo vypočítajú. Ak má už overené pripojenie zaregistrovať následné zníženie horných hraníc v metadátach, musí sa znova prihlásiť.

Relácia zároveň ponúka `anydb.on_conflict_defer_autoid` (predvolene `on`), na ktorý priamo odpovedajú `SET`, `SHOW` a `RESET`.

## Nečinné pripojenia

Relácia sa dehydratuje, keď je v stave `ReadyForQuery('I')` a čítacia i zápisová vyrovnávacia pamäť sú prázdne:

- socket spolu s kompaktným `PgIdleSession` sa uložia do `anydb_net::IdleConnPool`; maximálna veľkosť tejto štruktúry je 112 bajtov, autentikačné údaje sa zdieľajú cez `Rc<SessionIdentity>` bez kopírovania identity;
- Uložené pripojenie si neuchováva úlohy executora, časovače ani aktivné odhlásenia zrušenia; v `IdleCancel` sa udržiava iba zdroj zrušenia a kľúč pevnej dĺžky;
- `GucDelta` a `PrepTable` sa podľa potreby držia cez `Box`; pri hlbokom spánku sa serializujú do `DehydratedOverlay` a pri obnovení sa dekodujú;
- Raz za sekundu sa vykoná hrubé prechádzanie a spustí `idle_session_timeout`; po zhode sa pripojenie znova vezme a odošle sa `FATAL 57P05`;
- Keď je pripojenie opäť čitateľné, vezme sa zo siete nečinných, znovu sa otvorí executor, obnovia sa GUC a menované pripravené príkazy a pokračuje sa v spracovaní správ. Cesta získavania aj zatvárania nasleduje `StreamCfg` počúvača a už sa nevracia k predvolenej konfigurácii.

Lokálne sokety nemajú cestu uloženia, preto sa `ServerCfg.idle_park` pre ne automaticky vypne a relácia zostane aktívna.

## Zrušenie

Aktívne pripojenie si v `CancelRegistry` ukladá MAC kľúča pevnej dĺžky. Protokol 3.0 používa 4-bajtový kľúč, protokol 3.2 odvodený 16-bajtový kľúč; overovanie prebieha v konštantnom čase.

Nečinné pripojenia si neuchovávajú položku v `CancelRegistry`, iba jednu uloženú položku so zdrojom zrušenia a kľúčom pevnej dĺžky: po prijatí `CancelRequest` sa kľúč znova odvodia podľa `pid`, `conn_epoch` a verzie protokolu a porovnajú. Zrušenie sa cez `CancelHub` doručí do jadra, ktorému pripojenie patrí, a prebudí čakajúci príkaz; uložené pripojenie pri ďalšom prechádzaní dostane `57014` a zavrie sa.

## Bezpečnosť prenosu

- `Disabled`: žiadny certifikát, `SSLRequest` odpovie `N`, prijíma sa nešifrovaný text.
- `Allow`: rovnaký počúvač prijíma nešifrovaný text aj TLS, podporuje začiatok `0x16` pri priamom TLS v PG 17 aj odľahčenie TLS v jadre.
- `Require`: spustenie v nešifrovanom režime vráta `28000`; `require_tls` organizácie rovnako vráta `28000`.

SNI odovzdáva integračná vrstva prenosu počas `serve_conn`. Súčasný listener `pg/net` SNI neexponuje; produkčné vstupné body smerujú cez výchoziu organizáciu alebo `options`/kompozitné meno roly; pri testovaní sa SNI odovzdáva priamo, čím sa prekoná predchádzajúca priorita.

## Testovanie

Integračné testy používajú skutočné loopback TCP a TLS pripojenia a implementujú simulované spúšťadlá pre tri SPI:

- spustenie, nárazové parametre, `user@org`, `options`, SNI, SCRAM a `28P01`;
- zastavenie viacerých príkazov pri chybe, kompletné polia `ErrorResponse`, stav rozšíreného dopytu `'E'` a obnovenie cez `Sync`, `PortalSuspended`;
- miešanie SQL a replikačných príkazov na rovnakom pripojení s `replication=database`;
- päť časových limitov, horné hranice organizácie a obídenie nulových hodnôt, ukončenie s FATAL;
- obe cesty `CancelRequest` (aktívna a uložená), nesprávny kľúč, 3.0 a 3.2;
- uloženie/získavanie v `IdleTcpSet`, obnovenie GUC a pripravených príkazov, serializácia stránky hlbokého spánku;
- prechod na TLS, priame TLS a odpoveď `N` pri `Disabled`.

Spustenie:

```text
cargo nextest run -p anydb_pg_server
```
