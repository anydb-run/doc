# anydb_pg_engine

İşlem içi PostgreSQL 19 motoru. Katalog, oturum, DDL, DML, rutinler, ikinci katman durumu ve mantıksal replikasyonu, kablo protokolü sunucusu tarafından yönlendirilen statik bir modülde bir araya getirir.

## Çözdüğü Sorun

PostgreSQL'in yürütme yığını, kablo protokolünün kendisinden çok daha büyüktür. Motoru ve protokol sunucusunu tek bir uygulama katmanı crate'inde birleştirmek, diğer motorları bu ayrıştırıcı ve yürütücüyle bağlantı kurmaya zorlar ve uygulama katmanını denetlenmesi zor hale gelecek kadar şişirir.

Bu crate yalnızca PostgreSQL motoru bölümünü korur:

- Katalog kalıcılığı, organizasyon katalogu ve tanımlayıcı önbelleği
- Oturum yürütme: tam `parser -> plan -> exec -> sysview -> gen` hattı
- DDL, DML, bölütleme, dizinler, tetikleyiciler ve PL/pgSQL rutinleri
- İkinci katman durumu (HNSW, GIN, tam metin arama, taşma)
- Çift yönlü mantıksal replikasyon ve eklenti uzantı ana makinesi

Protokolden bağımsız Keyspace, katalog değişiklik aboneliği, GC ve yapılandırma [`anydb_runtime`](https://crates.io/crates/anydb_runtime) crate'inden gelir; kablo protokolü sunucusu ise `anydb_pg_server` crate'inden gelir.

## Kullanım

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule`, gerçek organizasyon kimlik doğrulaması, gelen replikasyon, `pgoutput` gidiş ve kablo protokolü sunucusu türlerini bağlar; uygulama katmanı bunu doğrudan kaydeder—yer tutucu taslaklara gerek yoktur.

## Özellikler

- Etkinleştirilmiş özellik yok: motorun çekirdeği
- `mock`: testler ve tek düğümlü hata ayıklama için işlem içi bir TiKV/PD simülatörünü etkinleştirir
- `pg_abi`: yerel C uzantı ana makinesini bağlar
- `builtin_all` ve bireysel uzantı özellikleri (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): yerleşik uzantıları etkinleştirir

`mock`, sürüm derlemelerinden hariç tutulur.
