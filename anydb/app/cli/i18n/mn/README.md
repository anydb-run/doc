# anydb_cli

`anydb` нь anydb-ийн нэгдсэн командын мөрийн оролтын цэг юм: энэ нь PostgreSQL v3-д зориулсан цэвэр Rust-аар бичсэн интерактив клиент төдийгүй байгууллага, өгөгдлийн сан, дүр, репликаци болон тооцооны менежментийн хэрэгсэл юм. Энэ бинарийн файлыг `anydb` гэж, crate-ийг `anydb_cli` гэж нэрлэсэн бөгөөд embedded хөдөлгүүртэй зэрэгцэн бүтээх боломжтой байхын тулд `app/embed`-ээс хамаарахаас зориуд зайлсхийсэн.

Протоколын давхарга нь [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) дахь фреймийн формат болон TLS дамжуулалтыг, мөн [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) дахь эхлүүлэх багц, SCRAM-SHA-256, `RowDescription` болон `DataRow`-ын кодчлол/декодчлолыг шууд ашигласан.

## Үйлдэл чанарууд

- Нэг цөмт `hio` ажиллагааны орчинд холболт болон TLS гарын үсэг тохиролцох үйлдлийг тухайн цөм дээр боловсруулдаг бөгөөд урсгалуудын хооронд төлөв хуваалцдаггүй.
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

Мөн шууд ажиллуулж болно:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Нийт сонголтууд

- `--host <HOST>`: PostgreSQL / anydbd хаяг, анхдагч нь `127.0.0.1`
- `--port <PORT>`: порт, анхдагч нь `5432`
- `--user <USER>`: нэвтрэх дүр, `role@org` хэлбэрээр бичиж болно
- `--password <PASSWORD>`: нууц үг; өгөөгүй бол `PGPASSWORD`-аас уншина
- `--database <DATABASE>`: зорилтот өгөгдлийн сан
- `--org <ORG>`: сессийн байгууллага; энэ нь `role@org` дахь байгууллагаас илүү тэргүүлэх ач холбогдолтой
- `--keyspace-prefix <PREFIX>`: бүх хөдөлгүүрт нийтлэг түлхүүрийн огторгуйн угтвар, анхдагч нь `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: явсан текстийн дамжуулалтыг албадан ашиглаж, `sslmode`-ыг үл тоомсорлоно
- `--format <FORMAT>`: `table`, `json`, `csv`; анхдагч нь `table`
- `--config <PATH>`: `.nt` тохиргооны файлыг уншина

Ил тодорхой өгсөн `--keyspace-prefix` нь `keyspace` эхлүүлэх параметр болгон anydbd-д дамжуулагдана.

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

Тохируулсан түлхүүрийн огторгуйн угтвар болон сонгосон хөдөлгүүрийг (`--engine`) мэдээлж, `pg` идэвхтэй үед PostgreSQL портын тодорхой текстэн холболт болон `SSLRequest`-ийн хариуг шалгана. `--engine`-ийн утга буруу, PostgreSQL-ийн шалгалт бүтэлгүйтсэн эсвэл хугацаа хэтэрсэн, эсвэл шаардсан TLS татгалзсан тохиолдолд тэгээс өөр гаралтын код буцаана; бүрэн оношилгооны гаралт гэсэн хэдий ч үүснэ.

## TLS-тэй холбоотой тайлбар

- `disable`: Зөвхөн тодорхой `StartupMessage`-ийг илгэнэ.
- `allow`: Эхлээд тодорхой `StartupMessage`-ийг илгэнэ; сервер татгалзвал (жишээлбэл `28000` буцаавал) дахин холбогдож, `SSLRequest`-ээр TLS руу шилжинэ. libpq-ийн ажиллагаатай адил.
- `prefer`: Эхлээд `SSLRequest`-ийг илгэнэ; сервер хүлээн авбал TLS руу шилжинэ, татгалзвал эсвэл TLS гарын үсэг солилцоо бүтэлгүйтвэл тодорхой холболт руу буцна.
- `require`: TLS руу заавал шилжих ёстой, гэхдээ гэрчилгээг шалгахгүй (libpq-ийн утгатай адил).
- `verify-ca`: Гэрчилгээний гинжин хэлхээг шалгана, харин хостын нэрийг шалгахгүй; `verify-full`: Гэрчилгээний гинжин хэлхээ болон хостын нэрийг хоёуланг нь шалгана. Эхлээд `SSL_CERT_FILE`-ээс үндсэн гэрчилгээг уншина; олдволгүй бол түгээмэл системийн гэрчилгээний багцуудыг (Debian, RHEL, Alpine болон бусад зам) дараалан туршиж, эцэст нь `SSL_CERT_DIR` хавтас руу буцна.

## Мэдэгдэж буй хязгаарлалтууд

- `repl slot-status` нь `pg_replication_slots` дахь анхны LSN-ийг гаргана; `pgoutput` болон репликацийн усны түвшний эцсээс эцэс хүртэлх саатлыг серверийн репликацийн ажиллагааг шууд асууж тодорхойлох шаардлагатай.
- `doctor` нь зангилааны хүртээмж, TLS тохиролцоо болон хөдөлгүүрийн асаах-унтраах тохиргоог шалгадаг бөгөөд хүснэгтийн түвшний хэсэгчилсэн тархалтын мэдээлэл өгдөггүй.

## Тестүүд

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Тестийн хамрах хүрээ:

- `clap_args`-ийн задлан, `serde_nt` тохиргооны давуу эрх, `--sslmode` / `--no-tls` болон `role@org` зорилтын формат.
- SQL үүсгэх, хугацаа задлан, JSON/CSV форматчлал болон хэш-блокчлолын логик.
- `pg/net` сонсогчид суурилсан хөнгөн PG Wire дуурайлтын хариулагч: тодорхой болон SCRAM-SHA-256 баталгаажуулалтыг дэмжинэ, `shell -c`, `billing current`, `org create` DDL-ийн шууд дамжуулалтын баталгаажуулалт болон `42501`-ийн шууд дамжуулалтыг дэмжинэ.
- `sslmode=allow` нь тодорхой холболт `28000` алдаагаар татгалзсан тохиолдолд дахин холбогдож, TLS руу шилжинэ; `hash_page` алдаа гарсан ч холболтыг дахин ашиглаж болно.
- PostgreSQL TCP болон `SSLRequest` төгсгөлийн цэгийг дуурайлган, порт хүрэх боломжгүй эсвэл шаардсан TLS татгалзсан үед `doctor` тэгээс өөр гаралтын код буцаах эсэхийг баталгаажуулна.
