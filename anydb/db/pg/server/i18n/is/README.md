# anydb_pg_server

Stöðuvél PostgreSQL 19-samsetninga í anydb: staðfesting og innskráning, aðskilnaður SQL- og endurritunarsamskiptareglna, fimm tegundir tímatakmarka og geymsla óvirkra tenginga.

## Hvaða vandamál leysir þetta?

`pg/net` ber ábyrgð á sendingu og móttöku bytta og TLS-þrota; hnúturinn boðar aðeins upp á SQL- og endurgerðarsniðmót. Á milli beggja vantar lagaástandsverk. Þessi crate fyllir bilið: hún skilar `StartupMessage` í innskráningarbeiðingu, útfærir SCRAM-SHA-256 auðkenningu með stofnanleiðslu og skilar síðari skilaboðum eftir tæningum til `SqlSessionSpi` eða `ReplHandlerSpi`.

Samsetningin dvelur alltaf á þeim `hio`-kjarna sem tók við tengingunni. Á keyrslutíma eru engar læsingar milli kjarna, atómlegar teljarar eða sameiginleg samsetningarstaða; óvirkar tengingar halda hvorki verkefnum né tímamælum.

## Arkitektúr

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metaupplýsingar um stofnanir, gagnagrunna og hlutverk
      |
      +-- SqlSessionSpi      einfaldar fyrirspurnir, útvíkaðar fyrirspurnir, framkvæmd og afturköllun
      +-- ReplHandlerSpi     replication=database-bjóðanir og CopyBoth-streymar
```

`Server<S, R, A>` er almennur um þrjá SPI: `S` framkvæmir SQL, `R` sér um endurritun og `A` greinir innskráningarmetaupplýsingar og sannar tengingarheimildir. `SessionOpenSpi` býr síðan til `S`- og `R`-eintök eftir að staðfesting hefur tekist.

`Server::stat()` skilar `ServerStat` fyrir þennan kjarna; `active()` sýnir fjölda skráðra samsetninga og `idle()` fjölda geymdra tenginga. Báðir eru talningar í `Cell` og stjórnandi á sama reactor getur lesið þær beint.

## Fagleg lokun

Eftir að `stop` hefur skilað sér hættir móttökutaskið; `Server::run` framkvæmir eftirfarandi í röð:

1. tekur hverja tengingu úr óvirkatöflunni, sendir `FATAL 57P01` (`terminating connection due to administrator command`), lokar henni og leysir pláss hennar;
2. bíður, innan `ServerCfg::shutdown_grace` (sjálfgefið 30 sekúndur), eftir að virkar samsetningar ljúki verkum sínum;
3. ef tíminn rennur út kallast `CancelRegistry::abort_all` á þær samsetningar sem enn eru skráðar, svo framkvæmdarhlutarnir geri afturkall;
4. samsetningar hlusta einnig á stöðvunartákn þegar þær bíða milli tveggja ramma, svo lokun eða stöðvun getur vakið lesturinn og látið hann framkvæma afturkall fyrst; samsetningar sem enn eru lokuð eru síðan stöðvaðar af verkefnahöndum, svo lokun bíði ekki óendanlega.

## Notkun

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Byggðu einu sinni á hverjum kjarna; CancelCfg er valfrjáls og er notað fyrir CancelRequest milli kjarna.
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
  // Kallandinn stillir listener með netstillingum; sjá examples og samþættingarprófanir.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` breytir `Disabled` í „engar vottanir, `SSLRequest` svarar `N`" og frestar synjun `Require` fram á byrjunarpakkanuddið, svo hægt sé að senda viðskiptavinum `28000` í stað þess að rjúfa tenginguna beint.

## Byrjun og innskráning

`StartupMessage` styðja `user`, `database`, `options`, `org` og `replication=database`.

Aðalútgáfan verður að vera 3; ef undirútgáfan er hærri en 3.2 er henni lækkað niður í 3.2 og `NegotiateProtocolVersion` sent fyrst. Óþekktir byrjunarbreytir sem byrja á `_pq_.` eru einnig svaraðir í þessum skilaboðum, svo viðskiptavinurinn geti ákvarðað hvaða samskiptavíkkanir tókust ekki.

Stofnanuppgögn eru skilin eftir forgangsröð:

1. TLS SNI `<org>.domain`;
2. `options -c org=...` eða `-c anydb.org=...`;
3. Sameinað hlutverksnafn `<role>@<org>`;
4. Sjálfgefin stofnun í skipan með einni stofnun eða innfelldri dreifingu.

`EngineAuthSpi` skilar hlutverkum, gagnagrunnum og tímaþröskulda afskilnum eftir stofnun með `(org_id, name)`; síðan er staðfest `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)`, og umfram markið er skilað `53300`.

Auðkenning notar fast SCRAM-SHA-256; staðfestimynd kemur úr `OrgRole.credential` hlutverksins. Ef `rolvaliduntil` hlutverksins (`OrgRole.valid_until_us`) er útrinn, er hnétt með `28P01` og viðskiptavinnufélagið getur ekki greint á milli rangs lykilorðs og útrunnna skjalafasts. Eftir árangsríka auðkenningu er sent í PG 19 röð: `server_version=19.0`, `server_version_num=190000`, röfð, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` og `is_superuser`, síðan `BackendKeyData` og fyrsta `ReadyForQuery`.

`SessionIdentity` er skrifað einu sinni við staðfestingu og deilt sem `Rc<SessionIdentity>` milli virkra og geymdra samsetninga; gagnagrunnsnafnið í því er óskreytt og samsvarar `pg_database.datname` í möppunni.

## Fyrirspurnarsamskiptareglur

Einfaldar fyrirspurnir eru skiptar eftir punktum á ystu stigi með orðaskiptara `anydb_parser`; því verða punktar innan gætur, dollar-vísana, athugasemda og flýttreistra strengja ekki misgreindir. Ef ein setning mistekst er stöðvað að öðrum setningum.

Útvíkaðar fyrirspurnir styðja `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` og `Sync`. Eftir mistök eru skilaboð hunsað þar til `Sync` kemur; ef `Execute` nær `max_row` er `PortalSuspended` sent.

`SET TRANSACTION SNAPSHOT '<id>'` skilar `25001` utan viðskiptablokks en er innan viðskiptablokks sent til framkvæmdarhlutans til að tengja við skráningu fyrir allt klasið.

## Aðskilnaður endurritunar

Tengingar með `replication=database` eru ekki sendar heiladlegar til afritunarlagsins. Fyrir hvert einfalt fyrirspurnarbrot er fyrst athugað hvort um afritunarskipun sé að ræða: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` m.fl. fara í gegnum `ReplHandlerSpi`, en afgangurinn er framþáttur SQL. Sama tenging getur framkvæmt `BEGIN`, `COPY ... TO STDOUT` og `START_REPLICATION` í röð, til að styðja við `CreateSubscription` og tablesync í PG 19.

Streymið sem `START_REPLICATION` skilar er kóðað með `CopyBothResponse`, `CopyData`, `CopyDone` og `CommandComplete`, en jafnframt er lesið `StandbyStatusUpdate` frá áskriftarandanum.

## Tímaútrás

Fimm GUC eru all reiknað af `EffectiveTimeout::resolve(session, org, database, role)`; hvert stig tekur lægsta ekki-núllgildið. `0` þýðir aðeins að stig sé óskilgreint og getur ekki lokað efri marki; engin heimildartíma hámarkstak er til staðar.

| GUC | SQLSTATE | Stig |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, tíminn er aðeins talinn þegar bið eftir læsingu stendur yfir; þegar það rennur út samtímis og yfirlýsing rennur út er þessu forgangsveitt |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Tímaútrás, afborganir og slit tenginga virkja fyrst `AbortToken` og kalla síðan `abort_and_rollback()` til að losa bjótsýnar læsingar og ófullgörlaðar viðskipti.

Mörk stofnunar, gagnagrunns og hlutverks eru ritað í óbreytilegt `SessionIdentity` við innskráningu; eftir hverja `SET` er endurnýtt reikni með þessum mörgum. Staðfest tengd þarf að skrifa sig inn aftur til að skilja á eftir lækkaða metaupplýsingaörugga.

Setningin birtir einnig `anydb.on_conflict_defer_autoid` (sjálfgefið `on`), sem `SET`, `SHOW` og `RESET` svara beint fyrir.

## Óvirkar tengingar

Setningin verður þurrkuð þegar hún er í `ReadyForQuery('I')` og bæði lestrar- og skrifbuffertómt:

- Socketið og smávægilega `PgIdleSession` eru sett inn í `anydb_net::IdleConnPool`; hámarkstærð þessa uppbyggingar er 112 bait, og vottunarupplýsingar eru deilt með `Rc<SessionIdentity>` án þess að auðkennt sé afritað;
- Biðstöðutengingar varðveita ekki verkefni útfærslunnar, tímamæla eða virkar afborganaskráningar; aðeins eru varðveittar upplýsingar um afborganarupptak og fasta lykil í `IdleCancel`;
- `GucDelta` og `PrepTable` eru haldið með `Box` að þörfum krefst; við djúpa svöfn eru þau ritað sem `DehydratedOverlay` og afkóðuð við endurheimt;
- Einu sinni á sekúndu er framkvæmd gróf skoðun fyrir `idle_session_timeout`; ef tenging finnst er hún tekin aftur og `FATAL 57P05` sent;
- Þegar tenging verður aftur lesanleg er hún tekin úr óvirkum safninu, útfærslan opnuð aftur, GUC og nöfnum fyrirfram undirbúinna yfirlýsinga endurheimtað og síðan haldið áfram að vinna skilaboðin. Leiðir fyrir endurheimt og lokun nota `StreamCfg` hlustarans og snúa ekki aftur að sjálfgefnum stillingum.

Staðbundnum socketum er ekki tiltækt biðstöðuleið, þannig að `ServerCfg.idle_park` er sjálfkrafa slökkt fyrir þau og setningarnar haldast virkar.

## Afborganir

Virkar tengingar vista fasta MAC af lyklinum í `CancelRegistry`. Í samskiptareglu 3.0 er notaður 4-baita lykill, en í 3.2 er notaður 16-baita lykill sem er leiddur af honum; allar athuganir fara fram á föstum tíma.

Óvirkar tengingar varðveita ekki innskráningu í `CancelRegistry`, heldur aðeins biðstöðuupplýsingar sem innihalda afborganarupptak og fasta lykil: þegar `CancelRequest` berst er lykillinn endurreiknaður og borið saman út frá `pid`, `conn_epoch` og útgáfu samskiptareglunnar. Afborganin er send með `CancelHub` til kjarnans sem tengingin tilheyrir og vaktar yfirlýsinguna sem bíður; biðstöðutengingar fá `57014` við næstu skoðun og loka.

## Öryggi við miðlun

- `Disabled`: engin vottorð; `SSLRequest` svarar `N` og tekur á móti ódulkóðuðum skilaboðum.
- `Allow`: sami hlustari tekur jafnframt á móti ódulkóðuðum skilaboðum og TLS; styður beint TLS í PG 17 með `0x16`-upphafi og TLS-afbyrgingu í kjarnanum.
- `Require`: Ólómu vökvun skilar `28000`; `require_tls` stofnunar skilar líka `28000`.

SNI er skilgreint af gagnaflutningsfórnum við `serve_conn`. Núverandi hlustari `pg/net` opnar ekki SNI; framleiðslu inngangur notar sjálfgefnar stofnanir eða `options`/sameinað hlutverksnafn til leiðsloðunar; prófanir skila SNI beint til að yfirgripa forgangsröðina.

## Prófunir

Heildarprófanir nota raunverulegar TCP- og TLS-tengingar yfir loopback og innleiða sýndarútfærslur fyrir þrjú SPI:

- Vökvun, stiklasprenging, `user@org`, `options`, SNI, SCRAM og `28P01`;
- Stöðvun við villu í fleiryfirlýsingum, fullgildir `ErrorResponse`-reitir, `E`-ástand við víðkaða fyrirspurn og endurheimt með `Sync`, `PortalSuspended`;
- Blönduð SQL og afritunarskipunir á sömu tengingu með `replication=database`;
- Fimm tímaþröskuldar, stofnumörk og núllgildis umfjallanir, FATAL loka;
- Bæði leiðir `CancelRequest` — fyrir virkar og biðstöðutengingar — rangir lyklar, útgáfur 3.0 og 3.2;
- Biðsetning/endurheimt í `IdleTcpSet`, endurheimt GUC og fyrirfram undirbúinna yfirlýsinga, ritskilningur á djúpsvafnasíðu;
- TLS-uppfærsla, beint TLS og `Disabled` sem svarar `N`.

Keyra:

```text
cargo nextest run -p anydb_pg_server
```
