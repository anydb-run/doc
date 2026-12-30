# mcut_bench

በተመሳሳይ የቃላት ስብስብ እና በተመሳሳይ የኮድ ማሻሻያ መስፈርቶች ሥር፣ [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) ከዋና ዋና የRust የቃላት ማከፋፈያ ላይብረሪዎች ([jieba-rs](https://docs.rs/jieba-rs)፣ [charabia](https://docs.rs/charabia)፣ [unicode-segmentation](https://docs.rs/unicode-segmentation)) ጋር በአፈጻጸም መጠን፣ በቀዝቃዛ ማስጀመር ጊዜ የሚጠቀምበት የሄፕ ሜሞሪ እና የፕሮሰስ RSS ጥቅም ለመነጻጸር የሚያስችል ራሱን ለቆ የሚሠራ የመደበኛነት ፈተና መሣሪያ።

ይህ መሣሪያ ለአካባቢያዊ ግምት እና ለዳታ ስብስብ ብቻ ይጠቀማል፣ ለውጭ አይሰጥም።

## የሥራ መንገድ

```bash
# ለሁሉም መሟጋቻዎች ነጻ ጎብጆ ፕሮሰስ ዱካ ማህደር እና የመፈጸሻ ፍጥነት ግምት ማስጀመር
cargo run --profile bench -p mcut_bench

# JSON ስብስብ ውጤቶችን ለ SVG ሻጋ ካርቶች እና ለዶኩመንት ፈጣሪ ለማግኘት መውጣት
cargo run --profile bench -p mcut_bench -- --json data/local.json

# ማነፃጻኝ SVG ሻጋ ካርቶችን ማፍጠር እና ወደ ቻይንኛ/እንግሊዝኛ ግምት ዶኩመንት ማጻጻ
./bench/bench.js --local

# የተለመዱ ጥንቃዚት/ዘላቂ ቻይንኛ እና የተዛመዱ ምርጫ ሐረጎችን ለ Precise / Search የቃላት ክፍያ ውጤቶችን ማጣመር
cargo run --profile bench -p mcut_bench -- --sample
```

## የግምት ዲዛዩን

- የፕሮሰስ ገደብ፦ የዋና መቆጣጠሪያ ሁነታ በሥርዓት ለእያንዳንዱ መሟጋቻ ነጻ `--worker <engine>` ጎብጆ ፕሮሰስ ይፈጠራል፣ በእያንዳንዱ ቤተ-ማህደር ውስጥ ያሉ ጠንካራ ቅጥያዎች ወይም ገዝቶ ያሉ ቃልገቦች ዱካ ማህደር እና `Max RSS` እንዳይበኝ ለማስጠባባቂ።
- የማህደር ስቆታ፦ በቅላት `#[global_allocator]` ኦማታዊ ቁጥር በጊዜ ጊዜ ተኖሩ የዱካ ማህደር ባት፣ የዱካ ማህደር ከፍተኛ ነጥብ እና የአስይር ቁጥር ይመዝገባሉ፣ እንዲሁም በ `libc::getrusage` የስርዓት ትክክለኛ ከፍተኛ ዲፊዝ-ቋ ጥቅል (`Max RSS`) ይሰበሰባል።
- የሁነታ ማሸፊያ፦ በአንድ ጊዜ `mcut-stream` (በሥርዓት ትልቅ ቃልገብ)፣ `mcut-sm` (ፋንታ ቃልገብ)፣ `mcut-zh` እና በጣም ተወዳጅ መሠረታዊ መለኪያዎችን በማነፃጻር፣ ጥንቃዚት ቻይንኛ አጭር ሐረጎች (`zh_short`)፣ ጥንቃዚት ቻይንኛ ረጅም ጽሑፎች (`zh_doc`)፣ ዘላቂ ቻይንኛ ረጅም ጽሑፎች (`zht_doc`)፣ ቻይንኛ ፍለጋ ሁነታ (`zh_search`)፣ ጃፓንኛ ረጅም ጽሑፎች (`ja_doc`)፣ ታይ ረጅም ጽሑፎች (`th_doc`) እና የሰባት ሐረግ ድብቅ ረጅም ጽሑፎች (`mixed_doc`)ን ያቀም፣
- የማነፃጻኝ ክልል፦ `charabia` በአፍላጊ የሚያገለግል ክልል ውስጥ `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` ያብራል (በሥሪት ጊዜ ከአይንተርነት ግዛት የሚፈልጉ ትልቅ ቃልገቦችን የሚያካትቱ `japanese` እና `korean` ባህሪያትን አያካትትም)።
