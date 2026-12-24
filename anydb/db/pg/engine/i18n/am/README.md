# anydb_pg_engine

የተዋሃደ PostgreSQL 19 ኢንጂን። ዲረክቶሪ፣ ስሪት፣ DDL፣ DML፣ ሮቲን፣ ሁለተኛ ደረጃ ሁኔታ እና ሎጂካዊ ሪፕሊኬሽንን በላይን ፕሮቶኮል ሰርቨር የሚመራ ስታቲክ ሞዱል ወደ ውስጥ ያዋህዳል።

## የተፈቱ ችግሮች

የPostgreSQL የአፈጻጸም ስታክ ከላይን ፕሮቶኮሉ ራሱ በጣም ይበልጥ ሰፊ ነው። ኢንጂኑን ከፕሮቶኮል ሰርቨሩ ጋር በአንድ የአፕሊኬሽን ሽፋን crate ውስጥ መዋሃድ፣ ሌሎች ኢንጂኖችም ይህን ፓርሰር እና አፈጻጸም አዳሪ መያያዝ እንዲያስገድድ ያደርጋል፤ ይህም የአፕሊኬሽን ሽፋኑን ያለማቋረጥ ያስፋፋል እና ለምርመራ ያስቸግራል።

ይህ crate የPostgreSQL ኢንጂን ክፍልን ብቻ ይይዛል፦

- የዲረክቶሪ ምረቃ፣ የዲረክቶሪ ድርጊት እና የዲስክሪፕተር ካሽ
- የስሪት አፈጻጸም፦ ሙሉው `parser -> plan -> exec -> sysview -> gen` የሥራ መስመር
- DDL፣ DML፣ ፓርቲሽን፣ ኢንዴክስ፣ ትሪገር እና የPL/pgSQL ሮቲኖች
- ሁለተኛ ደረጃ ሁኔታ (HNSW፣ GIN፣ የጽሑፍ ፍለጋ፣ ስፓልኦቭ)
- ሁለት-አቅጣጫ ሎጂካል ሪፕሊኬሽን እና የፕላጊን ማስፋፊያ አስተናጋጅ

ከፕሮቶኮል ነፃ የሆኑ Keyspace፣ የዲረክቶሪ ለውጥ ምዝገባ፣ GC እና ኮንፊገሬሽን ከ[`anydb_runtime`](https://crates.io/crates/anydb_runtime) ይመጣሉ፤ የላይን ፕሮቶኮል ሰርቨር ደግሞ ከ`anydb_pg_server` ይመጣል።

## አጠቃቀም

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` እውነተኛ የድርጅት ማረጋገጫ፣ የገቢ ሪፕሊኬሽን፣ የ`pgoutput` የገባ ሪፕሊኬሽን እና የላይን ፕሮቶኮል ሰርቨር ዓይነቶችን ያካትታል፤ የአፕሊኬሽን ሽፋኑም የመተካኢ ስታንፕ ኮድ ሳያስፈልገው በቀጥታ መመዝገብ ይችላል።

## ባህሪያት

- ምንም ባህሪ ሳይነቃ፦ የኢንጂን ዋና ክፍል
- `mock`፦ ለሙከራ እና ለአንድ-ኖድ ዲባግ ያለ የተዋሃደ TiKV/PD ማስመሰያን ያነቃል።
- `pg_abi`: የተፈጥሮ C ማስፋፊያ አስተናጋጁን ያገናኛል
- `builtin_all` እና የእያንዳንዱን ለየቅድሚያ ባህሪዎች (`pg_trgm`፣ `pgcrypto`፣ `uuid_ossp`፣ `citext`፣ `unaccent`፣ `fuzzystrmatch`፣ `pgvector`፣ `hstore`)፦ የተዋሃዱ ለየቅድሚያዎችን ያነቃል።

`mock` በመልቀቅ ግንባታ ውስጥ አይካተትም።
