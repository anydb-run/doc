# anydb_cli

`anydb` ni mlango wa pamoja wa mstari wa amri wa anydb: ni mteja wa mwingiliano wa PostgreSQL v3 uliotekelezwa kwa Rust pekee, na pia ni zana ya kipekee ya uendeshaji na matunzo ya makampuni, hifadhidata, majukumu, nakala na utoaji wa bili. Jina la faili la utekelezaji ni `anydb`, jina la crate ni `anydb_cli`, na kwa makusudi haitegemei `app/embed`, hivyo inaweza kujengwa sambamba na injini iliyojengewa ndani.

Tabaka la itifaki hutumia moja kwa moja ugawaji wa fremu na uwasilishaji wa TLS wa [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), pamoja na kifurushi cha uzinduzi, SCRAM-SHA-256, na uwekaji na utenganishaji wa `RowDescription` na `DataRow` wa [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Amri za keyspace na ukaguzi hupatikana kupitia PD HTTP API v2 bila kuhitaji kuanzisha mazingira ya uendeshaji ya mteja wa TiKV.

## Sifa

- Katika mazingira ya uendeshaji ya `hio` yenye kiini kimoja, viungo, TLS na maombi ya PD HTTP yote hutekelezwa kwenye kiini hicho bila kugawana hali kati ya nyuzi.
- `clap_args` hutumika kuchanganua mstari wa amri na inasaidia `--version` / `--help` kuzalishwa kiotomatiki; kila amri ndogo ina ukurasa wake mwenyewe wa msaada.
- `serde_nt` husoma usanifu wa NestedText; utaratibu wa kipaumbele ni amri ya mstari > mazingira ya mazingira > `.nt` > thamani chaguo-msingi.
- Uthibitishaji unasaidia cleartext, MD5 na SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` na `--no-tls` hudhibiti usalama wa uwasilishaji; `--no-tls` ina kipaumbele cha juu zaidi.
- Matokeo hutolewa kwa umbo moja kama jedwali lililopangwa, CSV au JSON; katika JSON, namba kamili, namba za desimali na thamani za kiukweli hubaki kuwa aina zao asili, huku zingine zote zikitolewa kama mifuatano ya herufi.
- `42501` inaporudishwa na seva, mchakoto hutoka kwa msimbo usio sifuri na kuonyesha HINT inayoweza kufanyiwa hatua.

## Ujenzi na Uendeshaji

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Pia unaweza kuendesha moja kwa moja:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Chaguo za Jumla

| Chaguo | Maelezo |
| --- | --- |
| `--host <HOST>` | Anwani ya PostgreSQL / anydbd, chaguo-msingi `127.0.0.1` |
| `--port <PORT>` | Bandari, chaguo-msingi `5432` |
| `--user <USER>` | Jukumu la kuingia; linaweza kuandikwa `role@tenant` |
| `--password <PASSWORD>` | Nenosiri; likitolewa, `PGPASSWORD` husomwa |
| `--database <DATABASE>` | Hifadhidata inayolengwa |
| `--tenant <TENANT>` | Kampuni ya kikao; hupewa kipaumbele kuliko kampuni iliyo katika `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Kiambishi cha awali cha keyspace cha API v2, chaguo-msingi `anydb` |
| `--pd <PD>` | Anwani ya PD HTTP, chaguo-msingi `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Kulazimisha maelezo ya kawaida na kupuuza `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, chaguo-msingi `table` |
| `--config <PATH>` | Kusoma faili ya usanifu ya `.nt` |

`--keyspace-prefix` iliyotolewa waziwazi itatumika kama `keyspace` ya uzinduzi na kupelekwa kwa anydbd, na pia itapatikana kwa amri ndogo za `keyspace` / `doctor` zinapofikia PD API v2.

Uelekezaji wa kuingia unalingana na `pg/server`:

1. `--tenant` hupelekwa kupitia vigezo vya uzinduzi `tenant` na `options=-c tenant=...`.
2. `--user role@tenant` hupeleka jina linalounganisha la jukumu moja kwa moja kwa seva ili liweze kulichanganua.
3. TLS SNI hutumia `--host`; ikiwa cheti hufunika kulingana na utaratibu wa `<tenant>.domain`, seva huchukua kampuni kutoka kwa lebo ya kushoto kabisa.

## Faili za Usanifu

Mfano wa usanifu wa NestedText:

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

`default_tenant_timeout` hutumika kama ulinzi wa mwisho wa `statement_timeout` tu pale `tenant create` / `tenant set-timeout` zikikosa kabisa kutoa thamani yoyote ya muda. CLI haitaweka kikomo chochote cha juu cha kimataifa; kikomo cha mwisho hutolewa kwa kuchukua thamani ndogo zaidi isiyo sifuri kati ya tabaka nne: kampuni, hifadhidata, jukumu na kikao.

## Amri Ndogo

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` inaweza kutumiwa mara kadhaa. Katika hali ya mwingiliano, sentensi huhitimishwa kwa `;`, na `\q`, `quit` au `exit` hutumika kutoka. `RowDescription` na `DataRow` huchanganuliwa moja kwa moja na tabaka la itifaki; hali ya jedwali hukusanya safu ili kukokotoa upana wa safu, na CSV / JSON pia huziunga mkono.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` kwa kawaida hupakia tu; ikiwa haijapewa, `--auto-create` huongezwa na kufuata `POST /pd/api/v2/keyspaces`. `state` hurudisha msimbo wa kutoka usio sifuri ikiwa hali si `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` hutekeleza `SET anydb.tenant` katika kikao cha sasa, lakini mabadiliko hayahifadhiwi baada ya mchakoto kutoweka; kwa amri zinazofuata, tumia `--tenant acme` waziwazi.

Vigezo vya muda vinaweza kutumia viambishi `ms`, `s`, `m`, `h` na `d`, na huzalisha `CREATE TENANT ... WITH (...)` au `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Ikiwa `SET` inazidi kikomo cha kampuni ya sasa au iweka kikomo cha ndani cha kampuni kuwa `0`, seva hurudisha `42501`; CLI huonyesha ujumbe huo kama ulivyo na kupendekeza kupunguza thamani au kumwasiliana na `TenantAdmin`. `RESET` huirudisha tabaka la chini kuitikia tena kikomo cha kampuni.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Majukumu huhifadhiwa katika `SYS_META_ROLE` (jadwali la kimwili 14) na hutenganishwa kwa kampuni; majukumu yenye jina lilelile hayoonekani katika makampuni mengine. `--conn-limit` na vikomo vya muda pia vinazingatiwa na mapango ya juu ya kampuni.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` hufanya ukaguzi wa keyset kwa `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), huku ikikokotoa kwa mtiririko, safu moja baada ya nyingine, hashi ya XOF ya biti 256 inayobainika (`ihash`), na matumizi ya kumbukumbu yakiwa O(1). Kila kipande hulinganishwa kwa idadi ya safu na hashi; tofauti ya kwanza hutoa idadi ya safu zilizokaguliwa na kurudisha msimbo wa kutoka ambao si sifuri. `--sslmode` / `--no-tls` huathiri pande zote kwa wakati mmoja.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Fanya uchunguzi wa usomaji pekee wa `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` na `pg_billing_usage_daily`. `export` hujitumia CSV moja kwa moja wakati muundo wa jumla ni `table`; JSON inaweza kusakinishwa kwa kutumia `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Kwa mpangilio, kagua toleo la PD, hali ya keyspace ya API v2, idadi ya Region, orodha ya Store (ikiwemo `slow_score`, ikiwa PD inatoa), pamoja na uunganishaji wa maandishi ya kawaida na jibu la `SSLRequest` kwenye lango la PostgreSQL. Ukaguzi wa PD, TiKV (idadi ya Region au hali ya Store) au PostgreSQL ukishindwa, au keyspace ikikosekana, kushindwa kuwekwa kwenye, Store ikiwa nje ya mtandao, ikiwa ni tombstone, au `slow_score` ikiwa zaidi ya 1, msimbo wa kutoka ambao si sifuri hutolewa; hata hivyo, matokeo yote ya utambuzi bado hutolewa kikamilifu.

## Maelezo ya TLS

- `disable`: hutuma tu `StartupMessage` ya maandishi ya kawaida.
- `allow`: kwanza hutuma `StartupMessage` ya maandishi ya kawaida; ikiwa seva inakataa (kwa mfano kwa `28000`), huunganisha upya na kuendeleza TLS kupitia `SSLRequest`. Hii inafanana na libpq.
- `prefer`: kwanza hutuma `SSLRequest`; ikiwa seva inakubali, huendeleza TLS; ikiwa inakataa au mkutano wa TLS unashindwa, hurudi kwenye maandishi ya kawaida.
- `require`: lazima TLS iendelezwe, lakini hati hazikaguliwi (maana yake inafanana na libpq).
- `verify-ca`: hukagua mnyororo wa hati lakini haikagua jina la host; `verify-full`: hukagua mnyororo wa hati na jina la host kwa pamoja. Hati ya mzizi hupimwa kwanza kutoka `SSL_CERT_FILE`; ikiwa haipo, hupimwa kwa mpangilio kutoka katika makundi ya kawaida ya mfumo (njia za Debian, RHEL, Alpine, n.k.), na hatimaye hurudi kwenye direktori ya `SSL_CERT_DIR`.

## Mipaka inayojulikana

- `repl slot-status` hutoa LSN halisi ya `pg_replication_slots`; kuchelewa kwa mwisho hadi mwisho cha `pgoutput` na `ResolvedTs` ya TiKV huhitaji muunganisho wa moja kwa moja na TiKV/CDC runtime, lakini CLI hii haiundii muunganisho huo.
- `doctor` hutoa taarifa kuhusu PD, keyspace, idadi ya jumla ya Region, afya ya Store (ikiwemo `slow_score` inayotolewa na PD), na uwezekano wa kufikia lango la PG; mgawanyiko wa Region na sehemu zenye msongamano kwa kila jedwali huhitaji vigezo vya ziada vya takwimu za PD.

## Majaribio

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Ufunikaji wa majaribio:

- Uchanganuzi wa `clap_args`, kipaumbele cha usanidi wa `serde_nt`, `--sslmode` / `--no-tls`, na uundaji wa malengo ya `role@tenant`.
- Uzalishaji wa SQL, uchanganuzi wa muda, uundaji wa JSON/CSV, na mantiki ya kugawanya hashi katika vipande.
- Jibu rahisi la PG Wire lililoundwa kwa kutumia msikilizaji wa `pg/net`: uthibitishaji wa maandishi ya kawaida na SCRAM-SHA-256, `shell -c`, `billing current`, uhalalishaji halisi wa DDL ya `tenant create`, na uwasilishaji wa `42501`.
- `sslmode=allow` huunganisha upya na kuendeleza TLS baada ya maandishi ya kawaida kukataliwa kwa `28000`; baada ya hitilafu katika `hash_page`, muunganisho bado unaweza kutumiwa tena.
- Hujaribu viunganishi vya PD na PG ili kuthibitisha kwamba `doctor` hurudisha msimbo wa kutoka ambao si sifuri wakati Store iko nje ya mtandao au ina mzigo mkubwa, idadi ya Region inapokosekana, au TLS inayohitajika inapokataliwa.
