<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ro/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ro/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ro/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ro/mobile.24.svg" width="100%" alt="Faceți clic pentru a încerca AnyDB, baza de date distribuită multi-protocol" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB este o bază de date multi-protocol scrisă integral în Rust, construită pe o interfață unificată de stocare cheie-valoare, un runtime fără blocare, partajat la nivel de nucleu și un motor de stocare local de înaltă densitate.

Integrează mai multe protocoale pe un motor de stocare unificat, cu multi-tenancy și monitorizare a consumului, fără a necesita instanțe separate pentru fiecare motor. Suportă extindere lină și suspendarea a milioane de conexiuni inactive.

Pe lângă funcționarea ca bază de date primar autonomă, AnyDB poate fi montat direct ca replică a unei baze de date primar PostgreSQL (PG) sau Valkey (Redis) existente, pentru backup la distanță, descărcarea analizelor în doar citire și migrarea incrementală. Funcționalitatea echivalentă pentru MariaDB și Oracle se află pe roadmap.

## Suport de protocol

PostgreSQL și Valkey sunt activate implicit pe server și pot fi reduse la cerere prin opțiuni Cargo. MariaDB și Oracle nu fac parte din setul implicit de funcționalități și trebuie activate explicit. Fiecare protocol ascultă pe un port independent și își izolează intervalul de date prin prefixul spațiului de chei, permițând acelei instanțe să găzduiască mai multe spații de lucru fără interferențe.

- PostgreSQL (`pg`, activat implicit, port implicit `5432`): protocolul PostgreSQL 19 și replicarea logică bidirecțională bazată pe `pgoutput`.
- Valkey (`valkey`, activat implicit, port implicit `6379`): protocolul Valkey 9.2 (implicit RESP2, actualizare la RESP3 prin `HELLO 3`), Lua 5.1/funcții (implicit RESP2, RESP3 activat prin `setresp(3)`) și replicarea `PSYNC2`/AOF.
- MariaDB (`mariadb`, dezactivat implicit, în planul de dezvoltare, port implicit `3306`): protocolul MariaDB 13.2 și replicarea bidirecțională Binlog.
- Oracle (`oracle`, dezactivat implicit, în planul de dezvoltare, port implicit `1521`): semantica bazată pe [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocolul TNS și fluxul de modificări logice.

Teste de regresie de la cap la cap acoperind compatibilitatea cu fluxurile de lucru principale ale aplicațiilor open-source și a instrumentelor de administrare, vezi [compat](https://atomgit.com/anydb/compat).

## Replică și backup la distanță

Prin absorbirea fluxurilor native de replicare ale fiecărui protocol, AnyDB poate sincroniza datele ca replică, fără a modifica bazele de date primar sau codul aplicațiilor existente:

- Backup pentru recuperare în caz de dezastru la distanță: abonare la modificările bazei de date master din alt centru de date, cu persistarea lor într-o stocare unificată cheie-valoare.
- Distribuirea încărcării pentru citire și raportare: procesează interogări de citire, exporturi statistice și extragerea de backup-uri, pentru a reduce încărcarea master-ului sursă.
- Prevenirea buclelor bidirecționale și decuplarea fazațată: utilizarea identificatorilor de proveniență a tranzacțiilor pentru a preveni buclele de replicare, suportând compararea scrierilor duble în timpul migrării și exerciții de decuplare.

## Multi-tenant și guvernanță

- Izolarea organizațiilor și a bazelor de date: suportă identificatori de organizație `u64` și identificatori de bază de date `u64`. O organizație inactivă consumă aproximativ 1 KB de metadate și nu i se alocă fire de execuție dedicate sau spațiu rezervat.
- Programarea conexiunilor și deshidratarea stării: implementare prin [hio](https://crates.io/crates/hio) a legării pe nucleu și a buclei de evenimente de rețea fără blocări. Starea conexiunilor idle poate fi deshidratată și suspendată, pentru a menține linia de bază a memoriei în limite rezonabile.
- GVERNAREA timeout-urilor pe patru niveluri: cea mai mică valoare nenulă dintre nivelurile organizație, bază de date, utilizator și sesiune este luată ca limită superioară a timeout-ului, aplicând o constrângere uniformă pentru interogările lente și tranzacțiile lungi.
- Metrizare a utilizării și alocarea costurilor: statistică în timp real a citirilor, scrierilor, calculului și stocării pe organizație, bază de date și utilizator, facilitând construirea unui sistem de facturare multi-organizație.

## Contenere de scară ultra-mare și segmentare chineză

- Stocarea containerelor la scară de sute de milioane: containerele Hash, Set, ZSet, List, Stream și Bitmap din Valkey (Redis) sunt descompuse în sub-chei cu versiuni și stocate în sistemul cheie-valoare. Containerelor mari li se aplică ștergerea prin comutarea versiunilor combinată cu curățarea asincronă în fundal, iar trezirea cozilor de blocare este declanșată de fluxul de modificări și de notificările între nuclee.
- Segmentare chineză și căutare full-text: căutarea full-text SQL și Valkey Search utilizează [mcut](https://crates.io/crates/mcut) pentru segmentarea textului chinez și [lexf](https://crates.io/crates/lexf) pentru normalizarea morfologică, pentru a construi indexul invers.

## Roadmap: MariaDB și Oracle

În această fază, livrarea pentru utilizatori cuprinde PostgreSQL, Valkey și componentele de bază partajate. Protocoalele, dialectele, vedele de sistem, replicarea și suitele de compatibilitate pentru MariaDB și Oracle rămân în codul sursă și în poarta de teste de regresie, dar nu sunt incluse în ediția implicită:

- Trăsăturile Cargo implicite ale `app/srv` și `app/embed` includ doar `pg`, `valkey`, `builtin_all` și `pg_abi`; construirea MariaDB sau Oracle necesită activarea explicită a trăsăturii `mariadb` sau `oracle`.
- Configurările container-ului și pentru dezvoltare locală setează implicit `mariadb.enabled` și `oracle.enabled` la `false`; configurările de integrare dedicate le pot reactiva.
- Cardurile de sarcini relevante se află în directorul `issue/next/`, grupate pe categorii: suite de compatibilitate, administrare, replicare, aplicații de ecosistem și performanță. Linia principală curentă nu le-a alocat încă canale paralele de dezvoltare.
- `./test.sh` și `./sh/clippy.sh` utilizează încă `--all-features`, deci testele existente pentru ambele motoare rămân drept poartă de regresie, nu drept obiectiv de acceptanță curent.

Pentru a le reactiva, este necesar mai întâi completarea sarcinilor P0/P1 în așteptare pentru PostgreSQL, Valkey și componentele de bază partajate, furnizarea a cel puțin unui traseu de acceptanță reprodabil dintr-o aplicație reală și confirmarea că acestea nu vor ocupa din nou executorul sau calea de protocol partajate.

## Structura modulelor

- `core/`: tipuri de bază independente de protocol, codificare aritmetică, serializarea tuplurilor, structuri de bază pentru căutarea text integrală și evaluarea expresiilor vectorizate.
- `net/`: primitive de rețea comune mai multor protocoale și asamblarea ascultătorilor.
- `kv/`: interfața unificată de stocare (`spi`), format compact, motor LSM local, tranzacții MVCC, rutare prin fragmentare, RPC și compresie asincronă.
- `engine/`: metadate de director, AutoID, indici, stocare tranzacțională, DDL online, partiționare, căutare text integrală, directorul organizațiilor, monitorizarea consumului și capturarea modificărilor.
- `sql/`: dialecte SQL, reprezentare intermediară, optimizarea planului, executor, mașină virtuală și declanșatori.
- `db/pg/`: protocolul PostgreSQL, analiză sintactică, legare, acces la rețea, motor, vederi de sistem și replicare logică.
- `db/valkey/`: protocolul Valkey, stocare, server, replicare, cozi, Lua, JSON și căutare.
- `db/mariadb/`, `db/oracle/`: protocoalele și implementările MariaDB și Oracle aflate în planul de dezvoltare.
- `plugin/`: pluginuri de extensie integrate și adaptoare compatibile cu PG C ABI.
- `app/`: runtime încorporat, demoni de serviciu, interfețe de administrare și instrumente de linie de comandă.
- `dev/`: înlocuitori de testare și runtime-uri auxiliare pentru dezvoltare.
- `tests/`: cazuri de testare pentru evaluarea compatibilității de bază și validarea end-to-end.

## Pornire rapidă cu containere

Clonați depozitul independent [AnyDB container deployment](https://github.com/anydb-run/docker) pentru a porni cu un singur clic un mediu de dezvoltare local cu un singur nod sau cu o consolă integrată:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Serviciu minim cu un singur nod (datele persistente sunt montate în ./data/anydb)
./up.js

# Sau porniți mediul de dezvoltare local cu un singur clic, care include consolele pgAdmin 4, phpMyAdmin și DbGate fără parolă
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
```

- `keyspace_prefix`: prefixul spațiului de chei partajat de toți motorii.
- `node_id`: numărul unic global al nodului.
- `auto_create_keyspace`: dacă spațiul de chei nu există, dacă acesta trebuie creat automat.
- `worker_core_cnt`: numărul de nuclee de lucru. Sistemul alocă automat un nucleu suplimentar de infrastructură pentru CDC și GC.
- `admin_listen`: adresa de ascultare pentru interfața de administrare și indicatorii de monitorizare.
- `default_org_timeout`: șablonul implicit de timeout pentru organizațiile nou create, exprimat în milisecunde (`0` înseamnă fără limită).
- `tls_mode`: modul de securitate a transmisiei; sunt acceptate valorile `disabled`, `allow` și `require`. Ultimele două necesită configurarea simultană a `tls_cert` și `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: secțiuni de configurare independente pentru fiecare motor; `enabled` controlează activarea ascultării, iar `plain_listen` configurează adresa de ascultare în text clar.
- `valkey.inline_value_max_byte`: limita maximă pentru stocarea inline a valorilor; depășirea acestei limite determină comutarea pe calea fragmentată.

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
