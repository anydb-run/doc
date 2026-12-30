# anydb_autoid

Peruntukan ID tambah automatik adaptif dan tetingkap memori berhad bagi anydb.

Setiap jujukan menyimpan satu julat ID yang telah diambil dalam memori, jadi sisipan biasa tidak lagi mengakses TiKV; hanya apabila tetingkap habis, satu kemas kini bersyarat dilakukan untuk mengambil julat seterusnya. Langkah bermula daripada 8; jika habis dalam masa 1 minit, ia digandakan. Selepas tempoh lengang tamat, ia dikurangkan mengikut penggunaan sebenar, sekali gus mengekalkan bilangan RPC yang rendah untuk sisipan pukal dan meminimumkan kekosongan selepas but semula atau penyingkiran.

Tetingkap disimpan dalam LRU berkapasiti tetap; satu teres boleh menampung sehingga `65536` jujukan secara berterusan, jadi peningkatan bilangan organisasi tidak akan meningkatkan penggunaan memori heap.

## Penggunaan

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Apabila percubaan semula konflik, ID terakhir yang belum digunakan dikitar semula di tempat tanpa meninggalkan kekosongan.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // INSERT berbilang baris mengambil satu julat berterusan sekali gus.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` dihantar oleh pemanggil; dalam ujian, sempadan TTL boleh dikawal dengan tepat; persekitaran pengeluaran menggunakan jam milisaat monotonik.

## Antara muka

### Tetingkap dan langkah

- `AutoIdKey`: Dibina menggunakan `AutoIdKey::system(kind, org_id, db_id)` atau `AutoIdKey::column(org_id, db_id, table_id, col_id)`; jujukan lajur mengekod nombor jadual 31 bit dan nombor lajur 32 bit ke dalam `seq_id`, manakala medan pengecam sistem ditandakan dengan bit tertinggi. `from_raw(org_id, db_id, seq_id)` membina semula kunci yang sama daripada tiga nilai yang diperoleh daripada `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` sepadan dengan jujukan SQL; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` sepadan dengan medan pengecam global kluster.
- `AutoIdCfg`：`max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`。
- Permulaan sejuk `step = 8`; jika tetingkap habis digunakan dalam tempoh TTL, `step = (step * 2).min(max_step)`。
- Apabila TTL tamat tempoh tetapi tetingkap belum habis, ID yang tinggal dibuang: jika tidak digunakan atau terbiar melebihi dua TTL, langkah ditetapkan semula kepada 8; jika lebih separuh telah digunakan, langkah asal dikekalkan untuk mengelakkan ayunan berhampiran ambang; jika tidak, langkah dikurangkan satu tahap mengikut `used.next_power_of_two()`。
- Setiap kali pengambilan, nilai dihadkan mengikut `type_max - current` dan tidak akan melebihi had atas jenis lajur; apabila benar-benar habis, `AutoIdErr::Overflow` dikembalikan, SQLSTATE ialah `22003`。

### Cache berhad

- `BoundedAutoIdCache`：slot `hio_slab::Slab`, senarai berantai dua hala `u32` jenis intrusif dan indeks `ihash::HashMap`; padanan, penyisipan, dan penyingkiran semuanya O(1)。
- Mendaftarkan `hio::try_register_reclaim`, mengurangkan kepada separuh kapasiti apabila tekanan memori; `reclaim(target_cnt)` boleh melakukan pemotongan secara aktif。
- `sweep_expired(now_ms)` membersihkan tetingkap yang tidak aktif; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` digunakan untuk pembatalan akibat DROP dan DDL jarak jauh, manakala `clear()` mengosongkan keseluruhan cache.
- Alokasi serentak untuk kunci panas yang sama digabungkan oleh `SingleFlight` setempat menjadi satu RPC storan, dan semua yang menunggu berkongsi tetingkap baharu。

### Kelompok dan kitaran hayat

- `alloc_batch(key, kind, count, now_ms)`：jika baki cache mencukupi, terus membahagikan; jika tidak mencukupi, membuat satu pengambilan mengikut `step.max(count.next_power_of_two()).max(count)`, memastikan julat berterusan dan meningkat secara tegas; jika baki jenis tidak mencukupi, `Overflow` dikembalikan, dan ID yang tinggal dalam cache dikekalkan untuk alokasi sebaris。
- `try_rollback_last(key, allocated_id)`：hanya apabila ID tersebut masih merupakan nilai terakhir yang telah diserahkan dalam tetingkap setempat, `next` ditarik balik untuk kegunaan percubaan semula `ON CONFLICT`。
- `rebase(key, kind, min_next_val, now_ms)`：menaikkan paras aras storan secara monotonik, dan menyegerakkan tetingkap setempat dengan paras aras yang dikembalikan; selepas `INSERT`, `setval`, atau `RESTART` secara eksplisit, tiada pertembungan akan berlaku。Hujung tetingkap setempat dinaikkan selaras dengan paras aras, dan selepas mencapai had atas jenis, tiada permintaan storan yang tidak perlu akan dibuat lagi。

### Storan

- Kuncinya ialah `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`：pada `SYS_AUTOID`, melakukan bacaan dahulu dan penulisan kemudian dengan `start_ts` yang sama; baris yang tiada menggunakan `Assertion::NotExist`, manakala baris yang wujud menggunakan `Assertion::Exist`; selepas konflik, cuba semula dengan penangguhan rawak terhad antara 1–16 milisaat, sehingga maksimum 16 pusingan, dan mengembalikan `40001` apabila had tercapai。
- `AutoIdStore::fetch_add_budget`：menghantar `TimeoutBudget` penyata daripada pemanggil ke operasi bacaan, pra-penulisan, dan penyerahan; menyemak tarikh akhir sebelum setiap pusingan, dan mengembalikan `57014` jika tamat tempoh。
- `MemAutoIdStore`：pelaksanaan memori bebenang tunggal untuk ujian dan operasi mesin tunggal; `pause_next_fetch()` ialah cangkuk ujian deterministik yang didedahkan hanya untuk pelaksanaan memori。
- `SysIdAllocator`：menyediakan alokasi untuk jadual, skema, paparan, jujukan, OID, nombor baris, nombor dokumen GIN, nombor tugas GC, dan nombor kerja DDL di atas cache tetingkap adaptif yang sama; semua nod tanpa keadaan berkongsi baris paras aras yang sama。
