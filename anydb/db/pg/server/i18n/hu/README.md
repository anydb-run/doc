# anydb_pg_server

Az anydb PostgreSQL 19-es munkamenet-állapotgépe: hitelesített bejelentkezés, SQL- és replikációs protokollok szétválasztása, öt típusú időtúllépés, üres csatlakozások leparkolása.

## Milyen problémát old meg?

A `pg/net` kizárólag a bájtok küldéséért és fogadásáért, valamint a TLS-egyeztetésért felelős; a motor kizárólag SQL- és replikációs interfészeket kínál, a kettő között pedig még hiányzik egy protokoll-állapotgép. Ez a crate pótolja ezt a réteget: a `StartupMessage`-t bejelentkezési kérelmmé elemzi, a bérlői útválasztás után elvégzi a SCRAM-SHA-256 hitelesítést, majd a következő csomagokat szintaxisuk alapján a `SqlSessionSpi` vagy a `ReplHandlerSpi` felé irányítja.

A munkamenet végig azon az `hio`-magon marad, amelyen a csatlakozást elfogadta. Futás közben nincs magok közötti zár, atomi változó vagy megosztott munkamenet-állapot; az üres csatlakozásokhoz még feladat vagy időzítő sem tartozik.

## Architektúra

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> bérlői, adatbázis- és szerepkör-metadatok
      |
      +-- SqlSessionSpi      egyszerű lekérdezések, kiterjesztett lekérdezések, végrehajtás és visszaállítás
      +-- ReplHandlerSpi     replication=database parancsok és CopyBoth-folyamok
```

A `Server<S, R, A>` három generikus SPI-t használ: `S` végrehajtja az SQL-t, `R` kezeli a replikációt, `A` pedig elemzi a bejelentkezési metadatákat és ellenőrzi a csatlakozási kvótákat. A `SessionOpenSpi` a sikeres hitelesítés után létrehozza az `S`- és `R` példányokat.

A `Server::stat()` a jelenlegi mag `ServerStat`-jét adja vissza, amelyben az `active()` a regisztrált munkamenetek, az `idle()` pedig a leparkolt csatlakozások számát jelzi; mindkettő `Cell`-számláló, így az ugyanazon a reaktoron futó kezelőoldal közvetlenül olvashatja őket.

## Zökkenőmentes leállítás

Amikor a `stop` beüt, a fogadó feladat kilép; a `Server::run` sorrendben a következőket hajtja végre:

1. kivesz minden csatlakozást az üres csatlakozások táblázatából, elküldi a `FATAL 57P01` („terminating connection due to administrator command") üzenetet, majd bezárja őket és felszabadítja a rések;
2. a `ServerCfg::shutdown_grace` (alapértelmezés szerint 30 másodperc) ideje alatt megvárja, amíg az aktív munkamenetek befejeződnek;
3. időtúllépés után a továbbra is regisztrált munkameneteknél meghívja a `CancelRegistry::abort_all` függvényt, hogy a végrehajtók visszaállítsák a tranzakciókat;
4. a munkamenetek két képkocka közötti várakozás közben is figyelik a megszakítási jelzőt, így a leállítás vagy a törlés ébresztheti fel őket az olvasáshoz, és előbb visszaállítják a tranzakciót; a továbbra is blokkolt munkameneteket a feladatkezelő törli, ezzel garantálva, hogy a leállítás ne várjon végtelenig.

## Használat

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Minden magon egyszer létrehozandó; a CancelCfg opcionális, és a magok közötti CancelRequest-ek kezelésére szolgál.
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
  // A listenert a hívó fél hálózati beállítással köti; lásd az examples mappát és az integrációs teszteket.
  let _ = (server, listener, open);
}
```

A `ServerCfg::listener_cfg` a `Disabled` értéket „tanúsztvány nélkül, az `SSLRequest`-re `N`-nel válaszolva" módra alakítja; a `Require` elutasítását pedig a csatlakozási csomag szakaszáig halasztja, így a kliensnek `28000`-et küldhet, ahelyett, hogy közvetlenül megszakítaná a kapcsolatot.

## Indítás és bejelentkezés

A `StartupMessage` támogatja a `user`, `database`, `options`, `tenant` és `replication=database` paramétereket.

A fő verziónak 3-nak kell lennie; ha a mellékverzió 3.2-nél magasabb, 3.2-re esik vissza, és először elküldi a `NegotiateProtocolVersion` üzenetet. Az `_pq_.` előtaggal rendelkező ismeretlen indítási paramétereket szintén ezen az üzeneten keresztül jelzi vissza, a kliens ebből megállapíthatja, mely protokollbővítményeket nem fogadta el.

A bérlő forrásai prioritás szerint:

1. TLS SNI esetén a `<tenant>.domain`;
2. `options -c tenant=...` vagy `-c anydb.tenant=...`;
3. a `<role>@<tenant>` összetett szerepkörnév;
4. egyetlen bérlős vagy beágyazott telepítési konfiguráció esetén a véletlen bérlő.

A `EngineAuthSpi` a `(tenant_id, name)` alapján visszaadja a bérlőszintén elkülönített szerepkört, adatbázist és időkorlátokat; ezután ellenőrzi a `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` értéket, túllépés esetén `53300`-at visszaadva utasítja el a kapcsolatot.

A hitelesítéshez mindig SCRAM-SHA-256 használatos; a névjegyzék a szerepkör `TenantRole.credential` mezőjéből származik. Ha a szerepkör `rolvaliduntil` mezője (`TenantRole.valid_until_us`) lejárt, szintén `28P01` hibával utasítja el a kapcsolatot, így a kliens nem tudja megkülönböztetni a rossz jelszót a lejárt hitelesítőadattól. Sikeres hitelesítés után a PG 19 sorrendjében elküldi a `server_version=19.0`, `server_version_num=190000`, a kódolást, a `DateStyle`-t, az `TimeZone`-t, az `integer_datetimes`-t, a `standard_conforming_strings`-t és az `is_superuser`-t, majd a `BackendKeyData`-t és az első `ReadyForQuery` üzenetet.

A `SessionIdentity` a hitelesítéskor egyszer kerül kiírásra, majd `Rc<SessionIdentity>` formájában megosztják az aktív és a leparkolt munkamenetek között; az adatbázisneve csupán a név, megegyezik a könyvtárban található `pg_database.datname` értékével.

## Lekérdezési protokoll

Az egyszerű lekérdezéseket a felső szintű pontosvesszők szerint bontja szét; ehhez az `anydb_parser` szavalogizálóját használja, így az idézőjelekben, dollárrefenciákban, megjegyzésekben és escape-sztringekben szereplő pontosvesszők nem okoznak téves felbontást. Egyetlen hiba esetén a további utasítások végrehajtása leáll.

Az kiterjesztett lekérdezések támogatják a `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` és `Sync` műveleteket. Hiba esetén az üzeneteket figyelmen kívül hagyja egészen a `Sync`-ig; ha az `Execute` eléri a `max_row` értéket, `PortalSuspended`-et küld vissza.

A `SET TRANSACTION SNAPSHOT '<id>'` tranzakciós blokon kívül `25001`-et visszaadva utasítja el a kérést, tranzakción belül pedig átadja a végrehajtónak, hogy kapcsolja össze a teljes klaszter pillanatképével.

## Replikációs szétválasztás

Az `replication=database` kapcsolatot nem adjuk át teljes egészében a replikációs rétegnek. Minden egyszerű lekérdezési fragmentumot először az ellenőrizzük, hogy replikációs parancs-e: az `IDENTIFY_SYSTEM`, a `CREATE_REPLICATION_SLOT`, a `START_REPLICATION` stb. a `ReplHandlerSpi`-be kerül, a többi továbbra is SQL marad. Ugyanazon a kapcsolaton egymásafterra végrehajtható a `BEGIN`, a `COPY ... TO STDOUT` és a `START_REPLICATION`, így támogatva a PG 19 `CreateSubscription`-ját és a tablesyncot.

A `START_REPLICATION` által visszaadott áramlás `CopyBothResponse`, `CopyData`, `CopyDone` és `CommandComplete` kódolással jelenik meg, miközben az előfizető oldalról érkező `StandbyStatusUpdate` üzeneteket is beolvasjuk.

## Időtúllépés

Mindegyik GUC-ot az `EffectiveTimeout::resolve(session, tenant, database, role)` számítja ki; minden réteg a legkisebb, nem nulla értéket veszi. A `0` csak azt jelenti, hogy az adott réteg nem lett beállítva, és nem kapcsolhatja ki a felette lévő réteg felső korlátját; globális futásidejű kemény korlát nincs.

| GUC | SQLSTATE | Szint |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, csak a tényleges zárolási várakozás idején mér; ha egy időben jár le az utasítás időkorlátja, ez élvez priorité |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Az időtúllépés, a törlés és a kapcsolat megszakítása esetén mindhárom előbb `AbortToken`-t vált ki, majd `abort_and_rollback()` hívásával felszabadítja a pesszimista zárolásokat és a be nem fejezett tranzakciókat.

A bérlő, az adatbázis és a szerepkör felső korlátjait a bejelentkezéskor a módosíthatatlan `SessionIdentity`-be írjuk; minden `SET` után ezeket a korlátakat figyelembe véve számoljuk újra az értékeket. A már hitelesített kapcsolatok az utólag csökkentett metaadat-korlátok észleléséhez újra bejelentkezést igényelnek.

A munkamenet továbbá elérhetővé teszi az `anydb.on_conflict_defer_autoid` paramétert (alapértelmezés szerint `on`), amelyet a `SET`, `SHOW` és `RESET` közvetlenül válaszol.

## Inaktív kapcsolatok

A munkamenet akkor hidratálódik, amikor `ReadyForQuery('I')` állapotban van és az olvasási-írási pufferek üresek:

- A socketet és a tömör `PgIdleSession`-t együtt parkoljuk az `anydb_net::IdleConnPool`-ba; a struktúra mérete legfeljebb 112 bájt, a hitelesítési adatokat `Rc<SessionIdentity>`-vel osztjuk meg, a személyazonosság nem kerül másolásra;
- A parkolt kapcsolatok nem tartanak meg futtatófeladatokat, időzítőket vagy aktív törlési bejegyzéseket; az `IdleCancel`-ban csak a megszakítási forrást és egy rögzített hosszúságú kulcsot őrizzük;
- A `GucDelta` és a `PrepTable` `Box`-ban kerül tárolásra igény szerint; mély alvás esetén `DehydratedOverlay` formátumba sorosítjuk, visszaállításnál pedig dekódoljuk;
- Másodpercenkénti durva átvizsgálás hajtja végre az `idle_session_timeout` eljárást; találat esetén a kapcsolatot visszaveszük és `FATAL 57P05` üzenetet küldünk;
- Amikor a kapcsolat ismét olvasható, az inaktív halmazból visszaveszük, újraindítjuk a futtatót, visszaállítjuk a GUC-eket és a nevesített előkészített utasításokat, majd folytatjuk az üzenetek feldolgozását. A visszavétel és a bezárás útvonala a figyelő `StreamCfg`-jét használja, nem tér vissza az alapértelmezett konfigurációra.

A helyi socketeknél nincs parkolási útvonal, ezért a `ServerCfg.idle_park` rájuk automatikusan kikapcsol, a munkamenetek pedig aktívak maradnak.

## Törlés

Az aktív kapcsolatok a `CancelRegistry`-ben tárolják a kulcs rögzített hosszúságú MAC-ét. A 3.0-s protokoll 4 bájtos kulcsot, a 3.2-s protokoll származtatott 16 bájtos kulcsot használ; a ellenőrzés mindkét esetben konstans időben történik.

Az inaktív kapcsolatok nem tartanak `CancelRegistry`-bejegyzést, csak egy parkolt elemet, amely a megszakítási forrást és egy rögzített hosszúságú kulcsot tartalmazza: ha `CancelRequest` érkezik, a `pid`, a `conn_epoch` és a protokollverzió alapján újra levezetjük és összehasonlítjuk. A törlést a `CancelHub` továbbítja a kapcsolathoz tartozó magra, felébresztve a várakozó utasítást; a parkolt kapcsolatok a következő átvizsgáláskor `57014` üzenetet kapnak és bezáródnak.

## Adatátviteli biztonság

- `Disabled`: nincs tanúsítvány, az `SSLRequest`-re `N`-nel válaszolunk, a tisztaszöveg elfogadott.
- `Allow`: ugyanaz a figyelő egyszerre fogad tisztaszöveget és TLS-t; támogatja a PG 17 közvetlen TLS-ének `0x16`-cal kezdődő kezdeményezését és a kernel TLS-leterhelés-mentesítését.
- `Require`: tisztaszöveges indításkor `28000`-at adunk vissza; a bérlő `require_tls` beállítása szintén `28000`-val válaszol.

Az SNI-t az adatátvitelt integráló oldalség adja át a `serve_conn` hívásakor. A `pg/net` jelenlegi figyelője nem teszi elérhetővé az SNI-t; a termelési belépési pontok az alapértelmezett bérlőt vagy az `options`/összetett szerepkörnevet használják az útválasztáshoz; a tesztek közvetlenül adják át az SNI-t a prioritás felülírásához.

## Tesztelés

Az integrációs tesztek valódi loopback TCP- és TLS-kapcsolatokat használnak, és a három SPI-hez szimulált futtatót implementálnak:

- indítás, paraméterrobbanás, `user@tenant`, `options`, SNI, SCRAM és `28P01`;
- öbbutasításos hibaütközés utáni leállítás, a `ErrorResponse` teljes mezőhalmaza, kiterjesztett lekérdezés `'E'` állapota és `Sync`-alapú helyreállítás, `PortalSuspended`;
- `replication=database` esetén SQL- és replikációs parancsok keverése ugyanazon a kapcsolaton;
- az öt időtúllépés, a bérlői korlátok és a nullérték-megkerülés, FATAL-os bezárás;
- a `CancelRequest` aktív és parkolt útvonala, hibás kulcs, 3.0 és 3.2 protokoll;
- `IdleTcpSet` parkolás/visszavétel, GUC-ek és előkészített utasítások helyreállítása, mély alvás oldalsorítása;
- TLS-felfokozás, közvetlen TLS és `Disabled` esetén `N` válasz.

Futtatás:

```text
cargo nextest run -p anydb_pg_server
```
