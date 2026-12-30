# anydb_fts

anydb'nin üç ikincil yeteneği: tam metin arama, satır düzeyinde güvenlik ve küme olay bildirimleri.

Üç alt sistem birbirinden bağımsızdır ve hepsi tek çekirdek sahipliği tasarımına göre yapılandırılmıştır: oturumlar, plan önbellekleri ve depolama tutamaçları iş parçacıkları arasında paylaşılmaz; çekirdekler arası iletişim yalnızca `hio_mesh` aracılığıyla mesaj gönderilerek gerçekleştirilir.

## Tam metin arama

`TsVector`, sözlük sırasına göre düzenlenmiş terimleri, konumları ve ağırlıkları saklar; `TsQuery` ise `&`, `|`, `!` ve `<->` konum ifadelerini destekler.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

İngilizce yapılandırma duraklama kelimelerini atar, ancak konum sayımı normal şekilde ilerler; bu nedenle duraklama kelimelerini aşan ifade aralıkları PostgreSQL ile tutarlıdır. Kelime ayrıştırma yalnızca ASCII küçük harfe dönüştürme yapar; çok baytlı karakterler orijinal baytlarıyla korunur.

Ters indeks, bir posting list'in tamamını tek bir anahtar içine koymaz. Tüm satırlar `t{phys}_i{idx}{scope}` ön ekini paylaşır; `ShardedGin::with_prefix`, SQL dışı motorların `v{org}{db}V{ver}` mantıksal ön ekine geçmesine olanak tanır:

- `\x00 || terim || \x01 || u48 parçası`: Sıkıştırılmış parça; değer `roaring::RoaringBitmap` türündedir ve her parça en fazla `2^16` belge ofseti içerir.
- `\x02 || doc_id`: Belgeden tutamaça yönelik sıkıştırılmış satır; `\x03 || tür || tutamak`: Tutamaktan belge numarasına yönelik satır.
- `\x04 || terim || \x01 || doc_id`: Çevrimiçi yazma işlemlerinde kullanılan `+1` / `-1` artış değeri.
- `\x06 || doc_id`: Tam `tsvector`; yalnızca ifade veya sıralama doğrulaması gerektiğinde okunur.
- `\x07 || doc_id`: BM25 istatistik satırı; belge uzunluğunu ve her terimin frekansını kodlar, bu nedenle sıralama sırasında tam vektörün yeniden okunmasına gerek kalmaz.

Belge numaraları, `anydb_autoid`'in `GinDoc` dizisi tarafından atanır; yeniden başlatma, silme veya sıkıştırma işlemleri bu diziyi geriye almaz.

Mantıksal değerlendirme, önce sorguyu son ek programına derler, ardından yinelemeli olarak yürütür; her düğüm için ayrı bir sarılmış future oluşturmaz. `Not`, belge satırlarını akışlı bir şekilde tümleyen tarama ile işler ve tüm belgeleri önceden somutlaştırmaz; `And`'in olumsuz öğeleri doğrudan önceki öğenin sonuçlarından çıkarılır. İfade olumsuzlaması ve ağırlıklı olumsuzlama hâlâ konuma veya ağırlığa göre kesin doğrulama gerektirdiğinden, tüm adaylar korunur ve tabloya geri dönme doğrulamasıyla daraltılır. Tabloya geri dönme doğrulaması, `SCAN_PAGE` ile sayfalar halinde vektörleri ve tutamaçları okur; geniş sorgular tüm vektörleri aynı anda bellekte tutmaz.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Üretim ortamında `TiKvGinStore`, `GinStore`'u mevcut `SqlTxn`'e bağlar; her okuma/yazma yöntemi önce çağırıcının `TimeoutBudget` değerini kontrol eder ve uygular; süre aşan bütçeler, toplu istekler gönderilmeden önce `Error::Timeout` döndürür. `GinStore`'un geri kalan uygulaması gömülü sistemler ve testler için kullanılabilir.

## Satır düzeyinde güvenlik

`RlsPolicy`, bir `pg_policy` satırına karşılık gelir. `RlsPlanner::compile`, bir `RlsRequest`'i `using`, `check`, güvenlik bariyeri ve plan önbellek anahtarına derler.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Kuralların birleştirilmesi PostgreSQL ile tutarlıdır: `PERMISSIVE` politikalar önce `OR` yapar, `RESTRICTIVE` politikalar ardından `AND` yapar; iki grup arasında `AND` uygulanır. Uygulanabilir hiçbir gevşek politika olmadığında varsayılan olarak reddedilir. Bir politikanın `role_li` alanının boş olması `PUBLIC` anlamına gelir.

`WITH CHECK`, `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` ve `COPY FROM` işlemlerini kapsar. Güncelleme ifadelerinde `WITH CHECK` belirtilmemişse `USING`'e geri dönülür. Doğrulama başarısız olursa `Error::RlsViolation` döndürülür ve SQLSTATE `42501` olur; hata raporunda yalnızca `USING`'e katılan veya sadece `SELECT` için kullanılan değil, `WITH CHECK` ifadesine gerçekten katkıda bulunan ilk politika bildirilir.

`LEAKPROOF` bariyeri, politika koşulunu iki kısma ayırır:

- `barrier.pushdown` yalnızca sızıntıya karşı güvenli (leakproof) ifadeleri içerir ve depolama veya indeks katmanına güvenle indirilebilir;
- `barrier.local` ise geri kalan ifadeleri içerir ve bariyerin üzerinde değerlendirilmelidir.

Kullanıcı tarafından sağlanan sızıntıya karşı güvenli olmayan koşullar asla politika koşullarından önce yürütülmez; `1 / (secret - 10)` ifadesi, politika tarafından gizlenen satırları göremez. `AND` öğe öğe ayrıştırılır; bir `OR` içinde sızıntıya karşı güvenli olmayan tek bir dal bile varsa, tüm `OR` yerel olarak kalır.


`PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` plan önbellek anahtarı, görünüm güvenlik bağlamı çözümlendikten sonraki geçerli rolü ve koşula sabitlenmiş A şeması etki alanını içerir. `SECURITY DEFINER` görünümleri, sahip rolüne göre politikalarla eşleşir ve `SecurityMode::definer` aracılığıyla sahibinin `bypass_rls`/`is_owner` bayraklarını açıkça taşır; bu nedenle `BYPASSRLS` veya tablo sahibi kimliğine sahip bir çağırıcı bile bu fonksiyonun izinlerini yükseltemez. `SECURITY INVOKER` ise çağırıcının kendi bayraklarını kullanır.

`INSERT ... ON CONFLICT DO UPDATE` ve `MERGE` ifadeleri tek bir komutta birden fazla daldan geçebilir. `RlsPlan::branch_check_li` ve `branch_using_li`, her eylem için ayrı koşul listeleri tutar; `enforce_branch` ve `visible_branch` yalnızca fiilen yürütülen dalları doğrularken, `enforce` tüm dalların muhafazakâr `AND` birleşimini korur.

`FilterPlan::barrier`, politika koşulları ile kullanıcı koşullarının birleştirilmesinden sonra hâlâ bir bariyere ihtiyaç olup olmadığını belirtir; politikaların tümü sızıntıya karşı güvenli olsa bile, kullanıcı koşulları sızıntıya karşı güvenli değilse bu bayrak yine de true olur.

## Küme bildirimleri

`NotifyBuffer`, `NOTIFY` işlemlerini işlem içinde geçici olarak depolar:

- Yük sınırı 8000 bayt, kanal adı sınırı 63 bayttır;
- Aynı işlem içinde `(kanal, yük)` çiftleri benzersizleştirilir;
- `SAVEPOINT` derinliği kaydeder, `RELEASE` iç katmandaki bildirimleri üst katmana birleştirir, `ROLLBACK TO` ise yalnızca iç katmandakileri atar;
- `commit_buffer`, yalnızca çağırıcı taraf `COMMIT` gerçekleştirdiğinde aynı işlemin `MutationOverlay` yapısına canlılık bildirimi yazar.

`SYS_NOTIFY_LOG` anahtarları şunlardır:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Tüm taramalar ve GC işlemleri `(org_id, database_id)` önekiyle başlar; kuruluşlar arası görünmez. Zaman dilimleri TSO fiziksel milisaniyeleri esas alınarak 60 saniyede bir bölünür; GC yalnızca tam dilimleri siler, mevcut dilime dokunmaz.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` oluşturulurken başlangıç `now_tso` değerini alır ve bu zaman damgasından itibaren aboneliği başlatır; daha erken tarihli geçmiş verileri yeniden oynatmaz. `poll` her çağrıda bu su seviyesinden yeniden tarama yapar ve kalıcılaştırılmış anahtarlara göre çakışmaları giderir: anahtarlar `start_ts` sırasına göre dizilir, ancak işlemler commit sırasına göre görünür; eğer su seviyesi için anahtar sırası kullanılsaydı, geç commit edilen uzun işlemler kalıcı olarak atlanırdı. Çakışma giderme kümesi bu doğruluğun bedelidir; `advance_since_ts` su seviyesini GC açısından güvenli commit sınırına ilerletir ve bu sınırın altındaki tüm anahtarları temizleyerek uzun süreli aboneliklerde küme boyutunun sınırlı kalmasını sağlar.

`poll`, `'A'` çerçevesini hedef oturum kuyruğuna koyar, ardından `WakeMatrix` içindeki `CoreWakeGate` ile ilgili Worker Core'u uyarır; çalışmakta olan çekirdekler sistem çağrısı üretmez, yalnızca uyku durumundan çıkış kenarında gerçek uyarılma gerçekleşir. `drain_core_frame_li`, bir çekirdeğin bekleyen tüm çerçevelerini Infra Core'a devreder; Infra Core bunları mesh üzerinden gönderir. Nihayetinde `SessionNotifyQueue` Worker Core'un kendisi tarafından tutulur ve `ready_for_query` çağrılarak serbest bırakılır.

Her oturumun çerçeveleri yalnızca `ReadyForQuery('I')` sınırında gönderilir; `T` veya `E` sınırlarında çerçeveler önbellekte tutulmaya devam eder, bu nedenle bildirimler çok satırlı bir `DataRow` arasına eklenmez.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Kullanım kısıtlamaları

- Bir dizin ve bir kanal abonelik kümesi tek bir çekirdek tarafından sahiplenilir; yazıcılar belleği paylaşmaz, çekirdekler arası iletim `hio_mesh` üzerinden yapılır.
- Belge konumları `u16` ile temsil edilir; tek bir belge en fazla 16383 token konumunu ifade edebilir.
- Tokenizasyon yalnızca ASCII büyük/küçük harf farklarını birleştirir; ayrıştırıcı kök çıkarma yapmaz ve `english` yapılandırması yalnızca durak kelimeleri filtreler.
- Konum öbeklerinin işlemcileri token veya öbek zinciri olmalıdır; boolean alt ifadeler `<->` operatörüne katıldığında konum aralığı belirtilemez.
- `NotifyHub`, Hub düzeyindeki su seviyesine göre abone olur ve anahtar bazlı çakışma giderme ile geç commit edilen işlemlerin kaybolmamasını garanti eder; kalıcılaştırılmış günlük tek başına commit sırası kuyruğu değildir.
- `drain_core_frame_li` çekirdekler arası teslimat noktasıdır: çerçeveler Hub eşlemesinden ayrılır, mesh üzerinden ilgili oturuma sahip Worker'a ulaşır.
- GC işlemleri tam zaman dilimleri biriminde gerçekleştirilir; mevcut dilim erken temizlenmez.

## Testler

`engine/fts/tests/` kapsamı:

- Parçalar arası yüksek frekanslı kelimelerin kesişimi ve sıkıştırılmış birleştirme. Testler, parça sınırının hemen öncesinden belge numarası tahsis ederek otomatik birleştirmeyi, manuel temizleme sonrası artışları ve birleştirme öncesi/sonrası isabet kümelerinin tutarlılığını doğrular;
- Öbek `<->` ile mesafe `<N>`, tombstone ve yeniden oluşturma;
- RLS gevşek/kesin kombinasyonları, varsayılan reddetme, `WITH CHECK` için `42501`, ON CONFLICT/`MERGE` dal doğrulaması, `LEAKPROOF` bariyeri, A şeması kapsamı ve plan önbellek anahtarı;
- Bildirim çakışma giderme, `SAVEPOINT` geri alma, commit/rollback sırasında günlüğe yazma, kuruluş ve veritabanı izolasyonu, başlangıç geçmişinin yeniden oynatılmaması, geç commit edilen işlemler, çekirdekler arası çerçeve teslimatı, uyuyan çekirdeklerin uyarılması ve `ReadyForQuery('I')` çerçeve sınırı.
