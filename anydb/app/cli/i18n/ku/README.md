# anydb_cli

`anydb` xalê destpêkê ya yekgirtî ya xetê fermanan e ji bo anydb: ew hem xerîdarê interaktîf ê bi Rusta saf ji bo PostgreSQL v3 e, hem jî amûra yek-cih a operasyonan ji bo rêxistin, daneygeh, rol, dubarekirin û hejmarkirinê ye. Navê binarî `anydb` e, navê crate `anydb_cli` e, û bi qestî xwe ji `app/embed` dûr digire da ku bikaribe bi awayekî paralel bi motora embedded re were avakirin.

Qata protokolê rasterast çarçovekirin û veguhastina TLS ji [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) vedigire, û pakêtên destpêkê, SCRAM-SHA-256, `RowDescription` û kodkirin/vekirina `DataRow` ji [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Fermanên keyspace û kontrola tenduristiyê bi rêya PD HTTP API v2 tên gihîştin û ne hewce ye ku dema xebitandina xerîdarê TiKV were destpêkirin.

## Taybetmendî

- Di xebitandina `hio` ya yek-kokeyî de, girêdan, TLS û daxwazên PD HTTP hemû li ser heman kokeyê tên rêvebirin, bêyî rewşek hevpar di navbera têran de.
- `clap_args` şîrkirina xetê fermanan rave dike û piştgirî dide `--version` / `--help`-a xweber; her fermanê jêrîn xwedî rûpela alîkariyê ya taybet e.
- `serde_nt` konfîgurasyona NestedText dixwîne; pêşengî bi awayekî sabît wiha ye: xetê fermanan > guherokên hawîrdorê > `.nt` > nirxên bingehîn.
- Destnîşankirin piştgirî dide nivîsa zelal, MD5 û SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` û `--no-tls` ewlehiya veguhastinê kontrol dikin; `--no-tls` pêşengiya herî bilind heye.
- Encam bi awayekî yekgirtî wek tabloyên rêzkirî, CSV an JSON tên derxistin; di JSONê de, hejmarên tam, hejmarên bi xalê movik û nirxên boolean cureyên xwe yên xwezayî diparêzin, lê hemû nirxên din wek rêzik tên derxistin.
- Dema ku server `42501` vedigere, pêvajoyê bi koda ne-sifir derdikeve û HINTekî karbar çap dike.

## Avakirin û Xebitandin

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Hûn dikarin rasterast jî wê bixebitînin:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Vebijarkên Gerdûnî

| Vebijark | Desbirkirin |
| --- | --- |
| `--host <HOST>` | Adresa PostgreSQL / anydbd, bingehîn `127.0.0.1` |
| `--port <PORT>` | Port, bingehîn `5432` |
| `--user <USER>` | Rolê têketinê, ku dikare wek `role@org` were nivîsandin |
| `--password <PASSWORD>` | Şîfre; heke neyê dayîn, ji `PGPASSWORD` tê xwendin |
| `--database <DATABASE>` | Daneygeha hedefê |
| `--org <ORG>` | Rêxistina civînê; li ser rêxistina di `role@org` de pêşengiyê dike |
| `--keyspace-prefix <PREFIX>` | Pêşêka keyspace ya API v2, bingehîn `anydb` |
| `--pd <PD>` | Adresa PD HTTP, bingehîn `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Tekstaneyê mecbûr bike, `sslmode` paşguh bike |
| `--format <FORMAT>` | `table`, `json`, `csv`; standard `table` e |
| `--config <PATH>` | Fîlîleke sazkirinê ya `.nt` dixwîne |

Heke `--keyspace-prefix` bi awayekî eşkere were dayîn, ew wekî parametreya destpêkê ya `keyspace` ji anydbd re tê şandin û di heman demê de ji aliyê fermanên jêrîn ên `keyspace` / `doctor` ve ji bo gihîştina API-ya PD v2 tê bikaranîn.

Rêçûna têketinê bi `pg/server` re hevaheng e:

1. `--org` bi rêya parametreya destpêkê ya `org` û `options=-c org=...` tê derbas kirin.
2. `--user role@org` navê rola pêkhatî rasterast ji bo çareserkirinê dişîne serverê.
3. SNI-ya TLS `--host` bi kar tîne; dema ku sertîfîkayek rêbaza `<org>.domain` guherîne, server orgê ji labela herî çepê ve çareser dike.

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
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` tenê dema ku di `org create` / `org set-timeout` de tu parametreên demdestê bi awayekî eşkere nehatine diyarkirin, wekî paşveçûn ji bo `statement_timeout` kar dike. CLI-yê sînoreke giştî ya hişk datîne; sînorê bandorker nirxa herî biçûk a ne-sifir di navbera qatên org, bingeha daneyan, rol û danûstandinê de ye.

## Fermanên Jêrîn

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` dikare gelek caran were bikaranîn. Di moda interaktîf de, daxuyaniyên bi `;` bi dawî dibin, û `\q`, `quit` an `exit` danûstandinê bi dawî dikin. `RowDescription` û `DataRow` rasterast ji aliyê qata protokolê ve tên şîfrekirin; moda tabloyê rêzikan berhev dike da ku firehiya stûnan hesab bike; CSV / JSON jî tên piştgirîkirin.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` bi standardê tenê barkirinê pêk tîne; heke keyspace tune be, `--auto-create` zêde bike da ku daxwazek `POST /pd/api/v2/keyspaces` were şandin. `state` dema ku rewş `ENABLED` nebe, koda derketinê ya ne-sifir vedigerîne.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` di danûstandina heyî de `SET anydb.org` pêk tîne û piştî derketina pêvajoyê nayê parastin; fermanên paşîn divê `--org acme` bi awayekî eşkere derbas bikin.

Parametreyên demderengî paşgirên `ms`, `s`, `m`, `h` û `d` piştgirî dikin, ku `CREATE ORG ... WITH (...)` an `ALTER ORG ... SET (...)` diafirînin.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Dema ku `SET` ji sînorê heyî yê org derbas bibe an jî sînorê nav-orgê li `0` saz bike, server `42501` vedigere; CLI wê wekî xwe nîşan dide û pêşniyar dike ku nirx were kêm kirin an bi `OrgAdmin` re têkilî were dayîn. `RESET` dibe sedem ku qata zarok sînorê orgê ji nû ve mîras bigire.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rol di `SYS_META_ROLE` (tabloya fizîkî 14) de tên hilanîn û li gorî orgê tên veqetandin; rolek bi heman navê di orgên din de nayê dîtin. `--conn-limit` û sînorên demderengî jî bi heman awayî bi sînorê jorîn ê orgê tên sînordarkirin.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` bi rêya `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) ragirtina komekeyan pêk tîne û bi awayekî rêz bi rêz, bi bîra O(1), herikîna heşê XOF-ê ya diyarker a 256-bit (`ihash`) hesab dike. Her blok hejmara rêzan û heşê berawird dike; dema ku yekem cudahî derkeve, hejmara rêzên piştrastkirî derdixe û koda derketinê ya ne-sifir vedigere. `--sslmode` / `--no-tls` her du alî bi hev re bandor dikin.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Pirsên tenê-xwendinê li ser `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` û `pg_billing_usage_daily` tên kirin. Dema ku forma giştî `table` be, `export` bixweber vedigere CSV-ê; ji bo derxistina bi JSON-ê `--format json` bi kar bînin.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Bi rêzûrêziyê, guhertoya PD, rewşa keyspace-a API v2, hejmara Herêman, lîsteya Store-an (bi `slow_score` ve heke PD wê peyda bike) û girêdana plaintextê û bersiva `SSLRequest` li ser portê PostgreSQL kontrol dike. Koda derketinê ya ne-sifir tê vegerandin dema ku sondên PD, TiKV (hejmara Herêman an rewşa Store) an PostgreSQL têk biçin, an keyspace-ek tune be an were deaktivkirin, Store-ek offline an tombstoned be, an `slow_score` ji 1ê derbas bibe; encama tam a teşhîsê hîn jî tê hilberandin.

## Têbînîyên TLS

- `disable`: Tenê `StartupMessage`-eke plaintext dişîne.
- `allow`: Pêşî `StartupMessage`-eke plaintext dişîne; heke server wê red bike (mînak, `28000`), ji nû ve girêdide û bi rêya `SSLRequest` derbasî TLS dibe. Lihevhatî bi libpq re.
- `prefer`: Pêşî `SSLRequest` dişîne; heke server wê qebûl bike derbasî TLS dibe, heke red bike an handshake têk biçe vedigere plaintextê.
- `require`: Derbasbûna TLS mecbûrî ye, lê sertîfîka nayê piştrastkirin (lihevhatî bi semantîka libpq re).
- `verify-ca`: Zincîra sertîfîkayê piştrast dike lê navê hostê na; `verify-full`: hem zincîre û hem jî navê hostê piştrast dike. Sertîfîka kokê pêşî ji `SSL_CERT_FILE` tê xwendin; wekî din, pakêtên hevpar ên pergalê (Debian, RHEL, Alpine û rêçên din) bi rêzê tên ceribandin, û di dawiyê de ber bi peldanka `SSL_CERT_DIR` ve tê veguhastin.

## Sînordariyên naskirî

- `repl slot-status` LSN-a raw ji `pg_replication_slots` derdixe; derengiya ser-ber-ber ji `pgoutput` û `ResolvedTs` ya TiKV ve girêdanek rasterast bi runtime-a TiKV/CDC re dixwaze, ku ev CLI ew ava nake.
- `doctor` PD, keyspace, hejmara giştî ya Herêman, tenduristiya Store-an (bi `slow_score` ve ku PD eşkere dike) û gihîştina portê PG rapor dike; belavbûna Herêman li gorî tabloyan û tespîtkirina hotspotan hewceyê navrûyên statîstîkî yên zêde yên PD ne.

## Test

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Dawîhatina testê:

- Parsekirina `clap_args`, pêşîniya konfîgurasyona `serde_nt`, `--sslmode` / `--no-tls` û formatkirina hedefê ya `role@org`.
- Çêkirina SQL, parsekirina demdirêjî, formatkirina JSON/CSV û mantiqa parçekirina hashê.
- Bersivderekî sivik ê PG Wire ku li ser guhdarvanekî `pg/net` hatiye avakirin: piştrastkirina plaintext û SCRAM-SHA-256, `shell -c`, derbasbûna DDL ya `billing current` û `org create` ji bo piştrastkirinê, û derbasbûna `42501`.
- `sslmode=allow` piştî ku plaintext bi `28000` tê redkirin ji nû ve girêdide û derbasî TLS dibe; piştî xeletiya `hash_page` jî girêdan dikare ji nû ve were bikaranîn.
- Simûle dike dawiya PD û PG da ku piştrast bike ku `doctor` koda derketinê ya ne-sifir vedigere dema ku Storeek ji torê derketiye an jî zêde bar e, hejmara Herêman tune ye, an jî TLS-a pêwîst tê redkirin.
