# anydb_pg_engine

በሂደት ውስጥ የሚሰራ የPostgreSQL 19 ኢንጂን። ካታሎግ፣ ስሪት፣ DDL፣ DML፣ ሮቲኖች፣ የሁለተኛ ደረጃ ሁኔታ እና ሎጂካል ሪፕሊኬሽንን በመዋሃድ፣ በየላይን ፕሮቶኮል ሰርቨር ሊነዳ የሚችል ስታቲክ ሞዱል ይፈጥራል።

## ምን ችግር ይፈታል?

የPostgreSQL የአስፈጻጸም ስታክ ከየላይን ፕሮቶኮሉ በራሱ በጣም ሰፊ ነው። ኢንጂኑን ከፕሮቶኮል ሰርቨሩ ጋር በአንድ የአፕሊኬሽን ሽፋን ጥቅል ውስጥ መዋሃድ፣ ሌሎች ኢንጂኖችን ይህን ፓርሰር እና ኤክዘክዩተር ስርዓት እንዲያገናኙ ያስገድዳል፤ በተጨማሪም የአፕሊኬሽን ሽፋኑን ለመመርመር ከባድ እንዲሆን ያደርገዋል።

ይህ crate የPostgreSQL ኢንጂን ክፍልን ብቻ ይጠብቃል፦

- የካታሎግ ቅጥያ፣ የተኔንት ካታሎግ እና የዲስክሪፕተር ካሽ
- ስሪቶች `parser -> plan -> exec -> sysview -> gen` ሙሉ ሰንሰለትን ያስፈጽማሉ
- DDL፣ DML፣ ፓርቲሽን፣ ኢንዴክስ፣ ትሪገሮች እና የPL/pgSQL ሮቲኖች
- የሁለተኛ ደረጃ ሁኔታ (HNSW፣ GIN፣ የሙሉ-ጽሑፍ ፍለጋ፣ ስፖል)
- ሁለት-አቅጣጫዊ ሎጂካል ሪፕሊኬሽን እና የፕላግ-ኤክስቴንሽን ሆስት

ከፕሮቶኮል ነጻ Keyspace፣ የካታሎግ ለውጥ ምዝገባ፣ GC እና ኮንፊግሬሽን ከ[`anydb_runtime`](https://crates.io/crates/anydb_runtime) ይመጣሉ፤ የላይን ፕሮቶኮል ሰርቨር ደግሞ ከ`anydb_pg_server` ይመጣል።

## የአጠቃቀም ዘዴ

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` እውነተኛ የተኔንት ማረጋገጫ፣ የገቢ ሪፕሊኬሽን፣ የ`pgoutput` የውጤ እና የላይን ፕሮቶኮል ሰርቨር ዓይነትን ያስተሳስራል፤ የአፕሊኬሽን ሽፋኑም ምንም የቦታ-ማኖሪያ አፈጻጸም ሳያስፈልገው በቀጥታ ይመዘግባል።

## ባህሪያት

- ባዶ ባህሪ፦ የኢንጂኑ ዋና ክፍል
- `mock`፦ በሂደት ውስጥ የሚሰራ TiKV/PD ሲሙሌተርን ለሙከራ እና ለአንድ-ማሽን ዲባግ ያብራራል
- `pg_abi`፦ የፕሪቴቪቭ C ማስፋፊያ ሆስትን ያገናኛል
- `builtin_all` እና የግለሰብ ማስፋፊያ ባህሪያት (`pg_trgm`፣ `pgcrypto`፣ `uuid_ossp`፣ `citext`፣ `unaccent`፣ `fuzzystrmatch`፣ `pgvector`፣ `hstore`)፦ የተዋሃጁ ማስፋፊያዎችን ያብራራሉ

`mock` በየመልቀቂያ ግንባታ ውስጥ አይገባም።
