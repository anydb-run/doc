# anydb_cli

`anydb` — anydb uchun yagona komanda satiri kirish nuqtasi: u PostgreSQL v3 uchun sof Rust interaktiv mijoz bo‘lib, shu bilan birga tashkilotlar, ma’lumotlar omborlari, rollar, replikatsiya va to‘lovlarni boshqarishga mo‘ljallangan operatsion vosita hamdir. Ikkilik fayl `anydb`, crate esa `anydb_cli` deb nomlangan; u `app/embed` ga bog‘liqlikdan ataylab voz kechgan, shu bois uning bilan bir vaqtda qurish mumkin.

Protokol qatlami [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) dagi ramka formati va TLS uzatmasidan, shuningdek [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) dagi ishga tushirish paketi, SCRAM-SHA-256, `RowDescription` hamda `DataRow` kodlash/koddan chiqarish mexanizmlaridan bevosita foydalanadi.

## Imkoniyatlar

- Bir yadroli `hio` ish muhiti sharoitida ulanish va TLS qo‘l siqish jarayonlari ayni yadroda bajariladi, o‘rinlar o‘rtasida holat almashilmaydi.
- `clap_args` komanda qatorini tahlil qilishga masʼul boʻlib, `--version` / `--help` ni avtomatik ravishda taqdim etadi; har bir qismiy buyruqda mustaqil yordam sahifasi mavjud.
- `serde_nt` NestedText sozlamalarini o'qish uchun ishlatiladi; ustuvorlik doimiy: komanda qatori > atrof-muhit o'zgaruvchilari > `.nt` fayl > standart qiymat.
- Autentifikatsiya ochiq matn, MD5 va SCRAM-SHA-256 (RFC 5802 / 7677) usullarini qo'llab-quvvatlaydi.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` va `--no-tls` ma'lumot uzatilish xavfsizligini boshqarish uchun ishlatiladi; ular orasida `--no-tls` eng yuqori ustuvorlikka ega.
- Natijalar yagona tarzda moslashtirilgan jadval, CSV yoki JSON formatida chiqariladi; JSON da butun sonlar, suzuvchi nuqtali sonlar va mantiqiy qiymatlar o'z asl turida saqlanadi, qolgan barcha qiymatlar esa satr ko'rinishida chiqariladi.
- Server `42501` kodini qaytarganda, jarayon nolga teng bo'lmagan chiqish kodi bilan tugaydi va bajarilishi mumkin bo'lgan HINT ko'rsatmasi chiqariladi.

## Yig‘ish va ishga tushirish

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Shuningdek, bevosita ishga tushirish mumkin:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Umumiy parametrlar

- `--host <HOST>`: PostgreSQL / anydbd manzili, standart qiymat — `127.0.0.1`
- `--port <PORT>`: port, standart qiymat — `5432`
- `--user <USER>`: kirish roli; `role@org` ko‘rinishida yozilishi mumkin
- `--password <PASSWORD>`: parol; ko‘rsatilmagan taqdirda `PGPASSWORD` o‘zgaruvchisidan o‘qiladi
- `--database <DATABASE>`: maqsadli ma’lumotlar ombori
- `--org <ORG>`: sessiya tashkiloti; u `role@org` tarkibidagi tashkilotdan ustunlikka ega
- `--keyspace-prefix <PREFIX>`: barcha mexanizmlar uchun umumiy kalitlar makoni prefiksi, standart qiymat — `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: shifrsiz uzatmani majburiy qo‘llash, `sslmode` ni e’tiborsiz qoldirish
- `--format <FORMAT>`: `table`, `json`, `csv`; standart qiymat — `table`
- `--config <PATH>`: `.nt` konfiguratsiya faylini o‘qish

Bevosita ko‘rsatilgan `--keyspace-prefix` qiymati anydbd ga `keyspace` ishga tushirish parametri sifatida uzatiladi.

Kirish yo'nalishi `pg/server` bilan mos keladi:

1. `--org` `org` ishga tushirish parametri va `options=-c org=...` orqali uzatiladi.
2. `--user role@org` murakkab rol nomini talqin qilish uchun bevosita serverga uzatadi.
3. TLS SNI uchun `--host` ishlatiladi; sertifikat `<org>.domain` kelishuvini qamrab olgan taqdirda, server tashkilotni eng chap yorliqdan aniqlaydi.

## Konfiguratsiya fayllari

NestedText konfiguratsiya misoli:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` faqat `org create` / `org set-timeout` da timeout parametri bevosita ko'rsatilmaganda, `statement_timeout` uchun zaxira qiymati sifatida ishlatiladi. CLI global qat'iy yuqori chegara qo'ymaydi; amalda kuchga kiradigan cheklova tashkilot, ma'lumotlar bazasi, rol va sessiya darajalaridagi nolga teng bo'lmagan eng kichik qiymatdir.

## Subkomandalar

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` takroran ishlatilishi mumkin. Interaktiv rejimda operatorlar `;` bilan tugaydi, `\q`, `quit` yoki `exit` sessiyani yakunlaydi. `RowDescription` va `DataRow` protokol qatlamida bevosita talqin qilinadi; jadval rejimi ustun kengliklarini hisoblash uchun qatorlarni to'playdi; CSV / JSON formatlari ham qo'llab-quvvatlanadi.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` joriy sessiyada `SET anydb.org` ni bajaradi, ammo bu sozlamalar jarayon tugagach saqlanib qolmaydi; keyingi buyruqlarda `--org acme` ni bevosita ko'rsatish kerak.

Timeout parametrlari `ms`, `s`, `m`, `h` va `d` qo'shimchalarini qo'llab-quvvatlaydi va `CREATE ORG ... WITH (...)` yoki `ALTER ORG ... SET (...)` ni hosil qiladi.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` joriy tashkilot yuqori chegarasidan oshganda yoki tashkilot ichki chegarasi `0` ga o'rnatilganda, server `42501` kodini qaytaradi; CLI ushbu xatoni o'zgarishsiz ko'rsatadi va qiymatni kamaytirish yoki `OrgAdmin` bilan bog'lanishni tavsiya qiladi. `RESET` quyi qatlamlarni tashkilot chegarasini qayta meros qilishga olib keladi.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rollar `SYS_META_ROLE` da (jismoniy jadval 14) saqlanadi va tashkilotlar bo'yicha ajratilgan; nomlari bir xil bo'lgan rollar boshqa tashkilotlarda ko'rinmaydi. `--conn-limit` va timeout chegaralari ham tashkilot yuqori chegaralariga bo'ysunadi.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` (ya'ni `WHERE (pk...) > (last_pk...)`) orqali kalitlar to'plami sahifalashtirishini bajaradi va O(1) xotira bilan qatorma-qator oqimli 256 bitlik deterministik XOF xeshini (`ihash`) hisoblaydi. Har bir blokda qatorlar soni va xesh qiymati taqqoslanadi; farq ilk bor aniqlinganda, tekshirilgan qatorlar soni chiqariladi va nolga teng bo'lmagan chiqish kodi qaytariladi. `--sslmode` / `--no-tls` ikkala tomonda ham qo'llanadi.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` va `pg_billing_usage_daily` uchun faqat o'qish so'rovlari. Global format `table` bo'lganda, `export` avtomatik ravishda CSV ga qaytadi; `--format json` orqali JSON formatida eksport qilish mumkin.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sozlangan kalitlar makoni prefiksi va tanlangan mexanizm (`--engine`) haqida ma’lumot beradi; `pg` yoqilgan taqdirda PostgreSQL portidagi shifrsiz ulanish hamda `SSLRequest` javobini tekshiradi. Agar `--engine` noyog‘ri qiymatga ega bo‘lsa, PostgreSQL ni aniqlash muvaffaqiyatsiz yoki vaqt cheklovidan oshsa yoki talab qilingan TLS rad etilsa, nolga teng bo‘lmagan chiqish kodi qaytariladi; to‘liq diagnostika chiqishi baribir hosil qilinadi.

## TLS ga oid tushuntirishlar

- `disable`: faqat shifrlanmagan `StartupMessage` yuboriladi.
- `allow`: avval shifrlanmagan `StartupMessage` yuboriladi; agar server uni rad etsa (masalan, `28000` javob qaytarsa), ulanish qayta o'rnatilib, `SSLRequest` orqali TLS ga o'tkaziladi. Bu libpq xatti-harakatiga mos keladi.
- `prefer`: avval `SSLRequest` yuboriladi; agar server qabul qilsa TLS ga o'tiladi, rad etsa yoki qo'l siqish muvaffaqiyatsiz bo'lsa, shifrlanmagan ulanishga qaytiladi.
- `require`: TLS ga o'tish majburiy, biroq sertifikatlar tekshirilmaydi (libpq semantikasiga mos).
- `verify-ca`: sertifikatlar zanjiri tekshiriladi, ammo mezbon nomi tekshirilmaydi; `verify-full`: sertifikatlar zanjiri va mezbon nomi ikkalasi ham tekshiriladi. Avval ildiz sertifikatlar `SSL_CERT_FILE` dan o'qiladi; topilmasa, odatiy tizim sertifikatlar to'plamlari (Debian, RHEL, Alpine va boshqa yo'llar) ketma-ket sinovdan o'tkaziladi, oxirida `SSL_CERT_DIR` katalogiga o'tiladi.

## Ma'lum cheklovlar

- `repl slot-status` `pg_replication_slots` dagi asl LSN ni chiqaradi; `pgoutput` va replikatsiya suv sathining ucdan-uchga kechikishini aniqlash uchun serverning replikatsiya ish holatini bevosita so‘rash kerak.
- `doctor` tugunlarning erishuvchanligi, TLS muzokarasi va mexanizm yoqish-o‘chirish sozlamalarini tekshiradi, biroq jadval darajas

## Sinovlar

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Sinov qamrovi:

- `clap_args` tahlili, `serde_nt` konfiguratsiya ustunliklari, `--sslmode` / `--no-tls` hamda `role@org` maqsad formati.
- SQL generatsiyasi, vaqt davomiyatini tahlil qilish, JSON/CSV formatlash va hash bloklarga bo'lish mantiqi.
- `pg/net` tinglovchisi asosida yaratilgan yengil PG Wire simulyatsion javob beruvchi: shifrlanmagan ulanish va SCRAM-SHA-256 autentifikatsiyasini, `shell -c`, `billing current`, `org create` DDL larini vositachisiz uzatishni tekshirish hamda `42501` ni vositachisiz uzatishni qo'llab-quvvatlaydi.
- `sslmode=allow` rejimida shifrlanmagan ulanish `28000` xatosi sababli rad etilgach, ulanish qayta o'rnatilib TLS ga o'tkaziladi; `hash_page` xatosi yuz bergan taqdirda ham ulanishdan qayta foydalanish mumkin.
- PostgreSQL TCP va `SSLRequest` uchlari simulyatsiyasini bajarib, portga kirib bo‘lmasa yoki talab qilinadigan TLS rad etilsa, `doctor` nolga teng bo‘lmagan chiqish kodi qaytaradimi-yo‘qmi, tekshirish.
