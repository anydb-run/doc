# mcut_bench

ឧបករណ៍វាយតម្លៃស្តង់ដារដោយឯករាជ្យ ដើម្បីប្រៀបធៀបបែបបញ្ឈរនូវប្រសិទ្ធភាពដឹកជញ្ជូន ការប្រើប្រាស់អង្គចងចាំ heap ពេលចាប់ផ្តើមត្រជាក់ និងការប្រើប្រាស់ RSS របស់ដំណើរការ រវាង [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) និងបណ្តាញវិភាគពាក្យ Rust ដែលពេញនិយម ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) ក្រោមស្ថានភាពស្រដៀងគ្នានៃស្ទួនអត្ថបទ និងការបង្កើនប្រសិទ្ធភាពការកុំប៊ីល។

ឧបករណ៍នេះប្រើសម្រាប់វាយតម្លៃ និងការប្រមូលទិន្នន័យក្នុងមុខាតប្រើប្រាស់ប៉ុណ្ណោះ មិនបោះផ្សាយចេញក្រៅទេ។

## របៀបដំណើរការ

```bash
# ដំណើរការការវាយតម្លៃ memory និង throughput របស់ subprocess ឯករាជ្យសម្រាប់ engine ទាំងអស់
cargo run --profile bench -p mcut_bench

# បញ្ចេញលទ្ធផលទិន្នន័យ JSON សម្រាប់តារាង SVG និងឧបករណ៍បង្កើតអត្ថបទ
cargo run --profile bench -p mcut_bench -- --json data/local.json

# បង្កើតតារាង SVG ប្រៀបធៀប និងសរសេរចូលក្នុងអត្ថបទវាយតម្លៃភាសាចិន-អង់គ្លេស
./bench/bench.js --local

# បង្ហាញលទ្ធផលពាក្យបំបែក Precise / Search សម្រាប់ប្លែងសាកល្បងភាសាចិនសាមញ្ញ-ចិនអក្ខរធម្ម និងមជ្ជាមាសិកា
cargo run --profile bench -p mcut_bench -- --sample
```

## រចនាវាយតម្លៃ

- ការបំបែក process៖ ក្នុងរបៀបដឹកនាំគ្រប់គ្រងដោយសកម្មភាព គឺបង្កើត subprocess ឯករាជ្យ `--worker <engine>` សម្រាប់ engine ម្ចុលមួយ ដើម្បីគេបិទការរំខានគ្នារវាង static cache ផ្ទៃក្នុង ឬ dictionary ដែលបានផ្ទុក លើ memory ទំពក់ និង `Max RSS`។
- ការរក្សាទុក memory៖ តាមរយៈ `#[global_allocator]` ចំណុចរាប់ atomic កត់ត្រា real-time អក្ខរដែលនៅក្នុង memory ទំពក់, peak របស់ memory ទំពក់ និងចំនួនការបែងចែក ហើយតាមរយៈ `libc::getrusage` ប្រមូល high water mark របស់ resident set (`Max RSS`) ដែលពិតប្រាកដរបស់ប្រព័ន្ធ។
- ការគៀបគិតស្ថានភាព៖ ប្រៀបធៀបម្ចុលមួយ `mcut-stream` (default ទំពក់ពាក្យធំ), `mcut-sm` (ទំពក់ពាក្យតូច), `mcut-zh` និង baseline រាជឈ្នាស់ គៀបគិតភាសាចិនសាមញ្ញខ្លី (`zh_short`), ភាសាចិនសាមញ្ញវែង (`zh_doc`), ភាសាចិនអក្ខរធម្មវែង (`zht_doc`), របៀបស្វែងរកភាសាចិន (`zh_search`), ភាសាជប៉ុនវែង (`ja_doc`), ភាសាថៃវែង (`th_doc`) និងមជ្ជាមាសិកា 7 ភាសាវែង (`mixed_doc`)។
- កម្រិតប្រៀបធៀប៖ `charabia` បើកប្រើក្នុងកម្រិត offline ដែលអាចប្រើបាន គឺ `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` (មិនរួមបញ្ចូល `japanese` និង `korean` ដែលត្រូវប្រើការភ្ជាប់អ៊ីនធឺណិតពេល build ដើម្បីទាញយក dictionary ធំ)។
