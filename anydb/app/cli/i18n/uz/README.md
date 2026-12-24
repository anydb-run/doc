# anydb_cli

`anydb` — anydb ning yagona komanda qatori kirish nuqtasi: u PostgreSQL v3 uchun toza Rust tilidagi interaktiv mijoz hamda tashkilotlar, maʼlumotlar bazalari, rollar, replikatsiya va toʻlovlarni boshqarishga moʻljallangan kompleks operatsion vositadir. Ikkilik fayl `anydb`, crate esa `anydb_cli` deb nomlangan; u `app/embed` ga bogʻliqlikdan ataylab qochadi, shu tariqa ichkilashtirilgan dvigatelda mustaqil ravishda yigʻilishi mumkin.

Protokol qatlami [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) dagi ramka formati va TLS uzatmasidan hamda [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) dagi ishga tushirish paketi, SCRAM-SHA-256, `RowDescription` va `DataRow` kodlash/ochish mexanizmlaridan bevosita foydalanadi. Kalitlar makoni va salomatlik tekshiruvi buyruqlariga TiKV mijoz ish vaqtini ishga tushirmasdan PD HTTP API v2 orqali murojaat qilinadi.

## Imkoniyatlar

- Bir yadroli `hio` ish muhiti sharoitida ulanishlar, TLS va PD HTTP soʻrovlari oʻsha yadroda qayta ishlanadi, oʻzaklar orasida holat almashilmaydi.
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

Siz shuningdek to'g'ridan-to'g'ri quyidagicha ishga tushirishingiz mumkin:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Umumiy parametrlar

| Parametr | Tavsif |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd manzili, standart `127.0.0.1` |
| `--port <PORT>` | Port, standart `5432` |
| `--user <USER>` | Kirish roli, `role@org` ko'rinishida yozilishi mumkin |
| `--password <PASSWORD>` | Parol; ko'rsatilmagan taqdirda, `PGPASSWORD` dan o'qiladi |
| `--database <DATABASE>` | Maqsadli ma’lumotlar ombori |
| `--org <ORG>` | Sessiya tashkiloti; ustuvorligi `role@org` dagi tashkilotdan yuqori |
| `--keyspace-prefix <PREFIX>` | API v2 kalitlar fazosi prefiksi, standart `anydb` |
| `--pd <PD>` | PD HTTP manzili, standart `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Ochiq matn uzatilishini majburiy qo'llaydi, `sslmode` ni e'tiborsiz qoldiradi |
| `--format <FORMAT>` | `table`, `json`, `csv`; standart `table` |
| `--config <PATH>` | `.nt` konfiguratsiya faylini o'qiydi |

Bevosita ko'rsatilgan `--keyspace-prefix` qiymati `keyspace` ishga tushirish parametri sifatida anydbd ga uzatiladi, shu bilan birga `keyspace` / `doctor` qo'shimcha buyruqlari orqali PD API v2 ga kirish uchun ishlatiladi.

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
pd: 127.0.0.1:2379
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

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` standart holatda faqat yuklash amallarini bajaradi; keyspace mavjud bo'lmasa, `POST /pd/api/v2/keyspaces` so'rovini yuborish uchun `--auto-create` ni qo'shish mumkin. Holat `ENABLED` bo'lmasa, `state` nolga teng bo'lmagan chiqish kodini qaytaradi.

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

Ketma-ket PD versiyasi, API v2 kalitlar makoni holati, Regionlar soni, Store ro'yxati (agar PD `slow_score` ni taqdim etsa, u ham tekshiriladi) hamda PostgreSQL porti orqali shifrlanmagan ulanish va `SSLRequest` javobi tekshiriladi. PD, TiKV (Regionlar soni yoki Store holati) yoki PostgreSQL tekshiruvi muvaffaqiyatsiz bo'lsa, kalitlar makoni mavjud bo'lmasa/o'chirilgan bo'lsa, Store oflayn/tombstone bo'lsa yoki `slow_score` 1 dan oshsa, dastur nolga teng bo'lmagan chiqish kodi qaytaradi; biroq to'liq diagnostika chiqishi baribir yaratiladi.

## TLS ga oid tushuntirishlar

- `disable`: faqat shifrlanmagan `StartupMessage` yuboriladi.
- `allow`: avval shifrlanmagan `StartupMessage` yuboriladi; agar server uni rad etsa (masalan, `28000` javob qaytarsa), ulanish qayta o'rnatilib, `SSLRequest` orqali TLS ga o'tkaziladi. Bu libpq xatti-harakatiga mos keladi.
- `prefer`: avval `SSLRequest` yuboriladi; agar server qabul qilsa TLS ga o'tiladi, rad etsa yoki qo'l siqish muvaffaqiyatsiz bo'lsa, shifrlanmagan ulanishga qaytiladi.
- `require`: TLS ga o'tish majburiy, biroq sertifikatlar tekshirilmaydi (libpq semantikasiga mos).
- `verify-ca`: sertifikatlar zanjiri tekshiriladi, ammo mezbon nomi tekshirilmaydi; `verify-full`: sertifikatlar zanjiri va mezbon nomi ikkalasi ham tekshiriladi. Avval ildiz sertifikatlar `SSL_CERT_FILE` dan o'qiladi; topilmasa, odatiy tizim sertifikatlar to'plamlari (Debian, RHEL, Alpine va boshqa yo'llar) ketma-ket sinovdan o'tkaziladi, oxirida `SSL_CERT_DIR` katalogiga o'tiladi.

## Ma'lum cheklovlar

- `repl slot-status` chiqishi `pg_replication_slots` dagi asl LSN ni ko'rsatadi; `pgoutput` va TiKV `ResolvedTs` orasidagi ucdan-ucga kechikishni aniqlash uchun TiKV/CDC ish vaqtiga bevosita ulanish talab etiladi, ammo ushbu CLI bunday ulanishni o'rnatmaydi.
- `doctor` PD, kalitlar makoni, Regionlar umumiy soni, Storelarning sog'liqligi (PD taqdim etgan `slow_score` ni qo'shib) va PG portining erishuvchanligi haqida ma'lumot beradi; jadval darajasidagi Regionlar taqsimoti va issiq nuqtalarni aniqlash uchun qo'shimcha PD statistika interfeyslari talab etiladi.

## Sinovlar

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Sinov qamrovi:

- `clap_args` tahlili, `serde_nt` konfiguratsiya ustunliklari, `--sslmode` / `--no-tls` hamda `role@org` maqsad formati.
- SQL generatsiyasi, vaqt davomiyatini tahlil qilish, JSON/CSV formatlash va hash bloklarga bo'lish mantiqi.
- `pg/net` tinglovchisi asosida yaratilgan yengil PG Wire simulyatsion javob beruvchi: shifrlanmagan ulanish va SCRAM-SHA-256 autentifikatsiyasini, `shell -c`, `billing current`, `org create` DDL larini vositachisiz uzatishni tekshirish hamda `42501` ni vositachisiz uzatishni qo'llab-quvvatlaydi.
- `sslmode=allow` rejimida shifrlanmagan ulanish `28000` xatosi sababli rad etilgach, ulanish qayta o'rnatilib TLS ga o'tkaziladi; `hash_page` xatosi yuz bergan taqdirda ham ulanishdan qayta foydalanish mumkin.
- PD va PG nuqtalari simulyatsiya qilinadi; Store oflayn yoki ortiqcha yuklangan bo'lsa, Regionlar soni ma'lumotlari yetishmasa yoki talab etilgan TLS rad etilsa, `doctor` ning nolga teng bo'lmagan chiqish kodi qaytarishini tekshirish uchun.
