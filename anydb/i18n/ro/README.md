<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Apasă pentru a încerca AnyDB, baza de date distribuită" />
    </picture>
  </a>
</p>

# AnyDB

În era inteligenței artificiale, principalii utilizatori ai bazelor de date se schimbă: de la oameni la agenți inteligenți.

O conversație, o sarcină, o generare de aplicații — bazele de date se creează oriunde și oricând, crescând neîncetat.

Acest nou model de baze de date infinite lovește direct arhitectura tradițională a bazelor de date:

- Volum copleșor de micro-baze de date:

  Bazele de date tradiționale aloca procese, memorie partajată și pool-uri de conexiuni per instanță; chiar în gol, consumă o cantitate semnificativă de memorie.

  În fața unei cantități nelimitate de micro-baze de date, create pe măsură ce apar și aflate în dormiție pe termen lung, resursele hardware sunt complet depășite — orice soluție clasică ajunge la limita posibilului.

- Complexitate operațională ridicată:

  Pe măsură ce costurile de dezvoltare scad în mod constant, „o propoziție, un site" devine norma.

  Configurarea mediilor și a cheilor pentru agenți devine un nou cost operațional.

  Baze de date, stocare de obiecte, domenii, certificate, e-mail și sarcini planificate, și pe mai departe…

  Mai multe servicii funcționează independent, iar costurile de mentenanță sunt mari.

- Scalabilitate limitată:

  Soluii precum [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) se construiesc pe SQLite și stocare de obiecte; deși au un start ușor, limita de capacitate pe bază de date este de doar 10 GB, iar scrierile sunt limitate la procesare serială pe un singur punct.

  De îndată ce o aplicație creată pe fugă înregistrează un avânt de trafic sau o explozie de date, va atinge rapid plafonul arhitectural de capacitate și randament.

O nouă eră impune o nouă arhitectură.

AnyDB a fost creat exact pentru acest scop: construit de la zero pe Rust, un fundament full-stack dedicat suportării bazelor de date nelimitate în era inteligenței artificiale.

AnyDB = stocare de obiecte + bază de date + runtime de funcții serverless + sarcini planificate + server de e-mail + solicitare automată de certificate + rezolvare de domenii + …

## Avantaje arhitecturale

### Suport pentru baze de date nelimitate și tabele nelimitate

În bazele de date tradiționale, fiecare nouă bază de date sau tabel impune crearea de directoare și a mai multor fișiere fizice în sistemul de fișiere, copierea directorului de sistem, ocupând câțiva MB de disc și o cantitate semnificativă de memorie și descriptori de fișiere; la peste zece mii de astfel de obiecte, nodul este suprasolicitat până la colaps.

În AnyDB, fiecare organizație, bază de date și tabel este doar un prefix numeric ușor într-un spațiu de chei unificat, fără crearea de fișiere fizice și fără alocarea de procese independente sau de pool-uri de memorie fixe.

Crearea unei organizații sau a unei baze de date goale adaugă pe disc doar aproximativ 1 KB de metadate; crearea unui tabel gol adaugă doar câteva sute de octeți de metadate.

Datele și metadatele se încarcă la cerere și sunt eliminate automat când nu sunt folosite: chiar dacă în cluster există sute de mii de baze de date și tabele create de agenți și aflate în dormiție pe termen lung, consumul de memorie este aproape zero în absența cererilor, iar la primirea unei cereri răspunsul este instant.

### Un singur fundal acoperă întregul stack, reducând costurile operaționale

O singură imagine de container cuprinde toată funcționalitatea necesară pentru un backend complet de site, activată la cerere:

- Bază de date relațională distribuită (compatibilă cu PostgreSQL, cu suport integrat pentru vectori și căutare full-text)
- Citire și scriere cheie-valoare cu Valkey, scripturi Lua și replici read-only (activabile la cerere)
- Stocare de obiecte compatibilă cu S3
- Runtim pentru funcții serverless
- Lucrări programate distribuite
- Server de poștă electronică
- Obținere automată de certificate
- Rezolvare DNS la nivel de autoritate

Nu mai este necesar să configurați chei între o serie de servicii cloud externe; autorizarea, limitările și revocarea se efectuează uniform pe o singură organizație, cu un singur click.

Integrarea runtimit-ului serverless, a motorului de bază de date și a stocării de obiecte într-un singur proces elimină direct overhead-ul de comunicație inter-servicii, aducând un câștig de performanță semnificativ:

- Eliminarea overhead-ului de rețea multi-hop și a gateway-urilor:

  În arhitecturile cloud tradiționale, accesarea bazei de date de o funcție necesită traversarea rețelei, un handshake TLS și un proxy de pool de conexiuni (în aceeași sală de servere, de obicei 1–5 ms; între zone sau prin gateway HTTP, frecvent 10–30 ms); citirea/scrierea în stocarea de obiecte cloud din funcții sau din baza de date trebuie să parcurgă HTTPS, autentificare prin semnătură și redirectionare prin gateway (10–50 ms per operație, cu coada lungă adesea de 50–150 ms).

  O singură cerere de afaceri care conține câteva interogări în baza de date și una sau două operații de fișier consumă deja zeci sau sute de milisecunde doar din cauza drumurilor de rețea inter-servicii.

- Conectare directă în proces, accelerare semnificativă end-to-end:

  AnyDB integrează runtimit-ul de funcții `workerd` incorporat, motorul de bază de date și stocarea de obiecte în același proces, partajând același ciclu de evenimente `hio`; accesul funcțiilor la baza de date, stocarea de obiecte și trigger-urile de evenimente de pe nodul local se face prin canale inter-proces, zero HTTP, zero handshake suplimentar de criptare, zero redirecție prin gateway extern.

  Pe nodul local, o singură interogare în baza de date sau o operație de citire/scriere pe obiecte coboară la nivelul de 0,1–0,5 ms (între noduri din cluster, prin QUIC pe rețeaua internă, doar 0,5–2 ms).

  Comparativ cu arhitecturile tradiționale multiproces, latența per operație de stocare sau interogare poate fi redusă de 10 până la 50 de ori; pentru interfețele și sarcinile tipice de agenți care implică interogări consecutive în baza de date, operații de fișier și apeluri de callback într-o singură cerere, viteza de răspuns end-to-end se poate îmbunătăți de 5 până la 20 de ori, iar latența pe coada lungă la concurență ridicată se reduce semnificativ.

### Reducerea substanțială a costurilor de stocare

- Stocare de obiecte: coduri erasure cu compresie transparentă în straturi

  Comparativ cu triplarea tradițională care necesită 3× spațiu de disc, codurile erasure necesită doar 1,5× (pe cluster mic, `2+1`, `4+2`) sau chiar 1,25× (pe cluster mare, `8+2`, `16+4`); prin simplu mecanism de redundanță, spațiul economisit depășește 50%–58%.

  Adăugând compresia transparentă în straturi cu `mzstd` (implementat în Rust pur) și LZ4, obiectele de tip log, JSON și text pot economisi încă 50%–75% (fișierele audio/video și imaginile deja compresate sunt ominate automat, fără consum inutil de procesare).

- Bază de date relațională: reducere semnificativă a costului comparativ cu triplarea tradițională PostgreSQL

  PostgreSQL HA tradițional folosește de obicei o topologie cu un nod primar și două replici (triplare), iar datele tabelurilor, indexurile și jurnalurile sunt stocate în trei copii.

  În plus, PostgreSQL aplică în mod implicit compresia per valoare (TOAST, cu `pglz` sau `lz4`) doar pentru câmpurile care depășesc 2 KB; în tabelele de afaceri obișnuite, majoritatea rândurilor mici, textele scurte și paginile de index rămân în esență necomprimate.

  AnyDB comprimă tabelele și indexurile întregi pe blocuri de date, în straturi (stratul cald cu LZ4, stratul cald-racit cu `mzstd` având un raport de compresie mai ridicat și suport pentru dicționar partajat), apoi le scrie pe disc cu cod erasure (factor 1,5 sau 1,25); în fundal este necesară o singură operație de consolidare.

  Avantajele combinate ale compresiei și codului erasure: chiar și în cazul în care afacerile se bazează pe text de volum mare (unde PostgreSQL a declanșat deja compresia TOAST), ocuparea totală a discului este de obicei de trei până la cinci ori mai mică decât la triplarea tradițională; dacă predomină rândurile mici obișnuite și indexuri multiple, ocuparea discului poate scădea la cinci până la zece ori mai mică.

### Depășirea limitelor unei baze de date individuale, cu scalare orizontală lină

- Pornire extrem de ușoară, fără migrare la creșterea bruscă a traficului:

  La nivel de bază, AnyDB se sprijină natural pe stocare distribuită prin fragmentare.

  Bazele de date compacte create la cerință se extind automat pe shard-uri și noduri când traficul crește brusc, fără nevoie de oprire pentru fragmentare sau migrare între motoare.

- Strat de calcul fără stare:

  Toate datele persistente sunt stocate în stratul de stocare de obiecte; nodurile de calcul rețin local doar cache-uri de accelerare care pot fi aruncate oricând.

  Nodurile de calcul pot fi scalate la volan în funcție de trafic; chiar și în cazul unei pene neașteptate nu este necesară recuperarea discului local — la expirarea închirierii (implicit 15 secunde, configurabil), alte noduri preiau automat, fără nicio pierdere a tranzacțiilor commit-uite.

- Suport pentru extindere pe cald:

  Nodurile de stocare și pool-urile de stocare suportă extindere online fără întrerupere, fără oprire, migrare a bazei de date sau reconstruire a datelor vechi.

  De exemplu, la început se poate crea un pool de stocare `2+1` pe 3 mașini; pe măsură ce datele cresc și se adaugă mașini noi, se poate atașa direct un pool nou cu raportul mai eficient `8+2`, iar creșterea ponderii pool-ului nou face ca datele noi să circule automat acolo.

  Când este necesară scoaterea din funcție a mașinilor vechi, se scade ponderea pool-ului vechi la 0; în fundal, datele vechi sunt migrate automat cu limitare de viteză spre pool-ul nou, fără a bloca citirile/scrierile online; după finalizarea mutării, pool-ul vechi poate fi retras în siguranță.

- Decuparea compactării în fundal de interogările online:

  Consolidarea datelor și colectarea gunoiului, operații intense pe disc, pot fi delegate pe mașini separate de cost redus, rulând asincron, fără a concura cu interogările online pentru putere de calcul și lățime de bandă a discului, asigurând latență stabilă la concurență ridicată.

### Runtim de bază dezvoltat intern și dormiție a conexiunilor

- Runtim asincron și librarie de rețea dezvoltate intern:

  La nivel de bază, se sprijină pe [hio](https://atomgit.com/anydb/hio) dezvoltat intern, care acoperă complet programarea asincronă, I/O de fișiere și stack-ul de rețea TCP, UDP, TLS, HTTP și QUIC; pe Linux se activează implicit `io_uring` cu compatibilitate automată cu `epoll`.

  Arhitectura cu un fir de execuție per nucleu: firele de lucru sunt legate one-to-one cu nucleele de CPU, fiecare nucleu având un ciclu de evenimente și un pool de memorie exclusiv, eliminând competiția pe lock-uri inter-nucleu și comutările de context pe căile fierbinți.

  În comparații pe 11 mașini reale cross-platform, pe 103 scenarii de benchmark, viteza medie este de ×1,4 față de runtime-urile asincrone Rust mainstream.

- Mii de conexiuni inactive consumă aproape zero memorie:

  Măsurat pe Linux, 20.000 de conexiuni TCP idle ocupă doar 311,2 KiB de memorie heap, adică 15 octeți pe conexiune.

  În momentul în care o conexiune devine inactivă, sistemul eliberează buferele de citire/scriere și contextul de execuție, păstrând doar un marker de port de monitorizare extrem de mic, fără consum inutil de memorie.

  Pentru conexiunile fără activitate pe termen lung, starea sesiunii este compactată și grupată; memoria fizică eliberată este reordonată periodic și returnată sistemului de operare.

  La primirea unei cereri noi din partea clientului, sistemul activează instant și restaurează contextul, fără niciun impact perceptibil asupra afacerii.

## Început rapid

Pornire a unei instanțe single-node cu volum persistent, printr-o singură comandă Docker (înlocuiește parola cu a ta):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Pentru mai multe detalii despre dezvoltare locală, verificări de sănătate și orchestrare Compose, vezi [Mediu de dezvoltare](./deploy/dev.md); pentru instalare binară bare-metal în producție și cluster HA, vezi [Cluster în producție](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` este utilizat doar pentru a seta parola implicită PostgreSQL; dacă doriți să inițializați simultan cheile de acces pentru stocarea de obiecte S3, consultați [Inițializare și gestionarea acreditivelor](./deploy/init.md).

## Navigare documentație

- [Prezentare generală a arhitecturii](./arch/overview.md): poziționarea pe straturi a întregii stive, guvernanța multi-tenant și mecanismele de integrare în același proces pe straturi.
- [Stratul de stocare de obiecte](./arch/storage.md): compatibilitate cu protocolul S3, cod de eliminare a erorilor, compresie ierarhică, extindere la cald, rutare prin consens și scriere directă pe discuri brute.
- [Stratul de baze de date relaționale](./arch/db.md): compatibilitate cu PostgreSQL, motor cheie-valoare pentru stocare orientată pe obiecte, cache pe două niveluri, calcul fără stare și tranzacții distribuite.
- [Mediul de rulare pentru funcții și servicii extinse](./arch/runtime.md): mediu de rulare pentru funcții `workerd` încorporat, sarcini programate distribuite, e-mail, certificate și rezoluție de nume de domeniu.
- [Mediul de dezvoltare](./deploy/dev.md): pornire rapidă pe un singur nod cu Docker, verificare a persistenței, gestionare multi-organizație și orchestrare cu Compose.
- [Cluster online](./deploy/cluster.md): pachet de instalare binar pentru Linux și implementare cu systemd, disponibilitate ridicată pe trei noduri și cluster cu separare între stocare și calcul.
- [Inițializare și gestionarea acreditivelor](./deploy/init.md): parolă pentru nod unic, inițializare completă a motoarelor (PostgreSQL și chei S3) și recuperare a administratorului root.
- [Distribuirea responsabilităților planului de control și a tokenurilor](./deploy/control.md): împărțirea sarcinilor între baza de date și interfața HTTP, autorizarea nativă a rolurilor și modelul unificat de tokenuri.
- [Activare și permisiuni PostgreSQL](./pg/provision.md): gestionare multi-organizație și multi-bază de date, autorizare a rolurilor și extensii încorporate.
- [Activarea și autorizarea Valkey](./valkey/provision.md), inclusiv [conectare și citire-scriere](./valkey/usage.md), [executarea scripturilor Lua](./valkey/lua.md), [replici read-only](./valkey/replica.md) și [interogarea consumului](./valkey/metering.md).
- [Activare și implementare a stocării de obiecte](./storage/provision.md): pool-uri de stocare, chei de acces, conectarea clienților și extindere online.
- [Activare și implementare a mediului de rulare pentru funcții](./fn/provision.md): publicare de funcții, apeluri prin declanșatori și legare în interiorul procesului.
- [Referință pentru fișierele de configurare](./deploy/config.md): descriere completă a fișierului `node.nt`, a fișierelor `.nt` pentru rolurile opționale și a variabilelor de mediu.
- [Rezoluție de nume de domeniu](./dns/provision.md): zone și înregistrări autorizate, generare dinamică a înregistrărilor de e-mail.
- [Automatizarea certificatelor](./cert/provision.md): emitere și reînnoire automată prin ACME, încărcare la cald și distribuire către mai multe endpoint-uri.
- [Serviciu de e-mail](./mail/provision.md): activare a domeniului de e-mail, DKIM, rutare și redirecționare, precum și conturi de trimitere a e-mailurilor.

## Construcție din sursă

Dacă doriți să reduceți dimensiunea binarului în funcție de rol sau să participați la dezvoltarea nucleului, puteți clona direct depozitul open-source `anydb` pentru a-l construi (instalați în prealabil toolchain-ul Rust și [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Descărcați versiunea fixată a workerd independent (necesar pentru rezolvarea dependențelor spațiului de lucru al aplicației)
./sync.js

# Construiți serverul (anydbd) și instrumentul de linie de comandă (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Construirea implicită include deja PostgreSQL, S3, stocarea de obiecte, stocarea distribuită cheie-valoare, consensul, sarcinile programate, rezoluția de nume de domeniu și funcționalități de e-mail, fără a fi necesară instalarea Bazel. Dacă doriți să includeți și mediul de rulare pentru funcții fără server (`workerd`), instalați Bazel și activați funcționalitatea `worker_workerd`.

Exemplu de construcție independentă pe combinații de roluri:

```sh
# Doar stocarea de bază (obiecte, chei-valori, consens și compactare)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Doar gateway-urile PostgreSQL și S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Dacă doriți să participați la dezvoltare și să rulați suita de teste, executați `./init.sh` pentru a instala scripturile de dezvoltare partajate, apoi rulați `./test.sh`; înainte de construire, puteți folosi și `./sync.js --dry-run` pentru a verifica în prealabil directorul spațiului de lucru. Pentru mai multe informații despre validarea spațiului de lucru, testarea pe module și construirea offline, consultați [Construire și testare într-un singur depozit](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repozitorii conexe și lecturi suplimentare

- [Imagini oficiale Docker Hub](https://hub.docker.com/r/anydb/anydb): imagini precompilate pe arhitecturi AMD64 și ARM64 pentru Linux.
- [Orchestrare a containerelor și mediu de dezvoltare cu un singur clic](https://github.com/anydb-run/docker): orchestrare pentru dezvoltare pe nod unic și cu dublă bază de date, mediu de referință PostgreSQL nativ și consolă web.
- [Suită de testare a compatibilității](https://atomgit.com/anydb/compat): verificare a compatibilității end-to-end pentru drivere reale și aplicații open-source.
- [Spațiu de lucru pentru evaluarea performanței](https://atomgit.com/anydb/bench): teste de referință cu sarcini hibride YCSB, TPC-H și stocare de obiecte.
