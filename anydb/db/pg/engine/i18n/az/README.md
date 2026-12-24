# anydb_pg_engine

Qoşma PostgreSQL 19 mühərriki. Kataloq, sessiya, DDL, DML, rutinlər, ikili vəziyyət və məntiqi replikasiyanı xətt protokolu serveri tərəfindən idarə olunan statik modula birləşdirir.

## Həll olunan problem

PostgreSQL-in icra yığını xətt protokolunun özündən xeyli böyükdür. Mühərriki protokolu serveri ilə eyni tətbiq qatı crate-ına birləşmək, digər mühərrikləri də bu ayrışdırıcı və icraçı ilə əlaqələndirməyə məcbur edir; nəticədə tətbiq qatı getdikcə genişləyir və audit olmağı çətinləşir.

Bu crate yalnız PostgreSQL mühərriki hissəsini saxlayır:

- Kataloqun davamlı saxlanması, kataloqun təşkilatlandırılması və təsviredicilərin keşi
- Sessiya icrası: tam `parser -> plan -> exec -> sysview -> gen` boru xətti
- DDL, DML, bölmələndirmə, indekslər, tetikleyicilər və PL/pgSQL rutinləri
- İkili vəziyyət (HNSW, GIN, tam mətn axtarışı, overflow)
- İki istiqamətli məntiqi replikasiya və plugin genişləndirmə hostu

Protokoldan asılı olmayan Keyspace, kataloq dəyişikliklərinə abunəlik, GC və konfiqurasiya [`anydb_runtime`](https://crates.io/crates/anydb_runtime)-dən gəlir; xətt protokolu serveri isə `anydb_pg_server`-dən.

## İstifadə

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` real təşkilati autentifikasiya, daxil olan replikasiya, `pgoutput` çıxış və xətt protokolu serveri tiplərinə qoşulur; tətbiq qatı birbaşa qeydiyyatdan keçirə bilər — stub koduna ehtiyac yoxdur.

## Xüsusiyyətlər

- Heç bir xüsusiyyət aktivləşdirilməyib: mühərrikin əsas
- `mock`: qoşma TiKV/PD emulyatorunu aktivləşdirir, testlər və tək düyü ayıqlaması üçün
- `pg_abi`: yerli C genişləndirmə hostuna bağlanır
- `builtin_all` və ayrı-ayrı genişləndirmə xüsusiyyətləri (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): daxili genişləndirmələri aktivləşdirir

`mock` buraxılış quruluşundan istisna edilir.
