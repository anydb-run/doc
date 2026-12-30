# anydb_runtime

Her çekirdek için paylaşılan, protokol bağımsız küme çalışma zamanı. PostgreSQL, MariaDB, Oracle ve Valkey ön uçları bu katmanı ortak kullanır; böylece hiçbir ön uç başka bir protokol paketini ters bağımlılık olarak taşımaz.

## Ne sorunu çözüyor

Bir hesaplama düğümünde her çekirdeğin Keyspace çözümlemesi yapması, kataloğu açması, organizasyon ve kullanım verilerini okuması, katalog değişimlerine abone olması ve GC güvende noktalarını ilerletmesi gerekir. Bu yetkinlikler hat protokolünden bağımsızdır; protokol paketinin içine yerleştirilirse motorlar birbirine bağımlı hâle gelir.

Bu crate yalnızca protokol bağımsız kısımları barındırır:

- Beş görünüşlü Keyspace çözümlemesi (`<prefix>_sys` ve dört adet `<prefix>_<engine>`)
- Katalog, organizasyon düzlemi ve motorlar arası kullanım derlemesi
- Sıralı katalog değişim aboneliği ve çekirdekler arası geçersiz kılma yansıması
- PD güvende noktası kaydı ve katalog GC kuyruğu ilerletme

## Kullanım

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Gerçek kümelerde `CoreClusterRuntime::connect_real` kullanılır; diğer tüm arayüzler aynıdır.

## Özellikler

- Özellik yok: yalnızca gerçek TiKV/PD yolu
- `mock`: test ve tek düğüm ayıklama için süreç içi TiKV/PD simülatörünü etkinleştirir
- `sql`: protokol bağımsız SQL çalışma zamanı ortamı `SqlRuntimeEnv`'ı içerir; SQL lehçesi ön uçlarının yeniden kullanımına olanak tanır

`mock` yaygın derlemeye dahil edilmez; `sql` yalnızca yürütme bağlamı, lehçe, sözcüklendirme, bölümleme ve tuple anahtarını getirir — hiçbir protokol ayrıştırıcısı içermez.
