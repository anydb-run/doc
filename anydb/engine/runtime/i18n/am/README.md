# anydb_runtime

ለእያንዳንዱ ኮር የጋራ፣ ከፕሮቶኮል ነፃ የክላስተር ራነታይም። የ PostgreSQL፣ MariaDB፣ Oracle እና Valkey ፊት-ክፍሎች ይህን ደረጃ ይጋራሉ፣ ፊት-ክፍል አንዱ በሌላ ፕሮቶኮል ጥቅል ላይ ተገዢ መሆን ይከላከላል።

## ምን ችግር ይፈታል

የአሃድ የኮምፒውቲንግ ኖድ ለእያንዳንዱ ኮር Keyspace ማብቃት፣ ማዕከል መክፈት፣ ድርጅት እና መጠን መነበብ፣ የማዕከል ለውጦችን ማከራየት፣ እንዲሁም GC ደህንነታዊ ነቀጠት ማሳደግ ያስፈልጋል። እነዚህ ችሎታዎች ከዋይር ፕሮቶኮል ነፃ ናቸው፤ በፕሮቶኮል ጥቅል ውስጥ ከተቀመጡ በኢንጂን ተለያዩ የቁጠር ግንኙነት ሊፈጥሩ ይችላሉ።

ይህ crate ከፕሮቶኮል ነፃ ክፍሎችን ብቻ ይይዛል፦

- የአምስት እይታ Keyspace ማብቃት (`<prefix>_sys` እና አራት `<prefix>_<engine>`)
- ማዕከል፣ ድርጅት ወቅጥ እና ከተለያዩ ኢንጂኖች መጠን ማጠቃለል
- የተቀመጡ የማዕከል ለውጦችን ማከራየት እና ከተለያዩ ኮሮች ወደጀም የመፍትሽ ስርጭት
- PD ደህንነታዊ ነቀጠት መለያ እና የማዕከል GC ቅጥያ ማሳደግ

## መጠቀም መንገድ

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

በእውነተኛ ክላስተር `CoreClusterRuntime::connect_real` በመጠቀም መቀየር፣ የሚሞጩ መግቢያዎች አንዳቸው።

## ባህሪያት

- ባዶ ባህሪ፦ በእውነተኛ TiKV/PD መንገድ ብቻ
- `mock`፦ በፕሮሰስ ውስጥ TiKV/PD ሳምፕለርን ያነቃል፣ ለፈተና እና ለአንድ ሜሸኔ ዲባግ ክርከት
- `sql`፦ ከፕሮቶኮል ነፃ የ SQL የመስርጭ አካባቢ `SqlRuntimeEnv` ጨምሯል፣ ለ SQL ስነ-ቋንቋ ፊት-ክፍሎች በቁጠር ለመጠቀም

`mock` ወደ ሪሊዝ ባጅድ አይገባም፤ `sql` ስርጭት ሁኔታ፣ ስነ-ቋንቋ፣ ቃል-መንካጅ፣ ክፍፍል እና ዩትሪፕ ቁልፍ ብቻ ያመጣል፣ ምንም ፕሮቶኮል ማብቻ አያመጣም።
