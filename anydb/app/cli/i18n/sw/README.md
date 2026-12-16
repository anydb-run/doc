# anydb_cli

`anydb` ni sehemu ya kuingilia mstari wa amri iliyounganishwa kwa anydb: ni mteja mwingiliano wa Rust tupu kwa PostgreSQL v3 na pia zana ya kiungu ya uendeshaji kwa mashirika, hifadhidata, majukumu, uigaji, na malipo. Faili inayotekelezwa lina jina la `anydb`, crate ina jina la `anydb_cli`, na kwa makusudi halitegemei `app/embed` ili liweze kujengwa kwa wakati mmoja na injini iliyojengewa ndani.

Tabaka la itifaki linatumia moja kwa moja uundaji wa fremu na usafirishaji wa TLS kutoka [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), pamoja na pakiti za kuanzisha, SCRAM-SHA-256, `RowDescription`, na uundaji/utenganishaji wa `DataRow` kutoka [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Amri za nafasi ya ufunguo na ukaguzi wa afya hupatikana kupitia PD HTTP API v2 na hazihitaji kuanzisha mazingira ya uendeshaji ya mteja wa TiKV.

## Sifa

- Katika mazingira ya uendeshaji ya `hio` yenye kiini kimoja, viungio, TLS, na maombi ya PD HTTP vyote hudumishwa kwenye kiini kilichopo, bila hali yoyote ya pamoja kati ya nyuzi.
- `clap_args` hudhibiti uchanganuzi wa mstari wa amri na kutoa msaada wa kiotomatiki wa `--version` / `--help`; kila amri ndogo ina ukurasa wake maalumu wa msaada.
- `serde_nt` husoma usanidi wa NestedText; utaratibu wa kipaumbele ni mstari wa amri > vigezo vya mazingira > `.nt` > thamani za kawaida.
- Uthibitishaji unauwezesha maneno ya wazi, MD5, na SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` na `--no-tls` hudhibiti usalama wa usafirishaji; `--no-tls` ina kipaumbele cha juu zaidi.
- Matokeo hutolewa kwa namna ya kawaida kama meza zilizopangwa, CSV, au JSON; katika JSON, nambari kamili, nambari za nukta-sababu, na thamani za uaminifu hudumisha aina zao asili, huku thamani zote nyingine zikitolewa kama maneno.
- Wakati `42501` inarudishwa na seva, mchakato hutoka kwa msimbo usio sifuri na kuchapisha HINT inayoweza kufanyiwa hatua.

## Ujenzi na Uendeshaji

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Unaweza pia kuendesha moja kwa moja:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Chaguo za Jumla

| Chaguo | Maelezo |
| --- | --- |
| `--host <HOST>` | Anwani ya PostgreSQL / anydbd, kawaida `127.0.0.1` |
| `--port <PORT>` | Bandari, kawaida `5432` |
| `--user <USER>` | Jukumu la kuingia, ambalo linaweza kuandikwa kama `role@org` |
| `--password <PASSWORD>` | Maneno ya siri; yasiyotolewa, husoma `PGPASSWORD` |
| `--database <DATABASE>` | Hifadhidata inayolengwa |
| `--org <ORG>` | Shirika la kikao; lina kipaumbele juu ya shirika lililo katika `role@org` |
| `--keyspace-prefix <PREFIX>` | Kiambishi cha awali cha nafasi ya ufunguo cha API v2, kawaida `anydb` |
| `--pd <PD>` | Anwani ya PD HTTP, kawaida `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Kulazimisha mawasiliano ya kawaida, huku ukipuuza `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; chaguo-msingi ni `table` |
| `--config <PATH>` | Husoma faili ya usanifu ya `.nt` |

Ikiwa `--keyspace-prefix` imetolewa kwa wazi, hupelekwa kwa anydbd kama kigezo cha kuanzia cha `keyspace` na pia hutumiwa na amri ndogo za `keyspace` / `doctor` kufikia PD API v2.

Uelekezaji wa kuingia unalingana na `pg/server`:

1. `--org` hupelekwa kupitia kigezo cha kuanzia cha `org` na `options=-c org=...`.
2. `--user role@org` hupeleka jina jumuishi la nafasi moja kwa moja kwenye seva ili liambuliwe.
3. SNI ya TLS hutumia `--host`; ikiwa cheti kinabadilisha kanuni ya `<org>.domain`, seva huchambua org kutoka kwenye lebo ya kushoto kabisa.

## Faili za Usanifu

Mfano wa usanifu wa NestedText:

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

`default_org_timeout` hutumika kama suluhisho la mbadala kwa `statement_timeout` tu pale ambapo hakuna vigezo vya muda vilivyotajwa wazi katika `org create` / `org set-timeout`. CLI haiweki kikomo cha jumla; kikomo kinachotumika ni thamani ndogo zaidi isiyo sifuri katika tabaka za org, database, nafasi, na kikao.

## Amri Ndogo

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` inaweza kurudiwa. Katika hali ya mwingiliano, sentensi huhitimishwa na `;`, na `\q`, `quit`, au `exit` huhitimisha kikao. `RowDescription` na `DataRow` huchanganuliwa moja kwa moja na tabaka la protokoli; hali ya jedwali hikusanya safu ili kukokotoa upana wa safu; CSV / JSON pia zinatumiwa.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` hufanya upakiaji pekee kwa chaguo-msingi; ikiwa keyspace haipo, ongeza `--auto-create` ili kutuma ombi la `POST /pd/api/v2/keyspaces`. `state` hurejesha msimbo wa kutoka usio sifuri wakati hali si `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` hutekeleza `SET anydb.org` katika kikao cha sasa na haibaki baada ya mchakoto kufungwa; amri zinazofuata zinapaswa kutuma `--org acme` kwa wazi.

Vigezo vya muda wa kusubiri vinaunga mkono viambishi `ms`, `s`, `m`, `h`, na `d`, na huzalisha `CREATE ORG ... WITH (...)` au `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Wakati `SET` inapozidi kikomo cha sasa cha org au inapoweka kikomo cha ndani ya org kuwa `0`, seva hurudisha `42501`; CLI huionyesha kama ilivyo na kupendekeza kupunguza thamani hiyo au kuwasiliana na `OrgAdmin`. `RESET` husababisha tabaka la mtoto kuirithi tena kikomo cha org.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Majukumu huhifadhiwa katika `SYS_META_ROLE` (jadwali la kimwili 14) na hutengwa kwa org; jukumu lenye jina lilelile halionekani katika org nyingine. `--conn-limit` na vikomo vya muda wa kusubiri pia huwekewa mipaka na kilele cha org.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` hufanya paginishaji ya seti ya funguo kupitia `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), huku ikikokotoa mtiririko wa hashi ya XOF yenye biti 256 iliyo thabiti (`ihash`) mstari kwa mstari kwa kumbukumbu ya O(1). Kila bloku hulinganisha idadi ya mistari na hashi; tofauti ya kwanza hutoa idadi ya mistari iliyothibitishwa na kurudisha msimbo wa kutoka usio sifuri. `--sslmode` / `--no-tls` hutumika kwa pande zote mbili kwa wakati mmoja.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Maswali ya kusoma tu dhidi ya `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, na `pg_billing_usage_daily`. `export` hurudi kiotomatiki kwenye CSV wakati muundo wa jumla ni `table`; tumia `--format json` kuhamisha kama JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Inakagua kwa mfululizo toleo la PD, hali ya keyspace ya API v2, idadi ya maeneo, orodha ya maduka (ikiwemo `slow_score` ikiwa imetolewa na PD), na uunganishaji wa maandishi ya kawaida pamoja na jibu la `SSLRequest` kwenye bandari ya PostgreSQL. Msimbo wa kutoka usio sifuri hurudishwa wakati vipimo vya PD, TiKV (idadi ya maeneo au hali ya maduka), au PostgreSQL vinashindwa, au wakati keyspace haipo au imezuiwa, duka likiwa nje ya mtandao au limefutwa, au `slow_score` inapozidi 1; matokeo yote ya utambuzi bado hutolewa.

## Maelezo ya TLS

- `disable`: Hutuma tu `StartupMessage` ya maandishi ya kawaida.
- `allow`: Hutuma kwanza `StartupMessage` ya maandishi ya kawaida; ikiwa seva inaiweka mbali (kwa mfano, `28000`), huunganisha upya na kuendeleza kutumia TLS kupitia `SSLRequest`. Inalingana na libpq.
- `prefer`: Hutuma kwanza `SSLRequest`; huendeleza kutumia TLS ikiwa seva inakubali, na hurudi kwenye maandishi ya kawaida ikiwa imekanushwa au mkutano unashindwa.
- `require`: Uendelezaji wa TLS ni lazima, lakini cheti halihakikiwi (inalingana na maana ya libpq).
- `verify-ca`: Huhakikisha mnyororo wa cheti lakini si jina la host; `verify-full`: huhakikisha mnyororo na jina la host. Cheti cha mzizi haisomwa kwanza kutoka `SSL_CERT_FILE`; vinginevyo, makundi ya kawaida ya mfumo (Debian, RHEL, Alpine, na njia nyingine) hupimwa kwa mfululizo, huku hatimaye kurudiwa kwenye direktori ya `SSL_CERT_DIR`.

## Ukosefu unaojulikana

- `repl slot-status` hutoa LSN halisi kutoka `pg_replication_slots`; kuchelewa kwa mwisho hadi mwisho kwa `pgoutput` na `ResolvedTs` ya TiKV kunahitaji uunganishaji wa moja kwa moja na mfumo wa TiKV/CDC, ambao CLI hii haiundii.
- `doctor` hutoa taarifa kuhusu PD, keyspace, jumla ya idadi ya maeneo, afya ya maduka (ikiwemo `slow_score` inayowasilishwa na PD), na uwezekano wa kufikia bandari ya PG; mgawanyo wa maeneo kwa kila jedwali na utambuzi wa sehemu zenye msongamano unahitaji vizio vya ziada vya takwimu za PD.

## Majaribio

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Ufunikaji wa majaribio:

- Uchanganuzi wa `clap_args`, upendeleo wa usanidi wa `serde_nt`, `--sslmode` / `--no-tls`, na uundaji wa malengo ya `role@org`.
- Uzalishaji wa SQL, uchanganuzi wa muda, uundaji wa JSON/CSV, na mantiki ya kugawanya kwa vipande vya hashi.
- Mjibu mwepesi wa uongozi wa PG Wire ulioundwa juu ya msikilizaji wa `pg/net`: uthibitishaji wa maandishi ya kawaida na SCRAM-SHA-256, `shell -c`, uthibitishaji wa kupitisha DDL ya `billing current` na `org create`, na kupitisha `42501`.
- `sslmode=allow` huunganisha upya na kuendeleza kutumia TLS baada ya maandishi ya kawaida kukataliwa kwa `28000`; uunganishaji unabaki kuweza kutumiwa tena baada ya hitilafu ya `hash_page`.
- Inaigiza viungo vya PD na PG ili kuthibitisha kwamba `doctor` hurudisha msimbo wa kutoka usio sifuri wakati Store iko nje ya mtandao au imezidiwa, idadi ya Maeneo haipo, au TLS inayohitajika inakataliwa.
