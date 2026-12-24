# anydb_pg_server

anydb PostgreSQL 19 seansi olekumasin: autentimine ja sisselogimine, SQL- ja replikatsiooniprotokollide suunamine, viis liiki aegumisi, seisvate ühenduste parkimine.

## Millist probleemi see lahendab

`pg/net` vastutab ainult baitide saatmise ja vastuvõtmise ning TLS-i käepäevade eest; mootor pakub ainult SQL-i ja replikatsiooni liideseid. Nende vahel puudub protokolli olekumasin. See crate täidab selle kihi: see analüüsib `StartupMessage` sisselogimispäringuks, viib läbi SCRAM-SHA-256 autentimise organisatsioonimarsruudi kaudu ning suunab järgnevad sõnumid süntaksi põhjal `SqlSessionSpi` või `ReplHandlerSpi` juurde.

Seanss jääb alati sellele `hio` tuumale, mis ühenduse vastu võttis. Käitusajal puuduvad tuumadeülesed lukud, atomilised arvud või jagatud seansi olek; seisvad ühendused ei hoia kordagi ülesandeid ega taimereid.

## Arhitektuur

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> organisatsiooni, andmebaasi ja rolli metaandmed
      |
      +-- SqlSessionSpi      lihtpäringud, laiendatud päringud, täitmine ja tagasivõtmine
      +-- ReplHandlerSpi     replication=database käsud ja CopyBoth voog
```

`Server<S, R, A>` on kolme SPI jaoks genereeritav: `S` täidab SQL-i, `R` töötleb replikatsiooni ja `A` analüüsib sisselogimise metaandmeid ning kontrollib ühenduste kvooti. Lisaks loob `SessionOpenSpi` pärast edukat autentimist `S` ja `R` instantsid.

`Server::stat()` tagastab selle tuuma `ServerStat`, millest `active()` näitab registreeritud seansside arvu ja `idle()` seisvate ühenduste arvu; mõlemad on `Cell`-arvud ning sama reaktori haldusosa saab need otse lugeda.

## Sujuv väljalülitamine

Pärast `stop` käsu esitamist lõpetavad vastuvõtuülesanded; `Server::run` viib läbi järgmised sammud:

1. võtab iga ühenduse seisvate ühenduste loendist, saadab `FATAL 57P01` (`terminating connection due to administrator command`), sulgeb ühenduse ja vabastab pesa;
2. ootab `ServerCfg::shutdown_grace` (vaikeväärtus 30 sekundit) jooksul, kuni aktiivsed seansid lõpetavad;
3. aegumise korral kutsub endiselt registreeritud seanssidele `CancelRegistry::abort_all`, et täitja teeks tagasivõtu;
4. Seansid kuulates ka kahe raami vahel katkestussignaale, mistõttu väljalülitamine või tühistamine suudab lugemise äratada ja esmalt tagasivõtu teha; endiselt blokeeritud seansid tühistatakse ülesandekäikude kaudu, et väljalülitamine ei jääks lõputult ootama.

## Kasutamine

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Iga tuuma kohta luuakse üks instants; CancelCfg on valikuline ja mõeldud tuumadeülesteks CancelRequest-ideks.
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
  // listeneri seob kutsuja neti seadete abil; vt näited ja integratsioonitestid.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` muudab `Disabled` väärtuse „certifikaadita, `SSLRequest`-ile vastus `N`" ning lükkab `Require` keeldumise edasi alguspaketi etapini, et saaks kliendile tagastada koodi `28000` selle asemel, et ühendus kohe katkestada.

## Käivitamine ja sisselogimine

`StartupMessage` toetab `user`, `database`, `options`, `org` ja `replication=database`.

Peaversioon peab olema 3; kui alaversioon on kõrgem kui 3.2, langeb see tagasi 3.2-le ja saadetakse esmalt `NegotiateProtocolVersion`. Tundmatud algusparameetrid, mis algavad `_pq_.`-ga, saadetakse samuti selle sõnumi kaudu tagasi, et klient saaks määrata, milliseid protokolli laiendusi ei aktsepteeritud.

Organisatsiooni allikad analüüsitakse järgmises prioriteedijärjekorras:

1. TLS-i SNI `<org>.domain`;
2. `options -c org=...` või `-c anydb.org=...`;
3. ühendatud rollinimi `<role>@<org>`;
4. vaikimisi organisatsioon üheorganisatsiooni või manustatud paigalduse konfiguratsioonis.

`EngineAuthSpi` tagastab `(org_id, name)` põhjal organisatsioonilt isoleeritud rolli, andmebaasi ja ajaülempiirid; seejärel kontrollib `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` ja tagastab ülempiiri ületamisel `53300`.

Autentimisel kasutatakse alati SCRAM-SHA-256; kontrollsumma pärineb rolli `OrgRole.credential`. Kui rolli `rolvaliduntil` (`OrgRole.valid_until_us`) on aegunud, lükatakse see samuti tagasi koodiga `28P01` — klient ei suuda selle põhjal eristada valeparooli ja aegunud tõendeid. Eduka autentimise järel saadetakse PG 19 järjekorras `server_version=19.0`, `server_version_num=190000`, kodeering, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` ja `is_superuser`, seejärel `BackendKeyData` ja esimene `ReadyForQuery`.

`SessionIdentity` kirjutatakse autentimise ajal üks kord ning seda jagatakse aktiivsete ja seisvate seansside vahel `Rc<SessionIdentity>`-na; selle andmebaasi nimi on paljas nimi, mis vastab kataloogi `pg_database.datname`-ile.

## Päringuprotokoll

Lihtpäringud jagatakse peatasandi semikoolonite järgi; jagamisel kasutatakse `anydb_parser` leksiksanalüsaatorit, mistõttu jutumärkides, dollarviidetes, kommentaarides ja märgistatud stringides olevad semikoolonid ei põhjusta ekslikku jagamist. Ühe lause viga peatab kõik järgnevad laused.

Laiendatud päringud toetavad `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` ja `Sync`. Vea korral ignoreeritakse sõnumid kuni `Sync`-ini; kui `Execute` jõuab `max_row`-ini, tagastatakse `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` tagastab väljaspool transaktiooniplokki koodi `25001`; transaktiooniploki sees edastatakse see täitjale, et seostada kogu klasteri hetktõmmisega.

## Replikatsiooni suunamine

`replication=database` ühendust ei anta tervikuna replikatsioonikihi käsutusse. Iga lihtsa päringu fragmenti puhul kontrollitakse esmalt, kas tegemist on replikatsioonikäsklusega: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` jne suunatakse `ReplHandlerSpi`-sse, ülejäänud jäävad SQL-iks. Sama ühendusega saab järjest täita `BEGIN`, `COPY ... TO STDOUT` ja `START_REPLICATION`, et toetada PG 19 `CreateSubscription`-i ning tablesync-ü.

`START_REPLICATION` tagastatud voog kodeeritakse `CopyBothResponse`-i, `CopyData`-i, `CopyDone`-i ja `CommandComplete` kujul ning samal ajal luetakse tellimusepoole saadetud `StandbyStatusUpdate`-id.

## Aegumistähtajad

Kõik viis GUC-i arvutatakse `EffectiveTimeout::resolve(session, org, database, role)` abil, võttes igast tasemest väikseima nullist erineva väärtuse. `0` tähendab ainult, et antud tasemel pole väärtust seatud; see ei võimalda ülempiiri sulgemist. Üleüldist käitusaegset kõva ülempiiri ei ole.

| GUC | SQLSTATE | Tase |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR; aegumisaega arvestatakse ainult tegeliku lukkude ootamise ajal ning kui aegumine langeb kokku statement'iga, eelistatakse seda |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Nii aegumine, tühistamine kui ka ühenduse katkemine käivitavad esmalt `AbortToken`-i ning seejärel kutsutakse välja `abort_and_rollback()`, et vabastada pessimistlikud lukud ja kinnitamata transaktioonid.

Organisatsiooni, andmebaasi ja rolli ülempiirid kirjutatakse sisselogimisel muutumatusse `SessionIdentity`; iga `SET` järel lahendatakse need ülempiirid uuesti. Autentitud ühendus, mis peab tundma hiljem langetatud metaandmete ülempiire, peab uuesti sisse logima.

Seanss pakub ka `anydb.on_conflict_defer_autoid`-i (vaikeväärtus `on`), millele vastatakse otse `SET`, `SHOW` või `RESET` käskudega.

## Tühjaksjäänud ühendused

Seanss kuivendatakse, kui see on olekus `ReadyForQuery('I')` ning nii lugemis- kui ka kirjutamispuffer on tühi:

- socket ja kompaktne `PgIdleSession` paigutatakse `anydb_net::IdleConnPool`-i; selle struktuuri suuruse ülempiir on 112 baiti, autentimisandmeid jagatakse `Rc<SessionIdentity>` kaudu ning identiteeti ei kopeerita;
- seisakule pandud ühendus ei säilita täitmisülesandeid, taimeriteid ega tegevuse tühistamise registreeringuid; `IdleCancel`-is säilitatakse üksnes tühistamisallikas ja fikseeritud pikkusega võti;
- `GucDelta` ja `PrepTable` hoitakse vajaduse korral `Box`-is; sügava unerežiimi ajal serealiseeritakse need `DehydratedOverlay`-ks ja taastamisel dekodeeritakse tagasi;
- iga sekundi järel tehakse jämeda skaneerimisega kontroll `idle_session_timeout`-i kohta; tabamuse korral võetakse ühendus uuesti kasutusele ja saadetakse `FATAL 57P05`;
- ühenduse taaslugemise võimaldumisel võetakse see tühjaksjäänud ühenduste hulgast tagasi, avatakse täitmisüksus, taastatakse GUC-id ja nimetatud ettevalmistatud laused ning seejärel jätkatakse sõnumite töötlemist. Tagasivõtmisel ja sulgemisel kasutatakse endiselt kuulja `StreamCfg`-i, tagasi vaikeseadistusele ei minda.

lokaalsete socket'ite jaoks seisakulepaneku teed ei ole, mistõttu `ServerCfg.idle_park` lülitub nende puhul automaatselt välja ja seanss jääb aktiivseks.

## Tühistamine

aktiivne ühendus salvestab `CancelRegistry`-sse võtme fikseeritud pikkusega MAC-i. Protokolli 3.0 puhul kasutatakse 4-baidist võtit, protokolli 3.2 puhul sellest tuletatud 16-baidist võtit ning kontrollid toimuvad konstantse ajaga.

tühjaksjäänud ühendus ei säilita `CancelRegistry` kirjet, vaid ainult seisakukirjet, mis sisaldab tühistamisallikat ja fikseeritud pikkusega võtit: `CancelRequest`-i saabumisel tuletatakse võti uuesti `pid`, `conn_epoch` ja protokolli versiooni põhjal ning võrreldakse seda. Tühistamine suunatakse `CancelHub` kaudu ühendusele kuuluvasse tuuma ja äratab ootava lause; seisakul olev ühendus saab järgmisel skaneerimisel `57014` ning sulgub.

## Ülekandeohutus

- `Disabled`: sertifikaate pole, `SSLRequest`-ile vastatakse `N`-ga ja tavaline tekst on lubatud.
- `Allow`: sama kuulja aktsepteerib korraga nii tavalist teksti kui ka TLS-i ning toetab PG 17 otse-TLS-i algust märgiga `0x16` ja tuuma TLS-i mahalaadimist.
- `Require`: tekstina käivitamine tagastab `28000`; organisatsiooni `require_tls` tagastab samuti `28000`.

SNI edastab transporditasandi integreerija `serve_conn` ajal. `pg/net` praegune kuulaja ei paku SNI-d; tootmises kasutatakse marsruutimiseks vaikimisi organisatsiooni või `options`-i/ühendatud rollinime. Testides edastatakse SNI otse, kirjutades prioriteedid üle.

## Testimine

integreerimistestid kasutavad päris tagasilingu TCP- ja TLS-ühendusi ning realiseerivad kolme SPI jaoks simuleeritud täitmisüksused:

- käivitamine, parameetrite äkiline esitamine, `user@org`, `options`, SNI, SCRAM ja `28P01`;
- mitme lause katkemine vea korral, täielikud `ErrorResponse` väljad, laiendatud päringu `'E'` olek ja `Sync`-i taastamine, `PortalSuspended`;
- `replication=database` korral segatakse samal ühendusel SQL-i ja replikatsioonikäsklusi;
- viis ajaülempiiri, organisatsiooni ülempiir ja nullväärtuste ümberminek, FATAL-i põhjustatud sulgemine;
- `CancelRequest`-i aktiivse ja seisakul oleva ühenduse teed, vigased võtmed ning protokolli 3.0 ja 3.2;
- `IdleTcpSet`-i seisakulepanek ja tagasivõtmine, GUC-de ja ettevalmistatud lauste taastamine ning sügava unerežiimi lehekülje serealiseerimine;
- TLS-i uuendamine, otse-TLS ja `Disabled` puhul vastus `N`.

Käivitamine:

```text
cargo nextest run -p anydb_pg_server
```
