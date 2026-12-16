# anydb_cli

`anydb` એ anydb માટે એકીકૃત કમાન્ડ-લાઇન એન્ટ્રી પોઇન્ટ છે: તે PostgreSQL v3 માટે પ્યોર-રસ્ટ ઇન્ટરેક્ટિવ ક્લાયન્ટ તથા સંસ્થાઓ, ડેટાબેસ, ભૂમિકાઓ, રેપ્લિકેશન અને બિલિંગ માટે એક-સ્ટોપ ઓપરેશન્સ ટૂલ છે. બાઇનરીનું નામ `anydb` છે, ક્રેટનું નામ `anydb_cli` છે, અને તે જાણીજોઈને `app/embed` પર આધાર રાખવાથી ઊંકારી લે છે જેથી તેને એમ્બેડેડ એન્જિનની સાથે સમાંતર રીતે બનાવી શકાય.

પ્રોટોકોલ સ્તર [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) માંથી ફ્રેમિંગ અને TLS ટ્રાન્સપોર્ટને સીધું પુનઃઉપયોગ કરે છે, અને [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) માંથી સ્ટાર્ટઅપ પેકેટ્સ, SCRAM-SHA-256, `RowDescription` અને `DataRow` એનકોડિંગ/ડિકોડિંગને પુનઃઉપયોગ કરે છે. કીસ્પેસ અને હેલ્થ-ચેક કમાન્ડો PD HTTP API v2 દ્વારા ઍક્સેસ થાય છે અને TiKV ક્લાયન્ટ રનટાઇમ શરૂ કરવાની જરૂર નથી.

## સુવિધાઓ

- સિંગલ-કોર `hio` રનટાઇમ પર, કનેક્શનો, TLS અને PD HTTP રિક્વેસ્ટ્સ બધા જ વર્તમાન કોર પર સંભાળવામાં આવે છે, થ્રેડ્સ વચ્ચે કોઈ શેર્ડ સ્ટેટ નથી.
- `clap_args` કમાન્ડ-લાઇન પાર્સિંગને સંભાળે છે અને સ્વયંચાલિત `--version` / `--help`ને સમર્થન આપે છે; દરેક સબકમાન્ડનું પોતાનું સમર્પિત મદદ પૃષ્ઠ હોય છે.
- `serde_nt` નેસ્ટેડટેક્સ્ટ કૉન્ફિગરેશન વાંચે છે; પ્રાથમિકતા કમાન્ડ લાઇન > પર્યાવરણ ચલો > `.nt` > ડિફોલ્ટ તરીકે નક્કી છે.
- પ્રમાણીકરણ ક્લેરટેક્સ્ટ, MD5 અને SCRAM-SHA-256 (RFC 5802 / 7677)ને સમર્થન આપે છે.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` અને `--no-tls` ટ્રાન્સપોર્ટ સુરક્ષાને નિયંત્રિત કરે છે; `--no-tls`ને સૌથી ઊંચી પ્રાથમિકતા છે.
- પરિણામો સરખા રીતે સંરેખિત તાલિકાઓ, CSV અથવા JSON તરીકે આઉટપુટ થાય છે; JSONમાં, પૂર્ણાંકો, ફ્લોટિંગ-પોઇન્ટ સંખ્યાઓ અને બૂલિયન પોતાના મૂળ પ્રકારો જાળવે છે, જ્યારે અન્ય બધા મૂલ્યો સ્ટ્રિંગ તરીકે ઉત્સર્જિત થાય છે.
- જ્યારે સર્વર દ્વારા `42501` પાછો મોકલવામાં આવે છે, ત્યારે પ્રક્રિયા બિન-શૂન્ય કોડ સાથે સમાપ્ત થાય છે અને કાર્યવાહી યોગ્ય HINT મુદ્રિત કરે છે.

## બિલ્ડ અને રન

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

તમે તેને સીધું પણ ચલાવી શકો છો:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## વૈશ્વિક વિકલ્પો

| વિકલ્પ | વર્ણન |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd સરનામું, ડિફોલ્ટ `127.0.0.1` |
| `--port <PORT>` | પોર્ટ, ડિફોલ્ટ `5432` |
| `--user <USER>` | લૉગિન ભૂમિકા, જેને `role@org` તરીકે લખી શકાય છે |
| `--password <PASSWORD>` | પાસવર્ડ; જો પૂરું ન પાડવામાં આવે તો, `PGPASSWORD` વાંચે છે |
| `--database <DATABASE>` | લક્ષ્ય ડેટાબેઝ |
| `--org <ORG>` | સત્રનું સંગઠન; `role@org`માંના સંગઠન કરતાં વધુ પ્રાથમિકતા ધરાવે છે |
| `--keyspace-prefix <PREFIX>` | API v2 કીસ્પેસ પ્રીફિક્સ, ડિફોલ્ટ `anydb` |
| `--pd <PD>` | PD HTTP સરનામું, ડિફોલ્ટ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | `sslmode`ને અવગણીને ક્લેરટેક્સ્ટને ફરજિયાત બનાવે છે |
| `--format <FORMAT>` | `table`, `json`, `csv`; ડિફૉલ્ટ `table` |
| `--config <PATH>` | એક `.nt` કૉન્ફિગરેશન ફાઇલ વાંચે છે |

સ્પષ્ટપણે આપેલ `--keyspace-prefix` કોઈપણ anydbdને `keyspace` સ્ટાર્ટઅપ પેરામીટર તરીકે મોકલવામાં આવે છે અને સાથે જ `keyspace` / `doctor` સબકમાન્ડ્સ દ્વારા PD API v2 સુધી પહોંચવા માટે પણ ઉપયોગમાં લેવાય છે.

લૉગિન રૂટિંગ `pg/server` સાથે સુસંગત છે:

1. `--org`ને `org` સ્ટાર્ટઅપ પેરામીટર અને `options=-c org=...` દ્વારા પાસ કરવામાં આવે છે.
2. `--user role@org` સંયુક્ત રોલના નામને સીધા સર્વરને રિઝોલ્વ કરવા માટે પાસ કરે છે.
3. TLS SNI `--host`નો ઉપયોગ કરે છે; જ્યારે કોઈ સર્ટિફિકેટ `<org>.domain` પરંપરાને ઓવરરાઇટ કરે છે, ત્યારે સર્વર સૌથી ડાબી બાજુના લેબલમાંથી orgનું રિઝોલ્વ કરે છે.

## કૉન્ફિગરેશન ફાઇલો

NestedText કૉન્ફિગરેશનનું ઉદાહરણ:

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

`default_org_timeout` ફક્ત ત્યારે જ `statement_timeout` માટે ફૉલબૅક તરીકે કામ કરે છે જ્યારે `org create` / `org set-timeout`માં કોઈ ટાઇમઆઉટ પેરામીટર સ્પષ્ટપણે નિર્દિષ્ટ ન હોય. CLI કોઈ વૈશ્વિક કઠોર મર્યાદા મૂકતું નથી; અસરકારક મર્યાદા org, ડેટાબેઝ, રોલ અને સેશન સ્તરોમાંથી સૌથી નાનું શૂન્યેતર મૂલ્ય હોય છે.

## સબકમાન્ડ્સ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c`ને વારંવાર ઉપયોગમાં લઈ શકાય છે. ઇન્ટરૅક્ટિવ મોડમાં, સ્ટેટમેન્ટ્સ `;` પર સમાપ્ત થાય છે, અને `\q`, `quit`, અથવા `exit` સેશન સમાપ્ત કરે છે. `RowDescription` અને `DataRow`ને પ્રોટોકોલ સ્તર દ્વારા સીધા પાર્સ કરવામાં આવે છે; ટેબલ મોડ કૉલમની પહોળાઈઓની ગણતરી કરવા માટે રોઝ એકત્ર કરે છે; CSV / JSON પણ સપોર્ટ કરવામાં આવે છે.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ડિફૉલ્ટપણે માત્ર લોડ કરે છે; જો keyspace ગેરહાજર હોય, તો `POST /pd/api/v2/keyspaces` રિક્વેસ્ટ મોકલવા માટે `--auto-create` ઉમેરો. જ્યારે સ્ટેટ `ENABLED` ન હોય ત્યારે `state` શૂન્યેતર એક્ઝિટ કોડ પરત કરે છે.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` વર્તમાન સેશનમાં `SET anydb.org` ચલાવે છે અને પ્રોસેસ સમાપ્ત થયા પછી સ્થાયી રહેતું નથી; ત્યારબાદના કમાન્ડ્સે સ્પષ્ટપણે `--org acme` પાસ કરવું જોઈએ.

ટાઇમઆઉટ પેરામીટર્સ `ms`, `s`, `m`, `h`, અને `d` સફિક્સને સપોર્ટ કરે છે, જે `CREATE ORG ... WITH (...)` અથવા `ALTER ORG ... SET (...)` જનરેટ કરે છે.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

જ્યારે `SET` વર્તમાન org કેપથી વધી જાય છે અથવા intra-org કેપને `0` પર સેટ કરે છે, ત્યારે સર્વર `42501` પાછો આપે છે; CLI તેને જેમનું તેમ દર્શાવે છે અને મૂલ્ય ઘટાડવા અથવા `OrgAdmin` સાથે સંપર્ક કરવાનો સૂચન આપે છે. `RESET` કરવાથી ચાઇલ્ડ લેયર org કેપ ફરીથી ઇનહેરિટ કરે છે.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

રોલ્સ `SYS_META_ROLE` (ફિઝિકલ ટેબલ 14)માં સંગ્રહિત થાય છે અને org દ્વારા અલગ રાખવામાં આવે છે; સમાન નામ ધરાવતો રોલ અન્ય orgમાં દૃશ્યમાન નથી. `--conn-limit` અને ટાઇમઆઉટ કેપ પણ org સીમા દ્વારા મર્યાદિત રહે છે.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` કીસેટ પેજિનેશન `ORDER BY <pk>` દ્વારા કરે છે (`WHERE (pk...) > (last_pk...)`), અને O(1) મેમરી સાથે દરેક રોને સ્ટ્રીમિંગ રીતે 256-બિટ નિર્ધારિત XOF હેશ (`ihash`) ગણે છે. દરેક બ્લોકમાં રો કાઉન્ટ અને હેશની તુલના થાય છે; પહેલી અસંગતતા પર તે ચકાસાયેલા રોની સંખ્યા આઉટપુટ કરે છે અને શૂન્યેતર એક્ઝિટ કોડ પાછો આપે છે. `--sslmode` / `--no-tls` બંને છેડા પર એકસાથે લાગુ પડે છે.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, અને `pg_billing_usage_daily` પરની રીડ-ઓનલી ક્વેરીઝ. જો ગ્લોબલ ફોર્મેટ `table` હોય તો `export` સ્વચાલિત રીતે CSV પર ફેલબેક થાય છે; JSON તરીકે એક્સપોર્ટ કરવા માટે `--format json` નો ઉપયોગ કરો.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

ક્રમવાર રીતે PD વર્ઝન, API v2 કીસ્પેસની સ્થિતિ, રિજનની સંખ્યા, સ્ટોરની યાદી (જો PD દ્વારા પૂરી પાડવામાં આવે તો `slow_score` સહિત), તેમજ પ્લેનટેક્સ્ટ કનેક્ટિવિટી અને PostgreSQL પોર્ટ પરના `SSLRequest` પ્રતિભાવની તપાસ કરે છે. જો PD, TiKV (રિજનની સંખ્યા અથવા સ્ટોરની સ્થિતિ), અથવા PostgreSQL પ્રોબ્સ નિષ્ફળ જાય, અથવા કોઈ કીસ્પેસ ગુમાવેલી કે અક્ષમ હોય, કોઈ સ્ટોર ઑફલાઇન અથવા ટોમ્બસ્ટોન્ડ હોય, અથવા `slow_score` 1થી વધુ હોય, તો શૂન્યેતર એક્ઝિટ કોડ પાછો મોકલવામાં આવે છે; તેમ છતાં સંપૂર્ણ નિદાનાત્મક આઉટપુટ ઉત્પન્ન થાય છે.

## TLS સંબંધિત નોંધો

- `disable`: માત્ર પ્લેનટેક્સ્ટ `StartupMessage` મોકલે છે.
- `allow`: પહેલાં પ્લેનટેક્સ્ટ `StartupMessage` મોકલે છે; જો સર્વર તેને નકારી કાઢે (દા.ત., `28000`), તો ફરીથી જોડાણ કરીને `SSLRequest` દ્વારા TLSમાં અપગ્રેડ કરે છે. libpq સાથે સુસંગત.
- `prefer`: પહેલાં `SSLRequest` મોકલે છે; સર્વર સ્વીકારે તો TLSમાં અપગ્રેડ કરે છે, જ્યારે નકારી કાઢવામાં આવે અથવા હેન્ડશેક નિષ્ફળ જાય તો પ્લેનટેક્સ્ટ પર પાછું આવે છે.
- `require`: TLS અપગ્રેડ ફરજિયાત છે, પરંતુ પ્રમાણપત્રની ચકાસણી કરવામાં આવતી નથી (libpqના અર્થવિજ્ઞાન સાથે સુસંગત).
- `verify-ca`: પ્રમાણપત્રની શૃંખલાની ચકાસણી કરે છે, પરંતુ હોસ્ટનામની નહીં; `verify-full`: શૃંખલા અને હોસ્ટનામ બંનેની ચકાસણી કરે છે. રૂટ પ્રમાણપત્ર પહેલાં `SSL_CERT_FILE`માંથી વાંચવામાં આવે છે; અન્યથા, સામાન્ય સિસ્ટમ બંડલો (Debian, RHEL, Alpine અને અન્ય પાથ્સ)ની ક્રમવાર તપાસ કરવામાં આવે છે અને અંતે `SSL_CERT_DIR` ડિરેક્ટરી પર ફૉલબૅક થાય છે.

## જાણીતી મર્યાદાઓ

- `repl slot-status` આઉટપુટમાં `pg_replication_slots`માંથી મળતો કાચો LSN દર્શાવે છે; `pgoutput` અને TiKVના `ResolvedTs` માટેની એન્ડ-ટુ-એન્ડ લેટન્સી માટે TiKV/CDC રનટાઇમ સાથે સીધું જોડાણ જરૂરી છે, જે આ CLI સ્થાપિત કરતી નથી.
- `doctor` PD, કીસ્પેસ, કુલ રિજન સંખ્યા, સ્ટોરની સ્વાસ્થ્ય સ્થિતિ (PD દ્વારા ઉપલબ્ધ કરાવવામાં આવેલો `slow_score` સહિત) અને PG પોર્ટની પહોંચનીયતાની જાણ કરે છે; પ્રત્યેક ટેબલના રિજન વિતરણ અને હોટસ્પોટ શોધવા માટે વધારાના PD સ્ટેટિસ્ટિક્સ ઇન્ટરફેસની જરૂર પડે છે.

## પરીક્ષણો

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

પરીક્ષણનો વ્યાપ:

- `clap_args` પાર્સિંગ, `serde_nt` કૉન્ફિગરેશનની પ્રાથમિકતા, `--sslmode` / `--no-tls`, અને `role@org` ટાર્ગેટ ફોર્મેટિંગ.
- SQL જનરેશન, અવધિ પાર્સિંગ, JSON/CSV ફોર્મેટિંગ અને હેશ ચંકિંગ લોજિક.
- `pg/net` લિસનર પર આધારિત હળવું મોક PG Wire રિસ્પોન્ડર: ક્લેરટેક્સ્ટ અને SCRAM-SHA-256 ઑથેન્ટિકેશન, `shell -c`, `billing current`, `org create` DDL પાસ-થ્રૂ વેરિફિકેશન, અને `42501` પાસ-થ્રૂ.
- `sslmode=allow` પ્લેનટેક્સ્ટને `28000` સાથે નકારવામાં આવ્યા પછી ફરીથી જોડાણ કરીને TLSમાં અપગ્રેડ કરે છે; `hash_page` ત્રુટિ પછી પણ જોડાણ પુનઃપ્રયોજન યોગ્ય રહે છે.
- Simulates PD અને PG એન્ડપોઇન્ટ્સ તાકીદે તપાસવા માટે કે જ્યારે કોઈ Store ઑફલાઇન હોય અથવા ઓવરલોડેડ હોય, Regionની સંખ્યા ગુમ હોય, અથવા જરૂરી TLS નકારી કાઢવામાં આવે ત્યારે `doctor` શૂન્યેતર એક્ઝિટ કોડ પાછો આપે છે કે નહીં.
