# anydbd

`anydbd` ແມ່ນ daemon ຂອງບໍລິການ anydb: ສຳເນັ້ນ PostgreSQL listener ໃນ `N` ແກນເຮັດວຽກ, ໂດຍແກນ Infra ແຍກອອກຮັບຜິດຊອບ catalog CDC, GC ແລະ ຄວບຄຸມຄ່າໃຊ້ຈ່າຍ, ແລະ ສະຫນອງຕຳແໜ່ງການຈັດການ Prometheus ເຖິງ.

ເນັ້ນໃສ່ສະຖານະການທີ່ຕ້ອງການexecuting multi-tenant ບໍລິການທີ່ຮອງຮັບ PostgreSQL ໃນເຄື່ອງດຽວ ຫຼື ໃນ container. ແຕ່ລະແກນເຮັດວຽກສຳເນັ້ນ `SO_REUSEPORT` listener ຂອງຕົນເອງ, ບໍ່ມີການຈັດແບ່ງກາງ; ແຕ່ລະ session ເອກະຜົນແກນດຽວເທົ່ານັ້ນ.

ການເປີດ cluster ສິ່ງຈິງໃຊ້ `server::run_topology`: ໂດຍ `anydb::run_topology` ສ້າງ topology ສຳເນັ້ນ `N + 1` (ແກນ Infra + ແກນເຮັດວຽກ), ແຕ່ລະແກນເຮັດວຽກສຳເນັ້ນ listener ຂອງຕົນເອງ, ແກນເຮັດວຽກຕໍ່ໜ້າສະຫນອງຕຳແໜ່ງການຈັດການຮ່ວມກັນ. ການຕັ້ງຄ່າ `--mock` ຍັງໃຊ້ `serve` ແບບ single-thread ຕໍ່ໄປ, ເພື່ອໃຫ້ deterministic test ດຳເນີນໄດ້ໂດຍກົງ.

ເມື່ອເປີດ feature ທີ່ແມ່ນ engine ຫຼາຍກວ່າໜຶ່ງຮ່ວມກັນ, ແກນເຮັດວຽກດຽວກັນນອກຈາກສຳເນັ້ນ PostgreSQL listener, ຈະສຳເນັ້ນ default port ສຳລັບ engine ອື່ນຕາມ `EngineModuleSpi` descriptor (MariaDB `3306`, Oracle `1521`, Valkey `6379`), ໂປຣໂທຄໍທັງໝົດຮ່ວມ event loop ດຽວກັນ `hio`. ການດຳເນີນໂປຣໂທຄໍ engine ທີ່ບໍ່ແມ່ນ PostgreSQL ຈະຖືກເຊື່ອມຕໍ່ໂດຍ service crate ຂອງຕົນເອງໃນອຸດຕະສາທິກ, ການສ້າງແບບປັດຈຸບັນຮັບຜິດຊອບການຫຼາກຟັງ, ຈຳນວນແກນເຮັດວຽກ ແລະ ການປິດແບບ graceful.

Feature `pg` ເປີດທັງ Wire ບໍລິການ ແລະ ຕຳແໜ່ງການຈັດການ; ເມື່ອເປີດພຽງແຕ່ `mariadb`, `oracle` ຫຼື `valkey`, `serve` ຈະສຳເນັ້ນ default port ຂອງ engine ແນວນນັ້ນເທົ່ານັ້ນ, ຕຳແໜ່ງການຈັດການບໍ່ໄດ້ໃຊ້. ຕະຫຼອດ feature ແຕ່ລະຕົ້ນສາມາດ compile ເປັນເອກະລາກໂດຍບໍ່ແກ້ໄຂ protocol stack ທີ່ບໍ່ກ່ຽວ.

## ຕຶກສ້າງ plugin ເອງ

`ServerApp` ດຶງຂະຫຍາຍ (extension) ທີ່ແນ່ນອນທັງໝົດທີ່ feature ປັດຈຸບັນເປີດໄວ້, ແລະ ສາມາດເພີ່ມ extension ເອກະລາກທັບເທິງ. ຕະຫຼອດ plugin ທີ່ບໍ່ມີ state ຖືກ install ອັດຕະໂນມັດເວລາເປີດໂດຍ `with_auto_plugin`, ສ່ວນ `with_plugin` ຈະທະລາຍ registration ຂອງ extension ເທົ່ານັ້ນ, ຢູ່ລໍຖ້າ `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "ຕຶກສ້າງຂະຫຍາຍສຳລັບນຳສະເໜີ")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

ຕະຫຼອດ plugin ທີ່ກັກໄວ້ `Rc`, `Cell` ແລະ state ໃນແກນ ໃຊ້ `with_plugin_factory` ຫຼື `with_auto_plugin_factory`, ຕະຫຼອດ factory closure ຖືກສົ່ງຜ່ານແກນ, ຕະຫຼອດ instance ຂອງ plugin ໃນຕົນເອງບໍ່ຕ້ອງການ `Send`, ໂດຍແຕ່ລະແກນເຮັດວຽກສ້າງໃໝ່:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

ຕຶກສ້າງແບບໝົດແບບໃສ່ໄປດຶງ `examples/custom_plugin.rs`.

ຕະຫຼອດ extension ທີ່ແນ່ນອນທີ່ບໍ່ຕ້ອງການສາມາດຕັດລັດໃນ `Cargo.toml`, ແລະ ຮັກສາ engine feature ທີ່ຕ້ອງການໄວ້:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

ຄົນໃດໃນ `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` ທີ່ເປີດໄວ້, ຈະ compile ເຂົ້າມາພຽງແຕ່ຄົນນັ້ນ; extension ແລະ ຂໍ້ຕ້ອງການຂອງມັນທີ່ບໍ່ໄດ້ເປີດຈະບໍ່ເຂົ້າໄປໃນ binary.

## ການສ້າງ ແລະ ການເຮັດວຽກ

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` ໃຊ້ deterministic cluster ໃນ process, ເໝາະສຳລັບການພັດທະນາ ແລະ ການ test ຕ່າງສ່ວນ. ບໍ່ມີ parameter ນີ້ ຈະອ່ານ `--pd-endpoint-li`, ຫາ keyspace ຜ່ານ PD, ຄົ້ນຫາ store ແລະ ສ້າງ TiKV client ສິ່ງຈິງ.

ການຢຸດ process ໃຊ້ `SIGTERM` ຫຼື `SIGINT`: ບໍລິການຢຸດຮັບ connection ໃໝ່, connection ທີ່ປັ່ນໄວ້ຈະຮັບ `FATAL 57P01` ກ່ອນປິດ; session ທີ່ຍັງ active ຢູ່ຈະລໍຖ້າສູງສຸດ `--shutdown-grace-ms`, ຫຼ້າສິ້ນສຸດຈະ rollback ແລະ ສຶກສົ່ງຄືນຜ່ານ abort token.

`/metrics` ຂອງ `anydb_conn{state="active"|"idle"}` ໄດ້ຈາກແຕ່ລະ `ServerStat`, ສະທ້ອນ session ແລະ ຈຳນວນ connection ທີ່ປັ່ນໄວ້ປັດຈຸບັນ, ບໍ່ແມ່ນຈຳນວນການດຳເນີນ statement.

## ລາຍການ command line

- `--config <PATH>`: ອ່ານ file ຕັ້ງຄ່າ `.nt`.
- `--keyspace <NAME>`: ຊື່ keyspace ຂອງ API v2, default ແມ່ນ `anydb`.
- `--keyspace-id <24-BIT>`: keyspace identifier ທີ່ລະບຸຊີ້ແຈ່.
- `--auto-create-keyspace <true|false>`: ສ້າງ keyspace ຜ່ານ PD API v2 ເມື່ອບໍ່ມີ, ເປີດໄວ້ default; ລະບຸ `false` ຈະ cover default.
- `--worker-core-cnt <N>`: ຈຳນວນແກນເຮັດວຽກ SQL; ທັງໝົດມີ 1 ແກນ Infra.
- `--pin-cpu-li <0,2,4>`: ລາຍການ CPU binding ທີ່ລະບຸຊີ້ແຈ່.
- `--default-tenant-timeout <MS>`: ເໝດທາງການສ້າງ `CREATE TENANT`, default `0` ໝາຍຄວາມວ່າບໍ່ມີສັນ.
- `--tls-mode <disabled|allow|require>`: ໂໝດປ້ອງກັນໄວ້ຖ່າຍ; ລະບຸ `disabled` ຈະບໍ່ຖືກປ່ຽນເປັນ `allow` ໂດຍ certificate pair.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: certificate ແລະ private key ຂອງ server.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: ທີ່ position ຫຼາກຟັງ plaintext ແລະ TLS ແຍກກັນ; ທັງສອງກະທຳພາບຮ່ວມກັນ.
- `--admin-listen <ADDR>`: ທີ່ position ຕຳແໜ່ງການຈັດການ, default `127.0.0.1:9187`.
- `--pg-port <PORT>`: port ໃນຊື່ file local socket.
- `--uds-dir <DIR>`: ດິ່ນ local socket; ເມື່ອຕັ້ງໄວ້ ຈະຫຼາກຟັງພໍ່ສ່ວນ `.s.PGSQL.<port>` ແຮງ.
- `--shutdown-grace-ms <MS>`: ໄລຍະຄວາມກຽດການປິດ, default `30000`.
- `--grpc-compression <none|gzip>` ແລະ `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC compression.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID cache.
- `--pd-endpoint-li <A,B>`: ທີ່ address PD ແຍກດ້ວຍ comma.
- `--mock`: ໃຊ້ deterministic cluster ໃນ process.

ລຳດັບຄວາມສຳຄັນຖືກກຳນົດຄົງທີ່: ຄຳສັ່ງ > ເຟີລ໌ `.nt` > ຄ່າເລີ່ມຕົ້ນໃນໂຕ.

## ເຟີລ໌ການກຳນົດຄ່າ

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

`autoid.max_entries` ແລະ `autoid.max_entry` ສາມາດໃຊ້ໄດ້ທັງສອງ, ທັງສອງມີຄວາມໝາຍເທົ່າທຽມກັນ.

`default_tenant_timeout` ສົ່ງຜົນກະທົບພຽງແຕ່ແມ່ແບບໄລຍະສ້າງຂອງ `CREATE TENANT` ເມື່ອບໍ່ໄດ້ລະບຸຂີດຈຳກັດຢ່າງຊັດເຈນ, ບໍ່ແມ່ນຂີດຈຳກັດສູງສຸດໃນໄລຍະເຮັດວຽກ.

## ສ່ວນການຈັດການ

- `GET /healthz`: ການກວດສອບຄວາມພ້ອມໃຊ້ງານ, ສົ່ງຄືນ `ok`.
- `GET /livez`: ການກວດສອບຄວາມຢູ່ລອດ, ສົ່ງຄືນ `ok`.
- `GET /metrics`: ຂໍ້ຄວາມແບບ Prometheus, ລວມມີຈຳນວນການເຊື່ອມຕໍ່, ເວລາດຶງດູນຂອງ TSO, `slow_score` ຂອງ TiKV, ເວລາດຶງດູນຂອງ CDC, ການຂຽນສູນກັດຄ່າບໍລິການ, ການຍ້ອນກັບ paging/bucket, ການວິເຄາະລັອກ, ການລອງໃໝ່ຂອງ Region ແລະ ເວລາດຶງດູນຂອງການກັບຄູ່. ຈຳນວນການເຊື່ອມຕໍ່ ແລະ ຈຳນວນການຂໍຮ້ອງມາຈາກຕົວນັບແບບເວລາຈິງຂອງແກນເຮັດວຽກ, ຈະປ່ຽນແປງທັນທີຫຼັງຈາກການສອບຖາມ.

ການເຊື່ອມຕໍ່ແຕ່ລະອັນຂອງສ່ວນການຈັດການຖືກປະມວນຜົນໃນທາງດຽວກັນ, ການອ່ານຫົວຂໍ້ມູນມີການໝົດເວລາ, ຈຳນວນການເຮັດວຽກພ້ອມກັນມີຂີດຈຳກັດ, ລູກຄ້າທີ່ຊ້າຈະບໍ່ຂັດຂວາງ `/metrics`, `/healthz` ຫຼື `/livez`.

## ເຄືອຂ່າຍ ແລະ ແກນລະບົບ

ຕົວຮັບການເຊື່ອມຕໍ່ເປີດໃຊ້ `SO_REUSEPORT` ແລະ `TCP_DEFER_ACCEPT`, ພ້ອມທັງຕັ້ງຄ່າ keep-alive ແລະ `TCP_USER_TIMEOUT` ແບບພະຍາຍາມເຮັດເຕັມທີ່ສຸດໃຫ້ແກ່ການເຊື່ອມຕໍ່. ອາໄສພຽງການປັບຄ່າອັດຕະໂນມັດຂອງ sysctl ທີ່ກ່ຽວຂ້ອງກັບ `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, ບໍ່ຈຳກັດ `SO_RCVBUF`, ເພື່ອຫຼີກລ່ຽງການປິດການປັບຂະໜາດໜ້າຕ່າງຮັບຂໍ້ມູນໂດຍອັດຕະໂນມັດ.
