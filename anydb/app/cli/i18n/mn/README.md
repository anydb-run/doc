# anydb_cli

`anydb` нь anydb-ийн нэгдсэн командын мөрийн оролтын цэг юм: энэ нь PostgreSQL v3-д зориулсан цэвэр Rust-аар бичигдсэн харилцан адилгүй клиент төдийгүй байгууллага, өгөгдлийн сан, дүр, репликац, тооцоо-төлбөрийн ажиллагааг гүйцэтгэх нэг цэгийн хэрэгсэл юм. Гүйцэтгэх файл нь `anydb`, crate-ийн нэр нь `anydb_cli` бөгөөд embedded engine-тэй зэрэгцүүлэн бүтээх боломжтой байлгахын тулд зориуд `app/embed`-ээс хамаарахаас зайлсхийсэн.

Протоколын давхарга нь [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)-ийн фрейминг болон TLS дамжуулалтыг, мөн [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)-ийн эхлэлийн пакетууд, SCRAM-SHA-256, `RowDescription` болон `DataRow`-ийн кодлол/шифрлэлтийг шууд дахин ашигладаг. Keyspace болон эрүүл мэндийн шалгалтын командуудыг PD HTTP API v2-аар дамжуулан хандах бөгөөд TiKV клиентийн runtime-ыг эхлүүлэх шаардлагагүй.

## Онцлогууд

- Нэг цөмт `hio` runtime дээр холболт, TLS болон PD HTTP хүсэлтүүдийг бүгдийг нь одоогийн цөм дээр боловсруулж, урсгалуудын хооронд хуваалцсан төлөв байхгүй.
- `clap_args` нь командын мөрийн задлалыг хариуцдаг бөгөөд `--version` / `--help`-ийг автоматаар дэмждэг; дэд команд бүр өөрийн гэсэн тусламжийн хуудастай.
- `serde_nt` нь NestedText тохиргоог уншдаг; давуу эрэмбэ нь командын мөр > орчны хувьсагчид > `.nt` > анхдагч утгууд гэж тогтоосон.
- Нэвтрэх баталгаажуулалт нь цэвэр текст, MD5 болон SCRAM-SHA-256-ийг (RFC 5802 / 7677) дэмждэг.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` болон `--no-tls` нь дамжуулалтын аюулгүй байдлыг тохируулна; `--no-tls` хамгийн өндөр давуу эрэмбэтэй.
- Үр дүнг жигд хүснэгт, CSV эсвэл JSON хэлбэрээр нэгдмэл гаргана; JSON дотор бүхэл тоо, хөвөгч цэгийн тоо болон бул утгууд анхны төрлөө хадгална, харин бусад бүх утгыг мөр хэлбэрээр гаргана.
- Серверээс `42501` буцаагдвал процесс тэгээс өөр дуусгалт кодоор дуусаж, ажиллагаатай HINT-ийг хэвлэнэ.

## Бүтээх ба ажиллуулах

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Мөн шууд ажиллуулах боломжтой:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Нийт сонголтууд

| Сонголт | Тайлбар |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd хаяг, анхдагч `127.0.0.1` |
| `--port <PORT>` | Порт, анхдагч `5432` |
| `--user <USER>` | Нэвтрэх дүр, `role@org` хэлбэрээр бичиж болно |
| `--password <PASSWORD>` | Нууц үг; өгөөгүй бол `PGPASSWORD`-аас уншина |
| `--database <DATABASE>` | Бай болгох өгөгдлийн сан |
| `--org <ORG>` | Сессийн байгууллага; `role@org`
| `--keyspace-prefix <PREFIX>` | API v2-ийн keyspace префикс, анхдагч утга нь `anydb` |
| `--pd <PD>` | PD-ийн HTTP хаяг, анхдагч утга нь `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Тодорхой хэлээр холбогдохоор албадна, `sslmode`-г үл тоомсорлно |
| `--format <FORMAT>` | `table`, `json`, `csv`; анхдагч `table` |
| `--config <PATH>` | `.nt` тохиргооны файлыг уншина |

Ил тодорхой заасан `--keyspace-prefix` нь anydbd-д `keyspace` эхлэлийн параметр болгон илгээгдэх бөгөөд `keyspace` / `doctor` дэд командууд PD API v2-д хандахад зэрэгцээгээр ашиглагдана.

Нэвтрэх чиглүүлэлт нь `pg/server`-тэй нийцсэн:

1. `--org` нь `org` эхлэлийн параметр болон `options=-c org=...` аргаар дамжуулагдана.
2. `--user role@org` нь нийлмэл дүрслэлийн нэрийг серверт шууд дамжуулж шийдвэрлүүлдэг.
3. TLS SNI нь `--host`-ыг ашигладаг; гэрчилгээ нь `<org>.domain` уламжлалыг орлуулсан тохиолдолд сервер org-ыг хамгийн зүүн талын шошгоос шийдвэрлэнэ.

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

`default_org_timeout` нь зөвхөн `org create` / `org set-timeout`-д хугацааны параметр ил тодорхой заагаагүй үед л `statement_timeout`-ын нөөц утга болдог. CLI нь нийтлэг хатуу хязгаар тогтоодоггүй; үр дүнтэй хязгаар нь org, өгөгдлийн сан, дүр, сессийн түвшнүүд дэх тэгээс өөр хамгийн бага утга юм.

## Дэд командууд

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c`-г давтан ашиглаж болно. Харилцан үйлдлийн горимд мөрлөгүүд `;`-ээр дуусна, `\q`, `quit`, эсвэл `exit` нь сессийг дуусгана. `RowDescription` болон `DataRow`-ыг протоколын давхарга шууд задлах ба хүснэгтийн горим нь баганын өргөнийг тооцоолохын тулд мөрлөгүүдийг цуглуулна; CSV / JSON мөн дэмжигдэнэ.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` нь анхдагчаар зөвхөн ачаалал гүйцэтгэнэ; keyspace байхгүй бол `--auto-create` нэмж `POST /pd/api/v2/keyspaces` хүсэлт илгээнэ. `state` нь төлөв `ENABLED` биш бол тэгээс өөр гаралтын кодыг буцаана.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` нь одоогийн сешнд `SET anydb.org`-г гүйцэтгэдэг бөгөөд процесс дууссаны дараа хадгалагдахгүй; дараагийн командуудад `--org acme`-г илэрхий зааж өгөх ёстой.

Хугацаа дуусгах параметрүүд `ms`, `s`, `m`, `h`, `d` сүүл нэмэгдлүүдийг дэмжиж, `CREATE ORG ... WITH (...)` эсвэл `ALTER ORG ... SET (...)` үүсгэнэ.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` нь одоогийн org-ийн дээд хязгаарыг давбал эсвэл org доторх хязгаарыг `0` болгож тавивал сервер `42501` буцаана; CLI-ийн хувьд үүнийг хэвээр нь харуулж, утгыг бууруулах эсвэл `OrgAdmin`-тай холбогдохыг санал болгоно. `RESET` нь хүүхэд давхаргад org-ийн дээд хязгаарыг дахин өвлөхөд хүргэнэ.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Дүрүүд нь `SYS_META_ROLE`-д (физик хүснэгт 14) хадгалагдах бөгөөд org-оор тусгаарлагдана; ижил нэртэй дүр нь бусад org-д харагдахгүй. `--conn-limit` болон хугацааны дээд хязгаарууд мөн org-ийн дээд хязгаараар хязгаарлагдана.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` нь `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) ашиглан түлхүүрийн олонлогийн хуудаслалтыг гүйцэтгэж, мөр мөрөөр 256 битийн тогтоосон XOF хаш (`ihash`) урсгалыг O(1) ой санамжаар тооцоолно. Блок бүр мөрийн тоо болон хашыг харьцуулж, анхны зөрүү илэрвэл баталгаажсан мөрийн тоог гаргаж, тэгээс өөр гаралтын кодыг буцаана. `--sslmode` / `--no-tls` нь хоёр талд нэгэн зэрэг хэрэглэгдэнэ.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, `pg_billing_usage_daily` хүснэгтүүдээс зөвхөн унших асуултууд. Глобал формат `table` байх үед `export` автоматаар CSV рүү шилжинэ; JSON хэлбэрээр экспортлохын тулд `--format json` ашиглана.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Дарааллаар PD-ийн хувилбар, API v2-ийн keyspace-ийн төлөв, Region-ийн тоо, Store-ийн жагсаалтыг (PD-ээс `slow_score` өгөвөл багтааж), мөн PostgreSQL портын plaintext холболт болон `SSLRequest` хариуг шалгана. PD, TiKV (Region-ийн тоо эсвэл Store-ийн төлөв), эсвэл PostgreSQL-ийн шалгалт бүтэлгүйтэх, keyspace алга эсвэл идэвхгүй болсон, Store офлайн эсвэл tombstoned болсон, эсвэл `slow_score` 1-ээс хэтрэхэд тэгээс өөр гарах код буцаагдана; гэхдээ бүтэн онолын гаралт ямар ч тохиолдолд үйлдэгдэнэ.

## TLS-ийн тэмдэглэлүүд

- `disable`: Зөвхөн plaintext `StartupMessage` илгээнэ.
- `allow`: Эхлээд plaintext `StartupMessage` илгээнэ; сервер татгалзвал (жишээлбэл, `28000`), дахин холбогдож `SSLRequest`-ээр TLS руу шинэчилнэ. libpq-тай нийцнэ.
- `prefer`: Эхлээд `SSLRequest` илгээнэ; сервер хүлээн зөвшөөрвөл TLS руу шинэчилнэ, татгалзсан эсвэл гарын үсгийн хэлэлцээр бүтэлгүйтвэл plaintext руу буцаана.
- `require`: TLS руу шинэглэх нь заавал шаардлагатай, гэхдээ гэрчилгээг баталгаажуулахгүй (libpq-ийн семантиктай нийцнэ).
- `verify-ca`: Гэрчилгээний гинжин хэлхээг баталгаажуулна, харин хост нэрийг баталгаажуулахгүй; `verify-full`: гинжин хэлхээ болон хост нэрийг хоёуланг нь баталгаажуулна. Root гэрчилгээг эхлээд `SSL_CERT_FILE`-ээс уншдаг; тийм биш бол нийтлэг системийн багцуудыг (Debian, RHEL, Alpine болон бусад зам) дарааллаар шалгаж, эцэст нь `SSL_CERT_DIR` директор руу буцна.

## Мэдэгдэж буй хязгаарлалтууд

- `repl slot-status` нь `pg_replication_slots`-оос ирсэн түүхий LSN-ийг гаргана; `pgoutput` болон TiKV `ResolvedTs`-ийн төгсгөлөөс төгсгөл хүртэлх саатлыг тооцохын тулд TiKV/CDC runtime руу шууд холболт шаардлагатай боловч энэ CLI түүнийг байгуулахгүй.
- `doctor` нь PD, keyspace, нийт Region-ийн тоо, Store-ийн эрүүл мэнд (PD-ээс илчлэгдсэн `slow_score`-ыг багтаан), мөн PG портын хүртээмжийг мэдээлнэ; хүснэгт бүрийн Region-ийн тархалт болон халуун цэгийг илрүүлэхэд нэмэлт PD статистикийн интерфейс шаардлагатай.

## Тестүүд

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Тестийн хамрах хүрээ:

- `clap_args`-ийн парсинг, `serde_nt` тохиргооны давуу эрх, `--sslmode` / `--no-tls`, болон `role@org` зорилтыг форматлах.
- SQL үүсгэх, хугацааг парсинг хийх, JSON/CSV форматуулалт, мөн хэш чангайлалтын логик.
- `pg/net` listener дээр үндэслэсэн хөнгөн хэмжээний загварчилсан PG Wire хариулагч: цэвэр текст болон SCRAM-SHA-256 баталгаажуулалт, `shell -c`, `billing current`, `org create` DDL дамжуулалтын баталгаажуулалт, мөн `42501` дамжуулалт.
- `sslmode=allow` нь plaintext-ийг `28000`-аар татгалзсаны дараа дахин холбогдож TLS руу шинэчилнэ; `hash_page` алдаа гарсны дараа ч холболт дахин ашиглагдах боломжтой хэвээр байна.
- PD болон PG endpoint-үүдийг загсварчилж, Store офлайн эсвэл ачаалал хэт их байх, Region тоо дутуу байх, эсвэл шаардлагатай TLS-ийг үл хүлээж авах үед `doctor` нь тэг бус гарал кодыг буцааж байгаа эсэхийг шалгана.
