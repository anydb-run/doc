<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ro/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ro/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ro/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ro/mobile.24.svg" width="100%" alt="Apasă pentru a încerca AnyDB, baza de date distribuită multi-protocol" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB este o bază de date distribuită multiprotocol scrisă integral în Rust. Se bazează pe cheile [TiKV](https://github.com/tikv/tikv)

Consolidează mai multe protocoale pe o bază unificată de stocare distribuită, multi-tenanță și metrizare a utilizării, fără a fi necesară menținerea de cluster-uri separate pentru fiecare motor. Suportă scalare orizontală fluidă, până la ordinul zecilor de milioane, și poate susține milioane de conexiuni idle.

Pe lângă funcționarea ca bază de date primar autonomă, AnyDB poate fi montat direct ca replică a unei baze de date primar PostgreSQL (PG) sau Valkey (Redis) existente, pentru backup la distanță, descărcarea analizelor în doar citire și migrarea incrementală. Funcționalitatea echivalentă pentru MariaDB și Oracle se află pe roadmap.

## Suport de protocol

PostgreSQL și Valkey sunt activate implicit pe partea de server și pot fi decuplate prin flag-uri de trăsături Cargo după necesitate. MariaDB și Oracle nu fac parte din setul implicit de trăsături și necesită activare explicită. Fiecare protocol ascultă pe un port independent, iar spațiile de chei dedicate sunt izolate prin prefixe configurabile, permițând unui singur cluster TiKV să găzduiască mai multe instanțe AnyDB fără interferențe.

| Protocol | Port implicit | Flag de trăsătură | Stare implicită | Compatibilitate și arii de replicare |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Activat | Protocolul PostgreSQL 19 și replicare logică bidirecțională bazată pe `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Activat | Protocolul Valkey 9.2 (implicit RESP2, upgrade la RESP3 prin `HELLO 3`), Lua 5.1/funcții (implicit RESP2, activare RESP3 prin `setresp(3)`) și replicare `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Dezactivat, roadmap | Protocolul MariaDB 13.2 și replicare bidirecțională Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Dezactivat, roadmap | Semantică bazată pe [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocol TNS și flux de modificări logice |

Teste de regresie de la cap la cap acoperind compatibilitatea cu fluxurile de lucru principale ale aplicațiilor open-source și a instrumentelor de administrare, vezi [compat](https://atomgit.com/anydb/compat).

## Replică și backup la distanță

Prin absorbirea fluxurilor native de replicare ale fiecărui protocol, AnyDB poate sincroniza datele ca replică, fără a modifica bazele de date primar sau codul aplicațiilor existente:

- Backup de disaster recovery la distanță: abonare la modificările de pe master-ul upstream între centre de date și persistența lor centralizată în același cluster TiKV.
- Distribuirea încărcării pentru citire și raportare: procesează interogări de citire, exporturi statistice și extragerea de backup-uri, pentru a reduce încărcarea master-ului sursă.
- Prevenirea buclelor bidirecționale și decuplarea fazațată: utilizarea identificatorilor de proveniență a tranzacțiilor pentru a preveni buclele de replicare, suportând compararea scrierilor duble în timpul migrării și exerciții de decuplare.

## Multi-tenant și guvernanță

- Izolarea organizațiilor și a bazelor de date: suportă identificatori de organizație `u64` și identificatori de bază de date `u64`. O organizație idle consumă aproximativ 1 KB de metadate, fără alocarea unui fir dedicat sau a unui Region gol.
- Programarea conexiunilor și deshidratarea stării: implementare prin [hio](https://crates.io/crates/hio) a legării pe nucleu și a buclei de evenimente de rețea fără blocări. Starea conexiunilor idle poate fi deshidratată și suspendată, pentru a menține linia de bază a memoriei în limite rezonabile.
- GVERNAREA timeout-urilor pe patru niveluri: cea mai mică valoare nenulă dintre nivelurile organizație, bază de date, utilizator și sesiune este luată ca limită superioară a timeout-ului, aplicând o constrângere uniformă pentru interogările lente și tranzacțiile lungi.
- Metrizare a utilizării și alocarea costurilor: statistică în timp real a citirilor, scrierilor, calculului și stocării pe organizație, bază de date și utilizator, facilitând construirea unui sistem de facturare multi-organizație.

## Contenere de scară ultra-mare și segmentare chineză

- Stocarea containerelor de scară de sute de milioane: conteneryle Hash, Set, ZSet, List, Stream și Bitmap din Valkey (Redis) sunt despărțite în sub-chei versionate și stocate în TiKV. Conteneryle mari sunt eliminate prin comutare de versiuni combinată cu curățare asincronă în fundal, iar trezirea coziilor de blocare este condusă de fluxul de modificări și notificările inter-nucleu.
- Segmentare chineză și căutare full-text: căutarea full-text SQL și Valkey Search utilizează [mcut](https://crates.io/crates/mcut) pentru segmentarea textului chinez și [lexf](https://crates.io/crates/lexf) pentru normalizarea morfologică, pentru a construi indexul invers.

## Roadmap: MariaDB și Oracle

În această fază, livrarea pentru utilizatori cuprinde PostgreSQL, Valkey și componentele de bază partajate. Protocoalele, dialectele, vedele de sistem, replicarea și suitele de compatibilitate pentru MariaDB și Oracle rămân în codul sursă și în poarta de teste de regresie, dar nu sunt incluse în ediția implicită:

- Trăsăturile Cargo implicite ale `app/srv` și `app/embed` includ doar `pg`, `valkey`, `builtin_all` și `pg_abi`; construirea MariaDB sau Oracle necesită activarea explicită a trăsăturii `mariadb` sau `oracle`.
- Configurările container-ului și pentru dezvoltare locală setează implicit `mariadb.enabled` și `oracle.enabled` la `false`; configurările de integrare dedicate le pot reactiva.
- Cardurile de sarcini relevante se află în directorul `issue/next/`, grupate pe categorii: suite de compatibilitate, administrare, replicare, aplicații de ecosistem și performanță. Linia principală curentă nu le-a alocat încă canale paralele de dezvoltare.
- `./test.sh` și `./sh/clippy.sh` utilizează încă `--all-features`, deci testele existente pentru ambele motoare rămân drept poartă de regresie, nu drept obiectiv de acceptanță curent.

Pentru a le reactiva, este necesar mai întâi completarea sarcinilor P0/P1 în așteptare pentru PostgreSQL, Valkey și componentele de bază partajate, furnizarea a cel puțin unui traseu de acceptanță reprodabil dintr-o aplicație reală și confirmarea că acestea nu vor ocupa din nou executorul sau calea de protocol partajate.

## Structura modulelor

| Director | Responsabilitate |
| --- | --- |
| `core/` | Tipuri independente de protocol, codare/decodare a cadrelor, codificare aritmetică, serializare a tuplurilor, structură de bază pentru full-text și evaluare vectorizată a expresiilor |
| `net/` | Primitivi de rețea partajate între protocoale și asamblarea ascultorilor |
| `kv/` | Stratul de transport gRPC TiKV, coprocesoare, control al fluxului, mânere de Keyspace și coordonare a tranzacțiilor |
| `engine/` | Metadate de catalog, AutoID, indici, stocare tranzacțională, DDL online, partiționare, căutare full-text, catalog de organizații, metrizare a utilizării și captare a modificărilor |
| `sql/` | dialecte SQL, reprezentare intermediară, optimizare a planurilor, executor, mașină virtuală și declanșatoare |
| `db/pg/` | protocol, analiză, legare, acces de rețea, motor, vederi de sistem și replicare logică PostgreSQL |
| `db/valkey/` | protocol, stocare, server, replicare, cozi, Lua, JSON și căutare Valkey |
| `db/mariadb/`, `db/oracle/` | protocoluri și implementări MariaDB și Oracle din harta de drum |
| `plugin/` | module de extensie încorporate și adaptor compatibil cu ABI C pentru PG |
| `app/` | runtime încorporat, demon de servicii, interfață de administrare și instrumente de linie de comandă |
| `dev/` | substitute de testare și runtime de sprijin pentru dezvoltare |
| `tests/` | cazuri de test pentru evaluarea compatibilității de bază și validare end-to-end |

## Pornire rapidă cu containere

Clonați [repa de deploy container AnyDB](https://github.com/anydb-run/docker) pentru a porni cu un singur clic un cluster de demonstrație sau un mediu local de dezvoltare cu consolă încorporată:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cluster central minim (date persistate montate în ./data/pd și ./data/tikv)
./up.js

# Sau pornire prin mediu local de dezvoltare cu un singur clic, care include consolele pgAdmin 4 și phpMyAdmin fără parolă
./dev.js
```

Pentru rețele din zona continentală a Chinei, se poate folosi adresa AtomGit `https://atomgit.com/anydb/docker.git` ca înlocuire; pentru mai multe informații despre opțiuni și parametri de configurare, consultați [docker](https://atomgit.com/anydb/docker).

## Construire și rulare

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Rulare teste

Rulați `./test.sh` din directorul rădăcină al repozitoriului, activând toate funcționalitățile, executând testele standard și agregând elementele eșuate. În timpul dezvoltării, folosiți `-p` pentru selectarea pachetului și `--test` pentru selectarea grupului de teste, evitând compilarea testelor irelevante. La final se poate adăuga un fragment de nume de caz.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Cazurile de test pentru permisiuni, comenzi, rețea, pipeline-uri și stocare ale Valkey se găsesc în `access`, `command`, `network`, `pipeline` și, respectiv, `storage`. Adăugați cazurile noi în directorul corespunzător și înregistrați modulele în `main.rs`. Testele care necesită un alocator global independent se compilează separat.

Interfața de administrare are un spațiu de lucru separat; rulați `./app/admin/test.sh` pentru a verifica permisiunile locale și operațiile de citire/scriere privind consumul. Opțiunea `--all` permite verificarea simultană a deschiderii reale a bazei de date, a grupului de calcul și a procesului de măsurare; este necesar ca `anydbd` să fie construit anterior.

### Configurare

Fișierul de configurare utilizează formatul [NestedText](https://nestedtext.org/) și este parsat de [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: prefixul spațiului de chei pentru API v2, partajat de toate motoarele.
- `node_id`: identificatorul unic la nivel global al nodului de calcul.
- `auto_create_keyspace`: dacă spațiul de chei nu există, acesta este creat automat prin PD.
- `worker_core_cnt`: numărul de nuclee de lucru. Sistemul alocă automat un nucleu suplimentar de infrastructură pentru CDC și GC.
- `admin_listen`: adresa de ascultare pentru interfața de administrare și indicatorii de monitorizare.
- `default_org_timeout`: șablonul implicit de timeout pentru organizațiile nou create, exprimat în milisecunde (`0` înseamnă fără limită).
- `tls_mode`: modul de securitate a transmisiei; sunt acceptate valorile `disabled`, `allow` și `require`. Ultimele două necesită configurarea simultană a `tls_cert` și `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: secțiuni de configurare independente pentru fiecare motor; `enabled` controlează activarea ascultării, iar `plain_listen` configurează adresa de ascultare în text clar.
- `valkey.inline_value_max_byte`: limita maximă pentru stocarea inline a valorilor; depășirea acestei limite determină comutarea pe calea fragmentată.
- `tikv.pd_endpoint_li`: listă de adrese ale nodurilor PD, separate prin virgulă.

## Lansare precompilată și construcție multiplatformă

La fiecare push al etichetei `pg-v*`, fluxul de lucru construiește în paralel, într-un container Linux, șase ținte de lansare pentru Linux, macOS și Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` și `SHA256SUMS.txt`) și le publică pe GitHub Releases.

Fluxul local de pre-construcție, verificare și lansare cu un singur clic:

```bash
# Compilare încrucișată locală cu Docker și verificare pentru toate țintele (implicit se folosește sursa de imagini din ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Previzualizare sau executare a lansării cu un singur clic (actualizare VERSION, commit, etichetare și push prin SSH pe GitHub)
./dist.js --dry-run
./dist.js
```

Pentru variabilele de mediu stratificate (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), actualizarea periodică a imaginilor și descrierea scripturilor de flux de lucru, consultați [Lansare multiplatformă și integrare continuă](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Pentru rezultatele testelor de stres și a comparațiilor de performanță, consultați [bench](https://atomgit.com/anydb/bench).
