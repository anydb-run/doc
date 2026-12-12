# anydbd

Az `anydbd` az anydb szolgáltatásának démonfolyamata: `N` munkaerőmagon köti a PostgreSQL-hallgatókat, egy külön Infra-mag viszi a catalog CDC-t, a GC-t és a számlázást, egyúttal pedig a Prometheus-kezelőfelületet is biztosítja.

Olyan esetekre készült, amikor egyetlen gépen vagy konténerben több bérlős, PostgreSQL-kompatibilis szolgáltatást kell futtatni. Minden munkaerőmag a saját `SO_REUSEPORT`-hallgatójához kapcsolódik, nincs központi ütemező; minden munkamenet csak egyetlen maghoz tartozik.

Egy valódi klaszter indításakor a `server::run_topology` fut: az `anydb::run_topology` létrehozza az `N + 1` kötésből álló topológiát (Infra-mag + munkaerőmagok), minden munkaerőmag a saját hallgatójához kapcsolódik, az első munkaerőmag pedig egyúttal a kezelőfelületet is viszi. A `--mock` konfiguráció továbbra is az egyszálú `serve`-t használja, hogy a determinisztikus tesztek közvetlenül vezérelhessék.

Több motorfunkció egyidejű engedélyezésekor ugyanaz a munkaerőmag a PostgreSQL-hallgatóhoz való csatlakozás mellett az `EngineModuleSpi` leíró alapján az egyéb motorokhoz is hozzárendeli az alapértelmezett portokat (MariaDB: `3306`, Oracle: `1521`, Valkey: `6379`), és minden protokoll ugyanazt az `hio` eseményhurokot osztja meg. A nem PostgreSQL-motorok protokollkezelését később kapcsolják be az őket kezelő szolgáltatási crate-ok; a jelenlegi összeállítás a hallgatásért, a munkaerőmagok számáért és a tisztaságos leállásért felelős.

A `pg` funkció egyszerre engedélyezi a Wire-szolgáltatást és a kezelőfelületet; ha csak a `mariadb`, az `oracle` vagy a `valkey` van engedélyezve, a `serve` kizárólag az adott motor alapértelmezett portjához kapcsolódik, a kezelőfelület pedig nem érhető el. Az egyes funkciók egymástól függetlenül fordíthatók le, és nem vonják be a kapcsolódó protokollveremeket.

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
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

A `--mock` egy folyamatbeli, determinisztikus klasztert használ, ami fejlesztéshez és integrációs tesztekhez alkalmas. Ennek hiányában a `--pd-endpoint-li` értéke kerül olvasásra; a PD segítségével feloldják a keyspace-et, felfedezik a store-okat, majd létrehozzák a valódi TiKV-klienset.

A folyamat `SIGTERM` vagy `SIGINT` jelekkel állítható le: a szolgáltatás ekkor megszűnik új kapcsolatokat fogadni, az inaktív kapcsolatok pedig `FATAL 57P01` hibaüzenet után bezáródnak; a továbbra is aktív munkamenetek legfeljebb `--shutdown-grace-ms` ideig várnak, majd időtúllépés esetén a megszakítási token segítségével visszavonják a műveleteket, és felszabadítják az erőforrásokat.

A `/metrics` oldal `anydb_conn{state="active"|"idle"}` értékei az egyes `ServerStat`-ekből származnak, és a jelenlegi munkamenetek, illetve a várakozó kapcsolatok számát tükrözik, nem pedig a végrehajtott utasítások számát.

## Parancssori opciók

- `--config <PATH>`: betölti a `.nt` konfigurációs fájlt.
- `--keyspace <NAME>`: az API v2 keyspace-neve, alapértelmezés szerint `anydb`.
- `--keyspace-id <24-BIT>`: explicit keyspace-azonosító.
- `--auto-create-keyspace <true|false>`: ha a keyspace nem létezik, létrehozza a PD API v2 segítségével; alapértelmezés szerint engedélyezett, az explicit `false` felülírja az alapértelmezést.
- `--worker-core-cnt <N>`: az SQL-munkaerőmagok száma; ezen felül 1 Infra-mag is rendelkezésre áll.
- `--pin-cpu-li <0,2,4>`: explicit CPU-kötési lista.
- `--default-tenant-timeout <MS>`: a `CREATE TENANT` létrehozási időszakának sablonértéke; az alapértelmezett `0` korlátlan időt jelent.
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
- `--mock`: folyamatbeli, determinisztikus klaszter használata.

A prioritás rögzített: parancssor > `.nt` fájl > beépített alapértelmezés.

## Konfigurációs fájl

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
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
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` és `autoid.max_entry` egyaránt használható, a kettő ekvivalens.

`default_tenant_timeout` kizárólag azt a létrehozási sémát befolyásolja, amikor a `CREATE TENANT` nem ad meg explicit korlátot; nem futásidejű szigorú felső korlát.

## Kezelőfelület

- `GET /healthz`: készenléti ellenőrzés, `ok` választ ad.
- `GET /livez`: épség-ellenőrzés, `ok` választ ad.
- `GET /metrics`: Prometheus-formátumú szöveg, amely tartalmazza a csatlakozások számát, a TSO-látenciát, a TiKV `slow_score` értékét, a CDC-látenciát, a számlázási adatok kiírását, a paging-/bucket-visszalépéseket, a zárolás-felbontást, a Region-újrapróbálkozásokat és a replikációs látenciát. A csatlakozások száma és a lekérdezések száma a munkaerők per pillanat számlálóiból származik, ezért a lekérdezés után azonnal megváltoznak.

Minden kezelőfelületi csatlakozást külön feladat kezel; a fejléc olvasásakor időtúllépés léphet fel, a párhuzamos kapcsolatok száma pedig korlátozott. A lassú kliensek nem blokkolhatják a `/metrics`, a `/healthz` vagy a `/livez` végpont működését.

## Hálózat és kernel

A hallgató folyamat `SO_REUSEPORT` és `TCP_DEFER_ACCEPT` beállításokat használ, a csatlakozásokhoz pedig keep-alive-t, valamint lehetőség szerint `TCP_USER_TIMEOUT`-ot állít be. Kizárólag a `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl-automatikus optimalizálására támaszkodik, nem korlátozza a `SO_RCVBUF` értékét, így nem tiltja le a fogadóablak automatikus optimalizálását.
