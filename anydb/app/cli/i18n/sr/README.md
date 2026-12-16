# anydb_cli

`anydb` је уједињена командна улазна тачка за anydb: представља и интерактивни клијент написан искључиво у Rust-у за PostgreSQL v3 и свестрани оперативни алат за организације, базе података, улоге, репликацију и наплату. Извршна датотека назива се `anydb`, crate се назива `anydb_cli`, а намерно избегава зависност од `app/embed` како би се могла компилирати паралелно са уграђеним енџином.

Слој протокола директно поново користи формирање оквира и TLS транспорт из [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), као и пакете за покретање, SCRAM-SHA-256, `RowDescription` и кодирање/декодирање `DataRow` из [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Команде за keyspace и проверу здравља приступају се преко PD HTTP API v2 и не захтевају покретање TiKV клијентског рунтајма.

## Могућности

- На `hio` рунтајму са једним језгром, везе, TLS и PD HTTP захтеви сви се обрађују на текућем језгру, без заједничког стања између нити.
- `clap_args` обрађује парсирање аргумента командне линије и подржава аутоматско `--version` / `--help`; свака поткоманда има сопствену посвећену страницу са помоћу.
- `serde_nt` чита NestedText конфигурацију; редослед приоритета је фиксан: командна линија > променљиве окружења > `.nt` > подразумеване вредности.
- Аутентификација подржава обичан текст, MD5 и SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` и `--no-tls` контролишу безбедност транспорта; `--no-tls` има највиши приоритет.
- Резултати се доследно исписују као поравнате табеле, CSV или JSON; у JSON-у цели бројеви, бројеви са покретним зарезом и логичке вредности задржавају своје изворне типове, док се све остале вредности исписују као низови карактера.
- Када сервер врати `42501`, процес излази са кодом различитом од нуле и приказује практичан HINT.

## Компилација и покретање

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Такође можете да га покренете директно:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобалне опције

| Опција | Опис |
| --- | --- |
| `--host <HOST>` | Адреса PostgreSQL-а / anydbd-а, подразумевано `127.0.0.1` |
| `--port <PORT>` | Порт, подразумевано `5432` |
| `--user <USER>` | Улога за пријаву, која се може навести као `role@org` |
| `--password <PASSWORD>` | Лозинка; ако није наведена, чита се из `PGPASSWORD` |
| `--database <DATABASE>` | Циљна база података |
| `--org <ORG>` | Организација сесије; има предност над организацијом у `role@org` |
| `--keyspace-prefix <PREFIX>` | Префикс keyspace-а за API v2, подразумевано `anydb` |
| `--pd <PD>` | PD HTTP адреса, подразумевано `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Принудно користи нешифровану везу, занемарујући `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; подразумевано `table` |
| `--config <PATH>` | Учитава `.nt` датотеку конфигурације |

Експлицитно наведени `--keyspace-prefix` шаље се anydbd-у као почетни параметар `keyspace` и истовремено га користе потнаредбе `keyspace` / `doctor` за приступ PD API v2.

Усмеравање пријављивања усклађено је са `pg/server`:

1. `--org` се прослеђује преко почетног параметра `org` и `options=-c org=...`.
2. `--user role@org` директно прослеђује композитно име улоге серверу ради разрешавања.
3. TLS SNI користи `--host`; када сертификат превазилази конвенцију `<org>.domain`, сервер разрешава org из најлевије ознаке.

## Датотеке конфигурације

Пример конфигурације у формату NestedText:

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

`default_org_timeout` служи као резервна вредност за `statement_timeout` само када у `org create` / `org set-timeout` нису експлицитно наведени параметри временског ограничења. CLI не намеће глобалну тврду границу; ефективна граница је најмања ненулта вредност међу слојевима org, базе података, улоге и сесије.

## Потнаредбе

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` се може понављати. У интерактивном режиму, изјаве се завршавају на `;`, а `\q`, `quit` или `exit` прекидају сесију. `RowDescription` и `DataRow` директно обрађује слој протокола; табеларни режим прикупља редове ради израчунавања ширина колона; подржани су и CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` подразумевано обавља само учитавање; ако keyspace не постоји, додајте `--auto-create` да бисте послали захтев `POST /pd/api/v2/keyspaces`. `state` враћа ненули код изласка када стање није `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` у тренутној сесији извршава `SET anydb.org` и не задржава се након изласка процеса; наредне команде треба експлицитно да прослеђују `--org acme`.

Параметри за истека времена подржавају наставке `ms`, `s`, `m`, `h` и `d`, генеришући `CREATE ORG ... WITH (...)` или `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Када `SET` премаши тренутни лимит организације или подеси лимит унутар организације на `0`, сервер враћа `42501`; CLI га приказује без измена и предлаже смањење вредности или контакт са `OrgAdmin`. `RESET` доводи до тога да подслој поново наследи лимит организације.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Улоге се чувају у `SYS_META_ROLE` (физичка табела 14) и изоловане су по организацији; улога истог имена невидљива је у другим организацијама. `--conn-limit` и ограничења времена истека такође су ограничени горњим прагом организације.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` врши пагинацију скупа кључева помоћу `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), израчунавајући детерминистички XOF хеш од 256 бита (`ihash`) стриминг обрадом реда по ред, са меморијом O(1). Сваки блок пореди број редова и хеш; при првом неклапању приказује број верификованих редова и враћа код излаза различит од нуле. `--sslmode` / `--no-tls` примењују се истовремено на оба краја.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Упити само за читање против `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` и `pg_billing_usage_daily`. `export` аутоматски прелази на CSV када је глобални формат `table`; користите `--format json` за извоз у формату JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Последовално проверава верзију PD-а, стање keyspace-а API v2, број Region-а, списак Store-ова (укључујући `slow_score` ако га PD достави), као и повезаност у обичном тексту и одговор `SSLRequest` на PostgreSQL порту. Повраћа се код изласка различит од нуле када тестирања PD-а, TiKV-а (број Region-а или стање Store-а) или PostgreSQL-а не успеју, или када неки keyspace недостаје или је онемогућен, Store је ван мреже или је означен као уклоњен, или `slow_score` прелази 1; и даље се генерише комплетан дијагностички излаз.

## Напомене о TLS-у

- `disable`: Шаље само `StartupMessage` у обичном тексту.
- `allow`: Најпре шаље `StartupMessage` у обичном тексту; ако сервер одбије (нпр. `28000`), поново се повезује и надграђује везу на TLS преко `SSLRequest`. У складу са libpq.
- `prefer`: Најпре шаље `SSLRequest`; надграђује везу на TLS ако сервер прихвати, а враћа се на обичан текст ако буде одбијено или ако руковање не успее.
- `require`: Надградња на TLS је обавезна, али сертификат се не проверава (у складу са семантиком libpq).
- `verify-ca`: Проверава ланац сертификата, али не и име домаћина; `verify-full`: проверава и ланац и име домаћина. Коренски сертификат се најпре чита из `SSL_CERT_FILE`; у супротном, уобичајени системски скупови (Debian, RHEL, Alpine и други путеви) испитују се последовално, са коначном резервом од `SSL_CERT_DIR` директоријума.

## Позната ограничења

- `repl slot-status` приказује сирови LSN из `pg_replication_slots`; крај-до-крај кашњење за `pgoutput` и TiKV `ResolvedTs` захтева директну везу са TiKV/CDC рантаймом, коју овај CLI не успоставља.
- `doctor` пријављује PD, keyspace, укупан број Region-а, здравље Store-ова (укључујући `slow_score` који PD објављује) и доступност PG порта; расподела Region-а по табелама и откривање врућих тачака захтевају додатне PD статистичке интерфејсе.

## Тестови

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Обухват тестирања:

- Парсинг `clap_args`, приоритет конфигурације `serde_nt`, `--sslmode` / `--no-tls` и форматирање циља `role@org`.
- Генерисање SQL-а, парсинг трајања, форматирање JSON/CSV и логика хаш-груписања.
- Лаки mock PG Wire одговорник изграђен на `pg/net` слушалици: аутентификација у обичном тексту и SCRAM-SHA-256, `shell -c`, `billing current`, `org create` DDL прослеђивање и валидација, као и прослеђивање `42501`.
- `sslmode=allow` поново се повезује и надграђује везу на TLS након што се обичан текст одбије са `28000`; веза остаје употребљива након грешке `hash_page`.
- Симулира PD и PG крајње тачке како би се проверило да ли `doctor` враћа излазни код различит од нуле када је Store ван мреже или преоптерећен, када недостаје број региона или када је захтевани TLS одбијен.
