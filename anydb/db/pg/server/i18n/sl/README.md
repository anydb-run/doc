# anydb_pg_server

Stanjski stroj sej PostgreSQL 19 v anydb: prepoznavanje prijave, razvejanje protokolov SQL in replikacije, pet vrst časovnih omejitev ter umik neaktivnih povezav.

## Katero težavo rešuje

`pg/net` je odgovorna samo za prejem in oddajo bajtov ter TLS usklajevanje; pogon izpostavlja izključno SQL in replikacijske vmesnike; med njima manjka še plast protokolskega končnega avtomata. Ta crate to plast dopolni: razčleni `StartupMessage` v zahtevo za prijavo, prek organizacijskega usmerjanja izvede avtentikacijo SCRAM-SHA-256 in nadaljnja sporočila po sintaksi razporedi med `SqlSessionSpi` in `ReplHandlerSpi`.

Seja ves čas ostane na tistem jedru `hio`, ki je sprejelo povezavo. Med izvajanjem ni zaklepanja med jedri, atomskih števcev ali skupnega stanja sej; pri neaktivnih povezavah se ne ohranijo niti opravila niti časovniki.

## Arhitektura

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metapodatki organizacij, baz podatkov in vlog
      |
      +-- SqlSessionSpi      preproste poizvedbe, razširjene poizvedbe, izvrševanje in razveljavitev
      +-- ReplHandlerSpi     ukazi replication=database in tokovi CopyBoth
```

`Server<S, R, A>` uporablja tri generične SPI: `S` izvršuje SQL, `R` obdeluje replikacijo, `A` pa razčlenjuje metapodatke prijave in preverja kvote povezav. `SessionOpenSpi` po uspešni prepoznavanju ustvari primere `S` in `R`.

`Server::stat()` vrne `ServerStat` za to jedro, pri čemer `active()` označuje število registriranih sej, `idle()` pa število umaknjenih povezav; obe vrednosti sta števca `Cell`, zato jih lahko upravljavski del na istem reactorju neposredno prebere.

## Urejen izklop

Ko `stop` uspe, sprejemno opravilo izstopi, `Server::run` pa zaporedoma:

1. iz neaktivne tabele vzame vsako povezavo, ji pošlje `FATAL 57P01` (`terminating connection due to administrator command`), jo zapre in sprosti režo;
2. v `ServerCfg::shutdown_grace` (privzeto 30 s) počaka, da aktivne seje zaključijo opravilo;
3. po poteku časa za vse še registrirane seje pokliče `CancelRegistry::abort_all`, da izvrševalci opravijo razveljavitev;
4. seje med dvema sličicama med čakanjem poslušajo tudi žetone preklica, zato lahko izklop ali preklic prebudi branje in najprej sproži razveljavitev; še zablokirane seje nato prekliče ročaj opravila, da izklop ne čaka neskončno.

## Uporaba

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Vsako jedro se ustvari enkrat; CancelCfg je izbirna in se uporablja za CancelRequest med jedri.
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
  // listener veže klicatelj z omrežno konfiguracijo; glej examples in integracijske teste.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` spremeni `Disabled` v »brez potrdila, `SSLRequest` odgovori z `N`«, zavrnitev pri `Require` pa odloži do faze začetnega paketa, da se odjemalcu lahko vrne `28000` namesto neposrednega prekinjanja povezave.

## Zagon in prijava

`StartupMessage` podpira `user`, `database`, `options`, `org` in `replication=database`.

Glavna različica mora biti 3; če je podrazličica višja od 3.2, se vrne na 3.2 in najprej pošlje `NegotiateProtocolVersion`. Neznani začetni parametri, ki se začnejo z `_pq_.`, se prav tako sporočijo prek tega sporočila, odjemalec pa na tej podlagi ugotovi, katere razširitve protokola niso bile sprejete.

Vir organizacije se razreši po prednostnosti:

1. TLS SNI `<org>.domain`;
2. `options -c org=...` ali `-c anydb.org=...`;
3. Sestavljeno ime vloge `<role>@<org>`;
4. Privzeta organizacija za konfiguracijo ene organizacije ali vgrajene razporeditve.

`EngineAuthSpi` po ključu `(org_id, name)` vrne za organizacijo izolirane vloge, baze podatkov in zgornje meje čakanja; nato preveri `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)`, pri presegu pa vrne `53300`.

Avtentikacija vedno uporablja SCRAM-SHA-256; verifikator izvira iz `OrgRole.credential` vloge. Če je `rolvaliduntil` vloge (`OrgRole.valid_until_us`) poteklo, je zavračanje prav tako s `28P01`; na podlagi tega odjemalci ne morejo razlikovati napačnega gesla od poteklih poverilnic. Ob uspehu se po vrstnem redu PG 19 pošlje `server_version=19.0`, `server_version_num=190000`, kodiranje, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` in `is_superuser`, nato `BackendKeyData` ter prvo `ReadyForQuery`.

`SessionIdentity` se ob prepoznavanju zapiše enkrat, `Rc<SessionIdentity>` pa se deli med aktivno in umaknjeno sejo; ime baze podatkov v njem je navadno ime in se ujema s `pg_database.datname` v katalogu.

## Protokol poizvedb

Preproste poizvedbe se razdelijo po navpičnicah na najvišji ravni; za razdeljevanje se uporablja leksikalni analizator `anydb_parser`, zato navpičnice v narekovajih, dolarjevih sklicih, komentarjih in escapiranih nizih niso napačno razdeljene. Ob napaki se preostale stavke izpustijo.

Razširjena poizvedba podpira `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` in `Sync`. Ob napaki se sporočila ignorirajo do `Sync`; če `Execute` doseže `max_row`, se vrne `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` zunaj transakcijskega bloka vrne `25001`, znotraj transakcije pa se posreduje izvrševalcu za povezovanje s posnetkom celotnega klasterja.

## Razvejanje replikacije

Povezava `replication=database` se v celoti ne preda replikacijskemu sloju. Vsak fragment preproste poizvedbe se najprej preveri, ali je replikacijski ukaz: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` itd. gredo v `ReplHandlerSpi`, ostalo ostane SQL. Ista povezava lahko zaporedoma izvede `BEGIN`, `COPY ... TO STDOUT` in `START_REPLICATION`, kar ustreza `CreateSubscription` in tablesync v PG 19.

Tok, ki ga vrne `START_REPLICATION`, se kodira kot `CopyBothResponse`, `CopyData`, `CopyDone` in `CommandComplete`, hkrati pa bere `StandbyStatusUpdate`, ki ga pošilja naročniška stran.

## Časovna omejitev

Vseh pet GUC-ov izračuna `EffectiveTimeout::resolve(session, org, database, role)`; vsaka plast vzame najmanjšo vrednost, ki ni nič. `0` pomeni le, da ta plast ni nastavljena, ne more pa izklopiti zgornje meje višje plasti; globalnega trdega pragu v času izvajanja ni.

| GUC | SQLSTATE | Raven |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, meri se le med dejanskim čakanjem na zaklep; ob hkratnem poteku s statement ima prednost |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Časovna omejitev, preklic in prekinitev najprej sprožijo `AbortToken`, nato pa pokličejo `abort_and_rollback()` za sprostitev pesimističnih zaklepov in nepotrjenih transakcij.

Zgornje meje za organizacijo, bazo podatkov in vlogo se ob prijavi zapišejo v nespremenljivo `SessionIdentity`; po vsakem `SET` se znova rešujejo glede na te meje. Avtentificirana povezava, da zazna poznejše znižanje metapodatkovnih zgornjih mej, mora znova prijati.

Seja izpostavlja tudi `anydb.on_conflict_defer_autoid` (privzeto `on`), na kar neposredno odgovarjajo `SET`, `SHOW`, `RESET`.

## Nedejavna povezava

Seja se dehidrira, ko je v stanju `ReadyForQuery('I')` in sta bralni ter pisalni medpomnilnik prazna:

- socket se skupaj s kompaktnim `PgIdleSession` odloži v `anydb_net::IdleConnPool`; ta struktura ima zgornjo mejo 112 bajtov, avtentikacijski podatki se delijo z `Rc<SessionIdentity>` in identiteta se ne kopira;
- Parkirana povezava ne ohrani opravil izvajalnika, časovnikov ali aktivnih registracij preklica; v `IdleCancel` ohrani le vir prekinitve in ključ fiksne dolžine;
- `GucDelta` in `PrepTable` se po potrebi hranita v `Box`; ob globokem mirovanju se serializirata v `DehydratedOverlay` in ob obnovitvi znova dekodirata;
- Enkrat na sekundo grobi pregled izvaja `idle_session_timeout`; ob zadetku se povezava znova prevzame in pošlje `FATAL 57P05`;
- Ko je povezava znova berljiva, se prevzame iz nabora nedejavnih, znova odpre izvajalnik, obnovi GUC in imenovane pripravljene stavke ter nato nadaljuje obdelavo sporočil. Pot prevzema in zapiranja uporablja poslušalčev `StreamCfg` in se ne vrača na privzeto konfiguracijo.

Lokalni socket nima poti za parkiranje, zato se `ServerCfg.idle_park` zanj samodejno izklopi in seja ostane dejavna.

## Preklic

Za aktivne povezave se v `CancelRegistry` shrani MAC s fiksno dolžino ključa. Protokol 3.0 uporablja 4-bajtni ključ, protokol 3.2 pa izpeljani 16-bajtni ključ; preverjanje poteka v konstantnem času.

Neaktivne povezave ne ohranjajo elementa `CancelRegistry`, temveč le parkirni element z virom preklica in ključem s fiksno dolžino: ko prispe `CancelRequest`, se ključ znova izpelje in primerja glede na `pid`, `conn_epoch` ter različico protokola. Preklic se prek `CancelHub` dostavi jedru, ki mu pripada povezava, ter prebudi čakajoče poizvedbe; parkirana povezava ob naslednjem pregledu prejme `57014` in se zapre.

## Varnost prenosa

- `Disabled`: brez potrdila, `SSLRequest` vrne `N`, sprejema nešifrirano besedilo.
- `Allow`: isti poslušalec hkrati sprejema nešifrirano besedilo in TLS, podpira začetek s `0x16` pri neposrednem TLS-ju v PG 17 ter razbremenitev TLS v jedru.
- `Require`: zagon v ravnem besedilu vrne `28000`; `require_tls` organizacije prav tako vrne `28000`.

SNI preda prenosni integrator ob klicu `serve_conn`. Trenutni poslušalnik v `pg/net` SNI ne izpostavlja; produkcijski vstopni točki uporabljata privzeto organizacijo ali `options`/sestavljeno ime vloge za usmerjanje; testi neposredno preda SNI in prekrivajo prednostnost.

## Testiranje

Integracijski testi uporabljajo resnične povezave TCP in TLS prek povratne zanke ter implementirajo simulirane izvajalnike za tri vmesnike SPI:

- zagon, izbruhi parametrov, `user@org`, `options`, SNI, SCRAM in `28P01`;
- Ustavitev večstavkovnega izvajanja ob napaki, vsa polja `ErrorResponse`, stanje `'E'` razširjene poizvedbe in obnovitev s `Sync`, `PortalSuspended`;
- `replication=database` z mešanjem ukazov SQL in replikacijskih ukazov v isti povezavi;
- pet časovnih iztekov, zgornje meje organizacije in obhod ničelne vrednosti, zapiranje s FATAL;
- `CancelRequest`: aktivna in parkirana pot, napačen ključ, različici 3.0 in 3.2;
- `IdleTcpSet`: parkiranje/prevzem, obnovitev nastavitev GUC in pripravljenih stavkov, serializacija strani pri globokem mirovanju;
- Nadgradnja TLS, neposredni TLS in `Disabled`, ki odgovori z N.

Zagon:

```text
cargo nextest run -p anydb_pg_server
```
