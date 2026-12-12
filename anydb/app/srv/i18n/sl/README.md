# anydbd

`anydbd` je servisni demon za anydb: na `N` delovnih jedrih veže poslušalnik PostgreSQL, samostojno jedro Infra pa nosi catalog CDC, GC in obračunavanje ter obenem zagotavlja Prometheusov upravljalni vmesnik.

Namenjen je scenarijem, v katerih je treba na eni napravi ali v vsebniku poganjati večnajemniško storitev, združljivo s PostgreSQL. Vsako delovno jedro veže svoj poslušalnik `SO_REUSEPORT`, brez osrednjega razporejevalnika; vsaka seja pripada samo enemu jedru.

Zagon resničnega klasterja poteka prek `server::run_topology`: `anydb::run_topology` vzpostavi vezano topologijo `N + 1` (infrastrukturno jedro + delovna jedra), pri čemer se vsako delovno jedro veže na lastnega poslušalca, prvo delovno jedro pa hkrati nosi tudi upravni konec. Zasnova `--mock` še vedno poteka v enonitnem `serve`, kar omogoča neposredno poganjanje determinističnih testov.

Ko so hkrati omogočene funkcionalnosti več pogonskih mehanizmov, se isto delovno jedro poleg vezave poslušalca PostgreSQL po opisu `EngineModuleSpi` veže na privzeta vrata preostalih mehanizmov (MariaDB `3306`, Oracle `1521`, Valkey `6379`); vsi protokoli delijo isto zanko dogodkov `hio`. Obdelavo protokolov mehanizmov, ki niso PostgreSQL, pozneje prevzamem vsaki svoj servisni crate; trenutna sestava je odgovorna za poslušanje, število delovnih jeder in elegantno izklop.

Funkcionalnost `pg` hkrati omogoči Wire storitev in upravni konec; kadar so omogočene samo `mariadb`, `oracle` ali `valkey`, `serve` veže le privzeta vrata ustreznega mehanizma, upravni konec pa ni na voljo. Vsaka posamezna funkcionalnost se lahko samostojno kompilira, ne da bi privabila nepovezane protokolske zbirke.

## Lastni vtičniki

`ServerApp` privzeto naloži vse vgrajene razširitve, omogočene za trenutno funkcionalnost, nanje pa je mogoče dodati tudi lastne razširitve. Brezstanjske vtičnike ob zagonu samodejno namesti `with_auto_plugin`, `with_plugin` pa le registrira razširitev in čaka na `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Vtiči, ki hranijo notranje jedrsko stanje, kot sta `Rc` in `Cell`, uporabljajo `with_plugin_factory` ali `with_auto_plugin_factory`; tovarniška zaprta funkcija se prenese med jedri, same instance vtičev pa ne zahtevajo `Send` – vsako delovno jedro jih ponovno ustvari:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Celoten primer je na voljo v `examples/custom_plugin.rs`.

Neželene vgrajene razširitve lahko odstranite v `Cargo.toml`, pri čemer ohranite potrebne funkcionalnosti pogonskega mehanizma:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Vključene so le tiste razširitve iz `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` in `hstore`, ki so omogočene; neomogočene razširitve in njihove odvisnosti se ne vključijo v binarno datoteko.

## Izgradnja in zagon

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` uporabi determinističen znotrajprocesni klaster, primerno za razvoj in integracijska testiranja. Brez te možnosti se prebere `--pd-endpoint-li`, prek PD se razčleni keyspace, odkrijejo se skladišča in vzpostavi resničen TiKV odjemalec.

Proces ustavite s `SIGTERM` ali `SIGINT`: storitev ne sprejema novih povezav, proste povezave pa se po prejemu `FATAL 57P01` zaprejo; še aktivne seje čakajo največ `--shutdown-grace-ms`, po poteku časa pa se prek žetona prekinitve izvede povratek in sprostitev virov.

`/metrics` merilnik `anydb_conn{state="active"|"idle"}` se črpa iz posameznih `ServerStat` in odraža trenutno število sej ter zadržanih povezav, ne pa število izvedenih stavkov.

## Ukazna vrstica

- `--config <PATH>`: naloži konfiguracijsko datoteko `.nt`.
- `--keyspace <NAME>`: ime keyspace za API v2, privzeto `anydb`.
- `--keyspace-id <24-BIT>`: eksplicitni identifikator keyspace.
- `--auto-create-keyspace <true|false>`: če keyspace ne obstaja, se ustvari prek PD API v2, privzeto je omogočeno; eksplicitna vrednost `false` nadomesti privzeto nastavitev.
- `--worker-core-cnt <N>`: število delovnih jeder za SQL; poleg njih je na voljo še 1 infrastrukturno jedro.
- `--pin-cpu-li <0,2,4>`: ekspliciten seznam vezav na CPU.
- `--default-tenant-timeout <MS>`: privzeti časovni rok za ustvarjanje najemnika (`CREATE TENANT`); privzeto `0` pomeni, da omejitve ni.
- `--tls-mode <disabled|allow|require>`: način varnosti prenosa; eksplicitna nastavitev `disabled` se zaradi certifikatov ne spremeni v `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: strežnikov certifikat in zasebni ključ.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: naslova za poslušanje nešifriranih oziroma ločenih TLS povezav; oba sta hkrati aktivna.
- `--admin-listen <ADDR>`: naslov upravljalnega vmesnika, privzeto `127.0.0.1:9187`.
- `--pg-port <PORT>`: port v imenu lokalne datoteke vtičnice.
- `--uds-dir <DIR>`: imenik lokalnih vtičnic; po nastavitvi se dodatno posluša `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: časovni rok za postopni izklop, privzeto `30000`.
- `--grpc-compression <none|gzip>` ter `--grpc-gzip-level`, `--grpc-compress-min-byte` in `--grpc-max-decode-byte`: stiskanje gRPC v TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` in `--autoid-ttl-ms`: predpomnilnik AutoID.
- `--pd-endpoint-li <A,B>`: naslovi PD, ločeni z vejicami.
- `--mock`: uporabi determinističen znotrajprocesni klaster.

Prioriteta je fiksno določena kot: ukazna vrstica > datoteka `.nt` > privzeta vrednost.

## Konfiguracijska datoteka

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

Obe sta na voljo: `autoid.max_entries` in `autoid.max_entry`; oba sta enakovredna.

`default_tenant_timeout` vpliva izključno na predlogo obdobja ustvarjanja, ko `CREATE TENANT` ne določi eksplicitne omejitve; ni stroge zgornje meje med izvajanjem.

## Upravljalni vmesnik

- `GET /healthz`: preverjanje pripravljenosti, vrne `ok`.
- `GET /livez`: preverjanje delovanja, vrne `ok`.
- `GET /metrics`: besedilni izpis za Prometheus, ki vključuje število povezav, zamik TSO, TiKV `slow_score`, zamik CDC, obračunavanje in pisanje, povratki paging/bucket, reševanje zaklepov, ponovni poskusi Regionov in zamik replikacije. Število povezav in število zahtevkov izvirata iz realnočasnih števcev delovnih jeder in se takoj po poizvedbi spremeni.

Vsaka povezava z upravljalnim vmesnikom se obdeluje v ločeni nalogi. Branje glave zahtevka ima časovno omejitev, število sočasnih povezav je omejeno in počasni odjemalci ne blokirajo `/metrics`, `/healthz` ali `/livez`.

## Omrežje in jedro

Slušalka omogoči `SO_REUSEPORT` in `TCP_DEFER_ACCEPT` ter za povezave nastavi keep-alive ter `TCP_USER_TIMEOUT` po najboljših močeh. Zanaša se izključno na samodejno prilagajanje sysctl parametrov `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, ne omejuje `SO_RCVBUF` in s tem prepreči izklop samodejnega prilagajanja sprejemnega okna.
