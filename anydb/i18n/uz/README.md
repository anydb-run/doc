<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/uz/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/uz/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/uz/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/uz/mobile.24.svg" width="100%" alt="AnyDB ko'p protokollı taqsimotli ma'lumotlar bazasidan sinash uchun bosing" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB — to'liq Rust tilida yozilgan ko'p protokollı ma'lumotlar bazasidir. U birlashtirilgan kalit-qiymat saqlash interfeysi, yadro uchun umumiy qulfisiz runtime va yuqori zichlikdagi mahalliy saqlash dvigateli asosida qurilgan.

U ko'plab protokollarni birlashtirilgan saqlash dvigateli, ko'p ijarachilik va foydalanishni o'lchash poydevoriga jamlashadi, har xil dvigatel uchun alohida instansiyalarni ta'minlash shart emas. Silliq kengayish va millionlab bo'sh ulanishlarni susuzlatib to'xtatish qo'llab-quvvatlanadi.

Mustaqil asosiy baza sifatida ishlatilishdan tashqari, AnyDB mavjud PostgreSQL (PG) yoki Valkey (Redis) asosiy bazasining nusxasi sifatida to'g'ridan-to'g'ri ulanishi mumkin — masofaviy zaxira nusxa olish, faqat o'qish tahlilini uzib yuborish va bosqichma-bosqich ko'chirish uchun. MariaDB va Oracle uchun ekvivalent qobiliyatlar hali yo'l xaritasida saqlanmoqda.

## Protokollarni qo'llab-quvvatlash

PostgreSQL va Valkey serverda standart holatda yoqilgan bo'lib, Cargo xususiyat belgilariga ko'ra talab qilinganda kesilishi mumkin. MariaDB va Oracle standart xususiyatlar to'plamiga kirmaydi, ularni ochiq belgilash kerak. Har bir protokol mustaqil portga quloq soladi va kalit fazosining oldidan maxsus ma'lumotlar tarmoqlarini izolyatsiya qiladi, shu orqali bitta instansiya bir necha ish joyini bir-biriga aralashmasdan boshqaradi.

- PostgreSQL (`pg`, standart yoqilgan, standart port `5432`): PostgreSQL 19 protokoli va `pgoutput` asosidagi ikki tomonlama mantiqiy nusxalash.
- Valkey (`valkey`, standart yoqilgan, standart port `6379`): Valkey 9.2 protokoli (standart RESP2, `HELLO 3` orqali RESP3 ga ko'tariladi), Lua 5.1/funksiyalar (standart RESP2, `setresp(3)` orqali RESP3 yoqiladi) va `PSYNC2`/AOF nusxalash.
- MariaDB (`mariadb`, standart o'chiq, yo'l xaritasi, standart port `3306`): MariaDB 13.2 protokoli va ikki tomonlama Binlog nusxalash.
- Oracle (`oracle`, standart o'chiq, yo'l xaritasi, standart port `1521`): [IvorySQL](https://github.com/IvorySQL/IvorySQL) asosidagi semantik, TNS protokoli va mantiqiy o'zgarish oqimi.

Ochiq manba dasturlar va boshqaruv vositalarining asosiy ish oqimlari bilan mosligini qamrab oluvchi boshidan oxirigacha regression sinovlar, batafsil ma'lumot [compat](https://atomgit.com/anydb/compat) manbaasida.

## Nusxa va masofaviy zaxira nusxa olish

Har bir protokolning yagona nusxa olish oqimlarini qabul qilish orqali AnyDB nusxa rejimida ma'lumotlarni sinxronlashni amalga oshiradi, bundan tashqari mavjud asosiy baza yoki ilova kodlarini o'zgartirish talab qilinmaydi:

- Geografik tanishni tiklash zaxira nusxasi: ma'lumotlar markazlararo yuqori oqim asosiy bazadagi o'zgarishlar obunachisiga ulanish va ularni birlashtirilgan kalit-qiymat saqlashga doimiy saqlash.
- Faqat o'qish va hisobot yuklamalarini bo'lish: faqat o'qish savdo so'rovlari, statistika eksporti va zaxira nusxalarni olib kelishni ishlab chiqish, shu orqali manba asosiy bazaga yuklamani kamaytirish.
- Ikki tomonlama sikllardan himoya va bosqichma-bosqich o'tish: transaksiya manba identifikatorlari orqali nusxa olish sikllarini oldini olish, ko'chirish davridagi ikki tomonlama yozish solishtirish va o'tish mashqlarini qo'llab-quvvatlash.

## Ko'p tenantli arxitektura va boshqaruv

- Tashkilot va ma'lumotlar bazasini ajratish: `u64` tashkilot identifikatori va `u64` ma'lumotlar bazasi identifikatorini qo'llab-quvvatlaydi. Bo'sh tashkilot taxminan 1 KB metadani sarflaydi, ixtisoslashgan qorshoq yoki bo'sh maydon ajratilmaydi.
- Aloqa jadvali va holatni deqandirish: [hio](https://crates.io/crates/hio) yordamida har yadroga bog'lash va qulaysiz tarmoq hadisa aylanuvchisi. Bo'sqinchi aloqalar holati deqandirilib ushlab turilishi mumkin, bu orqali xotira bazaviy miqdori munosib chegarada ushlab turiladi.
- To'rt bosqichli timeout boshqaruvi: tashkilot, baza, foydalanuvchi va sessiya darajasidagi eng kichik nolga teng bo'lmagan qiymat timeout cheklovi sifatida olinadi, sekin so'rovlar va uzoq transaksialarga yagona cheklov qo'llanadi.
- Ist'mol hisoblash va xarajat taqsimoti: tashkilot, baza va foydalanuvchi darajasida real vaqtda o'qish/yozish, hisoblash va saqlash hajmlari statistikasi yuritiladi, bu ko'p tashkiliy tarif tizimini qurishga imkon beradi.

## Ulkan konteynerlar va xitoy tilini so'zga bo'lish

- Yuz millionlab konteyner saqlashi: Valkey (Redis)dagi Hash, Set, ZSet, List, Stream va Bitmap konteynerlari versiyalangan bo'lim kalitlarga bo'lib kalit-qiymat saqlashga joylashtiriladi. Katta konteynerlar versiya almashinuvi va asinxron fon tozalash orqali o'chiriladi, bloklashchali navbatlarni uyg'otish esa o'zgarish oqimi va yadro o'rtasidagi xabarlar orqali boshqariladi.
- Xitoy tilini so'zga bo'lish va to'liq matn qidiruvi: SQL to'liq matn qidiruvi va Valkey Search ikkalasi ham [mcut](https://crates.io/crates/mcut) yordamida xitoy tilini so'zga bo'lish, [lexf](https://crates.io/crates/lexf) yordamida morfologik normallashtirish orqali teskari indeks quradi.

## Yo'l xaritasi: MariaDB va Oracle

Ushbu bosqichda foydalanuvchiga yetkaziladigan qoplamlar PostgreSQL, Valkey va umumiy asosiy komponentlarni o'z ichiga oladi. MariaDB va Oracle protokollari, dialektlari, tizim ko'rinishlari, nusxa olish va moslik to'plamlari hali kod bazasi va regression sinovlar to'sig'ida saqlanib qolgan, lekin standart chiqimda qatnashmaydi:

- `app/srv` va `app/embed` ning standart Cargo xususiyatlari faqat `pg`, `valkey`, `builtin_all` va `pg_abi` ni o'z ichiga oladi; MariaDB yoki Oracle ni qurish uchun `mariadb` yoki `oracle` xususiyatini ochiq yoqish talab qilinadi.
- Konteyner va lokal ishlab chiqish sozlamalari `mariadb.enabled` va `oracle.enabled` ni standart tartibda `false` deb belgilaydi; maxsus integratsiya sozlamalari ularni qayta yoqish mumkin.
- Aloqali vazifa kartalari `issue/next/` papkasida joylashgan, moslik to'plami, boshqaruv, nusxa olish, ekotizim ilovalari va unumdorlik kabi toifalarga bo'lingan. Joriy asosiy tarmoqda ularga paralel ishlab chiqish kanallari hali ajratilmagan.
- `./test.sh` va `./sh/clippy.sh` hali ham `--all-features` dan foydalanadi, shu sababli ikkala dvigatel uchun mavjud sinovlar regression sinov to'sig'i sifatida saqlanib qoladi, joriy qabul qilish maqsadi emas.

Ularni qayta yoqish uchun avval PostgreSQL, Valkey va umumiy asosiy komponentlarning P0/P1 to'plam vazifalarini yakunlash, kamida bitta takrorlanadigan haqiqiy ilova qabul qilish yo'lini taqdim etish va ularning umumiy ijrochi yoki protokol yo'lini qayta band qilmayotganligini tasdiqlash talab qilinadi.

## Modul tuzilishi

- `core/`: protokoldan mustaqil asosiy turlar, arifmetik kodlash, qoralama serializatsiyasi, to'liq qidiruv asosiy tuzilishi va vektorlashtirilgan ifodani baholash.
- `net/`: protokollar orasida umumiy tarmoq primitivlari va quloq solgichlar to'plami.
- `kv/`: birlashtirilgan saqlash interfeysi (`spi`), zich formatlar, mahalliy LSM dvigateli, MVCC tranzaksiyalar, shuntlash marshruti, RPC va asinxron siqish.
- `engine/`: katalog metadatalari, AutoID, indekslar, tranzaksiya saqlashi, onlayn DDL, partitsiyalash, to'liq qidiruv, tashkilotlar katalogi, foydalanishni o'lchash va o'zgarishlarni qamrab olish.
- `sql/`: SQL dialektlari, o'rta ifodalash, rejalashtirish optimallashtirishi, ijrochi, virtual makina va trigerlar.
- `db/pg/`: PostgreSQL protokoli, tahlil, bog'lash, tarmoq ulanishi, dvigatel, tizim ko'rinishlari va mantiqiy nusxalash.
- `db/valkey/`: Valkey protokoli, saqlash, server, nusxalash, navbatar, Lua, JSON va qidiruv.
- `db/mariadb/`, `db/oracle/`: yo'l xaritasidagi MariaDB va Oracle protokollari va amallari.
- `plugin/`: qurilgan kengaytirish qo'shimchalari va PG C ABI moslagichi.
- `app/`: kirilgan runtime, xizmat demoni, boshqaruv interfeysi va buyruq qatori vositalari.
- `dev/`: sinov o'rninbosarlari va rivojlantirish yordamchi runtime.
- `tests/`: asosiy moslik baholari va uchdan uchqa tekshiruv test holatlari.

## Konteyner yordamida tezkor boshlanish

Mustaqil [AnyDB konteyner deploy ombori](https://github.com/anydb-run/docker)ni klonlang, bitta tugma bosish orqali mahalliy yagona yuz yoki boshqaruv pultini o'z ichiga olgan rivojlantirish muhitini ishga tushiring:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal yagona yuz xizmati (ma'lumotlar doimiy saqlash ./data/anydb ga biriktiriladi)
./up.js

# Yoki bitta tugma bosish orqali mahalliy rivojlantirish muhitini ishga tushirish, bu muhit parolsiz pgAdmin 4, phpMyAdmin va DbGate boshqaruv pultlarini o'z ichiga oladi
./dev.js
```

Xitoy Qit’asidagi tarmoq uchun AtomGit manzili `https://atomgit.com/anydb/docker.git` dan foydalanish mumkin; sozlash variantlari va parametrlar haqida qo‘shimcha ma’lumotni [docker](https://atomgit.com/anydb/docker) sahifasidan ko‘ring.

## Qurish va ishga tushirish

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Sinovlarni ishga tushirish

Omborning ildiz katalogida `./test.sh` ni ishga tushiring: barcha funksiyalar faollashtiriladi, odatiy sinovlar bajariladi va muvaffaqiyatsiz natijalar umumlashtiriladi. Ishlab chiqishda `-p` yordamida paketni, `--test` yordamida sinov guruhini tanlang, shunda aloqasiz sinovlar kompilyatsiya qilinmaydi. Oxirida sinov holati nomining qisqa fragmentini ham qo‘shish mumkin.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey’ning huquqlar, buyruqlar, tarmoq, pipeline va saqlash sinov holatlari mos ravishda `access`, `command`, `network`, `pipeline` va `storage` kataloglarida joylashgan. Yangi sinov holatlarini tegishli katalogga joylang va `main.rs` da modulni ro‘yxatdan o‘tkazing. Mustaqil global alokat qiluvchini talab qiladigan sinovlar alohida kompilyatsiya qilinadi.

Boshqaruv interfeysining alohida ish makoni mavjud; mahalliy huquqlar va foydalanish hajmini o‘qish-yozishni tekshirish uchun `./app/admin/test.sh` ni ishga tushiring. `--all` bayrog‘ini qo‘shish haqiqiy ma’lumotlar omborini, hisoblash guruhini va hisob-kitob jarayonlarini bir vaqtning o‘zida tekshirish imkonini beradi; bunda avval `anydbd` ni qurish kerak.

### Sozlash

Sozlash fayllari [NestedText](https://nestedtext.org/) formatida yoziladi va [serde_nt](https://crates.io/crates/serde_nt) yordamida tahlil qilinadi:

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
```

- `keyspace_prefix`: dvigatellar orasida umumiy kalit fazosining oldidan.
- `node_id`: global mustaqil yuz raqami.
- `auto_create_keyspace`: kalit fazosi mavjud bo'lmasa, avtomatik yaratiladimi.
- `worker_core_cnt`: ishlaydigan yadro soni. Tizim CDC va GC uchun qo‘shimcha bitta infratuzilma yadrosini avtomatik ajratadi.
- `admin_listen`: boshqaruv interfeysi va monitoring ko‘rsatkichlari tinglanadigan manzil.
- `default_org_timeout`: yangi yaratilgan tashkilot uchun standart kechikish shabloni; birlik — millisoniya (`0` cheklov yo‘qligini bildiradi).
- `tls_mode`: uzatish xavfsizligi rejimi; `disabled`, `allow` va `require` qo‘llab-quvvatlanadi. Oxirgi ikkita rejim uchun `tls_cert` va `tls_key` ham birgalikda sozlanishi kerak.
- `pg`、`mariadb`、`oracle`、`valkey`: har bir mexanizm uchun alohida sozlash bo‘limlari; `enabled` tinglashni yoqish/o‘chirishni boshqaradi, `plain_listen` esa shifrlanmagan tinglash manzilini sozlaydi.
- `valkey.inline_value_max_byte`: qiymatni ichiga joylab saqlashning maksimal hajmi; bundan oshsa, qiymat bo‘laklangan yo‘lga o‘tkaziladi.

## Oldindan kompilyatsiya qilingan chiqarishlar va platformalararo yig‘ish

`pg-v*` tegi har safar push qilinganda, ish jarayoni Linux konteynerida Linux, macOS va Windows (MSVC) uchun oltita maqsad bo‘yicha chiqarish paketlarini (`anydb.pg-<os>-<arch>.tar.zst` hamda `SHA256SUMS.txt`) bir vaqtning o‘zida yig‘adi va ularni GitHub Releases'ga joylaydi.

Mahalliy oldindan sinovdan o‘tkazish, yig‘ish, tekshirish va bir bosqichda chiqarish jarayoni:

```bash
# Mahalliy Docker orqali barcha maqsadlar uchun chet platformaga kompilyatsiya qilish va tekshirish (standartda ci/env/local.env konteyner manbasi ishlatiladi)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Bir bosqichli chiqarishni oldindan ko‘rish yoki bajarish (VERSION'ni yangilash, commit qilish, teg qo‘yish va SSH orqali GitHub'ga push qilish)
./dist.js --dry-run
./dist.js
```

Qatlamli muhit o‘zgaruvchilari (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), muntazam konteyner yangilanishlari va ish jarayoni skriptlari haqidagi tushuntirishlar [Platformalararo chiqarish va uzluksiz integratsiya](https://atomgit.com/anydb/anydb/blob/main/ci/README.md) sahifasida keltirilgan.

Samaradorlik va yuklama sinovlari hamda taqqoslash natijalari haqida [bench](https://atomgit.com/anydb/bench) sahifasidan ko‘ring.
