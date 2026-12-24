# anydb_pg_err

ព័ត៌មានវិភាគ PostgreSQL 19, កាតាឡូក SQLSTATE, រួមទាំងមេតាឌាតាប្រភេទរួម និងអនុគមន៍ភ្ជាប់នៅក្នុង `db/pg/*`។

## រចនាសម្ព័ន្ធម៉ូឌុល

- `pg_err`៖ `PgDiag` ជាបន្ទុកវិភាគសម្រាប់ការភ្ជាប់ PostgreSQL, ដែលមានឈ្មោះក្រៅគឺ `anydb_base::SqlDiag` រួម។
- `pg_err_gen`៖ ថេរ SQLSTATE, ឈ្មោះលក្ខខណ្ឌ និងគំរូសារដែលបង្កើតឡើង; ផ្តល់ `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` និង `lookup_errmsg_sqlstate`។
- `oid`៖ `OidMap` រក្សាទុក OID និង array OID ពី `pg_type`, ជាប្រភពតែមួយគត់នៃលេខប្រភេទ PostgreSQL នៅក្នុង workspace ទាំងមូល។
- `pg_type`៖ `PgTypeMeta` ផ្តល់ជាការតែមួយ លើ `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` និង `typelem` សម្រាប់ប្រភេទនីមួយៗ, រួមទាំងការ map ឈ្មោះប្រភេទពង្រីក និងការ parse ឈ្មោះប្រភេទ។
- `builtin`៖ តារាងចតុះពេញលេញនៃឈ្មោះអនុគមន៍ភ្ជាប់, សម្រាប់ការរួមគ្នារវាង binder, deparser និងពាក្យសៀគ្វី `pg_proc`។

## មុខវិធី

មិនបានបើកមុខវិធីណាទេតាមលក្ខណៈលំបន់។ `errmsg-lookup` ត្រូវបានបើកតែពេលឧបករណ៍ ឬការតេសទាត់ ត្រូវការរកឃើញគំរូសារ PostgreSQL តាមរយៈ SQLSTATE; image ផលិតកម្មមិនរួមបញ្ចូលតារាងនេះតាមលក្ខណៈលំបន់ទេ៖

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## មេតាទិន្នន័យប្រភេទ

`OidMap` និង `PgTypeMeta` ត្រូវបានរួមគ្នារវាង `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` និង `db/pg/sysview`។ តម្លៃ `typlen` នៅក្នុងខ្សែកាតាឡូក `pg_type` និងការពិពណ៌នាខ្សែ, រួមទាំងការប្តេជ្ញាប្រភេទពង្រីកសម្រាប់ការបច្ច័យ logic, ក្នុងនោះទាំងអស់មកពីទីនេះ, ដើម្បីជៀសវាងរាល់ជាន់ខ្លួនគ្រប់រក្សាតារាងតម្លៃ។

ប្រភេទពង្រីករួមបញ្ចូល `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` និង `clob`។ OID នៃ scalar និង array មួយវិមាត្រ ទាំងអស់ស្ថិតនៅក្នុងជួរលើករក្សា បន្ទាប់ពី `OidMap::EXT_BASE`។
