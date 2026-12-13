# anydb_pg_server

Stanje sesije PostgreSQLa 19 u anydbu: prijava putem autentifikacije, razdvajanje protokola SQL-a i replikacije, pet vrsta isteka vremena te zadržavanje neaktivnih veza.

## Koji problem rješava

`pg/net` zadužen je samo za prijam i slanje bajtova te TLS rukovanje; mehanizam izlaže samo sučelja SQL-a i replikacije, a između njih još nedostaje sloj stanja protokola. Ovaj crate dopunjava taj sloj: `StartupMessage` parsira u zahtjev za prijavu, putem najamnika provodi SCRAM-SHA-256 autentifikaciju, a zatim naknadne poruke prema sintaksi proslijeđuje `SqlSessionSpi` ili `ReplHandlerSpi`.

Sesija cijelo vrijeme ostaje na onom `hio` jezgru na kojem je primljena veza. Tijekom izvršavanja nema zaključavanja između jezgri, atomskih operacija ni dijeljenog stanja sesije; za neaktivne veze ne zadržavaju se čak ni zadaci ni tajmeri.

## Arhitektura

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metapodaci o najamniku, bazi podataka i ulozi
      |
      +-- SqlSessionSpi      jednostavni upiti, prošireni upiti, izvršavanje i poništavanje transakcija
      +-- ReplHandlerSpi     naredbe replication=database i tokovi CopyBoth
```

`Server<S, R, A>` ima tri generička SPI-ja: `S` izvršava SQL, `R` obrađuje replikaciju, a `A` parsira metapodatke prijave i provjerava kvote veza. `SessionOpenSpi` zatim, nakon uspješne autentifikacije, stvara instance `S` i `R`.

`Server::stat()` vraća `ServerStat` za ovo jezgro, pri čemu `active()` označava broj registriranih sesija, a `idle()` broj zadržanih veza; oba su brojača tipa `Cell`, pa ih upravljački dio na istom reactoru može izravno pročitati.

## Uređeno zaustavljanje

Nakon što `stop` postigne cilj, zadatak prijema izlazi, a `Server::run` postupno:

1. uzima svaku vezu iz tablice neaktivnih veza, šalje `FATAL 57P01` (`terminating connection due to administrator command`), zatim je zatvara i oslobađa utor;
2. čeka do `ServerCfg::shutdown_grace` (zadano 30 sekundi) da aktivne sesije dovrše rad;
3. nakon isteka vremena poziva `CancelRegistry::abort_all` na sesijama koje su još registrirane kako bi izvršitelji poništili transakcije;
4. sesije također prate oznake prekida dok čekaju između dvaju okvira, pa ih zaustavljanje ili otkazivanje može probuditi da najprije izvrše poništavanje; sesije koje i dalje ostanu blokirane otkazuju se putem rukovatelja zadataka, čime se osigurava da zaustavljanje ne čeka beskonačno.

## Upotreba

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Konstruira se jednom po jezgri; CancelCfg je opcionalan i služi za CancelRequest između jezgri.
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
  // Pozivatelj konfigurira listener pomoću net; vidi examples i integracijske testove.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` pretvara `Disabled` u „bez certifikata, a `SSLRequest` odgovara s `N`", dok odgađa odbijanje za `Require` do faze početne poruke, čime se klijentu može vratiti `28000` umjesto da se veza izravno prekine.

## Pokretanje i prijava

`StartupMessage` podržava `user`, `database`, `options`, `tenant` i `replication=database`.

Glavna verzija mora biti 3; ako je sporedna verzija viša od 3.2, vraća se na 3.2, a najprije se šalje `NegotiateProtocolVersion`. Nepoznati početni parametri koji počinju s `_pq_.` također se vraćaju putem te poruke, pa klijent na temelju toga može utvrditi koja su proširenja protokola odbijena.

Najamnik se parsira prema sljedećem prioritetu:

1. `<tenant>.domain` iz TLS SNI-ja;
2. `options -c tenant=...` ili `-c anydb.tenant=...`;
3. složeno ime uloge `<role>@<tenant>`;
4. zadani najamnik za konfiguraciju s jednim najamnikom ili ugrađenu implementaciju.

`EngineAuthSpi` prema `(tenant_id, name)` vraća izolirane uloge, baze podataka i gornje granice isteka vremena za najamnika; zatim provjerava `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` i, ako je ograničenje prekoračeno, vraća `53300`.

Za autentifikaciju uvijek se koristi SCRAM-SHA-256, a provjerava se potpis iz `TenantRole.credential` uloge. Ako je `rolvaliduntil` uloge (`TenantRole.valid_until_us`) istekao, prijava se također odbija s `28P01`, pa klijent ne može razlikovati pogrešnu lozinku od isteklih vjerodajnica. Nakon uspješne prijave redoslijedom iz PG-a 19 šalju se `server_version=19.0`, `server_version_num=190000`, kodiranje, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` i `is_superuser`, a zatim `BackendKeyData` i prvi `ReadyForQuery`.

`SessionIdentity` jednom se zapisuje tijekom autentifikacije, a `Rc<SessionIdentity>` dijeli se između aktivne sesije i zadržane veze; naziv baze podataka u njemu naveden je bez prefiksa i podudara se s `pg_database.datname` u katalogu.

## Protokol upita

Jednostavni upiti razdvajaju se prema točkama s zarezom na najvišoj razini, pri čemu se za razdvajanje koristi leksikalizator `anydb_parser`, pa se točke s zarezom unutar navodnika, dolarskih referenci, komentara i izmjenjenih nizova neće pogrešno razdvojiti. Pogreška u jednoj naredbi zaustavlja izvršavanje svih sljedećih.

Prošireni upiti podržavaju `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` i `Sync`. Nakon pogreške poruke se zanemaruju sve do `Sync`; ako `Execute` dosegne `max_row`, vraća se `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` izvan bloka transakcije vraća `25001`, dok unutar transakcije predaje izvršitelju povezivanje snimka cijelog klastera.

## Razdvajanje replikacije

`replication=database` veza se ne prebacuje u cijelosti sloju replikacije. Svaki jednostavni dio upita prvo se provjerava je li replikacijska naredba: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` i sl. ulaze u `ReplHandlerSpi`, ostali i dalje ostaju SQL. Ista veza može redom izvršiti `BEGIN`, `COPY ... TO STDOUT` i `START_REPLICATION`, radi prilagodbe `CreateSubscription` i tablesync u PG 19.

Tok koji vraća `START_REPLICATION` kodira se kao `CopyBothResponse`, `CopyData`, `CopyDone` i `CommandComplete`, uz istodobno čitanje `StandbyStatusUpdate` koje šalje kraj pretplatitelja.

## Vremensko ograničenje

Svih pet GUC-ova izračunava `EffectiveTimeout::resolve(session, tenant, database, role)`, pri čemu svaka razina uzima najmanju netipkovanu vrijednost. `0` označava samo da ta razina nije postavljena i ne može onemogućiti gornju granicu; ne postoji globalna strogra granica tijekom izvršavanja.

| GUC | SQLSTATE | Razina |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, vrijeme se računa samo tijekom stvarnog čekanja na zaključavanje; pri istovremenom isteku s instrukcijom ima prednost |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Vremensko ograničenje, otkazivanje i prekid najprije pokreću `AbortToken`, zatim se poziva `abort_and_rollback()` radi oslobađanja pesimističkih zaključavanja i nepotvrđenih transakcija.

Gornje granice za najamnika, bazu podataka i ulogu zapisuju se pri prijavi u nepromjenjivi `SessionIdentity`; nakon svake naredbe `SET` ponovno se izračunavaju prema tim granicama. Autentificirana veza mora se ponovno prijaviti da bi prepoznala naknadno snižene granice metapodataka.

Sesija izlaže i `anydb.on_conflict_defer_autoid` (zadano `on`), na koji se izravno odgovara putem `SET`, `SHOW` i `RESET`.

## Neaktivne veze

Sesija se dehidrira kada je u stanju `ReadyForQuery('I')` te su čitački i ispisni međuspremnici prazni:

- utičnica se zajedno sa sažetim `PgIdleSession` spremi u `anydb_net::IdleConnPool`; struktura ima gornju granicu 112 bajtova, a podatke o autentifikaciji dijeli `Rc<SessionIdentity>` bez kopiranja identiteta;
- spremljena veza ne zadržava zadatke izvršitelja, tajmere ni aktivna odjavljivanja; u `IdleCancel` zadržava samo izvor prekida i ključ fiksne duljine;
- `GucDelta` i `PrepTable` drže se putem `Box` prema potrebi; tijekom dubokog mirovanja serializiraju se u `DehydratedOverlay`, a pri obnovi ponovno se dekodiraju;
- svaku sekundu provodi se gruba provjera koja izvršava `idle_session_timeout`; nakon pogotka veza se ponovno preuzima i šalje `FATAL 57P05`;
- Kada veza ponovno postane čitljiva, preuzima se iz skupa neaktivnih veza, ponovno se otvara izvršitelj, obnavljaju GUC-ovi i imenovane pripremljene instrukcije te se nastavlja obrada poruka. Put preuzimanja i zatvaranja i dalje koristi `StreamCfg` slušatelja, bez vraćanja na zadane postavke.

Lokalne utičnice nemaju put spremanja, pa se `ServerCfg.idle_park` za njih automatski isključuje, a sesija ostaje aktivna.

## Otkazivanje

Aktivne veze u `CancelRegistry` pohranjuju MAC fiksne duljine za ključ. Protokol 3.0 koristi ključ od 4 bajta, protokol 3.2 koristi izvedeni ključ od 16 bajtova; sve provjere izvode se u konstantnom vremenu.

Neaktivne veze ne zadržavaju stavku u `CancelRegistry`, već samo stavku spremanja koja sadrži izvor prekida i ključ fiksne duljine: nakon pristizanja `CancelRequest` ključ se ponovno izvodi na temelju `pid`, `conn_epoch` i verzije protokola te uspoređuje. Otkazivanje se putem `CancelHub` dostavlja jezgri kojoj veza pripada i budi čekajuću instrukciju; spremljena veza pri sljedećoj provjeri prima `57014` i zatvara se.

## Sigurnost prijenosa

- `Disabled`: nema certifikata, `SSLRequest` vraća `N`, prihvaća se otvoreni tekst.
- `Allow`: isti slušatelj istodobno prihvaća otvoreni tekst i TLS; podržava početni znak `0x16` izravnog TLS-a u PG 17 kao i TLS offloading u jezgri.
- `Require`: pokretanje otvorenim tekstom vraća `28000`; `require_tls` najamnika također vraća `28000`.

SNI prenosi integrator prijenosa tijekom `serve_conn`. Trenutačni slušatelji u `pg/net` ne izlažu SNI; produkcijski ulazni bodovi usmjeravaju putem zadanog najamnika ili `options`/kombiniranog imena uloge; u testovima SNI se izravno prenosi i nadjačava prioritete.

## Testiranje

Integracijski testovi koriste stvarne TCP i TLS veze preko povratne petlje te implementiraju simulirane izvršitelje za tri SPI-ja:

- pokretanje, nagli dolazak parametara, `user@tenant`, `options`, SNI, SCRAM i `28P01`;
- zaustavljanje pri pogrešci tijekom više instrukcija, potpuna polja `ErrorResponse`, stanje proširenog upita `'E'` i oporavak putem `Sync`, `PortalSuspended`;
- miješanje SQL-a i replikacijskih naredbi na istoj vezi s `replication=database`;
- svih pet vremenskih ograničenja, gornje granice najamnika i zaobilaženje nulte vrijednosti, zatvaranje putem FATAL-a;
- dva puta za `CancelRequest` – aktivni i spremljeni, pogrešan ključ, verzije 3.0 i 3.2;
- spremanje i preuzimanje u `IdleTcpSet`, obnova GUC-ova i pripremljenih instrukcija, serializacija stranice dubokog mirovanja;
- nadogradnja na TLS, izravan TLS i vraćanje `N` u `Disabled`.

Pokretanje:

```text
cargo nextest run -p anydb_pg_server
```
