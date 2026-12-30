# anydb_partition

anydb'nin bildirimci bölümleme katmanı.

`RANGE`, `LIST`, `HASH` ve çok katmanlı alt bölümler tek bir bölüm dizinini paylaşır. Her bölümün bağımsız bir `phys_table_id`'si vardır; `DROP PARTITION` yalnızca tek bir fiziksel aralığı yok eder, işlem süresi geçmiş satır sayısıyla ilişkisizdir.

Bölüm kırpma, TiKV tarafından henüz uygulanmamış olan `TypePartitionTableScan`'e bağlı değildir: planlayıcı önce koşullara göre kırpma yapar, ardından hedeflenen bölümleri sınırlı eşzamanlılığa sahip `Append` işlemlerine genişletir. Aralık yönlendirmesi, sürekli sınırlar üzerinde ikili arama; liste yönlendirmesi, tek bir normalleştirilmiş demet araması; karma yönlendirmesi ise tek bir modülüs aramasıdır.

Bölümler arası `UPDATE` işlemlerinde kaynak ve hedef fiziksel tablolar farklıysa tek aşamalı onaylama yasaklanır ve tüm işlemler tek bir Percolator işlemi üzerinden yürütülür. Materyalleştirilmiş görünümlerin yenilenmesi ve CDC artıklı bakımı için `anydb_ddl` bölümüne bakınız.

## Kullanım

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // Tek bir bölüm hedeflendiğinde yalnızca bir tarama gönderilir; on binlerce bölüm hedeflendiğinde bile pencere bütçeyi aşmaz.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Arayüzler

### Bölüm dizini

- `SchemeCfg`, `PartitionScheme::new`: bölüm anahtarını, stratejisini ve kök tablo kimliğini bildirir; oluşturma sırasında sınır genişliği, türü ve örtüşme kontrol edilir.
- `PartitionMeta`: bölüm adı, mantıksal tablo numarası, fiziksel tablo numarası, isteğe bağlı `TierPolicy` geçersiz kılması ve yaşam döngüsü durumu.
- `PartitionDirectory::route`: her katmanın bölüm anahtarına göre yaprak bölümlere yönlendirme yapar; `INSERT`/`UPDATE` işlemleri tarafından kullanılır.
- `PartitionDirectory::prune`: `PartPred`'e göre kırpma yapar ve aralık sırasına göre düzenlenmiş yaprak listelerini döndürür; `Detached` bölümler otomatik olarak hariç tutulur.
- `PartitionDirectory::attach`, `create_default`: yeni bir bölüm eklenmeden önce `DEFAULT` bölümündeki mevcut satırları tarar; yeni sınırlara veya açıkça belirtilen bir bölüme denk gelen satırları reddeder.
- `PartitionDirectory::set_tier_policy`: bölüme göre tablo düzeyi stratejisini geçersiz kılar; `Hash` bölümler, aralık tabanlı otomatik katmanlamayı reddeder.
- `begin_detach`, `poll_detach`, `drop_partition`: iki aşamalı ayırma işlemi; önce yeni yazma işlemlerini reddeder ve bu bölüm ile alt ağacındaki her yaprak fiziksel tablodaki eski işlemlerin bitmesini bekler, ardından bu fiziksel tabloları yok eder; başarısızlık durumunda tekrar tekrar çağrılabilir.
- `PartitionDirectory::publication_identity`: `publish_via_partition_root` doğruysa mantıksal tablo numarası kök tablodan alınır; fiziksel tablo numarası her zaman yaprak bölüme işaret eder.

### Yayılım ve sıralı erken durdurma

- `FanoutBudget`: `kv/flow`'un uyarlanabilir penceresini sarmalar; `max_in_flight` tek bir penceredeki eşzamanlılık üst sınırını belirler.
- `AppendPlan::execute`: taramaları pencere bazında onaylar; ana işlem pencere içinde eşzamanlı olarak yürütür. Pencere sayısı bölüm sayısıyla doğrusal olarak artarken, aynı anda yürütülen tarama sayısı sınırlı kalır.
- `AppendPlan::execute_stream`: her sayfa tamamlandığında çağırana tüketmesi için iletir ve geçmiş bölüm satırlarını tutmaz; geri çağırma `ControlFlow::Break` döndürdüğünde işlem derhal durdurulur, sonraki bölümler taranmaz ve her pencere başlangıcında komut bütçesi kontrol edilir.
- `OrderedAppendPlan`: `ORDER BY` ifadesi tam bir aralık bölüm anahtarıyla başlıyor ve kalan bir filtreleme koşulu yoksa, bölümler sırasına göre tarama yapar ve erken durur; varsayılan bölümler, aralık dışı stratejiler veya uyumsuz sıralamalar durumunda otomatik olarak normal `Append`'e geri dönülür. Kısa sayfaların tüketilmemesi, ana işlemin sözleşmeyi ihlal ettiği olarak kabul edilir.

### Bölümler arası satır taşıma

- `MovePlan`: kaynak/hedef yolları, iki katmanlı bölüm anahtarları, eski ve yeni satırlar ile bunların indeks girdileri ve yeniden kontrol edilmesi gereken benzersizlik kısıtlamaları.
- `move_row`: eski satırı kilitler ve değerinin plandaki eski satırla tutarlı olup olmadığını doğrular; eski satırı ve indekslerini siler, hedef sınırları ve benzersizlik kısıtlamalarını doğrular, yeni satırı ve indekslerini ekler; PostgreSQL sırasına göre `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` ve `RETURNING` tetikleyicilerini çalıştırır; `BEFORE UPDATE` olayı hem OLD hem de NEW değerlerini taşır. Kilitlenen değerin tutarsız olması durumunda `40001` hatası döndürülerek, eşzamanlı olarak değiştirilmiş satırların taşınması engellenir.
- Kaynak ve hedef fiziksel tablolar farklı olduğunda `MoveTxnReq::forbid_one_pc` her zaman true olur; arka uç yine de tek aşamalı onaylama sırasında hata döndürür.
- `MoveHost`: işlem içinde kilitleme, satır ve indeks okuma/yazma, benzersizlik tespiti ve tetikleyicilerden sorumlu `!Send` ana rolü.
