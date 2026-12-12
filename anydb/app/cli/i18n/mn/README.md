# anydb_cli

`anydb` нь anydb-ийн нэгдсэн командын мөрийн оролтын цэг бөгөөд цэвэр Rust-аар хэрэгжүүлсэн PostgreSQL v3 харилцан асуулт хариу клиент, мөн tenant, сан, дүр, репликац болон төлбөрийн нэг цэгийн үйлчилгээний хэрэгсэл юм. Гүйцэтгэх файлыг `anydb`, crate-ийг `anydb_cli` гэж нэрлэсэн бөгөөд зориуд `app/embed`-ээс хамаарахаас зайлсхийсэн тул embedded engine-тэй зэрэгцүүлэн бүтээж болно.

Протоколын давхарга нь [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)-ийн фреймчлэл болон TLS дамжуулалт, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)-ийн эхлүүлэх пакет, SCRAM-SHA-256, `RowDescription` болон `DataRow` кодчлол/декодчлолыг шууд ашиглана. keyspace болон шалгалтын командуудыг PD HTTP API v2-аар хандах тул TiKV клиентийн runtime-ыг эхлүүлэх шаардлагагүй.

## Үзүүлэлтүүд

- Нэг цөмийн `hio` runtime-д холболт, TLS болон PD HTTP хүсэлтүүд бүгд тухайн цөм дээр гүйцдэг бөгөөд урслага хооронд хуваалцах төлөв байхгүй.
- `clap_args` нь командын мөрийн задлан хариуцдаг, `--version` / `--help`-ийг автоматаар дэмжинэ; дэд команд бүр тусдаа тусламжийн хуудастай.
- `serde_nt` нь NestedText тохиргоог уншина; давуу эрхийн дараалал нь командын мөр > орчны хувьсагч > `.nt` > анхдагч утга гэж тогтмол.
- Нотлоход cleartext, MD5 болон SCRAM-SHA-256 (RFC 5802 / 7677) дэмжигдэнэ.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` болон `--no-tls` нь дамжуулалтын аюулгүй байдлыг удирдана; `--no-tls` хамгийн өндөр давуу эрхтэй.
- Үр дүнг нэгдсэн байдлаар нийцлэгдсэн хүснэгт, CSV эсвэл JSON хэлбэрээр гаргана; JSON дотор бүхэл тоо, хувьсах цэгтэй тоо болон булын утга нь анхны төрхөө хадгална, бусдыг мөрөн хэлбэрээр гаргана.
- `42501` серверээс буцаагдах үед процесс нь тэгээс өөр гаралтын кодоор дуусаж, ажиллагаатай HINT-ийг хэвлэнэ.

## Бүтээх болон ажиллуулах

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Мөн шууд ажиллуулж болно:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Нийт сонголтууд

| Сонголт | Тайлбар |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd хаяг, анхдагч нь `127.0.0.1` |
| `--port <PORT>` | Порт, анхдагч нь `5432` |
| `--user <USER>` | Нэвтрэх дүр, `role@tenant` хэлбэрээр бичиж болно |
| `--password <PASSWORD>` | Нууц үг; өгөөгүй бол `PGPASSWORD`-оос уншина |
| `--database <DATABASE>` | Зорилтот сан |
| `--tenant <TENANT>` | Суудлын tenant; `role@tenant` доторх tenant-аас давуу |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace префикс, анхдагч нь `anydb` |
| `--pd <PD>` | PD HTTP хаяг, анхдагч нь `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Цагаан текстээр дамжуулахыг албадана, `sslmode`-ийг үл тоомсорлоно |
| `--format <FORMAT>` | `table`, `json`, `csv`, анхдагч нь `table` |
| `--config <PATH>` | `.nt` тохиргооны файлыг уншина |

Илүүдэл өгсөн `--keyspace-prefix` нь эхлүүлэх параметр `keyspace` болгон anydbd-д илгээгдэхийн зэрэгцээ `keyspace` / `doctor` дэд командуудын PD API v2-д хандахад ашиглагдана.

Нэвтрэх замнал нь `pg/server`-тэй нийцнэ:

1. `--tenant` нь эхлүүлэх параметр `tenant` болон `options=-c tenant=...` аргаар дамжуулагдана.
2. `--user role@tenant` нь нийлмэл дүрийн нэрийг шууд серверт шилжүүлж тайлбарлуулна.
3. TLS SNI нь `--host`-ийг ашиглана; гэрчилгээ `<tenant>.domain` гэх нөхцлөөр давхарлах үед сервер хамгийн зүүн талын шошгоор tenant-ыг тодорхойлно.

## Тохиргооны файл

NestedText тохиргооны жишээ:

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

`default_tenant_timeout` нь `tenant create` / `tenant set-timeout`-д тайм-аутийн ямар ч параметр илүүдэл өгөөгүй үед л `statement_timeout`-ийн нөөц болгон ашиглагдана. CLI нь нийт хэмжээнд хатуу дээд хязгаар тогтоохогүй; эцсийн хязгаарыг tenant, сан, дүр болон суудлын дөрвөн түвшнээс тэгээс өөр утгуудын хамгийн багаар тогтооно.

## Дэд командууд

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c`-ийг давтан ашиглаж болно. Харилцан асуулт хариу горимд `;`-ээр мөр дуусгана, `\q`, `quit`, `exit`-ээр гарна. `RowDescription` болон `DataRow`-ыг протоколын давхарга шууд задлана; хүснэгт горимд мөрүүдийг цуглуулж баганын өргөнийг тооцоолно; CSV / JSON-д мөн адил дэмжигдэнэ.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` нь анхдагчаар зөвхөн ачаална; байхгүй бол `--auto-create` нэмж `POST /pd/api/v2/keyspaces`-ийг ажиллуулна. `state` нь төлөв `ENABLED` биш бол тэгээс өөр гаралтын кодоор буцна.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` нь одоохи суудал дээр `SET anydb.tenant`-ыг гүйцэтгэнэ; процесс дууссаны дараа хадгалагдахгүй тул дараагийн командуудад `--tenant acme`-г илүүдэл өгнө үү.

Тайм-аутийн параметрүүд `ms`, `s`, `m`, `h`, `d` сулралыг дэмжиж, `CREATE TENANT ... WITH (...)` эсвэл `ALTER TENANT ... SET (...)` үүсгэнэ.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` нь одоохи tenant-ийн дээд хязгаарыг давсан эсвэл tenant доторх дээд хязгаарыг `0` болгосон үед сервер `42501` буцаана; CLI үүнийг хэвээр харуулж, утгыг бууруулах эсвэл `TenantAdmin`-тай холбогдохыг сануулна. `RESET` нь доод түвшнүүд tenant-ийн дээд хязгаарыг дахин залгуулна.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Дүрүүд `SYS_META_ROLE` (физик хүснэгт 14) дээр tenant-аар тусгаарлан хадгалагдана; ижил нэртэй дүр нь бусад tenant-д харагдахгүй. `--conn-limit` болон тайм-аутийн дээд хязгаарууд мөн tenant-ийн дээд хязгаарлалтад орно.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` нь `ORDER BY <pk>`-ийн дагуу keyset хуудаслалт хийж (`WHERE (pk...) > (last_pk...)`), мөр мөрөөрөө 256 битийн тодорхойлогдох XOF хэш (`ihash`)-ийг урсгал байдлаар тооцоолно. Ойн хэрэглээ нь O(1) байна. Блок бүрийн мөрийн тоо болон хэшийг харьцуулж, анхны зөрүү илэрвэл шалгасан мөрийн тоог гаргаж, тэгээс өөр гаралтын код буцаана. `--sslmode` / `--no-tls` нь хоёр талд нэгэн зэрэг үйлчилнэ.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Зөвхөн унших `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` болон `pg_billing_usage_daily` асуултуудыг гүйцэтгэнэ. `export` нь глобал формат `table` байх үед автоматаар CSV рүү шилжинэ; JSON экспортлохын тулд `--format json` ашиглаж болно.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Дараах зүйлсийг дарааллаар шалгана: PD хувилбар, API v2 keyspace-ийн төлөв, Region-ийн тоо, Store-ийн жагсаалт (`slow_score`-ыг хамруулан, хэрэв PD санал болговол), мөн PostgreSQL портын нээлттэй холболт болон `SSLRequest`-ийн хариу. PD, TiKV (Region-ийн тоо эсвэл Store-ийн төлөв) эсвэл PostgreSQL-ийн илрүүлэлт бүтэлгүйтэхэд, эсхүл keyspace байхгүй, идэвхжээгүй, Store офлайн, хөшөөн дурсгалын төлөвтэй эсвэл `slow_score` нь 1-ээс өндөр байхад тэгээс өөр гаралтын код буцаана. Гэхдээ оношилгооны дүн бүрэн хэвээр гарна.

## TLS-ийн тайлбар

- `disable`: Зөвхөн нээлттэй тексттэй `StartupMessage` илгэнэ.
- `allow`: Эхлээд нээлттэй тексттэй `StartupMessage` илгэнэ; сервер татгалзвал (жишээлбэл, `28000`) дахин холбогдож, `SSLRequest`-ээр TLS руу шилжинэ. libpq-тай адил.
- `prefer`: Эхлээд `SSLRequest` илгэнэ; сервер хүлээн авбал TLS руу шилжинэ, татгалзвал эсвэл гарын үсэг солилцохдоо бүтэлгүйтвэл нээлттэй текст рүү буцна.
- `require`: TLS руу заавал шилжих ёстой боловч гэрчилгээг шалгахгүй (libpq-ийн утгатай адил).
- `verify-ca`: Гэрчилгээний гинжин хэлхээг шалгана, харин дотогчийн нэрийг шалгахгүй; `verify-full`: Гэрчилгээний гинжин хэлхээ болон дотогчийн нэрийг хоёуланг нь шалгана. Суурь гэрчилгээг эхлээд `SSL_CERT_FILE`-ээс уншина; тэр байхгүй бол системийн түгээмэл багцуудын (Debian, RHEL, Alpine зэрэг зам) дарааллаар шалгаж, эцэст нь `SSL_CERT_DIR` хавтас руу буцна.

## Мэдэгдэж буй хязгаарууд

- `repl slot-status` нь `pg_replication_slots`-ийн анхны LSN-ийг гаргана; `pgoutput`-ийн төгсгөлөөс төгсгөл хүртэлх саатал болон TiKV-ийн `ResolvedTs`-ийг шалгахын тулд TiKV/CDC-тэй шууд холбогдох шаардлагатай боловч энэ CLI тийм холболт байгуулахгүй.
- `doctor` нь PD, keyspace, Region-ийн нийт тоо, Store-ийн эрүүл мэнд (PD-ийн илчилдэг `slow_score`-ыг хамруулан) болон PG портын хүртээмжийг мэдээлнэ; таблиц бүрийн Region-ийн тархалт болон халуун цэгийг шалгахын тулд PD-ийн нэмэлт статистик интерфейс шаардлагатай.

## Тест

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Тестийн хамрах хүрээ:

- `clap_args`-ийн задлан, `serde_nt` тохиргооны давуу эрэмбэ, `--sslmode` / `--no-tls` болон `role@tenant` зорилтын форматчлал.
- SQL үүсгэх, хугацаа задлан гаргах, JSON/CSV форматчлал болон хэшийг блокоор хуваах логик.
- `pg/net` слушач ашиглан байгуулсан хөнгөн mock PG Wire хариулагч: нээлттэй текст болон SCRAM-SHA-256 баталгаажуулалт, `shell -c`, `billing current`, `tenant create` DDL-ийг хэвээр нь шалгах, мөн `42501`-ийг шууд дамжуулах.
- `sslmode=allow` нь нээлттэй текст `28000`-аар татгалзсны дараа дахин холбогдож, TLS руу шилжинэ; `hash_page` алдаа гарсны дараа ч холболтыг дахин ашиглаж болно.
- PD болон PG-ийн төгсгөлүүдийг загварчилж, офлайн эсвэл ачаалал ихтэй Store, дутуу Region-ийн тоо, шаардлагатай TLS татгалзсан үед `doctor` тэгээс өөр гаралтын код буцаахыг баталгаажуулна.
