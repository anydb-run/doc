<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Faceți clic pentru a încerca baza de date distribuită multi-protocol AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB este o bază de date multi-protocol scrisă integral în Rust, construită pe o interfață unificată de stocare cheie-valoare, un runtime monofonic fără blocări partajate și un motor de stocare local de înaltă densitate.

Integrează mai multe protocoale pe un motor de stocare unificat, cu suport pentru multi-tenancy și monitorizarea utilizării, eliminând necesitatea menținerii unor instanțe separate pentru diferite motoare. Permite scalarea lină și suspendarea conexiunilor inactive, gestionând milioane de astfel de conexiuni.

Pe lângă funcționarea ca bază de date principală independentă, AnyDB poate fi montat direct ca replică a unei baze de date principale PostgreSQL (PG) sau Valkey (Redis) existente, pentru backup la distanță, descărcarea sarcinilor analitice de tip read-only și migrare incrementală. Funcționalități echivalente pentru MariaDB și Oracle rămân în planul de dezvoltare.

## Suport Protocoale

PostgreSQL și Valkey sunt activate implicit pe server și pot fi dezactivate la cerere prin intermediul flag-urilor de funcționalitate Cargo. MariaDB și Oracle nu fac parte din setul implicit de funcționalități și trebuie activate explicit. Fiecare protocol ascultă pe propriul port și izolează intervalul său de date dedicat prin prefixe de keyspace, permițând unei singure instanțe să găzduiască mai multe spații de lucru fără interferențe.

- PostgreSQL (`pg`, activat implicit, port implicit `5432`): protocol PostgreSQL 19 și replicare logică bidirecțională bazată pe `pgoutput`.
- Valkey (`valkey`, activat implicit, port implicit `6379`): protocol Valkey 9.2 (RESP2 implicit, actualizat la RESP3 prin `HELLO 3`), Lua 5.1/funcții (RESP2 implicit, RESP3 activat prin `setresp(3)`) și replicare `PSYNC2`/AOF.
- MariaDB (`mariadb`, dezactivat implicit, în planul de dezvoltare, port implicit `3306`): protocol MariaDB 13.2 și replicare Binlog bidirecțională.
- Oracle (`oracle`, dezactivat implicit, în planul de dezvoltare, port implicit `1521`): semantica bazată pe [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocol TNS și fluxuri logice de modificări.

Teste de regresie end-to-end care acoperă compatibilitatea cu fluxurile de lucru de bază ale aplicațiilor open-source și ale instrumentelor de management; consultați [compat](https://atomgit.com/anydb/compat) pentru detalii.

## Replicare și backup off-site

Prin preluarea fluxurilor native de replicare ale fiecărui protocol, AnyDB poate sincroniza datele ca replică fără a modifica bazele de date primare existente sau codul aplicației:

- Backup pentru recuperare în caz de dezastru între centre de date: Abonați-vă la modificările din bazele de date primare din amonte, aflate în centre de date diferite, și persistați-le în stocarea unificată cheie-valoare.
- Descărcare pentru citiri exclusive și raportare: Gestionați interogările de business de tip citire exclusivă, exporturile de statistici și extragerile de backup pentru a reduce sarcina asupra sursei primare.
- Prevenirea buclelor bidirecționale și comutare în etape: Utilizați identificatorii de origine ai tranzacțiilor pentru a preveni buclele de replicare, permițând compararea scrierilor duale și exerciții de comutare în timpul migrării.

## Multi-tenanță și guvernanță

- Izolarea organizațiilor și a bazelor de date: Suportă identificatori de organizație `u64` și identificatori de bază de date `u64`. O organizație inactivă consumă aproximativ 1 KB de metadate și nu alocă fire de execuție sau arene dedicate.
- Planificarea conexiunilor și deshidratarea stării: Legarea pe fiecare nucleu și buclele de evenimente de rețea fără blocare sunt implementate prin [hio](https://crates.io/crates/hio). Starea conexiunilor inactive poate fi deshidratată și suspendată pentru a menține nivelul de bază al memoriei în limite rezonabile.
- Guvernarea timeout-ului pe patru niveluri: Cea mai mică valoare nenulă dintre nivelurile organizație, bază de date, utilizator și sesiune servește drept plafon pentru timeout, impunând o constrângere uniformă asupra interogărilor lente și tranzacțiilor de lungă durată.
- Măsurarea utilizării și alocarea costurilor: Utilizarea pentru citire/scriere, calcul și stocare este urmărită în timp real per organizație, bază de date și utilizator, facilitând sistemele de facturare multi-organizaționale.

## Containere ultra-mari și segmentarea cuvintelor chinezești

- Stocarea containerelor la scară de sute de milioane: Containerele Hash, Set, ZSet, List, Stream și Bitmap din Valkey (Redis) sunt descompuse în sub-chei versionate și stocate în stocarea cheie-valoare. Containerele mari sunt șterse prin comutarea versiunilor combinată cu curățarea asincronă în fundal, în timp ce trezirile cozilor blocante sunt declanșate de fluxurile de modificări și notificările între nuclee.
- Segmentarea cuvintelor chinezești și căutarea full-text: Atât căutarea full-text SQL, cât și Valkey Search utilizează [mcut](https://crates.io/crates/mcut) pentru segmentarea cuvintelor chinezești și [lexf](https://crates.io/crates/lexf) pentru lematizare, pentru a construi indici inversați.

## Plan de dezvoltare: MariaDB & Oracle

Scopul de livrare vizibil utilizatorului pentru această fază include PostgreSQL, Valkey și infrastructura partajată. Protocoalele, dialectele, vederile de sistem, replicarea și seturile de compatibilitate pentru MariaDB și Oracle rămân în baza de cod și în etapele de testare regresivă, dar nu sunt incluse în distribuția implicită:

- Funcționalitățile Cargo implicite pentru `app/srv` și `app/embed` includ doar `pg`, `valkey`, `builtin_all` și `pg_abi`; compilarea MariaDB sau Oracle necesită activarea explicită a funcționalității `mariadb` sau `oracle`.
- Configurațiile de container și de dezvoltare locală setează implicit `mariadb.enabled` și `oracle.enabled` la `false`; profilurile dedicate de integrare le pot reactiva.
- Cardurile de sarcini aferente se află sub `issue/next/`, grupate pe categorii precum seturi de compatibilitate, administrare, replicare, aplicații din ecosistem și performanță. Nu le-au fost atribuite trasee de dezvoltare paralele pe ramura principală actuală.
- `./test.sh` și `./sh/clippy.sh` folosesc în continuare `--all-features`, astfel încât testele existente pentru ambele motoare rămân etape de testare regresivă, nu criterii actuale de acceptare.

Pentru a le reactiva, trebuie mai întâi finalizate elementele din backlog P0/P1 pentru PostgreSQL, Valkey și infrastructura partajată, furnizat cel puțin un traseu reproductibil de acceptare pentru o aplicație reală și confirmat că nu vor concura din nou pentru executori sau căi de protocol partajate.

## Structura modulelor

- `core/`: Tipuri primitive agnostice față de protocol, codificare aritmetică, serializarea tuplurilor, infrastructură pentru căutare text integrală și evaluarea vectorizată a expresiilor.
- `net/`: Primitive de rețea partajate și asamblarea ascultătorilor pentru diverse protocoale.
- `kv/`: Interfață unificată de stocare (`spi`), formate compacte, motor LSM local, tranzacții MVCC, rutarea shard-urilor, RPC și compresie asincronă.
- `engine/`: Metadate de catalog, AutoID, indici, stocare tranzacțională, DDL online, partiționare, căutare text integrală, director de organizare, măsurarea utilizării și capturarea modificărilor de date.
- `sql/`: Dialecte SQL, reprezentare intermediară, optimizarea planurilor, executor, mașină virtuală și declanșatori.
- `db/pg/`: Protocolul PostgreSQL, parsare, legare, acces la rețea, motor, vederi de sistem și replicare logică.
- `db/valkey/`: Protocolul Valkey, stocare, server, replicare, cozi, Lua, JSON și căutare.
- `db/mariadb/`, `db/oracle/`: Protocoalele și implementările MariaDB și Oracle aflate pe foaia de parcurs.
- `plugin/`: Pluginuri de extensie încorporate și adaptoare compatibile cu ABI-ul C al PG.
- `app/`: Mediu de rulare încorporat, demoni de serviciu, interfețe de management și instrumente de linie de comandă.
- Stub-uri de testare și medii de rulare auxiliare pentru dezvoltare.
- Cazuri de testare pentru evaluarea compatibilității de bază și verificare end-to-end.

## Începere rapidă cu containere

Clonați [repositoriul autonom de implementare a containerului AnyDB](https://github.com/anydb-run/docker) pentru a porni cu o singură comandă un mediu de dezvoltare local pe un singur nod sau o consolă integrată:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Serviciu minimal pe un singur nod (datele sunt salvate în ./data/anydb)
./up.js

# Sau porniți un mediu de dezvoltare local cu un singur clic, care include consolele pgAdmin 4, phpMyAdmin și DbGate fără parolă
./dev.js
```

Pentru rețelele din China continentală, puteți utiliza în schimb adresa AtomGit `https://atomgit.com/anydb/docker.git`; pentru mai multe informații despre opțiunile de configurare și parametri, consultați [docker](https://atomgit.com/anydb/docker).

## Construire și rulare

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Rularea testelor

Rulați `./test.sh` în rădăcina repository-ului pentru a activa toate funcționalitățile, a rula testele obișnuite și a rezuma eșecurile. În timpul dezvoltării, utilizați `-p` pentru a selecta pachetele și `--test` pentru a selecta grupurile de teste, evitând compilarea testelor neconexe. Puteți adăuga la final un fragment din numele unui caz de testare.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Cazurile de testare Valkey pentru permisiuni, comenzi, rețea, pipeline și stocare se află în directoarele `access`, `command`, `network`, `pipeline` și, respectiv, `storage`. Adăugați noile cazuri de testare în directorul corespunzător și înregistrați modulul în `main.rs`. Testele care necesită un alocator global independent trebuie compilate separat.

Interfața de management are propriul spațiu de lucru; rulați `./app/admin/test.sh` pentru a verifica permisiunile locale și operațiile de citire/scriere privind utilizarea. Adăugarea opțiunii `--all` verifică, de asemenea, crearea efectivă a bazei de date, grupurile de calcul și fluxurile de lucru de măsurare, dar trebuie mai întâi să compilați `anydbd`.

### Configurare

Fișierele de configurare utilizează formatul [NestedText](https://nestedtext.org/) și sunt analizate de [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: Prefixul spațiului de chei partajat între motoare.
- `node_id`: Identificator unic la nivel global pentru nod.
- `auto_create_keyspace`: Indică dacă spațiul de chei trebuie creat automat în cazul în care nu există.
- `worker_core_cnt`: Numărul de nuclee pentru lucrători. Sistemul alocă automat un nucleu suplimentar de infrastructură pentru CDC și GC.
- `admin_listen`: Adresa de ascultare pentru interfața de management și metricile de monitorizare.
- default_org_timeout: Șablonul implicit de timeout pentru organizațiile nou create, în milisecunde (`0` înseamnă nelimitat).
- tls_mode: Modul de securitate a transportului; acceptă `disabled`, `allow` și `require`, iar ultimele două necesită configurarea atât a `tls_cert`, cât și a `tls_key`.
- Secțiuni de configurare independente pentru fiecare motor; `enabled` controlează dacă ascultătorul este activat, iar `plain_listen` configurează adresa de ascultare în text clar.
- valkey.inline_value_max_byte: Dimensiunea maximă pentru includerea inline a valorilor; valorile care depășesc această limită sunt direcționate către calea fragmentată.

## Lansări precompilate și build-uri multiplatformă

De fiecare dată când este trimis un tag `pg-v*`, fluxul de lucru construiește simultan pachete de lansare pentru șase ținte pe Linux, macOS și Windows (MSVC) într-un container Linux (`anydb.pg-<os>-<arch>.tar.zst` și `SHA256SUMS.txt`) și le publică pe GitHub Releases.

Build local în mod de probă, verificare și proces de lansare cu un singur clic:

```bash
# Compilare încrucișată și verificare locală a tuturor țintelor cu Docker (folosește implicit sursa oglindă din ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Previzualizare sau executare a lansării cu un singur clic (actualizați VERSION, faceți commit, adăugați tag și trimiteți pe GitHub prin SSH)
./dist.js --dry-run
./dist.js
```

Pentru variabilele de mediu stratificate (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), actualizările programate ale imaginilor și documentația scripturilor de flux de lucru, consultați [Lansare multiplatformă și integrare continuă](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Pentru rezultatele testelor de stres și comparații de performanță, consultați [bench](https://atomgit.com/anydb/bench).
