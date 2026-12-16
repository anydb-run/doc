# anydb_cli

`anydb` ir anydb vienotais komandrindas ieejas punkts: tas ir gan tīri Rust rakstīts interaktīvs klients PostgreSQL v3, gan vispusīgs administrācijas rīks organizācijām, datubāzēm, lomām, replikācijai un apmaksai. Bināriais fails ir nosaukts `anydb`, kārta ir nosaukta `anydb_cli`, un tā apzināti izvairās no atkarībām no `app/embed`, lai to varētu izveidot paralēli iegultajam dzinējam.

Protokola slānis tieši atkārtoti izmanto ietvarojumu un TLS transportu no [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), kā arī palaišanas pakotnes, SCRAM-SHA-256, `RowDescription` un `DataRow` kodēšanas/atkodēšanas mehānismus no [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace un veselības pārbaudes komandas tiek piekļautas, izmantojot PD HTTP API v2, un tām nav nepieciešams palaidīt TiKV klienta izpildvidi.

## Funkcijas

- Vienkodola `hio` izpildvidē savienojumi, TLS un PD HTTP pieprasījumi tiek apstrādāti pašreizējā kodolā, bez kopīga stāvokļa starp pavedieniem.
- `clap_args` apstrādā komandrindas analīzi un atbalsta automātisko `--version` / `--help`; katram apakškomandai ir sava veltītā palīdzības lapa.
- `serde_nt` lasa NestedText konfigurāciju; prioritāte ir fiksēta kā komandrinda > vides mainīgie > `.nt` > noklusētie.
- Autentifikācija atbalsta atklāto tekstu, MD5 un SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` un `--no-tls` kontrolē transporta drošību; `--no-tls` ir augstākās prioritātes.
- Rezultāti tiek vienmērīgi izvadīti kā līdzinātas tabulas, CSV vai JSON; JSON formātā veseli skaitļi, peldošā komata skaitļi un boole vērtības saglabā savus tiešos tipus, bet visas pārējās vērtības tiek izvadītas kā virknes.
- Kad serveris atgriež `42501`, process iziet ar nenulles kodu un izdrukā darbīgu HINT.

## Būvēšana un palaišana

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

To varat palaidināt arī tieši:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globālās opcijas

| Opcija | Apraksts |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd adrese, noklusējumā `127.0.0.1` |
| `--port <PORT>` | Ports, noklusējumā `5432` |
| `--user <USER>` | Pieteikšanās loma, ko var rakstīt kā `role@org` |
| `--password <PASSWORD>` | Parole; ja nav norādīta, tiek izlasīta `PGPASSWORD` |
| `--database <DATABASE>` | Mērķa datubāze |
| `--org <ORG>` | Sesijas organizācija; ir priekšrocība attiecībā pret organizāciju `role@org` |
| `--keyspace-prefix <PREFIX>` | API v2 atslēgu telpas prefikss, noklusējumā `anydb` |
| `--pd <PD>` | PD HTTP adrese, noklusējumā `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Piespiest nešifrētu sakaru, ignorējot `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; noklusējums `table` |
| `--config <PATH>` | Lasīt `.nt` konfigurācijas failu |

Tieši norādītais `--keyspace-prefix` tiek nosūtīts anydbd kā `keyspace` palaišanas parametrs un vienlaikus tiek izmantots `keyspace` / `doctor` apakškomandās, lai piekļūtu PD API v2.

Pieteikšanās maršrutēšana ir saskaņota ar `pg/server`:

1. `--org` tiek nodots, izmantojot `org` palaišanas parametru un `options=-c org=...`.
2. `--user role@org` nodod kompozīto lomas nosaukumu tieši serverim tālākai izšķiršanai.
3. TLS SNI izmanto `--host`; ja sertifikāts pārraksta `<org>.domain` konvenciju, serveris nosaka organizāciju no kreisākās etiķetes.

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

`default_org_timeout` kalpo kā `statement_timeout` rezerves variants tikai tad, ja `org create` / `org set-timeout` nav tieši norādīti laika limitu parametri. CLI neiekļauj globālu stingru ierobežojumu; faktiskais limits ir mazākā no nulles atšķirīgā vērtība, ņemot vērā organizācijas, datubāzes, lomas un sesijas līmeņus.

## Apakškomandas

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` var atkārtot. Interaktīvajā režīmā paziņojumi beidzas ar `;`, bet `\q`, `quit` vai `exit` slēdz sesiju. `RowDescription` un `DataRow` tiek analizēti tieši protokola slānī; tabulas režīms apkopo rindas, lai aprēķinātu kolonnu platumus; tiek atbalstīti arī CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` noklusējuma režīmā veic tikai ielādi; ja keyspace nav atrasts, pievienojiet `--auto-create`, lai izpildītu `POST /pd/api/v2/keyspaces` pieprasījumu. `state` atgriez no nulles atšķirīgu iziešanas kodu, ja stāvoklis nav `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` pašreizējā sesijā izpilda `SET anydb.org` un netiek saglabāts pēc procesa pabeigšanas; turpmākajām komandām jānorāda `--org acme` tieši.

Laika izskaitīšanas parametri atbalsta `ms`, `s`, `m`, `h` un `d` priedeļus, ģenerējot `CREATE ORG ... WITH (...)` vai `ALTER ORG ... SET (...)`.

### `datubāze`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Ja `SET` pārsniedz pašreizējo organizācijas limitu vai iestata organizācijas iekšējo limitu uz `0`, serveris atgriež kodu `42501`; CLI to attēlo nemainītu un iesaka samazināt vērtību vai sazināties ar `OrgAdmin`. `RESET` liek apakšslānim atkārtoti manto organizācijas limitu.

### `loma`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Lomas tiek glabātas `SYS_META_ROLE` (fiziskā tabula 14) un ir izolētas pēc organizācijas; tāda paša nosaukuma loma ir neredzama citās organizācijās. `--conn-limit` un laika limitu ierobežojumi ir līdzīgi ierobežoti ar organizācijas griestiem.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` veic atslēgu kopas lapošanu ar `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), straumējoši aprēķinot 256 bitu deterministisku XOF hašu (`ihash`) rindu pa rindai ar O(1) atmiņu. Katrs bloks salīdzina rindu skaitu un hašu; pirmā neatbilstība izdod apstiprināto rindu skaitu un atgriež nenulles iziešanas kodu. `--sslmode` / `--no-tls` tiek piemēroti abiem galiem vienlaikus.

### `lietojums` / `rēķins`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Lasīšanas vaicājumi pret `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` un `pg_billing_usage_daily`. `export` automātiski pāriet uz CSV, ja globālais formāts ir `table`; izmantojiet `--format json`, lai eksportētu JSON formātā.

### `diagnostika`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Secīgi pārbauda PD versiju, API v2 atslēgvietas statusu, reģionu skaitu, glabātņu sarakstu (ieskaitot `slow_score`, ja to nodrošina PD), kā arī nešifrētu savienojamību un `SSLRequest` atbildi PostgreSQL portā. Nenula izejas kods tiek atgriezts, ja PD, TiKV (reģionu skaits vai glabātņu statuss) vai PostgreSQL pārbaudes neizdodas, ja atslēgvietas nav vai tā ir atspējota, ja glabātne ir bezsaistē vai izdzēsta, vai ja `slow_score` pārsniedz 1; pilnīga diagnostikas izlase joprojām tiek ģenerēta.

## TLS piezīmes

- `disable`: Nosūta tikai nešifrētu `StartupMessage`.
- `allow`: Vispirms nosūta nešifrētu `StartupMessage`; ja serveris to noraida (piem., `28000`), atjauno savienojumu un pāriet uz TLS, izmantojot `SSLRequest`. Atbilst libpq.
- `prefer`: Vispirms nosūta `SSLRequest`; pāriet uz TLS, ja serveris to pieņem, un atgriežas pie nešifrēta režīma, ja to noraida vai ja rokasspiediens neizdodas.
- `require`: TLS pāreja ir obligāta, taču sertifikāts netiek validēts (atbilst libpq semantikai).
- `verify-ca`: Validē sertifikāta ķēdi, bet ne domēna nosaukumu; `verify-full`: validē gan ķēdi, gan domēna nosaukumu. Saknes sertifikāts vispirms tiek lasīts no `SSL_CERT_FILE`; citādi izplatītās sistēmas sertifikātu kolekcijas (Debian, RHEL, Alpine un citi ceļi) tiek pārbaudītas secīgi, ar gala rezerves iespēju `SSL_CERT_DIR` direktorijā.

## Zināmie ierobežojumi

- `repl slot-status` izvada neapstrādātu LSN no `pg_replication_slots`; pilna cikla aizkave `pgoutput` un TiKV `ResolvedTs` komponentēm prasa tiešu savienojumu ar TiKV/CDC izpildes vidi, kuru šis CLI neizveido.
- `doctor` ziņo par PD, atslēgvietu, kopējo reģionu skaitu, glabātņu veselību (ieskaitot PD atklāto `slow_score`) un PG porta sasniedzamību; reģionu sadalījums pa tabulām un karsto punktu noteikšana prasa papildu PD statistikas saskarnes.

## Testi

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testu aptvere:

- `clap_args` parsēšana, `serde_nt` konfigurācijas prioritāte, `--sslmode` / `--no-tls` un `role@org` mērķa formatēšana.
- SQL ģenerēšana, ilguma parsēšana, JSON/CSV formatēšana un haša gabalu sadalīšanas loģika.
- Viegls PG Wire imitācijas atbildētājs, kas izveidots uz `pg/net` klausītāja: nešifrēta un SCRAM-SHA-256 autentifikācija, `shell -c`, `billing current`, `org create` DDL caurlaides validēšana un `42501` caurlaide.
- `sslmode=allow` atjauno savienojumu un pāriet uz TLS pēc tam, kad nešifrēts savienojums tiek noraidīts ar `28000`; savienojums paliek atkārtoti izmantojams pēc `hash_page` kļūdas.
- Simulē PD un PG galapunktus, lai pārbaudītu, vai `doctor` atgriež nullē atšķirīgu iziešanas kodu, ja Store ir bezsaistē vai pārslodzes stāvoklī, reģionu skaits nav norādīts vai prasītais TLS tiek noraidīts.
