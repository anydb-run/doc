# anydb_runtime

Protokol-independent cluster runtime yang dibagikan per core. Frontend PostgreSQL, MariaDB, Oracle, dan Valkey berbagi lapisan ini agar tidak ada frontend yang bergantung balik ke paket protokol lain.

## Masalah apa yang dipecahkannya

Setiap core pada satu node komputasi perlu mengurai Keyspace, membuka direktori, membaca organisasi dan penggunaan, berlangganan perubahan direktori, serta memajukan safe point GC. Kemampuan-kemampuan ini tidak bergantung pada protokol jaringan; jika diletakkan di dalam paket protokol, akan memaksa antar-mesin untuk saling bergantung.

Crate ini hanya mempertahankan bagian yang protokol-independent:

- Penguraian Keyspace lima tampilan (`<prefix>_sys` dan empat `<prefix>_<engine>`)
- Direktori, bidang organisasi, dan agregasi penggunaan lintas mesin
- Berlangganan perubahan direktori yang terurut dan proyeksi invalidasi lintas core
- Registrasi safe point PD dan pemajuan antrean GC direktori

## Cara penggunaan

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Klaster nyata beralih ke `CoreClusterRuntime::connect_real`, sisanya antarmuka tetap sama.

## Fitur

- Fitur kosong: hanya jalur TiKV/PD nyata
- `mock`: mengaktifkan emulator TiKV/PD in-process, untuk pengujian dan penelusuran satu mesin
- `sql`: menyertakan lingkungan runtime SQL yang protokol-independent `SqlRuntimeEnv`, untuk digunakan kembali oleh frontend dialek SQL

`mock` tidak akan masuk ke build rilis; `sql` hanya memperkenalkan konteks eksekusi, dialek, tokenisasi, partisi, dan kunci tuple, tanpa memperkenalkan parser protokol apa pun.
