# anydb_sysview

Direktori sistem maya PostgreSQL 19: mensintesis `pg_catalog` dan `information_schema` secara masa nyata, tanpa menulis ke cakera, menyalin atau menunggu penyelarasan.

Ia menyelesaikan masalah pembengkakan jadual sistem dalam senario berbilang organisasi: sejuta jadual tidak akan menghasilkan sejuta baris dalam direktori fizikal, dan objek yang dilihat oleh klien sentiasa selaras dengan direktori semasa.

## Imbasan

`VirtualSysTableScan` mengeluarkan baris secara penstriman mengikut blok. Memori kekal malar semasa penomboran; predikat `oid = X`, `attrelid = X` atau `(relnamespace, relname)` akan ditafsirkan sebagai satu carian titik `SYS_META_OID`, tanpa menelusuri keseluruhan ruang nama.

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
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

`RoleScope` dalam `SessionAuth` menentukan skop keterlihatan fizikal: peranan peringkat pangkalan data hanya boleh membaca pangkalan data semasa, pentadbir organisasi boleh membaca keseluruhan organisasi, manakala pengguna super kluster merentasi organisasi. Pengasingan merentasi organisasi tidak bergantung pada `WHERE` SQL.

Kamus statik dijana semasa masa kompilasi: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` dan lain-lain; pertanyaan tidak memperuntukkan memori timbunan.

## Liputan direktori

- Direktori teras merangkumi evolusi lajur PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` yang mencerminkan suis keselamatan baris jadual, `pg_attribute.attgenerated`, serta `tableoid` dan `xmin` secara tersirat.
- OID untuk jujukan, kekangan, nilai lalai, polisi dan pencetus dijana mengikut urutan tetap daripada jadual peruntukan peringkat tangkapan yang sama: benih FNV-1a dengan penerokaan linear, OID yang telah disimpan dikekalkan terlebih dahulu, dan beberapa objek tidak akan pernah mempunyai nombor yang sama.
- `pg_roles`, `pg_user`, `pg_authid` dan `pg_db_role_setting` disintesis daripada direktori peranan organisasi: had sambungan, tempoh sah dan bendera kebenaran diambil daripada metadata peranan, manakala had tamat tempoh pangkalan data dan peranan masing-masing dipaparkan sebagai baris tetapan; jika metadata peranan sumber tidak disediakan, ia akan beralih kepada peranan sesi itu sendiri.
- `pg_database.datconnlimit` mencerminkan had sambungan pangkalan data; `0` (warisi/tiada had) dipetakan kepada `-1`.
- Paparan pemantauan meliputi papan pemuka dan pokok objek pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` dan lain-lain. `rolbypassrls` mencerminkan atribut `BYPASSRLS` sebenar peranan; pengguna super beralih kepada benar.
- Set lengkap `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` dan lain-lain.
- `pg_trigger` menjana baris pencetus dalaman daripada kekangan luaran; `pg_policy`/`pg_policies` memancarkan arahan polisi, mod longgar atau terhad dan senarai peranan; `pg_policies.schemaname` diselesaikan daripada skema milik jadual; `information_schema.triggers` dan `information_schema.sequences` disintesis secara masa nyata daripada direktori jadual dan jujukan.

## Paparan pengebilan

`pg_stat_org_usage`（9001）hingga `pg_billing_current`（9005）ialah paparan maya baca sahaja, dengan sifar storan bagi setiap organisasi.

`storage_byte_sec` menggunakan `u128` dan pemindahan tertunda: pangkalan data tidak aktif tidak menulis tong kosong, dan semasa membaca, ia mendarabkan saiz logik semasa dengan bilangan saat yang telah berlalu. `pg_stat_org_usage` mengumpulkan semua pangkalan data yang boleh dilihat dalam organisasi yang sama ke dalam satu baris; `storage_gb_month` dan `storage_gib_month` dalam `pg_billing_current` juga dikira berdasarkan saat bait yang telah dipindahkan.

## Fungsi sistem

`SysFuncEval` menilai `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, serta fungsi kebenaran dan perihalan. Perihalan pencetus, peraturan dan pembahagian dicari mengikut OID melalui kaedah pilihan `MetaSource`; carian indeks dan kekangan meliputi skop keterlihatan sesi（pentadbir organisasi dan pengguna super kluster boleh merentasi pangkalan data）, dan jika tiada, ralat tidak ditemui akan dikembalikan. `pg_get_viewdef` juga menerima OID paparan; `pg_database_size` mencari dalam pangkalan data yang boleh dilihat pada masa ini dan menyertakan bait indeks. Perubahan yang dibuat oleh `set_config` boleh dilihat dalam sesi yang sama.
