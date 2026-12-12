# anydb_cli

Is é `anydb` an t-áit istigh aonair do theaghrfhílín aonair anydb: is é seo an t-áireachas eagarthach PostgreSQL v3 a chomhlíonadh i Rust pur, agus uirlis oibríochta aon-athláimh do dhéantaí, gléasrúna, partaí, athchoipeáil agus caitheamhsceimhle. Is é `anydb` ainm an bhinary, is é `anydb_cli` ainm an chráite, agus tá sé ar sonas neamhspleách ar `app/embed`, mar sin is féidir é a thógáil go comhlamhach leis an innil léamha.

Úsáideann an sraith phrotacail go díreach fhrámiú agus iompar TLS ó [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), pacéidí tosaithe ó [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto), SCRAM-SHA-256, agus dé-chódú `RowDescription` agus `DataRow`. Teastaíonn eagraíochta keyspace agus eagrúchún trí API HTTP PD v2, gan gá an rúntíneach áireachas TiKV a thosú.

## Carachtair

- Rúntíneach aon-chróinn `hio`; déantar nascuithe, TLS agus iarratais HTTP PD ar an gcroinn reatha, gan staid roinnte tras-líníne.
- Seiceáil `clap_args` an anailís ar an teaghrfhílín, agus tacaíonn sí le `--version` / `--help` uathoibríoch; tá leathanac cabhrach neamhspleách ag gach fo-eagairt.
- Léann `serde_nt` socruithe NestedText; tá an t-ord naofaite: teaghrfhílín > athróga comhshaoil > `.nt` > luachí réamhshocraithe.
- Tacaíonn an fíricheacht le cleartext, MD5 agus SCRAM-SHA-256 (RFC 5802 / 7677).
- Rialaíonn `--sslmode disable|allow|prefer|require|verify-ca|verify-full` agus `--no-tls` slándas an iompair; tá `--no-tls` leis an bpríomhúil is airde.
- Aschraítear toradh i gcéannas mar thábla comhtháite, CSV nó JSON; i JSON, coinnítear slánuimhreacha, uimhreacha flúisce agus luachanna Bulean ina n-ainmhithe bunaidh, agus aschraítear an chuid eile mar shreanga.
- Nuair a fhilleann an seirbhéiseáil `42501`, amhaireann an próiseas le codáine neamh-nul agus priontaíonn sí HINT oibriúil.

## Tógáil agus Rith

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Is féidir é a rith go díreach freisin:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Roghaí Ginearálta

| Rogha | míniú |
| --- | --- |
| `--host <HOST>` | Seolad PostgreSQL / anydbd, réamhshocraithe `127.0.0.1` |
| `--port <PORT>` | Poirt, réamhshocraithe `5432` |
| `--user <USER>` | Páirt logála, is féidir í a scríobh mar `role@tenant` |
| `--password <PASSWORD>` | Pasfhocal; má dhíolann, léann `PGPASSWORD` |
| `--database <DATABASE>` | Gléasrún sprioc
| `--tenant <TENANT>` | Déantach an seisiúin; tá sé níos príomha ná an déantach i `role@tenant` |
| `--keyspace-prefix <PREFIX>` | réamhraf APIs v2 keyspace, réamhshocraithe `anydb` |
| `--pd <PD>` | Seolad HTTP PD, réamhshocraithe `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Folaíonn go foirmiúil, déanann sé neamhaird de `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, réamhshocraithe `table` |
| `--config <PATH>` | Léann comhaid shocruithe `.nt` |

Cuirtear `--keyspace-prefix` a shonófar go foirmiúil mar pharaiméad tosaithe `keyspace` chuig anydbd, agus úsáidtear é freisin ag fo-eagairtí `keyspace` / `doctor` chun API PD v2 a theaghasc.

Tá ceangaltóireacht logála comhdhéanta le `pg/server`:

1. Gairtear `--tenant` tríd an bparaiméad tosaithe `tenant` agus `options=-c tenant=...`.
2. Seolann `--user role@tenant` ainm iomráiteach iomláin go díreach chuig an seirbhéiseáil chun é a anailísiú.
3. Úsáideann TLS SNI `--host`; nuair a fhreagrann deimhneacha de réir comhsholátha `<tenant>.domain`, faighidh an seirbhéiseáil an déantach ón gclár is faide ar an gcéil.

## Comhaid Shocrúcháin

Sampla socrúcháin NestedText:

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

Níl `default_tenant_timeout` i gceist ach nuair nach bhforghlaitear aon pharaiméad amaimeachta go foirmiúil i `tenant create` / `tenant set-timeout`, mar réamhshamhail ar `statement_timeout`. Ní chuireann an CLI aon theorainn chrua ghinearálta in ábhaist, agus is é an luach is lú neamh-nul ar na ceithre chiseal déantach, gléasrún, páirt agus seisiún an teorainn deiridh.

## Fo-eagairtí

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Is féidir `-c` a dhúblú. Sa mheadhan eagarthach, críochnaítear ráiteas le `;` agus `\q`, `quit`, `exit` chun imeacht. Anailíseann an sraith phrotacail `RowDescription` agus `DataRow` go díreach; bailíonn mód táblaí línte chun leitheada colúin a ríomh; tacaíonn CSV / JSON freisin.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Líonann `load` ar mhéad sosaíochta; nuair atá ann in easRAM, cuir `--auto-create` chun `POST /pd/api/v2/keyspaces` a dhéanamh. Filleann `state` codáin amhairc neamh-nul nuair nach bhfuil an staid `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

Ríomhann `tenant use` `SET anydb.tenant` sa seisiún reatha, gan é a choimeád tar éis an phróisis a amhairc; iarrat `--tenant acme` go foirmiúil ar eagairtí in aghaidh.

Tacaíonn paraiméidí amaimeachta le réarfacha `ms`, `s`, `m`, `h`, `d` agus cruthaíonn siad `CREATE TENANT ... WITH (...)` nó `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Nuair a sháraíonn `SET` theorainn an dhéantaigh reatha nó nuair a shocraítear teorainn laistigh den dhéantach go `0`, filltear `42501` ag an seirbhéiseáil; taispeánann an CLI é gan athrú agus molann sé an luach a laghdú nó `TenantAdmin` a chur i gteaghasc. Ligann `RESET` do na ciseal íochtaracha teorainn an dhéantaigh a oidhreachtáil arís.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Cumhachtaítear partaí i `SYS_META_ROLE` ( tábla fisiciúil 14), scartha de réir déantaigh; níl partaí den ainm céanna feicthe i ndéantaí eile. Tá `--conn-limit` agus teorainneacha amaimeachta faoi theorainn an dhéantaigh freisin.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Déanann `verify-sync` rannánú keyset de réir `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), agus ríomhann sé, i sruth líne ar líne, hás XOF chinntitheach 256 ghiotán (`ihash`), le úsáid chomhna O(1). Sa ghabhál, déantar líon na n-earnálacha agus na hásanna a chur i gcomparáid; ag an gcéad difríocht, nochtar líon na n-earnálacha a deimhníodh agus tagraítear cód éalaithe neamh-nialasach. Feidhmíonn `--sslmode` / `--no-tls` ar an dá cheann ag an am céanna.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Déantar fiosrúcháin léamh-amháin ar `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` agus `pg_billing_usage_daily`. Nuair atá an fhoirmáid ghinearálta ar `table` le linn `export`, athraítear go CSV go huathoibríoch; is féidir JSON a easpórtáil le `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Seiceáiltear, i gceannas, leagan PD, stádas keyspace API v2, líon na Réigiún, liosta na Stóras (lena n-áirítear `slow_score`, má chuireann PD é ar fáil), agus nascacht téacsghnóthach agus freagairt `SSLRequest` ar phort PostgreSQL. Má theipeann ar thástáil PD, TiKV (líon na Réigiún nó stádas na Stóras) nó PostgreSQL, nó má tá an keyspace in easnamh, míghníomhachtaithe, an Stóras as líne, ina thomba nó má tá `slow_score` níos airde ná 1, tagraítear cód éalaithe neamh-nialasach; cuirtear na torthaí diagnóiseacha iomlána i n-éisteacht fós.

## Míniú ar TLS

- `disable`: Ní sheoltar ach `StartupMessage` téacsghnóthach.
- `allow`: Seoltar `StartupMessage` téacsghnóthach ar dtús; má dhiúltaíonn an freastalaí (mar shampla le `28000`), déanar nascadh arís agus déanar TLS a uasghrádú trí `SSLRequest`. Comhsheasmhach le libpq.
- `prefer`: Seoltar `SSLRequest` ar dtús; má ghlacann an freastalaí leis, déanar TLS a uasghrádú, agus má dhiúltaíonn sé nó má theipeann ar an lámhach, téitear ar ais go téacsghnóthach.
- `require`: Ní mór TLS a uasghrádú, ach ní dhéanar deimhniú ar na deimhnithe (comhsheasmhach le semantach libpq).
- `verify-ca`: Déanann deimhniú ar shlabhra na mdeimhnithe ach ní dhéanann deimhniú ar ainm an óstáin; `verify-full`: Déanann deimhniú ar shlabhra na mdeimhnithe agus ar ainm an óstáin araon. Léitear an deimhniú fréimhe ó `SSL_CERT_FILE` ar dtús; mura bhfuil sé ann, tástáiltear na bunphacáistí córais coitianta i gceannas (conairí Debian, RHEL, Alpine, srl.), agus sa deireadh tagraítear don phortail `SSL_CERT_DIR`.

## Teorainneacha ar eolas

- Nochtann `repl slot-status` an LSN bunaidh ó `pg_replication_slots`; chun moill dhéthaca `pgoutput` agus `ResolvedTs` TiKV a thomhas, teastaíonn nasc díreach le TiKV/CDC agus leis an rithreáimh, ach ní dhéanann an CLI seo an nasc sin a bhunú.
- Soláthraíonn `doctor` faisnéis faoi PD, keyspace, líon iomlán na Réigiún, sláinte na Stóras (lena n-áirítear `slow_score` a nochtann PD) agus inrochtaineacht phort PG; chun dáileadh Réigiún agus pointí teasa gach tábla a fháil, teastaíonn comhéadan staitisticí breise ó PD.

## Tástáil

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Clúdach na tástála:

- Anailís `clap_args`, tosaíocht chumraíochta `serde_nt`, `--sslmode` / `--no-tls` agus formáidiú sprioc `role@tenant`.
- Giniúint SQL, anailís ar fhad, formáidiú JSON/CSV agus loighic roinnte hásanna ina ghabhálacha.
- Freagraí PG Wire éadrom mock bunaithe ar éisteoir `pg/net`: fíordheimhniú téacsghnóthach agus SCRAM-SHA-256, `shell -c`, `billing current`, deimhniú díreach ar DDL `tenant create`, agus trasghlanadh `42501`.
- Le `sslmode=allow`, déanar nascadh arís agus TLS a uasghrádú tar éis diúltú téacsghnóthach le `28000`; má tharlaíonn earráid in `hash_page`, is féidir an nasc a athúsáid fós.
- Simúláiltear pointí PD agus PG chun a dheimhniú go dtagraíonn `doctor` cód éalaithe neamh-nialasach nuair atá Stóras as líne nó faoi ualach trom, nuair atá líon na Réigiún riachtanach in easnamh, nó nuair a dhiúltaítear do TLS riachtanach.
