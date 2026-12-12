# anydb_pg_engine

Kiendelezi cha PostgreSQL 19 ndani ya mchakoto. Hujumuisha saraka, vikao, DDL, DML, taratibu, hali ya tabaka la pili na uhariri wa kimantiki kuwa moduli tuli inayoweza kuendeshwa na seva ya protokoli ya waya.

## Chini inasuluhisha tatizo gani

Staki ya utekelezaji wa PostgreSQL ni kubwa zaidi kuliko protokoli ya waya yenyewe. Kuchanganya kiendelezi na seva ya protokoli katika kifurushi kimoja cha tabaka la programu kunalazimisha viendelezi vingine kuunganisha kifurushi hiki cha uchanganuzi na utekelezaji, na pia kukuza tabaka la programu hadi kufikia kiwango cha kushindwa kukitathmini.

Kifurushi hiki hushikilia sehemu ya kiendelezi cha PostgreSQL pekee:

- Hifadhi endelevu ya saraka, saraka za wakodiwa na kashé ya vifafanua
- Mfululizo kamili wa utekelezaji wa kikao: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, vipande, fahirisi, vichochezi na taratibu za PL/pgSQL
- Hali ya tabaka la pili (HNSW, GIN, utafutaji wa maandishi kamili, kupitisha)
- Uhariri wa kimantiki wa pande mbili na mwenyeji wa upanuzi wa vichujio

Keyspace isiyotegemea protokoli, usajili wa mabadiliko ya saraka, GC na mipangilio hutokana na [`anydb_runtime`](https://crates.io/crates/anydb_runtime); seva ya protokoli ya waya hutokana na `anydb_pg_server`.

## Jinsi ya kutumia

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` huinganisha uthibitishaji halisi wa wakodiwa, uhariri wa kuingia, `pgoutput` wa kutoka na aina za seva ya protokoli ya waya; tabaka la programu huliandikisha moja kwa moja bila alama za nafasi.

## Sifa

- Sifa tupu: kiendelezi chenyewe
- `mock`: Huwezesha kifaa cha kuiga cha TiKV/PD ndani ya mchakoto, kwa ajili ya majaribio na utatuzi wa matatizo kwenye kifaa kimoja
- `pg_abi`: Huunganisha mwenyeji wa upanuzi wa asili wa C
- `builtin_all` na sifa za upanuzi binafsi (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Huwezesha upanuzi uliojengewa ndani

`mock` haitaingia katika ujenzi wa kutolewa.
