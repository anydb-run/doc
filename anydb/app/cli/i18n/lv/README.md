# anydb_cli

`anydb` ir anydb vienotais komandrīku sākumpunkts: tas ir gan tīra Rusta interaktīvs klients PostgreSQL v3, gan visaptverošs darbināšanas un uzturēšanas rīks organizācijām, datubāzēm, rolām, replikācijai un tarifikācijai. Izpildāmais fails ir nosaukts `anydb`, crate — `anydb_cli`, un apzināti izvairās no atkarības no `app/embed`, lai to varētu veidot paralēli iegultajam dzinējam.

Protokola slānis tieši izmanto [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) kadru formātu un TLS pārraides, kā arī [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) sākuma pakotni, SCRAM-SHA-256, `RowDescription` un `DataRow` kodēšanu un dekodēšanu. Atslēgu telpu un veselības pārbaudes komandas tiek piekļautas, izmantojot PD HTTP API v2, bez TiKV klijenta izpildlaika palaišanas.

## Funkcionālās iespējas

- Viena kodola `hio` izpildlaika apstākļos savienojumi, TLS un PD HTTP pieprasījumi tiek apstrādāti pašreizējā kodolā, un stāvoklis netiek koplietots starp pavedieniem.
- `clap_args` nodrošina komandrīku parsēšanu un automātiski pieejamību `--version` / `--help`; katram apakškomandai ir sava palīdzības lapa.
- `serde_nt` tiek izmantots NestedText konfigurācijas lasīšanai; prioritāšu secība ir fiksēta: komandrīka > apkārtējās vides mainīgie > `.nt` faili > noklusējuma vērtības.
- Autentifikācija atbalsta skaidrtekstu, MD5 un SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` un `--no-tls` tiek izmantoti pārraides drošības vadīšanai; no tiem `--no-tls` ir augstākās prioritātes.
- Rezultāti tiek izvadīti vienotā formatā — izlīdzināta tabula, CSV vai JSON; JSON formātā veseli skaitļi, reālskaitļi un loģiskās vērtības saglabā savu natīvo tipu, bet visas pārējās vērtības tiek izvadītas kā virknes.
- Ja serveris atgriež `42501`, process beidzas ar nullei nevienādu iziešanas kodu un tiek izvadīts rīcīgs H

## Būvēšana un palaišana

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Jūs varat arī tieši palaist:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globālās opcijas

| Opcija | Apraksts |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd adrese, noklusējumā `127.0.0.1` |
| `--port <PORT>` | Ports, noklusējumā `5432` |
| `--user <USER>` | Pieteikšanās loma; to var norādīt `role@org` formātā |
| `--password <PASSWORD>` | Parole; ja nav norādīta, tiek lasīta no `PGPASSWORD` |
| `--database <DATABASE>` | Mērķa datubāze |
| `--org <ORG>` | Sesijas organizācija; tās prioritāte ir augstāka par organizāciju, kas norādīta `role@org` |
| `--keyspace-prefix <PREFIX>` | API v2 atslēgu telpas prefikss, noklusēti `anydb` |
| `--pd <PD>` | PD HTTP adrese, noklusējumā `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Piespiež izmantot nešifrētu pārraidi, ignorējot `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; noklusēti `table` |
| `--config <PATH>` | Lasīt `.nt` konfigurācijas failu |

Tiesi norādītais `--keyspace-prefix` tiek pārraidīts anydbd kā palaišanas parametrs `keyspace`, kā arī izmantots `keyspace` / `doctor` apakškomandām piekļuvei PD API v2.

Pieteikšanās maršrutēšana atbilst `pg/server`:

1. `--org` tiek pārraidīts ar palaišanas parametru `org` un `options=-c org=...`.
2. `--user role@org` tieši pārraida salikto lomas nosaukumu serverim interpretācijai.
3. TLS SNI izmanto `--host`; ja sertifikāts seg `<org>.domain` konvenciju, serveris no viskreisākās etiķetes izvirza org.

## Konfigurācijas faili

NestedText konfigurācijas piemērs:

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

`default_org_timeout` tiek izmantots kā `statement_timeout` rezerves vērtība tikai tad, ja komandās `org create` / `org set-timeout` nav tiesi norādīts laika limitu parametrs. CLI nenosaka globālu stingru ierobežojumu; faktiski derīgie ierobežojumi ir mazākā nenulles vērtība starp organizācijas, datubāzes, lomas un sesijas līmeņiem.

## Apakškomandas

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` var norādīt vairākkārt. Interaktīvajā režīmā teikumi beidzas ar `;`, bet sesiju var noslēgt ar `\q`, `quit` vai `exit`. `RowDescription` un `DataRow` interpretē tieši protokola slānis; tabulas režīms savāc rindas, lai aprēķinātu kolonnu platumu; CSV / JSON formāti tiek atbalstīti.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` noklusēti veic tikai ielādes darbību; ja atslēgu telpa neeksistē, var pievienot `--auto-create`, lai nosūtītu pieprasījumu `POST /pd/api/v2/keyspaces`. Ja statuss nav `ENABLED`, `state` atgriež nenulles iziešanas kodu.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` pašreizējā sesijā izpilda `SET anydb.org`, taču šī iestatīšana pēc procesa iziešanas netiek saglabāta; turpmākajām komandām jānorāda `--org acme` eksplici.

Laika limitu parametri atbalsta sufiksus `ms`, `s`, `m`, `h` un `d`, ģenerējot `CREATE ORG ... WITH (...)` vai `ALTER ORG ... SET (...)`.

### `datubāze`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Ja `SET` pārsniedz pašreizējo organizācijas ierobežojumu vai organizācijas iekšējo ierobežojumu iestata uz `0`, serveris atgriež `42501`; CLI parāda šo kļūdu nemainītu un iesaka samazināt vērtību vai sazin

### `loma`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Lomas tiek glabātas `SYS_META_ROLE` (fiziskā tabula 14) un ir izolētas pēc organizācijas; lomas ar tādu pašu nosaukumu citās organizācijās nav redzamas. Arī `--conn-limit` un maksimālais sagaidīšanas laiks ir pakļauti organizācijas ierobežojumiem.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` izmanto `ORDER BY <pk>` (t. i., `WHERE (pk...) > (last_pk...)`), lai veiktu atslēgu kopas lapošanu un ar O(1) atmiņas patēriņu pa vienai rindai straumējoši aprēķinātu 256 bitu deterministisku XOF hašu (`ihash`). Katram blokam tiek salīdzināts rindu skaits un hašvērtība; atrodot pirmo neatbilstību, tiek izvadīts verificēto rindu skaits un atgriezts nenulles iziešanas kods. `--sslmode` / `--no-tls` tiek piemēroti abām pusēm.

### `lietojums` / `rēķins`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Tikai lasāmi vaicājumi pret `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` un `pg_billing_usage_daily`. Kad globālais formāts ir `table`, `export` automātiski pāriet uz CSV; izmantojot `--format json`, eksports tiek veidots JSON formātā.

### `diagnostika`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sekojām kārtībā pārbauda PD versiju, API v2 atslēgu telpas statusu, Regionu skaitu, Store sarakstu (ja PD nodrošina `slow_score`, pārbauda arī to), kā arī PostgreSQL porta nešifrēto savienojumu un `SSLRequest` atbildi. Ja PD, TiKV (Regionu skaits vai Store statuss) vai PostgreSQL izmeklēšana neizdodas, vai atslēgu telpa nav pieejama/ir atspējota, Store ir bezsaistē/ir atzīmēts kā miris, vai `slow_score` pārsniedz 1, programma atgriež nenules iziešanas kodu, taču pilnīgs diagnostikas izvads tik un tā tiek ģenerēts.

## Ar TLS saistītas piezīmes

- `disable`: nosūta tikai nešifrētu `StartupMessage`.
- `allow`: vispirms nosūta nešifrētu `StartupMessage`; ja serveris to noraida (piem., atgriež `28000`), izveido jaunu savienojumu un caur `SSLRequest` pāriet uz TLS. Atbilst libpq uzvedībai.
- `prefer`: vispirms nosūta `SSLRequest`; ja serveris to pieņem, pāriet uz TLS, bet, ja to noraida vai saslēgšanās neizdodas, atgriežas pie nešifrēta savienojuma.
- `require`: obligāti jāpāriet uz TLS, bet sertifikats netiek verificēts (atbilst libpq semantikai).
- `verify-ca`: verificē sertifikātu ķēdi, bet ne domēna vārdu; `verify-full`: verificē gan sertifikātu ķēdi, gan domēna vārdu. Vispirms saknes sertifikāti tiek lasīti no `SSL_CERT_FILE`; ja tie nav atrasti, secīgi tiek mēģinātas izplatītās sistēmas sertifikātu kolekcijas (Debian, RHEL, Alpine un citi ceļi), galu galā tiek izmantots `SSL_CERT_DIR` direktorijs.

## Pazīstami ierobežojumi

- `repl slot-status` izvadā ir `pg_replication_slots` sākotnējais LSN; `pgoutput` un TiKV `ResolvedTs` no galapunkta līdz galapunktam aizkavei nepieciešams tiešs savienojums ar TiKV/CDC izpildlaiku, kuru šis CLI neizveido.
- `doctor` ziņo par PD, atslēgu telpām, kopējo Regionu skaitu, Store veselības stāvokli (ieskaitot PD nodrošināto `slow_score`) un PG porta sasniedzamību; tabulas līmenī Regionu sadalei un karsto punktu detektēšanai nepieciešamas papildu PD statistikas saskarnes.

## Testi

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testu pārklājums:

- `clap_args` parsēšana, `serde_nt` konfigurācijas prioritātes, `--sslmode` / `--no-tls` un `role@org` mērķa formāts.
- SQL ģenerēšana, ilguma parsēšana, JSON/CSV formatēšana un heša šķeldošanas loģika.
- Uz `pg/net` klausītāja balstīts viegls PG Wire simulēts atbildētājs: atbalsta nešifrētu un SCRAM-SHA-256 autentifikāciju, `shell -c`, `billing current`, `org create` DDL caurlaides pārbaudi un `42501` caurlaidi.
- `sslmode=allow` pēc tam, kad nešifrēts savienojums tiek noraidīts ar `28000` kļūdu, izveido jaunu savienojumu un pāriet uz TLS; pat ja rodas `hash_page` kļūda, savienojumu joprojām var izmantot atkārtoti.
- Simulē PD un PG galapunktus, lai pārbaudītu, vai `doctor` atgriež nenules iziešanas kodu, ja Store ir bezsaistē vai pārslodzes stāvoklī, trūkst Regionu skaita, vai tiek noraidīts nepieciešamais TLS.
