# anydb_cli

`anydb` એ anydb માટેનો એકીકૃત કમાન્ડ-લાઇન એન્ટ્રી પોઇન્ટ છે: તે PostgreSQL v3 માટેનો શુદ્ધ Rust ઇન્ટરેક્ટિવ ક્લાયન્ટ હોવા ઉપરાંત સંસ્થાઓ, ડેટાબેઝ, ભૂમિકાઓ, પ્રતિરૂપણ અને બિલિંગ સંબંધિત ઓપરેશનલ ટૂલ પણ છે. આ બાઇનરીનું નામ `anydb` અને crateનું નામ `anydb_cli` છે; એમ્બેડેડ એન્જિન સાથે સમાંતર રીતે બિલ્ડ કરી શકાય તે માટે જાણીજોઈને `app/embed` પરની નિર્ભરતા ટાળવામાં આવી છે.

પ્રોટોકોલ સ્તર [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)માં રહેલા ફ્રેમ ફોર્મેટ અને TLS ટ્રાન્સમિશનનો સીધો પુનઃઉપયોગ કરે છે; તેમજ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)માં રહેલા સ્ટાર્ટઅપ પેકેટ, SCRAM-SHA-256, `RowDescription` અને `DataRow`ના એન્કોડિંગ/ડિકોડિંગનો પણ ઉપયોગ કરે છે.

## સુવિધાઓ

- સિંગલ-કોર `hio` રનટાઇમ હેઠળ કનેક્શન અને TLS હેન્ડશેક બંને વર્તમાન કોર પર જ સંભાળવામાં આવે છે; વિવિધ થ્રેડ્સ વચ્ચે કોઈ સ્ટેટ શેર કરવામાં આવતી નથી.
- `clap_args` કમાન્ડ-લાઇન પાર્સિંગ સંભાળે છે અને `--version` / `--help` સ્વચાલિત રીતે ઉપલબ્ધ કરાવે છે; દરેક સબકમાન્ડ માટે અલગ હેલ્પ પેજ ઉપલબ્ધ છે.
- `serde_nt` NestedText કન્ફિગરેશન વાંચવા માટે ઉપયોગમાં લેવાય છે; પ્રાથમિકતાનો ક્રમ સ્થિર છે: કમાન્ડ-લાઇન > પર્યાવરણ ચલો > `.nt` ફાઇલ > ડિફૉલ્ટ મૂલ્યો.
- પ્રમાણીકરણમાં પ્લેન-ટેક્સ્ટ, MD5 અને SCRAM-SHA-256 (RFC 5802 / 7677) નો સપોર્ટ છે.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` અને `--no-tls` ટ્રાન્સમિશન સુરક્ષા નિયંત્રિત કરે છે; આમાં `--no-tls` ની પ્રાથમિકતા સૌથી વધુ છે.
- પરિણામો સર્વસમાન રીતે સંરેખિત ટેબલ, CSV અથવા JSON ફોર્મેટમાં આઉટપુટ થાય છે; JSON માં પૂર્ણાંકો, ફ્લોટિંગ-પોઇન્ટ સંખ્યાઓ અને બૂલિયન મૂલ્યો તેમના મૂળ પ્રકાર જાળવી રાખે છે, જ્યારે બાકીનાં તમામ મૂલ્યો સ્ટ્રિંગ સ્વરૂપે આઉટપુટ થાય છે.
- જ્યારે સર્વર `42501` પાછો આપે છે, ત્યારે પ્રક્રિયા શૂન્યેતર એક્ઝિટ કોડ સાથે સમાપ્ત થાય છે અને કાર્યવાહી કરી શકાય તેવો HINT સંદેશ પ્રિન્ટ કરાય છે.

## બિલ્ડ અને રન

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

આ કમાન્ડ સીધી પણ ચલાવી શકાય છે:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## વૈશ્વિક વિકલ્પો

- `--host <HOST>`: PostgreSQL / anydbdનો સરનામો; ડિફોલ્ટ `127.0.0.1`
- `--port <PORT>`: પોર્ટ; ડિફોલ્ટ `5432`
- `--user <USER>`: લૉગિન ભૂમિકા; તેને `role@org` સ્વરૂપમાં લખી શકાય છે
- `--password <PASSWORD>`: પાસવર્ડ; જો આપવામાં ન આવે તો `PGPASSWORD`માંથી વાંચવામાં આવશે
- `--database <DATABASE>`: લક્ષ્ય ડેટાબેઝ
- `--org <ORG>`: સેશન સંસ્થા; તેની પ્રાથમિકતા `role@org`માં રહેલી સંસ્થા કરતાં વધુ છે
- `--keyspace-prefix <PREFIX>`: તમામ એન્જિન્સ માટે સામાન્ય કીસ્પેસ પ્રીફિક્સ; ડિફોલ્ટ `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: પ્લેન-ટેક્સ્ટ ટ્રાન્સમિશન ફરજિયાત બનાવે છે અને `sslmode`ને અવગણે છે
- `--format <FORMAT>`: `table`, `json`, `csv`; ડિફોલ્ટ `table`
- `--config <PATH>`: `.nt` કોન્ફિગરેશન ફાઇલ વાંચે છે

સ્પષ્ટપણે આપવામાં આવેલ `--keyspace-prefix`ને `keyspace` સ્ટાર્ટઅપ પેરામીટર તરીકે anydbdને પાસ કરવામાં આવે છે.

લૉગિન રૂટિંગ `pg/server` સાથે સુસંગત રહે છે:

1. `--org` ને `org` સ્ટાર્ટઅપ પેરામીટર અને `options=-c org=...` દ્વારા પાસ કરવામાં આવે છે.
2. `--user role@org` સંયુક્ત ભૂમિકાના નામને સીધું સર્વરને પાર્સિંગ માટે પાસ કરે છે.
3. TLS SNI માટે `--host` નો ઉપયોગ થાય છે; જ્યારે સર્ટિફિકેટ `<org>.domain` પરંપરાને આવરી લે છે, ત્યારે સર્વર સૌથી ડાબી તરફના ટૅગમાંથી org વ્યાખ્યાયિત કરે છે.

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
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` માત્ર ત્યારે જ `statement_timeout` માટે બૅકઅપ મૂલ્ય તરીકે ઉપયોગમાં લેવાય છે, જ્યારે `org create` / `org set-timeout` માં ટાઇમઆઉટ પેરામીટર સ્પષ્ટપણે નિર્દિષ્ટ ન કરવામાં આવે. CLI કોઈ સામૂહિક કડક મર્યાદા સેટ કરતું નથી; વાસ્તવમાં લાગુ પડતી મર્યાદા સંસ્થા, ડેટાબેઝ, ભૂમિકા અને સેશન—આ ચારેય સ્તરોમાંનું સૌથી નાનું શૂન્યેતર મૂલ્ય હોય છે.

## સબકમાન્ડ્સ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` નો વારંવાર ઉપયોગ કરી શકાય છે. ઇન્ટરેક્ટિવ મોડમાં સ્ટેટમેન્ટ `;` થી સમાપ્ત થાય છે અને `\q`, `quit` અથવા `exit` થી સેશન સમાપ્ત કરી શકાય છે. `RowDescription` અને `DataRow` નું પાર્સિંગ પ્રોટોકોલ સ્તર દ્વારા સીધું કરવામાં આવે છે; ટેબલ મોડ કૉલમની પહોળાઈની ગણતરી કરવા માટે હરોળો એકત્ર કરે છે; CSV / JSON ફોર્મેટનો પણ સપોર્ટ છે.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` વર્તમાન સેશનમાં `SET anydb.org` નિષ્પાદિત કરે છે, પરંતુ આ સેટિંગ પ્રક્રિયા સમાપ્ત થયા પછી જાળવાઈ રહેતી નથી; તેથી પછીના કમાન્ડમાં સ્પષ્ટપણે `--org acme` પાસ કરવું જોઈએ.

ટાઇમઆઉટ પેરામીટર `ms`, `s`, `m`, `h` અને `d` સફિક્સને સપોર્ટ કરે છે અને `CREATE ORG ... WITH (...)` અથવા `ALTER ORG ... SET (...)` જનરેટ કરે છે.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` વર્તમાન સંસ્થાની મર્યાદા પાર કરે અથવા સંસ્થાની આંતરિક મર્યાદા `0` પર સેટ કરાય ત્યારે સર્વર `42501` પાછો આપે છે; CLI આ ત્રુટિને જેવી તેવી દર્શાવે છે અને મૂલ્ય ઘટાડવા અથવા `OrgAdmin` સાથે સંપર્ક કરવાની ભલામણ કરે છે. `RESET` કરવાથી અધોસ્તરો સંસ્થાની મર્યાદા ફરીથી વારસામાં મેળવે છે.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ભૂમિકાઓ `SYS_META_ROLE` (ફિઝિકલ ટેબલ 14) માં સંગ્રહિત થાય છે અને સંસ્થા અનુસાર અલગ રાખવામાં આવે છે; સમાન નામ ધરાવતી ભૂમિકાઓ અન્ય સંસ્થાઓમાં દૃશ્યમાન થતી નથી. `--conn-limit` અને ટાઇમઆઉટની મર્યાદાઓ પણ સંસ્થાની મર્યાદા હેઠળ રહે છે.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` (અર્થાત્ `WHERE (pk...) > (last_pk...)`) દ્વારા કીસેટ પેજિંગ કરે છે અને O(1) મેમરીમાં હરોળ દર હરોળ સ્ટ્રીમ કરીને 256-બિટ નિશ્ચિત XOF હેશ (`ihash`) ની ગણતરી કરે છે. દરેક બ્લોકમાં હરોળોની સંખ્યા અને હેશની તુલના કરવામાં આવે છે; પહેલી વાર તફાવત મળતાં જ ચકાસાયેલી હરોળોની સંખ્યા આઉટપુટ કરીને શૂન્યેતર એક્ઝિટ કોડ પાછો આપવામાં આવે છે. `--sslmode` / `--no-tls` બંને છેડે લાગુ પડે છે.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` અને `pg_billing_usage_daily` માટે માત્ર-વાંચન પ્રશ્નો. જ્યારે વૈશ્વિક ફોર્મેટ `table` હોય, ત્યારે `export` સ્વયંચાલિત રીતે CSV પર પાછું ફેરે છે; JSON માં એક્સપોર્ટ કરવા માટે `--format json` નો ઉપયોગ કરો.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

કોન્ફિગર કરાયેલ કીસ્પેસ પ્રીફિક્સ અને પસંદ કરાયેલ એન્જિન (`--engine`) જાહેર કરે છે; તેમજ `pg` સક્રિય હોય ત્યારે PostgreSQL પોર્ટની પ્લેન-ટેક્સ્ટ કનેક્ટિવિટી અને `SSLRequest` પ્રતિભાવની તપાસ કરે છે. જો `--engine`નું મૂલ્ય અમાન્ય હોય, PostgreSQL ડિટેક્શન નિષ્ફળ જાય અથવા ટાઇમઆઉટ થાય, અથવા જરૂરી TLS નકારી કાઢવામાં આવે તો નોન-ઝીરો એક્ઝિટ કોડ પરત કરે છે; તેમ છતાં સંપૂર્ણ ડાયગ્નોસ્ટિક આઉટપુટ જનરેટ થાય છે.

## TLS સંબંધિત માહિતી

- `disable`: માત્ર પ્લેન-ટેક્સ્ટ `StartupMessage` મોકલો.
- `allow`: પહેલાં પ્લેન-ટેક્સ્ટ `StartupMessage` મોકલો; જો સર્વર તેને નકારે (દા.ત. `28000` પરત કરીને), તો ફરીથી કનેક્ટ કરીને `SSLRequest` દ્વારા TLSમાં અપગ્રેડ કરો. libpq વર્તન સાથે સુસંગત.
- `prefer`: પહેલાં `SSLRequest` મોકલો; જો સર્વર તેને સ્વીકારે તો TLSમાં અપગ્રેડ કરો, અને જો નકારાય અથવા હેન્ડશેક નિષ્ફળ જાય તો પ્લેન-ટેક્સ્ટ કનેક્શન પર પાછું ફરો.
- `require`: TLSમાં અપગ્રેડ કરવું ફરજિયાત છે, પરંતુ પ્રમાણપત્રની ચકાસણી કરવામાં આવતી નથી (libpq અર્થ સાથે સુસંગત).
- `verify-ca`: પ્રમાણપત્ર-ચેઇનની ચકાસણી કરો, પરંતુ હોસ્ટનામની નહીં; `verify-full`: પ્રમાણપત્ર-ચેઇન અને હોસ્ટનામ બંનેની ચકાસણી કરો. પહેલાં `SSL_CERT_FILE`માંથી રૂટ પ્રમાણપત્ર વાંચો; જો તે ન મળે, તો ક્રમશઃ સામાન્ય સિસ્ટમ સર્ટિફિકેટ પેકેજો (Debian, RHEL, Alpine અને અન્ય પાથ) અજમાવો, અને અંતે `SSL_CERT_DIR` ડિરેક્ટરી પર પાછું ફરો.

## જાણીતી મર્યાદાઓ

- `repl slot-status` દ્વારા `pg_replication_slots`માં રહેલો મૂળ LSN આઉટપુટ થાય છે; `pgoutput` અને રેપ્લિકેશન વોટરલાઇનની એન્ડ-ટુ-એન્ડ લેટન્સી માટે સર્વરના રેપ્લિકેશન રનટાઇમને સીધા ક્વેરી કરવાની જરૂર પડે છે.
- `doctor` નોડની પહોંચ, TLS નેગોશિએશન અને એન્જિન સ્વિચ કોન્ફિગરેશનની તપાસ કરે છે; તે તાલિકા-સ્તરીય શાર્ડિંગ વિતરણની માહિતી આપતો નથી.

## પરીક્ષણો

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

પરીક્ષણનો વ્યાપ:

- `clap_args` પાર્સિંગ, `serde_nt` કૉન્ફિગ પ્રાથમિકતા, `--sslmode` / `--no-tls` તથા `role@org` ટાર્ગેટ ફોર્મેટ.
- SQL જનરેશન, સમયગાળાનું પાર્સિંગ, JSON/CSV ફોર્મેટિંગ અને હેશ-ચંકિંગ લોજિક.
- `pg/net` લિસનર પર આધારિત હળવું PG Wire અનુકરણ પ્રતિભાવક: પ્લેન-ટેક્સ્ટ અને SCRAM-SHA-256 પ્રમાણીકરણ, `shell -c`, `billing current`, `org create` DDL પારદર્શક પ્રમાણીકરણ તથા `42501` પારદર્શકતાને સપોર્ટ કરે છે.
- `sslmode=allow` પ્લેન-ટેક્સ્ટ કનેક્શન `28000` ત્રુટિને કારણે નકારાયેલ પછી ફરીથી કનેક્ટ થઈને TLSમાં અપગ્રેડ થાય છે; `hash_page` ત્રુટિ થવા છતાં કનેક્શનનો પુનઃઉપયોગ કરી શકાય છે.
- PostgreSQL TCP અને `SSLRequest` એન્ડપોઇન્ટનું અનુકરણ કરીને તપાસે છે કે પોર્ટ અપહોંચ્ય હોય અથવા જરૂરી TLS નકારી કાઢવામાં આવે ત્યારે `doctor` નોન-ઝીરો એક્ઝિટ કોડ પરત કરે છે કે નહીં.
