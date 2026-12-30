# anydb_catalog

Direktori `u64` tanpa had, susun atur fizikal landasan tunggal `phys_table_id` dan luput pada tahap milisaat bagi anydb.

Ruang nama empat peringkat `OrgId -> DatabaseId -> SchemaId -> TableId` tiada had atas; metadata disimpan dalam jadual sistem terpelihara yang `phys_table_id`-nya dalam julat `1..=1023`. Objek tunggal disemak secara titik mengikut keperluan, manakala memori sentiasa hanya bergantung pada bilangan jadual panas.


## Penggunaan

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Pengenal pasti global diperuntukkan secara seragam oleh `anydb_autoid::SysIdAllocator`; lapisan direktori tidak lagi memegang pengagih tempatan.

## Antara muka

### Ruang nama dan jadual sistem

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: menyusun baris semakan titik mengikut `(org, database, schema, table)`.
- `SYS_META_OID`: carian songsang `(org, database, oid) -> obj_key`; julat `1..=16383` dikhaskan untuk objek pemula terbina dalam, manakala objek pengguna bermula daripada `16384`.
- Julat metadata CDC ialah `[SYS_META_DB, 64)`, merangkumi pangkalan data, skema, objek, OID songsang, jadual peranan dan jadual sistem organisasi; `meta_stream_range` menggunakan awalan jadual sembilan bait sebagai sempadan, merangkumi kedua-dua ruang baris `_r` dan ruang indeks `_i`.
- Jadual penyelarasan terletak dalam `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; `SYS_SSI_EPOCH=72` yang kerap digunakan. Semua ini tidak memasuki aliran metadata CDC.
- Kawasan sistem bukan CDC `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` meliputi keseluruhan julat, penyahkodan dan pengekodan kunci berakhir dengan `org_id_be || db_id_be || ... || node_id`, menyokong kemas kini tanpa kunci mengikut nod.
- `SYS_AUTOID`: aras air tetingkap tambah automatik, dengan kunci `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` memberikan julat tepat untuk pembersihan mengikut organisasi.
- `SYS_GC_LEASE`: pajakan bagi setiap penyelarasan GC Keyspace. Pemegangnya ialah pengenal pasti unik proses 128 bit, dengan masa luput diambil daripada milisaat fizikal TSO PD; `Catalog::acquire_gc_lease` menggunakan `start_ts` yang sama untuk melengkapkan pembacaan, penentuan luput dan penulisan CAS; jika tiada, ia mencetuskan `Assertion::NotExist`.
- `SYS_NODE_LEASE`: denyut jantung nod, merekodkan nombor nod, pemegang pajakan, versi skema yang telah digunakan dan `start_ts` transaksi aktif tertua.

Semua jadual sistem mematuhi `b't' || encode_i64(id) || b"_r"`, membolehkan penggunaan terus transaksi TiKV, Row v2 dan CDC. Lapisan direktori dan lapisan tambah automatik berkongsi teras penyerahan yang sama: apabila satu kawasan dan bilangan kunci tidak melebihi had, ia mencuba penyerahan satu fasa; jika `already_committed_ts` ditemui, ia berjaya serta-merta; semasa fasa pertama belum selesai, ia hanya mengesan status kunci primer secara baca; selepas memasuki fasa kedua, tiada pembatalan dihantar kepada kunci sekunder.

### Susun atur fizikal landasan tunggal `phys_table_id`

- Jadual fizikal, skema, paparan, jujukan, OID, nombor baris, nombor dokumen GIN, nombor tugas GC dan nombor tugasan DDL semuanya diperuntukkan oleh tetingkap monoton tanpa keadaan `anydb_autoid`; semua nod pengiraan berkongsi baris aras air yang sama.

### Cache dan luput

- `BoundedLru`: slot `hio_slab::Slab` digabungkan dengan senarai berantai dua hala intrusif; padanan, penyisipan dan penyingkiran semuanya O(1); jadual slot dan indeks berkembang mengikut keperluan, manakala slot kosong dipotong dan kontainernya dibebaskan semasa kitar semula.
- `CatalogCache` menyimpan `Rc<TableMeta>` dan sambungan dialek, dengan sifar salinan apabila terdapat padanan; `get_cached` terus mengembalikan entri yang dikongsi.
- `CatalogInvalidation`: mesej `Copy` yang hanya mengandungi lima `u64`, boleh disiarkan merentas teras melalui mesh `hio`; `table_id == 0` menandakan pengosongan keseluruhan cache, manakala nilai lain hanya menyingkirkan jadual sasaran. `apply_invalidation` hanya meminjam `&self`.
- `MetaStream::invalidation`: memancarkan peristiwa CDC dalam julat metadata sembilan bait kepada mesej luput; kunci bukan metadata dilangkau tanpa sebarang peruntukan.

### Model metadata

- `ColumnMeta`: `col_id >= 1`, `default_val` menyokong penambahan lajur tanpa tulis semula pada Row v2, manakala `attgenerated` membezakan antara lajur biasa, lajur dijana tersimpan dan lajur dijana maya.
- `ConstraintMeta`：Menyokong kekangan `NOT NULL` berkelas pertama PostgreSQL 17+（`contype = 'n'`）serta `conenforced`, `conperiod`。
- `IndexMeta`：Menyimpan bait ungkapan susunan, `nulls_not_distinct`, lajur `INCLUDE` dan status dalam talian.
- `OrgMeta`：`timeout_ceiling` ialah autoriti tertinggi organisasi, `max_conn` mengawal had sambungan organisasi (`0` bermaksud tanpa had), `require_tls` memaksa TLS mengikut organisasi.
- `DatabaseMeta`：Selain nama pangkalan data, pemilik dan maklumat susunan, medan `timeout_ceiling` dan `max_conn` ditambahkan; semasa ditulis, nilai tidak boleh lebih luas daripada organisasi induk.
- `RoleMeta`：Disimpan mengikut `(org_id, role_id)`, indeks nama dibina pada `(org_id, name)`; mengandungi `scope`, `allowed_db_id`, penanda log masuk serta cipta-pangkalan/cipta-peranan/auditar/kembar ganding, `conn_limit`, `rolvaliduntil`, sub-pemeteran SCRAM dan `timeout_ceiling`. Organisasi berbeza boleh masing-masing memiliki peranan bernama sama seperti `app`, `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`：Semasa ditulis, pastikan lapisan anak tidak lebih luas daripada organisasi; pelanggaran had mengembalikan SQLSTATE `42501`, peranan bernama sama dalam organisasi yang sama mengembalikan `42710`; ciptaan dan pengubahsuaian nama bergantung pada penyataan ketiadaan untuk menjamin keunikan indeks nama, manakala pemadaman dan pengubahsuaian nama secara serentak menguruskemulih indeks nama.
- `TableMeta.tier_policy`：Penggredan panas-dingin dan strategi tulis, lalai `HOT_ONLY`.
- `DatabaseMeta`：Menyempurnakan `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Enkod hanya mempunyai satu format padat piawai: medan teras tetap diikuti ekor TLV dialek pilihan. Lajur tatasusunan secara serentak menyimpan kedua-dua representasi `*Array` khusus dan `AnyArray + elem_type`, dengan `elem_type` selamat pusingan penuh.
- Semua operasi tulis kompaus melengkapkan baca-semak dan pratatulis dalam `start_ts` yang sama; `register_table` merekodkan paras tanda air pembatalan yang diperhatikan sebelum menulis, kemudian mengisi semula cache mengikut kesegaran selepas penghantaran.
