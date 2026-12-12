# anydb_cli

`anydb` — anydb uchun yagona komanda satiri kirish nuqtasi: sof Rust asosidagi PostgreSQL v3 interaktiv mijoz bo‘lib, shu bilan birga tenantlar, bazalar, rollar, replikatsiya va to‘lovlarni boshqarish uchun bir joyda yig‘ilgan operativ vosita. Ikkilik fayl nomi `anydb`, crate nomi `anydb_cli`. U ataylab `app/embed` ga bog‘lanmagan, shu sababli kirib qo‘yilgan mexanizm bilan parallel ravishda yig‘ilishi mumkin.

Protokol qatlami bevosita [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) dan paketlarga bo‘lish va TLS uzatish, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) dan ishga tushirish paketi, SCRAM-SHA-256, `RowDescription` va `DataRow` kodlash-dekodlash vositalaridan foydalanadi. Keyspace va tekshiruv buyruqlari PD HTTP API v2 orqali bajaryladi, TiKV mijoz ish vaqtini ishga tushirish talab qilinmaydi.

## Xususiyatlar

- Bir yadroli `hio` ish vaqtida ulanishlar, TLS va PD HTTP so‘rovlari joriy yadroda bajariladi, o‘zaro yadrolar orasida umumiy holat almashilmaydi.
- `clap_args` komanda satirini tahlil qilishdan mas’ul, avtomatik `--version` / `--help` ni qo‘llab-quvvatlaydi; har bir qismiy buyruk alohida yordam sahifasiga ega.
- `serde_nt` NestedText konfiguratsiyasini o‘qiydi; ustuvorlik tartibi doim quyidagicha: komanda satiri > atrof-muhit o‘zgaruvchilari > `.nt` > standart qiymatlar.
- Autentifikatsiya cleartext, MD5 va SCRAM-SHA-256 (RFC 5802 / 7677) ni qo‘llab-quvvatlaydi.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` va `--no-tls` uzatish xavfsizligini boshqaradi; `--no-tls` eng yuqori ustuvorlikka ega.
- Natijalar yagona tarzda moslashtirilgan jadval, CSV yoki JSON formatida chiqariladi; JSON da butun sonlar, suzuvchi nuqtali sonlar va mantiqiy qiymatlar o‘z turini saqlab qoladi, qolganlari satr sifatida chiqariladi.
- Server `42501` kodini qaytarsa, jarayon nolga teng bo‘lmagan chiqish kodi bilan tugaydi va bajarish mumkin bo‘lgan HINT ko‘rsatiladi.

## Yig‘ish va ishga tushirish

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Yana bevosita ishga tushirish mumkin:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Umumiy parametrlar

| Parametr | Tavsif |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd manzili, standart — `127.0.0.1` |
| `--port <PORT>` | Port, standart — `5432` |
| `--user <USER>` | Kirish roli; `role@tenant` ko‘rinishida yozilishi mumkin |
| `--password <PASSWORD>` | Parol; ko‘rsatilmaganda `PGPASSWORD` dan o‘qiladi |
| `--database <DATABASE>` | Maqsadli ma’lumotlar bazasi |
| `--tenant <TENANT>` | Sessiya tenanti; `role@tenant` tarkibidagi tenantdan ustun qo‘yiladi |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace prefiksi, standart — `anydb` |
| `--pd <PD>` | PD HTTP manzili, standart — `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Majburiy ochiq matnli uzatish; `sslmode` e’tiborga olinmaydi |
| `--format <FORMAT>` | `table`, `json`, `csv`, standart — `table` |
| `--config <PATH>` | `.nt` konfiguratsiya faylini o‘qiydi |

Aniq ko‘rsatilgan `--keyspace-prefix` ishga tushirish parametri sifatida anydbd ga `keyspace` deb yuboriladi hamda `keyspace` / `doctor` qismiy buyruqlari tomonidan PD API v2 ga murojaat qilish uchun ishlatiladi.

Kirish yo‘nalishi `pg/server` bilan muvofiqlashtirilgan:

1. `--tenant` ishga tushirish parametri `tenant` va `options=-c tenant=...` orqali uzatiladi.
2. `--user role@tenant` murakkab rol nomini bevosita serverga tahlil qilish uchun topshiradi.
3. TLS SNI uchun `--host` ishlatiladi; sertifikatlar `<tenant>.domain` qoidasiga muvofiq ustma-ust tushirilganda, server eng chap belgidan tenantni aniqlaydi.

## Konfiguratsiya fayllari

NestedText konfiguratsiyasiga misol:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` faqat `tenant create` / `tenant set-timeout` buyruqlarida hech qanday timeout parametri aniq ko‘rsatilmaganda `statement_timeout` uchun zaxira qiymat sifatida ishlatiladi. CLI hech qanday umumiy qattiq yuqori chegarani qo‘llamaydi; yakuniy cheklov tenant, baza, rol va sessiya — to‘rt qatlamdagi nolga teng bo‘lmagan eng kichik qiymatdan olinadi.

## Qismiy buyruqlar

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ni takroran ishlatish mumkin. Interaktiv rejimda operatsiya `;` bilan tugatiladi, `\q`, `quit` yoki `exit` chiqishni ta’minlaydi. `RowDescription` va `DataRow` protokol qatlami tomonidan bevosita tahlil qilinadi; jadval rejimida ustun kengliklarini hisoblash uchun satrlar to‘planadi. CSV / JSON ham shu tarzda qo‘llab-quvvatlanadi.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` standart holatda faqat yuklaydi; mavjud bo‘lmasa, `--auto-create` qo‘shilganda `POST /pd/api/v2/keyspaces` so‘rovi bajariladi. `state` holat `ENABLED` bo‘lmasa, nolga teng bo‘lmagan chiqish kodi qaytaradi.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` joriy sessiyada `SET anydb.tenant` buyrug‘ini bajaradi, jarayon tugagach o‘zgarish saqlanib qolmaydi; keyingi buyruqlarda `--tenant acme` ni aniq ko‘rsating.

Timeout parametrlari `ms`, `s`, `m`, `h` va `d` qo‘shimchalarini qo‘llab-quvvatlaydi hamda `CREATE TENANT ... WITH (...)` yoki `ALTER TENANT ... SET (...)` buyruqlarini hosil qiladi.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` joriy tenant chegarasidan oshsa yoki tenant ichidagi cheklovni `0` ga qo‘ysa, server `42501` kodini qaytaradi; CLI uni o‘zgartirmasdan ko‘rsatadi va qiymatni kamaytirish yoki `TenantAdmin` bilan bog‘lanishni maslahat qiladi. `RESET` quyi qatlamlarning tenant chegarasini qayta meros olishini ta’minlaydi.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rollar `SYS_META_ROLE` da (jismoniy jadval 14) saqlanadi va tenantlar bo‘yicha ajratilgan; boshqa tenantlardagi bir xil nomli rollar ko‘rinmaydi. `--conn-limit` va timeout chegaralari ham tenant yuqori chegarasi bilan cheklanadi.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` asosida keyset sahifalashni amalga oshiradi (`WHERE (pk...) > (last_pk...)`), qatorma-qator oqimli tarzda 256 bitli deterministik XOF xashini (`ihash`) hisoblaydi va O(1) xotira sarflaydi. Har bir blokda qatorlar soni hamda xash taqqoslanadi; birinchi tafovut aniqlanganda tekshirilgan qatorlar soni chiqariladi va nolga teng bo'lmagan chiqish kodi qaytariladi. `--sslmode` / `--no-tls` ikkala tomonga bir vaqtda ta'sir qiladi.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` va `pg_billing_usage_daily` ma'lumotlariga faqat o'qish so'rovlari bajariladi. `export` global format `table` bo'lganda avtomatik ravishda CSV formatiga o'tadi; JSON formatida eksport qilish uchun `--format json` dan foydalanish mumkin.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Navbatma-navbat PD versiyasi, API v2 keyspace holati, Regionlar soni, Store ro'yxati (agar PD taqdim etsa, `slow_score` bilan), shuningdek PostgreSQL porti orqali ochiq matnli ulanish va `SSLRequest` javobi tekshiriladi. PD, TiKV (Regionlar soni yoki Store holati) yoki PostgreSQL tekshiruvi muvaffaqiyatsiz bo'lsa, shuningdek keyspace mavjud bo'lmasa, ishga tushirilmagan bo'lsa, Store oflayn bo'lsa, o'lik belgisi mavjud bo'lsa yoki `slow_score` qiymati 1 dan yuqori bo'lsa, nolga teng bo'lmagan chiqish kodi qaytariladi, biroq diagnostika natijalari to'liq chiqarilishda davom etadi.

## TLS tushuntirishlari

- `disable`: faqat ochiq matnli `StartupMessage` yuboriladi.
- `allow`: avval ochiq matnli `StartupMessage` yuboriladi; server uni rad etsa (masalan, `28000` xato bilan), qayta ulanish va `SSLRequest` orqali TLS darajasiga ko'tarilish amalga oshiriladi. libpq bilan bir xil.
- `prefer`: avval `SSLRequest` yuboriladi; server uni qabul qilsa, TLS darajasiga ko'tariladi, rad etsa yoki qo'l siqish muvaffaqiyatsiz bo'lsa, ochiq matnli ulanishga qaytiladi.
- `require`: TLS darajasiga ko'tarilish majburiy, ammo sertifikat tekshirilmaydi (libpq semantikasi bilan bir xil).
- `verify-ca`: sertifikat zanjiri tekshiriladi, ammo mezbon nomi tekshirilmaydi; `verify-full`: sertifikat zanjiri va mezbon nomi birgalikda tekshiriladi. Ildiz sertifikatlar avval `SSL_CERT_FILE` dan o'qiladi; agar u mavjud bo'lmasa, keng tarqalgan tizim bundle'lari (Debian, RHEL, Alpine va boshqalar yo'llari) ketma-ket tekshiriladi, oxirida esa `SSL_CERT_DIR` katalogiga murojaat qilinadi.

## Ma'lum chegaralar

- `repl slot-status` `pg_replication_slots` ning dastlabki LSN qiymatini chiqaradi; `pgoutput` ning uchdan uchga kechikishi va TiKV `ResolvedTs` qiymati TiKV/CDC ish vaqtida bevosita ulanishni talab qiladi, bu CLI esa bunday ulanishni yaratmaydi.
- `doctor` PD, keyspace, Regionlar umumiy soni, Store salomatligi (PD taqdim etgan `slow_score` bilan) va PG portining erishuvchanligi haqida ma'lumot beradi; har bir jadval bo'yicha Regionlar taqsimoti va issiq nuqtalar haqida ma'lumot olish uchun qo'shimcha PD statistika interfeyslari kerak.

## Sinovlar

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Sinov qamrovi:

- `clap_args` tahlili, `serde_nt` konfiguratsiyasi ustuvorliklari, `--sslmode` / `--no-tls` hamda `role@tenant` nishon formatlashi.
- SQL generatsiyasi, vaqt davomiyligini tahlil qilish, JSON/CSV formatlash va xashni bloklarga bo'lish mantiqi.
- `pg/net` tinglovchisi asosida qurilgan yengil mock PG Wire javob beruvchisi: ochiq matnli va SCRAM-SHA-256 autentifikatsiyasi, `shell -c`, `billing current`, `tenant create` DDL so'rovlarining asl holatda tekshirilishi, shuningdek `42501` xato kodi uzatilishi.
- `sslmode=allow` ochiq matnli ulanish `28000` xato bilan rad etilgandan keyin qayta ulanib, TLS darajasiga ko'tariladi; `hash_page` xatosidan keyin ham ulanishdan qayta foydalanish mumkin.
- PD va PG tugunlari simulyatsiya qilinadi; oflayn yoki yuqori yuklangan Store, yetishmayotgan Regionlar soni, shuningdek majburiy TLS rad etilgan holatlarda `doctor` ning nolga teng bo'lmagan chiqish kodi qaytarilishi tekshiriladi.
