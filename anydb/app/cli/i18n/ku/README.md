# anydb_cli

`anydb` ye dera yekgirtî ya komuta ji bo anydb: ew hem mûşterîyeke interaktîf a bi Rust a saf ji bo PostgreSQL v3 e, hem jî amûrek operasyonê ye ji bo rêxistin, bingehdaneyê, rolan, nûkopîkirin û fîrîkaran. Navê vê binarî `anydb` e, navê crate-ê `anydb_cli` e, û bi qetiyê ji baweriya `app/embed` dûr dike, da ku bi motorê veşartî re bi paralel were avakirin.

Qata protokolê rasterast formatê çarçoveyê û veguhastina TLS ya di [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) de, herwiha pakêta destpêkê, SCRAM-SHA-256, û kodkirin/kodvekirina `RowDescription` û `DataRow` ya di [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) de ji nû ve bi kar tîne.

## Taybetmendiyên fonksiyonel

- Di bin xebatxaneyê `hio` ya yek-hilser de, girêdan û destpêka TLS her du jî li ser heman hilserê tên kirin, û di navbera têran de rewş nayê parvekirin.
- `clap_args` ji şîrovekirina xeta fermanan berpirsiyar e û peydakirina xweber a `--version` / `--help` piştgirî dike; her fermana bin xwe rûpela alîkariyê ya serbixwe heye.
- `serde_nt` ji xwendina mîhengên NestedText tê bikaranîn; rêzeja xwesteyê wiha ye: xeta fermanan > guherokên hawîrdorê > pelê `.nt` > nirxên bingehîn.
- Îsbatkirina nasnameyê nivîsa zelal, MD5 û SCRAM-SHA-256 (RFC 5802 / 7677) piştgirî dike.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` û `--no-tls` ji kontrolkirina ewlehiya veguhastinê tên bikaranîn; di nav van de rêzeja xwesteyê ya `--no-tls` herî bilind e.
- Encam bi awayekî yekgirtî di forma tabloya hevrêzkirî, CSV an JSON de tên derxistin; di JSONê de hejmarên tam, hejmarên bi xalê û nirxên booleyan cureyên xwe yên xwezayî diparêzin, hemû nirxên din wekî zincîre tên derxistin.
- Dema server `42501` vedigere, pêvajo bi koda derketinê ya ne-sifir bi dawî dibe û peyameke HINT a çareserbar çap dike.

## Avakirin û Xebitandin

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Herwiha dikare rasterast were xebitandin:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Vebijarkên Gerdûnî

- `--host <HOST>`: navnîşana PostgreSQL / anydbd, bi xwezayî `127.0.0.1`
- `--port <PORT>`: port, bi xwezayî `5432`
- `--user <USER>`: rola têketinê; dikare bi şêwaza `role@org` were nivîsandin
- `--password <PASSWORD>`: şîfre; heke neyê dayîn, `PGPASSWORD` tê xwendin
- `--database <DATABASE>`: bingehdaneya armanc
- `--org <ORG>`: rêxistina civînê; pêşînîya wê ji rêxistina di `role@org` de bilindtir e
- `--keyspace-prefix <PREFIX>`: pêşpêveka mifteyê ya hevpar a motoran, bi xwezayî `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: bi zorî veguhastina sade bi kar bîne, `sslmode` paşguh bike
- `--format <FORMAT>`: `table`, `json`, `csv`; bi xwezayî `table`
- `--config <PATH>`: pelê mîhengê `.nt` bixwîne

`--keyspace-prefix`-a ku bi awayekî eşkere tête dayîn, wekî parametreya destpêkê ya `keyspace` ji anydbd re tê şandin.

Rêça têketinê bi `pg/server` re yek e:

1. `--org` bi parametreya destpêkê ya `org` û `options=-c org=...` tê veguhastin.
2. `--user role@org` navê roleta pêkhateyî rasterast ji şîrovekirinê ve ji serverê re dişîne.
3. TLS SNI `--host` bikar tîne; dema sertîfîka peyva `<org>.domain` digire nav xwe, server org ji etîketa herî çepê şîrove dike.

## Fîlîlên Sazkirinê

Mînaka sazkirina NestedText:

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

`default_org_timeout` tenê dema di `org create` / `org set-timeout` de parametreya dema bendê bi awayekî eşkere nehatiye diyarkirin, wekî nirxê yedek ji bo `statement_timeout` tê bikaranîn. CLI sînoreke giştî ya hişk nadin; sînorê ku bi rastî tê sepandin, herî biçûk nirxê ne-sifir di astên org, bingeha daneyan, rola û civînê de ye.

## Fermanên Jêrîn

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` dikare ji nû ve were bikaranîn. Di moda danûstandinê de daxuyanî bi `;` dawî dibin, `\q`, `quit` an `exit` civînê bi dawî dikin. `RowDescription` û `DataRow` ji aliyê qata protokolê ve rasterast tên şîrovekirin; moda tabloyê rêzan berhev dike da ku firehiya stûnan hesab bike; formatên CSV / JSON jî têne piştgirîkirin.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` di civîna heyî de `SET anydb.org` pêk tîne, lê ev mîheng piştî derketina pêvajoyê nayê parastin; fermanên dûvhatî divê `--org acme` bi awayekî eşkere derbas bikin.

Parametreya dema bendê paşgira `ms`, `s`, `m`, `h` û `d` piştgirî dike û `CREATE ORG ... WITH (...)` an `ALTER ORG ... SET (...)` diafirîne.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Dema `SET` ji sînorê heyî yê rêxistinê derbas dibe, an sînorê hundirîn yê rêxistinê li `0` bê danîn, server `42501` vedigere; CLI vê xeletiyê bê guhertin nîşan dide û pêşniyar dike ku nirx were kêm kirin an bi `OrgAdmin` re têkilî bê dayîn. `RESET` dibe sedem ku qatên bin mîrasê sînorê rêxistinê ji nû ve bigirin.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rol di `SYS_META_ROLE` (tabloya fîzîkî 14) de tên hilanîn û li gorî rêxistinê tên veqetandin; rola bi heman navî di rêxistinên din de nayên dîtin. `--conn-limit` û sînorên dema bendê jî ji sînorên rêxistinê bandor dibin.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` bi `ORDER BY <pk>` (ango `WHERE (pk...) > (last_pk...)`) parçeyandina rûpelan a koma miftea pêk tîne û bi bîra O(1) rêz bi rêz heşa XOF yê diyarker ê 256-bitî (`ihash`) bi rêya herikînê hesab dike. Her blok hejmara rêzan û nirxê heşê berawird dike; di dîtina yemîn a cudahiyê de hejmara rêzan ên piştrastkirî derdixe û koda derketinê ya ne-sifir vedigere. `--sslmode` / `--no-tls` herdu aliyan bi hev re bandor dikin.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Pirsên tenê-xwendinê yên li ser `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` û `pg_billing_usage_daily`. Dema formata giştî `table` be, `export` bixweber vedigere CSV; bi `--format json` wekî JSON tê derxistin.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Pêşpêveka mifteyê ya mîhengkirî û motorê hilbijartî (`--engine`) ragihîne; dema `pg` çalak be, girêdana sade ya portê PostgreSQL û bersiva `SSLRequest` kontrol bike. Heke nirxa `--engine` neqanûnî be, tespîtkirina PostgreSQL têk biçe an dema wê derbas bibe, an jî TLS were daxwazkirin lê were redkirin, koda derketinê ya ne-sifir vegerîne; lê derana teşxîsê ya temam dîsa tête çêkirin.

## Ravekirinên têkildarî TLS

- `disable`: Tenê `StartupMessage` ya nivîsa sade tê şandin.
- `allow`: Pêşî `StartupMessage` ya nivîsa sade tê şandin; heke server red bike (mînak `28000` vegerîne), ji nû ve tê girêdan û bi `SSLRequest` derbasî TLS dibe. Bi tevgera libpq re yek e.
- `prefer`: Pêşî `SSLRequest` tê şandin; heke server qebûl bike derbasî TLS dibe, heke were redkirin an hevdemî têk biçe vedigere girêdana nivîsa sade.
- `require`: Derbasbûna TLS mecburî ye, lê sertîfîk nayê piştrastkirin (bi wateya libpq re yek e).
- `verify-ca`: Zincîra sertîfîkayan tê piştrastkirin, lê navê hostê nayê piştrastkirin; `verify-full`: Hem zincîra sertîfîkayan hem navê hostê tê piştrastkirin. Pêşî sertîfîkaya kokê ji `SSL_CERT_FILE` tê xwendin; heke neyê dîtin, bi rêzê pakêtên sertîfîkayên pergalê yên hevpar (Debian, RHEL, Alpine û rêçên din) tên ceribandin, di dawiyê de vedigere peldanka `SSL_CERT_DIR`.

## Sînordariyên naskirî

- `repl slot-status` LSN-a bingehîn a di `pg_replication_slots` de derdixe; derengiya dawiya-dawiya di navbera `pgoutput` û asta avê ya nûkopîkirinê de divê rasterast ji xebatxaneya nûkopîkirinê ya serverê were pirsîn.
- `doctor` gihîştbariya xalê, danûstandina TLS û mîhengên vekirin-girtina motoran kontrol dike, lê agahiyên belavbûna parçeyên asta tab

## Test

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Berfirehiya testkirinê:

- Şîrkirina `clap_args`, pêşengiya mîhengên `serde_nt`, `--sslmode` / `--no-tls` û formata armancê ya `role@org`.
- Çêkirina SQL, şîrkirina demdirêjî, formatkirina JSON/CSV û mantiqa parçekirina bi hashê.
- Bersivdayêrê sivik ê PG Wire ku li ser bingeha guhdarvanê `pg/net` hatiye avakirin: piştgirî dide nasnameya nivîsa sade û SCRAM-SHA-256, `shell -c`, piştrastkirina derbasandina DDL ya `billing current` û `org create`, herwiha derbasandina `42501`.
- `sslmode=allow` piştî ku girêdana nivîsa sade bi şaşiya `28000` were redkirin, ji nû ve digihîje û derbasî TLS dibe; heta heke şaşiya `hash_page` jî çêbibe, girêdan dikare ji nû ve were bikaranîn.
- PostgreSQL TCP û xala `SSLRequest` simulasyon bike, û piştrast bike ka `doctor` dema ku port nayê gihîştin an jî TLS-ya xwestî tê redkirin koda derketinê ya ne-sifir vedigere.
