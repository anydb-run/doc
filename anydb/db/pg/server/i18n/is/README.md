# anydb_pg_server

Stöðuvél PostgreSQL 19-samsetninga í anydb: staðfesting og innskráning, aðskilnaður SQL- og endurritunarsamskiptareglna, fimm tegundir tímatakmarka og geymsla óvirkra tenginga.

## Hvaða vandamál leysir þetta?

`pg/net` sér aðeins um sendingu og móttöku baita og TLS-höndun; vélin afhendir aðeins SQL- og endurritunarglugga, en milli þeirra vantar eitt lag af stöðuvél fyrir samskiptareglur. Þessi crate bætir við þessu lagi: hún greinir `StartupMessage` sem innskráningarbeiðni, beinir henni í gegnum leiguþjón og lýkur SCRAM-SHA-256-staðfestingu og beinir síðan eftirfylgjandi skilaboðum, eftir málreglum, til `SqlSessionSpi` eða `ReplHandlerSpi`.

Samsetningin dvelur alltaf á þeim `hio`-kjarna sem tók við tengingunni. Á keyrslutíma eru engar læsingar milli kjarna, atómlegar teljarar eða sameiginleg samsetningarstaða; óvirkar tengingar halda hvorki verkefnum né tímamælum.

## Arkitektúr

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> leiguþjóns-, gagnagrunns- og hlutverkametaupplýsingar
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
    default_tenant: Some("acme".into()),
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

`StartupMessage` styður `user`, `database`, `options`, `tenant` og `replication=database`.

Aðalútgáfan verður að vera 3; ef undirútgáfan er hærri en 3.2 er henni lækkað niður í 3.2 og `NegotiateProtocolVersion` sent fyrst. Óþekktir byrjunarbreytir sem byrja á `_pq_.` eru einnig svaraðir í þessum skilaboðum, svo viðskiptavinurinn geti ákvarðað hvaða samskiptavíkkanir tókust ekki.

Leiguþjónsheimild er greind eftir eftirfarandi forgangi:

1. `<tenant>.domain` úr TLS SNI;
2. `options -c tenant=...` eða `-c anydb.tenant=...`;
3. samsett hlutverksnafn `<role>@<tenant>`;
4. sjálfgefinn leiguþjónn fyrir einleiguþjón eða innbyggða uppsetningu.

`EngineAuthSpi` skilar leiguþjóns-einangruðu hlutverki, gagnagrunni og hámarkstímatakmarki eftir `(tenant_id, name)`; síðan er `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` sannreynt og ef takmarkinu er farið yfir er `53300` sent.

Staðfesting notar alltaf SCRAM-SHA-256 og sannprófunarupplýsingarnar koma úr `TenantRole.credential` hlutverksins. Ef `rolvaliduntil` (`TenantRole.valid_until_us`) hlutverksins hefur runnið út er einnig synjað með `28P01`; viðskiptavinurinn getur því ekki greint á milli rangs lykilorðs og útrunninna auðkennisupplýsinga. Eftir velgengni eru `server_version=19.0`, `server_version_num=190000`, númerastilling, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` og `is_superuser` send í samræmi við PG 19-röð, og síðan `BackendKeyData` og fyrsta `ReadyForQuery`.

`SessionIdentity` er skrifað einu sinni við staðfestingu og deilt sem `Rc<SessionIdentity>` milli virkra og geymdra samsetninga; gagnagrunnsnafnið í því er óskreytt og samsvarar `pg_database.datname` í möppunni.

## Fyrirspurnarsamskiptareglur

Einfaldar fyrirspurnir eru skiptar eftir punktum á ystu stigi með orðaskiptara `anydb_parser`; því verða punktar innan gætur, dollar-vísana, athugasemda og flýttreistra strengja ekki misgreindir. Ef ein setning mistekst er stöðvað að öðrum setningum.

Útvíkaðar fyrirspurnir styðja `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` og `Sync`. Eftir mistök eru skilaboð hunsað þar til `Sync` kemur; ef `Execute` nær `max_row` er `PortalSuspended` sent.

`SET TRANSACTION SNAPSHOT '<id>'` skilar `25001` utan viðskiptablokks en er innan viðskiptablokks sent til framkvæmdarhlutans til að tengja við skráningu fyrir allt klasið.

## Aðskilnaður endurritunar

Tengingar með `replication=database` eru ekki sendar heiladlegar til afritunarlagsins. Fyrir hvert einfalt fyrirspurnarbrot er fyrst athugað hvort um afritunarskipun sé að ræða: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` m.fl. fara í gegnum `ReplHandlerSpi`, en afgangurinn er framþáttur SQL. Sama tenging getur framkvæmt `BEGIN`, `COPY ... TO STDOUT` og `START_REPLICATION` í röð, til að styðja við `CreateSubscription` og tablesync í PG 19.

Streymið sem `START_REPLICATION` skilar er kóðað með `CopyBothResponse`, `CopyData`, `CopyDone` og `CommandComplete`, en jafnframt er lesið `StandbyStatusUpdate` frá áskriftarandanum.

## Tímaútrás

Fimm GUC-in eru öll reiknuð með `EffectiveTimeout::resolve(session, tenant, database, role)`; hvert lag tekur minnsta ekki-núllgildið. `0` táknar aðeins að engin stilling hafi verið sett á því lagi og getur ekki lokað yfirbyggingarhámarki; ekkert almennt yfirbyggingarhámark er til á keyrslutíma.

| GUC | SQLSTATE | Stig |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, tíminn er aðeins talinn þegar bið eftir læsingu stendur yfir; þegar það rennur út samtímis og yfirlýsing rennur út er þessu forgangsveitt |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Tímaútrás, afborganir og slit tenginga virkja fyrst `AbortToken` og kalla síðan `abort_and_rollback()` til að losa bjótsýnar læsingar og ófullgörlaðar viðskipti.

Hámark fyrir leigjanda, gagnagrunn og hlutverk er skrifað í óbreytanlegt `SessionIdentity` við innskráningu; eftir hvert `SET` er reiknað út aftur út frá þessum hámörkum. Vottaðar tengingar þurfa að skrá sig inn aftur til að taka eftir niðursveiflu yfirbyggingarupplýsinga sem gerð er eftir innskráningu.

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
- `Require`: ódulkóðuð upphaf skilar `28000`; `require_tls` hjá leigjanda skilar einnig `28000`.

SNI er sent inn af miðlunarkerfinu í `serve_conn`. Núverandi hlustari í `pg/net` afhjúpar ekki SNI; inngangur í framleiðslu notar sjálfgefinn leigjanda eða `options`/samsetta hlutverkarnafn til að ráðleggja áfangastað; við prófun er SNI sent beint inn til að yfirskrifa forgang.

## Prófunir

Heildarprófanir nota raunverulegar TCP- og TLS-tengingar yfir loopback og innleiða sýndarútfærslur fyrir þrjú SPI:

- Ræsing, skyndileg stillingargildi, `user@tenant`, `options`, SNI, SCRAM og `28P01`;
- Stöðvun við villu í fleiryfirlýsingum, fullgildir `ErrorResponse`-reitir, `E`-ástand við víðkaða fyrirspurn og endurheimt með `Sync`, `PortalSuspended`;
- Blönduð SQL og afritunarskipunir á sömu tengingu með `replication=database`;
- Fimm tímaútrásir, hámark fyrir leigjanda og forðun núllgilda, lokun með FATAL;
- Bæði leiðir `CancelRequest` — fyrir virkar og biðstöðutengingar — rangir lyklar, útgáfur 3.0 og 3.2;
- Biðsetning/endurheimt í `IdleTcpSet`, endurheimt GUC og fyrirfram undirbúinna yfirlýsinga, ritskilningur á djúpsvafnasíðu;
- TLS-uppfærsla, beint TLS og `Disabled` sem svarar `N`.

Keyra:

```text
cargo nextest run -p anydb_pg_server
```
