# anydb_pg_engine

Proses daxilində PostgreSQL 19 mühərriki. Kataloq, sessiya, DDL, DML, rutinlər, ikinci səviyyə vəziyyəti və məntiqi replikasiyanı sənədləşmə protokolu serveri tərəfindən idarə olunan statik modula birləşdirir.

## Həll etdiyi problem

PostgreSQL-in icra yığını sənədləşmə protokolunun özündən qat-qat böyükdür. Mühərriki və protokolu serverini tətbiq qatındakı tək bir qutuya birləşdirmək digər mühərrikləri bu parser və icraçıya bağlanmağa məcbur edir və tətbiq qatını audit etmək çətinləşən qədər şişirir.

Bu qutu yalnız PostgreSQL mühərriki hissəsini saxlayır:

- Kataloqun saxlanması, təşkilat kataloqu və təsvirçi keşi
- Sessiya icrası: tam `parser -> plan -> exec -> sysview -> gen` xətti
- DDL, DML, bölmələndirmə, indekslər, tetikleyicilər və PL/pgSQL rutinləri
- İkinci səviyyə vəziyyəti (HNSW, GIN, tam mətn axtarışı, spill)
- İki istiqamətli məntiqi replikasiya və plugin genişləndirmə hostu

Protokoldan asılı olmayan Keyspace, kataloq dəyişiklikləri abunəliyi, GC və konfiqurasiya [`anydb_runtime`](https://crates.io/crates/anydb_runtime) qutusundan gəlir; sənədləşmə protokolu serveri isə `anydb_pg_server` qutusundan gəlir.

## İstifadə

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` real təşkilat autentifikasiyası, daxil olan replikasiya, `pgoutput` çıxış və sənədləşmə protokolu serveri növlərini qurur; tətbiq qatı onu birbaşa qeydiyyatdan keçirir — yer tutucu stublar tələb olunmur.

## Xüsusiyyətlər

- Xüsusiyyətlər aktivləşdirilməyib: mühərrikin əsas hissəsi
- `mock`: test və bir düyünlü debug üçün proses daxilində TiKV/PD simulyatorunu aktivləşdirir
- `pg_abi`: yerli C genişləndirmə hostuna bağlanır
- `builtin_all` və ayrı-ayrı genişləndirmə xüsusiyyətləri (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): daxili genişləndirmələri aktivləşdirir

`mock` buraxılış qurğularından çıxarılır.
