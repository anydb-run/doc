# mcut_bench

Mostaqil benchmark baholash vositasi — bir xil korpus va kompilyatsiya optimallashtirish mezonlari asosida [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) va ommabop Rust so'zlarga ajratish kutubxonalarini ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) unumdorlik, sovuq ishga tushirishdagi dastak xotirasi hamda jarayon RSS iste'moli bo'yicha taqqoslaydi.

Ushbu asbob faqat mahalliy baholash va ma'lumotlarni yig'ish uchun mo'ljallangan bo'lib, tashqariga chop etilmaydi.

## Ishga tushirish usuli

```bash
# Barcha dvigatellarni mustaqil bo'lim jarayoni xotirasi va oqim tezligi baholashini ishga tushirish
cargo run --profile bench -p mcut_bench

# Yig'ilgan natijalarni JSON formatda chiqarish (SVG diagrammalar va hujjat generatsiya qiluvchilari uchun)
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Taqqoslash SVG diagrammalarini yaratish va xitoy hamda ingliz tillaridagi baholash hujjatiga yozish
./bench/bench.js --local

# Ommabop soddalashtirilgan va an'anaviy xitoy tilidagi ham-aralash test jumlalari uchun Precise / Search so'z taqsimlash natijalarini chop etish
cargo run --profile bench -p mcut_bench -- --sample
```

## Baholash dizayni

- Jarayonlar izolatsiyasi: Kattiruvchi rejimda (default) har bir dvigatel uchun mustaqil `--worker <engine>` bo'lim jarayoni yaratiladi. Bu kutubxonalar ichidagi statik keshlar yoki allaqachon yuklangan lug'atlar dinamik xotira va `Max RSS` ni o'zaro ifloslanishidan oldini oladi.
- Xotira statistikasi: Maxsus yaratilgan `#[global_allocator]` atom hisoblagichi orqali dinamik xotiradagi jonli baytlar, dinamik xotira cho'qqisi va ajratishlar soni real vaqtda qayd etiladi; tizimning haqiqiy yuqori suv belgisi rezident to'plami (`Max RSS`) esa `libc::getrusage` orqali yig'iladi.
- Ssenariyalar qamrov doirasi: `mcut-stream` (standart katta lug'at), `mcut-sm` (kichik lug'at), `mcut-zh` va asosiy bazaliklar bir vaqtda solishtiriladi. Qamrov doirasi: soddalashtirilgan xitoy tilidagi qisqa jumlalar (`zh_short`), soddalashtirilgan xitoy tilidagi uzun matnlar (`zh_doc`), an'anaviy xitoy tilidagi uzun matnlar (`zht_doc`), xitoy tilidagi qidirish rejimi (`zh_search`), yapon tilidagi uzun matnlar (`ja_doc`), tailand tilidagi uzun matnlar (`th_doc`) va yetti tilda aralash uzun matn (`mixed_doc`) ni o'z ichiga oladi.
- Taqqoslash doirasi: `charabia` oflayn ishlay oladigan doirada `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` xususiyatlari yoqilgan (kompilyatsiya davrida internet orqali katta lug'atlarni yuklashni talab qiladigan `japanese` va `korean` xususiyatlari kiritilmagan).
