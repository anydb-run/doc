# anydbd

Az `anydbd` az anydb szolgáltatásának démonfolyamata: `N` munkaerőmagon köti a PostgreSQL-hallgatókat, egy külön Infra-mag viszi a catalog CDC-t, a GC-t és a számlázást, egyúttal pedig a Prometheus-kezelőfelületet is biztosítja.

Olyan esetekre szól, amikor egyetlen gépen vagy konténerben több szervezet PostgreSQL-kompatibilis szolgáltatását kell futtatni. Minden munkamag saját `SO_REUSEPORT`-hallgatójához van kötve, nincs központi ütemező; minden munkamenet csak egy maghoz tartozik.

A valódi klaster indításakor a `server::run_topology` fut: az `anydb::run_topology` létrehozza az `N + 1`-es kötési topológiát (Infra-mag + munkamagok), minden munkamag saját hallgatójához kötődik, az első munkamag pedig egyúttal a kezelőfelületet is kiszolgálja.

Több motorfunkció egyidejű engedélyezésekor ugyanaz a munkaerőmag a PostgreSQL-hallgatóhoz való csatlakozás mellett az `EngineModuleSpi` leíró alapján az egyéb motorokhoz is hozzárendeli az alapértelmezett portokat (MariaDB: `3306`, Oracle: `1521`, Valkey: `6379`), és minden protokoll ugyanazt az `hio` eseményhurokot osztja meg. A nem PostgreSQL-motorok protokollkezelését később kapcsolják be az őket kezelő szolgáltatási crate-ok; a jelenlegi összeállítás a hallgatásért, a munkaerőmagok számáért és a tisztaságos leállásért felelős.

A `pg` funkció egyszerre engedélyezi a Wire-szolgáltatást és a kezelőfelületet; ha csak a `mariadb`, az `oracle` vagy a `valkey` van engedélyezve, a `serve` kizárólag az adott motor alapértelmezett portjához kapcsolódik, a kezelőfelület pedig nem érhető el. Az egyes funkciók egymástól függetlenül fordíthatók le, és nem vonják be a kapcsolódó protokollveremeket.

## Szervezetkezelés és számítási csoportok

A dedikált telepítésnél az `ANYDB_VALKEY_PLANE=sys` beállítással megnyitható a szervezeti könyvtár, vagy `usage` értékre állítva elérhetővé tehető az adott szervezet felhasználási adatainak lekérdezése. A két funkciót külön telepítve, egymástól független kulcsterülettel és hitelesítőadatokkal kell használni. Indításkor kötelező megadni az `ANYDB_VALKEY_PASSWORD` értéket. Ha nincs megadva felhasználási cél, a közönséges hallgató nem kínál ezeket a parancsokat. A `SELECT` nem használható a cél váltására. További részletek: [Kezelőfelület](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

A szervezet inaktív státuszát a rendszerkulcsterületen tárolják. Amikor a PostgreSQL-könyvtár és a rendszerkönyvtár külön van, a munkacsomópontok külön előfizetnek a szervezeti metaadatokra, és saját ütemezésük szerint állítják helyre az előfizetést. A Valkey újrahasználja a rendszeres változásfolyamot. Az inaktiválás beküldése után a csomópontok csak az értesítés kézhezvétele után zárják meg a régi kapcsolatokat. A külön telepített kezelői és felhasználás-lekérdező fiókok jogosultságait külön vissza kell vonni.

A prototípus új szervezet- és adatbázis-nyilvántartási formátumot használ. A verzióváltáskor üres kulcsterületet kell használni, és újra kell inicializálni a számítási csoportokat, valamint a fiókjogosultságokat. A szolgáltatás nem migrálja automatikusan a régi adatokat.

Ha egyszerre van beállítva az `ANYDB_POLICY_SOCKET` és az `ANYDB_POLICY_PASSWORD`, a PostgreSQL- és Valkey-munkamagok helyi csatlakozófájl segítségével olvashatják a kezelői könyvtárat. Először az `anydb_admin::AdminExt::set_policy_password` paranccsal kell engedélyezni a szolgáltatás csakolvasási fiókját. Ha valamelyik változó hiányzik vagy üres, hiba keletkezik. Ha egyik sincs beállítva, a helyi alapértelmezett csoport kerül alkalmazásra, és egy kérés CPU-időkerete 1 másodperc.

Minden munkamag a szervezethez és a hozzá kötött felhasználókhoz tartozó időkorrót gyorsítótáraz. A nem kötött felhasználók az 1-es csakolvasási csoporthoz tartoznak. A platform a `group` hash-beállításához numerikus csoportazonosítókat használ, a szervezeti fiókok pedig csak olvashatóak. Az első olvasáskor a párhuzamos kéréseket egyesítik; gyorsítótáratalálat esetén nem kell várni a kezelői könyvtárra. Az aktív felhasználók esetében a gyorsítótár 2,5 másodperces megtelése után háttérfelújítás indul, 5 másodperc után pedig kötelező beleszerezni az új értéket. Az inaktív felhasználók nem indítanak lekérdezést.

A csoportos olvasás legfeljebb 2 másodpercig tartogat sorban; ez a várakozási idő nem számít bele az üzleti CPU-felhasználásba. Érvényes stratégia hiányában a végrehajtás visszautasítható, a PostgreSQL pedig visszavonja a megnyitott tranzakciókat. A már megkezdett kérések a korábbi keretüket használják tovább. A csoportbeállítás nem módosítja a könyvtár jogosultságait vagy a korábbi felhasználási adatokat.

## Egyéni bővítmények

A `ServerApp` alapértelmezés szerint betölti az aktuális funkciók által engedélyezett összes beépített kiterjesztést, amelyekhez további egyéni kiterjesztések is hozzáadhatók. Az állapotmentes bővítményeket a `with_auto_plugin` az indításkor automatikusan telepíti, míg a `with_plugin` csak regisztrálja a kiterjesztést, és a `CREATE EXTENSION` parancsra vár:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Egyéni bővítmény példája")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Az `Rc`, a `Cell` és hasonló, magon belüli állapotot kezelő bővítményekhez a `with_plugin_factory` vagy a `with_auto_plugin_factory` használható. A gyári zárlatot átadják a magok között, maga a bővítményinstancia pedig nem köteles `Send`-et megvalósítani; minden munkaerőmag újra létrehozza:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

A teljes példa megtalálható a `examples/custom_plugin.rs` fájlban.

A nem szükséges beépített kiterjesztések a `Cargo.toml` fájlban eltávolíthatók, miközben a szükséges motorfunkciók megmaradnak:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Csak az engedélyezett `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` vagy `hstore` kiterjesztések kerülnek be a fordításba; a nem engedélyezett kiterjesztések és függőségeik nem kerülnek bele a binárisba.

## Összeállítás és futtatás

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Először indítsa el a PD-t és a TiKV-t. A PD címét a `--pd-endpoint-li` kapcsolóval vagy a konfigurációs fájllal adja meg. A szolgáltatás a PD-n keresztül oldja fel a kulcsterületet, majd csatlakozik a TiKV-hoz. A kulcsterület első létrehozásakor engedélyezni kell a `--auto-create-keyspace` kapcsolót.

A folyamat `SIGTERM` vagy `SIGINT` jelekkel állítható le: a szolgáltatás ekkor megszűnik új kapcsolatokat fogadni, az inaktív kapcsolatok pedig `FATAL 57P01` hibaüzenet után bezáródnak; a továbbra is aktív munkamenetek legfeljebb `--shutdown-grace-ms` ideig várnak, majd időtúllépés esetén a megszakítási token segítségével visszavonják a műveleteket, és felszabadítják az erőforrásokat.

A `/metrics` oldal `anydb_conn{state="active"|"idle"}` értékei az egyes `ServerStat`-ekből származnak, és a jelenlegi munkamenetek, illetve a várakozó kapcsolatok számát tükrözik, nem pedig a végrehajtott utasítások számát.

### Hibakereső összeállítás

A munkaterületen az `anydb_srv` fejlesztési és tesztkörnyezeti összeállításai első szintű optimalizálást használnak, miközben megtartják a hibakeresési állításokat és a kivételbontást. Ez csökkenti a teljes protokollú összeállítás stack-unfolding táblázatát, így nem lép túl a macOS tömörített unwind-formátumának eltolástartományán.

A kiszolgáló az `cargo build -p anydb_srv --all-features --bin anydbd` paranccsal állítható össze, majd a `size -m target/debug/anydbd` paranccsal megtekinthető a `__eh_frame` mérete.

## Parancssori opciók

- `--config <PATH>`: betölti a `.nt` konfigurációs fájlt.
- `--keyspace <NAME>`: az API v2 keyspace-neve, alapértelmezés szerint `anydb`.
- `--keyspace-id <24-BIT>`: explicit keyspace-azonosító.
- `--auto-create-keyspace <true|false>`: ha a keyspace nem létezik, létrehozza a PD API v2 segítségével; alapértelmezés szerint engedélyezett, az explicit `false` felülírja az alapértelmezést.
- `--worker-core-cnt <N>`: az SQL-munkaerőmagok száma; ezen felül 1 Infra-mag is rendelkezésre áll.
- `--pin-cpu-li <0,2,4>`: explicit CPU-kötési lista.
- `--default-org-timeout <MS>`: a `CREATE ORG` létrehozási időszakára vonatkozó sablon; az alapértelmezett `0` érték korlátlan időt jelent.
- `--tls-mode <disabled|allow|require>`: a hálózati kommunikáció biztonsági módja; az explicit `disabled` értéket a tanúsítványok sem írják át `allow` értékre.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: a szerver tanúsítványa és privát kulcsa.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: a nem titkosított és a különálló TLS-hallgató címei; mindkettő egyidejűleg érvényes.
- `--admin-listen <ADDR>`: a kezelőfelület címe, alapértelmezés szerint `127.0.0.1:9187`.
- `--pg-port <PORT>`: a helyi socket fájlnevében használt port.
- `--uds-dir <DIR>`: a helyi socket-könyvtár; beállítása esetén további `.s.PGSQL.<port>` socketek hallgatása is bekapcsol.
- `--shutdown-grace-ms <MS>`: a leállás engedélyezett időtartama, alapértelmezés szerint `30000`.
- `--grpc-compression <none|gzip>`, valamint `--grpc-gzip-level`, `--grpc-compress-min-byte` és `--grpc-max-decode-byte`: TiKV gRPC-tömörítés.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` és `--autoid-ttl-ms`: AutoID-gyorsítótár.
- `--pd-endpoint-li <A,B>`: vesszővel elválasztott PD-címek.

A prioritás rögzített: parancssor > `.nt` fájl > beépített alapértelmezés.

## Konfigurációs fájl

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` és `autoid.max_entry` egyaránt használható, a kettő ekvivalens.

A `default_org_timeout` csak azt a létrehozási időszak-sablont befolyásolja, amelyet a `CREATE ORG` akkor használ, ha a felhasználó nem ad meg kifejezetten korlátot; nem futásidőbeli szigorú felső határ.

## Felhasználási adatok kötegelt írása

Az `usage.flush_interval_ms` határozza meg a háttérben a TiKV-be történő felhasználásírási intervallumot, alapértelmezés szerint 60 másodperc. A lekérdezések a számítási csoportok CPU-időkereteit valós időben ellenőrzik. A két beállítás egymástól független.

Az üzleti könyvtár a stabil felhasználóazonosítóknak megfelelően összesíti a szálak CPU-nanosekundumait, az azonosítatlan felhasználókat külön oszlopban tünteti fel. A tárolás az egyes folyamatok helyi nettó változása alapján történik; percenként ellenőrzik, hogy a változás elérte-e a 128 MB-ot, a fennmaradó részt pedig UTC szerinti egész óráig várják. A szervezeti könyvtár és a felhasználás-lekérdezésdedikált könyvtár nem kapcsolódik a számlázási sorhoz. A kezelőfelület szerepkörönként megjelenített diagnosztikai statisztikái már nem kerülnek a számlázási könyvtárba.

Ugyanaz a gyűjtő egyesíti az egyes szervezetek növekményeit, és az első beérkező adat után elkezdi az időzítést. A folyamatos lekérdezések nem halasztják el az elküldést. Inaktivitás esetén nem írnak adatbázis-felhasználási adatot; minden motor minden csomópontja csak egész órakor frissíti és küldi el az előrehaladást. Ha a kiírandó tételek száma eléri a kapacitás felét, ha kifejezetten frissítés történik, vagy a szolgáltatás normálisan leáll, előbb megpróbálják elküldeni az adatokat. Egy frissítés a célkulcsterület szerint tömbökre oszlik; hiba esetén ugyanazzal a csomagszámmal újra megpróbálják.

Az egyetlen eseményhurokban futó PostgreSQL-szolgáltatás 10 másodpercenként, szívverésként összegyűjti a növekményeket, és ellenőrzi, hogy lejárt-e az idő. Alapértelmezett beállítás mellett a szívverést éppen lekésett növekmény akár körülbelül 70 másodpercig is várhat az írás megkezdéséig. A többmagos szolgáltatás a növekmény beérkezésekor ébreszti fel a gyűjtőt.

Többmagos PostgreSQL leállásakor a szolgáltatás megvárja, amíg a munkamagok befejezik a munkát, és átveszi a hátralévő növekményeket. A Valkey az üzleti hallgatók elindulása előtt megvárja, hogy az író fél regisztráljon; normál leálláskor legfeljebb 1 másodpercig vár a sor kiürülésére. Időtúllépés esetén továbbra is megpróbálja elküldeni a már beérkezett adatokat, és megőrzi a hiányos jelentés állapotát. A folyamat rendellenes kilépésekor az el nem küldött növekmények elveszhetnek. A rövidebb intervallum csökkentheti a normál működés alatti kockázati időszakot, ugyanakkor növeli az írások számát.

## Adatbázisonkénti felhasználás közzététele

A megbízható háttérrendszer a `server::ledger::publish_database` függvényt hívja meg, átadva az üzleti kulcsterület felhasználás-tárolóját, a számlázási könyvtár csatlakozását, a könyvtár ellenőrzött megnyitási visszaigazolását és az `end_hour` értéket. Minden könyvtárat egyetlen közzétételi feladat kezel időrendben. A közönséges lekérdezések nem kapcsolódnak a számlázási könyvtárhoz.

- Az `end_hour` a statisztikába nem beleszámított záróóra. Az adatokat UTC naptári hónap szerint összesítik; a következő hónap első napjának éjfélje az előző hónap elszámolási időpontja.
- A csomópontok előrehaladását automatikusan leolvassák az üzleti motor TiKV-pillanatképéből. A regisztrálás alatt álló, aktív és hiányos jelentést tevő csomópontok egyaránt részt vesznek az ellenőrzésben. Ha a kérés záróideje meghaladja a leglassabb csomópont visszaigazolási idejét, a közzététel visszautasítható. A problémát a `TiKvUsageStore::source_progress` segítségével lehet kivizsgálni. A háttérbeli automatikus ütemezés és a hiányos jelentések javítása még nem került beépítésre.
- Az alapértelmezett felhasználók inaktív állapotukban is megőrzik a nullértéket. A nem hozzárendelt felhasználás külön, nulla felhasználóazonosítójú oszlopban jelenik meg. A teljes könyvtári összesítés és a részletek ugyanabból az olvasásból származnak, ezért nem számolhatók újra. Közzétételi hiba esetén először ugyanazzal a csomaggal próbálják meg újra.

A tároló gyökérkönyvtárában futtassa a `./app/admin/test.sh --ledger` parancsot. Szükség van Docker tesztképregre, `valkey-server`-re és `valkey-cli`-re. A `VALKEY_SERVER` környezeti változóval megadható a program elérési útja. A szkript ideiglenes TiKV- és Valkey-példányokat indít el, majd ellenőrzi a kétcsomópontos újrafuttatást, a hónapot átlépő kapacitást, a hiányzó jelentések elutasítását és a csakolvasásos lekérdezéseket, kilépéskor pedig eltávolítja őket. Ha megadja az `ANYDB_TEST_PD` változót, a szkript egy külső tesztklasztert használ, és megőrzi benne a tesztaadatokat.

## A Valkey háttérbeli visszanyerésének ellenőrzése

Futtassa a `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` parancsot, majd ellenőrizze, hogy az újraindítás után felszabadulnak-e a felhalmozódott feladatok, hogy minden ciklusban a felső határ elérése után azonnal folytatható-e a feldolgozás, valamint hogy üresjárat esetén leáll-e a szkennelés. Kis mennyiségű adat esetén az egyes kulcsok törlése történik, nagyobb mennyiségű adat esetén a visszanyerés egyesíthető. A teszt a visszanyerésre várakozó sorát ellenőrzi: a teljes szakaszból törölt elemek száma alapján nem következtethető sem a már feldolgozott feladatok mennyiségére, sem a tárolási igényre.

## Kezelőfelület

- `GET /healthz`: készenléti ellenőrzés, `ok` választ ad.
- `GET /livez`: épség-ellenőrzés, `ok` választ ad.
- `GET /metrics`: Prometheus-formátumú szöveg, amely tartalmazza a csatlakozások számát, a TSO-látenciát, a TiKV `slow_score` értékét, a CDC-látenciát, a számlázási adatok kiírását, a paging-/bucket-visszalépéseket, a zárolás-felbontást, a Region-újrapróbálkozásokat és a replikációs látenciát. A csatlakozások száma és a lekérdezések száma a munkaerők per pillanat számlálóiból származik, ezért a lekérdezés után azonnal megváltoznak.

Minden kezelőfelületi csatlakozást külön feladat kezel; a fejléc olvasásakor időtúllépés léphet fel, a párhuzamos kapcsolatok száma pedig korlátozott. A lassú kliensek nem blokkolhatják a `/metrics`, a `/healthz` vagy a `/livez` végpont működését.

## Hálózat és kernel

A hallgató folyamat `SO_REUSEPORT` és `TCP_DEFER_ACCEPT` beállításokat használ, a csatlakozásokhoz pedig keep-alive-t, valamint lehetőség szerint `TCP_USER_TIMEOUT`-ot állít be. Kizárólag a `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl-automatikus optimalizálására támaszkodik, nem korlátozza a `SO_RCVBUF` értékét, így nem tiltja le a fogadóablak automatikus optimalizálását.
