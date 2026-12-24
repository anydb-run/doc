# anydb_cli

`anydb` нь anydb-ийн нэгдсэн командын мөрний оролтын цэг юм: энэ нь PostgreSQL v3-д зориулсан цэвэр Rust-аар бичсэн харилцан үйлдэх клиент мөн байгууллага, өгөгдлийн сан, дүр, хуулбарлалт, төлбөр тооцоо зэрэг чиглэлийг хамарсан цогц ашиглалтын хэрэгсэл юм. Бинарийн файлаа `anydb` гэж нэрлэсэн бөгөөд crate-аа `anydb_cli` гэж нэрлэсэн. Мөн embedded хэрэглэгчтэй зэрэгцэн бүтээх боломжтой байлгахын тулд `app/embed`-ээс санаачилгаар хамаарахаас зайлсхийсэн.

Протоколын давхарга нь [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)-ийн фреймийн формат болон TLS дамжуулалтыг, мөн [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)-ийн эхлүүлэх пакет, SCRAM-SHA-256, `RowDescription` болон `DataRow`-ын кодчлол/шифр тайлалтыг шууд хэрэглэсэн. Ключийн орон болон эрүүл мэндийн шалгалтын командуудыг PD HTTP API v2-аар хандах тул TiKV клиентийн ажиллагааны орчныг эхлүүлэх шаардлагагүй.

## Үйлдэл чанарууд

- Нэг цөмт `hio` ажиллагааны орчинд холболт, TLS болон PD HTTP хүсэлтүүдийг тухайн цөм дээр боловсруулж, урсгалууд хоорондоо төлөв хуваалцахгүй.
- `clap_args` нь командын мөрний задлалыг хариуцдаг бөгөөд `--version` / `--help`-ийг автоматаар санал болгодог; дэд команд бүр тусдаа тусламжийн хуудастай.
- `serde_nt` нь NestedText тохиргоог уншихад ашиглагдана; давуу эрхийн дараалал нь командын мөр > орчны хувьсагч > `.nt` файл > анхдагч утга гэж тогтмол.
- Нэрлэн баталгаажуулалт нь цэвэр текст, MD5 болон SCRAM-SHA-256 (RFC 5802 / 7677)-ийг дэмждэг.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` болон `--no-tls` нь дамжуулалтын аюулгүй байдлыг удирдахад ашиглагдана; дундаасаа `--no-tls` хамгийн өндөр давуу эрхтэй.
- Үр дүнг нэгдсэн байдлаар тэгшл
- Сервер `42501` код буцаахад процесс тэг бус гарах кодоор дуусаж, ажиллалтад тусалж чадах HINT заавар хэвлэнэ.

## Бүтээх ба ажиллуулах

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Мөн та дараахыг шууд гүйцэтгэж болно:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Нийт сонголтууд

| Сонголт | Тайлбар |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd хаяг, анхдагч `127.0.0.1` |
| `--port <PORT>` | Порт, анхдагч `5432` |
| `--user <USER>` | Нэвтрэх дүр, `role@org` хэлбэрээр бичиж болно |
| `--password <PASSWORD>` | Нууц үг; өгөөгүй бол `PGPASSWORD`-аас уншиж авна |
| `--database <DATABASE>` | Бай болгох өгөгдлийн сан |
| `--org <ORG>` | Хурлын байгууллага; `role@org`-д байгаа байгууллагаас өндөр давуу эрхтэй |
| `--keyspace-prefix <PREFIX>` | API v2-ийн түлхүүрийн орон зайн урд нэр, анхдагч нь `anydb` |
| `--pd <PD>` | PD-ийн HTTP хаяг, анхдагч утга нь `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Шүршилгүйгээр нээлттэй мэдээлэлээр дамжуулна, `sslmode`-ыг үл тоомсорлоно |
| `--format <FORMAT>` | `table`, `json`, `csv`; анхдагч нь `table` |
| `--config <PATH>` | `.nt` тохиргооны файлыг уншина |

Ил тодорхой заасан `--keyspace-prefix`-ийг anydbd-д `keyspace` эхлүүлэх параметр болгон дамжуулна; мөн `keyspace` / `doctor` дэд командууд PD API v2-д хандахад ашигладаг.

Нэвтрэх заагдалт нь `pg/server`-тэй нийцэнэ:

1. `--org`-ыг `org` эхлүүлэх параметр болон `options=-c org=...` аргаар дамжуулна.
2. `--user role@org` нь нийлмэл дүрийн нэрийг серверт шууд дамжуулж тайлбарлуулан ашиглуулна.
3. TLS SNI нь `--host`-ыг ашиглах бөгөөд гэрчилгээ `<org>.domain` нэршлийг хамарсан үед сервер хамгийн зүүн талын шошгоос org-ыг тайлбарлана.

## Тохиргооны файлууд

NestedText тохиргооны жишээ:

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

`default_org_timeout` нь `org create` / `org set-timeout`-д хугацааны параметрийг ил тодорхой заагаагүй үед л `statement_timeout`-ын нөөц утга болно. CLI дэлхийн хатуу дээд хязгаар тогтоодоггүй; бодитоор мөрдөгдөх хязгаар нь org, өгөгдлийн сан, дүр, хурлын түвшингүүдийн дунд тэг бус хамгийн бага утга юм.

## Дэд командууд

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c`-г давтан ашиглаж болно. Харилцан үйлчлэх горимд мэдэл `;`-ээр дуусна; `\q`, `quit` эсвэл `exit` ашиглан хурлыг дуусгаж болно. `RowDescription` ба `DataRow`-ыг протоколын түвшин шууд тайлбарлана; хүснэгтийн горим мөрүүдийг цуглуулж баганын өргөнийг тооцоолно; CSV / JSON хэлбэрүүд мөн дэмжигдэнэ.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` нь анхдагчаар зөвхөн ачаалал гүйцэтгэнэ; keyspace байхгүй бол `--auto-create` нэмж `POST /pd/api/v2/keyspaces` хүсэлт илгээж болно. Төлөв `ENABLED` биш үед `state` тэг бус гарах код буцаана.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` нь одоо байгаа хуралд `SET anydb.org` гүйцэтгэнэ, гэхдээ энэ тохиргоо процесс дууссаны дараа хадгалагдахгүй; дараагийн командуудад `--org acme`-ийг ил тодорхой дамжуулах шаардлагатай.

Хугацааны параметрүүд `ms`, `s`, `m`, `h`, `d` нэгжийн сулгуудыг дэмжиж `CREATE ORG ... WITH (...)` эсвэл `ALTER ORG ... SET (...)` үүсгэнэ.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` нь одоо байгаа байгууллагын дээд хязгаарыг давсан эсвэл байгууллагын дотоод дээд хязгаарыг `0` болгосон үед сервер `42501` буцаана; CLI энэ алдааг хэвээр нь харуулж, утгыг бууруулах эсвэл `OrgAdmin`-тай холбогдохыг зөвлөнө. `RESET` нь доод түвшнүүд байгууллагын дээд хязгаарыг дахин өвлөхөд болгоно.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Дүрүүд `SYS_META_ROLE` (физик хүснэгт 14)-д хадгалагдан байгууллагаар тусгаарлагдана; нэр ижил дүрүүд бусад байгууллагад харагдахгүй. `--conn-limit` болон хугацааны дээд хязгаарууд мөн байгууллагын дээд хязгаарын хүрээнд явагдана.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` нь `ORDER BY <pk>` (өөрөөр хэлбэл `WHERE (pk...) > (last_pk...)`) ашиглан түлхүүрийн олонлогын хуудаслалтыг гүйцэтгэж, O(1) санах ойд мөр мөрөөр урсгалдаар 256 битийн тогтмол XOF хэш (`ihash`) тооцоолно. Блок бүрт мөрийн тоо болон хэшийг харьцуулж, анхны зөрүү илэрсэн үед баталгаажсан мөрийн тоог гаргаж тэг бус гарах код буцаана. `--sslmode` / `--no-tls` нь хоёр талбид адилхан хэрэглэгдэнэ.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` болон `pg_billing_usage_daily`-ийн зөвхөн унших асуултууд. Нийтлэг формат `table` байх үед `export` автоматаар CSV руу буцна; `--format json` ашиглан JSON хэлбэрээр экспортолж болно.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD-ийн хувилбар, API v2-ийн түлхүүрийн орон зайн төлөв, Region-ийн тоо, Store-ийн жагсаалт (PD `slow_score`-ийг хангалзаж өгсөн бол мөн шалгана) болон PostgreSQL-ийн портын тодорхой холболт, `SSLRequest`-ийн хариугийг дарааллаар шалгана. PD, TiKV (Region-ийн тоо эсвэл Store-ийн төлөв) эсвэл PostgreSQL-ийн илрүүлэлт бүтэлгүйтэх, түлхүүрийн орон зай дутуу/идэвхгүй, Store офлайн/малтагаар тэмдэглэгдсэн, `slow_score` 1-ээс хэтэрсэн тохиолдолд програм тэгээс өөр гаралтын код буцаана; гэхдээ бүрэн оношилгооны гаралт үүсгэсээр байна.

## TLS-тэй холбоотой тайлбар

- `disable`: Зөвхөн тодорхой `StartupMessage`-ийг илгэнэ.
- `allow`: Эхлээд тодорхой `StartupMessage`-ийг илгэнэ; сервер татгалзвал (жишээлбэл `28000` буцаавал) дахин холбогдож, `SSLRequest`-ээр TLS руу шилжинэ. libpq-ийн ажиллагаатай адил.
- `prefer`: Эхлээд `SSLRequest`-ийг илгэнэ; сервер хүлээн авбал TLS руу шилжинэ, татгалзвал эсвэл TLS гарын үсэг солилцоо бүтэлгүйтвэл тодорхой холболт руу буцна.
- `require`: TLS руу заавал шилжих ёстой, гэхдээ гэрчилгээг шалгахгүй (libpq-ийн утгатай адил).
- `verify-ca`: Гэрчилгээний гинжин хэлхээг шалгана, харин хостын нэрийг шалгахгүй; `verify-full`: Гэрчилгээний гинжин хэлхээ болон хостын нэрийг хоёуланг нь шалгана. Эхлээд `SSL_CERT_FILE`-ээс үндсэн гэрчилгээг уншина; олдволгүй бол түгээмэл системийн гэрчилгээний багцуудыг (Debian, RHEL, Alpine болон бусад зам) дараалан туршиж, эцэст нь `SSL_CERT_DIR` хавтас руу буцна.

## Мэдэгдэж буй хязгаарлалтууд

- `repl slot-status` нь `pg_replication_slots` дахь анхны LSN-ийг гаргана; `pgoutput` болон TiKV-ийн `ResolvedTs`-ийн эцсээс эцэс хүртэлх саатлыг TiKV/CDC-ийн ажиллагаатай шууд холбогдож хэмжих шаардлагатай боловч энэ CLI ийм холболт байгуулаагүй.
- `doctor` нь PD, түлхүүрийн орон зай, Region-ийн нийт тоо, Store-ийн эрүүл мэндийн төлөв (PD-ийн өгсөн `slow_score`-ийг багтаан), мөн PG-ийн портын хүртэх боломжийг мэдээлнэ; таблиц түвшний Region-ийн тархалт болон халуун цэгийн илрүүлэлтэд нэмэлт PD-ийн статистикийн интерфейс шаардлагатай.

## Тестүүд

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Тестийн хамрах хүрээ:

- `clap_args`-ийн задлан, `serde_nt` тохиргооны давуу эрх, `--sslmode` / `--no-tls` болон `role@org` зорилтын формат.
- SQL үүсгэх, хугацаа задлан, JSON/CSV форматчлал болон хэш-блокчлолын логик.
- `pg/net` сонсогчид суурилсан хөнгөн PG Wire дуурайлтын хариулагч: тодорхой болон SCRAM-SHA-256 баталгаажуулалтыг дэмжинэ, `shell -c`, `billing current`, `org create` DDL-ийн шууд дамжуулалтын баталгаажуулалт болон `42501`-ийн шууд дамжуулалтыг дэмжинэ.
- `sslmode=allow` нь тодорхой холболт `28000` алдаагаар татгалзсан тохиолдолд дахин холбогдож, TLS руу шилжинэ; `hash_page` алдаа гарсан ч холболтыг дахин ашиглаж болно.
- PD болон PG-ийн эцсийн цэгүүдийг дуурайлгаж, Store офлайн эсвэл хэт ачаалалтай, Region-ийн тоо дутуу, эсвэл шаардлагатай TLS татгалзсан үед `doctor` тэгээс өөр гаралтын код буцааж байгаа эсэхийг шалгана.
