# AnyDB

AnyDB — to'liq Rust tilida yozilgan, taqsimotlangan, ko'p protsolluq ma'lumotlar bazasi. [TiKV](https://github.com/tikv/tikv) kalit-qiymat saqlagichiga va yadro bo'yicha bloksiz jadvalga olish mexanizmi asosida qurilgan. Hozirda asosiy yo'nalish sifatida PostgreSQL (PG) va Valkey (Redis) protsollarini taklif etadi, bir vaqtda umumiy tashkiliy, katalog, tranzaksiya, indeks va axlof to'playdigan tizim asosini uzluksiz mustahkamlaydi. MariaDB (MySQL) va Oracle (IvorySQL) o'z implementatsiyalarini va testlarini saqlab qolgan bo'lsa-da, standart sozlamalarda o'chirilgan holda yo'l xaritasiga ko'chirilgan.

Ko'plab protsollarni yagona taqsimotlangan saqlash, ko'p ijarachilik va hisob-kitob asosiga birlashtirib, turli dvijiklar uchun alohida klasterlarni ta'minlab turish ehtiyojini bartara etadi. Shuningdek, o'n millionlar miqyosigacha silliq gorizontal kengaytirishni qo'llab-quvvatlaydi va millionlab faol bo'lmagan aloqalarni o'zida saqlay oladi.

Mustaqil asosiy ma'lumotlar bazasi sifatida ishlatilishidan tashqari, AnyDB mavjud PostgreSQL (PG) yoki Valkey (Redis) asosiy ma'lumotlar bazasining replikasi sifatida bevosita ulanishi mumkin — joydan tashqari zaxiralash, faqat o'qish analitikasini yengillash va qo'shimcha migratsiya maqsadida. MariaDB va Oracle uchun ham xuddi shunday imkoniyatlar hali yo'l xaritasida qoldirilgan.

## Protollarni qo'llab-quvvatlash

PostgreSQL va Valkey serverda standart sozlamalarda yoqilgan bo'lib, ularni Cargo xususiyat belgilari orqali tanlab chiqish mumkin. MariaDB va Oracle standart xususiyatlar to'plamiga kirilmaydi va ularni yoqish uchun aniq tanlov talab etiladi. Har bir protokol alohida portda guzarda turingan bo'lib, sozlanadigan prefiks yordamida o'z Kalit fazosini ajratib olish orqali yagona TiKV klasterida bir nechta AnyDB namunalari bir-biriga xalaqit bermasdan joylashish imkonini beradi.

| Protokol | Standart port | Xususiyat belgisi | Standart holat | Moslik va replikatsiya doirasi |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Yoqilgan | PostgreSQL 19 protoli va `pgoutput` orqali ikki tomonlama mantiqiy replikatsiya |
| Valkey(Redis) | `6379` | `valkey` | Yoqilgan | Valkey 9.2 protoli (standart holatda RESP2, `HELLO 3` orqali RESP3 ga o'tish), Lua 5.1/Function (standart holatda RESP2, `setresp(3)` orqali RESP3 yoqilgan) hamda `PSYNC2`/AOF replikatsiyasi |
| MariaDB(MySQL) | `3306` | `mariadb` | O'chiq, yo'l xaritasi | MariaDB 11.8 protoli va ikki tomonlama Binlog replikatsiyasi |
| Oracle(IvorySQL) | `1521` | `oracle` | O'chiq, yo'l xaritasi | [IvorySQL](https://github.com/IvorySQL/IvorySQL) asosidagi semantika, TNS protoli va mantiqiy o'zgarish oqimlari |

Ochilgan manbali ilovalar va boshqaruv vositalari bilan asosiy ish oqimlari mosligini qamrab olishuvchi uch-to'liq regressiya testlari [compat](https://atomgit.com/anydb/compat)da mavjud.

## Replikalar va joydan tashqari zaxira

Har bir protokolding asl replikatsiya oqimini qabul qilish orqali AnyDB mavjud asosiy maʼnumotlar bazalarini yoki ilovalar kodini oʻzgartirmasdan replika sifatida maʼnumotlarni sinxronlashtiradi:

- Masofaviy ofatdan tiklash zaxira nusxalari: maʼnumotlar markazlari boʻylab yuqori oqimdagi asosiy bazadan oʻzgarishlar obunachiligini amalga oshirish va ularni markaziy ravishda shu xil TiKV klasterida saqlash.
- Faqat oʻqish va hisobot yukini pasaytirish: faqat oʻqish maʼnumot soʻrovlarini, statistik eksportlarni va zaxira nusxa tashishlarni ishlab chiqish orqali manba asosiy bazaga tushayotgan yukni kamaytirish.
- Ikkilamli aylanmani oldini olish va bosqichma-bosqich oʻtish: replikatsiya aylanmalarini oldini olish uchun tranzaksiya kelib chiqish identifikatorlaridan foydalanish, migratsiya davrida ikki tomonlama yozish taqqoslashlarini va oʻtish mashqlarini qoʻllab-quvvatlash.

## Koʻp ijarachilik va boshqaruv

- Tashkilot va maʼnumotlar bazasi ajratish: `u64` tashkilot identifikatorlari va `u64` maʼnumotlar bazasi identifikatorlarini qoʻllab-quvvatlaydi. Faol emas tashkilot faqat taxminan 1 KB metamaʼnumotni sarflaydi va unga maxsus potoklar yoki boʻsh Regionlar ajratilmaydi.
- Ulanshuv jadvali va dehidratsiya: [hio](https://crates.io/crates/hio) yordamida yadro boʻyicha pishiq va qulfsiz tarmoq hodisalar sikllarini amalga oshiradi. Faol emas ulanshuv holati dehidratsiya qilib parkga yuboriladi, bu orqali xotira pogʻodasi nazorat ostida ushlab turiladi.
- Toʻrt bosqichli vaqt chegarasi boshqaruvi: tashkilot, maʼnumotlar bazasi, foydalanuvchi va sessiya darajalaridagi eng kichik noldan farqli qiymat vaqt chegarasi sifatida ishlatiladi, sekin soʻrovlar va uzun tranzaksiyalar uchun birlik cheklovlar taʼminlaydi.
- Ishlatish oʻlchashi va xarajat taqsimoti: tashkilot, maʼnumotlar bazasi va foydalanuvchi boʻyicha oʻqish-yozish, hisoblash hamda saqlash ishlatish darajalari boʻyicha real vaqt statistikasi taqdim etadi, bu esa koʻp tashkilotli toʻlovlash tizimini qurishni osonlashtiradi.

## Katta miqyoshli konteynerlar va xitoycha soʻz ajratish

- Yuzlab millionlab konteynerlar uchun saqlash: Valkey (Redis)dagi Hash, Set, ZSet, List, Stream va Bitmap konteynerlari versiyalangan yorliq kalitlarga boʻlinib TiKVda saqlanadi. Katta konteynerlar versiya almashinuvi bilan asinxron fon tozalashining birlashtirilishi orqali oʻchiriladi, bloklanuvchi navbatlar uchun uygʻotishlar esa oʻzgarish oqimi va yadrolararo xabarnomalar tomonidan boshqariladi.
- Xitoycha soʻz ajratish va toʻliq matn qidiruv: SQL toʻliq matn qidiruvi va Valkey Search ikkalasi ham teskari indekslar yaratish uchun xitoycha soʻz ajratishda [mcut](https://crates.io/crates/mcut), soʻz shakllarini normallashtirishda esa [lexf](https://crates.io/crates/lexf) dan foydalanadi.

## Yoʻl xaritasi: MariaDB va Oracle

Foydalanuvchiga ko‘rinadigan yetkazib berish doirasi shu bosqichda PostgreSQL, Valkey va umumiy asosdan iborat. MariaDB va Oracle protokollari, dialektlari, tizim ko‘rinishlari, replikatsiya hamda muvofiqlik to‘plamlari repozitoriy va regressiya nazoratida qoladi, biroq ular standart taqsimot tarkibiga kirmaydi:

- `app/srv` va `app/embed` modullarining standart Cargo xususiyatlari faqat `pg`, `valkey`, `builtin_all` va `pg_abi` ni o‘z ichiga oladi; MariaDB yoki Oracle’ni yig‘ish uchun aniq `mariadb` yoki `oracle` xususiyati talab etiladi.
- Konteyner va mahalliy ishlab chiqish konfiguratsiyalarida `mariadb.enabled` va `oracle.enabled` standart holatda `false` ga sozlangan; maxsus integratsiya konfiguratsiyalari ularni qayta yoqishi mumkin.
- Ularning topshiriq kartalari `issue/next/` ostida joylashgan bo‘lib, muvofiqlik to‘plami, boshqaruv, replikatsiya, ekotizim ilovalari va unumdorlik bo‘yicha guruhlangan. Hozirgi asosiy tarmoq ular uchun parallel yo‘nalishlarni yo‘lga qo‘ymaydi.
- `./test.sh` va `./sh/clippy.sh` hali ham `--all-features` dan foydalanadi, shu sababli ikkala mexanizm uchun mavjud testlar hozirgi qabul qilish nishoni emas, balki regressiyasiz nazorat nuqtasi bo‘lib qolmoqda.

Ularni qayta yoqish uchun PostgreSQL, Valkey va umumiy asosning P0/P1 orqaga qolgan ishlarini tugatish, kamida bitta takrorlanadigan real ilova qabul yo‘lini ta’minlash va ularning umumiy ijrochi yoki protokol yo‘llarini qayta egallab olmasligini tasdiqlash talab etiladi.

## Modul tuzilishi

| Katalog | Vazifalari |
| --- | --- |
| `core/` | Protokoldan mustaqil turlar, arifmetik kodlash, tupel serializatsiyasi va vektorlangan ifodalarni baholash |
| `codec/` | Ikkilik kodlash va kod yaratish vositalari |
| `kv/` | TiKV gRPC transport qatlami, oqimni boshqarish, Keyspace idorachilari va tranzaksiya muvofiqlashtirish |
| `engine/` | Katalog metama'lumotlari, AutoID, indekslar, tranzaksiyaviy saqlash, onlayn DDL, bo'limlash va to'liq matnli qidiruv |
| `pg/` | PostgreSQL tarmoq protokoli, tarmoqqa kirish, SPI, mantiqiy replikatsiya va server |
| `sql/` | SQL tahlili, optimallashtiruvchi, ijro rejasini yaratish, tizim ko'rishlari, protsedurali tillar va triggerlar |
| `plugin/` | Ichki kengaytma plaginlari va PG C ABI muvofiqlik adapterlari |
| `app/` | Ichiga joylashtirilgan ish muhiti, xizmat demoni va komanda qatori vositalari |
| `tests/` | Asosiy muvofiqlik baholashlari va boshidan oxirigacha tekshiruv test holatlari |

## Konteynerlar orqali tezkor boshlanish

Demo klaster yoki ichki konsolli mahalliy ishlab chiqish muhitini bir bosishda ishga tushirish uchun mustaqil [AnyDB konteynerini joylashtirish repozitoriyasini](https://github.com/anydb-run/docker) klonlang:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal asosiy klaster (ma'lumotlarni doimiy saqlash ./data/pd va ./data/tikv yo'nalishlariga ulangan)
./up.js

# Yoki parolsiz pgAdmin 4 va phpMyAdmin konsoli bilan lokal rivojlantirish muhitini bir bosish orqali ishga tushiring
./dev.js
```

Xitoy qit'asi tarmog'ida AtomGit URL manzilidan `https://atomgit.com/anydb/docker.git` foydalanishingiz mumkin; sozlamalar variantlari va parametrlar haqida batafsil ma'lumot uchun [docker](https://atomgit.com/anydb/docker) sahifasiga qarang.

## Yig'ish va ishga tushirish

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfiguratsiya fayllari [NestedText](https://nestedtext.org/) formatidan foydalanadi va ular [serde_nt](https://crates.io/crates/serde_nt) orqali tahlil qilinadi:

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 Keyspace nomi.
- `auto_create_keyspace`: agar mavjud bo'lmasa, Keyspace'ni PD orqali avtomatik yaratish yoki yaratmaslik.
- `worker_core_cnt`: ishchi yadrolar soni. CDC va GC uchun bitta qo'shimcha infratuzelma yadrosi avtomatik ajratiladi.
- `plain_listen`: shifrlanmagan xizmatlar uchun quloqlash manzili.
- `admin_listen`: ma'muriy interfeys va monitoring metrikalari uchun quloqlash manzili.
- `default_org_timeout`: yangi yaratilgan tashkilotlar uchun standart timeout shabloni, millisekundlarda (`0` cheksizlikni anglatadi).
- `tls_mode`: tashilish xavfsizligi rejimi; `disabled`, `allow` va `require` rejimlarni qo'llab-quvvatlaydi.
- `tikv.pd_endpoint_li`: PD tugunlari manzillarining vergul bilan ajratilgan ro'yxati.

Ishlash stress-testlari va taqqoslash natijalari uchun [bench](https://atomgit.com/anydb/bench) sahifasiga qarang.
