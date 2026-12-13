# AnyDB

AnyDB — to'liq Rust asosida yozilgan taqsimlangan ko'p protokollu ma'lumotlar bazasi bo'lib, [TiKV](https://github.com/tikv/tikv) kalit-qimat saqlash tizimi va har bir yadro uchun qulfisiz jadvalashga asoslangan. U PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) va Valkey(Redis) — to'rt xil protokollarga asl holatida mos keladi.

U bir nechta protokolni yagona taqsimlangan saqlash, ko'p ijarachilik va hisob-kitob asosiga birlashtiradi, shu orqali turli dvigatel uchun alohida klasterlarni yuritish ehtiyolini yo'qotadi; bir vaqtning o'zida o'ndan millionlab miqyosgacha silliq gorizontal kengaytirish va millionlab bo'sh ulanishlarni boshqarishni qo'llab-quvvatlaydi.

Mustaqil asosiy baza sifatida ishlashdan tashqari, AnyDB mavjud PostgreSQL(PG), MariaDB(MySQL), Oracle yoki Valkey(Redis) asosiy bazalariga bevosita quyi baza sifatida ulanishi mumkin; bundan masofaviy zaxiralash, faqat o'qish tahlili yukini taqsimlash va bosqichma-bosqich ko'chirish uchun foydalaniladi.

## Protokollarni qo'llab-quvvatlash

Serverda standart ravishda barcha protokollar yoqilgan; ularni Cargo xususiyatlari orqali ehtiyojga ko'ra qisqartirish mumkin. Har bir protokol mustaqil portda tinglanadi va sozlanadigan prefiks asosida o'z Keyspace'ini ajratadi. Shu sababli bitta TiKV klasteri bir-biriga xalaqit bermaydigan bir nechta AnyDB instansini yuritishi mumkin.

| Protokol | Standart port | Xususiyat kaliti | Moslik va ko'chirish doirasi |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 protokoli va `pgoutput` orqali ikki tomonlama mantiqiy ko'chirish |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 protokoli va Binlog orqali ikki tomonlama ko'chirish |
| Oracle(IvorySQL) | `1521` | `oracle` | [IvorySQL](https://github.com/IvorySQL/IvorySQL) semantikasi, TNS protokoli va mantiqiy o'zgarishlar oqimiga asoslanadi |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 protokoli (standartda RESP2, `HELLO 3` orqali RESP3 ga ko‘tarilishni qo‘llab-quvvatlaydi), Lua 5.1/Function (standartda RESP2, `setresp(3)` orqali RESP3 ni yoqishni qo‘llab-quvvatlaydi) hamda `PSYNC2`/AOF replikatsiyasi |

Asosiy jarayon mosligi bo‘yicha ochiq manbali ilovalar va boshqaruv vositalari uchun tugundan tugunga regressiv sinovlar [compat](https://atomgit.com/anydb/compat) da joylashgan.

## Qo‘shimcha nusxalar va masofaviy zaxiralash

Har bir protokoling asl replikatsiya oqimidan foydalanish orqali, AnyDB mavjud biznes asosiy maʼlumotlar bazasi va ilova kodini o‘zgartirmasdan qo‘shimcha nusxa sifatida maʼlumotlarni sinxronlashtira oladi:

- Masofaviy favqulodda holatdan tiklanish zaxirasi: turli ma
- Faqt o'qish va hisobotlarni ajratish: biznes faqat o'qish so'rovlarini, statistik eksport va zaxira nusxalarini olishni qabul qilib, manba asosiy baza bosimini kamaytiradi.
- Ikki tomonlama qayta aylanishdan himoya va bosqichma-bosqich almashtirish: tranzaksiya manbai identifikatori orqali qayta aylanish nusxalashtirishdan saqlanadi, migratsiya davrida ikki tomonlama yozish taqqoslash va almashtirish mashqlarini qo'llab-quvvatlaydi.

## Ko'p tenantli arxitektura va boshqaruv

- Tenant va ma'lumotlar bazasini ajratish: `u64` darajali tenant va `u64` darajali ma'lumotlar bazasi identifikatorlarini qo'llab-quvvatlaydi; bo'sh tenant faqat taxminan 1 KB metama'lumot band qiladi, mustaqil thread yoki bo'sh Region ajratilmaydi.
- Ulanishlarni rejalashtirish va suvsizlantirish: [hio](https://crates.io/crates/hio) asosida har bir yadroga bog'lash va qulfisiz tarmoq hodisalar siklini amalga oshiradi; bo'sh ulanish holatlari suvsizlantirib joylashishi orqali xotira past chegarasini nazorat qilish mumkin.
- To'rt darajali muddat tugashini boshqarish: tenant, ma'lumotlar bazasi, foydalanuvchi va sessiya qatlamlaridan eng kichik noldan farqli qiymat muddat tugashi yuqori chegarasi sifatida olinadi, sekin so'rovlarni va uzoq tranzaksiyalarni yagona cheklov bilan tartibga soladi.
- Foydalanish hisob-kitobi: tenant, ma'lumotlar bazasi va foydalanuvchi bo'yicha o'qish-yozish, hisoblash va saqlash hajmlari real vaqtda statistika qilinadi, bu ko'p tenantli to'lov tizimini yoqishni osonlashtiradi.

## Katta hajmdagi konteynerlar va xitoy tilini so'zlarga ajratish

- Yuz millionlab konteynerlarni saqlash: Valkey(Redis) ostidagi Hash, Set, ZSet, List, Stream, Bitmap versiyalangan subkalitlar bo'yicha bo'linib TiKV'da saqlanadi; katta konteynerlarni o'chirish versiyani almashtirish va fon asinxron tozalash orqali amalga oshiriladi; bloklash navbati o'zgarish oqimi va yadroaro bildirishnomalar orqali uyg'otiladi.
- Xitoy tilini so'zlarga ajratish va to'liq matnli qidiruv: SQL to'liq matnli qidiruvi va Valkey qidiruvi teskari indeksni yaratish uchun [mcut](https://crates.io/crates/mcut) xitoy tilini so'zlarga ajratish va [lexf](https://crates.io/crates/lexf) so'z shakllarini birlashtirishdan birga foydalanadi.

## Modul tuzilishi

| Katalog | Vazifa |
| --- | --- |
| `core/` | Protokoldan qat'iy turlar, arifmetik kodlash, demetlarni serializatsiya qilish va vektorlangan ifodalarni hisoblash |
| `codec/` | Ikkilik kodlash va kod generatsiya vositalari |
| `kv/` | TiKV gRPC uzatish qatlami, oqimni nazorat qilish, Keyspace tutqichlari va tranzaksiya muvofiqlashtirish |
| `engine/` | Katalog metama'lumotlari, AutoID, indekslar, tranzaksiya saqlash, onlayn DDL, bo'limlash va to'liq matnli qidiruv |
| `pg/` | PostgreSQL simli protokol, tarmoqga kirish, SPI, mantiqiy nusxalash va server qismi |
| `sql/` | SQL tahlil, optimallashtirgich, ijro rejasi yaratish, tizim ko'rinishlari, protsedura tili va triggerlar |
| `plugin/` | Ichki kengaytirish plaginlari va PG C ABI moslashuvi |
| `app/` | Ichiga o'rnatilgan runtime, xizmat demonlari va komand qatori vositalari |
| `tests/` | Asosiy moslik baholash va uchdan-uchga tekshirish test holatlari |

## Konteynerni tez ishga tushirish

Mustaqil [AnyDB konteynerini joylashtirish ombori](https://github.com/anydb-run/docker) ni klonlash orqali namoyish klasteri yoki ichki konsolli mahalliy ishlab chiqish muhitini bir bosishda sinab koʻrishingiz mumkin:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal namoyish klasteri (maʼlumotlar doimiy manzilga ./data/pd va ./data/tikv kataloglariga ulanadi)
mkdir -p data/pd data/tikv && docker compose up -d

# Yoki parolsiz pgAdmin konsoli bilan mahalliy bir bosishli ishlab chiqish muhitini ishga tushiring
cd dev && ./up.js
```

Ichki tarmoqda AtomGit manzili `https://atomgit.com/anydb/docker.git` dan foydalanish mumkin; qoʻshimcha sozlamalar va parametrlar tushuntirishlari uchun [docker](https://atomgit.com/anydb/docker) ga qarang.

## Qurish va ishga tushirish

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfiguratsiya fayllari [NestedText](https://nestedtext.org/) formatidan foydalanadi ([serde_nt](https://crates.io/crates/serde_nt) orqali tahlil qilinadi):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 Keyspace nomi.
- `auto_create_keyspace`: Keyspace mavjud bo'lmasa, PD orqali avtomatik yaratilishini ko'rsatadi.
- `worker_core_cnt`: ishchi yadro soni; qo'shimcha ravishda CDC va GC uchun 1 ta infratuzilma yadrosi avtomatik ajratiladi.
- `plain_listen`: shifrsiz xizmat tinglash manzili.
- `admin_listen`: boshqaruv va monitoring ko'rsatkichlari tinglash manzili.
- `default_tenant_timeout`: yangi tenantlar uchun standart muddat tugashi shabloni (millisaniya; `0` cheklov yo'qligini bildiradi).
- `tls_mode`: uzatish xavfsizlik rejimi; `disabled`, `allow`, `require` qiymatlarini qo'llab-quvvatlaydi.
- `tikv.pd_endpoint_li`: vergul bilan ajratilgan PD tugun manzillari ro'yxati.

Ishlab chiqarish stress-testi va taqqoslash natijalari [bench](https://atomgit.com/anydb/bench) da keltirilgan.
