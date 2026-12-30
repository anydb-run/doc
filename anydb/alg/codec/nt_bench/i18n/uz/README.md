# nt_bench

Parser va serializatsiya kutubxonalarini baholashda faqat vaqt sarfini hisoblash heap allokatsiyasidan kelib chiqadigan xotira bosimini aks ettirmaydi.

`nt_bench` — [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) va [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt) uchun taqqoslash mezonini taqdim etadi.

[`nested-text`](https://docs.rs/nested-text) baseline sifatida olinib, o'rtacha vaqt va har bir operatsiya uchun heap allokatsiyalari soni bir vaqtda o'lchanadi.

Benchmark tugashidan oldin deserializatsiya va serializatsiya round-trip natijalari o'zaro tekshiriladi, taqqoslanayotgan ikki tomonning semantik jihatdan mos kelishi ta'minlanadi.

## Foydalanish

```bash
cargo run --profile bench -p nt_bench
```

Namunalar xotirada generatsiya qilinadi: 200 ta ichma-ich lug'at, har bir element ikkita satr, uch elementli ro'yxat va ikki kalitli ichki lug'atni o'z ichiga oladi (bunda `desc` uch qatorli ko'p qatorli qiymat).

Har bir operatsiya avval 10 marta isitiladi, so'ng 200 raund vaqt o'lchanadi, o'rtacha vaqt va bitta operatsiya uchun allokatsiyalar soni chop etiladi.

## Ishlash taqqoslashi

`aarch64` da o'lchangan, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Amal                         | Jori implementatsiya           | [`nested-text`](https://docs.rs/nested-text) | Bo'stishlar soni |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Sintaksisni tekshirish       | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849      |
| Qiymat daraxsasiga tahlil    | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849    |
| Deserializatsiya (ixtisosiy) | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682  |
| Deserializatsiya (qarz)      | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682    |
| Serializatsiya               | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415      |

Mutlaq vaqt sarfi apparat va kompilyatsiya parametrlariga qarab o'zgaradi; ko'ndalang taqqoslashdagi nisbat ko'rsatkichlari ko'proq ma'lumot beradi.

## Izoh

- Baseline sifatida `nested-text` ning `loads`, `from_str` va `to_string` funksiyalari olingan; ular ushbu repo bilan bir xil optimallashtirilgan build konfiguratsiyasida.
- Allokatsiyalar soni `GlobalAlloc` o'ramasi orqali hisoblanadi; `alloc` va `realloc` har biri bir marta hisobga olinadi.
- Namunalar xotirada generatsiya qilinadi, diskdan o'qish/yozish amalga oshirilmaydi, fayl o'qish-yozish aralashuvi istisno qilinadi.
- Tugashdan oldin ikkala implementatsiyaning deserializatsiya natijalari bir xilligi, qarzga olingan va egalik qiluvchi versiyalarning har bir maydoni bo'yicha bir xilligi hamda serializatsiya chiqishining round-trip parse qilinishi tekshiriladi.
