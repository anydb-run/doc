# anydb_catalog

Katalog `u64` tak terbatas anydb, tata letak fisik rel tunggal `phys_table_id`, dan invalidasi beresolusi milidetik.

Namespace empat tingkat `OrgId -> DatabaseId -> SchemaId -> TableId` tidak memiliki batas atas; metadata disimpan di tabel sistem reservasi dengan `phys_table_id` `1..=1023`, kueri point-lookup per objek sesuai kebutuhan, dan memori yang berada secara permanen hanya berbanding lurus dengan jumlah tabel hotspot.


## Penggunaan

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Identitas global secara seragam dialokasikan oleh `anydb_autoid::SysIdAllocator`; lapisan katalog tidak lagi memegang allocator lokal.

## Antarmuka

### Namespace dan Tabel Sistem

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: baris point-lookup yang diorganisasi berdasarkan `(org, database, schema, table)`.
- `SYS_META_OID`: pencarian balik `(org, database, oid) -> obj_key`; `1..=16383` secara tetap dialokasikan untuk objek bootstrap bawaan, dan objek pengguna dimulai dari `16384`.
- Rentang metadata CDC adalah `[SYS_META_DB, 64)`, mencakup database, skema, objek, OID balik, tabel peran, dan tabel sistem organisasi; `meta_stream_range` menggunakan prefix tabel sembilan byte sebagai batas, sekaligus mencakup ruang baris `_r` dan ruang indeks `_i`.
- Tabel koorditasi berada di `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; yang berfrekuensi tinggi adalah `SYS_SSI_EPOCH=72`. Semuanya tidak masuk ke dalam stream metadata CDC.
- Zona sistem non-CDC `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` mencakup seluruh rentang ini, dan kode-urain kunci diakhiri dengan `org_id_be || db_id_be || ... || node_id`, mendukung pembaruan per node tanpa penguncian.
- `SYS_AUTOID`: watermark jendela auto-increment, dengan kunci `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` memberikan rentang yang tepat untuk pembersihan per organisasi.
- `SYS_GC_LEASE`: sewa (lease) untuk setiap koordinator GC per Keyspace. Pemegangnya adalah identifikasi unik proses 128-bit, dan waktu kedaluwarsa diambil dari milidetik fisik PD TSO; `Catalog::acquire_gc_lease` menggunakan `start_ts` yang sama untuk menyelesaikan pembacaan, penetapan kedaluwarsa, dan penulisan CAS; baris yang tidak ada mengikuti `Assertion::NotExist`.
- `SYS_NODE_LEASE`: detak jantung node, merekam nomor node, pemegang sewa, versi skema yang telah diterapkan, dan `start_ts` transaksi aktif tertua.

Semua tabel sistem mengikuti format `b't' || encode_i64(id) || b"_r"`, dan dapat langsung menggunakan transaksi TiKV, Row v2, dan CDC. Lapisan katalog dan auto-increment berbagi kernel commit yang sama: ketika berada di satu region dan jumlah kunci tidak melampaui batas, dicoba commit satu fase; jika mengenai `already_committed_ts`, berhasil secara langsung; ketika commit satu fase belum terputuskan, hanya dilakukan probe read-only terhadap status kunci utama; setelah masuk fase kedua, tidak lagi mengirim rollback untuk kunci sekunder.

### Tata letak fisik rel tunggal `phys_table_id`

- Tabel fisik, skema, tampilan (view), sequence, OID, nomor baris, nomor dokumen GIN, nomor tugas GC, dan nomor pekerjaan DDL secara seragam dialokasikan oleh jendela monotonik stateless dari `anydb_autoid`; semua node komputasi berbagi baris watermark yang sama.

### Cache dan Invalidasi

- `BoundedLru`: slot `hio_slab::Slab` ditambah linked list dua arah invasif; hit, insert, dan eviction semuanya O(1); tabel slot dan indeks bertambah sesuai kebutuhan, dan saat reclamation idle dilakukan pemotongan serta pelepasan kontainer.
- `CatalogCache` menyimpan `Rc<TableMeta>` dan ekstensi dialek; saat hit, zero-copy; `get_cached` secara langsung mengembalikan entri bersama.
- `CatalogInvalidation`: pesan `Copy` yang hanya berisi lima `u64`, dapat disiarkan lintas-inti melalui mesh `hio`; `table_id == 0` berarti mengosongkan seluruh cache, dan sisanya hanya mengeliminasi tabel target. `apply_invalidation` hanya meminjam `&self`.
- `MetaStream::invalidation`: memproyeksikan peristiwa CDC dalam rentang metadata sembilan byte menjadi pesan invalidasi; kunci non-metadata dilewati dengan alokasi nol.

### Model Metadata

- `ColumnMeta`: `col_id >= 1`, `default_val` mendukung penambahan kolom tanpa penulisan ulang pada Row v2, dan `attgenerated` membedakan kolom biasa, kolom generated tersimpan, dan kolom generated virtual.
- `ConstraintMeta`: mendukung konstrain `NOT NULL` kelas pertama di PostgreSQL 17+ (`contype = 'n'`) serta `conenforced` dan `conperiod`.
- `IndexMeta`: menyimpan byte ekspresi ordinal, `nulls_not_distinct`, kolom `INCLUDE`, dan status online.
- `OrgMeta`: `timeout_ceiling` adalah otoritas tingkat teratas organisasi, `max_conn` membatasi jumlah koneksi organisasi (`0` berarti tanpa batas), `require_tls` memaksa TLS per organisasi.
- `DatabaseMeta`: selain nama basis data, pemilik, dan informasi pengurutan, ditambahkan `timeout_ceiling` dan `max_conn`; saat penulisan tidak boleh lebih longgar dari organisasi pemiliknya.
- `RoleMeta`: disimpan berdasarkan `(org_id, role_id)`, indeks nama dibuat berdasarkan `(org_id, name)`; mencakup `scope`, `allowed_db_id`, flag login dan pembuatan basis data/peran/audit/replikasi, `conn_limit`, `rolvaliduntil`, sub-pemvalidasi SCRAM, dan `timeout_ceiling`. Organisasi berbeda dapat masing-masing memiliki peran bernama sama seperti `app`, `readonly`, dst.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: saat penulisan, memvalidasi bahwa level turunan tidak lebih longgar dari organisasi; pelanggaran batas mengembalikan SQLSTATE `42501`, peran bernama sama dalam satu organisasi mengembalikan `42710`; pembuatan dan pengubahan nama menggunakan asersi tidak-ada untuk menjamin keunikan indeks nama; penghapusan dan pengubahan nama secara sinkron memelihara indeks nama.
- `TableMeta.tier_policy`: stratifikasi panas-dingin dan strategi penulisan, default `HOT_ONLY`.
- `DatabaseMeta`: melengkapi `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Penkodean hanya memiliki satu format ringkas normatif: field inti tetap diikuti ekor TLV dialek opsional. Kolom array secara bersamaan mempertahankan dua representasi, yaitu `*Array` spesifik dan `AnyArray + elem_type`, dengan `elem_type` yang dapat bolak-balik tanpa kehilangan data.
- Semua operasi tulis komposit menyelesaikan validasi baca dan pra-tulis dalam `start_ts` yang sama; `register_table` mencatat watermark inaktivitas yang diamati sebelum penulisan, dan setelah commit mengisi ulang cache berdasarkan kesegaran.
