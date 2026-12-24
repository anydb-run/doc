# anydb_cli

`anydb` este punctul de intrare unificat la linia de comandă pentru anydb: este atât un client interactiv pur Rust pentru PostgreSQL v3, cât și un instrument cuprinzător de operare și mentenanță pentru organizații, baze de date, roluri, replicare și facturare. Binarul este numit `anydb`, crate-ul este numit `anydb_cli`, iar dependența de `app/embed` este evitată intenționat, pentru a permite construirea în paralel cu motorul încorporat.

Stratul de protocol reutilizează direct formatul de cadre și transferul TLS din [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), precum și codificarea/decodificarea pachetelor de pornire, SCRAM-SHA-256, `RowDescription` și `DataRow` din [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Spațiul de chei și comenzile de verificare a stării de sănătate sunt accesate prin PD HTTP API v2, fără a fi necesar pornirea runtime-ului clientului TiKV.

## Funcționalități

- În runtime-ul `hio` cu un singur nucleu, conexiunile, TLS-ul și cererile PD HTTP sunt procesate toate pe nucleul curent, fără partajarea stării între firele de execuție.
- `clap_args` se ocupă de parsarea liniei de comandă și oferă automat `--version` / `--help`; fiecare subcomandă are propria pagină de ajutor.
- `serde_nt` este folosit pentru citirea configurațiilor
- Autentificarea suportă text în clar, MD5 și SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` și `--no-tls` sunt utilizate pentru a controla securitatea transmisiei; dintre acestea, `--no-tls` are prioritatea cea mai mare.
- Rezultatele sunt afișate în mod uniform sub formă de tabel aliniat, CSV sau JSON; în JSON, numerele întregi, numerele în virgulă mobilă și valorile booleene își păstrează tipurile native, iar toate celelalte valori sunt afișate ca șiruri de caractere.
- Când serverul returnează `42501`, procesul se încheie cu un cod de ieșire nenul și afișează un mesaj HINT operabil.

## Compilare și rulare

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Puteți rula, de asemenea, direct:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opțiuni globale

| Opțiune | Descriere |
| --- | --- |
| `--host <HOST>` | Adresa PostgreSQL / anydbd, implicit `127.0.0.1` |
| `--port <PORT>` | Portul, implicit `5432` |
| `--user <USER>` | rolul de autentificare, care poate fi scris sub forma `role@org` |
| `--password <PASSWORD>` | parola; dacă nu este furnizată, se citește din `PGPASSWORD` |
| `--database <DATABASE>` | Baza de date țintă |
| `--org <ORG>` | organizația sesiunii; are prioritate față de organizația din `role@org` |
| `--keyspace-prefix <PREFIX>` | prefixul spațiului de chei pentru API v2, implicit `anydb` |
| `--pd <PD>` | Adresa HTTP PD, implicit `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | forțează utilizarea transmisiei în text clar, ignorând `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; implicit `table` |
| `--config <PATH>` | Citește un fișier de configurare `.nt` |

`--keyspace-prefix` furnizat explicit este transmis ca parametru de pornire `keyspace` către anydbd și este utilizat, de asemenea, de subcomenzile `keyspace` / `doctor` pentru accesarea PD API v2.

Rutarea autentificării este consistentă cu `pg/server`:

1. `--org` este transmis prin parametrul de pornire `org` și prin `options=-c org=...`.
2. `--user role@org` transmite numele compus al rolului direct către server pentru a fi rezolvat.
3. TLS SNI utilizează `--host`; atunci când certificatul acoperă convenția `<org>.domain`, serverul va extrage org din eticheta cea mai din stânga.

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

`default_org_timeout` este utilizat ca valoare de rezervă pentru `statement_timeout` doar atunci când parametrul de timeout nu este specificat explicit în `org create` / `org set-timeout`. CLI nu stabilește o limită globală obligatorie; limita efectiv aplicabilă este cea mai mică valoare nenulă dintre nivelurile organizației, bazei de date, rolului și sesiunii.

## Subcomenzi

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` poate fi utilizat în mod repetat. În modul interactiv, instrucțiunile se termină cu `;`, iar `\q`, `quit` sau `exit` pot încheia sesiunea. `RowDescription` și `DataRow` sunt analizate direct de stratul de protocol; modul tabel colectează rândurile pentru a calcula lățimea coloanelor; formatele CSV / JSON

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Comanda `load` execută implicit doar operația de încărcare; dacă keyspace-ul nu există, se poate adăuga `--auto-create` pentru a trimite o cerere `POST /pd/api/v2/keyspaces`. Când starea nu este `ENABLED`, `state` returnează un cod de ieșire nenul.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

Comanda `org use` execută `SET anydb.org` în sesiunea curentă, dar această setare nu este păstrată după ieșirea procesului; comenzile ulterioare ar trebui să transmită explicit `--org acme`.

Parametrul de timeout acceptă sufixele `ms`, `s`, `m`, `h` și `d`, generând `CREATE ORG ... WITH (...)` sau `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Când `SET` depășește limita curentă a organizației sau când limita internă a organizației este setată la `0`, serverul returnează `42501`; CLI afișează eroarea la fel și recomandă reducerea valorii sau contactarea `OrgAdmin`. `RESET` face ca subnivelul să reia moștenirea limitei organizației.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rolurile sunt stocate în `SYS_META_ROLE` (tabelul fizic 14) și sunt izolate la nivel de organizație; rolurile cu același nume nu sunt vizibile în alte organizații. `--conn-limit` și limitele de timeout sunt, de asemenea, supuse limitelor organizației.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Comanda `verify-sync` execută paginarea setului de chei prin `ORDER BY <pk>` (adică `WHERE (pk...) > (last_pk...)`), calculând în mod secvențial, cu memorie O(1), un hash XOF determinist de 256 de biți (`ihash`). Pentru fiecare bloc, se compară numărul de rânduri și valoarea hash-ului; la prima discrepanță detectată, se afișează numărul de rânduri verificate și se returnează un cod de ieșire nenul. `--sslmode` / `--no-tls` se aplică ambelor capete.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Interogări doar-către `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` și `pg_billing_usage_daily`. Când formatul global este `table`, `export` revine automat la CSV; utilizați `--format json` pentru a exporta în JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Verifică succesiv versiunea PD, starea spațiului de chei al API-ului v2, numărul de Regiuni, lista de Store-uri (dacă PD furnizează `slow_score`, se verifică și acesta), precum și conexiunea în clar a portului PostgreSQL și răspunsul `SSLRequest`. Dacă detectarea PD, TiKV (numărul de Regiuni sau starea Store-urilor) sau PostgreSQL eșuează, sau dacă spațiul de chei lipsește/este dezactivat, Store-urile sunt offline/au fost marcate ca tombstone, iar `slow_score` depășește 1, programul va returna un cod de ieșire nenul; totuși, o ieșire completă de diagnosticare va fi generată în continuare.

## Note privind TLS

- `disable`: trimite doar `StartupMessage` în clar.
- `allow`: trimite mai întâi `StartupMessage` în clar; dacă serverul refuză (de exemplu, returnează `28000`), se reconectează și face upgrade la TLS prin `SSLRequest`. Comportament compatibil cu libpq.
- `prefer`: trimite mai întâi `SSLRequest`; dacă serverul îl acceptă, face upgrade la TLS; dacă este refuzat sau negocierea eșuează, revine la o conexiune în clar.
- `require`: este obligatoriu upgrade-ul la TLS, dar certificatele nu sunt verificate (semantica este compatibilă cu libpq).
- `verify-ca`: verifică lanțul de certificate, dar nu și numele de gazdă; `verify-full`: verifică atât lanțul de certificate, cât și numele de gazdă. Mai întâi se încarcă certificatele rădăcină din `SSL_CERT_FILE`; dacă nu sunt găsite, se încearcă succesiv pachetele comune de certificate de sistem (Debian, RHEL, Alpine și alte căi), revenind în final la directorul `SSL_CERT_DIR`.

## Limite cunoscute

- `repl slot-status` returnează LSN-ul brut din `pg_replication_slots`; latența end-to-end între `pgoutput` și `ResolvedTs` din TiKV necesită o conexiune directă la runtime-ul TiKV/CDC, pe care acest CLI nu o stabilește.
- `doctor` raportează starea de sănătate a PD-ului, a spațiului de chei, numărul total de Regiuni, a Store-urilor (inclusiv `slow_score` furnizat de PD) și accesibilitatea portului PG; distribuția Regiunilor la nivel de tabel și detectarea punctelor fierbinți necesită interfețe suplimentare de statistică PD.

## Teste

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Aria de acoperire a testelor:

- Analiza `clap_args`, prioritatea configurării `serde_nt`, formatele `--sslmode` / `--no-tls` și formatul de destinație `role@org`.
- Generarea SQL, analiza duratei, formatarea JSON/CSV și logica de fragmentare prin hash.
- Un simulator ușor de răspunsuri PG Wire, construit pe baza ascultătorului `pg/net`: suportă autentificarea în clar și SCRAM-SHA-256, `shell -c`, verificarea prin passthrough a DDL-urilor `billing current` și `org create`, precum și passthrough-ul pentru `42501`.
- `sslmode=allow` se reconectează și face upgrade la TLS după ce o conexiune în clar este refuzată din cauza erorii `28000`; conexiunea poate fi reutilizată chiar dacă apare o eroare `hash_page`.
- Simulează endpoint-urile PD și PG pentru a verifica dacă `doctor` returnează un cod de ieșire nenul atunci când un Store este offline sau supraîncărcat, când lipsește numărul de Regiuni sau când TLS-ul solicitat este refuzat.
