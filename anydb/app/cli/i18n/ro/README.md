# anydb_cli

`anydb` este punctul de intrare unificat la linia de comandă pentru anydb: este atât un client interactiv PostgreSQL v3 implementat integral în Rust, cât și un instrument de operare și întreținere complet pentru locatari, baze de date, roluri, replicare și facturare. Numele binarului este `anydb`, iar numele crate-ului este `anydb_cli`; nu depinde intenționat de `app/embed`, astfel încât poate fi construit în paralel cu motorul încorporat.

Stratul de protocol reutilizează direct împărțirea în cadre și transportul TLS din [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), pachetul de pornire, SCRAM-SHA-256 și codificarea/decodificarea `RowDescription` și `DataRow` din [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Comenzile pentru keyspace și inspecție accesează PD HTTP API v2, fără a fi nevoie să se pornească runtime-ul clientului TiKV.

## Caracteristici

- Runtime `hio` pe un singur nucleu: conexiunile, TLS și cererile PD HTTP se realizează toate pe nucleul curent, fără stare partajată între fire.
- `clap_args` se ocupă de parsarea liniei de comandă și suportă automat `--version` / `--help`; fiecare subcomandă are propria pagină de ajutor.
- `serde_nt` citește configurația NestedText; prioritatea este fixă: linia de comandă > variabile de mediu > `.nt` > valori implicite.
- Autentificarea suportă cleartext, MD5 și SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` și `--no-tls` controlează securitatea transportului; `--no-tls` are prioritatea cea mai mare.
- Rezultatele sunt afișate uniform ca tabel aliniat, CSV sau JSON; în JSON, valorile întregi, în virgulă mobilă și booleene își păstrează tipurile native, iar restul sunt afișate ca șiruri de caractere.
- Când serverul returnează `42501`, procesul se încheie cu un cod nenul și afișează un HINT acționabil.

## Construire și rulare

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Se poate rula și direct:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opțiuni globale

| Opțiune | Descriere |
| --- | --- |
| `--host <HOST>` | Adresa PostgreSQL / anydbd, implicit `127.0.0.1` |
| `--port <PORT>` | Portul, implicit `5432` |
| `--user <USER>` | Rolul de autentificare, poate fi scris ca `role@tenant` |
| `--password <PASSWORD>` | Parola; dacă nu este furnizată, se citește `PGPASSWORD` |
| `--database <DATABASE>` | Baza de date țintă |
| `--tenant <TENANT>` | Locatarul sesiunii; are prioritate față de locatarul din `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Prefixul keyspace pentru API v2, implicit `anydb` |
| `--pd <PD>` | Adresa PD HTTP, implicit `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Forțează text clar, ignorând `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, implicit `table` |
| `--config <PATH>` | Citește fișierul de configurare `.nt` |

`--keyspace-prefix` specificat explicit este trimis către anydbd ca parametru de pornire `keyspace` și este folosit totodată de subcomenzile `keyspace` / `doctor` pentru accesarea PD API v2.

Rutarea autentificării este aliniată cu `pg/server`:

1. `--tenant` este transmis prin parametrul de pornire `tenant` și prin `options=-c tenant=...`.
2. `--user role@tenant` transmite direct numele compus al rolului către server pentru interpretare.
3. SNI-ul TLS folosește `--host`; când certificatele acoperă conform convenției `<tenant>.domain`, serverul obține locatarul din eticheta cea mai din stânga.

## Fișierul de configurare

Exemplu de configurație NestedText:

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

`default_tenant_timeout` servește drept valoare de rezervă pentru `statement_timeout` doar când `tenant create` / `tenant set-timeout` nu primesc explicit niciun parametru de timeout. CLI-ul nu impune niciun plafon global rigid; limita finală este valoarea minimă nenulă dintre cele patru niveluri: locatar, bază de date, rol și sesiune.

## Subcomenzi

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` poate fi repetat. În modul interactiv, instrucțiunile se încheie cu `;`, iar `\q`, `quit`, `exit` închid sesiunea. `RowDescription` și `DataRow` sunt interpretate direct de stratul de protocol; modul tabel colectează rândurile pentru a calcula lățimea coloanelor; CSV / JSON sunt de asemenea acceptate.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` doar încarcă implicit; dacă lipsește, adăugarea `--auto-create` apelează `POST /pd/api/v2/keyspaces`. `state` returnează un cod de ieșire nenul când starea nu este `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` execută `SET anydb.tenant` în sesiunea curentă, dar setarea nu se păstrează după ieșirea procesului; pentru comenzile ulterioare transmiteți explicit `--tenant acme`.

Parametrii de timeout acceptă sufixele `ms`, `s`, `m`, `h`, `d` și generează `CREATE TENANT ... WITH (...)` sau `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Când `SET` depășește limita curentă a locatarului sau setează la `0` limita din interiorul locatarului, serverul returnează `42501`; CLI-ul afișează mesajul ca atare și sugerează reducerea valorii sau contactarea `TenantAdmin`. `RESET` face ca nivelurile inferioare să moștenească din nou limita locatarului.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rolurile sunt stocate în `SYS_META_ROLE` (tabelul fizic 14) și sunt izolate pe locatari; un rol cu același nume nu este vizibil în alți locatari. `--conn-limit` și plafoanele de timeout sunt și ele supuse plafonului locatarului.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` efectuează paginare cu set de chei conform `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), calculează secvențial, în flux, un hash XOF determinist de 256 de biți (`ihash`), cu o utilizare a memoriei de O(1). Pentru fiecare bloc, compară numărul de rânduri și hash-ul; la prima discrepanță, afișează numărul de rânduri verificate și returnează un cod de ieșire nenul. `--sslmode` / `--no-tls` se aplică simultan ambelor capete.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Interogări doar-citire pentru `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` și `pg_billing_usage_daily`. Când formatul global este `table`, `export` trece automat la CSV; se poate folosi `--format json` pentru a exporta în JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Verifică succesiv versiunea PD, starea keyspace-ului API v2, numărul de regiuni, lista de Store (inclusiv `slow_score`, dacă PD o furnizează) și conectivitatea în clar a portului PostgreSQL, precum și răspunsul la `SSLRequest`. Returnează un cod de ieșire nenul dacă detectarea PD, TiKV (numărul de regiuni sau starea Store-urilor) sau PostgreSQL eșuează, sau dacă keyspace-ul lipsește, nu este activat, un Store este offline, este un tombstone sau `slow_score` depășește 1; rezultatele diagnosticului sunt totuși afișate integral.

## Despre TLS

- `disable`: trimite doar `StartupMessage` în clar.
- `allow`: trimite mai întâi `StartupMessage` în clar; dacă serverul refuză (de exemplu, cu `28000`), se reconectează și face upgrade la TLS prin `SSLRequest`. Comportament compatibil cu libpq.
- `prefer`: trimite mai întâi `SSLRequest`; dacă serverul îl acceptă, face upgrade la TLS; dacă refuză sau negocierea eșuează, revine la conexiune în clar.
- `require`: upgrade-ul la TLS este obligatoriu, dar certificatele nu sunt validate (semantica este compatibilă cu libpq).
- `verify-ca`: validează lanțul de certificate, dar nu și numele gazdei; `verify-full`: validează atât lanțul de certificate, cât și numele gazdei. Pentru certificatul rădăcină, se citește mai întâi `SSL_CERT_FILE`; în caz contrar, se încearcă succesiv bundle-urile sistemice comune (căile din Debian, RHEL, Alpine etc.), iar în final se revine la directorul `SSL_CERT_DIR`.

## Limite cunoscute

- `repl slot-status` afișează LSN-ul brut din `pg_replication_slots`; latența end-to-end a `pgoutput` și `ResolvedTs` din TiKV necesită o conexiune directă la runtime-ul TiKV/CDC, pe care acest CLI nu o stabilește.
- `doctor` oferă informații despre PD, keyspace, numărul total de regiuni, starea de sănătate a Store-urilor (inclusiv `slow_score` expus de PD) și accesibilitatea portului PG; distribuția regiunilor pe tabel și detectarea punctelor fierbinți necesită interfețe suplimentare de statistică PD.

## Testare

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Acoperirea testelor:

- Analiza `clap_args`, prioritatea configurării `serde_nt`, `--sslmode` / `--no-tls` și formatarea țintei `role@tenant`.
- Generarea SQL, analiza duratei, formatarea JSON/CSV și logica de partiționare a hash-ului.
- Un răspunsitor PG Wire mock, ușor, construit cu ascultătorul `pg/net`: autentificare în clar și SCRAM-SHA-256, `shell -c`, validarea intactă a DDL-urilor `billing current` și `tenant create`, precum și transparentizarea `42501`.
- `sslmode=allow` se reconectează și face upgrade la TLS după ce conexiunea în clar este refuzată cu `28000`; conexiunea poate fi reutilizată chiar și după o eroare în `hash_page`.
- Se simulează endpoint-urile PD și PG pentru a verifica că `doctor` returnează un cod de ieșire nenul în caz de Store offline sau suprasolicitat, număr lipsă de regiuni sau refuzul TLS-ului obligatoriu.
