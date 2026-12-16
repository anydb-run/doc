# AnyDB

AnyDB este o bază de date distribuită, multi-protocol, scrisă integral în Rust. Construită pe stocarea cheie-valoare [TiKV](https://github.com/tikv/tikv) și pe planificarea fără blocare per nucleu, oferă în prezent PostgreSQL (PG) și Valkey (Redis) ca linii principale, în timp ce consolidează continuu fundația comună pentru organizație, catalog, tranzacții, indexare și colectare a gunoiului. MariaDB (MySQL) și Oracle (IvorySQL) își păstrează implementările și testele, dar sunt dezactivate implicit și mutate pe lista de priorități.

Consolidează mai multe protocoale pe o singură fundație de stocare distribuită, multi-tenancy și măsurare, eliminând necesitatea menținerii unor clustere separate pentru diferite motoare. Suportă, de asemenea, scalarea orizontală lină până la zeci de milioane de noduri și poate găzdui milioane de conexiuni inactive.

Pe lângă rularea ca bază de date principală independentă, AnyDB poate fi atașată direct ca replică a unei baze de date principale PostgreSQL (PG) sau Valkey (Redis) existente, pentru backup la distanță, descărcarea sarcinilor de analiză doar-citire și migrare incrementală. Aceleași capacități pentru MariaDB și Oracle rămân pe lista de priorități.

## Suport Protocoale

PostgreSQL și Valkey sunt activate implicit pe server și pot fi eliminate selectiv folosind flag-uri de funcționalitate Cargo. MariaDB și Oracle nu fac parte din setul implicit de funcționalități și necesită o activare explicită. Fiecare protocol ascultă pe un port separat și își izolează propriul Keyspace folosind un prefix configurabil, permițând unui singur cluster TiKV să găzduiască mai multe instanțe AnyDB fără interferențe.

| Protocol | Port implicit | Flag funcționalitate | Stare implicită | Compatibilitate și domeniu de replicare |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Activat | Protocol PostgreSQL 19 și replicare logică bidirecțională prin `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Activat | Protocol Valkey 9.2 (RESP2 implicit, cu upgrade la RESP3 prin `HELLO 3`), Lua 5.1/Function (RESP2 implicit, cu RESP3 activat prin `setresp(3)`), și replicare `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Dezactivat, pe lista de priorități | Protocol MariaDB 11.8 și replicare Binlog bidirecțională |
| Oracle(IvorySQL) | `1521` | `oracle` | Dezactivat, pe lista de priorități | Semantica bazată pe [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocol TNS și fluxuri logice de modificări |

Testele de regresie end-to-end care acoperă compatibilitatea fluxului de lucru principal cu aplicații open-source și instrumente de administrare sunt disponibile în [compat](https://atomgit.com/anydb/compat).

## Replici și Backup la Distanță

Prin ingestarea fluxului nativ de replicare al fiecărui protocol, AnyDB poate sincroniza datele ca replică, fără a modifica bazele de date primare existente sau codul aplicației:

- Backup pentru recuperare în caz de dezastru la distanță: abonați-vă la modificările de la o bază de date primară din alt centru de date și persistați-le central în același cluster TiKV.
- Descărcarea sarcinilor de citire și raportare: gestionați interogările de afaceri doar-citire, exporturile statistice și extragerile de backup pentru a reduce sarcina asupra bazei de date primare sursă.
- Prevenirea buclelor bidirecționale și comutarea în etape: utilizați identificatorii de origine ai tranzacțiilor pentru a preveni buclele de replicare, cu suport pentru compararea scrierilor duale și exercițiile de comutare în timpul migrării.

## Multi-tenanță și guvernanță

- Izolarea organizațiilor și a bazelor de date: suportă identificatori de organizație `u64` și identificatori de bază de date `u64`. O organizație inactivă consumă doar aproximativ 1 KB de metadate și nu i se alocă fire de execuție dedicate sau regiuni goale.
- Schedularea conexiunilor și deshidratarea: implementează fixarea pe fiecare nucleu și bucle de evenimente de rețea fără blocare, utilizând [hio](https://crates.io/crates/hio). Starea conexiunilor inactive poate fi deshidratată și pusă în așteptare pentru a menține nivelul minim de memorie sub control.
- Guvernanța timeout-ului pe patru niveluri: cea mai mică valoare nenulă dintre nivelurile organizație, bază de date, utilizator și sesiune este folosită ca limită de timeout, oferind constrângeri uniforme pentru interogările lente și tranzacțiile de lungă durată.
- Măsurarea utilizării și alocarea costurilor: oferă statistici în timp real privind citirile și scrierile, utilizarea resurselor de calcul și stocare, pe organizație, bază de date și utilizator, facilitând crearea unui sistem de facturare multi-organizațional.

## Containere la scară masivă și segmentarea cuvintelor în chineză

- Stocare pentru sute de milioane de containere: containerele Hash, Set, ZSet, List, Stream și Bitmap din Valkey (Redis) sunt împărțite în subchei versionate și stocate în TiKV. Containerele mari sunt șterse prin comutarea versiunilor, combinată cu curățenie asincronă în fundal, în timp ce trezirile cozilor de blocare sunt declanșate de fluxuri de modificări și notificări între nuclee.
- Segmentarea cuvintelor în chineză și căutarea full-text: atât căutarea full-text SQL, cât și Valkey Search utilizează [mcut](https://crates.io/crates/mcut) pentru segmentarea cuvintelor în chineză și [lexf](https://crates.io/crates/lexf) pentru normalizarea formelor cuvintelor, pentru a construi indici inversați.

## Plan de dezvoltare: MariaDB și Oracle

Scopul de livrare vizibil pentru utilizator în această fază este PostgreSQL, Valkey și fundația partajată. Suitele de protocol, dialect, vizualizări de sistem, replicare și compatibilitate pentru MariaDB și Oracle rămân în depozit și la poarta de regresie, dar nu fac parte din distribuția implicită:

- Funcționalitățile implicite Cargo ale `app/srv` și `app/embed` conțin doar `pg`, `valkey`, `builtin_all` și `pg_abi`; compilarea pentru MariaDB sau Oracle necesită o funcționalitate explicită `mariadb` sau `oracle`.
- Configurațiile de containere și de dezvoltare locală setează implicit `mariadb.enabled` și `oracle.enabled` la `false`; configurațiile dedicate de integrare le pot reactiva.
- Cardurile lor de sarcini se află sub `issue/next/`, grupate după suită de compatibilitate, administrare, replicare, aplicații de ecosistem și performanță. Linia principală curentă nu alocă benzi concurrente pentru ele.
- `./test.sh` și `./sh/clippy.sh` continuă să folosească `--all-features`, astfel încât testele existente pentru ambele motoare rămân o poartă de non-regresie, nu un obiectiv de acceptare curent.

Reactivarea lor necesită epuizarea cozii P0/P1 pentru PostgreSQL, Valkey și fundația partajată, furnizarea a cel puțin unui parcurs reproductibil de acceptare cu aplicații reale și confirmarea că nu mai preiau căile partajate de executor sau de protocol.

## Structura modulelor

| Director | Responsabilități |
| --- | --- |
| `core/` | Tipuri agnostice față de protocol, codificare aritmetică, serializarea tuplurilor și evaluarea vectorizată a expresiilor |
| `codec/` | Instrumente de codificare binară și generare de cod |
| `kv/` | Stratul de transport gRPC TiKV, controlul fluxului, handle-urile Keyspace și coordonarea tranzacțiilor |
| `engine/` | Metadate de catalog, AutoID, indici, stocare tranzacțională, DDL online, partiționare și căutare text integral |
| `pg/` | Protocolul de rețea PostgreSQL, accesul prin rețea, SPI, replicarea logică și serverul |
| `sql/` | Analiza sintactică SQL, optimizator, generarea planului de execuție, vizualizări de sistem, limbaje procedurale și declanșatori |
| `plugin/` | Pluginuri de extensie încorporate și adaptoare de compatibilitate pentru ABI-ul C al PG |
| `app/` | Runtime încorporat, demon de serviciu și instrumente de linie de comandă |
| `tests/` | Evaluări de compatibilitate de bază și cazuri de testare end-to-end |

## Pornire rapidă cu containere

Clonați depozitul independent [de implementare a containerelor AnyDB](https://github.com/anydb-run/docker) pentru a porni un cluster demonstrativ sau un mediu de dezvoltare local cu o consolă încorporată, dintr-un singur clic:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cluster de bază minimal (persistența datelor montată la ./data/pd și ./data/tikv)
./up.js

# Sau lansați mediul de dezvoltare locală cu un singur clic, cu pgAdmin 4 fără parolă și consola phpMyAdmin
./dev.js
```

Pentru rețelele din China continentală, puteți utiliza URL-ul AtomGit `https://atomgit.com/anydb/docker.git` în schimb; consultați [docker](https://atomgit.com/anydb/docker) pentru mai multe informații despre opțiunile de configurare și parametri.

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

Fișierele de configurare utilizează formatul [NestedText](https://nestedtext.org/) și sunt analizate de [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Numele Keyspace-ului pentru API v2.
- `auto_create_keyspace`: dacă se creează automat Keyspace-ul prin PD în cazul în care acesta lipsește.
- `worker_core_cnt`: numărul de nuclee pentru lucrători. Un nucleu suplimentar pentru infrastructură este alocat automat pentru CDC și GC.
- `plain_listen`: adresa de ascultare pentru serviciile în text clar.
- `admin_listen`: adresa de ascultare pentru interfața de administrare și metricile de monitorizare.
- `default_org_timeout`: șablonul implicit de timeout pentru organizațiile nou create, în milisecunde (`0` înseamnă fără limită).
- `tls_mode`: modul de securitate a transportului; acceptă `disabled`, `allow` și `require`.
- `tikv.pd_endpoint_li`: listă separată prin virgulă a adreselor nodurilor PD.

Consultați [bench](https://atomgit.com/anydb/bench) pentru teste de stres ale performanței și rezultate comparative.
