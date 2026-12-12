# anydb_pg_engine

İşlem içi PostgreSQL 19 motoru. Dizin, oturum, DDL, DML, rutin, ikinci katman durum ve mantıksal replikasyonu, hat protokolü sunucusu tarafından yönlendirilebilen statik modüller halinde bir araya getirir.

## Hangi sorunu çözüyor?

PostgreSQL'in yürütme yığını, hat protokolünün kendisinden çok daha büyüktür. Motoru ve protokol sunucusunu tek bir uygulama katmanı paketinde birleştirmek, diğer motorları bu ayrıştırıcı ve yürütücü setine bağlanmaya zorlar; aynı zamanda uygulama katmanını incelenmesi zor bir boyuta taşır.

Bu crate yalnızca PostgreSQL motoru kısmını korur:

- Dizin kalıcılığı, kiracı dizini ve tanımlayıcı önbelleği
- Oturumun `parser -> plan -> exec -> sysview -> gen` tam zincir yürütmesi
- DDL, DML, bölümlendirme, indeks, tetikleyici ve PL/pgSQL rutinleri
- İkinci katman durumu (HNSW, GIN, tam metin arama, taşma yazımı)
- Çift yönlü mantıksal replikasyon ve eklenti uzantı ana makinesi

Protokolden bağımsız Keyspace, dizin değişikliği abonelikleri, GC ve yapılandırma [`anydb_runtime`](https://crates.io/crates/anydb_runtime) modülünden; hat protokolü sunucusu ise `anydb_pg_server` modülünden gelir.

## Kullanım şekli

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule`, gerçek kiracı kimlik doğrulaması, gelen replikasyon, `pgoutput` gidiş yönlendirmesi ve hat protokolü sunucusu türüne bağlanır; uygulama katmanı doğrudan kaydeder, dolgu kodu yazmaya gerek kalmaz.

## Özellikler

- Boş özellik: motorun kendisi
- `mock`: Testler ve tek makine hata ayıklaması için işlem içi TiKV/PD simülatörünü etkinleştirir
- `pg_abi`: Yerel C uzantı ana makinesine bağlanır
- `builtin_all` ve tek tek uzantı özellikleri (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): yerleşik uzantıları etkinleştirir

`mock` sürüm derlemelerine dahil edilmez.
