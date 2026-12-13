# anydb_pg_server

Stanjski stroj sej PostgreSQL 19 v anydb: prepoznavanje prijave, razvejanje protokolov SQL in replikacije, pet vrst časovnih omejitev ter umik neaktivnih povezav.

## Katero težavo rešuje

`pg/net` skrbi le za prejem in oddajo bajtov ter rokovanje TLS; pogon izpostavlja zgolj vmesnika za SQL in replikacijo, med njima pa še manjka plast stanjskega stroja protokola. Ta crate to plast dopolni: `StartupMessage` razčleni v zahtevo za prijavo, prek usmerjanja najemnika izvede prepoznavanje SCRAM-SHA-256, nato pa nadaljnja sporočila po sintaksi razporedi `SqlSessionSpi` ali `ReplHandlerSpi`.

Seja ves čas ostane na tistem jedru `hio`, ki je sprejelo povezavo. Med izvajanjem ni zaklepanja med jedri, atomskih števcev ali skupnega stanja sej; pri neaktivnih povezavah se ne ohranijo niti opravila niti časovniki.

## Arhitektura

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metapodatki o najemnikih, bazah podatkov in vlogah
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
    default_tenant: Some("acme".into()),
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

`StartupMessage` podpira `user`, `database`, `options`, `tenant` in `replication=database`.

Glavna različica mora biti 3; če je podrazličica višja od 3.2, se vrne na 3.2 in najprej pošlje `NegotiateProtocolVersion`. Neznani začetni parametri, ki se začnejo z `_pq_.`, se prav tako sporočijo prek tega sporočila, odjemalec pa na tej podlagi ugotovi, katere razširitve protokola niso bile sprejete.

Vir najemnika se razčleni po naslednjem vrstnem redu prednostnosti:

1. `<tenant>.domain` iz TLS SNI;
2. `options -c tenant=...` ali `-c anydb.tenant=...`;
3. zloženo ime vloge `<role>@<tenant>`;
4. privzeti najemnik za konfiguracijo z enim najemnikom ali vgrajeno namestitev.

`EngineAuthSpi` po `(tenant_id, name)` vrne vlogo, bazo podatkov in zgornje meje časovnih omejitev, izolirane za najemnika; nato preveri `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` in ob prekoračitvi vrne `53300`.

Prepoznavanje vedno uporablja SCRAM-SHA-256, preverjanje pa temelji na `TenantRole.credential` vloge. Če je `rolvaliduntil` vloge (`TenantRole.valid_until_us`) že potekel, se prijava prav tako zavrne z `28P01`; odjemalec ne more razlikovati med napačnim geslom in potekom veljavnosti poverilnic. Po uspehu se v zaporedju PG 19 pošljejo `server_version=19.0`, `server_version_num=190000`, kodiranje, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` in `is_superuser`, nato pa `BackendKeyData` in prvi `ReadyForQuery`.

`SessionIdentity` se ob prepoznavanju zapiše enkrat, `Rc<SessionIdentity>` pa se deli med aktivno in umaknjeno sejo; ime baze podatkov v njem je navadno ime in se ujema s `pg_database.datname` v katalogu.

## Protokol poizvedb

Preproste poizvedbe se razdelijo po navpičnicah na najvišji ravni; za razdeljevanje se uporablja leksikalni analizator `anydb_parser`, zato navpičnice v narekovajih, dolarjevih sklicih, komentarjih in escapiranih nizih niso napačno razdeljene. Ob napaki se preostale stavke izpustijo.

Razširjena poizvedba podpira `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` in `Sync`. Ob napaki se sporočila ignorirajo do `Sync`; če `Execute` doseže `max_row`, se vrne `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` zunaj transakcijskega bloka vrne `25001`, znotraj transakcije pa se posreduje izvrševalcu za povezovanje s posnetkom celotnega klasterja.

## Razvejanje replikacije

Povezava `replication=database` se v celoti ne preda replikacijskemu sloju. Vsak fragment preproste poizvedbe se najprej preveri, ali je replikacijski ukaz: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` itd. gredo v `ReplHandlerSpi`, ostalo ostane SQL. Ista povezava lahko zaporedoma izvede `BEGIN`, `COPY ... TO STDOUT` in `START_REPLICATION`, kar ustreza `CreateSubscription` in tablesync v PG 19.

Tok, ki ga vrne `START_REPLICATION`, se kodira kot `CopyBothResponse`, `CopyData`, `CopyDone` in `CommandComplete`, hkrati pa bere `StandbyStatusUpdate`, ki ga pošilja naročniška stran.

## Časovna omejitev

Vseh pet GUC se izračuna z `EffectiveTimeout::resolve(session, tenant, database, role)`, pri čemer vsak sloj vzame najmanjšo neničelno vrednost. `0` pomeni le, da ta sloj ni nastavljen, in ne more izklopiti zgornje meje; globalnega trdega zgornjega roka med izvajanjem ni.

| GUC | SQLSTATE | Raven |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, meri se le med dejanskim čakanjem na zaklep; ob hkratnem poteku s statement ima prednost |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Časovna omejitev, preklic in prekinitev najprej sprožijo `AbortToken`, nato pa pokličejo `abort_and_rollback()` za sprostitev pesimističnih zaklepov in nepotrjenih transakcij.

Zgornje meje najemnika, baze podatkov in vloge se ob prijavi zapišejo v nespremenljiv `SessionIdentity`; po vsakem `SET` se znova izračunajo glede na te meje. Avtenticirana povezava mora za zaznavo naknadno znižanih metapodatkovnih zgornjih mej znova opraviti prijavo.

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
- `Require`: zagon z nešifriranim besedilom vrne `28000`; tudi `require_tls` najemnika vrne `28000`.

SNI posreduje integrator prenosa med klicem `serve_conn`. Trenutni poslušalec `pg/net` ne izpostavlja SNI-ja; produktna vstopna točka uporablja privzetega najemnika ali `options`/kombinirano ime vloge za usmerjanje, testi pa SNI posredujejo neposredno, kar preglasi prednostne ravni.

## Testiranje

Integracijski testi uporabljajo resnične povezave TCP in TLS prek povratne zanke ter implementirajo simulirane izvajalnike za tri vmesnike SPI:

- Zagon, izbruhi parametrov, `user@tenant`, `options`, SNI, SCRAM in `28P01`;
- Ustavitev večstavkovnega izvajanja ob napaki, vsa polja `ErrorResponse`, stanje `'E'` razširjene poizvedbe in obnovitev s `Sync`, `PortalSuspended`;
- `replication=database` z mešanjem ukazov SQL in replikacijskih ukazov v isti povezavi;
- Pet časovnih omejitev, zgornje meje najemnikov in obhod z ničelnimi vrednostmi, zaprtje ob FATAL;
- `CancelRequest`: aktivna in parkirana pot, napačen ključ, različici 3.0 in 3.2;
- `IdleTcpSet`: parkiranje/prevzem, obnovitev nastavitev GUC in pripravljenih stavkov, serializacija strani pri globokem mirovanju;
- Nadgradnja TLS, neposredni TLS in `Disabled`, ki odgovori z N.

Zagon:

```text
cargo nextest run -p anydb_pg_server
```
