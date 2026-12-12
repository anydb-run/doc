# anydb_cli

`anydb` babetara yekgirtî ya hilberîna komandeyan a anydb ye: hem klijenta navxewandî ya PostgreSQL v3 ya bi Rustê saf e, hem jî amûra yek-cihê ya operasyon û çalakdariyê ji bo tenant, bingehna, rol, dubarekirin û bayixistin e. Navê binary `anydb` e, navê crate `anydb_cli` e, bi qasîdmirbûnê li `app/embed` nayî girêdayî, ji ber vê yekê dikare paralel bi motorê veavakirî were avakirin.

Qata protokola rasterast qatbendikarî û veguhastina TLS ya [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) bikar tîne, pakêtên destpêkê, SCRAM-SHA-256, û kodkirin/jîkodkirina `RowDescription` û `DataRow` jî ji [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) wermegirte. Keyspace û fermanên lêkolînî bi PD HTTP API v2 ve têne gihîştin; armancgira destpêkirina runtime ya klijenta TiKV ne.

## Taybetmendî

- Runtime ya `hio` ya serê yek; girêdan, TLS û daxwazên PD HTTP hemû li ser serê heyî temam dibin, rewşa parvekirî ya navbera threadan tune ye.
- `clap_args` ji analîzkirina rêza komandê berpirs e, `--version` / `--help` ya xweber piştgirî dike; her fermana jêyî rûpela alîkariyê xwe ya serbixwe heye.
- `serde_nt` daneyên NestedText dibêje; sererastî sabît e: rêza komandê > guhêzbarîyên hawîrdorê > `.nt` > nirxên bingehîn.
- Navxweşî piştgiriya cleartext, MD5 û SCRAM-SHA-256 (RFC 5802 / 7677) dike.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` û `--no-tls` ewlehiya veguhastinê kontrol dikin; `--no-tls` sererastiya herî bilind heye.
- Encam wek tabloyê rastkirî, CSV an JSON têne derxistin; di JSON de, hejmarên temam, qatî û rast/şaş wekî cûreyên xwe yên bingehîn dimînin, yên din wekî rêz tên derxistin.
- Dema `42501` ji alî server ve tê veguhastin, pêvajo bi koda ne-sifirê diguhê û HINT-a bi îcarbûnê çap dike.

## Avakirin û Çalakkirin

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Rasterast jî dikare were çalakkirin:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Vebijarkekî Giştî

| Vebijark | Ravekirin |
| --- | --- |
| `--host <HOST>` | Adresa PostgreSQL / anydbd, bingehîn `127.0.0.1` |
| `--port <PORT>` | Port, bingehîn `5432` |
| `--user <USER>` | Rola navxweşiyê, dikare wek `role@tenant` were nivîsîn |
| `--password <PASSWORD>` | Şîfr; dema nayê dayîn, ji `PGPASSWORD` tê xwendin |
| `--database <DATABASE>` | Bingehna armancgira |
| `--tenant <TENANT>` | Tenant-a mebestê; sererastiya wê ji tenant-a di `role@tenant` de zêdetir e |
| `--keyspace-prefix <PREFIX>` | Pêşgira keyspace ya API v2, bingehîn `anydb` |
| `--pd <PD>` | Adresa PD HTTP, bingehîn `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Bi zorî metîna rasterast, `sslmode` tê paşguhkirin |
| `--format <FORMAT>` | `table`, `json`, `csv`, bingehîn `table` |
| `--config <PATH>` | Daneya `.nt` a daneyan dibêje |

`--keyspace-prefix` ya bi awayekî zelal dayî wek parametera destpêkê `keyspace` ji bo anydbd tê şandin û di heman demê de ji fermanên jêyî `keyspace` / `doctor` re ji gihîştina PD API v2 ve tê bikaranîn.

Marqê navxweşiyê bi `pg/server` ve lihevhatî ye:

1. `--tenant` bi parametera destpêkê `tenant` û `options=-c tenant=...` tê veguhastin.
2. `--user role@tenant` navê rolê yekgirtî rasterast dide serverê da ku were berçavkirin.
3. TLS SNI `--host` bikar tîne; dema sîfîl li gorî rêzeya `<tenant>.domain` tê girtin, server tenant ji nîşana çepî ya herî nêzîk digire.

## Daneya Daneyan

Mîna daneyên NestedText:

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

`default_tenant_timeout` tenê dema `tenant create` / `tenant set-timeout` tu parametera demê zelal nede, wek `statement_timeout`-a bingehîn e. CLI tu sînorê giştî yê qatî nîne; sînorê dawî nirxa herî biçûk a ne-sifir a çar qatan e: tenant, bingehna, rol û mebest.

## Fermanên Jêyî

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` dikare were dubarekirin. Di moda navxewandî de, ferman bi `;` dawî dibin; `\q`, `quit`, `exit` derdikevin. `RowDescription` û `DataRow` rasterast ji qata protokolê ve tên berçavkirin; moda tabloyê rêzan kom dike da ku firehiya stûnan were hesibandin; CSV / JSON jî piştgirî dibin.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` bi bingehîn tenê bar dike; dema tune be, `--auto-create` zêde bike da ku `POST /pd/api/v2/keyspaces` were bikaranîn. `state` dema rewş ne `ENABLED` be, koda derketinê ya ne-sifir vedigerîne.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` `SET anydb.tenant` di mebesta heyî de çalak dike, piştî derketina pêvajoyê nayê parastin; di fermanên dûre de `--tenant acme` bi zelalî bidin.

Parametrên demê peşgira `ms`, `s`, `m`, `h`, `d` piştgirî dikin û `CREATE TENANT ... WITH (...)` an `ALTER TENANT ... SET (...)` çêdikin.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Dema `SET` sînorê qatî yê tenant-a heyî derbas bike an sînorê nav-tenantê bike `0`, server `42501` vedigerîne; CLI wê wekî ye nîşan dike û dibêje nirxê kêm bike an `TenantAdmin` bi nav bike. `RESET` qata jêyî dide ku sînorê qatî yê tenantê ji nû ve bistîne.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rolan di `SYS_META_ROLE` de (tabloya fîzîkî 14) tên parastin, li gorî tenantê veqetandî ne; rolekî bi heman navê di tenantên din de nabin dîtin. `--conn-limit` û sînorên demê jî bi sînorê qatî yê tenant ve girêdayî ne.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` li gorî `ORDER BY <pk>` parçekirina keysetê dike (`WHERE (pk...) > (last_pk...)`), bi awayekî herikbar heşên XOF ên diyarker ên 256-bit (`ihash`) ji rê ve hesab dike, xerckirina bîranînê O(1) e. Di her blokê de hejmara rêzan û heş tên berawirdkirin; cihê yekem ê cudahiyê hejmara rêzên piştrastkirî derdixe û koda derketinê ya ne-sifir vedigere. `--sslmode` / `--no-tls` li her du aliyan bi hev re bandor dikin.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Tenê daxwazên xwendinê li ser `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` û `pg_billing_usage_daily` tên kirin. Dema ku forma giştî ya `export` wek `table` be, bi xweber derbasî CSV dibe; ji bo derxistina JSON dikare `--format json` were bikaranîn.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Bi rêzê guhertoya PD, rewşa keyspace-a API v2, hejmara Region-an, lîsteya Store-an (bi `slow_score` re, heke PD ew peyda bike) û girêdana plain-text a portê PostgreSQL û bersiva `SSLRequest` tên kontrolkirin. Heke tespîtkirina PD, TiKV (hejmara Region-an an rewşa Store-an) an PostgreSQL têk biçe, an keyspace tune be, nehatibe çalak kirin, Store offline be, tombstone hebe an `slow_score` ji 1 mezintir be, koda derketinê ya ne-sifir tê vegerandin; encamên teşxîsê bi tevahî tên derxistin.

## Şiroveya TLS

- `disable`: tenê `StartupMessage` ya plain-text tê şandin.
- `allow`: pêşî `StartupMessage` ya plain-text tê şandin; heke server red bike (wek `28000`), ji nû ve tê girêdan û bi `SSLRequest` bo TLS tê bilindkirin. Bi libpq re yek e.
- `prefer`: pêşî `SSLRequest` tê şandin; heke server qebûl bike, bo TLS tê bilindkirin; heke red bike an handshake têk biçe, ber bi plain-text ve tê vegerandin.
- `require`: bilindkirina bo TLS mecbûrî ye, lê sertîfîka nayê piştrastkirin (wateya wê bi libpq re yek e).
- `verify-ca`: zincîra sertîfîkayan tê piştrastkirin lê navê hostê nayê piştrastkirin; `verify-full`: hem zincîra sertîfîkayan hem jî navê hostê tên piştrastkirin. Sertîfîkaya kokê pêşî ji `SSL_CERT_FILE` tê xwendin; heke tune be, bi rêzê bundle-ên sîstêmê yên gelemperî (riyên Debian, RHEL, Alpine û hwd.) tên ceribandin, û di dawiyê de ber bi peldanka `SSL_CERT_DIR` ve tê vegerandin.

## Sînorên naskirî

- `repl slot-status` LSN-a xav a `pg_replication_slots` derdixe; derengmayîna dawi-bi-dawi ya `pgoutput` û `ResolvedTs` ya TiKV hewceyê girêdana rasterast bi runtime-a TiKV/CDC re ne, ev CLI ew girêdan ava nake.
- `doctor` agahiyên PD, keyspace, hejmara giştî ya Region-an, tenduristiya Store-an (bi `slow_score` ya ku PD eşkere dike re) û gihîştina portê PG dide; belavbûna Region-an a her tabloyê û xalên germ hewceyê navgînên statîstîkê yên zêde yên PD ne.

## Test

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Hêmanên testê:

- Analîzkirina `clap_args`, pêşengiya mîhengên `serde_nt`, `--sslmode` / `--no-tls` û formatkirina armancên `role@tenant`.
- Çêkirina SQL, analîzkirina demdirêjî, formatkirina JSON/CSV û lojîka parçekirina heşê.
- Bersivdêrek sivik a PG Wire ku bi guhdarvanê `pg/net` hatiye avakirin: otentîkasyona cleartext û SCRAM-SHA-256, `shell -c`, `billing current`, piştrastkirina DDL-ên `tenant create` bi awayekî wekî-hûn, û derbasbûna `42501`.
- `sslmode=allow` piştî ku plain-text bi `28000` tê redkirin, ji nû ve digire û bo TLS bilind dike; piştî xeletiya `hash_page` jî girêdan dikare ji nû ve were bikaranîn.
- Endpointên PD û PG tên simulasyonkirin, da ku were piştrastkirin ku dema Store offline an barê giran hebe, hejmara Region-an tune be, an TLS-ya mecbûrî were redkirin, `doctor` koda derketinê ya ne-sifir vedigere.
