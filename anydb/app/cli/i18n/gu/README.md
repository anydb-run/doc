# anydb_cli

`anydb` એ anydbનું એકીકૃત કમાન્ડ-લાઇન એન્ટ્રી પોઇન્ટ છે: તે શુદ્ધ Rustમાં અમલમાં મૂકાયેલ PostgreSQL v3 ઇન્ટરેક્ટિવ ક્લાઇન્ટ હોવા ઉપરાંત ટેનન્ટ, ડેટાબેઝ, રોલ, રેપ્લિકેશન અને બિલિંગ માટેનું વન-સ્ટોપ ઓપરેશન્સ અને મેઇન્ટેનન્સ ટૂલ પણ છે. બાઇનરીનું નામ `anydb` અને crateનું નામ `anydb_cli` છે; તે જાણીજોઈને `app/embed` પર નિર્ભર નથી, તેથી તેને એમ્બેડેડ એન્જિન સાથે સમાંતર રીતે બિલ્ડ કરી શકાય છે.

પ્રોટોકોલ સ્તર [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)ના ફ્રેમિંગ અને TLS ટ્રાન્સમિશન તથા [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)ના સ્ટાર્ટઅપ પેકેટ, SCRAM-SHA-256, `RowDescription` અને `DataRow` એન્કોડિંગ-ડિકોડિંગનો સીધો પુનઃઉપયોગ કરે છે. keyspace અને નિરીક્ષણ કમાન્ડો PD HTTP API v2 દ્વારા ઍક્સેસ થાય છે, તેથી TiKV ક્લાઇન્ટ રનટાઇમ શરૂ કરવાની જરૂર પડતી નથી.

## સુવિધાઓ

- સિંગલ-કોર `hio` રનટાઇમમાં કનેક્શન, TLS અને PD HTTP અનુરોધો બધા વર્તમાન કોર પર પૂર્ણ થાય છે; થ્રેડ્સ વચ્ચે કોઈ સ્ટેટ શેર થતી નથી.
- `clap_args` કમાન્ડ-લાઇન પાર્સિંગ સંભાળે છે અને સ્વચાલિત `--version` / `--help`ને સપોર્ટ કરે છે; દરેક સબકમાન્ડનું પોતાનું મદદ પૃષ્ઠ છે.
- `serde_nt` NestedText કૉન્ફિગરેશન વાંચે છે; પ્રાથમિકતાનો ક્રમ કાયમી રીતે કમાન્ડ-લાઇન > પર્યાવરણ ચલો > `.nt` > ડિફૉલ્ટ મૂલ્યો રહે છે.
- પ્રમાણીકરણ cleartext, MD5 અને SCRAM-SHA-256 (RFC 5802 / 7677)ને સપોર્ટ કરે છે.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` અને `--no-tls` ટ્રાન્સમિશન સુરક્ષા નિયંત્રિત કરે છે; `--no-tls`ને સૌથી વધુ પ્રાથમિકતા છે.
- પરિણામોનું એકીકૃત આઉટપુટ અલાઇન્ડ ટેબલ, CSV અથવા JSONમાં આપવામાં આવે છે; JSONમાં પૂર્ણાંક, ફ્લોટિંગ-પોઇન્ટ અને બૂલિયન મૂલ્યોના મૂળ ટાઇપ જાળવી રાખવામાં આવે છે, જ્યારે બાકીના મૂલ્યો સ્ટ્રિંગ તરીકે આઉટપુટ થાય છે.
- `42501` સર્વર તરફથી પાછો આવે ત્યારે પ્રક્રિયા શૂન્યેતર કોડ સાથે બંધ થાય છે અને કાર્યવાહી કરી શકાય તેવો HINT પ્રિન્ટ કરે છે.

## બિલ્ડ અને ચલાવવું

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

તમે સીધું પણ ચલાવી શકો છો:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## વૈશ્વિક વિકલ્પો

| વિકલ્પ | વિવરણ |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd સરનામું, ડિફૉલ્ટ `127.0.0.1` |
| `--port <PORT>` | પોર્ટ, ડિફૉલ્ટ `5432` |
| `--user <USER>` | લૉગિન રોલ, `role@tenant` સ્વરૂપે લખી શકાય છે |
| `--password <PASSWORD>` | પાસવર્ડ; ન આપવામાં આવે તો `PGPASSWORD` વાંચે છે |
| `--database <DATABASE>` | લક્ષ્ય ડેટાબેઝ |
| `--tenant <TENANT>` | સેશન ટેનન્ટ; `role@tenant`માંના ટેનન્ટ પર પ્રાધાન્ય ધરાવે છે |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace પ્રીફિક્સ, ડિફૉલ્ટ `anydb` |
| `--pd <PD>` | PD HTTP સરનામું, ડિફૉલ્ટ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | બળજબરીથી પ્લેઇનટેક્સ્ટ વાપરે છે અને `sslmode`ને અવગણે છે |
| `--format <FORMAT>` | `table`, `json`, `csv`, ડિફૉલ્ટ `table` |
| `--config <PATH>` | `.nt` કૉન્ફિગરેશન ફાઇલ વાંચે છે |

સ્પષ્ટપણે આપેલ `--keyspace-prefix` સ્ટાર્ટઅપ પેરામીટર `keyspace` તરીકે anydbdને મોકલવામાં આવે છે, અને સાથે જ `keyspace` / `doctor` સબકમાન્ડોને PD API v2 ઍક્સેસ કરવા માટે પણ ઉપલબ્ધ રહે છે.

લૉગિન રૂટિંગ `pg/server` સાથે સુસંગત છે:

1. `--tenant` સ્ટાર્ટઅપ પેરામીટર `tenant` અને `options=-c tenant=...` દ્વારા પાસ કરવામાં આવે છે.
2. `--user role@tenant` સંયુક્ત રોલ નામ સીધું સર્વરને પાર્સિંગ માટે સોંપે છે.
3. TLS SNI `--host` વાપરે છે; જ્યારે સર્ટિફિકેટ `<tenant>.domain` કન્વેન્શન અનુસાર ઓવરરાઇડ થાય છે, ત્યારે સર્વર સૌથી ડાબા લેબલ પરથી ટેનન્ટ મેળવે છે.

## કૉન્ફિગરેશન ફાઇલ

NestedText કૉન્ફિગરેશનનું ઉદાહરણ:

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

`default_tenant_timeout` માત્ર ત્યારે જ `statement_timeout`ના વૈકલ્પિક મૂલ્ય તરીકે લાગુ થાય છે જ્યારે `tenant create` / `tenant set-timeout`માં કોઈ ટાઇમઆઉટ પેરામીટર સ્પષ્ટપણે આપવામાં ન આવે. CLI કોઈ વૈશ્વિક કઠોર ઉપરલીમા લાગુ કરતું નથી; અંતિમ મર્યાદા ટેનન્ટ, ડેટાબેઝ, રોલ અને સેશન એમ ચાર સ્તરોમાંથી શૂન્યેતર સૌથી નાનું મૂલ્ય લઈને નક્કી થાય છે.

## સબકમાન્ડો

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c`ને વારંવાર ઉપયોગ કરી શકાય છે. ઇન્ટરેક્ટિવ મોડમાં `;` થી વાક્ય સમાપ્ત થાય છે, જ્યારે `\q`, `quit`, `exit` બહાર નીકળે છે. `RowDescription` અને `DataRow`નું પાર્સિંગ સીધું પ્રોટોકોલ સ્તર દ્વારા થાય છે; ટેબલ મોડ કૉલમની પહોળાઈ ગણવા માટે હરોફ એકત્ર કરે છે; CSV / JSON પણ સપોર્ટ કરે છે.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ડિફૉલ્ટ રીતે માત્ર લોડ કરે છે; જો તે ગેરહાજર હોય તો `--auto-create` ઉમેરીને `POST /pd/api/v2/keyspaces` પર જવામાં આવે છે. જ્યારે સ્ટેટ `ENABLED` ન હોય ત્યારે `state` શૂન્યેતર એક્ઝિટ કોડ પાછો આપે છે.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` વર્તમાન સેશનમાં `SET anydb.tenant` અમલમાં મૂકે છે, પરંતુ પ્રક્રિયા બંધ થયા પછી તે જાળવી રાખતું નથી; ત્યારપછીના કમાન્ડોમાં કૃપા કરીને સ્પષ્ટપણે `--tenant acme` પાસ કરો.

ટાઇમઆઉટ પેરામીટર `ms`, `s`, `m`, `h`, `d` સફિક્સને સપોર્ટ કરે છે અને `CREATE TENANT ... WITH (...)` અથવા `ALTER TENANT ... SET (...)` જનરેટ કરે છે.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` વર્તમાન ટેનન્ટની ઉપરલીમા ઓળંગે અથવા ટેનન્ટની અંદરની ઉપરલીમા `0` પર સેટ કરે ત્યારે સર્વર `42501` પાછો આપે છે; CLI તેને જેમ છે તેમ દર્શાવે છે અને મૂલ્ય ઘટાડવા અથવા `TenantAdmin`નો સંપર્ક કરવા સૂચન કરે છે. `RESET` અનુચર સ્તરોને ટેનન્ટની ઉપરલીમા ફરીથી વારસામાં લેવા દે છે.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

રોલ્સ `SYS_META_ROLE` (ફિઝિકલ ટેબલ 14)માં સંગ્રહિત થાય છે અને ટેનન્ટ અનુસાર અલગ રાખવામાં આવે છે; સમાન નામના રોલ અન્ય ટેનન્ટમાં દેખાતા નથી. `--conn-limit` અને ટાઇમઆઉટની ઉપરલીમાઓ પણ ટેનન્ટની ટોચની મર્યાદા દ્વારા મર્યાદિત છે.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` એ `ORDER BY <pk>` અનુસાર keyset પેજિંગ કરે છે (`WHERE (pk...) > (last_pk...)`), હરોળ-દર-હરોળ સ્ટ્રીમિંગ 256-બિટ નિશ્ચિત XOF હેશ (`ihash`) ગણે છે, અને મેમરી વપરાશ O(1) રહે છે. દરેક બ્લોકમાં હરોળોની સંખ્યા અને હેશની તુલના કરવામાં આવે છે; પહેલા તફાવત પર ચકાસાયેલી હરોળોની સંખ્યા આઉટપુટ કરીને બિન-શૂન્ય એક્ઝિટ કોડ પરત કરવામાં આવે છે. `--sslmode` / `--no-tls` બંને છેડા પર એકસાથે અસરકારક થાય છે.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

માત્ર-વાંચન ક્વેરીઓ `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` અને `pg_billing_usage_daily` છે. `export` જ્યારે ગ્લોબલ ફોર્મેટ `table` હોય ત્યારે સ્વચાલિત રીતે CSV પર સ્વિચ થાય છે; JSON એક્સપોર્ટ કરવા માટે `--format json` નો ઉપયોગ કરી શકાય છે.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ક્રમશઃ PD વર્ઝન, API v2 keyspace સ્થિતિ, Region સંખ્યા, Store યાદી (`slow_score` સહિત, જો PD તે ઉપલબ્ધ કરાવતું હોય), તથા PostgreSQL પોર્ટ પરની પ્લેન-ટેક્સ્ટ કનેક્ટિવિટી અને `SSLRequest` પ્રતિભાવની તપાસ કરવામાં આવે છે. PD, TiKV (Region સંખ્યા અથવા Store સ્થિતિ) અથવા PostgreSQL ડિટેક્શન નિષ્ફળ જાય, અથવા keyspace ગુમ હોય, સક્રિય ન હોય, Store ઑફલાઇન હોય, tombstone હોય અથવા `slow_score` 1 કરતાં વધુ હોય તો બિન-શૂન્ય એક્ઝિટ કોડ પરત કરવામાં આવે છે; તેમ છતાં સંપૂર્ણ નિદાન પરિણામ આઉટપુટ થાય છે.

## TLS વિવરણ

- `disable`: માત્ર પ્લેન-ટેક્સ્ટ `StartupMessage` મોકલે છે.
- `allow`: પહેલાં પ્લેન-ટેક્સ્ટ `StartupMessage` મોકલે છે; સર્વર દ્વારા નકારવામાં આવે તો (જેમ કે `28000`) ફરીથી જોડાણ કરીને `SSLRequest` દ્વારા TLS માટે અપગ્રેડ કરે છે. libpq સાથે સુસંગત.
- `prefer`: પહેલાં `SSLRequest` મોકલે છે; સર્વર સ્વીકારે તો TLS માટે અપગ્રેડ કરે છે, નકારે અથવા હેન્ડશેક નિષ્ફળ જાય તો પ્લેન-ટેક્સ્ટ પર પાછું ફરે છે.
- `require`: TLS અપગ્રેડ ફરજિયાત છે, પરંતુ પ્રમાણપત્રની ચકાસણી કરતું નથી (libpq સાથે સમાન અર્થ).
- `verify-ca`: પ્રમાણપત્ર-ચેઇનની ચકાસણી કરે છે, પરંતુ હોસ્ટનામની નહીં; `verify-full`: પ્રમાણપત્ર-ચેઇન અને હોસ્ટનામ બંનેની ચકાસણી કરે છે. રૂટ પ્રમાણપત્ર માટે પહેલાં `SSL_CERT_FILE` વાંચવામાં આવે છે; તે ન મળે તો સામાન્ય સિસ્ટમ બંડલ (Debian, RHEL, Alpine વગેરેના પાથ) ક્રમશઃ તપાસવામાં આવે છે અને અંતે `SSL_CERT_DIR` ડિરેક્ટરી પર પાછું ફરવામાં આવે છે.

## જાણીતી મર્યાદાઓ

- `repl slot-status` આઉટપુટમાં `pg_replication_slots` નું મૂળ LSN હોય છે; `pgoutput` નું એન્ડ-ટુ-એન્ડ વિલંબ અને TiKV નું `ResolvedTs` માટે TiKV/CDC સાથે સીધું જોડાણ જરૂરી છે, પરંતુ આ CLI એવું જોડાણ સ્થાપિત કરતું નથી.
- `doctor` PD, keyspace, Regionની કુલ સંખ્યા, Storeની સ્વાસ્થ્ય સ્થિતિ (PD દ્વારા ઉપલબ્ધ કરાવવામાં આવેલું `slow_score` સહિત) અને PG પોર્ટની પહોંચક્ષમતા વિશે માહિતી આપે છે; દરેક ટેબલ માટેના Region વિતરણ અને હોટસ્પોટ માટે વધારાના PD આંકડાકીય ઇન્ટરફેસ જરૂરી છે.

## પરીક્ષણ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

પરીક્ષણનો વ્યાપ:

- `clap_args` પાર્સિંગ, `serde_nt` કૉન્ફિગરેશન પ્રાથમિકતા, `--sslmode` / `--no-tls` અને `role@tenant` ટાર્ગેટનું ફોર્મેટિંગ.
- SQL જનરેશન, સમયગાળો પાર્સિંગ, JSON/CSV ફોર્મેટિંગ અને હેશ બ્લોકિંગ લોજિક.
- `pg/net` લિસનરનો ઉપયોગ કરીને બનાવેલું હળવું mock PG Wire રિસ્પોન્ડર: cleartext અને SCRAM-SHA-256 ઓથેન્ટિકેશન, `shell -c`, `billing current`, `tenant create` DDL ની મૂળ રૂપમાં ચકાસણી, તથા `42501` પાસ-થ્રુ.
- `sslmode=allow` પ્લેન-ટેક્સ્ટ `28000` દ્વારા નકારવામાં આવ્યા પછી ફરીથી જોડાણ કરીને TLS માટે અપગ્રેડ કરે છે; `hash_page` માં ભૂલ આવ્યા પછી પણ જોડાણનો પુનઃઉપયોગ કરી શકાય છે.
- PD અને PG એન્ડપોઇન્ટનું અનુકરણ કરીને ચકાસે છે કે ઑફલાઇન અથવા ઉચ્ચ-લોડવાળા Store, ગુમ થયેલી Region સંખ્યા અથવા જરૂરી TLS નકારવામાં આવે ત્યારે `doctor` બિન-શૂન્ય એક્ઝિટ કોડ પરત કરે છે.
