# anydb_pg_server

anydb PostgreSQL 19 sesijų būsenos mašina: autentifikacija ir prisijungimas, SQL ir replikacijos protokolų šakojimas, penkių tipų laiko limitai, neaktyvių jungčių laikymas.

## Kokią problemą tai sprendžia

`pg/net` atsako tik už baitų siuntimą ir priėmimą bei TLS rankos mostus, o variklis atskleidžia tik SQL ir replikacijos sąsajas; tarp jų dar trūksta vieno protokolo būsenų mašinos sluoksnio. Šis modulis jį papildo: jis `StartupMessage` išskaido į prisijungimo užklausą, organizacijos maršrutizavimo metu atlieka SCRAM-SHA-256 autentifikaciją, o vėlesnius pranešimus pagal sintaksę nukreipia į `SqlSessionSpi` arba `ReplHandlerSpi`.

Sesija visą laiką lieka tame `hio` branduolyje, kuriame buvo priimta jungtis. Paleidimo metu nėra tarpbranduolinių spynų, atominių skaičių ar bendros sesijos būsenos; neaktyvioje jungtyje neišsaugomi net užduotys ar laikmačiai.

## Architektūra

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> organizacijos, duomenų bazių ir vaidmenų metaduomenys
      |
      +-- SqlSessionSpi      paprastosios užklausos, išplėstinės užklausos, vykdymas ir atšaukimas
      +-- ReplHandlerSpi     replication=database komandos ir CopyBoth srautai
```

`Server<S, R, A>` parametrizuoja tris SPI: `S` vykdo SQL, `R` tvarko replikaciją, o `A` išskaido prisijungimo metaduomenis ir tikrina jungčių limitus. Be to, `SessionOpenSpi` po sėkmingos autentifikacijos sukuria `S` ir `R` egzempliorius.

`Server::stat()` grąžina šio branduolio `ServerStat`, kuriame `active()` nurodo registruotų sesijų skaičių, o `idle()` – laikomų jungčių skaičių; abu yra `Cell` skaitikliai, todėl tame pačiame reaktoriuje veikianti valdymo dalis juos gali skaityti tiesiogiai.

## Sklandus sustabdymas

Gavus `stop` signalą, priėmimo užduotis baigiasi, o `Server::run` atlieka veiksmus iš eilės:

1. paima kiekvieną jungtį iš neaktyvių jungčių lentelės, nusiunčia `FATAL 57P01` (`terminating connection due to administrator command`), tada ją uždaro ir atleidžia lizdą;
2. laukia iki `ServerCfg::shutdown_grace` (numatytasis – 30 sekundžių), kol aktyvios sesijos baigs veiksmus;
3. pasibaigus laiko limitui, visoms dar registruotoms sesijoms iškviečia `CancelRegistry::abort_all`, kad vykdytojai atšauktų operacijas;
4. sesijos, laukiančios tarp dviejų kadrų, taip pat stebi nutraukimo žetoną, todėl sustabdymas arba atšaukimas gali pažadinti skaitymą ir pirmiausia atšaukti operacijas; vis dar užblokuotas sesijas atšaukia užduoties valdytojas, kad sustabdymas nevyktų neribotą laiką.

## Naudojimas

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Kiekviename branduolyje sukuriamas vieną kartą; CancelCfg neprivalomas ir naudojamas tarpbranduolinėms CancelRequest užklausoms.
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
  // listener konfigūruojamas ir pririšamas kvičėjo naudojant net; žr. examples ir integracinius testus.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` paverčia `Disabled` į „jokių sertifikatų, o atsakymas į `SSLRequest` – N", o `Require` atmetimą atidėlioja iki paleidimo paketo etapo, todėl klientui galima grąžinti `28000` užuot iškart nutraukus jungtį.

## Paleidimas ir prisijungimas

`StartupMessage` palaiko `user`, `database`, `options`, `org` ir `replication=database`.

Pagrindinis versija privalo būti 3; jei antrinis versija didesnė už 3.2, grįžtama prie 3.2 ir pirmiausia nusiunčiamas `NegotiateProtocolVersion`. Nežinomi paleidimo parametrai, pradedantys `_pq_.`, taip pat perduodami per šį pranešimą, kad klientas galėtų nustatyti, kurios protokolo plėtros nepriimtos.

Organizacijos šaltinis aiškinamas pagal prioritetą:

1. TLS SNI `<org>.domain`;
2. `options -c org=...` arba `-c anydb.org=...`;
3. sudėtinis vaidmens vardas `<role>@<org>`;
4. numatytasis organizacijos pavadinimas vienoje organizacijoje arba integruotame diegime.

`EngineAuthSpi` pagal `(org_id, name)` grąžina organizacijos izoliuotus vaidmenis, duomenų bazes ir didžiausius laukimo laikus; vėliau patikrinama `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)`, o viršijus šią ribą grąžinama `53300`.

Autentifikacijai visada naudojamas SCRAM-SHA-256, o patikrinimo duomenys gaunami iš vaidmens `OrgRole.credential`. Pasibaigus vaidmens `rolvaliduntil` (`OrgRole.valid_until_us`), prisijungimas taip pat atmetamas su `28P01`, todėl klientas negali pagal tai atskirti neteisingo slaptažodžio nuo pasibaigusio kredencialo. Sėkmingai autentifikavus, PG 19 seka siunčiami `server_version=19.0`, `server_version_num=190000`, kodavimas, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` ir `is_superuser`, o paskui – `BackendKeyData` ir pirmasis `ReadyForQuery`.

`SessionIdentity` užrašomas vieną kartą autentifikacijos metu, o aktyvioje sesijoje ir laikomoje jungtyje dalijamas kaip `Rc<SessionIdentity>`; jame nurodytas duomenų bazės vardas yra paprastas vardas, atitinkantis kataloge esantį `pg_database.datname`.

## Užklausų protokolas

Paprastosios užklausos skaidomos pagal viršutinio lygio kabliataškius naudojant `anydb_parser` leksiką, todėl kabutėse, dolerio nuorodose, komentaruose ir escape stringuose esantys kabliataškiai nėra klaidingai suskaidomi. Kilus klaidai, tolesnės instrukcijos netykdomos.

Išplėstinės užklausos palaiko `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` ir `Sync`. Kilus klaidai, pranešimai ignoruojami iki `Sync`; jei `Execute` pasiekia `max_row`, grąžinama `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` už transakcijos bloko ribų grąžina `25001`, o transakcijos viduje perduoda vykdytojui užklausą susieti viso klasterio momentinę nuotrauką.

## Replikacijos srautų atskyrimas

`replication=database` jungtis neperduodama visiškai replikacijos sluoksniui. Kiekvienas paprastos užklausos fragmentas pirmiausia patikrinamas, ar tai replikacijos komanda: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` ir panašios patenka į `ReplHandlerSpi`, o kitos lieka SQL. Ta pačia jungtimi galima iš eilės vykdyti `BEGIN`, `COPY ... TO STDOUT` ir `START_REPLICATION`, pritaikant PG 19 `CreateSubscription` bei tablesync.

`START_REPLICATION` grąžinamas srautas koduojamas pagal `CopyBothResponse`, `CopyData`, `CopyDone` ir `CommandComplete`, tuo pačiu metu nuskaitant iš prenumeruotojo pusės gaunamus `StandbyStatusUpdate`.

## Laiko limitas

Visi penki GUC apskaičiuojami naudojant `EffectiveTimeout::resolve(session, org, database, role)`, kiekviename sluoksnyje parenkant mažiausią nenulinę vertę. `0` reiškia tik tai, kad atitinkamas sluoksnis nenustatytas, todėl negali išjungti aukštesnio sluoksnio ribos; bendros vykdymo metu tvirtos viršutinės ribos nėra.

| GUC | SQLSTATE | Lygis |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, laikas skaičiuojamas tik realiai laukiant užrakto; pasibaigus terminui kartu su instrukcija, pirmenybė teikiama jam |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Pasibaigus laikui, atšaukus veiksmą arba atjungus ryšį, pirmiausia suaktyvinamas `AbortToken`, tada kviečiamas `abort_and_rollback()`, atleidžiant pesimistinius užraktus ir nepatvirtintas transakcijas.

Organizacijos, duomenų bazės ir vaidmens ribos prisijungimo metu įrašomos į nekintamą `SessionIdentity`; kiekvieną kartą atlikus `SET` jos iš naujo apskaičiuojamos pagal šias ribas. Jei autentifikuota jungtis turi pastebėti vėliau sumažintas metaduomenų ribas, reikia prisijungti iš naujo.

Sesija taip pat atidengia `anydb.on_conflict_defer_autoid` (numatytoji reikšmė – `on`), į kurį tiesiogiai atsakoma naudojant `SET`, `SHOW` ir `RESET`.

## Neaktyvios jungtys

Sesija dehidratuojama, kai gaunamas `ReadyForQuery('I')` ir skaitymo bei rašymo buferiai yra tušti:

- soketas kartu su kompaktišku `PgIdleSession` sustabdomas `anydb_net::IdleConnPool`; šios struktūros dydis neviršija 112 baitų, o autentiﬁkacijos informacija bendrinama naudojant `Rc<SessionIdentity>`, tapatybė nekopiavama;
- sustabdyta jungtis neišsaugo vykdytojo užduočių, laikmačių ar aktyvių atšaukimų registracijos; `IdleCancel` išsaugomas tik nutraukimo šaltinis ir fiksuoto ilgio raktas;
- `GucDelta` ir `PrepTable` pagal poreikį laikomi naudojant `Box`; giliai miegant jie serializuojami į `DehydratedOverlay`, o atkuriant – dekoduojami;
- kartą per sekundę atliekamas grubus nuskaitymas, vykdomas `idle_session_timeout`; radus atitikimą, jungtis atgaunama ir nusiunčiama `FATAL 57P05`;
- jungkiai vėl tapus skaitomai, ji atgaunama iš neaktyvių jungčių rinkinio, iš naujo atidaromas vykdytojas, atkuriama GUC ir pavadinimais pažymėtos parengtosios instrukcijos, tada tęsiamas pranešimų apdorojimas. Atgaunant ir uždarius, naudojamas klausytojo `StreamCfg`, prie numatytosios konfigūracijos nebegrįžtama.

lokalusis soketas neturi stabilizavimo kelio, todėl `ServerCfg.idle_park` jam automatiškai išjungiamas, o sesija išlieka aktyvi.

## Atšaukimas

aktyvi jungtis `CancelRegistry` saugo fiksuoto ilgio raktų MAC. 3.0 protokole naudojamas 4 baitų raktas, o 3.2 protokole – iš jo išvestas 16 baitų raktas; patikra visada atliekama pastoviu laiku.

neaktyvi jungtis neišsaugo `CancelRegistry` įrašo, o tik stabilizavimo įrašą su nutraukimo šaltiniu ir fiksuoto ilgio raktu: gavus `CancelRequest`, raktas iš naujo išvedamas pagal `pid`, `conn_epoch` ir protokolo versiją bei palyginamas. Atšaukimas per `CancelHub` perduodamas jungčiai priklausančiam branduoliui, pažadinant laukiančią instrukciją; stabilizuota jungtis per kitą nuskaitymą gauna `57014` ir užsidaro.

## Saugus perdavimas

- `Disabled`: sertifikatų nėra, `SSLRequest` atsako `N` ir priimamas nešifruotas tekstas.
- `Allow`: tas pats klausytojas vienu metu priima nešifruotą tekstą ir TLS, palaikydamas PG 17 tiesioginį TLS su `0x16` pradžios ženklu bei branduolio TLS atjungimą.
- `Require`: paleidimas nešifruotu tekstu grąžina `28000`; organizacijos `require_tls` taip pat grąžina `28000`.

SNI perduoda ryšio priėmimo komponentas, vykdydamas `serve_conn`. Dabartinis `pg/net` klausytojas SNI neatskleidžia; gamybos prieigos taškai maršrutizavimui naudoja numatytąją organizaciją arba `options`/sudėtinį vaidmens vardą; testuose SNI perduodamas tiesiogiai, pakeičiant prioritetų tvarką.

## Testavimas

integruotajame teste naudojami tikri kilpiniai TCP ir TLS ryšiai, taip pat imituojami trijų SPI vykdytojai:

- paleidimas, parametrų staigūs pokyčiai, `user@org`, `options`, SNI, SCRAM ir `28P01`;
- kelių instrukcijų sustabdymas dėl klaidos, visi `ErrorResponse` laukai, išplėstinės užklausos `'E'` būsena ir `Sync` atkūrimas, `PortalSuspended`;
- `replication=database` toje pačioje jungtyje mišo SQL ir replikacijos komandas;
- penki laukimo laikai, organizacijos ribos ir nulinės vertės apeinimas, FATAL užvertimas;
- aktyviojo ir stabilizuoto `CancelRequest` keliai, klaidingas raktas, 3.0 ir 3.2;
- `IdleTcpSet` stabilizavimas ir atgaunimas, GUC bei parengtųjų instrukcijų atkūrimas, giliai miegančio puslapio serializavimas;
- TLS atnaujinimas, tiesioginis TLS ir `Disabled` atsakas `N`.

Paleidimas:

```text
cargo nextest run -p anydb_pg_server
```
