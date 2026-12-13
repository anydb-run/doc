# anydb_pg_server

anydb PostgreSQL 19 seansi olekumasin: autentimine ja sisselogimine, SQL- ja replikatsiooniprotokollide suunamine, viis liiki aegumisi, seisvate ühenduste parkimine.

## Millist probleemi see lahendab

`pg/net` vastutab ainult baitide saatmise ja vastuvõtmise ning TLS-käepressi eest; mootor pakub ainult SQL- ja replikatsiooniliideseid, nende vahel puudub veel protokollide olekumasina kiht. See crate täiendab seda kihti: see analüüsib `StartupMessage` sisselogimispäringuks, suunab selle üürniku kaudu läbi SCRAM-SHA-256 autentimise ning jagab järgnevad sõnumid süntaksi järgi `SqlSessionSpi` või `ReplHandlerSpi` juurde.

Seanss jääb alati sellele `hio` tuumale, mis ühenduse vastu võttis. Käitusajal puuduvad tuumadeülesed lukud, atomilised arvud või jagatud seansi olek; seisvad ühendused ei hoia kordagi ülesandeid ega taimereid.

## Arhitektuur

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> üürniku, andmebaasi ja rolli metaandmed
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
    default_tenant: Some("acme".into()),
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

`StartupMessage` toetab `user`i, `database`i, `options`i, `tenant`i ja `replication=database`i.

Peaversioon peab olema 3; kui alaversioon on kõrgem kui 3.2, langeb see tagasi 3.2-le ja saadetakse esmalt `NegotiateProtocolVersion`. Tundmatud algusparameetrid, mis algavad `_pq_.`-ga, saadetakse samuti selle sõnumi kaudu tagasi, et klient saaks määrata, milliseid protokolli laiendusi ei aktsepteeritud.

Üürniku allikas määratakse järgmise prioriteediga:

1. TLS SNI `<tenant>.domain`;
2. `options -c tenant=...` või `-c anydb.tenant=...`;
3. liitrolli nimi `<role>@<tenant>`;
4. vaikimisi üürnik üheüürnikulise või sisseehitatud paigutuse konfiguratsioonist.

`EngineAuthSpi` tagastab `(tenant_id, name)` alusel üürnikule isoleeritud rolli, andmebaasi ja aegumispiirangud; seejärel kontrollitakse `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` ning ületamise korral tagastatakse `53300`.

Autentimisel kasutatakse alati SCRAM-SHA-256; kontrollalika tuleb rolli `TenantRole.credential`-ist. Kui rolli `rolvaliduntil` (`TenantRole.valid_until_us`) aeg on lõppenud, lükatakse see samuti tagasi koodiga `28P01`; klient ei saa sellest eristada, kas viga oli paroolis või aegunud tõendites. Eduka korral saadetakse PG 19 järjekorras `server_version=19.0`, `server_version_num=190000`, kodeering, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` ja `is_superuser`, seejärel `BackendKeyData` ja esimene `ReadyForQuery`.

`SessionIdentity` kirjutatakse autentimise ajal üks kord ning seda jagatakse aktiivsete ja seisvate seansside vahel `Rc<SessionIdentity>`-na; selle andmebaasi nimi on paljas nimi, mis vastab kataloogi `pg_database.datname`-ile.

## Päringuprotokoll

Lihtpäringud jagatakse peatasandi semikoolonite järgi; jagamisel kasutatakse `anydb_parser` leksiksanalüsaatorit, mistõttu jutumärkides, dollarviidetes, kommentaarides ja märgistatud stringides olevad semikoolonid ei põhjusta ekslikku jagamist. Ühe lause viga peatab kõik järgnevad laused.

Laiendatud päringud toetavad `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` ja `Sync`. Vea korral ignoreeritakse sõnumid kuni `Sync`-ini; kui `Execute` jõuab `max_row`-ini, tagastatakse `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` tagastab väljaspool transaktiooniplokki koodi `25001`; transaktiooniploki sees edastatakse see täitjale, et seostada kogu klasteri hetktõmmisega.

## Replikatsiooni suunamine

`replication=database` ühendust ei anta tervikuna replikatsioonikihi käsutusse. Iga lihtsa päringu fragmenti puhul kontrollitakse esmalt, kas tegemist on replikatsioonikäsklusega: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` jne suunatakse `ReplHandlerSpi`-sse, ülejäänud jäävad SQL-iks. Sama ühendusega saab järjest täita `BEGIN`, `COPY ... TO STDOUT` ja `START_REPLICATION`, et toetada PG 19 `CreateSubscription`-i ning tablesync-ü.

`START_REPLICATION` tagastatud voog kodeeritakse `CopyBothResponse`-i, `CopyData`-i, `CopyDone`-i ja `CommandComplete` kujul ning samal ajal luetakse tellimusepoole saadetud `StandbyStatusUpdate`-id.

## Aegumistähtajad

Kõigi viie GUC-i väärtuse arvutab `EffectiveTimeout::resolve(session, tenant, database, role)`, võttes igast kihist väikseima nullist erineva väärtuse. `0` tähendab üksnes seda, et antud kiht pole seadistatud, ega saa kehtestada kõrgema kihi ülempiiri; globaalset käitusajale piirangut ei ole.

| GUC | SQLSTATE | Tase |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR; aegumisaega arvestatakse ainult tegeliku lukkude ootamise ajal ning kui aegumine langeb kokku statement'iga, eelistatakse seda |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Nii aegumine, tühistamine kui ka ühenduse katkemine käivitavad esmalt `AbortToken`-i ning seejärel kutsutakse välja `abort_and_rollback()`, et vabastada pessimistlikud lukud ja kinnitamata transaktioonid.

Üürniku, andmebaasi ja rolli ülempiirid kirjutatakse sisselogimisel muutumatusse `SessionIdentity`-sse; pärast iga `SET`-i arvutatakse need ülempiirid uuesti. Autentitud ühendus peab hilisemalt metadate ülempiiride langetamist tajuma ning selleks tuleb uuesti sisse logida.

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
- `Require`: tavalise tekstiga algatamisel tagastatakse `28000`; ka üürniku `require_tls` tagastab `28000`.

SNI edastab ülekande integreeriv komponent `serve_conn`-i ajal. `pg/net`-i praegune kuulja SNI-d ei paku; tootmisliideses kasutatakse marsruutimiseks vaikese üürnikku või `options`/ühendatud rolli nime; testimisel kirjutatakse SNI otse, et üle kirjutada prioriteetide korrapära.

## Testimine

integreerimistestid kasutavad päris tagasilingu TCP- ja TLS-ühendusi ning realiseerivad kolme SPI jaoks simuleeritud täitmisüksused:

- algatamine, parameetrite plahvatuslik edastamine, `user@tenant`, `options`, SNI, SCRAM ja `28P01`;
- mitme lause katkemine vea korral, täielikud `ErrorResponse` väljad, laiendatud päringu `'E'` olek ja `Sync`-i taastamine, `PortalSuspended`;
- `replication=database` korral segatakse samal ühendusel SQL-i ja replikatsioonikäsklusi;
- kõik viis aegumistähtaja juhtu, üürniku ülempiirid ja nullväärtusest möödamine ning FATAL põhjustatud sulgemine;
- `CancelRequest`-i aktiivse ja seisakul oleva ühenduse teed, vigased võtmed ning protokolli 3.0 ja 3.2;
- `IdleTcpSet`-i seisakulepanek ja tagasivõtmine, GUC-de ja ettevalmistatud lauste taastamine ning sügava unerežiimi lehekülje serealiseerimine;
- TLS-i uuendamine, otse-TLS ja `Disabled` puhul vastus `N`.

Käivitamine:

```text
cargo nextest run -p anydb_pg_server
```
