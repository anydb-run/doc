# anydb_cli

`anydb` ir anydb vienotais komandlīnijas sākumpunkts: tas ir gan tīrā Rust valodā realizēts interaktīvs PostgreSQL v3 klients, gan visaptverošs ekspluatācijas rīks nomniekiem, datubāzēm, lomām, replikācijai un norēķiniem. Binārā faila nosaukums ir `anydb`, crate nosaukums ir `anydb_cli`; tas apzināti neizmanto `app/embed`, tāpēc to var būvēt paralēli iegultajam dzinējam.

Protokola slānis tieši izmanto [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) kadrēšanu un TLS pārraidi, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) starta paketes, SCRAM-SHA-256, `RowDescription` un `DataRow` kodēšanu/dekodēšanu. Keyspace un pārbaudes komandas piekļūst caur PD HTTP API v2, TiKV klienta izpildlaiks nav jāpalaiž.

## Iespējas

- Vienkodola `hio` izpildlaiks: savienojumi, TLS un PD HTTP pieprasījumi tiek veikti pašreizējā kodolā, nav starppavedienu koplietota stāvokļa.
- `clap_args` atbild par komandlīnijas parsēšanu un atbalsta automātisku `--version` / `--help`; katrai apakškomandai ir sava palīdzības lapa.
- `serde_nt` nolasa NestedText konfigurāciju; prioritāte ir fiksēta: komandlīnija > vides mainīgie > `.nt` > noklusējuma vērtības.
- Autentifikācija atbalsta cleartext, MD5 un SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` un `--no-tls` kontrolē pārraides drošību; `--no-tls` ir ar augstāko prioritāti.
- Rezultāti tiek vienoti izvadīti kā līdzināta tabula, CSV vai JSON; JSON formātā veselie skaitļi, peldošā komata skaitļi un Būla vērtības saglabā savu oriģinālo tipu, pārējais tiek izvadīts kā virknes.
- Kad serveris atgriež `42501`, process iziet ar nenulles kodu un izdrukā praktisku HINT.

## Būvēšana un palaišana

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Var arī palaist tieši:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globālās opcijas

| Opcija | Apraksts |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd adrese, noklusējums `127.0.0.1` |
| `--port <PORT>` | Ports, noklusējums `5432` |
| `--user <USER>` | Pieslēgšanās loma, var rakstīt kā `role@tenant` |
| `--password <PASSWORD>` | Parole; ja nav norādīta, tiek nolasīta `PGPASSWORD` |
| `--database <DATABASE>` | Mērķa datubāze |
| `--tenant <TENANT>` | Sesijas nomnieks; prioritārāks par nomnieku `role@tenant` |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace prefikss, noklusējums `anydb` |
| `--pd <PD>` | PD HTTP adrese, noklusējums `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Piespiedu nešifrēts, ignorē `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, noklusējums `table` |
| `--config <PATH>` | Nolasīt `.nt` konfigurācijas failu |

Skaidri norādītais `--keyspace-prefix` tiek nosūtīts anydbd kā starta parametrs `keyspace` un vienlaikus tiek izmantots, lai apakškomandas `keyspace` / `doctor` piekļūtu PD API v2.

Pieslēgšanās maršrutēšana ir saskaņota ar `pg/server`:

1. `--tenant` tiek nodots ar starta parametru `tenant` un `options=-c tenant=...`.
2. `--user role@tenant` nodod salikto lomas nosaukumu tieši serverim parsēšanai.
3. TLS SNI izmanto `--host`; ja sertifikāts tiek pārrakstīts pēc `<tenant>.domain` vienošanās, serveris iegūst nomnieku pēc viskreisākās etiķetes.

## Konfigurācijas fails

NestedText konfigurācijas piemērs:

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

`default_tenant_timeout` tiek izmantots kā `statement_timeout` rezerves vērtība tikai tad, ja `tenant create` / `tenant set-timeout` nav skaidri norādīts neviens noildzes parametrs. CLI nepiemēro nekādu globālu stingru augšējo robežu; galīgo ierobežojumu nosaka, ņemot nullei atšķirīgu minimālo vērtību no četriem līmeņiem: nomnieks, datubāze, loma un sesija.

## Apakškomandas

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` var atkārtot. Interaktīvajā režīmā paziņojumu beidz ar `;`, iziet ar `\q`, `quit`, `exit`. `RowDescription` un `DataRow` tieši parsē protokola slānis; tabulas režīms apkopo rindas, lai aprēķinātu kolonnu platumus; CSV / JSON tiek atbalstīti tāpat.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` pēc noklusējuma tikai ielādē; ja tā trūkst, pievieno `--auto-create` un iet caur `POST /pd/api/v2/keyspaces`. `state` atgriež nenulles iziešanas kodu, ja stāvoklis nav `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` pašreizējā sesijā izpilda `SET anydb.tenant`; pēc procesa iziešanas tas netiek saglabāts; turpmākajās komandās skaidri jānorāda `--tenant acme`.

Noildzes parametri atbalsta piedēkļus `ms`, `s`, `m`, `h`, `d`, ģenerējot `CREATE TENANT ... WITH (...)` vai `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kad `SET` pārsniedz pašreizējā nomnieka augšējo robežu vai iestata nomnieka iekšējo augšējo robežu uz `0`, serveris atgriež `42501`; CLI to parāda tādu, kāds tas ir, un iesaka samazināt vērtību vai sazināties ar `TenantAdmin`. `RESET` liek apakšlīmenim atkārtoti pārmantot nomnieka augšējo robežu.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Lomas tiek glabātas `SYS_META_ROLE` (fiziskā tabula 14) un ir izolētas pēc nomnieka; tāda paša nosaukuma lomas citos nomniekos nav redzamas. Arī `--conn-limit` un noildzes augšējās robežas ir pakļautas nomnieka griestiem.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` veic atslēgu kopas lapošanu saskaņā ar `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), pa rindai straumē aprēķinot 256 bitu deterministisku XOF hašu (`ihash`); atmiņas patēriņš ir O(1). Katrā blokā tiek salīdzināti rindu skaits un haši; pie pirmās atšķirības tiek izvadīts pārbaudīto rindu skaits un atgriezta nullei nēlīdzīga iziešanas koda vērtība. `--sslmode` / `--no-tls` tiek piemēroti abiem galiem vienlaikus.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Lasāmpiekļuves vaicājumi pret `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` un `pg_billing_usage_daily`. Ja globālais formāts ir `table`, `export` automātiski izmanto CSV; JSON var eksportēt, norādot `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Secīgi tiek pārbaudīti PD versija, API v2 keyspace stāvoklis, Region skaits, Store saraksts (ieskaitot `slow_score`, ja to nodrošina PD) kā arī PostgreSQL porta nešifrētā savienojamība un `SSLRequest` atbilde. Ja neizdodas pārbaudīt PD, TiKV (Region skaits vai Store stāvoklis) vai PostgreSQL, vai arī ja keyspace trūkst, nav aktivizēts, Store ir bezsaistē, ir miris vai `slow_score` pārsniedz 1, tiek atgriezta nullei nēlīdzīga iziešanas koda vērtība, taču pilnīgs diagnostikas rezultāts tik un tā tiek izvadīts.

## TLS skaidrojums

- `disable`: tiek sūtīts tikai nešifrēts `StartupMessage`.
- `allow`: vispirms tiek sūtīts nešifrēts `StartupMessage`; ja serveris atteicas (piem., ar `28000`), savienojums tiek atjaunots un paaugstināts līdz TLS, izmantojot `SSLRequest`. Atbilst libpq.
- `prefer`: vispirms tiek sūtīts `SSLRequest`; ja serveris to pieņem, savienojums tiek paaugstināts līdz TLS, bet atteikuma vai saskaņošanas kļūdas gadījumā tiek atgriezts pie nešifrēta savienojuma.
- `require`: TLS paaugstināšana ir obligāta, taču sertifikāti netiek verificēti (saskaņā ar libpq semantiku).
- `verify-ca`: tiek verificēta sertifikātu ķēde, bet ne tīkla resursa nosaukums; `verify-full`: tiek verificēta gan sertifikātu ķēde, gan tīkla resursa nosaukums. Saknes sertifikāts vispirms tiek meklēts `SSL_CERT_FILE`; ja tas nav norādīts, tiek secīgi pārbaudīti izplatītie sistēmas sertifikātu komplekti (Debian, RHEL, Alpine un citi ceļi), un beigās tiek izmantots `SSL_CERT_DIR` direktorijs.

## Zināmās robežas

- `repl slot-status` izvada `pg_replication_slots` sākotnējo LSN; `pgoutput` gala līdz gala aizturei un TiKV `ResolvedTs` ir nepieciešams tiešs savienojums ar TiKV/CDC izpildlaiku, taču šis CLI šādu savienojumu neizveido.
- `doctor` ziņo par PD, keyspace, kopējo Region skaitu, Store veselību (ieskaitot PD atklāto `slow_score`) un PG porta sasniedzamību; reģionu sadalījumu pa tabulām un karsto punktu informāciju var iegūt tikai, izmantojot papildu PD statistikas saskarnes.

## Testēšana

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testu pārklājums:

- `clap_args` parsēšana, `serde_nt` konfigurācijas prioritātes, `--sslmode` / `--no-tls` un mērķa `role@tenant` formatēšana.
- SQL ģenerēšana, ilguma parsēšana, JSON/CSV formatēšana un hašēšanas bloku loģika.
- Viegls mock PG Wire atbildētājs, kas izveidots, izmantojot `pg/net` klausītāju: nešifrēta autentifikācija un SCRAM-SHA-256, `shell -c`, `billing current`, `tenant create` DDL verifikācija tiešā veidā, kā arī `42501` caurlaide.
- `sslmode=allow` pēc nešifrēta savienojuma noraidīšanas ar `28000` atjauno savienojumu un paaugstina to līdz TLS; pēc `hash_page` kļūdas savienojumu joprojām var izmantot atkārtoti.
- Tiek simulēti PD un PG galapunkti, lai pārbaudītu, ka `doctor` atgriež nullei nēlīdzīgu iziešanas koda vērtību, ja Store ir bezsaistē vai pārslodzes stāvoklī, trūkst Region skaita, vai arī ir atteikts obligātais TLS.
