# anydb_pg_engine

ເຄື່ອງຈັກ PostgreSQL 19 ແບບດຳເນີນງານພາຍໃນ. ມັນຈັບກຸມ catalog, session, DDL, DML, routines, ສະຖານະຂັ້ນທີສອງ ແລະ logical replication ເຂົ້າກັນເປັນໂມດູນ static ທີ່ wire-protocol server ຂັບເຄື່ອນ.

## ບັນຫາທີ່ມັນແກ້ໄຂ

ສະເຕັກການດຳເນີນງານຂອງ PostgreSQL ມີຂະໜາດໃຫຍ່ກວ່າໂປຣໂຕຄອລ wire ເອງຫຼາຍ. ການປະສົມເຄື່ອງຈັກ ແລະ ເຊີບເວີໂປຣໂຕຄອລເຂົ້າກັບ crate ຊັ້ນ application ດຽວກັນ ຈະບັງຄັບໃຫ້ເຄື່ອງຈັກອື່ນໆຕ້ອງ link ຕົວແຍກ (parser) ແລະ ຕົວດຳເນີນງານ (executor) ນີ້, ທັງຍັງເຮັດໃຫ້ຊັ້ນ application ຂະຫຍາຍໃຫຍ່ຈົນກວດສອບໄດ້ຍາກ.

crate ນີ້ຮັກສາໄວ້ພຽງສ່ວນເຄື່ອງຈັກ PostgreSQL ເທົ່ານັ້ນ:

- ການບັນທຶກ catalog, catalog ຂອງອົງການ, ແລະ ແຄຊ descriptor
- ການດຳເນີນງານ session: ເສັ້ນທາງຄົບຊຸດ `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, ການແບ່ງພາກ, ດັດຊະນີ, triggers, ແລະ ຮູຕີນ PL/pgSQL
- ສະຖານະຂັ້ນທີສອງ (HNSW, GIN, ການຄົ້ນຫາຂໍ້ຄວາມເຕັມ, spill)
- ການຈຳລອງ logical replication ສອງທິດທາງ ແລະ ເຈົ້າຄອງ plugin extension

Keyspace ທີ່ບໍ່ຂຶ້ນກັບໂປຣໂຕຄອລ, ການສັ່ງຮັບການປ່ຽນແປງ catalog, GC, ແລະ ການກຳນົດຄ່າ ແມ່ນມາຈາກ [`anydb_runtime`](https://crates.io/crates/anydb_runtime); wire-protocol server ມາຈາກ `anydb_pg_server`.

## ການນຳໃຊ້

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` ເຊື່ອມຕໍ່ການຢືນຢັນຕົວຕົນຂອງອົງການແທ້, ການຈຳລອງ inbound, `pgoutput` outbound, ແລະ ປະເພດ wire-protocol server; ຊັ້ນ application ລົງທະບຽນມັນໂດຍກົງ—ບໍ່ຕ້ອງໃຊ້ stub ເປັນຕົວແທນ.

## ຟີເຈີ

- ບໍ່ເປີດໃຊ້ຟີເຈີໃດ: ແກນຫຼັກຂອງເຄື່ອງຈັກ
- `mock`: ເປີດໃຊ້ຕົວຈຳລອງ TiKV/PD ແບບ in-process ສຳລັບການທົດສອບ ແລະ ການດີບັກແບບ single-node
- `pg_abi`: link ເຈົ້າຄອງ extension C ແບບ native
- `builtin_all` ແລະ ຟີເຈີ extension ແຕ່ລະໂຕ (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): ເປີດໃຊ້ extension ທີ່ມາພ້ອມ

`mock` ຈະຖືກຍົກເວັ້ນຈາກການ build ແບບ release.
