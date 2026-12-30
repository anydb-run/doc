# icode

Rust va JavaScript uchun ustunli ikkilik serializatsiya kutubxonasi.

Rust tomonda `serde` ga bogʻliqlik talab qilinmaydi, `icode::Encode` va `icode::Decode` orqali kodlash/dekodlash implementatsiyalari hosil qilinadi; JavaScript tomonida [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) orqali kodlash/dekodlash va statik kod generatsiyasi taqdim etiladi, Rust tomoni chiziq formati bilan toʻliq mos keladi.

Mahsulotlar aniqlashtirilgan little-end kodlash formatidan foydalanadi, har xili arxitektura va bayt tartibidagi kompyuterlarda bir xil bayt oqimi hosil qilinadi.

Bitta kadr formati doirasida strukturani oxiriga standart qiymatli maydonlar qo'shilgandan so'ng yangi va eski strukturalar bir-birini o'qish mumkin. Rust kirishdagi tarmoqlarni `&str` orqali qarz olishni qo'llab-quvvatlaydi.

Eski kadr formatidan yangilashda avval eski dekodlovchi bilan mavjud ma'lumotlar o'qib olinadi, so'ng yangi kodlovchi orqali qayta kodlanadi. Rust va JavaScript tomonlari sinxron yangilanadi. Eski va yangi formatlar birga bo'lganda dekodlovchini tanlash uchun tashqi versiya belgisi ishlatiladi, faqat so'nggi baytga tayanib formatni aniqlash mumkin emas.

## Ishlash tezligi baholash

${ ./bench.md }

## Ishlatish

### Rust

To‘liq ishlaydigan kodni [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs) faylidan ko‘rishingiz mumkin.

```rust
use icode::{Buffer, decode, encode};

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
enum Kind {
  Sensor,
  Gateway,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct Metric {
  id: u32,
  kind: Kind,
  label: String,
  value: f32,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct BorrowedLog<'a> {
  host: &'a str,
  code: u16,
}

// `Default` ni amalga oshirmagan turlar uchun, maydon yetishmasa `#[icode(default = ...)]` orqali boshlanadi.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Asl maydonlar tartibi va turlari oʻzgarishsiz saqlanadi, faqat struktura oxiriga yangi maydonlar qoʻshiladi.
#[derive(Debug, Default, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV2 {
  host: String,
  #[icode(default = 8080)]
  port: u16,
  #[icode(default)]
  tls: bool,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct ProfileV1 {
  name: String,
  endpoint: EndpointV1,
}

// Kontener darajasidagi `#[icode(default)]` alohida koʻrsatilmagan maydonlar uchun `Default::default()` dan foydalanadi.
#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
#[icode(default)]
struct ProfileV2 {
  name: String,
  endpoint: EndpointV2,
  retry: u16,
  #[icode(default = "guest".to_owned())]
  role: String,
  #[icode(default = Limit(100))]
  quota: Limit,
  #[icode(skip, default = Limit(1))]
  local_limit: Limit,
  #[icode(skip)]
  cached: bool,
}

fn main() {
  // 1. Struktura va enum uchun asosiy kodlash/dekodlash, `icode::Encode` va `icode::Decode` hosil qilish
  let metric_li = vec![
    Metric {
      id: 1001,
      kind: Kind::Sensor,
      label: "temp".into(),
      value: 23.5,
    },
    Metric {
      id: 1002,
      kind: Kind::Gateway,
      label: "uplink".into(),
      value: 99.0,
    },
  ];
  let raw = encode(&metric_li);
  let back: Vec<Metric> = decode(&raw).unwrap();
  assert_eq!(metric_li, back);
  println!("encoded bytes: {}", raw.len());

  // 2. Buffer ni qayta ishlatish, qoʻngʻiroqlar orasidagi toʻplam ajratishni kamaytirish
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Nul kopiya biriktirish bilan `&'a str` maydonlarini dekodlash
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Struktura oxiridagi maydonlar evolyutsiyasida ikki tomonlama moslik (jamo strukturalar bilan)
  let v1 = ProfileV1 {
    name: "node".into(),
    endpoint: EndpointV1 {
      host: "10.0.0.1".into(),
    },
  };
  let v1_raw = encode(&v1);
  let v2_from_v1: ProfileV2 = decode(&v1_raw).unwrap();
  assert_eq!(
    v2_from_v1,
    ProfileV2 {
      name: "node".into(),
      endpoint: EndpointV2 {
        host: "10.0.0.1".into(),
        port: 8080,
        tls: false,
      },
      retry: 0,
      role: "guest".into(),
      quota: Limit(100),
      local_limit: Limit(1),
      cached: false,
    }
  );

  let v2 = ProfileV2 {
    name: "worker".into(),
    endpoint: EndpointV2 {
      host: "10.0.0.2".into(),
      port: 9000,
      tls: true,
    },
    retry: 3,
    role: "admin".into(),
    quota: Limit(500),
    local_limit: Limit(8),
    cached: true,
  };
  let v2_raw = encode(&v2);
  let v1_from_v2: ProfileV1 = decode(&v2_raw).unwrap();
  assert_eq!(
    v1_from_v2,
    ProfileV1 {
      name: "worker".into(),
      endpoint: EndpointV1 {
        host: "10.0.0.2".into(),
      },
    }
  );
}
```

Interfeys va hosil qilingan xususiyatlar tavsifi:

- `encode` / `decode`: bir martalik serializatsiya va deserializatsiya kirish nuqtalari.
- `Buffer`: ichki ustun buferi va kodlashchi holatini qoʻngʻiroqlar orasida qayta ishlatish, takrorlanuvchi xotira ajratishdan qochish.
- `Encode` / `Decode<'a>` / `DecodeOwned`: hosil qilingan makrolar orqali yaratilgan kodlash/dekodlash traitlarini qoʻllab-quvvatlaydi; `derive` xususiyati oʻchirilganda faqat yadro interfeysi va qoʻlda amalga oshirishlar kompilyatsiya qilinadi.
- `#[derive(icode::Encode, icode::Decode)]`: nomlangan strukturalar, tuple strukturalar, birlik strukturalar va enumlarni qoʻllab-quvvatlaydi, biriktirish hayot davri parametrsi bilan ishlash qoʻllab-quvvatlanadi.

### JavaScript

JavaScript tomonida [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) orqali kodlash/dekodlash taqdim etiladi, toʻliq namuna [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js) da keltirilgan.

```js
import {
  bool as boolE,
  def as defE,
  enu as enuE,
  enuVal as enuValE,
  f32 as f32E,
  str as strE,
  struct as structE,
  u16 as u16E,
  u32 as u32E,
  vec as vecE
} from '@i18n.site/icode/encode.js'
import {
  bool as boolD,
  def as defD,
  enu as enuD,
  enuVal as enuValD,
  f32 as f32D,
  str as strD,
  struct as structD,
  u16 as u16D,
  u32 as u32D,
  vec as vecD
} from '@i18n.site/icode/decode.js'
import { DEF, ENUM, STR, STRUCT, U16, VEC } from '@i18n.site/icode/const.js'
import gen from '@i18n.site/icode/gen.js'

// 1. Toʻgʻridan-toʻgʻri kompozitsiyalardan foydalanib ustunli kodlash va dekodlash
const metricE = structE([u32E, enuE(2), strE, f32E]),
  metricD = structD([u32D, enuD(2), strD, f32D]),
  listE = vecE(metricE),
  listD = vecD(metricD),
  metric_li = [
    [1001, 0, 'temp', 23.5],
    [1002, 1, 'uplink', 99.0]
  ],
  raw = listE(metric_li)

console.log('decoded metrics:', listD(raw))

// 2. Struktura oxiridagi maydonlar evolyutsiyasida ikki tomonlama moslik
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Boʻshliqli massiv enumi (boʻshliklar yuklamasiz variantlarni koʻrsatadi)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Raqamli tavsif asosida talab qilinganda import qilinadigan JS kodlash/dekodlash modullarini generatsiya qilish
const schema = {
    Kind: [ENUM, ['Sensor', 'Gateway']],
    Endpoint: [
      STRUCT,
      [
        ['host', STR],
        ['port', [DEF, U16, 8080]],
        ['tags', [VEC, STR]]
      ]
    ],
    Node: [
      STRUCT,
      [
        ['kind', 'Kind'],
        ['tags', [VEC, STR]],
        ['endpoint', 'Endpoint']
      ]
    ]
  },
  file_li = gen(schema)

console.log(
  'generated files:',
  file_li.map(([path]) => path + '.js')
)
```

JavaScript modullari tavsifi:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: kodlash va dekodlash alohida kompozitsiyalarga ajratilgan, struktura, tuple va enum yuklamalari pozitsional massivlarga moslanadi, paker bilan talabga qarab tree-shaking optimallashtirish.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: sonli tur tavsifi asosida statik JS kodlash/dekodlash modullari generatsiya qilinadi, `icode2js` command line orqali ommaviy chiqariladi.
- Toʻliq turlar roʻyichi, xato kodlari va kod generatsiyasi tavsifi [icode.js hujjati](https://atomgit.com/i18n-site/rs/tree/main/icode.js) da keltirilgan.

## Struktura evolyutsiyasi va moslik

Strukturalar maydonlarni joylashuvi bo'yicha moslaydi. Kodlangan maydonlarning tartibi, turi va kodlash usuli o'zgarishsiz qolishi shart; oxiriga standart qiymatli maydonlar qo'shilsa versiyalar o'rtasida o'qish mumkin bo'ladi. Ushbu qoida muhoim strukturalar va to'plamlardagi strukturalarga ham amal qiladi.

- Yangi struktura eski ma'lumotlarni o'qishda faqat yetishmayotgan so'nggi ustunlarga standart qiymatlar to'ldiriladi. E'lon qilingan ustun qisqarsa xatolik qaytariladi.
- Eski struktura yangi ma'lumotlarni o'qishda noma'lum so'nggi ustunlarni o'tkazib yuboradi, qayta kodlashda ular tashlanadi. Kengaytirilgan maydonlarni saqlash kerak bo'lsa, to'liq struktura haqida biladigan dastur ularni yozib qaytarishi lozim.
- Xuddi shu turdagi maydonlar tartibini almashtirish ma'noni jim holda o'zgartirishi mumkin. Oddiy koryotlar va enum yuklamalari mustaqil struktura chegarasiga ega emas; kengaytirish kerak bo'lsa struktura orqali o'rash mumkin. Ko'p variantli enum oxiriga struktura ichida joylangan variant qo'shilganda va yangi variantlar soni nolga teng bo'lsa, yangi va eski versiyalar ikki yo'nalishda o'qish mumkin; bitta variantli enum ko'p variantli enumga kengaytirilsa teg ustuni tuzilishi o'zgaradi, shu qoidaga kirilmaydi.
- To'plam kalitlarining yagonaligini saqlab turish lozim. O'qilgandan keyin har xil kalitlar bittaga qo'shilsa `BTreeMap` va `BTreeSet` `Error::DuplicateKey` qaytaradi.

Konfiguratsiya xususiyatlari tavsifi:

- `#[icode(default)]` (maydon): struktura oxiridagi yangi maydonlarni belgilaydi, yetishmasa `Default::default()` chaqiriladi; shu xususiyatdan keyingi oʻtkazib yuborilmagan maydonlar ham `default` yoki `skip` bilan belgilanishi kerak.
- `#[icode(default)]` (struktura): joriy struktura ichida alohida sozlanmagan va oʻtkazib yuborilmagan maydonlar uchun `Default::default()` ni birlamli yoqadi, maydon turi `Default` ni amalga oshirishi kerak.
- `#[icode(default = ifoda)]`: yetishmayotgan maydon uchun boshlang'ich ifodani belgilaydi, `Default` amalga oshirilmagan turlar yoki nolga teng bo'lmagan standart qiymat kerak bo'lgan holatlarda qo'llaniladi. Ifodadagi `Self` asl struktura yoki enumga, `return` esa faqat shu maydonning boshlang'ich qiymatini qaytaradi.
- `#[icode(skip)]`: shu maydonni kodlash va dekodlashni e'tibordan chiqaradi, dekodlashda `Default::default()` bilan toʻldiriladi yoki `#[icode(skip, default = ifoda)]` bilan boshlangʻich qiymat belgilanadi.
- `#[icode(crate = yoʻl)]`: oʻrash crate orqali `icode` ni qayta eksport qilganda makro kengaytirish yoʻlini belgilaydi.

Butun muhoim maydon yetishmasa tashqi maydonning boshlang'ich qoidalari bo'yicha obyekt tuziladi. Misol uchun `EndpointV2` keltirilganda mavjud eski endpoint ni o'qishda `port` yetishmasa `8080` bo'ladi. Agar butun endpoint yetishmasa va tashqi qism `#[icode(default)]` dan foydalansa, hosila qilingan `EndpointV2::default()` portni `0` ga qo'yadi.

## Kadr formati

Har bir ildiz qiymati bitta kadr sifatida kodlanadi, ketma-ket joylashtiriladi: ustunlar ma'lumotlari, oldinchi tartibdagi struktura metama'lumotlari, baytlar teskari tartibida yozilgan metama'lumotlar jami uzunligi. Metama'lumot butinlari va paketlenadigan ustunlardagi istisno hisoblari eng qisqa belgisi yo'q LEB128 da ifodalanadi.

Struktura tuguni bo'lmasa kadr oxiriga baribir `0` yoziladi. Masalan `()` `[0]` ga, `7u8` `[7, 0]` ga kodlanadi. Yangi enum varianti strukturaning ilk bor kiritilganini nazarda tutsa ham, agar ushbu kadri u ishlatilmagan bo'lsa mavjud variantlarning kadr tuzilishi o'zgarishsiz qoladi.

Struktura ustunlari gupi faqat elementlar soni noldan katta bo'lganda tugun chiqaradi; bo'sh to'plamlar, `Option::None` va nol hisobli enum variantlari yuklama hosil qilmaydi va tugun yozilmaydi. Tugun avval ixcham sarlavhani yozadi: `(maydonlar soni << 2) | (yuklama bor << 1) | farzandlar bor`, so'ng mos baynocker 1 bo'lganda nolga teng bo'lmagan yuklama baytlari soni va nolga teng bo'lmagan farzandlar metama'lumotlari baytlari soni yoziladi. Maydonlar soni `skip` ni chiqarib tashlaydi, nol baytli maydonlarni o'z ichiga oladi; farzandlar uzunligi joriy tugunni o'z ichiga olmaydi.

Yoziladigan maydonlar soni `w`, o'qiladigan maydonlar soni `r`, majburiy oldin uzunligi `p` deb belgilaymiz.

- `w < p` bo'lganda dekodlash rad etiladi.
- Agar katta bo'lsa avval `min(w, r)` ta ustun o'qiladi. Har bir muhoim tugun ushbu qoidani mustaqil qo'llaydi.
- `w <= r` bo'lganda ushbu tugun ichidagi yuklama va farzandlar metama'lumotlari aynan sarflanishi kerak; qolgan `r - w` ta maydon standart qiymatlar orqali to'ldiriladi.
- `w > r` bo'lganda tugun chegaralari bo'yicha noma'lum oxir o'tkazib yuboriladi, noma'lum ustunlarning ichki mazmuni tahlil qilinmaydi.

Ushbu qoidani daraxt balandligi bo'yicha tekshirish mumkin. Barg tugun maydonlar soni orqali umumiy oldinni belgilaydi, ustun nol bayt band qilgani bilan ham uning mavjudligi aniqlanadi. Ota tugun farzand tugun sarlavhasini o'qib avval ikki uzunlik bo'yicha bo'limni ajratadi, so'ng kesim ichida rekurziv dekodlashni bajaradi. Shuning uchun farzand tugun qancha so'nggi ustunni to'ldirib yoki o'tkazib yuborsa ham ota tugun doim bo'lim tugash nuqtasidan keyingi aka-uka ustunni o'qiydi. Har bir tashrif etilgan tugun faqat bir bor o'qiladi, noma'lum bo'limni o'tkazib yuborish vaqti bo'lim hajmiga bog'liq emas.

Ushbu kafolat kirish kadrining haqiqiy bo'lishi va tomonlarning umumiy oldin bo'yicha kelishuvi talab qilinadi. Kadr maydonlar nomini va turini o'z ichiga olmaydi; bir xil kenglikdagi maydonlar tartib almashinuvini avtomatik aniqlash va noma'lum so'nggi ustunlarning ichki semantikani tekshirish mumkin emas.

## Ustunlarni tekshirish

- Bit paketlenadigan ustunlardagi har bir delta `base + delta <= 255` shartni qondirishi kerak, so'nggi baytda ishlatilmagan yuqori bitlar nol bo'lishi lozim. Dekodlovchi avval bit kengligi orqali butun ustun ko'chib ketmasligini isbotlashi mumkin, aks holda qatorma-qator tekshiradi.
- `PFOR` halqa oynadan foydalanadi. `d = (value - base) mod 256` deb belgilaymiz. `d < 15` bo'lganda yarim baytga to'g'ridan-to'g'ri `d` yozilishi kerak. Qolgan qiymatlar uchun `15` belgisi yoziladi, asl baytlar belgilar tartibi bo'yicha qochish jadvaliga saqlanadi. Belgilar va jadval elementlari bir-biriga mos kelishi lozim.
- Uzunlik ustuni yordamchi ustunda saqlanadigan uzunlikni `255` belgisi bilan ko'rsatadi. Avval har bir yordamchi qiymat kamida `255` ekanligi tekshiriladi, so'ng umumiy uzunlik chegarasi tekshiriladi.
- Tarmoq lug'atida avval har bir elementning UTF-8 kodlashi tekshiriladi, so'ng takroriylik so'raladi. Xuddi shu xeshga ega bo'lgan nomzod elementlar baytdan-baytga solishtiriladi. Yangi raqamlar `0` dan boshlab ilk paydo bo'lish tartibida oshib boradi, ko'rilgan raqamlar takrorlanishi mumkin. Dekodlashda har satrda avval raqam tekshiriladi, so'ng shu satrdagi baytlar soni jamlanadi va chekka tekshiriladi, oxirida barcha elementlar ishlatilgani tasdiqlanadi.
- Kodlovchi namunalar asosida siqish usulini tanlashi mumkin. Dekodlovchi faqat to'liq ma'lumot yoki isbotlanadigan chegaralar asosida to'g'rilikni aniqlaydi.

## Dekodlash chegaralari

`decode` va `Buffer::decode` standart holda ustun bo'yicha ochiladigan uzunlikni cheklaydi; standart qiymat `DEFAULT_LIMIT` (`2^24`). To'plamlar bir ustundagi barcha qatorlarning elementlar soni asosida hisoblanadi, o'lchami o'zgarmas massivlar ochilgandan keyingi elementlar soni asosida hisoblanadi, tarmoqlar ochilgandan keyingi UTF-8 baytlar jami asosida hisoblanadi. Siqish darajasi chegaraga ta'sir qilmaydi.

`decode_with_limit(raw, max_len)` va `Buffer::decode_with_limit(raw, max_len)` faqat ushbu chaqiruvni moslaydi. 64-bitli platformalarda `0..=2^30-1` ko'rsatiladi, 32-bitli platformalarda maksimum `2^27-1`; chekka tashqarida `Error::Len` qaytariladi. Kodlashda standart dekodlash chegarasi qo'llanilmaydi. Katta hajmli ma'lumotlarni qayta ishlashda o'qish tomonida yetarli chegara o'rnatish yoki bo'laklab kodlash lozim. Chegara faqat kadri haqiqiy dekodlanadigan ustunlarni cheklaydi. Yetishmayotgan maydonlarning standart qiymatlar lokal kodlang quriladi; chaqiruvchi uning xarajati va natija umumiy xotira bandini alohida nazorat qilishi kerak.

## Asosiy dizayn

- Aniqlashtirilgan little-end: barcha butun sonlar va suzuvchi sonlar belgilangan little-end tartibi va bit kengligi boʻyicha kodlanadi, hosil boʻlgan bayt oqimi platforma bayt tartibi va koʻrsatkich kengligidan mustaqil.
- Ustunli saqlash va bayt tekisliklariga ajratish: bir xil nomli maydonlar uzluksiz yigʻilgan holda saqlanadi, butun sonlar (framening asosiy qiymatiga nisbatan ayirib tashlangandan soʻng) va suzuvchi sonlar samarali bayt tekisliklariga boʻlinadi, `zlib` va `zstd` uchun mahalliy korrelyatsiyani oshiradi.
- Moslashuvchan ustun kodlash: bayt tekisliklari qiymatlar taqsimotiga koʻra doimiy qiymat, bit kengligi yigʻish, `PFOR` oddiy tuzatma yoki asl kanalini tanlaydi; matn ustunlari asosiga koʻra doimiy qiymat, darajalangan lugʻat va asl boʻlim kanallarini almashtiradi.
- Vektor primitivlarini ajratish: arxitektura bogʻliq vektor implementatsiyalari ichki yagona yadro trait orqali yigʻiladi, little-end arxitekturalar SIMD yoʻliga yoʻnaltiriladi, qolgan arxitekturalar va qisqa uchlar skalyar implementatsiyaga qaytadi.
- Dekodlash to'liq tekshiruvi: aniq qoidalarga ko'ra kadr oxiri, standart LEB128, tugunlar noldan farqli belgilar bir-birga mosligi, ustunlar chegaralari, siqilgan ustunlar oxirida ishlatilmagan to'ldiruvchi nol bitlar, enum farqlagich qiymatlari va UTF-8 to'g'riligi tekshiriladi.

## Ishlash tezligi bahosi tafsilotlari

${ ./bench/detail.md }
