# anydb_index

anydb ikincil indeksleri, kümeleme değerleri, vektör indeksleri ve çevrimiçi geri doldurma.

Anahtar-değer kodlaması TiKV 9 `IndexScanExecutor` ile sıkı şekilde hizalanır: benzersiz kümeleme indeksleri `IndexValueForClusteredIndexVersion1` içine yazılır; normal indekslerde handle, anahtarın sonuna eklenir. PostgreSQL'in `NULLS DISTINCT` ve `NULLS NOT DISTINCT` seçeneklerinin her ikisi de kesin semantiğe sahiptir. Kısmi indeksler ve ifade indeksleri yazılmadan önce yerel olarak değerlendirilir; `INCLUDE` kapsamındaki sütunlar yerel değer olarak saklanır ve `KvScan` tarafından çözümlenir, TiKV'ye itilmez.

Vektör indeksleri KV komşuluk listesi ve `VectorFloat32` ikili düzeni sağlar; Mode A'nın `[0x04, scope]` bölümlemesine göre ayrılır ve L2, kosinüs ile iç çarpım aramalarını destekler. Çevrimiçi indeks oluşturma `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` durum makinesini kullanır; yalnızca `Public` durumu optimizör tarafından görülebilir.

## Kullanım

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

  // Anahtar sütunlarını, INCLUDE sütunlarını ve handle'ı çözer; tabloya geri dönüş gerektirmez.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Arayüz

### Anahtar ve değer

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` sabit sekiz bayttır; `Common` (tüm Mode A tablolarını içerir) sürümlü başlık olan `tail_len | 125 | 1 | 127 | u16_be(len)` kullanır.
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT` ayarına göre handle'ın ve değer işaretçisinin eklenip eklenmeyeceğine karar verir; `IndexSpec::key_of` yalnızca anahtarı kodlar ve silme ile kapsam indekslerinde yeniden kullanım için kullanılır.
- `IndexSpec`, ilk kullanıldığında paylaşılan anahtar önekini önbelleğe alır; sonraki girdiler ve çözümler için düzen doğrulaması tekrarlanmaz.
- `IndexSpec::decode`: Anahtar sütunlarını, `INCLUDE` sütunlarını ve handle'ı geri yükler.
- `supports_tikv_index_pushdown`: `INCLUDE` sütunları varsa `false` döndürür.

### Kısmi indeksler ve ifade indeksleri

- `ExprPlan`: `compile_expr` tarafından dizindeki baytlardan derlenir ve `anydb_expr`'in düzleştirilmiş IR değerlendirmesini yeniden kullanır.
- `Maintainer::on_update`: Koşul `false/NULL <-> true` arasında değiştiğinde yalnızca ilgili girdiler eklenir veya silinir.

### Vektör indeksleri

- `KvHnsw`: Komşuluk satırları, vektör satırları, mezar taşı satırları ve birleştirilmeyi bekleyen kuyruk için anahtar aralıkları; Mode A etki alanı bunları doğal olarak izole eder.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: Yazma, birleştirme, mezar taşı işaretleme ve arama; arama, seyrek grafikte sınırlı komşuluklarla tamamlanır ve tam vektör taramasına düşmez.
- `KvHnswIndex::with_logical_prefix`: Çağıran tarafın mantıksal önekini SQL fiziksel tablo önekiyle değiştirir; Valkey Search gibi SQL dışı motorların bağımsız organizasyon ve geri kazanım alanlarında aynı uygulamayı paylaşmasını sağlar.
- `KvHnswIndex::with_hnsw_params`: İlk yazma yapılandırma satırında kullanılacak `M` ve `EF_CONSTRUCTION` değerlerini belirtir.
- `UpperLayerCache`: `BoundedLru` tabanlı, komşuluk satırları için salt okunur önbellek; isabet durumunda ek mezar taşı satırı okunmaz ve birleştirme yalnızca değiştirilen anahtarı geçersiz kılar.

### Çevrimiçi geri doldurma

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: Duruma göre yazma ve silme işlemlerinin sürdürülüp sürdürülmeyeceğine karar verir.
- `write_reorg_batch`: Tek bir TiKV işleminde sınırlı sayıda geçmiş girdi yazar; bir aşamalı onaylamada `one_pc_commit_ts` döndürüldüğünde işlem doğrudan sonlanır, ek `Commit` gönderilmez. İki aşamalı onaylamada `min_commit_ts` ile `tso` değerlerinden büyüğü alınır; onaylama başarısız olursa kilitler mümkün olduğunca geri alınır. `NULLS DISTINCT` düşürülen girdilere artık `Assertion::NotExist` eklenmez; tekrarlanan geri doldurmalar yanlışlıkla benzersizlik çakışması olarak algılanmaz.
