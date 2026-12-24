# anydb_index

anydb-nin ikili indeksləri, klasterləşdirilmiş qiymətlər, vektor indeksləri və onlayn yenidən doldurması.

Açar-qiymət kodlaşdırması TiKV 9-dakı `IndexScanExecutor` ilə ciddi şəkildə uyğunlaşdırılır: yeganə klasterləşdirilmiş indeks `IndexValueForClusteredIndexVersion1`-ə yazılır, adi indekslər isə tutacağı açarın sonuna əlavə edir; PostgreSQL-dəki `NULLS DISTINCT` və `NULLS NOT DISTINCT` hallarının hər ikisinin aydın semantikasi var. Qismən indekslər və ifadə indeksləri yazılışdan əvvəl yerli olaraq qiymətləndirilir, `INCLUDE` ilə əhatə olunan sütunlar yerli qiymət şəklində saxlanılır və `KvScan` tərəfindən dekodlanır, TiKV-ə ötürülmür.

Vektor indeksi KV qonşuluq cədvəli və `VectorFloat32` ikili düzümünü təqdim edir; Mode A-dakı `[0x04, scope]` bölgüsünə əsasən bölgülənir və L2, kosinus oxşarlığı, həmçinin daxili hasil axtarışlarını dəstəkləyir. Onlayn indeks quruluşu `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` vəziyyət maşınından istifadə edir və yalnız `Public` vəziyyəti optimallaşdırıcı üçün görünür.

## İstifadə

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // Cədvələ yenidən müraciət etmədən açar sütunlarını, `INCLUDE` sütunlarını və tutacağı dekod edir.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Arayüz

### Açar və qiymət

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` sabit səkkiz baytdır; `Common` (bütün Mode A cədvəllərini əhatə edir) versiyalaşdırılmış başlığı `tail_len | 125 | 1 | 127 | u16_be(len)` şəklində istifadə edir.
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT` əsasında tutacağın və qiymət nişanının əlavə edilib-edilməyəcəyinə qərar verir; `IndexSpec::key_of` yalnız açarı kodlaşdırır, sil
- `IndexSpec` ilk istifadədə ortak açar prefix-ini önbelleyə saxlayır; sonrakı elementlər və decode əməliyyatları artıq layout-un təkrar yoxlanmasını tələb etmir.
- `IndexSpec::decode`: açar sütunlarını, `INCLUDE` sütunlarını və handle-ları bərpə edir.
- `supports_tikv_index_pushdown`: `INCLUDE` sütunları mövcud olduqda `false` qaytarır.

### Qismən indekslər və ifadə indeksləri

- `ExprPlan`: `compile_expr` tərəfindən kataloqdakı baytlardan tərcümə olunur, `anydb_expr`-in düz IR qiymətləndirməsindən istifadə edir.
- `Maintainer::on_update`: predikat `false/NULL <-> true` arasında dəyişəndə, yalnız uyğun elementlər əlavə və silinir.

### Vektor indeksləri

- `KvHnsw`: qonşu sətirlər, vektor sətirləri, qəbir daşı sətirləri və birləşdirilmə gözləmə növbəsinin açar diapazonları; Mode A məhdudiyyəti təbiətən ayrılır.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: yazma, birləşdirmə, qəbir daşı və axtarış; axtarış seyrək qrafda məhdud qonşuluqla tamamlanır, bütün vektor skanına düşmür.
- `KvHnswIndex::with_logical_prefix`: çağırıcının məntiqi prefix-ini SQL fiziki cədvəl prefix-inə əvəz edir; Valkey Search kimi qeyri-SQL mühərimlərinin müstəqil təşkilat və geri qaytarma sahələrində eyni tətbiqatı ortaq istifadə etməsini təmin edir.
- `KvHnswIndex::with_hnsw_params`: ilk yazma zamanı konfiqurasiya sətirində istifadə olunan `M` və `EF_CONSTRUCTION`-u təyin edir.
- `UpperLayerCache`: `BoundedLru`-ə əsaslanan qonşu sətirlərin yalnız oxuma önbelleyi; xit olduqda əlavə qəbir daşı sətiri oxunmur, birləşdirmə yalnız dəyişdirilmiş açarları passivləşdirir.

### Onlayn geri doldurma

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: vəziyyətə əsasən yazma və silmənin saxlanılmasına qərar verir.
- `write_reorg_batch`: bir TiKV transaksionsunda məhdud sayda tarixi element yazır; bir mərhələli commit `one_pc_commit_ts` qaytaranda birbaşa bitir, əlavə `Commit` göndərilmir. İki mərhələli commit `min_commit_ts` və `tso`-nun böyüyünü götürür, commit uğursuz olduqda qəflətləri mümkün qədər geri qaytarır. `NULLS DISTINCT` aşağı endirilmiş elementlərə artıq `Assertion::NotExist` əlavə edilmir, təkrar geri doldurma zamanı yalan unikalik toqquşması yaranmır.
