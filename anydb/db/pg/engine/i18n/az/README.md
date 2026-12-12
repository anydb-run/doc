# anydb_pg_engine

Proses daxilində PostgreSQL 19 mühərriki. Kataloqları, sessiyaları, DDL, DML, rutinləri, ikinci səviyyə vəziyyətini və məntiqi replikasiyanı xətt protokolu serveri tərəfindən idarə oluna bilən statik modullara birləşdirir.

## Bu hansı problemi həll edir?

PostgreSQL-in icra yığını xətt protokolunun özündən xeyli böyükdür. Mühərriki və protokolu serverini eyni tətbiq qatı paketinə qoşmaqla digər mühərriklər bu ayrışdırıcı və icra mexanizminə məcburi bağlanmağa məcbur olur, tətbiq qatı isə yoxlamaq çətin olacaq qədər şişir.

Bu crate yalnız PostgreSQL mühərriki hissəsini saxlayır:

- Kataloqların diskə saxlanması, tenant kataloqları və deskriptor keşi
- Sessiyanın `parser -> plan -> exec -> sysview -> gen` tam icra zənciri
- DDL, DML, bölmələndirmə, indekslər, tetikleyicilər və PL/pgSQL rutinləri
- İkinci səviyyə vəziyyəti (HNSW, GIN, tam mətn axtarışı, overflow)
- İkitərəfli məntiqi replikasiya və plugin genişləndirmə hostu

Protokoldan asılı olmayan Keyspace, kataloq dəyişikliklərinə abunəlik, GC və konfiqurasiya [`anydb_runtime`](https://crates.io/crates/anydb_runtime) paketindən; xətt protokolu serveri isə `anydb_pg_server` paketindən gəlir.

## İstifadə qaydası

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` real tenant autentifikasiyasını, daxil olan replikasiyanı, `pgoutput` çıxışını və xətt protokolu serveri növünü bağlayır; tətbiq qatı onu birbaşa qeydiyyatdan keçirir, placeholder implementasiyası tələb olunmur.

## Xüsusiyyətlər

- Boş xüsusiyyət: yalnız mühərrikin özü
- `mock`: proses daxilində TiKV/PD emulyatorunu aktivləşdirir; testlər və tək maşında debaqinq üçün
- `pg_abi`: yerli C genişləndirmə hostuna bağlanır
- `builtin_all` və ayrı-ayrı genişləndirmə xüsusiyyətləri (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): daxili genişləndirmələri aktivləşdirir

`mock` buraxılış qurğusuna daxil edilmir.
