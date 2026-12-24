# anydb_cli

Is í `anydb` an dul-achomair aonaithe den CLI do anydb: is é an t-ábhar é seo, ach is é an t-ábhar é seo freisin mar uirlis ginearálta oibriúcháin do chomhlachtaí, do bhaiseagáin, do rólanna, do dhúbláil agus do choinníollacha. Tugtar an t-ainm `anydb` ar an n-binary, `anydb_cli` ar an gcrate, agus evitítear brath ar `app/embed` go sainiúil ionarsnach go mbeadh sé in ann a bhunú i gcomhthreomhar leis an innéacs imbhunaithe.

Úsáideann an sraith phrótóin go díreach an fhoirmáid fháinne agus an iompar TLS ó [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), agus an codáil/dhíchódú le haghaidh pacéidí tosaithe, SCRAM-SHA-256, `RowDescription` agus `DataRow` ó [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Feictear keyspace agus eolra sláinte trí API HTTP v2 de chuid PD gan gá le rithneamh cliant TiKV a thosú.

## Gnéithe

- Faoi runtime `hio` aon-cherní, déantar teagmhas, TLS agus eolra HTTP PD a láimhseáil ar an gcerneán is cúrsaithe, gan staid a roinneadh idir snáithíní.
- Láimhsíonn `clap_args` an parsáil chomhordanlú agus soláthraíonn sé `--version` / `--help` go huathoibríoch; tá leathair chabhair aonair ag gach fo-chomhordan.
- Úsáidtear `serde_nt` chun cumraíocht NestedText a léamh; tá an t-údarús deighilte mar seo: comhordanlú > athróg chomhsháite > comhad `.nt` > luach réamhshuite.
- Tacaíonn deimhniú le foirm shimplí, MD5 agus SCRAM-SHA-256（RFC 5802 / 7677）.
- Úsáidtear `--sslmode disable|allow|prefer|require|verify-ca|verify-full` agus `--no-tls` chun sláinte an iompair a rialú; tá an t-údarús is airde ag `--no-tls`.
- Tugtar toradh amach i bhfoirm tábla comhoiriúnaithe, CSV nó JSON; i JSON, coimeádann slánuimhreacha, luachanna gluaiseachta agus luachanna boolacha a gcineálacha dúchasacha, agus soláthraítear gach luach eile mar shreang.
- Nuair a fhilleann an t-áirge `42501`, críochnóidh an próiseas le cód as-éirí nialasach agus clóscríobhfaidh sé gléas HINT oibríneach.

## Tógáil agus Rith

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Is féidir leat a rith go díreach freisin:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Roghanna Domhanda

| Rogha | Cur síos |
| --- | --- |
| `--host <HOST>` | Seoladh PostgreSQL / anydbd, réamhshocraithe `127.0.0.1` |
| `--port <PORT>` | Port, réamhshocraithe `5432` |
| `--user <USER>` | Ról logála, is féidir é a scríobh sa bhfoirm `role@org` |
| `--password <PASSWORD>` | Pasfhocal; mura soláthraítear, luaitear `PGPASSWORD` |
| `--database <DATABASE>` | Bunachar sonraí spriocdhírithe |
| `--org <ORG>` | Eagraíocht seisiúin; tá a údarús níos airde ná an eagraíocht i `role@org` |
| `--keyspace-prefix <PREFIX>` | Réimír keyspace API v2, réamhshuite `anydb` |
| `--pd <PD>` | Seoladh PD HTTP, réamhshocraithe `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Cinn iompar foirm shimplí, déan dearmad ar `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; réamhshuite `table` |
| `--config <PATH>` | Léann comhad cumraíochta `.nt` |

Soláthrófar `--keyspace-prefix` a sholáthraítear go sainiúil d'anydbd mar pharaiméad tosaithe `keyspace`, agus úsáidtear é freisin ag fo-chomhordanlí `keyspace` / `doctor` chun API PD v2 a fheiceáil.

Tá rithim na logála comhsheasmhach le `pg/server`:

1. Tugtar `--org` tríd an bparaiméad tosaithe `org` agus `options=-c org=...`.
2. Tugann `--user role@org` an t-ainm ról coimpléiseach díreach don áirge le réiteach.
3. Úsáideann TLS SNI `--host`; nuair a chlúdaíonn an teastas an gcomhcheangal `<org>.domain`, déanfaidh an t-áirge an org a ríomh ón gclár is faide ar chlé.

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

Úsáidtear `default_org_timeout` mar inach do `statement_timeout` nuair nach saineofar paraiméad ama-dúnta go sainiúil in `org create` / `org set-timeout`. Ní shocraíonn an CLI teorainn chrua ghinearálta; is é an teorainn is lú nach nialas a bhíonn i bhfeidhm i ndáirí ná is lú luach nach nialas i measc gach leibhéal org, base, ról agus seisiún.

## Fo-orduithe

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Is féidir `-c` a úsáid arís agus arís eile. I modh eagartha, críochnaíonn déileáidí le `;`, agus is féidir le `\q`, `quit` nó `exit` an seisiún a chríochnú. Déanann an sraith phrótóin `RowDescription` agus `DataRow` a pharsáil go díreach; glacadh línte i modh tábla chun leithead colún a ríomh; tá formáidí CSV / JSON curtha chomh maith.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Ní dhéanann `load` ach oibreacha lódála go réamhshuite; mura bhfuil keyspace ann, is féidir `--auto-create` a chur leis chun iarraidh `POST /pd/api/v2/keyspaces` a earrachadh. Nuair nach `ENABLED` an staid, filltear cód as-éirí nialasach ag `state`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

Oibríonn `org use` `SET anydb.org` sa seisiún is cúrsaithe, ach ní gheobhaidh an socraíocht sin a chosaint tar éis don phróiseas as-éirí; ba chóir do chomhordanlí ina dhiaidh sin `--org acme` a thabhairt go sainiúil.

Tacaíonn paraiméid ama-dúnta le réimhrí `ms`, `s`, `m`, `h` agus `d`, agus tá `CREATE ORG ... WITH (...)` nó `ALTER ORG ... SET (...)` á gcruthú aiciúnta.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Nuair a sháraíonn `SET` an teorainn eagrúcháin is cúrsaithe, nó nuair a chuirtear teorainn inmheánach an eagrúcháin ar `0`, filltear `42501` ag an t-áirge; taispeánfaidh an CLI an botún mar atá sé agus molfaidh sé an luach a lagú nó tarchur a dhéanamh ar `OrgAdmin`. Beidh `RESET` ag cur leis na leathphróifílí an teorainn eagrúcháin a mheachtar a fhilleadh.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Stáitsear rólanna i `SYS_META_ROLE`（bord fisiciúil 14）, agus iascaítear iad de réir eagraíochta; ní bhíonn rólanna leis an ainm céanna i leathphróifílí eile le feiceáil. Tá `--conn-limit` agus teorainneacha ama-dúnta foinsiúilte chomh maith le teorainneacha eagraíochta.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Déanann `verify-sync` leathánach keyspace trí `ORDER BY <pk>`（is é sin `WHERE (pk...) > (last_pk...)`）, ag ríomh haisi 256-bit éagsúlachta XOF（`ihash`）in O(1) cuimhne líne ar líne. Comparáiltear líon na línte agus luach an haise in gach bloc; ar an gcéad earracht a aimsiú, soláthraítear líon na línte dearaithe agus filltear cód as-éirí nialasach. Bheadh `--sslmode` / `--no-tls` i bhfeidhm ar an dá dhána.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Ceisteanna léamh-amháin ar `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` agus `pg_billing_usage_daily`. Nuair is `table` an fhormáid ghinearálta, fillfidh `export` ar CSV go huathoibríoch; úsáid `--format json` chun easpórtáil mar JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Seiceáil in ord leagan PD, staid na spásanna eochracha API v2, líon na Réigiún, liosta na Stóras (má chuireann PD `slow_score` ar fáil, seiceáil é sin freisin), chomh maith leis an nasc téacs-soiléir agus freagra `SSLRequest` ar an bport PostgreSQL. Nuair a theipeann ar an iniúchadh ar PD, TiKV (líon na Réigiún nó staid na Stóras) nó PostgreSQL, nó nuair atá spás eochracha in easnamh/díchumasaithe, Stóras as líne/cuirthe faoi leachtán, nó `slow_score` níos mó ná 1, fillfidh an clár cód scoir neamh-nialasach; ginfear an t-aschur diagnóiseach iomlán fós.

## Nótaí maidir le TLS

- `disable`: Ní sheoltar ach `StartupMessage` téacs-soiléir.
- `allow`: Seoltar `StartupMessage` téacs-soiléir ar dtús; má dhiúltaíonn an freastalaí (m.sh. filleadh `28000`), athnascfar agus déanfar uasghrádú go TLS trí `SSLRequest`. Comhsheasmhach le hiompar libpq.
- `prefer`: Seoltar `SSLRequest` ar dtús; má ghlacann an freastalaí leis, déanfar uasghrádú go TLS, agus má dhiúltaítear dó nó má theipeann an lámhach, fillfear ar nasc téacs-soiléir.
- `require`: Ní mór uasghrádú go TLS, ach ní dhéantar deimhniú a fhíorú (comhsheasmhach le seimeantaic libpq).
- `verify-ca`: Fíoraítear slabhra an deimhnithe, ach ní fhíoraítear ainm an óstach; `verify-full`: Fíoraítear slabhra an deimhnithe agus ainm an óstach araon. Léitear deimhniú an fhréamh as `SSL_CERT_FILE` ar dtús; mura bhfaightear é, triailfear pacáistí deimhnithe coitianta an chórais (Debian, RHEL, Alpine agus bealaí eile) in ord, agus sa deireadh fillfear ar an eolaire `SSL_CERT_DIR`.

## Srianta aitheanta

- Is é an LSN amh as `pg_replication_slots` atá in aschur `repl slot-status`; chun an mhoill deireadh-go-deireadh idir `pgoutput` agus `ResolvedTs` TiKV a thomhas, ní mór nascadh go díreach le rithchumas TiKV/CDC, agus ní dhéanann an CLI seo a leithéid de nasc.
- Tuairiscíonn `doctor` PD, spásanna eochracha, líon iomlán na Réigiún, sláinte na Stóras (lena n-áirítear `slow_score` ó PD) agus inrochtaineacht phort PG; chun dáileadh Réigiún ar leibhéal tábla agus brath ar phointí te a dhéanamh, tá comhéadan staitisticí breise PD de dhíth.

## Tástálacha

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Raon an chlúdaigh tástála:

- Anailís `clap_args`, tosaíocht chumraíochta `serde_nt`, `--sslmode` / `--no-tls`, agus formáid sprice `role@org`.
- Giniúint SQL, anailís ar fhad ama, formáidiú JSON/CSV, agus loighic roinnte hash ina bloic.
- Freagróir ionsamhlach PG Wire éadrom bunaithe ar éisteoir `pg/net`: tacaíonn sé le téacs-soiléir agus fíordheimhniú SCRAM-SHA-256, `shell -c`, `billing current`, fíorú passthrough DDL `org create`, agus passthrough `42501`.
- Nuair a dhiúltaítear nasc téacs-soiléir mar gheall ar earráid `28000`, athnascfaidh `sslmode=allow` agus déanfaidh sé uasghrádú go TLS; fiú má tharlaíonn earráid `hash_page`, is féidir an nasc a athúsáid.
- Ionsamhlaítear críochphointí PD agus PG chun a fhíorú an bhfillfidh `doctor` cód scoir neamh-nialasach nuair atá Stóras as líne nó ró-ualaithe, nuair atá líon na Réigiún ar iarraidh, nó nuair a dhiúltaítear don TLS riachtanach.
