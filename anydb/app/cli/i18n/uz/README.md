# anydb_cli

`anydb` — anydb uchun birlashtirilgan komanda chizig‘i kirish nuqtasi: u PostgreSQL v3 uchun to‘liq Rustda yozilgan interaktiv mijoz hamda tashkilotlar, ma’lumotlar omborlari, rollar, replikatsiya va to‘lovlarni boshqarish uchun bitta operatsion vositadir. Binariy fayl `anydb` deb nomlangan, krest `anydb_cli` deb nomlangan va u qo‘shni dvigatel bilan paralel yig‘ilishi uchun ataylab `app/embed` ga bog‘liqlikdan qochadi.

Protokol qatlami [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) dan ramkalash va TLS transportini, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) dan esa boshlanish paketlari, SCRAM-SHA-256, `RowDescription` va `DataRow` kodlash/ochish usullarini bevosita qayta ishlatadi. Kalitlar makoni va sog‘lomlik tekshiruvi buyruqlari PD HTTP API v2 orqali qo‘llanadi va TiKV mijoz runtime’ini ishga tushirishni talab qilmaydi.

## Xususiyatlar

- Bitta yadroli `hio` runtime’ida ulanishlar, TLS va PD HTTP so‘rovlari joriy yadroda bajariladi; yadro o‘rtasida birgalikdagi holat mavjud emas.
- `clap_args` komanda chizig‘ini tahlil qilishni ta’minlaydi va avtomatik `--version` / `--help` ni qo‘llab-quvvatlaydi; har bir qo‘shimcha buyruk o‘ziga ixtisoslashtirilgan yordam sahifasiga ega.
- `serde_nt` NestedText konfiguratsiyasini o‘qiydi; ustuvorlik belgilangan: komanda chizig‘i > muhit o‘zgaruvchilari > `.nt` > standart qiymatlar.
- Autentifikatsiya ochiq matn, MD5 va SCRAM-SHA-256 (RFC 5802 / 7677) ni qo‘llab-quvvatlaydi.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` va `--no-tls` transport xavfsizligini boshqaradi; `--no-tls` eng yuqori ustuvorlikka ega.
- Natijalar bir xil tarzda moslashtirilgan jadval, CSV yoki JSON shaklida chiqariladi; JSON’da butun sonlar, o‘nlik kasrli sonlar va logik qiymatlar o‘zining asl turlarini saqlab qoladi, boshqa barcha qiymatlar esa satr sifatida chiqariladi.
- Server `42501` qaytarilganda, jarayon nolga teng bo‘lmagan kod bilan tugaydi va amalga oshirish mumkin bo‘lgan HINT’ni chiqaradi.

## Yig‘ish va ishga tushirish

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Shuningdek, uni bevosita ishga tushirish mumkin:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Umumiy parametrlar

| Parametr | Tavsif |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd manzili, standart `127.0.0.1` |
| `--port <PORT>` | Port, standart `5432` |
| `--user <USER>` | Kirish roli, `role@org` shaklida yozilishi mumkin |
| `--password <PASSWORD>` | Parol; berilmagan taqdirda `PGPASSWORD` o‘zgaruvchisini o‘qiydi |
| `--database <DATABASE>` | Maqsadli ma’lumotlar ombori |
| `--org <ORG>` | Sessiya tashkiloti; `role@org` dagi tashkilotdan ustun turadi |
| `--keyspace-prefix <PREFIX>` | API v2 kalitlar makoni prefiksi, standart `anydb` |
| `--pd <PD>` | PD HTTP manzili, standart `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | `sslmode` ni e'tiborga olmay, ochiq matndan foydalanishni majburlash |
| `--format <FORMAT>` | `table`, `json`, `csv`; standart `table` |
| `--config <PATH>` | `.nt` konfiguratsiya faylini o'qiydi |

Aniq ko'rsatilgan `--keyspace-prefix` anydbd ga `keyspace` ishga tushirish parametri sifatida yuboriladi va ayni paytda `keyspace` / `doctor` subkomandalar tomonidan PD API v2 ga kirish uchun ishlatiladi.

Kirish yo'naltirish `pg/server` bilan moslashtirilgan:

1. `--org` `org` ishga tushirish parametri va `options=-c org=...` orqali uzatiladi.
2. `--user role@org` murakkab rol nomini hal qilish uchun to'g'ridan-to'g'ri serverga yuboradi.
3. TLS SNI `--host` dan foydalanadi; sertifikat `<org>.domain` qoidasidan farq qilsa, server org ni eng chap belgidan aniqlaydi.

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

`default_org_timeout` faqat `org create` / `org set-timeout` da vaqt cheklovlari aniq ko'rsatilmaganda `statement_timeout` uchun zaxira qiymat sifatida ishlaydi. CLI global qat'iy chegarani o'rnatmaydi; amaldagi chegarani org, ma'lumotlar bazasi, rol va sessiya qatlamlaridagi eng kichik nolga teng bo'lmagan qiymat belgilaydi.

## Subkomandalar

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` takrorlanishi mumkin. Interaktiv rejimda bayonotlar `;` bilan tugaydi, `\q`, `quit` yoki `exit` esa sessiyani yakunlaydi. `RowDescription` va `DataRow` protokolle qatlami tomonidan bevosita tahlil qilinadi; jadval rejimi ustun kengliklarini hisoblash uchun satrlarni yig'adi; CSV / JSON ham qo'llab-quvvatlanadi.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` standart holda faqat yuklashni bajaradi; keyspace mavjud bo'lmasa, `POST /pd/api/v2/keyspaces` so'rovini yuborish uchun `--auto-create` ni qo'shing. `state` holat `ENABLED` bo'lmasa, nolga teng bo'lmagan chiqish kodi qaytaradi.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` joriy sessiyada `SET anydb.org` ni bajaradi va jarayon tugagach saqlanib qolmaydi; keyingi buyruqlar `--org acme` ni aniq ko'rsatishi kerak.

Vaqt cheklovi parametrlari `ms`, `s`, `m`, `h` va `d` qo‘shimchalarini qo‘llab-quvvatlaydi, `CREATE ORG ... WITH (...)` yoki `ALTER ORG ... SET (...)` so‘rovlarini hosil qiladi.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Agar `SET` amali hozirgi tashkilot chegarasidan oshsa yoki tashkilot ichidagi chegarani `0` ga qo‘ysa, server `42501` xatosini qaytaradi; CLI uni o‘zgartirmasdan ko‘rsatadi va qiymatni kamaytirish yoki `OrgAdmin` bilan bog‘lanishni tavsiya qiladi. `RESET` bolalash qatlamining tashkilot chegarasini qayta meros olishiga sabab bo‘ladi.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rollar `SYS_META_ROLE` da (jismoniy jadval 14) saqlanadi va tashkilotlar bo‘yicha ajratilgan; bir xil nomga ega rol boshqa tashkilotlarda ko‘rinmaydi. `--conn-limit` va vaqt cheklovlari ham tashkilot chegarasi bilan cheklanadi.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` orqali keyset paginatsiyasini bajaradi (`WHERE (pk...) > (last_pk...)`), satrma-satr O(1) xotira bilan 256-bitli aniqlashtirilgan XOF hash (`ihash`) oqimini hisoblaydi. Har bir blok satrlar soni va hashni taqqoslaydi; birinchi nomuvofiqlikda tekshirilgan satrlar soni chiqariladi va nolga teng bo‘lmagan chiqish kodi qaytariladi. `--sslmode` / `--no-tls` ikkala tomonga bir vaqtda qo‘llanadi.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` va `pg_billing_usage_daily` jadvallariga o‘qishga yozilmagan so‘rovlar. Global format `table` bo‘lsa, `export` avtomatik ravishda CSV ga o‘tadi; JSON formatida eksport qilish uchun `--format json` dan foydalaning.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Ketma-ket tekshiriladi: PD versiyasi, API v2 keyspace holati, Regionlar soni, Do'konlar ro'yxati (PD tomonidan taqdim etilgan bo'lsa, `slow_score` kiritiladi) hamda PostgreSQL portidagi plaintext ulanish va `SSLRequest` javobi. PD, TiKV (Regionlar soni yoki Do'kon holati) yoki PostgreSQL tekshiruvlari muvaffaqiyatsiz bo'lsa, keyspace yo'q yoki o'chirilgan bo'lsa, Do'kon oflayn yoki tombstoned bo'lsa yoki `slow_score` 1 dan oshsa, nolga teng bo'lmagan chiqish kodi qaytariladi; to'liq diagnostika chiqishi baribir chiqariladi.

## TLS bo'yicha eslatmalar

- `disable`: Faqat plaintext `StartupMessage` yuboriladi.
- `allow`: Avval plaintext `StartupMessage` yuboriladi; server uni rad etadigan bo'lsa (masalan, `28000`), qayta ulaniladi va `SSLRequest` orqali TLS ga o'tiladi. libpq bilan mos.
- `prefer`: Avval `SSLRequest` yuboriladi; server qabul qilsa TLS ga o'tiladi, rad etsa yoki qo'l ushlashuv muvaffaqiyatsiz bo'lsa, plaintext ga qaytiladi.
- `require`: TLS ga o'tish majburiy, ammo sertifikat tekshirilmaydi (libpq semantikasi bilan mos).
- `verify-ca`: Sertifikat zanjiri tekshiriladi, ammo hostnoma tekshirilmaydi; `verify-full`: zanjir va hostnoma ikkalasi ham tekshiriladi. Ildiz sertifikati avval `SSL_CERT_FILE` dan o'qiladi; agar mavjud bo'lmasa, umumiy tizim to'plamlari (Debian, RHEL, Alpine va boshqa yo'llar) ketma-ket tekshiriladi, oxirida esa `SSL_CERT_DIR` katalogiga qaytiladi.

## Ma'lum cheklovlar

- `repl slot-status` `pg_replication_slots` dan xom LSN ni chiqaradi; `pgoutput` va TiKV `ResolvedTs` uchun uddan-udda kechikish TiKV/CDC ish vaqtiga bevosita ulanishni talab qiladi, bu CLI esa bunday ulanishni yo'qotmaydi.
- `doctor` PD, keyspace, umumiy Regionlar soni, Do'konlar sog'lig'i (PD tomonidan ochiq ko'rsatilgan `slow_score` kiritiladi) va PG portiga yetib borishni hisobga oladi; jadval bo'yicha Regionlar taqsimoti va issiq nuqtalarni aniqlash qo'shimcha PD statistika interfeyslarini talab qiladi.

## Sinovlar

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Sinov qamrovi:

- `clap_args` tahlili, `serde_nt` konfiguratsiya ustunligi, `--sslmode` / `--no-tls` hamda `role@org` nishon formatlash.
- SQL yaratish, davomiylik tahlili, JSON/CSV formatlash va hash bo'lish mantiqi.
- `pg/net` tinglovchisi asosida qurilgan yengil mock PG Wire javob beruvchisi: ochiq matn va SCRAM-SHA-256 autentifikatsiyasi, `shell -c`, `billing current`, `org create` DDL o'tkazish tekshiruvi va `42501` o'tkazish.
- `sslmode=allow` plaintext `28000` bilan rad etilgandan keyin qayta ulanadi va TLS ga o'tadi; `hash_page` xatosidan so'ng ulanish qayta ishlatilishi mumkin.
- PD va PG tugunlarini simulyatsiya qilib, Store oflayn yoki ortiqcha yuklangan bo‘lsa, Region soni ko‘rsatilmagan bo‘lsa yoki talab etilgan TLS rad etilgan bo‘lsa, `doctor` nolga teng bo‘lmagan chiqish kodi qaytarishini tekshiradi.
