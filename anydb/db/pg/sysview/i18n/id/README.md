# anydb_sysview

Direktori sistem virtual PostgreSQL 19: menyintesis `pg_catalog` dan `information_schema` secara real-time, tanpa ditulis ke disk, disalin, atau menunggu sinkronisasi.

Solusi ini mengatasi masalah pembengkakan tabel sistem dalam skenario multi-tenant: satu juta tabel tidak akan menghasilkan satu juta baris direktori fisik, dan objek yang dilihat klien selalu selaras dengan direktori saat ini.

## Pemindaian

`VirtualSysTableScan` mengeluarkan baris secara streaming berdasarkan blok. Memori tetap konstan saat enumerasi; predikat `oid = X`, `attrelid = X`, atau `(relnamespace, relname)` diurai menjadi satu pencarian titik `SYS_META_OID`, tanpa menelusuri seluruh ruang nama.

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`RoleScope` pada `SessionAuth` menentukan cakupan visibilitas fisik: peran tingkat database hanya dapat membaca database saat ini, administrator tenant dapat membaca seluruh tenant, sedangkan superuser klaster dapat mengakses lintas tenant. Isolasi lintas tenant tidak bergantung pada `WHERE` SQL.

Kamus statis dihasilkan saat kompilasi: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace`, dan lainnya; kueri tidak mengalokasikan memori heap.

## Penutupan direktori

- Direktori inti mencakup evolusi kolom PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` yang mencerminkan sakelar keamanan baris tabel, `pg_attribute.attgenerated`, serta `tableoid` dan `xmin` implisit.
- OID untuk urutan, batasan, nilai default, kebijakan, dan pemicu dihasilkan oleh tabel alokasi tingkat snapshot yang sama dengan urutan tetap: benih FNV-1a ditambah penelusuran linear, dengan OID yang sudah tersimpan dipertahankan terlebih dahulu sehingga beberapa objek tidak pernah memiliki nomor yang sama.
- `pg_roles`, `pg_user`, `pg_authid`, dan `pg_db_role_setting` disintesis dari direktori peran tenant: batas koneksi, masa berlaku, dan flag izin diambil dari metadata peran; batas waktu kedaluwarsa database dan peran masing-masing diproyeksikan sebagai baris pengaturan; jika metadata peran sumber tidak tersedia, sistem beralih ke peran sesi itu sendiri.
- `pg_database.datconnlimit` mencerminkan batas koneksi database; `0` (mewarisi/tidak terbatas) dipetakan ke `-1`.
- Tampilan pemantauan menutupi dasbor dan pohon objek pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats`, dan lainnya. `rolbypassrls` mencerminkan atribut `BYPASSRLS` sebenarnya dari peran; superuser akan kembali ke nilai true.
- Seluruh `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences`, dan lainnya.
- `pg_trigger` menghasilkan baris pemicu internal dari kunci asing; `pg_policy`/`pg_policies` memproyeksikan perintah kebijakan, mode longgar atau ketat, serta daftar peran; `pg_policies.schemaname` diurai dari skema pemilik tabel; `information_schema.triggers` dan `information_schema.sequences` disintesis secara real-time dari direktori tabel dan urutan.

## Tampilan penagihan

`pg_stat_tenant_usage` (9001) hingga `pg_billing_current` (9005) adalah tampilan virtual hanya-baca, dengan nol penyimpanan per tenant.

`storage_byte_sec` menggunakan `u128` dan konversi tertunda: database yang tidak aktif tidak menulis ke bucket kosong; saat dibaca, ukuran logis saat ini dikalikan dengan detik yang telah berlalu. `pg_stat_tenant_usage` menggabungkan semua database yang terlihat dari tenant yang sama menjadi satu baris; `storage_gb_month` dan `storage_gib_month` pada `pg_billing_current` juga dihitung berdasarkan detik-byte setelah konversi.

## Fungsi sistem

`SysFuncEval` mengevaluasi `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, fungsi izin dan deskripsi, dan lainnya. Deskriptor pemicu, aturan, dan partisi dicari berdasarkan OID melalui metode opsional `MetaSource`; pencarian indeks dan batasan mencakup cakupan visibilitas sesi (administrator tenant dan superuser klaster dapat mengakses lintas database), dan jika tidak ditemukan, mengembalikan kesalahan "tidak ditemukan". `pg_get_viewdef` juga menerima OID tampilan; `pg_database_size` mencari di database yang terlihat saat ini dan menyertakan ukuran byte indeks. Perubahan dari `set_config` terlihat dalam sesi yang sama.
