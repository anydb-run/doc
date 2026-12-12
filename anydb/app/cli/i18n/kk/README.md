# anydb_cli

`anydb` — anydb жүйесінің бірыңғай командалық жол кіру нүктесі: ол таза Rust тілінде жасалған PostgreSQL v3 интерактивті клиенті де, тенанттарды, дерекқорларды, рөлдерді, репликацияны және ақы алу жүйесін басқаратын кешенді операциялық құрал да. Бинарлық файлдың атауы — `anydb`, crate атауы — `anydb_cli`; ол әдейі `app/embed`-ке тәуелді емес, сондықтан кірістірілген қозғалтқышпен қатар құрастырылуы мүмкін.

Хаттама қабаты [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) модулінің кадрларға бөлу және TLS арқылы жіберу механизмдерін, ал [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) модулінің іске қосу пакеттері, SCRAM-SHA-256, `RowDescription` және `DataRow` кодтау/кодтан шығару механизмдерін тікелей пайдаланады. keyspace және тексеру командалары PD HTTP API v2 арқылы қолжетімді болғандықтан, TiKV клиентінің жұмыс ортасын іске қосу қажет емес.

## Мүмкіндіктер

- Бір ядролы `hio` жұмыс ортасында қосылымдар, TLS және PD HTTP сұраулары сол ядро аясында орындалады, ядролар арасында ортақ күй бөліспейді.
- `clap_args` командалық жолды талдауға жауап береді және `--version` / `--help` параметрлерін автоматты түрде қолдайды; әрбір қосалқы команданың жеке көмек парағы бар.
- `serde_nt` NestedText конфигурациясын оқиды; басымдық реті қатаң белгіленген: командалық жол > орта айнымалылары > `.nt` > қалыпты мәндер.
- Аутентификация cleartext, MD5 және SCRAM-SHA-256 (RFC 5802 / 7677) режимдерін қолдайды.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` және `--no-tls` параметрлері беріліс қауіпсіздігін басқарады; `--no-tls` ең жоғары басымдыққа ие.
- Нәтижелер бірыңғай форматта — жинақталған кесте, CSV немесе JSON түрінде шығарылады; JSON ішінде бүтін сандар, жүздік сандар және булеу мәндері өз түрлерін сақтайды, ал қалғандары жол ретінде шығарылады.
- Сервер `42501` қатесін қайтарса, процесс нөлден өзге шығу кодымен аяқталады және орындауға болатын HINT хабарламасын басып шығарады.

## Құрастыру және іске қосу

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Сондай-ақ тікелей іске қосуға болады:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Жалпы параметрлер

| Параметр | Сипаттамасы |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd мекенжайы, қалыпты мәні — `127.0.0.1` |
| `--port <PORT>` | Порт, қалыпты мәні — `5432` |
| `--user <USER>` | Кіру рөлі; `role@tenant` түрінде жазуға болады |
| `--password <PASSWORD>` | Құпиясөз; көрсетілмесе, `PGPASSWORD` айнымалысынан оқылады |
| `--database <DATABASE>` | Мақсатты дерекқор |
| `--tenant <TENANT>` | Сессия тенанты; `role@tenant` ішіндегі тенанттан басым түседі |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace префиксі, қалыпты мәні — `anydb` |
| `--pd <PD>` | PD HTTP мекенжайы, қалыпты мәні — `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Ашық мәтінді берілісті міндеттейді және `sslmode` параметрін елемейді |
| `--format <FORMAT>` | `table`, `json`, `csv`, қалыпты мәні — `table` |
| `--config <PATH>` | `.nt` конфигурация файлын оқиды |

Анық көрсетілген `--keyspace-prefix` іске қосу параметрі ретінде anydbd-ке `keyspace` мәнімен жіберіледі әрі `keyspace` / `doctor` қосалқы командаларының PD API v2-ге қолдануына да беріледі.

Кіру бағыттауы `pg/server` модулімен үйлесімді:

1. `--tenant` іске қосу параметрі `tenant` және `options=-c tenant=...` арқылы беріледі.
2. `--user role@tenant` біріктірілген рөл атауын тікелей серверге талдауға тапсырады.
3. TLS SNI үшін `--host` пайдаланылады; сертификаттар `<tenant>.domain` келісімі бойынша қайта жазылғанда, сервер тенантты ең сол жақтағы таңба арқылы анықтайды.

## Конфигурация файлдары

NestedText конфигурациясының мысалы:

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

`default_tenant_timeout` тек `tenant create` / `tenant set-timeout` командаларында ешқандай таймер параметрі анық берілмеген кезде ғана `statement_timeout` үшін қосалқы мән ретінде қолданылады. CLI ешқандай жалпы қатаң шектеу енгізбейді; соңғы шектеу тенант, дерекқор, рөл және сессия деңгейлеріндегі нөлден өзге мәндердің ең кішісінен алынады.

## Қосалқы командалар

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` параметрін бірнеше рет қолдануға болады. Интерактивті режимде сөйлемдер `;` белгісімен аяқталады, ал `\q`, `quit` немесе `exit` арқылы шығуға болады. `RowDescription` және `DataRow` хаттама қабатында тікелей талданады, ал кесте режимі бағандар енін есептеу үшін жолдарды жинайды; CSV / JSON да қолдау табу етеді.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` әдетте тек жүктейді; параметр берілмесе, `--auto-create` қосылып, `POST /pd/api/v2/keyspaces` сұрауы орындалады. `state` күйі `ENABLED` болмаса, процесс нөлден өзге шығу кодын қайтарады.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` қазіргі сессияда `SET anydb.tenant` командасын орындайды, бірақ процесс аяқталғаннан кейін өзгеріс сақталмайды; кейінгі командаларда `--tenant acme` параметрін анық көрсету қажет.

Таймер параметрлері `ms`, `s`, `m`, `h`, `d` қосымшаларын қолдайды және `CREATE TENANT ... WITH (...)` немесе `ALTER TENANT ... SET (...)` сөйлемдерін құрайды.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` қазіргі тенант шегінен асып кетсе немесе тенант ішіндегі шектеуді `0`-ге теңестірсе, сервер `42501` қатесін қайтарады; CLI оны өзгеріссіз көрсетіп, мәнді төмендетуді немесе `TenantAdmin`-ге хабарласуды ұсынады. `RESET` қосалқы деңгейлерге тенант шегін қайтадан мұра етуге мүмкіндік береді.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Рөлдер `SYS_META_ROLE` (физикалық кесте 14) ішінде сақталады және тенанттар бойынша оқшауланады; бірдей атаудағы рөлдер басқа тенанттарда көрінбейді. `--conn-limit` және таймер шектеулері де тенант деңгейіндегі ең жоғары шектермен шектеледі.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` пәрмені `ORDER BY <pk>` бойынша keyset парақтауды (бөліктік беттеуді) орындайды (`WHERE (pk...) > (last_pk...)`), әр жолды ағындық режимде қарай отырып, 256 биттік детерминирленген XOF хэшін (`ihash`) есептейді; жадтың қолданылуы — O(1). Әр блок үшін жолдар саны мен хэш мәні салыстырылады: алғашқы сәйкестіксіздік табылған кезде тексерілген жолдар саны шығарылып, нөлден өзге шығу коды қайтарылады. `--sslmode` / `--no-tls` екі жаққа да бір мезгілде әсер етеді.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Тек оқуға арналған сұраулар: `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` және `pg_billing_usage_daily`. Жалпы формат `table` болғанда `export` автоматты түрде CSV-ға ауысады; JSON форматта экспорттау үшін `--format json` қолдануға болады.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Кезекпен PD нұсқасы, API v2 keyspace күйі, Region саны, Store тізімі (PD ұсынған жағдайда `slow_score` мәнін де қоса), сондай-ақ PostgreSQL портына ашық мәтіндік қол жеткізу мен `SSLRequest` жауабы тексеріледі. PD, TiKV (Region саны немесе Store күйі) немесе PostgreSQL зерттеуі сәтсіз болса, сонымен қатар keyspace жоқ немесе қосылмаған болса, Store офлайн болса, tombstone белгісі қойылған болса немесе `slow_score` мәні 1-ден жоғары болса — нөлден өзге шығу коды қайтарылады; алайда диагностикалық нәтижелер толық көлемде шығарылады.

## TLS туралы түсіндірме

- `disable`: тек ашық мәтінді `StartupMessage` жібереді.
- `allow`: алдымен ашық мәтінді `StartupMessage` жібереді; сервер қабылдамаса (мысалы, `28000` қатесімен), қайта қосылып, `SSLRequest` арқылы TLS деңгейіне көтереді. libpq-мен сәйкес.
- `prefer`: алдымен `SSLRequest` жібереді; сервер қабылдаған жағдайда TLS-ке көтеріледі, ал қабылдамаса немесе қол алысу (handshake) сәтсіз болса — ашық мәтінге қайта оралады.
- `require`: TLS деңгейіне көтеру міндетті, бірақ сертификат тексерілмейді (libpq мағынасымен сәйкес).
- `verify-ca`: сертификаттар тізбегін тексереді, бірақ хост атауын тексермейді; `verify-full`: сертификаттар тізбегі мен хост атауын бірдей тексереді. Тамыр сертификат алдымен `SSL_CERT_FILE` жолынан оқылған; ол табылмаса, кең таралған жүйелік пакеттердің жолдары кезекпен тексеріледі (Debian, RHEL, Alpine т.б.), соңында `SSL_CERT_DIR` каталогына ауысылады.

## Белгілі шектеулер

- `repl slot-status` пәрмені `pg_replication_slots` дерекқорының бастапқы (raw) LSN мәнін шығарады; `pgoutput`-тың ұштан-ұшқа кідірісін және TiKV-тің `ResolvedTs` мәнін анықтау үшін TiKV/CDC іске қосылуына тікелей қосылу қажет, ал бұл CLI мұндай қосылымды жасамайды.
- `doctor` пәрмені PD, keyspace, Region жалпы саны, Store денсаулығы (PD ашқан `slow_score` мәнін де қоса) және PG портына қол жеткізу мүмкіндігі туралы ақпарат береді; кестелер бойынша Region таралуы мен ыстық нүктелерді анықтау үшін қосымша PD статистикалық интерфейс қажет.

## Сынақтар

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Сынақтардың қамту аясы:

- `clap_args` талдауы, `serde_nt` конфигурациясының басымдық тәртібі, `--sslmode` / `--no-tls` және `role@tenant` нысананы форматтау.
- SQL құру, уақыт аралығын талдау, JSON/CSV форматтау және хэшті блоктарға бөлу логикасы.
- `pg/net` тыңдаушысы негізінде құрылған жеңіл mock PG Wire жауап берушісі: ашық мәтіндік және SCRAM-SHA-256 аутентификациясы, `shell -c`, `billing current`, `tenant create` DDL-дің түпнұсқа күйінде тексерілуі, сондай-ақ `42501` арқылы деректерді тікелей өткізу.
- `sslmode=allow` режимінде ашық мәтіндік қосылым `28000` қатесімен қабылданбаса, қайта қосылып, TLS деңгейіне көтеріледі; `hash_page` қатесі болғаннан кейін де қосылымды қайта пайдалануға болады.
- PD және PG нүктелері модельденіп, офлайн немесе ауыр жүктемедегі Store, Region санының жоқтығы, міндетті TLS-тің қабылданбауы кезінде `doctor` нөлден өзге шығу кодын қайтаратыны расталады.
