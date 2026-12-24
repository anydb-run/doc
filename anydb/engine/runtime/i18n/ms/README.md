# anydb_runtime

Runtime klorus agnostik protokol yang dikongsi bagi setiap teras. Antara muka PostgreSQL, MariaDB, Oracle, dan Valkey berkongsi lapisan ini untuk mengelakkan sebarang antara muka bergantung secara songsang kepada pakej protokol yang lain.

## Masalah yang diselesaikan

Setiap teras dalam nod pengiraan perlu menafsir Keyspace, membuka direktori, membaca organisasi dan penggunaan, melanggan perubahan direktori, serta memajukan titik selamat GC. Keupayaan ini tidak bergantung pada protokol talian; meletakkannya di dalam pakej protokol akan memaksa enjin saling bergantung antara satu sama lain.

Krate ini hanya menyimpan bahagian agnostik protokol:

- Penafsiran Keyspace lima paparan (`<prefix>_sys` dan empat `<prefix>_<engine>`)
- Direktori, satah organisasi, dan ringkasan penggunaan antara enjin
- Langganan perubahan direktori berurutan dan unjuran pembatalan antara teras
- Pendaftaran titik selamat PD dan pemajukan giliran GC direktori

## Cara penggunaan

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Klorus sebenar menggunakan `CoreClusterRuntime::connect_real`; antara muka lain kekal konsisten.

## Ciri

- Ciri kosong: laluan TiKV/PD sebenar sahaja
- `mock`: mengaktifkan simulator TiKV/PD dalam proses, untuk pengujian dan penyemakan ralat mesin tunggal
- `sql`: menyertakan runtime SQL agnostik protokol `SqlRuntimeEnv` untuk digunakan semula oleh antara muka dialek SQL

`mock` tidak dimasukkan ke dalam binaan keluaran; `sql` hanya memperkenalkan konteks eksekusi, dialek, tokenisasi, pembahagian, dan kekunci tuple, tanpa sebarang penafsir protokol.
