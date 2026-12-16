# anydb_cli

Is é `anydb` an pointe iontrála aonfhoirmeach líne-ordaithe do anydb: is cliaint idirghníomhach glan-Rust do PostgreSQL v3 é, agus is uirlis oibríochtaí aon-iodhail é d'eagraíochtaí, bunacharí sonraí, rólanna, atáirgthe, agus táillíochta. `anydb` is ainm don bhinéad, `anydb_cli` is ainm don chreat, agus seachnaíonn sé go diongbháilte bheith ag brath ar `app/embed` ionas gur féidir é a thógáil go comhthráthach leis an innill ionsuite.

Atáirgeann an tsraith phrótacail go díreach an fhrámú agus an t-iompar TLS ó [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), agus na pacáistí tosaithe, SCRAM-SHA-256, `RowDescription`, agus códú/díchódú `DataRow` ó [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Rochtanaítear ar na horduithe spáis-eochrach agus sláinte-triail trí API v2 HTTP PD agus ní gá an rún oibre cliainnte TiKV a thosú.

## Gnéithe

- Ar rún oibre `hio` aon-chroí, déantar nascanna, TLS, agus iarratais PD HTTP uile a láimhseáil ar an gcroí reatha, gan staid roinnte idir snáithíní.
- Láimhseálann `clap_args` anailís na líne-ordaithe agus tacaíonn sé le `--version` / `--help` uathoibríoch; tá leathanach cabhra dírithe ag gach fo-ordú.
- Léann `serde_nt` cumraíocht NestedText; tá an tosaíocht socraithe mar: líne-ordaithe > athróga timpeallachta > `.nt` > réamhshocruithe.
- Tacaíonn fíordheimhniú le téacs soiléir, MD5, agus SCRAM-SHA-256 (RFC 5802 / 7677).
- Rialaíonn `--sslmode disable|allow|prefer|require|verify-ca|verify-full` agus `--no-tls` slándáil an iompair; is é `--no-tls` an tosaíocht is airde.
- Aschuirtear torthaí go haonfhoirmeach mar tháblaí comhlinneacha, CSV, nó JSON; i JSON, coinníonn slánuimhreacha, uimhreacha snámhphointe, agus booleanna a gcineálacha dúchasacha, agus eisítear gach luach eile mar shreang.
- Nuair a thugann an freastalaí `42501` ar ais, téann an próiseas as le cód neamh-nialasach agus priontálann sé TASCÁIL inúsáidte.

## Tógáil agus Rith

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Is féidir leat é a rith go díreach freisin:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Roghanna Domhanda

| Rogha | Cur síos |
| --- | --- |
| `--host <HOST>` | Seoladh PostgreSQL / anydbd, réamhshocraithe `127.0.0.1` |
| `--port <PORT>` | Port, réamhshocraithe `5432` |
| `--user <USER>` | Ról logála isteach, ar féidir é a scríobh mar `role@org` |
| `--password <PASSWORD>` | Focal faire; mura soláthraítear é, léann sé `PGPASSWORD` |
| `--database <DATABASE>` | Bunachar sonraí spriocdhírithe |
| `--org <ORG>` | Eagraíocht an seisiúin; tá tosaíocht aige ar an eagraíocht i `role@org` |
| `--keyspace-prefix <PREFIX>` | Réimír spáis-eochrach API v2, réamhshocraithe `anydb` |
| `--pd <PD>` | Seoladh PD HTTP, réamhshocraithe `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Fórsaigh téacs soiléir, ag neamhaird `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; `table` mar rogha réamhshocraithe |
| `--config <PATH>` | Léann comhad cumraíochta `.nt` |

Seoltar `--keyspace-prefix` a sholáthraítear go sainráite go anydbd mar pharaiméadar tosaithe `keyspace`, agus úsáidtear ag an am céanna é ag na fo-orduithe `keyspace` / `doctor` chun rochtain a fháil ar an API v2 do PD.

Tá an rútaíocht logála ag teacht le `pg/server`:

1. Cuirtear `--org` in iúl trí pharaiméadar tosaithe `org` agus `options=-c org=...`.
2. Cuirtear an t-ainm ról chomhpháirteach `--user role@org` in iúl go díreach don fhreastalaí chun é a réiteach.
3. Úsáideann SNI TLS an paraiméadar `--host`; nuair a sháraíonn teastas an coinbhinsiún `<org>.domain`, déanann an freastalaí an org a réiteach ón lipéad is clí.

## Comhaid Chumraíochta

Sampla cumraíochta NestedText:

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

Feidhmíonn `default_org_timeout` mar rogha chúltaca do `statement_timeout` ach amháin nuair nach soláthraítear aon pharaiméadair ama go sainráite in `org create` / `org set-timeout`. Ní chuireann an CLI srian domhanda daingean i bhfeidhm; is é an teorainn éifeachtach an luach neamh-nialasach is lú ar fud sraitheanna an org, an bhunachar sonraí, an ról agus an seisiún.

## Fo-orduithe

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Is féidir `-c` a athúsáid. I mód idirghníomhach, críochnaíonn ráitis ag `;`, agus críochnaíonn `\q`, `quit`, nó `exit` an seisiún. Déantar anailís ar `RowDescription` agus `DataRow` go díreach ag an gciseal prótacail; bailíonn mód an tábla na rónna chun leitheada na gcolún a ríomh; tacaítear le CSV / JSON freisin.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Déanann `load` luchtú amháin mar rogha réamhshocraithe; mura bhfuil an keyspace ann, cuir `--auto-create` leis chun iarratas `POST /pd/api/v2/keyspaces` a thógáil. Filleadh cód éirí as neamh-nialasach ó `state` nuair nach é `ENABLED` an staid.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

Feidhmíonn `org use` an t-ordú `SET anydb.org` sa seisiún reatha agus ní fhanann sé i bhfeidhm tar éir don phróiseas éirí as; ba cheart do na horduithe ina dhiaidh sin `--org acme` a sheoladh go sainráite.

Tacaíonn paraiméadair an ama teorann leis na suifí `ms`, `s`, `m`, `h`, agus `d`, agus gineann siad `CREATE ORG ... WITH (...)` nó `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Nuair a sháraíonn `SET` uasteorainn reatha an org nó nuair a chuireann sé uasteorainn inmheánach den org ar `0`, seolann an freastalaí `42501`; taispeánann an CLI é mar atá agus mholann sé an luach a ísliú nó teagmháil a dhéanamh le `OrgAdmin`. Cúngaíonn `RESET` le go bhfaigheann an sraithe iníonach an uasteorainn org arís.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Stóráiltear rólanna in `SYS_META_ROLE` (tábla fisiciúil 14) agus tá siad scartha de réir org; ní fheictear ról leis an ainm céanna in organna eile. Tá `--conn-limit` agus na huasteorainn ama teorann srianta ag uasteorainn an org freisin.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Déanann `verify-sync` pagánú seite eochair trí `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), agus ríomhaíonn sé hasc XOF chinntitheach 256-bit (`ihash`) go sruthaitheach, rón ar rón, le cuimhne O(1). I ngach bloc, déantar comparáid idir líon na rón agus an hasc; ar an gcéad éagsúlacht, nochtar líon na rón a deimhníodh agus seoltar cód éalaithe neamh-nialasach. Cuirtear `--sslmode` / `--no-tls` i bhfeidhm ar an dá cheann ag an am céanna.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Ceisteanna léite-amháin ar `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, agus `pg_billing_usage_daily`. Nuair is `table` é an formáid dhomhanda, téann `export` ar ais go CSV go huathoibríoch; bain úsáid as `--format json` chun é a easpórtáil mar JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Déanann sé seiceáil seicheamhach ar leagan PD, ar stádas spás-eochrach API v2, ar líon na Réigiún, ar liosta na Stóras (lena n-áirítear `slow_score` má chuireann PD ar fáil é), agus ar nascacht téacsghnáth in éineacht le freagra `SSLRequest` ar phort PostgreSQL. Filleann sé cód ascair neamh-nialasach nuair a theipeann ar thástálacha PD, TiKV (líon na Réigiún nó stádas na Stóras), nó PostgreSQL, nó nuair atá spás-eochrach ar iarraidh nó díghníomhachtaithe, nuair atá Stóras as líne nó faoi thalamh, nó nuair a sháraíonn `slow_score` 1; táirgtear an t-iomlán aschur diagnóiseach fós.

## Nótaí TLS

- `disable`: Seolann `StartupMessage` téacsghnáth amháin.
- `allow`: Seolann `StartupMessage` téacsghnáth ar dtús; má dhiúltaíonn an freastalaí dó (m.sh., `28000`), déanann sé athnasctha agus uasghráduithe go TLS trí `SSLRequest`. Comhsheasmhach le libpq.
- `prefer`: Seolann `SSLRequest` ar dtús; uasghrádaíonn go TLS má ghlacann an freastalaí leis, agus filltear ar théacsghnáth má dhiúltaítear nó má theipeann ar an lámhach.
- `require`: Tá uasghrádú TLS éigeantach, ach ní dhéantar an teastas a bhailíochtú (comhsheasmhach le seantachas libpq).
- `verify-ca`: Bailíochtaíonn an tslabhra teastais ach ní bhailíochtaíonn an t-ainm host; `verify-full`: bailíochtaíonn an tslabhra agus an t-ainm host araon. Léitear an teastas fréamhach ó `SSL_CERT_FILE` ar dtús; mura bhfuil sé ann, scrúdaítear na buidíní córais coitianta (Debian, RHEL, Alpine, agus bealaí eile) go seicheamhach, le filleadh deiridh ar an gcumhachtaíocht `SSL_CERT_DIR`.

## Teorainneacha ar aithint

- `repl slot-status`: taispeánann sé an LSN bhunúsach ó `pg_replication_slots`; teastaíonn nasc díreach le rith-áitiúil TiKV/CDC le haghaidh moill deiridh-deiridh `pgoutput` agus `ResolvedTs` TiKV, rud nach ndéanann an CLI seo a bhunú.
- `doctor`: tuairiscíonn sé PD, spás-eochrach, líon iomlán na Réigiún, sláinte na Stóras (lena n-áirítear an `slow_score` a nochtann PD), agus inrochtaineacht phort PG; teastaíonn comhéadan staitisticí PD breise le haghaidh dáileadh Réigiún in aghaidh an táibléid agus braite pointe te.

## Tástálacha

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Clúdach tástála:

- anailís `clap_args`, tosaíocht socrúcháin `serde_nt`, `--sslmode` / `--no-tls`, agus formáidiú sprioc `role@org`.
- giniúint SQL, anailís mhaoinithe, formáidiú JSON/CSV, agus loighic roinnte hash.
- freagróir éadrom bréige PG Wire atá bunaithe ar éisteoir `pg/net`: fíordheimhniú téacsghnáth agus SCRAM-SHA-256, `shell -c`, `billing current`, bailíochtú DDL `org create` ar bhonn pasfhreastail, agus pasfhreastal `42501`.
- `sslmode=allow`: déanann sé athnasctha agus uasghrádú go TLS tar éis diúltú téacsghnáth le `28000`; fanann an nasc in-athúsáid tar éhise earráid `hash_page`.
- Similíonn sé pointí críche PD agus PG chun a fhíorú an bhfillfidh `doctor` le cód éalaithe neamh-nialasach nuair a bhíonn Stór as líne nó róthrom, nuair nach bhfuil líon na Réigiún ar fáil, nó nuair a dhiúltaítear don TLS riachtanach.
