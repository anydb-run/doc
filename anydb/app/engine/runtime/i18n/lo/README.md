# anydb_runtime

ເປັນ cluster runtime ທີ່ບໍ່ຂຶ້ນກັບ protocol ແລະ ແບ່ງປັນໃຊ້ຮ່ວມກັນໃນແຕ່ລະ core. Frontend ຂອງ PostgreSQL, MariaDB, Oracle ແລະ Valkey ແບ່ງປັນໃຊ້ຊັ້ນນີ້ຮ່ວມກັນ, ເພື່ອຫຼີກລ່ຽງບໍ່ໃຫ້ frontend ໃດໜຶ່ງອາໄສ protocol package ຂອງອີກ frontend ໜຶ່ງໃນທາງກັບ.

## ມັນແກ້ໄຂບັນຫາຫຍັງ

ໃນ node ຄຳນວນ ແຕ່ລະ core ຕ້ອງ parse Keyspace, ເປີດ directory, ອ່ານ organization ແລະ usage, ສັບສະໝັກການປ່ຽນແປງ directory ແລະ ດັນ GC safe point ໃຫ້ກ້າວໜ້າ. ຄວາມສາມາດເຫຼົ່ານີ້ບໍ່ຂຶ້ນກັບ wire protocol, ຖ້າໄວ້ພາຍໃນ protocol package ຈະບັງຄັບໃຫ້ engine ແຕ່ລະຕົວພົ່ງພາກັນ.

crate ນີ້ເກັບໄວ້ພຽງສ່ວນທີ່ບໍ່ຂຶ້ນກັບ protocol:

- ການ parse Keyspace ຈາກຫ້າ view (`<prefix>_sys` ແລະ `<prefix>_<engine>` ສີ່ຕົວ)
- Directory, organizational plane ແລະ ການລວບລວມ usage ຂ້າມ engine
- ການສັບສະໝັກການປ່ຽນແປງ directory ແບບຈັດລຽງ ແລະ invalidation projection ຂ້າມ core
- ການລົງທະບຽນ safe point ຂອງ PD ແລະ ການດັນ GC queue ຂອງ directory ໃຫ້ກ້າວໜ້າ

## ວິທີໃຊ້ງານ

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

ໃນ cluster ຈິງໃຫ້ປ່ຽນໄປໃຊ້ `CoreClusterRuntime::connect_real`, ສ່ວນ interface ອື່ນໆຍັງຄົງຄືເກົ່າ.

## ຄຸນສົມບັດ

- ຄຸນສົມບັດເປົ່າ: ມີພຽງເສັ້ນທາງ TiKV/PD ແບບຈິງເທົ່ານັ້ນ
- `mock`: ເປີດໃຊ້ TiKV/PD simulator ໃນ process, ສຳລັບການ test ແລະ debug ແບບ single-node
- `sql`: ມີ SQL runtime environment ທີ່ບໍ່ຂຶ້ນກັບ protocol `SqlRuntimeEnv` ເພີ່ມ, ເພື່ອໃຫ້ SQL dialect frontend ໃຊ້ຮ່ວມກັນໄດ້

`mock` ຈະບໍ່ຖືກລວມເຂົ້າໃນ release build; `sql` ນຳເຂົ້າພຽງ execution context, dialect, tokenization, partitioning ແລະ tuple key, ບໍ່ນຳເຂົ້າ protocol parser ໃດໆ.
