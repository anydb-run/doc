# anydb_cli

`anydb` — anydb жүйесіне арналған бірыңғай командалық жол кіру нүктесі: ол PostgreSQL v3 үшін таза Rust тілінде жазылған интерактивті клиент те, ұйымдарды, дерекқорларды, рөлдерді, репликацияны және ақы төлеуді басқаруға арналған кешенді құрал да. Бинарлық файлдың атауы — `anydb`, crate атауы — `anydb_cli`; ол `app/embed`-ке тәуелді болмауға әдейі бағыттайды, сондықтан енгізілген қозғалтқышпен қатар жинақталуы мүмкін.

Хаттамалық қабат [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) модулінің кадрлау және TLS тасымалдау механизмдерін, ал [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) модулінің іске қосу пакеттерін, SCRAM-SHA-256, `RowDescription` және `DataRow` кодтау/кодтан шығару механизмдерін тікелей қайта пайдаланады. Keyspace және денсаулықты тексеру командаларына PD HTTP API v2 арқылы кіріледі, сондықтан TiKV клиентінің жұмыс ортасын іске қосу қажет емес.

## Мүмкіндіктер

- Бір ядролы `hio` жұмыс ортасында қосылымдар, TLS және PD HTTP сұраулары барлығы қолданыстағы ядро арқылы өңделеді, ал жіптер арасында ортақ күй болмайды.
- `clap_args` командалық жолды талдауды қамтамасыз етіп, `--version` / `--help` параметрлерін автоматты түрде қолдайды; әрбір қосалқы команданың өзіне арналып жасалған көмек парағы бар.
- `serde_nt` NestedText конфигурациясын оқиды; басымдық реті тұрақты: командалық жол > орта айнымалылары > `.nt` > стандартты мәндер.
- Аутентификация ашық мәтінді, MD5 және SCRAM-SHA-256 (RFC 5802 / 7677) әдістерін қолдайды.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` және `--no-tls` тасымалдау қауіпсіздігін басқарады; `--no-tls` ең жоғары басымдыққа ие.
- Нәтижелер бірыңғай тәртіппен жүйеленген кестелер, CSV немесе JSON түрінде шығарылады; JSON форматында бүтін сандар, жүздік үтісті сандар және буле мәндері өздерінің бастапқы типтерін сақтайды, ал қалған барлық мәндер жол ретінде беріледі.
- Сервер `42501` қатесін қайтарған жағдайда, процесс нөлден өзгеше кодпен аяқталады және орындалуға болатын HINT хабарламасын басып шығарады.

## Жинақтау және іске қосу

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Сондай-ақ оны тікелей іске қосуға болады:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Жалпы параметрлер

| Параметр | Сипаттамасы |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd мекенжайы, стандартты мәні — `127.0.0.1` |
| `--port <PORT>` | Порт, стандартты мәні — `5432` |
| `--user <USER>` | Кіру рөлі; оны `role@org` түрінде жазуға болады |
| `--password <PASSWORD>` | Құпиясөз; егер берілмесе, `PGPASSWORD` айнымалысынан оқылады |
| `--database <DATABASE>` | Мақсатты дерекқор |
| `--org <ORG>` | Сессия ұйымы; `role@org` құрамындағы ұйымнан жоғарырақ басымдыққа ие |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace префиксі, стандартты мәні — `anydb` |
| `--pd <PD>` | PD HTTP мекенжайы, стандартты мәні — `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Ашық мәтінді мәжбүрлеп қолдану, `sslmode` елемейді |
| `--format <FORMAT>` | `table`, `json`, `csv`; әдепкі — `table` |
| `--config <PATH>` | `.nt` конфигурация файлынан оқиды |

Анық көрсетілген `--keyspace-prefix` anydbd-ге `keyspace` іске қосу параметрі ретінде жіберіледі және сонымен қатар `keyspace` / `doctor` қосалқы командаларымен PD API v2-ге қол жеткізу үшін қолданылады.

Кіру бағыттауы `pg/server`-мен үйлестірілген:

1. `--org` параметрі `org` іске қосу параметрі және `options=-c org=...` арқылы беріледі.
2. `--user role@org` біріктірілген рөл атауын шешу үшін серверге тікелей жібереді.
3. TLS SNI `--host` параметрін қолданады; сертификат `<org>.domain` дәстүрін бұзған жағдайда, сервер org-ты ең сол жақтағы белгінен анықтайды.

## Конфигурация файлдары

NestedText конфигурациясының мысалы:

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

`default_org_timeout` тек `org create` / `org set-timeout` командаларында уақыт шектеу параметрлері анық көрсетілмеген кезде ғана `statement_timeout` үшін қосымша мәнге айналады. CLI жалпы қатаң шектеу белгілемейді; нақты шектеу org, дерекқор, рөл және сессия деңгейлеріндегі нөлден өзгеше ең кіші мәнге тең болады.

## Қосалқы командалар

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` қайталануға болады. Интерактивті режимде сөйлемдер `;` белгісімен аяқталады, ал `\q`, `quit` немесе `exit` сессияны тоқтатады. `RowDescription` және `DataRow` хабарламалары протокол қабатында тікелей талданады; кесте режимі бағандар енін есептеу үшін жолдарды жинайды; CSV / JSON да қолдауланады.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` әдепкі бойынша тек жүктеу операциясын орындайды; keyspace жоқ болса, `POST /pd/api/v2/keyspaces` сұрауын жіберу үшін `--auto-create` қосыңыз. `state` күйі `ENABLED` болмаса, нөлден өзгеше шығу кодын қайтарады.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` қазіргі сессияда `SET anydb.org` командасын орындайды және процесс аяқталғаннан кейін сақталмайды; кейінгі командаларда `--org acme` параметрін анық көрсету қажет.

Уақыт шектеуі параметрлері `ms`, `s`, `m`, `h` және `d` соңғыларын қолдайды және `CREATE ORG ... WITH (...)` немесе `ALTER ORG ... SET (...)` генерациялайды.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` қазіргі org шегінен аса кетсе немесе org ішіндегі шекті `0`-ге теңдесе, сервер `42501` қатесін қайтарады; CLI оны өзгеріссіз көрсетіп, мәнді төмендетуді немесе `OrgAdmin`-мен байланысуға кеңес береді. `RESET` бала қабатқа org шегін қайта мұра етуді қамтамасыз етеді.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Рөлдер `SYS_META_ROLE`-де (физикалық кесте 14) сақталады және org бойынша оқшауланады; бірдей атаулы рөл басқа org-тарда көрінбейді. `--conn-limit` және уақыт шектеулері де org шегімен шектеледі.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` арқылы кілттер жиынының беттеуін орындайды (`WHERE (pk...) > (last_pk...)`), жол сайын 256 биттік детерминирленген XOF хэшін (`ihash`) O(1) жадымен ағынды түрде есептейді. Әр блок жолдар саны мен хэшті салыстырады; алғашқы сәйкессіздікте тексерілген жолдар саны шығарылып, нөлден өзге шығу коды қайтарылады. `--sslmode` / `--no-tls` екі жаққа да бір мезгілде қолданылады.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` және `pg_billing_usage_daily` кестелеріне қатысты тек оқуға арналған сұраулар. `export` жалпы формат `table` болғанда CSV-ге автоматты түрде ауысады; JSON түрінде экспорттау үшін `--format json` қолданыңыз.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ПД нұсқасын, API v2 кілттер кеңістігінің күйін, аймақтар санын, қоймалар тізімін (ПД ұсынған жағдайда `slow_score` көрсеткішін де қоса), сондай-ақ PostgreSQL портындағы жазба мәтіндік қосылымды және `SSLRequest` жауабын кезең-кезеңімен тексереді. ПД, TiKV (аймақтар саны немесе қоймалар күйі) немесе PostgreSQL тексерулері сәтсіз аяқталса, кілттер кеңістігі жоқ немесе өшірілген болса, қойма офлайн немесе жойылған болса, не `slow_score` 1-ден асса – нөлден өзгеше шығу коды қайтарылады; соған қарамастан толық диагностикалық шығыс бәрібір жасалады.

## TLS туралы ескертпелер

- `disable`: тек жазба мәтіндік `StartupMessage` жібереді.
- `allow`: алдымен жазба мәтіндік `StartupMessage` жібереді; егер сервер оны қабылдамаса (мысалы, `28000` қатесімен), қайта қосылып, `SSLRequest` арқылы TLS режиміне ауысады. libpq-мен үйлесімді.
- `prefer`: алдымен `SSLRequest` жібереді; сервер қабылдаған жағдайда TLS режиміне ауысады, ал қабылдамаса немесе қол айқастыру сәтсіз аяқталса жазба мәтіндік режимге қайта оралады.
- `require`: TLS режиміне ауысу міндетті, бірақ сертификат тексерілмейді (libpq семантикасымен үйлесімді).
- `verify-ca`: сертификаттар тізбегін тексереді, бірақ хост атауын тексермейді; `verify-full`: тізбек пен хост атауын екеуін де тексереді. Тамыр сертификат алдымен `SSL_CERT_FILE` орнынан оқылады; егер ол табылмаса, жиі қолданылатын жүйелік жиынтықтар (Debian, RHEL, Alpine және басқа жолдар) кезең-кезеңімен тексеріледі, ал соңғы ретке `SSL_CERT_DIR` каталогы қолданылады.

## Белгілі шектеулер

- `repl slot-status` `pg_replication_slots` деректерінен алынған кәдімгі LSN мәнін шығарады; `pgoutput` және TiKV `ResolvedTs` бойынша ұштан-ұшқа кідірісті анықтау TiKV/CDC жұмыс ортасына тікелей қосылымды талап етеді, ал бұл CLI мұндай қосылым жасамайды.
- `doctor` ПД, кілттер кеңістігі, аймақтардың жалпы саны, қоймалардың денсаулық күйі (ПД ұсынатын `slow_score` көрсеткішін қоса алғанда) және PG портына қол жеткізу мүмкіндігі туралы хабарлайды; кестелер бойынша аймақтардың таралуын және ыстық нүктелерді анықтау үшін ПД-ның қосымша статистикалық интерфейстері қажет.

## Сынақтар

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Сынақ қамтуы:

- `clap_args` парсингі, `serde_nt` конфигурациясының басымдықтары, `--sslmode` / `--no-tls` және `role@org` нысаналық форматтауы.
- SQL генерациясы, уақыт аралығын парсинг, JSON/CSV форматтау және хэштік бөліктерге бөлу логикасы.
- `pg/net` тыңдаушысы негізінде жасалған жеңіл PG Wire жауап берушісі: жазба мәтіндік және SCRAM-SHA-256 аутентификациясы, `shell -c`, `billing current`, `org create` DDL операцияларын тікелей өткізу арқылы тексеру және `42501` қатесін өткізу.
- `sslmode=allow` жазба мәтіндік қосылым `28000` қатесімен қабылданбағаннан кейін қайта қосылып, TLS режиміне ауысады; `hash_page` қатесінен кейін де қосылымды қайта пайдалануға болады.
- PD және PG нүктелерін модельдеп, Store офлайн немесе шамадан тыс жүктелген кезде, Region саны көрсетілмеген кезде немесе талап етілетін TLS қабылданбаған кезде `doctor` нөлден өзге шығу кодын қайтаратынын тексереді.
