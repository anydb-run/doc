# anydb_pg_server

Stavový automat relací PostgreSQL 19 v anydb: ověření a přihlášení, rozdělení protokolů SQL a replikace, pět typů časových limitů a pozastavení nečinných spojení.

## Co tento problém řeší

`pg/net` se stará pouze o příjem a odesílání bajtů i o TLS handshake; engine zpřístupňuje jen rozhraní pro SQL a replikaci, přičemž mezi oběma vrstvami stále chybí vrstva protokolového stavového automatu. Tento crate tuto vrstvu doplňuje: `StartupMessage` rozbalí na přihlašovací požadavek, přes organizaci a směrování dokončí ověření SCRAM-SHA-256 a následné zprávy podle syntaxe pošle do `SqlSessionSpi` nebo `ReplHandlerSpi`.

Relace po celou dobu zůstává na jádře `hio`, které spojení přijalo. Během provozu nedochází k zamykání mezi jádry, atomickým operacím ani sdílení stavu relace; u nečinných spojení se nezachovávají ani úlohy či časovače.

## Architektura

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadata organizací, databází a rolí
      |
      +-- SqlSessionSpi      jednoduché dotazy, rozšířené dotazy, provádění a odvolání transakce
      +-- ReplHandlerSpi     příkazy replication=database a proudy CopyBoth
```

`Server<S, R, A>` pracuje se třemi obecnými SPI: `S` provádí SQL, `R` zpracovává replikaci a `A` rozkládá přihlašovací metadata a ověřuje limity spojení. `SessionOpenSpi` navíc po úspěšném ověření vytváří instance `S` a `R`.

`Server::stat()` vrací `ServerStat` pro dané jádro, přičemž `active()` udává počet registrovaných relací a `idle()` počet pozastavených spojení; obě hodnoty jsou počítadla typu `Cell`, která může přímo číst správcovský modul na stejném reactoru.

## Slušné vypnutí

Po zásahu `stop` přijímací úloha ukončí práci a `Server::run` postupuje následovně:

1. vyjme každé spojení z tabulky nečinných spojení, odešle `FATAL 57P01` (`terminating connection due to administrator command`), poté spojení zavře a uvolní slot;
2. čeká po dobu `ServerCfg::shutdown_grace` (ve výchozím nastavení 30 sekund), až aktivní relace dokončí svou práci;
3. po vypršení časového limitu zavolá `CancelRegistry::abort_all` na všech stále registrovaných relacích, aby prováděcí mechanismus transakce odvolal;
4. relace při čekání mezi dvěma snímky rovněž naslouchají tokenu zrušení, takže vypnutí nebo zrušení dokáže probudit čtení a nechat jej nejprve provést odvolání; relace, které zůstanou zablokované, pak zruší obsluha úloh, aby vypnutí nečekalo donekonečna.

## Použití

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Konstruuje se jednou na každém jádře; CancelCfg je volitelný a slouží pro CancelRequest mezi jádry.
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
  // listener musí volající nakonfigurovat a navázat pomocí net; viz příklady a integrační testy.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` mění `Disabled` na „žádný certifikát, odpověď `N` na `SSLRequest`"; odmítnutí u `Require` odkládá až na fázi startovací zprávy, takže klientovi lze odeslat `28000` místo okamžitého přerušení spojení.

## Spuštění a přihlášení

`StartupMessage` podporuje `user`, `database`, `options`, `org` a `replication=database`.

Hlavní verze musí být 3; je-li vedlejší verze vyšší než 3.2, použije se 3.2 a nejprve se odešle `NegotiateProtocolVersion`. Neznámé startovací parametry začínající na `_pq_.` se rovněž oznamují prostřednictvím této zprávy, takže klient podle nich zjistí, která rozšíření protokolu nebyla přijata.

Zdroj organizace se rozkládá podle priority:

1. `<org>.domain` z TLS SNI;
2. `options -c org=...` nebo `-c anydb.org=...`;
3. kompozitní název role `<role>@<org>`;
4. výchozí organizace pro jednookorganizační nebo vestavěné nasazení.

`EngineAuthSpi` vrací podle `(org_id, name)` role, databáze i horní meze časových limitů izolované danou organizací; následně ověří `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` a při překročení vrátí `53300`.

Ověření se vždy provádí pomocí SCRAM-SHA-256; ověřovací podklad pochází z `OrgRole.credential` dané role. Pokud `rolvaliduntil` role (`OrgRole.valid_until_us`) již vypršel, odmítne se rovněž s kódem `28P01` – klient na tomto základě nedokáže rozlišit chybné heslo od vypršení platnosti přihlašovacích údajů. Po úspěchu se v pořadí dle PG 19 odešlou `server_version=19.0`, `server_version_num=190000`, kódování, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` a `is_superuser`, poté `BackendKeyData` a první `ReadyForQuery`.

`SessionIdentity` se zapisuje jednorázově během ověření a mezi aktivními a pozastavenými relacemi se sdílí jako `Rc<SessionIdentity>`; název databáze v něm je prostý název, shodující se s `pg_database.datname` v adresáři.

## Protokol dotazů

Jednoduché dotazy se rozdělují podle středníků na nejvyšší úrovni pomocí lexikáru `anydb_parser`, takže středníky uvnitř řetězců v uvozovkách, dolarových odkazů, komentářů a escape řetězců nezpůsobí chybné rozdělení. Chyba v jednom příkazu zastaví zpracování všech následujících příkazů.

Rozšířené dotazy podporují `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` a `Sync`. Po chybě se zprávy ignorují až do `Sync`; pokud `Execute` dosáhne `max_row`, vrátí se `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` mimo blokovou transakci vrátí `25001`, uvnitř transakce však předá požadavek prováděcímu mechanismu, aby propojil snímek s celým clusterem.

## Rozdělení replikace

Připojení s `replication=database` se neodevzdává celé replikační vrstvě. U každého jednoduchého dotazového fragmentu se nejprve určí, zda jde o replikační příkaz: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` a podobné se předávají do `ReplHandlerSpi`, zbývající zůstávají SQL. Stejné připojení může po sobě spouštět `BEGIN`, `COPY ... TO STDOUT` a `START_REPLICATION`, čímž se podporuje `CreateSubscription` a tablesync v PG 19.

Stream vrácený příkazem `START_REPLICATION` je kódován pomocí `CopyBothResponse`, `CopyData`, `CopyDone` a `CommandComplete` a zároveň se čtou `StandbyStatusUpdate` odesílané odběratelem.

## Časový limit

Všech pět GUC se vypočítává metodou `EffectiveTimeout::resolve(session, org, database, role)`; na každé úrovni se bere nejmenší nenulová hodnota. `0` znamená pouze, že daná úroveň není nastavena, a nemůže vypnout horní mez vyšší úrovně; žádný globální pevný strop běhového času neexistuje.

| GUC | SQLSTATE | Úroveň |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, časuje se pouze během skutečného čekání na zámek; při shodném vypršení s příkazem má přednost |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Vypršení časového limitu, zrušení i přerušení nejprve spustí `AbortToken` a poté zavolá `abort_and_rollback()`, které uvolní pesimistické zámky a nepotvrzené transakce.

Horní meze organizace, databáze i role se při přihlášení zapíší do neměnného `SessionIdentity`; po každém `SET` se podle těchto mezí znovu vypočítají. Ověřené spojení může pokleslé meze v metadatech zachytit až po opětovném přihlášení.

Relace také vystavuje `anydb.on_conflict_defer_autoid` (výchozí `on`), na který přímo odpovídají `SET`, `SHOW` a `RESET`.

## Nečinná připojení

Relace se dehydratuje ve stavu `ReadyForQuery('I')`, když jsou čtecí i zapisovací vyrovnávací paměti prázdné:

- Socket spolu s kompaktním `PgIdleSession` se ukládá do `anydb_net::IdleConnPool`; max. velikost této struktury je 112 bajtů, ověřovací informace se sdílejí přes `Rc<SessionIdentity>`, identita se nekopíruje;
- Uložené připojení si neuchovává úlohy exekutoru, časovače ani registr aktivních zrušení; v `IdleCancel` zůstává pouze zdroj zrušení a klíč pevné délky;
- `GucDelta` a `PrepTable` se podle potřeby drží v `Box`; při hlubokém spánku se serializují do `DehydratedOverlay` a při obnovení se znovu dekódují;
- Jednou za sekundu se provádí hrubý průchod a spustí `idle_session_timeout`; po zásahu se připojení znovu získá a odešle `FATAL 57P05`;
- Připojení se ze souboru nečinných relací znovu získá, když je opět čitelné; znovu se otevře exekutor, obnoví se GUC a pojmenované připravené příkazy a poté se pokračuje v zpracování zpráv. Cesty získání i uzavření nadále používají `StreamCfg` z posluchače a nevracejí se k výchozí konfiguraci.

Lokální socket nemá cestu ukládání, takže `ServerCfg.idle_park` se u něj automaticky vypne a relace zůstane aktivní.

## Zrušení

Aktivní připojení uchovává v `CancelRegistry` MAC klíče pevné délky. Protokol 3.0 používá 4bajtový klíč, protokol 3.2 odvozený 16bajtový klíč; všechna ověření probíhají s konstantní dobou.

Nečinná připojení si položku v `CancelRegistry` neuchovávají, pouze zůstává uložená položka se zdrojem zrušení a klíčem pevné délky: po příchodu `CancelRequest` se klíč znovu odvodí podle `pid`, `conn_epoch` a verze protokolu a porovná. Zrušení se přes `CancelHub` doručí jádru, kterému připojení patří, a probudí čekající příkaz; uložené připojení při příštím průchodu obdrží `57014` a uzavře se.

## Bezpečnost přenosu

- `Disabled`: žádné certifikáty, `SSLRequest` odpoví `N`, přijímá nešifrovaná data.
- `Allow`: stejný posluchač přijímá nešifrovaná i TLS spojení a podporuje počátek `0x16` pro přímé TLS v PG 17 i offload TLS v jádru.
- `Require`: spuštění v nešifrovaném režimu vrátí `28000`; `require_tls` organizace rovněž vrátí `28000`.

SNI předává integrační vrstva přenosu při volání `serve_conn`. Současný listener v `pg/net` SNI nezpřístupňuje; produkční vstup používá buď výchozí organizaci, nebo `options`/kompozitní název role pro dokončení směrování; testy SNI předávají přímo a přepíší tím prioritu.

## Testy

Integrační testy používají skutečná TCP i TLS spojení přes loopback a implementují simulované exekutory pro tři SPI:

- spuštění, nárazové parametry, `user@org`, `options`, SNI, SCRAM a `28P01`;
- zastavení při chybě u více příkazů, kompletní pole `ErrorResponse`, stav rozšířeného dotazu `'E'` a obnovení přes `Sync`, `PortalSuspended`;
- mix SQL a replikačních příkazů na stejném připojení s `replication=database`;
- pět časových limitů, horní meze organizace a obejití nulové hodnoty, uzavření s FATAL;
- aktivní i uložená cesta pro `CancelRequest`, chybné klíče, 3.0 a 3.2;
- ukládání i získávání v `IdleTcpSet`, obnovení GUC a připravených příkazů, serializace stránky hlubokého spánku;
- upgrade na TLS, přímé TLS a odpověď `N` pro `Disabled`.

Spuštění:

```text
cargo nextest run -p anydb_pg_server
```
