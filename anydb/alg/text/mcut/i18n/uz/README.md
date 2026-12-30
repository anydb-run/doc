# mcut

Nul-kopiyalash, pastirki xotira, yuqori oqim tezligi, ko'p tilli aralash (sodda xitoy, aniqqiy xitoy, yapon, tay tili va boshqalar) tokenizatsiya kutubxonasi; to'liq matn qidiruvi, yorqin joylashuv aniqlash va resurs cheklangan ssenariylar uchun mo'ljallangan.

Yangi so'zlar va zamonaviy ijtimoiy tarmoqlardagi issiq so'zlar qo'lda tuzilgan qoidalarsiz tabiiy ravishda bo'linadi (masalan, `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). `C++`, `Rust语言`, `GPT-4o模型` kabi xatfonda o'zaro kelishmaydigan sohaviy atamalar uchun oldindan qurilgan `.mdict` foydalanuvchi lug'ati orqali to'liq so'z sifatida to'g'ridan-to'ri qulflash mumkin.

Faqat bitta yagona ko'p tilli avtomatik tanish interfeysi ochilgan: o'z-o'zidan tayyor global `MCUT` instansiyasi va sozlanadigan `Cutter::builder()` ikkalasi ham nol-xarajat statik joylashtirish trait `Cut`ni amalga oshiradi. Asosiy mantiq crate `mcut` tilga ko'ra ajratilgan ixtiyoriy model paketlaridan to'liq ajratilgan (standart holda katta lug'at kiritsilgan, kichik lug'at yoki to'liq tashqi ulanish ham tanlash mumkin); barcha modellar `&'static [u8]` faqat o'qish kesimlari orqali kerak bo'lganda sahifa-xatolik bilan xaritalanadi, sovuq yoqilishda nol dinamik xotira ajratilishi, inferensiyada toza xitoy gerogliflari uchun stekdagi tez yo'l + `fearless_simd` vektorlashtirilgan chegaraviy qarorlar, barqaror holatda `cut_each` nol dinamik xotira, butun kutubxona `#![forbid(unsafe_code)]`.

## Ishlash samaradorligi baholari

${ ./bench.md }

## Ishlatish va tokenizatsiya rejimlari

Quyidagi misol [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs) logikasiga mos keladi:

```rust
use mcut::{
  Cut, CutMode, CutOption, Cutter, Lang, LangCut, MCUT, Model, OwnedUserDict, Token, UserDict,
};

struct LaoCut;

impl LangCut for LaoCut {
  fn matches(&self, ch: char) -> bool {
    matches!(ch as u32, 0x0E80..=0x0EFF)
  }

  fn cut_run<'a, F: FnMut(Token<'a>)>(&self, run: &'a str, _mode: CutMode, mut emit: F) {
    emit(Token::word(run, 0, run.len()));
  }
}

fn main() {
  // 1. O'zining o'zida ishlaydigan global MCUT instansiyasi aniq, to'liq tokenizatsiya va qidiruv rejimlarini ko'rsatadi
  let text = "Nankin shahri Yangtszi katta ko'prigi";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Aralash tillar, aniqqiy xitoy va ingliz/raqam/versiya identifikatorlari avtomatik tanishadi
  let mixed = "Qdrant kodi bilan birlik testi，Rust 1.85 UTF-8 va GPT-4o ni qo'llaydi";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Aniqqiy xitoy va yapon tili testi hamda Rust 1.85 aralash qidiruv dvigateli";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Nol-dinamik xotira ajratilgan oqim chiqishida, bo'sh joy va belgilar bayt ofsetlarini saqlab qoladi
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, dunyo 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. .mdict'ni oldindan yaratish orqali foydalanuvchi lug'atini nol nusxalash usulida almashtirish (Rust tili / GPT-4o modeli kabi turli skriptlardagi maxsus atamalarni qo'llab-quvvatlaydi)
  let owned = OwnedUserDict::from_word_li(["Rust tili", "GPT-4o modeli"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Men Rust tili bilan GPT-4o modelini chaqirishni yaxshi ko'raman", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. LangCut orqali yangi til ulanadi, ichki ko'p tilli aralash marshrutlashtirish saqlanib qolinadi
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello salom Nankin shahri!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Nol-kopiyali bo'sh model statistikasini ko'rish
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Tokenizatsiya rejimlari

- `CutMode::Precise`: nuqtali chegaraviy ballar asosida yagona o'tishda optimal bo'lishni amalga oshiradi, tay tilida TCC hejlik guruhlarini himoya qilish va foydalanuvchi lug'ati qatti chegaralarini ham hisobga oladi.
- `CutMode::Search`: aniq so'zlar asosida, uzunligi 2 harfdan oshgan so'zlar uchun lug'atga tushgan 2/3 harfli qismlarni qo'shadi; lug'atga tushmagan uzun ro'stlashmagan so'zlar manfiy atrol bo'yicha zaif chegaralarni ajratib, asl so'zni chiqaradi va qidiruv dvigateli teskari indeks chiqishini oshiradi.
- `CutMode::Full`: barcha lug'at prefiks moslashlarini (xatfonda o'zaro kelishmaydigan foydalanuvchi lug'ati ham shu jumla) sanaladi, lug'at tushish tahlili uchun mos; lug'atga tushmagan xitoy harflari yagona harf bo'yicha, yapon tili nozik xatfari bo'limlari bo'yicha, tay tili TCC guruhlari bo'yicha qaytariladi.

Bo'sh joy bilan ajratilmagan til oilalari (koreys, ingliz, rus, arab, yunon, ibroniy, devanagari va boshqalar) aniq va qidiruv rejimlarida so'z ichidagi apostrof, chiziqcha, pastki chiziq va minglik/kasrli nuqta bog'lanishlarini avtomatik saqlab qoladi (masalan, `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), raqamlar bitta `TokenKind::Number` belgisi bilan yoritiladi.

### Lug'at qatlamli ajratish va xususiyatlar kesish

Model og'irliklari "til × o'lcham" bo'yicha 6 ta nol-bog'liq `#![no_std]` ma'lumot crate'lariga ajratiladi, `dep:` orqali qat'iy eshik orqali kerak bo'lganda yuklanadi; kelgusi safada faqat algoritm crate'ni yangilashda lug'at ma'lumotlarini qayta yuklash shart emas. Bir xil tilning katta/kichik xususiyatlari bir vaqtda yoqilganda (masalan, `--all-features` yoki ko'p tomonli bog'liqlar aralashtirilganda), qo'shilma afzallik katta lug'atni tanlash va linker o'li kodni yo'qotish orqali kichik lug'atni olib tashlash:

| Xususiyat / lug'at paketi | Lug'at / slot o'lchami | Asl hajm | Siqilgan yuklab olish (`gz`) | Saqlangan baholash `word_F1` |
|---|---|---:|---:|---|
| `mcut_zh`（`zh`, standart） | 158 000 soʻz / 328 032 slot | 4.15 MiB | 2.12 MiB | Oddiy xitoycha `0.9804`（chegara `0.9930`）· Anʼanaviy xitoycha `0.9591` |
| `mcut_ja`（`ja`, standart） | 60 000 soʻz / 161 960 slot | 2.09 MiB | 1.03 MiB | Yapon tilida `0.9843`（chegara `0.9943`） |
| `mcut_th`（`th`, standart） | 35 000 soʻz / 158 360 slot | 1.99 MiB | 1.00 MiB | Tay tilida `0.9214`（chegara `0.9703`） |
| `mcut_zh_sm`（`zh-sm`） | 48 000 soʻz / 101 360 slot | 1.35 MiB | 0.68 MiB | Oddiy xitoycha `0.9162`（chegara `0.9695`）· Anʼanaviy xitoycha `0.8863` |
| `mcut_ja_sm`（`ja-sm`） | 25 000 soʻz / 60 328 slot | 0.82 MiB | 0.39 MiB | Yapon tilida `0.9816`（chegara `0.9933`） |
| `mcut_th_sm`（`th-sm`） | 24 000 soʻz / 108 576 slot | 1.37 MiB | 0.68 MiB | Tay tilida `0.9015`（chegara `0.9629`） |

- Standart xususiyatlar: `default = ["global", "lg"]`（global `MCUT` va `zh`/`ja`/`th` katta soʻz roʻyxatlarini faollashtiradi; uch til boʻyicha jami `8.23 MiB` asl hajm / `4.15 MiB` `gz` yuklab olish).
- Yengil chekara qurilishi: `default-features = false, features = ["global", "sm"]` (uch tilli kichik lug'atlar jami `3.54 MiB` asl / `1.76 MiB` `gz` yuklab olish).
- Tilga ko'ra kesish va aralashtirish: `zh`ni alohida yoqish yoki aralashtirish, masalan `["global", "zh", "ja-sm"]`, qo'llab-quvvatlanadi.
- Tashqi nol kiritsish: `default-features = false` model va `MCUT`ni to'liq kiritsilmaydi, `Model::from_slice` / `UserDict::from_slice` bilan ish vaqtidagi `mmap` kesimlarni to'g'ridan-to'ri nol-kopiyali xaritalash mumkin; `Cutter::builder().with_model(model)` orqali biror tilni qoplaganda, mos ichki `.rodata` sahifalari hech qachon kirilmasligi.

## Xitoy tilidagi odatiy jumlalarni tokenizatsiya samaradorligi

Quyida `mcut_bench -- --sample` amaliy o'lchovida `MCUT`ning odatiy xitoy muloyim jumlalari, aniqqiy jumlalar va ko'p tilli aralash jumlalardagi chiqishlari keltirilgan:

| Asl matn | Precise rejimi | Search rejimi |
|---|---|---|
| Nankin shahri Yangtszi katta ko'prigi | Nankin shahri / Yangtszi katta ko'prigi | Nankin / Nankin shahri / Yangtszi / katta ko'prik / Yangtszi katta ko'prigi |
| Turmush qurgan va hali turmush qurmaganlar | turmush qurgan / -ning / va / hali / turmush qurgan / -ning | turmush qurgan / -ning / va / hali / turmush qurgan / -ning |
| Hayotning kelib chiqishini tadqiq qilish | tadqiq qilish / hayot / -ning / kelib chiqishi | tadqiq qilish / hayot / -ning / kelib chiqishi |
| Stol tennisi kim oshdi savdosi tugadi | stol tennisi / kim oshdi savdosi / tugadi | ping-pong / stol tennisi / kim oshdi savdosi / tugadi |
| Yomg'irli kunda mehmonni qoldirish, osmon odamni qoldiradimi? | yomg'irli kun / qoldir / mehmon / kun / odam qoldir / qoldirmaydi | yomg'ir / yomg'irli kun / yomg'irli kun / qoldir / mehmon / kun / odam qoldir / qoldirmaydi |
| Sanoat va axborot texnologiyalari vazirligining ayol xodimi har oy quyi bo'limlardan o'tib, 24 portli kommutator va boshqa texnik qurilmalarni o'rnatish ishlarini og'zaki topshirishi kerak | ish / xat / bokira / ish yurituvchi / har oy / o'tadi / quyi / bo'lim / hamma / kerak / og'zaki / topshiriq / 24 / og'iz / kommutator / va boshqalar / texnik / qurilma / -ning / o'rnatish / ish | ish / xat / bokira / ish yurituvchi / har oy / o'tadi / quyi / bo'lim / hamma / kerak / og'zaki / topshiriq / 24 / og'iz / almashish / kommutator / va boshqalar / texnika / texnik / qurilma / -ning / o'rnatish / ish |
| Xitoy Xalq Banki depozit zaxira normasini pasaytirishni e'lon qildi | Xitoy Xalq Banki / e'lon qildi / pasaytirdi / depozit / zaxira / norma | Xitoy / xalq / xalq / bank / xitoylik / Xitoy Xalq Banki / e'lon qildi / pasaytirdi / depozit / tayyorlash / zaxira / norma |
| Rust 1.85 UTF-8, GPT-4o va v1.20.3 ni qo'llaydi, yuqori unumli to'liq matn qidiruvi | Rust / 1.85 / qo'llaydi / UTF-8 / GPT-4o / va / v1.20.3 / yuqori unum / to'liq matn / qidiruv | Rust / 1.85 / qo'llaydi / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / va / v1.20.3 / v1 / 20 / 3 / unum / yuqori unum / to'liq matn / qidiruv |
| Men C++ va Rust tili bilan qidiruv dvigateli ishlab chiqaman | men / bilan / C / va / Rust / tili / ishlab chiqish / qidiruv dvigateli | men / bilan / C / va / Rust / tili / ishlab chiqish / qidiruv / indeks / dvigatel / qidiruv dvigateli |
| Bugun Nankin shahri Yangtszi katta ko'prigiga boraman. Ertaga Tokioda test qilaman. | bugun / boraman / Nankin shahri / Yangtszi katta ko'prigi / ertaga / -da / Tokio / -da / test / qilaman / -man | bugun / boraman / Nankin / Nankin shahri / Yangtszi / katta ko'prik / Yangtszi katta ko'prigi / ertaga / -da / Tokio / -da / tes / to / test / qilaman / -man |
| Aniqqiy xitoy qidiruv dvigateli va sun'iy intellekt ma'lumotlar bazasi tizimi | aniqqiy / xitoy / qidiruv / dvigatel / va / sun'iy intellekt / ma'lumotlar bazasi / tizim | aniqqiy / xitoy / qidiruv / dvigatel / va / sun'iy / intellekt / sun'iy intellekt / ma'lumot / ma'lumotlar bazasi / tizim |
| Taypey shahar hukumati tezyurar temir yo'l va tabiiy tilni qayta ishlash texnologiyasini rivojlantirmoqda | Taypey shahri / hukumat / rivojlantirmoqda / tezyurar temir yo'l / va / tabiiy til / qayta ishlash / texnologiya | Taypey / Taypey shahri / hukumat / rivojlantirmoqda / tezyurar / temir yo'l / tezyurar temir yo'l / va / tabiiy / til / tabiiy til / qayta ishlash / texnologiya |
| An'anaviy xitoy tili, yapon tili testi va Rust 1.85 aralash qidiruv dvigateli | An'anaviy / Xitoy / va / Yapon / tili / テスト / hamda / Rust / 1.85 / aralash / qidiruv / dvigateli | An'anaviy / Xitoy / va / Yapon / tili / テス / スト / テスト / hamda / Rust / 1.85 / aralash / qidiruv / dvigateli |

Yangi soʻzlar va zamonaviy ijtimoiy tarmoq ogʻzaki iboralari ham qoʻl bilan tuzilgan qoidalarsiz tabiiy tarzda ajratiladi (masalan, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). `C++`, `Rust语言`, `GPT-4o模型` kabi xilma-xil yozuv tizimlariga tegishli sohaviy atamalar uchun oldindan tuzilgan `.mdict` foydalanuvchi lugʻati orqali butun soʻzni bevosita bloklash mumkin (yuqoridagi boʻlimning 4-qadamiga qarang).

## Algoritm va dizayn

- Blok vektorlashgan nuqtali chiziqli klassifikatsiya (PLC): [Vaporetto](https://arxiv.org/abs/2406.17185) ilhomida so'zlarni bo'lishni har bir belgi oralig'idagi chiziqli baholash sifatida modellash orqali Viterbi to'ri va heap'dagi dinamik massivlarni to'liq yo'qotadi. Oddiy yo'l 128 slotli uzluksiz stack buferidan va [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` prefiks kesish orqali massoviy chegara aniqlashdan foydalanadi; toza BMP xitoycha qisqa gaplar yanada soddalashgan stack tez yo'liga tushadi, to'g'ridan-to'g'ri 3 bayt qadam bilan dekod qilinadi, `HAN4` tur koeffitsienti oldindan qatlangan bo'lib, `i16` ofisi bo'lmasligi matematik isbotlangan shartda yagona buyruq `wrapping_add` orqali yig'iladi, qo'shimcha ish xotirasining doimiysi $O(1)$ bo'ladi. `Search` rejimi baholash bosqichida `u64`/`u128` bit maskalariga yozilgan 2/3 so'zlik lug'at tushish natijalarini qayta ishlatadi, shu orqali uzun so'zlarni ikkinchi marta jadvaldan qidirishdan voz kechadi.
- 8 slotli SWAR SwissTable birlashtirilgan prefiks daraxti (`FusedTrie`): yakka so'z og'irligi, 2/3-gram og'irligi va ikki bosqichli lug'at prefiks moslashuvini bir statik nol nusxa-kopi strukturasida birlashtiradi, yuklash davrida doimiy slot guruhlari bo'yicha kesimlarni tekshiradi va issiq yo'da segmentatsiya hamda bo'lish xarajatlaridan qochadi. Issiq hududdagi BMP xitoycha harflari to'g'ridan-to'g'ri massiv orqali bir qadamda 14-bit ixcham belgi ID'iga o'tkaziladi; 4 baytli yakka so'z og'irligi jadvali L1 keshda doimiy joylashadi; chuqurlik ≥ 2 bo'lgan o'tish slotlari har guruhda 8 slotli `u64` boricsiz SWAR 7-bit teglarini parallel solishtiradi, taxminan 95% mos kelmas so'rovlar yakka so'z boshqaruv baytini yuklagach asosiy slot jadvaliga tegmasdan to'xtaydi; ichki turlar qo'shimcha 20-bit farzand Blum filtri va 2-bit lug'at kuch-silliq bosqich bitlariga ega bo'lib, 4 so'z oldindan dasturiy oldindan olish orqali xotira kechikishini yashiradi.
- SIMD jumla chegarasi skaneri va xatfonda o'zaro marshrutlash: katakana/yo'qlig'i hujjatlar `fearless_simd` `u8x16` to'liq bo'lim tez qarori orqali jumla bo'yicha bo'lishni to'g'ridan-to'ri o'tkazib yuboradi, CJK belgi va to'liq kenglikli belgilar oraliq tez yo'l orqali Unicode sekin jadval qidiruvdan chiqadi; katakana/yo'qligi hujjatlari katakana va 515 ta xitoy-yapon o'zaro mutanoqis gerogliflar (`O(1)` kompilyatsiya davridagi `[u64; 328]` bitmasiv jadvali) orqali avtomatik xitoy, yapon yoki jumla ichida aralash bo'lim marshrutini aniqlaydi.
- Yagona nol-xarajat trait abstraksiyasi: `Cut` `MCUT`, `Cutter`, `PlcSegmenter` kirishlarini birlashtiradi, `LangCut` va `LangPack` kompilyatsiya davridagi umumiy zanjir `LangChain<L, E>` (yoki kesim/`Vec`) orqali yangi tillarni kengaytiradi, nol o'lchamli joyband `NoLang::IS_EMPTY` kompilyatsiya davrida ortiqcha tarmoqlarni yo'q qiladi.
- `.mcut` va `.mdict` ikkilik formatlari: `.mcut` (80 baytli fayl sarlavhasi 30 baytli ikki qatlamli lug'at og'irliklari + tur jadvali + `FusedTrie` ni o'z ichiga oladi) va `.mdict` (32 baytli fayl sarlavhasi + aralash xatfona belgisi + Daciuk minimal siklsiz FST) ikkalasi ham raqam, yuklash davrida chegaradan oshish tekshiruvi va `ihash::hash32` kontrol yig'indisiga ega; tekshiruvdan o'tgach nol-kopiyali havola mumkin.

## Oflayn o'qitish va oldindan qurilgan lug'atlar

Oldindan tuzilgan lugʻat doimiy ravishda yangilanib boriladi; korpuslar anʼanaviy statik soʻz lugʻatlariga nisbatan tez yangilanadi: `Ultra-FineWeb-zh`, `FineWeb-2` va Universal Dependencies asosiy korpuslari tashqarisida, [Bluesky](https://bsky.network/) haqiqiy ijtimoiy tarmoq real vaqt ogʻzaki soʻzlariga ham ulanadi, natijada `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` kabi zamonaviy yangi soʻzlar darhol aniq ajratiladi.

To'liq korpus, veb-sarab va o'qitish asboblari alohida [mcut_train](https://atomgit.com/i18n-site/mcut_train) da joylashtirilgan:

- PageRank asosidagi ijtimoiy korpus yigʻish (`mcut_train crawl`): jonli efirlar va mavzu urugʻlari yordamida koʻp tilli obuna munosabatlari grafigi quriladi, mavzuga sezgir Personalized PageRank orqali faol akkauntlar tanlanadi (standart `min_follower = 10`; oddiy va anʼanaviy xitoychada cheklovi yoʻq — topilgani qancha boʻlsa shuncha yigʻiladi), kam post yozgan va obunalarni sunʼiy oshirgan akkauntlar chiqarib tashlanib, `data/{zh,zh-TW,ja,th}` tili boʻyicha kataloglarda har bir foydalanuvchi uchun bitta [NestedText](https://nestedtext.org/) (`.nt`) faylida saqlanadi; yozishdan oldin bir muallif doirasidagi asl postlar va SimHash orqali dublikatlar avtomatik tozalanadi hamda `last_rkey` orqali toʻxtash nuqtasidan inkremental yangilanish qoʻllab-quvvatlanadi.
- Semantik hash deduplikatsiya (`mcut_train dedup`): 64 bitli Charikar SimHash va 5 segmentli LSH (Gemming masofasi 4 dan oshmasa o'xshash deb hisoblanadi) orqali postlar orasida duplikatlarni olib tashlaydi va mustaqil jumlalarni ajratadi, muallif identifikatori bilan korpus oqimini bir vaqtda chiqarib, mualliflararo taqsimotni o'lchaydi.
- Iki oqimli nazoratsiz yangi so'z olish (`mcut_train mine`): ko'p shardli veb korpus va ijtimoiy ko'p muallifli korpus oqimlarini birlashtiradi, Min-Split mutabaqatli ma'lumot (PMI), chap/o'ng tarmoq entropiyasi ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), qo'shni tur soni ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) va C-value qism-so'z yutilishini tuzatish orqali yangi so'zlarni kashf etadi, so'ngra `filter/*.txt` va qo'lda lug'at muhokamasi orqali parchalar hamda shovqinni filtrlaydi.
- AutoPhrase so'z turkumi chegarasi + so'z darajasidagi MDL EM o'z-distillash (`mcut_train em-segment`): [AutoPhrase](https://arxiv.org/abs/1702.04457) va Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)) dan foydalanib, faqat so'z turkumi chegarasi va so'z darajasidagi MDL siqish foyda testidan o'tgan yuqori birikishli yangi so'zlarni lug'atga kiritadi, 3 davra EM Viterbi qayta tokenizatsiyani o'tkazadi va OpenCC (`s2twp`/`s2hk`) orqali haqiqiy aniqqiy xitoy ijtimoiy yangi so'zlari bilan birlashtirib, ikki qatlamli asosiy/kengaytirilgan lug'at generatsiya qiladi.
- L1-L2 chiziqli SVM va ta'sir darajasi kesish (`mcut_train train`): koordinatali tushish orqali L1 regularlashtirilgan L2-xato chiziqli SVM ni yechadi, chastota og'irligi ta'sir $\sum |w| \cdot \sqrt{f}$ asosida yuqori foydali n-gram'larni saralab, `.mcut` ga kvantlab paketlaydi.

Eng so'nggi ijtimoiy korpusni muntazam olib, lug'atni qayta o'qitish kerak bo'lganda, quyidagi qadamlarni bajaring:

```bash
# 1. Mustaqil korpus va o'qitish repozitoriyasini klon qilish
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. PageRank asosida eng so'nggi Bluesky korpusini inkremental olib olish data/{zh,zh-TW,ja,th} ga
./script/crawl.sh

# 3. Semantik hash dedup, ikki oqimli yangi so'z olish, EM qayta tokenizatsiya va 6 daraja modelni mcut_dict ga qayta o'qitish
./script/train_all.sh

# 4. Yangi OOV lug'at va eski/yangi model tokenizatsiya solishtirishini tekshirish (shovqin so'zlarni filter/zh.txt ga qo'shib qayta ishga tushirish kifoya)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Matn lug'atini nol-kopiyali .mdict ikkilik lug'atga kompilyatsiya qilish yoki model/lug'at statistikasini ko'rish
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Ishlash samaradorligi baholari tafsilotlari

${ ./bench/detail.md }
