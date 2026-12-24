# anydb_pg_engine

Gömülü PostgreSQL 19 motoru. Katalogu, oturumu, DDL'yi, DML'yi, rutinleri, ikincil depolamayı ve mantıksal çoğaltmayı, hat protokolü sunucusu tarafından yönlendirilen tek bir statik modülde birleştirir.

## Çözülen Sorun

PostgreSQL'in yürütme yığını, hat protokolünün kendisinden çok daha büyüktür. Motoru ve protokol sunucusunu aynı uygulama katmanı crate'ine karıştırmak, diğer motorları da bu ayrıştırıcı ve yürütücüye bağlanmaya zorlar; bu da uygulama katmanının sürekli şişmesine ve denetlenmesinin zorlaşmasına yol açar.

Bu crate yalnızca PostgreSQL motoru kısmını içerir:

- Katalog kalıcılığı, katalog organizasyonu ve tanımlayıcı önbelleği
- Oturum yürütmesi: tam `parser -> plan -> exec -> sysview -> gen` iş akışı
- DDL, DML, bölümlendirme, indeksler, tetikleyiciler ve PL/pgSQL rutinleri
- İkincil depolama (HNSW, GIN, tam metin arama, taşma)
- Çift yönlü mantıksal replikasyon ve eklenti uzantı ana makinesi

Protokolden bağımsız Keyspace, katalog değişiklik aboneliği, GC ve yapılandırma [`anydb_runtime`](https://crates.io/crates/anydb_runtime) modülünden; hat protokolü sunucusu ise `anydb_pg_server` modülünden gelir.

## Kullanım

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule`, gerçek organizasyon kimlik doğrulaması, gelen çoğaltma, `pgoutput` giden ve hat protokolü sunucusu türlerine bağlanır; uygulama katmanı doğrudan kayıt yaptırabilir — dolgu koduna gerek yoktur.

## Özellikler

- Hiçbir özellik etkinleştirilmemiş: motorun çekirdeği
- `mock`: Testler ve tek düğümlü hata ayıklama için gömülü TiKV/PD simülatörünü etkinleştirir
- `pg_abi`: yerel C uzantı ana makinesini bağlar
- `builtin_all` ve bağımsız genişletme özellikleri (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): yerleşik genişletmeleri etkinleştirir

`mock`, yayın derlemelerinden hariç tutulur.
