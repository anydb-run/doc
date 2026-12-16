# anydb_cli

`anydb` este punctul de intrare unificat în linia de comandă pentru anydb: este atât un client interactiv scris integral în Rust pentru PostgreSQL v3, cât și un instrument operațional complet pentru organizații, baze de date, roluri, replicare și facturare. Numele binarului este `anydb`, numele crate-ului este `anydb_cli` și acesta evită în mod deliberat dependența de `app/embed`, astfel încât să poată fi compilat în paralel cu motorul încorporat.

Stratul de protocol reutilizează direct încadrarea și transportul TLS din [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), precum și pachetele de pornire, SCRAM-SHA-256, `RowDescription` și codificarea/decodificarea `DataRow` din [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Comenzile pentru keyspace și verificarea stării de funcționare sunt accesate prin intermediul API-ului HTTP PD v2 și nu necesită pornirea mediului de rulare al clientului TiKV.

## Funcționalități

- Pe un mediu de rulare `hio` cu un singur nucleu, conexiunile, TLS și cererile HTTP PD sunt gestionate toate pe nucleul curent, fără stare partajată între firele de execuție.
- `clap_args` se ocupă de parsarea liniei de comandă și suportă automat `--version` / `--help`; fiecare subcomandă are propria pagină de ajutor dedicată.
- `serde_nt` citește configurația NestedText; prioritatea este fixă: linia de comandă > variabilele de mediu > `.nt` > valorile implicite.
- Autentificarea suportă text simplu, MD5 și SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` și `--no-tls` controlează securitatea transportului; `--no-tls` are prioritatea cea mai mare.
- Rezultatele sunt afișate în mod uniform sub formă de tabele aliniate, CSV sau JSON; în formatul JSON, numerele întregi, numerele în virgulă mobilă și valorile booleene își păstrează tipurile native, în timp ce toate celelalte valori sunt emise ca șiruri de caractere.
- Când serverul returnează `42501`, procesul se încheie cu un cod diferit de zero și afișează un HINT acționabil.

## Compilare și rulare

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Puteți, de asemenea, să îl rulați direct:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opțiuni globale

| Opțiune | Descriere |
| --- | --- |
| `--host <HOST>` | Adresa PostgreSQL / anydbd, implicit `127.0.0.1` |
| `--port <PORT>` | Portul, implicit `5432` |
| `--user <USER>` | Rolul de autentificare, care poate fi scris ca `role@org` |
| `--password <PASSWORD>` | Parola; dacă nu este furnizată, se citește din `PGPASSWORD` |
| `--database <DATABASE>` | Baza de date țintă |
| `--org <ORG>` | Organizația sesiunii; are prioritate față de organizația din `role@org` |
| `--keyspace-prefix <PREFIX>` | Prefixul keyspace pentru API v2, implicit `anydb` |
| `--pd <PD>` | Adresa HTTP PD, implicit `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Forțează textul clar, ignorând `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; implicit `table` |
| `--config <PATH>` | Citește un fișier de configurare `.nt` |

Un `--keyspace-prefix` furnizat explicit este trimis către anydbd ca parametru de pornire `keyspace` și este utilizat simultan de subcomenzile `keyspace` / `doctor` pentru a accesa PD API v2.

Rutarea autentificării este aliniată cu `pg/server`:

1. `--org` este transmis prin parametrul de pornire `org` și `options=-c org=...`.
2. `--user rol@org` transmite numele compozit al rolului direct către server pentru rezolvare.
3. TLS SNI utilizează `--host`; atunci când un certificat suprascrie convenția `<org>.domain`, serverul rezolvă org din eticheta cea mai din stânga.

## Fișiere de configurare

Exemplu de configurare NestedText:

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

`default_org_timeout` servește ca valoare de rezervă pentru `statement_timeout` doar atunci când niciun parametru de timeout nu este specificat explicit în `org create` / `org set-timeout`. CLI-ul nu impune nicio limită globală fixă; limita efectivă este cea mai mică valoare nenulă dintre straturile org, bază de date, rol și sesiune.

## Subcomenzi

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` este repetabil. În modul interactiv, instrucțiunile se termină la `;`, iar `\q`, `quit` sau `exit` încheie sesiunea. `RowDescription` și `DataRow` sunt analizate direct de stratul de protocol; modul tabel colectează rânduri pentru a calcula lățimile coloanelor; sunt suportate și CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` efectuează implicit doar o încărcare; dacă keyspace-ul lipsește, adăugați `--auto-create` pentru a emite o cerere `POST /pd/api/v2/keyspaces`. `state` returnează un cod de ieșire nenul atunci când starea nu este `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` execută `SET anydb.org` în sesiunea curentă și nu persistă după ieșirea procesului; comenzile ulterioare trebuie să transmită explicit `--org acme`.

Parametrii de timeout acceptă sufixele `ms`, `s`, `m`, `h` și `d`, generând `CREATE ORG ... WITH (...)` sau `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Când `SET` depășește limita curentă a organizației sau setează o limită intra-organizațională la `0`, serverul returnează `42501`; CLI-ul îl afișează neschimbat și sugerează reducerea valorii sau contactarea `OrgAdmin`. `RESET` face ca stratul copil să reia moștenirea limitei organizaționale.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rolurile sunt stocate în `SYS_META_ROLE` (tabel fizic 14) și sunt izolate pe organizație; un rol cu același nume este invizibil în alte organizații. `--conn-limit` și limitele de timeout sunt, de asemenea, constrânse de plafonul organizațional.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` efectuează paginarea setului de chei prin `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), calculând un flux de hash-uri deterministe XOF de 256 de biți (`ihash`) incremental, rând cu rând, cu memorie O(1). Fiecare bloc compară numărul de rânduri și hash-ul; prima discrepanță afișează numărul de rânduri verificate și returnează un cod de ieșire nenul. `--sslmode` / `--no-tls` se aplică simultan ambelor capete.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Interogări read-only împotriva `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` și `pg_billing_usage_daily`. `export` revine automat la CSV când formatul global este `table`; utilizați `--format json` pentru export în format JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Verifică secvențial versiunea PD, starea keyspace-ului pentru API v2, numărul de Regiuni, lista de Stocări (inclusiv `slow_score`, dacă este furnizat de PD), precum și conectivitatea în text clar și răspunsul `SSLRequest` pe portul PostgreSQL. Se returnează un cod de ieșire nenul atunci când interogările pentru PD, TiKV (numărul de Regiuni sau starea Stocărilor) sau PostgreSQL eșuează, sau când un keyspace lipsește sau este dezactivat, o Stocare este offline sau eliminată, sau `slow_score` depășește 1; totuși, raportul complet de diagnostic este generat în continuare.

## Note privind TLS

- `disable`: Trimite doar un `StartupMessage` în text clar.
- `allow`: Trimite mai întâi un `StartupMessage` în text clar; dacă serverul îl respinge (de ex. `28000`), se reconectează și face upgrade la TLS prin `SSLRequest`. Corespunde libpq.
- `prefer`: Trimite mai întâi `SSLRequest`; face upgrade la TLS dacă serverul acceptă, revine la text clar dacă este respins sau dacă negocierea eșuează.
- `require`: Upgrade-ul la TLS este obligatoriu, dar certificatul nu este validat (corespunde semanticii libpq).
- `verify-ca`: Validează lanțul de certificate, dar nu și numele de gazdă; `verify-full`: validează atât lanțul, cât și numele de gazdă. Certificatul rădăcină este citit mai întâi din `SSL_CERT_FILE`; în caz contrar, se verifică secvențial pachetele comune de sistem (Debian, RHEL, Alpine și alte căi), cu o revenire finală la directorul `SSL_CERT_DIR`.

## Limite cunoscute

- `repl slot-status` afișează LSN-ul brut din `pg_replication_slots`; latența end-to-end pentru `pgoutput` și `ResolvedTs` din TiKV necesită o conexiune directă la runtime-ul TiKV/CDC, pe care acest CLI nu o stabilește.
- `doctor` raportează starea PD, keyspace-ul, numărul total de Regiuni, integritatea Stocărilor (inclusiv `slow_score` expus de PD) și accesibilitatea portului PG; distribuția Regiunilor pe tabel și detectarea punctelor fierbinți necesită interfețe suplimentare de statistici PD.

## Teste

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Coperire teste:

- Parsarea `clap_args`, prioritatea configurării `serde_nt`, `--sslmode` / `--no-tls` și formatarea țintei `role@org`.
- Generarea SQL, parsarea duratei, formatarea JSON/CSV și logica de fragmentare prin hash.
- Un răspunsitor mock PG Wire ușor, construit pe un ascultător `pg/net`: autentificare în text clar și SCRAM-SHA-256, `shell -c`, validare prin passthrough a DDL-ului `billing current` și `org create`, precum și passthrough pentru `42501`.
- `sslmode=allow` se reconectează și face upgrade la TLS după ce textul clar este respins cu `28000`; conexiunea rămâne reutilizabilă după o eroare `hash_page`.
- Simulează endpoint-urile PD și PG pentru a verifica dacă `doctor` returnează un cod de ieșire nenul atunci când un Store este offline sau supraîncărcat, numărul de regiuni lipsește sau TLS-ul necesar este respins.
