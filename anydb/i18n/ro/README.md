# AnyDB

AnyDB este o bază de date distribuită multiprotocol scrisă integral în Rust, construită pe stocarea cheie-valoare [TiKV](https://github.com/tikv/tikv) și pe programare fără blocare per nucleu, compatibilă nativ cu cele patru protocoale: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) și Valkey(Redis).

Convergează mai multe protocoale pe o singură platformă de stocare distribuită, multi-tenant și metrici, eliminând necesitatea menținerii unor clusteruri separate pentru fiecare motor; suportă în același timp extindere orizontală lină sub scară de zeci de milioane și gestionarea a sute de mii de conexiuni inactive.

În afară de rularea ca primar independent, AnyDB poate fi atașat direct ca replicat secundar al unui primar existent PostgreSQL(PG), MariaDB(MySQL), Oracle sau Valkey(Redis), utilizat pentru backup geografic, redirecționare analitică în numai-citire și migrare progresivă.

## Suport de protocol

La server, toate protocoalele sunt activate implicit și pot fi tăiate selectiv prin comutatoarele de feature Cargo; fiecare protocol ascultă pe un port independent și izolează propriul Keyspace folosind prefixe configurabile, astfel încât un singur cluster TiKV poate susține mai multe instanțe AnyDB care nu se interferează.

| Protocol | Port implicit | Comutator de feature | Compatibilitate și replicare |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Protocol PostgreSQL 19 și replicare logică bidirecțională `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Protocol MariaDB 11.8 și replicare bidirecțională Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Semantici conform [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocol TNS și flux de modificări logice |
| Valkey(Redis) | `6379` | `valkey` | Protocol Valkey 9.2 (implicit RESP2, suport `HELLO 3` pentru trecere la RESP3), Lua 5.1/Function (implicit RESP2, suport `setresp(3)` pentru activarea RESP3) și replicare `PSYNC2`/AOF |

Testele de regresie end-to-end pentru compatibilitatea fluxurilor principale, aplicații open-source și instrumente de administrare se găsesc în [compat](https://atomgit.com/anydb/compat).

## Replicat secundar și backup geografic

Beneficiind de fluxurile native de replicare ale fiecărui protocol, AnyDB poate sincroniza date ca replicat secundar fără a modifica primarul de producție existent sau codul aplicațiilor:

- Backup geografic de toleranță la defecte: abonare la modificările primarului upstream între centre de date, persistență centralizată pe același cluster TiKV.
- Redirecționare citire-nu-modificare și rapoarte: preluare interogări de afaceri în numai-citire, export de statistici și extragere backup, reducând încărcarea primarului sursă.
- Anticipare anti-echou bidirecțional și comutare graduală: identificarea originii tranzacției previne replicarea în buclă, suportând compararea scrierilor duble și exerciții de comutare în timpul migrării.

## Multi-tenant și guvernanță

- Izolare între tenanți și baze de date: suportă identități de tenant și de bază de date la nivel `u64`; un tenant inactiv ocupă aproximativ 1 KB de metadate, fără a aloca un fir de execuție independent sau un Region gol.
- Programare conexiuni și deshidratare: implementare pe baza [hio](https://crates.io/crates/hio) a legării per nucleu și a buclei de evenimente de rețea fără blocare; starea conexiunilor inactive poate fi deshidratată și parcată pentru controlarea pragului minim de memorie.
- Guvernanță a timpilor-limite pe patru niveluri: la nivel tenant, bază de date, utilizator și sesiune, se alege cea mai mică valoare nenulă ca limită superioară, aplicând uniform constrângeri pentru interogări lente și tranzacții lungi.
- Facturare detaliată: agregare în timp real a utilizării (citire/scriere, calcul și stocare) pe tenant, pe bază de date și pe utilizator, facilitând construirea unui sistem de facturare multi-tenant.

## Containere de mari dimensiuni și segmentare de cuvinte în chineză

- Stocare containere la scară de sute de milioane: Hash, Set, ZSet, List, Stream, Bitmap sub Valkey(Redis) sunt stocate în TiKV, împărțite pe sub-chei versionate; ștergerea containerelor mari se realizează prin commutare de versiuni cu curățare asincronă în fundal, iar cozile de blocare sunt trezite prin fluxul de modificări și notificări între nuclee.
- Segmentare de cuvinte în chineză și căutare full-text: căutarea full-text SQL și căutarea Valkey folosesc comun segmentarea [mcut](https://crates.io/crates/mcut) și normalizarea [lexf](https://crates.io/crates/lexf) pentru construirea indexului invers.

## Structura modulelor

| Director | Responsabilitate |
| --- | --- |
| `core/` | Tipuri independente de protocol, codificare aritmetică, serializare a tuplurilor și evaluare vectorizată a expresiilor |
| `codec/` | Codificare binară și instrumente de generare de cod |
| `kv/` | Strat de transport gRPC pentru TiKV, control de flux, handle de Keyspace și coordinare a tranzacțiilor |
| `engine/` | Metadate de catalog, AutoID, indexuri, stocare tranzacțională, DDL online, partionare și căutare full-text |
| `pg/` | Protocol de linie PostgreSQL, acces de rețea, SPI, replicare logică și server |
| `sql/` | Parsing SQL, optimizer, generare planuri de execuție, vederi de sistem, limbaj procedural și declanșatoare |
| `plugin/` | Pluginuri de extindere integrate și adaptare compatibilă cu ABI C PG |
| `app/` | Runtime integrat, daemon de serviciu și instrumente de linie de comandă |
| `tests/` | Evaluare compatibilitate centrală și cazuri de verificare end-to-end |

## Pornire rapidă a containerului

Clonați depozitul independent [AnyDB – depozit de implementare a containerului](https://github.com/anydb-run/docker) pentru a experimenta cu un singur clic un cluster de demonstrație sau un mediu de dezvoltare local cu consolă integrată:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cluster minim de demonstrație (persistența datelor este montată în ./data/pd și ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Sau porniți un mediu de dezvoltare local cu un singur clic, incluzând consola pgAdmin fără parolă
cd dev && ./up.js
```

Pentru rețelele din China, puteți utiliza în schimb adresa AtomGit `https://atomgit.com/anydb/docker.git`; pentru mai multe configurații și explicații privind parametrii, consultați [docker](https://atomgit.com/anydb/docker).

## Construire și rulare

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Fișierul de configurare folosește formatul [NestedText](https://nestedtext.org/) (analizat de [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Numele de Keyspace pentru API v2.
- `auto_create_keyspace`: Dacă Keyspace-ul lipsă este creat automat prin PD.
- `worker_core_cnt`: Numărul de nuclee de lucru; se aloca în plus automat 1 nucleu de infrastructură responsabil de CDC și GC.
- `plain_listen`: Adresa de ascultare pentru serviciul în clar.
- `admin_listen`: Adresa de ascultare pentru panoul de administrare și metricile de monitorizare.
- `default_tenant_timeout`: Șablon implicit de timp-limită pentru tenantul nou creat (milisecunde, `0` = nelimitat).
- `tls_mode`: Mod de securitate a transferului, suportă `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: Listă de adrese ale nodurilor PD, separate prin virgulă.

Rezultatele de testare de încărcare și comparații se găsesc în [bench](https://atomgit.com/anydb/bench).
