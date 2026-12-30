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

  Față de micro-baze de date infinite, create la cerere și lăsate în somn pe termen lung, nici hardware-ul, nici facturile nu se mai echilibrează.

- Complexitate operațională ridicată:

  Pe măsură ce costurile de dezvoltare scad în mod constant, „o propoziție, un site" devine norma.

  Configurarea mediilor și a cheilor pentru agenți devine un nou cost operațional.

  Baze de date, stocare de obiecte, domenii, certificate, e-mail și sarcini planificate, și pe mai departe…

  Mai multe servicii funcționează independent, iar costurile de mentenanță sunt mari.

- Scalabilitate limitată:

  Soluii precum [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) se construiesc pe SQLite și stocare de obiecte; deși au un start ușor, limita de capacitate pe bază de date este de doar 10 GB, iar scrierile sunt limitate la procesare serială pe un singur punct.

  De îndată ce o aplicație creată pe fugă înregistrează un avânt de trafic sau o explozie de date, va atinge rapid plafonul arhitectural de capacitate și randament.

O nouă eră impune o nouă arhitectură.

AnyDB a fost creat pentru acest scop, construit de la zero pe Rust.

## Arhitectura tehnică

AnyDB = stocare de obiecte + bază de date + runtime de funcții serverless + sarcini planificate + server de e-mail + solicitare automată de certificate + rezolvare de domenii + …

### Strat de stocare de obiecte

Stratul de stocare de obiecte este fundația de persistență a întregului sistem, adoptând o concepție pe noduri egale, capabil să stabilească consens fără servicii externe, stocând date prin cod de erasure și compresie transparentă ierarhică, cu suport pentru extindere caldă online fără întreruperea serviciului.

#### Compatibil cu protocolul S3

- Interfață standard, gata de utilizare:

  Compatibilitate nativă cu protocolul S3 la nivel extern, cu suport pentru autentificare prin semnătură, încărcare multipart, control al versiunilor, criptare pe server, politici de acces, configurare CORS și expirare automată pe ciclu de viață.

  Clienții S3 și uneltele existente din diverse limbi de programare se pot conecta direct, fără nicio modificare.

- Optimizare unificată pentru obiecte mici și mari:

  Obiectele mici sunt împachetate și agregate automat înainte de scriere, evitând ca un număr uriaș de fișiere mici să blofeze indicele; obiectele mari folosesc citire/scriere în flux, fără a încărca fișierul întreg în memorie.

  Metadatele stocurilor și ale obiectelor reuse stratul distribuit de chei-valori, în timp ce blocurile de date reale se scriu direct în stratul de stocare de obiecte.

#### Stocare prin cod de erasure

- Configurare flexibilă în funcție de dimensiunea clusterului:

  Codul de erasure taie o porțiune de date în `K` blocuri de date și calculează apoi `M` blocuri de verificare, pentru un total de `K+M` fragmente, stocate distribuit pe noduri sau discuri diferite.

  Indiferent dacă s-au corupt blocuri de date sau blocuri de verificare, atâta timp cât cel mult `M` fragmente sunt deteriorate simultan, oricare `K` fragmente rămase permit reconstituirea completă a datelor originale.

  De exemplu, `2+1` înseamnă 3 fragmente; orice fragment defect se recuperează din celelalte 2. `4+2` înseamnă 6 fragmente; chiar și 2 fragmente defecte simultan permit recuperarea completă.

  Pentru un singur nod, modul implicit este scriere directă (`1+0`), fără redundanță suplimentară.

  Cu cât clusterul are mai multe noduri, cu atât blocurile de verificare se distribuie pe mai multe blocuri de date, reducând costul pe unitate de stocare efectivă.

  Un mic cluster de 3 noduri poate configura `2+1`, necesitând doar 1,5 ori spațiul, economisind 50% din discuri față de triplă replică; cu 6 sau mai multe discuri, se poate configura `4+2`, tolerând simultan defecțiunea a două discuri cu același factor de 1,5; un cluster de 10 sau mai multe discuri poate configura `8+2` sau `16+4`, necesitând doar 1,25 ori spațiul, economisind peste 58% din discuri față de triplă replică.

- Ocolirea discurilor lente și citire concurentă:

  Sistemul urmărește în timp real starea de sănătate a fiecărui disc, ocolind automat discurile lente sau defecte.

  La citire, mai multe discuri sunt interogate concurent; de îndată ce se adună `K` fragmente, datele complete se reconstituie imediat, fără ca un disc lent singur să încetinească răspunsul general.

- Autovindecare în fundal și cedare automată:

  În fundal, sistemul efectuează verificări periodice și repară fragmentele de date corupte sau lipsă.

  Când se detectează o activitate intensă de citire/scriere, task-urile de autovindecare reduc automat viteza, fără a prelua banda de date a serviciilor active.

#### Compresie transparentă ierarhică

- Compresie ierarhică pe date calde/rece:

  La nivel inferioar se integrează `mzstd` (Zstandard) și LZ4, ambele implementate complet în Rust.

  Datele calde folosesc compresie extrem de rapidă pentru a menține latența scăzută; datele călduțe/rece folosesc `mzstd` cu rată de compresie ridicată și suportă dicționare partajate; pentru date obișnuite precum înregistrări de baze de date, JSON, jurnale și text, se mai poate economisi de obicei încă 50%–75% spațiu.

- Omitere automată a datelor necomprimabile:

  Identifică automat formate deja compresate precum JPEG, PNG, WebP, MP4, GZIP, precum și date criptate cu entropie mare; dacă compresia nu aduce beneficiu, datele se scriu pe disc în forma originală, fără a risipi CPU; când câștigul prin compresie este neglijabil, se stochează automat forma inițială.

- Reducere cumulată a costurilor:

  Combinând codul de erasure cu compresia transparentă, comparativ cu soluția tradițională de triplă replică neîmpresată, utilizarea de disc pentru text și date structurate comune poate fi redusă de obicei la un sfert până la o opta din dimensiunea inițială.

#### Extindere caldă online și retragere elegantă

- Actualizare online a pool-ului nou (de ex. de la `2+1` la `8+2`):

  Configurarea `K+M` a pool-urilor de stocare existente este blocată pe disc; extinderea nu necesită ștergerea discurilor vechi și recalcularea datelor.

  După extinderea clusterului de la scară mică, este suficient ca noile mașini să fie incluse într-un pool nou cu un raport mai larg, mai eficient spațial (de ex. `8+2`); sistemul verifică în prealabil că toți noii noduri sunt online, că numărul de discuri corespunde și că adresele nu intră în conflict, apoi activează atomic, fără întreruperea serviciului pe toată durata.

  Fiecare nod monitorizează în mod continuu, în fundal, schimbările de topologie ale clusterului; la adăugare, retragere sau schimbare de adresă a nodurilor, conexiunile se reîmprospătează din mers, fără a reporni serviciile.

- Direcționarea noilor date prin ponderi:

  Fiecare pool își poate ajusta ponderile de scriere independent. După activarea unui pool nou, creșterea ponderii sale face ca datele noi să curgă automat către pool-ul mai eficient spațial, în timp ce datele vechi rămân în pool-ul original, citite în mod normal.

- Golire cu viteză limitată și retragere sigură a pool-urilor vechi:

  Când este nevoie de retragerea unui pool `2+1` vechi sau de eliminarea unor mașini învechite, se setează ponderea pool-ului vechi la 0, intrând în starea de golire.

  În fundal, sistemul mută datele vechi către pool-ul nou cu viteză limitată, cu suport pentru reluare din punctul de întrerupere și verificare a conținutului; indexul se comută, apoi se șterg datele vechi; la detectarea scrierilor concurente, operațiunea se oprește automat, iar după golirea completă, pool-ul vechi poate fi retras în siguranță sau mașinile vechi pot fi reutilizate.

#### Protocol de consens și rutare coerentă

- Consens prin martori QuePaxa:

  Bazat pe [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) dezvoltat intern, gestionează membrii clusterului, alocarea fragmentelor și comutarea primar/secundar, fără a depinde de un cluster de metadate independent.

  În condiții normale, o singură rundă de comunicare rețea este suficientă pentru a confirma un commit; în caz de instabilitate de rețea sau defecțiune de nod, sistemul converge automat spre un stadiu coerent, prevenind split-brain.

- Rutare coerentă MementoHash:

  Bazat pe [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), fragmentele sunt mapate uniform pe noduri, fără a necesita menținerea unui inel greoi de noduri virtuale.

  La adăugarea sau retragerea unui nod, se mută doar o mică porțiune dintre fragmentele afectate, evitând o migrare masivă a întregului set de date la extindere.

#### Director local și scriere directă pe disc crud în Linux

Pentru dezvoltare și deploy-uri ușoare, se citește și se scrie direct pe un director local, gata de utilizat imediat.

Clusterele de producție Linux pot prelua direct discurile brute, ocolind sistemul de fișiere pentru a reduce overhead-ul suplimentar.

### Stratul de baze de date relaționale

Deasupra stratului de stocare obiect, se construiește o bază de date relațională distribuită, compatibilă nativ cu PostgreSQL, care combină caracterul ușor al unei instanțe unice cu capacitatea de scalare orizontală.

#### Compatibilitate cu PostgreSQL

- Compatibilitate nativă cu protocoalele și ecosistemul:

  Compatibil direct cu protocolul pe sârmă PostgreSQL, permite conectarea fără probleme prin `psql` și cu driverele existente pentru diverse limbaje, fără a modifica codul de business.

  Suportă tranzacții complete, optimizarea interogărilor, modificarea online a tabelelor și replicarea logică; pe lângă rularea ca bază de date principală independentă, se poate abona și la fluxurile de replicare logică PostgreSQL existente pentru backup, distribuția sarcinilor de citire sau migrare lină.

- Plugin-uri integrate, gata de utilizare:

  Am rescris în Rust următoarele plugin-uri PostgreSQL frecvent utilizate și le-am integrat direct în motor, fără a necesita instalarea de biblioteci dinamice externe; se activează simplu prin `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): Stocare de vectori și căutare de similaritate, utilizată pentru memoria agenților inteligenți și căutarea semantică.
  - [pg_cron](https://github.com/citusdata/pg_cron): Sarcini programate integrate în baza de date, care execută SQL periodic folosind sintaxa standard Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Potrivire fuzzy a textului și căutare de similaritate bazată pe trigrame.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Funcții comune de criptare și decriptare, precum hashing, criptare și rezumate criptografice.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Generare de UUID-uri unice la nivel global în diverse formate standard.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Tip de șir de caractere care ignoră diferențele de majuscule/minuscule, utilizat frecvent pentru adrese de e-mail și nume de utilizator.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Eliminarea semnelor diacritice din caractere multilingve pentru a facilita căutarea unificată.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Calcularea distanței de editare și a gradului de asemănare fonetică între șiruri.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Stocarea unor seturi ușoare de perechi cheie-valoare într-o singură coloană.

  În plus, motorul suportă nativ căutarea full-text în chineză și în alte limbi și oferă un strat de compatibilitate pentru extensii C native, permițând încărcarea opțională a plugin-urilor PostgreSQL externe.

#### Motor cheie-valoare construit pe stocarea obiect

- Motor distribuit orientat pe stocarea obiect (vezi [SlateDB](https://github.com/slatedb/slatedb)):

  Bazele de date tradiționale scriu tabelele și indicii direct într-un set de fișiere locale, fiind limitate de capacitatea unei singure mașini și de numărul de descriptori de fișiere.

  AnyDB, inspirat de conceptul [SlateDB](https://github.com/slatedb/slatedb), construiește direct un motor LSM distribuit deasupra stratului de stocare obiect: scrierile ajung mai întâi într-un jurnal de pre-scriere, iar după ce datele sunt scrise pe disc, se formează fișiere de date imuabile, ordonate, împreună cu un catalog de versiuni, toate fiind stocate în stratul de stocare obiect.

  Comparativ cu bazele de date distribuite tradiționale cu trei replici (unde datele sunt stocate în trei copii, fiecare fiind fuzionată în mod redundant), stocarea directă în stratul obiect moștenește nativ avantajele codului de eliminare a erorilor și ale compresiei transparente, reducând utilizarea discului cu peste jumătate și eliminând risipa suplimentară de resurse de scriere și calcul generată de fuzionarea redundantă a replicilor.

  Fuzionarea fișierelor de date și colectarea gunoiului în fundal se execută o singură dată și pot fi delegate unui proces independent `anydb-compactd`, rulat pe mașini ieftine, pentru a se finaliza asincron, fără a prelua CPU-ul și lățimea de bandă a discului de la interogările online.

- Integrarea stocării obiect cu motorul bazei de date elimină overhead-ul apelurilor la distanță:

  Soluțiile obișnuite de pe piață, care combină o bază de date cu o stocare obiect în cloud, necesită pentru fiecare scriere a jurnalului pe disc sau recuperare a datelor reci un apel HTTPS către un serviciu S3 extern. Acest proces implică rezoluția DNS, negocierea criptării, autentificarea prin semnătură și redirecționarea prin gateway, generând de obicei un timp de 10 până la 50 de milisecunde per cerere, cu valori extreme ce pot ajunge la 50–150 de milisecunde sau mai mult; scrierile de înaltă frecvență duc, de asemenea, la costuri considerabile pentru apelurile de interfață.

  AnyDB integrează stocarea obiect și motorul bazei de date într-un singur sistem, ocolind complet legătura cu gateway-ul S3 extern:

  Pe o singură mașină sau într-un nod cu resurse de calcul și stocare hibride, motorul bazei de date apelează direct stratul de stocare obiect în același proces, fără overhead de serializare rețea, folosind direct operațiuni de citire/scriere NVMe locale, cu un timp de dus-întors de 0,1–0,5 milisecunde.

  Într-un cluster cu mai multe noduri, chiar și la citiri și scrieri între mașini, nodurile comunică direct printr-o conexiune binară QUIC ușoară și persistentă (în rețeaua internă se utilizează implicit transmisie necriptată, cu verificare CRC32C; pentru rețelele publice se activează opțional criptare și autentificare TLS bidirecțională), iar timpul de dus-întors în rețeaua locală este de obicei între 0,5 și 2 milisecunde.

  Estimările combinate arată că, în comparație cu arhitecturile care utilizează o stocare obiect în cloud externă, AnyDB poate reduce de obicei latența pe cele două căi principale — sincronizarea jurnalului de tranzacții pe disc și recuperarea datelor reci pentru interogări — de 10 până la 50 de ori (de la zeci de milisecunde la sub o milisecundă sau 1–2 milisecunde), eliminând în același timp complet costurile bazate pe numărul de cereri către stocarea obiect externă.

  În teste reale de benchmark YCSB pe un sistem cu 8 nuclee, latența mediană a interogărilor punctuale SQL end-to-end a fost de aproximativ 0,13 milisecunde, iar latența mediană sub un mix de citiri și scrieri a fost de aproximativ 0,86 milisecunde, performanța generală apropiindu-se de cea a unei baze de date locale.

#### Cache hibrid pe două niveluri și citire la cerere a datelor reci

- Cache hibrid pe două niveluri, format din memorie și disc local (vezi [foyer](https://github.com/foyer-rs/foyer)):

  Pentru a combina costul redus și capacitatea nelimitată ale stocării obiect cu latența scăzută specifică bazelor de date locale, motorul implementează, inspirat de [foyer](https://github.com/foyer-rs/foyer), un cache hibrid pe două niveluri, fără blocuri de sincronizare, per nucleu.

  Primul nivel este un cache `S3-FIFO` în memorie, iar al doilea este un cache pe un disc NVMe local; un filtru de frecvență asigură că pe disc ajung doar blocurile de date populare, accesate în mod repetat, prevenind astfel epuizarea cache-ului cald din cauza scanărilor ocazionale ale unor tabele mari.

  Cererile concurente de recuperare a aceluiași bloc de date sunt, de asemenea, fuzionate și deduplicate automat, pentru a preveni prăbușirea cache-ului cauzată de invalidarea simultană a datelor populare.

- Citire la cerere, cu granularitate fină, a datelor reci:

  Când o interogare rece nu găsește datele în cache, nu este necesar să se descarce întregul fișier de date.

  Interogările punctuale descarcă doar intervalul precis corespunzător blocului de date implicit de 16 KB (valoare ajustabilă între 4 KB și 64 KB); la prima citire a unei porțiuni din coada unui fișier rece, indexul și filtrele sunt recuperate împreună, într-o singură operațiune de 64 KB.

  Scanarea pe interval combină automat blocurile adiacente în citiri continue de maxim 1 MB, echilibrând latența de pornire la rece cu debitul secvențial.

#### Calcul fără stare și garanții de persistență

- Stratul de calcul este fără stare, permițând scalarea oricând în sus sau în jos, fără impact în caz de defecțiune:

  Gateway-ul SQL responsabil de conectare și execuția interogărilor este complet fără stare, nu stochează local nicio dată persistentă și permite adăugarea sau eliminarea nodurilor oricând, în funcție de trafic.

  Nodurile de calcul cheie-valoare care gestionează citirile și scrierile pe fragmente nu se bazează nici ele pe discuri locale pentru stocarea datelor de referință: bufferul de scriere în memorie și cele două niveluri de cache sunt doar straturi de accelerare care pot fi eliminate oricând; nodurile gestionează fragmentele exclusiv prin drepturi exclusive cu leasing.

  În cazul unei întreruperi neașteptate a alimentării, al opririi forțate sau al deconectării directe a oricărui nod de calcul, nu este necesară nicio intervenție manuală de salvare sau copiere a discului local.

  După expirarea leasingului nodului vechi (implicit 15 secunde, configurabil la cerere) sau după preluarea activă a responsabilităților înainte de oprire, celelalte noduri din cluster preiau automat fragmentul: mai întâi, incrementează atomic numărul de epocă la nivelul stocării de obiecte, stabilind o barieră care respinge direct eventualele scrieri întârziate rămase de la nodul vechi, prevenind astfel divizarea clusterului; apoi, citesc cea mai recentă listă din stocarea de obiecte și reexecută jurnalele nescriise pe disc, restabilind rapid serviciul.

- Garanții de persistență (zero pierderi pentru tranzacțiile confirmate):

  Toate confirmările de tranzacții din baza de date relațională — fie că vizează un singur fragment, fie mai multe — urmează obligatoriu calea de confirmare sincronă în grup: jurnalele de pre-scriere ale mai multor tranzacții concurente sunt consolidate în loturi, iar confirmarea succesului este trimisă clientului abia după ce scrierea persistentă în stocarea de obiecte este finalizată și confirmată.

  Într-un cluster multi-nod, jurnalele sunt stocate redundant pe mai multe mașini la nivel de bază; atâta timp cât clientul primește confirmarea `COMMIT`, datele confirmate nu se pierd niciodată, chiar dacă nodul de calcul se defectează în milisecunda următoare (zero pierderi de date), iar tranzacțiile neconfirmate sunt anulate automat la recuperarea după defecțiune.

  Motorul de bază cheie-valoare păstrează, de asemenea, o modalitate opțională de stocare asincronă în loturi, destinată scenariilor de tip cache care pot tolera pierderi de date pe ferestre foarte scurte și urmăresc debit maxim; tranzacțiile SQL standard garantează implicit, în mod strict, stocarea sincronă.

#### Implementarea tranzacțiilor distribuite

- Fără sincronizare centralizată a timpului și snapshot-uri multi-versiune:

  AnyDB nu depinde de un server centralizat de sincronizare a timpului, evitând astfel blocajul cauzat de un singur punct central și timpul suplimentar necesar pentru obținerea marcajelor temporale între noduri.

  Fiecare nod folosește un ceas logic hibrid (HLC) pentru a genera marcaje temporale globale, monotonic crescătoare; toate datele sunt stocate în mai multe versiuni, pe baza cheii și a marcajului temporal, iar cererile de citire accesează direct snapshot-ul corespunzător, fără a bloca reciproc operațiunile de citire și scriere.

- Buffer local de scriere și puncte de salvare ușoare:

  Modificările efectuate în timpul execuției unei tranzacții sunt stocate temporar într-un strat de acoperire local, fără a afecta stocarea de bază înainte de confirmare.

  `SAVEPOINT`-urile imbricate și anularea parțială revocă doar cheile modificate de subtranzacția respectivă; costul este proporțional cu volumul modificărilor subtranzacției, ceea ce o face potrivită pentru logici de business complexe și gestionarea excepțiilor.

- Cale rapidă, fără coordonare, pentru fragment unic:

  Majoritatea tranzacțiilor care vizează o singură bază de date sau un singur fragment nu necesită inițierea protocolului complex de confirmare în două faze.

  La confirmare, dacă toate modificările se află în același fragment, motorul verifică secvențial conflictele de scriere și condițiile prealabile în interiorul fragmentului; o singură scriere sincronă în grup în jurnal este suficientă pentru a le face efective în mod atomic, fără înregistrări suplimentare ale stării tranzacției și fără costuri de coordonare între noduri.

- Confirmare în două faze la cerere, pentru fragmente multiple:

  Când o tranzacție modifică simultan mai multe fragmente, se trece automat la o confirmare în două faze, folosind cheia primară ca unic punct de confirmare atomică:

  Prima fază (pregătire): se scriu concurent pe toate fragmentele participante blocări de intenție persistente (înregistrând poziția cheii primare și timpul de expirare) și înregistrări provizorii, sincronizate pe disc; dacă oricare fragment detectează un conflict, tranzacția este întreruptă imediat, iar blocările de intenție sunt curățate.

  A doua fază (confirmare atomică pe cheia primară): se scrie starea confirmată și marcajul temporal al confirmării pe fragmentul care deține cheia primară, sincronizate pe disc. Odată ce acest pas reușește, întreaga tranzacție distribuită devine efectivă în mod atomic; chiar dacă nodul de coordonare se defectează în acest moment, cererile ulterioare care întâlnesc blocări de intenție reziduale vor interoga automat starea cheii primare pentru a finaliza confirmarea sau a curăța blocările expirate.

  A treia fază (efectivare pe fragmentele secundare): blocările de intenție de pe celelalte fragmente participante sunt convertite concurent în versiuni oficiale de date, iar înregistrările de blocare sunt curățate.

- Niveluri complete de izolare și blocări pesimiste la nivel de rând:

  Suportă nativ standardele PostgreSQL `READ COMMITTED` (implicit, fiecare instrucțiune citește cel mai recent snapshot confirmat), `REPEATABLE READ` (izolare la nivel de tranzacție prin snapshot) și `SERIALIZABLE` distribuit (verificarea setului de citiri și a epocii predicatelor la confirmare, pentru a preveni devierile de scriere).

  Suportă, de asemenea, blocările pesimiste la nivel de rând prin `SELECT ... FOR UPDATE` și `FOR SHARE`; actualizările pe rânduri populare, cu concurență ridicată, sunt puse direct la coadă pentru blocare, evitând reîncercările inutile în modelul optimist.

#### Baze de date și tabele nelimitate

În PostgreSQL nativ, crearea unei noi baze de date sau a unui nou tabel implică crearea unui director nou în sistemul de fișiere, a mai multor fișiere fizice și copierea directoarelor de sistem, ocupând câțiva MB de spațiu pe disc, precum și o cantitate considerabilă de memorie rezidentă și descriptori de fișiere; crearea a zeci de mii de astfel de obiecte poate suprasolicita nodul.

În AnyDB, fiecare organizație, bază de date și tabel reprezintă doar un prefix ușor numerotat într-un spațiu de chei unificat și ordonat; toate datele rândurilor, indicii și directoarele de sistem sunt stocate folosind o codificare unificată cheie-valoare.

Crearea de baze de date și tabele nu generează fișiere fizice, nu alocă procese independente sau seturi fixe de memorie: crearea unei organizații sau a unei baze de date goale adaugă doar aproximativ 1 KB de metadate pe disc; crearea unui tabel gol adaugă doar câteva sute de octeți de metadate privind structura tabelului.

Metadatele și blocurile de date sunt încărcate la cerere în timpul rulării și eliminate automat când nu mai sunt utilizate. Chiar dacă în cluster există milioane de baze de date și tabele create de agenți inteligenți și rămase inactive pentru perioade lungi, consumul de memorie este aproape zero în absența cererilor; la apariția unei cereri, răspunsul este instantaneu, iar în caz de creștere bruscă a traficului, același mecanism de fragmentare de bază asigură scalarea orizontală automată.

#### Planuri pe termen lung

Ulterior, se va extinde suportul pentru protocoalele Valkey, MariaDB și Oracle pe aceeași infrastructură de bază.

Aceasta nu înseamnă simpla integrare a mai multor baze de date într-un singur proces, ci rezultă dintr-un design decuplat la nivel de bază:

- Decuplarea între protocol și execuția stocării:

  Stocarea de obiecte, tranzacțiile distribuite pe cheie-valoare, indicii, căutarea text integral, precum și planificatorul și executorul generic de interogări SQL sunt toate decuplate de protocolul specific al fiecărei baze de date.

  Pentru a adăuga un nou protocol de bază de date, este suficient să se implementeze adaptarea corespunzătoare pentru protocolul de rețea și dialectul sintactic, reutilizând direct nucleul de stocare și execuție deja validat.

- Izolare unificată multi-tenant și a spațiului de chei:

  Ascultarea rețelei, izolarea organizațiilor, verificarea permisiunilor și monitorizarea în timp real a utilizării au fost abstractizate încă de la început în funcție de tipul motorului; diferitele protocoale stochează datele sub prefixe distincte ale spațiului de chei, fără a se interfera reciproc.

  Pe viitor, chiar și atunci când vor fi activate mai multe protocoale de baze de date, va fi necesară menținerea unui singur cluster de stocare și a unui singur sistem de operare și întreținere, fără a fi nevoie de implementări și backup-uri separate pentru fiecare bază de date.

### Strat de rulare pentru funcții fără server

Integrează motorul open-source de la Cloudflare [workerd](https://github.com/cloudflare/workerd) ca strat de rulare pentru funcții fără server, permițând agenților inteligenți și dezvoltatorilor să implementeze logica de business direct lângă date.

- Conexiune directă în același proces la baza de date, stocarea de obiecte și e-mail:

  Funcțiile rulează în cadrul aceluiași ecosistem AnyDB și, prin legături integrate, pot accesa direct baza de date a organizației (doar citire sau citire-scriere), containerele de stocare de obiecte și capacitatea de trimitere a e-mailurilor.

  Codul de business nu mai trebuie să asambleze șiruri de conexiune externe și o multitudine de chei API de la terți, eliminând, de asemenea, latența suplimentară cauzată de trecerea prin gateway-uri externe.

  Oferă, de asemenea, gestionarea cheilor de criptare, cereri `fetch` standard și controlul politicilor de rețea pentru ieșire.

- Publicare atomică și declanșare de evenimente prin tranzacții:

  Pachetele de cod sunt publicate și comutate atomic prin intermediul unei liste de versiuni; la implementare, configurațiile asociate ale sarcinilor programate sunt sincronizate automat.

  Include un mecanism integrat de declanșare a evenimentelor bazat pe coada de expediere a tranzacțiilor din baza de date: la scrierea datelor, evenimentul de declanșare este înregistrat în aceeași tranzacție, asigurând o consistență strictă între confirmarea datelor și executarea funcției; în caz de eșec la livrare, reîncercările se fac automat, cu backoff exponențial.

- Izolare multi-tenant și protecție a resurselor:

  Rulează într-un sandbox V8 izolat, controlează numărul de instanțe concurrente pe nucleu și impune limite de memorie pe instanță (implicit 64 MB) și de timp de execuție (implicit 30 s), prevenind ca scripturile anormale să compromită nodul.

### Stratul de taskuri programate

Un strat unificat de orchestrare, așezat pe un fundament de stocare cheche-valoare distribuit; un singur motor acoperă simultan taskurile periodice ale bazei de date și declanșarea programată a funcțiilor serverless, fără a mai fi necesar deploy-ul unui sistem de orchestrare extern.

- Compatibilitate cu `pg_cron` și orchestrare trans-serviciu:

  Compatibilitate nativă cu `pg_cron` 1.6 în interiorul bazei de date; se gestionează taskurile periodice și cele de unicat prin SQL standard, cu istoric de execuție interogabil.

  Același motor de orchestrare poate declanșa programat funcții serverless sau fluxuri de evenimente, ideal pentru curățarea periodică a datelor, generarea programată a raportelor agregate și declanșarea programată a agenților.

- Prevenirea distribuită a rulărilor duplicate și autorecuperare la defecțiuni:

  Starea de orchestrare este persistată în shard-urile de stocare cheche-valoare distribuită, combinând bare de epocă de shard și lease-uri de task (implicit 30 s) pentru preluarea execuției.

  Fiecare task matur este preluat la un moment dat de exact un nod primar legitim; dacă nodul de execuție pică în timpul rulării, după expirarea lease-ului alt nod preia automat, garantând că nu se pierd execuții și nu se produc duplicări.

- Declanșare pe evenimente și control al concurenței:

  Bucloala de orchestrare adormă și se trezește precis conform cel mai devreme termen de maturare, răspunzând imediat la scrierea taskurilor noi sau la comutarea de shard-uri, evitând consumul de CPU prin polling frecvent gol; simultan, se limitează numărul maxim de concurențe pe nod, prevenind cuflectarea serviciilor aval prin declanșări concentrate.

### E-mail, certificate și rezolvare de nume de domeniu

Pentru scenariul de a lansa un site complet cu o singură comandă, activarea la necesitate completează infrastructura de rețea și comunicare frecvent utilizată la backend-ul unui site, partajând același sistem de stocare și de permisiuni multi-tenant:

- Serviciu de e-mail: activare la necesitate a capacităților de primire (inbound) și transmitere (outbound) a corespondenței, cu suport pentru procesarea e-mailurilor prin funcții serverless.
- Obținere automată de certificate: validare, stocare și distribuție centralizată a certificatelor TLS pe domenii, simplificând operațiunile HTTPS pe multi-domenii.
- Rezolvare autoritară de nume de domeniu: serviciu integrat de DNS autoritar UDP/TCP, care împreună cu baza de date și stocarea de obiecte permite hosting complet de site dintr-un singur loc.

### Stratul de guvernanță multi-tenant

Un mecanism de multi-tenancy unificat traversează toate protocoalele, permițând unui număr masiv de organizații să partajeze în siguranță același cluster.

- Izolare ușoară:

  Izolarea spațiilor de date și a permisiunilor pe organizație și pe bază de date; organizațiile inactive practic nu consumă fire de execuție permanente sau memorie rezidentă.

- Time-out-uri și cote:

  Limite de time-out pe patru niveluri – organizație, bază de date, rol și sesiune – cu cote de resurse unificate pentru PostgreSQL și S3.

- Măsurare în timp real:

  Statistici continue pe organizație privind utilizarea de calcul, citire/scriere și stocare, facilitând conectarea directă la facturare și alocarea costurilor.

### Cum se integrează straturile

Stratificarea nu implică mai multe seturi de microservicii care forwardă reciproc. AnyDB integrează toate capacitățile într-un întreg prin două mecanisme.

- Apel direct în același proces și comutare transparentă între noduri:

  La deploy pe un singur nod, straturile se invocă direct în același proces, fără overhead de serializare pe rețea.

  La distribuția pe mai multe mașini, același set de interfețe comută automat la apeluri de rețea QUIC între noduri (la nivel de LAN, implicit fără criptare + verificare CRC32C pentru reducerea overhead-ului; pe WAN, se activează autenticare mutuală cu TLS criptat), logica de nivel superior rămânând neschimbată.

- Decupare pe măsură și orchestrare de roluri bazată pe directoare:

  Serverul permite decuparea modulelor la nivel de compilare; la rulare, este suficient să plasați fișierul `.nt` corespunzător în directorul de configurare pentru a determina rolul nodului local.

  Aceași imagine poate porni ca nod unic omnidirecțional sau poate fi fragmentată în nod de stocare pur, nod de martor al consensului, nod de compactare în fundal sau poartă de protocoale fără stare.

## Avantaje arhitecturale

### Densitate mare de baze de date compacte, cu cost de așteptare extrem de redus

- Consum minim pe un singur nucleu:

  La nivel de fundal, este construit pe runtime-ul propriu [hio](https://atomgit.com/anydb/hio) cu un singur fir per nucleu; memoria rezidentă pe un nucleu este sub 64 KB, cu scheduling fără lock-uri în interiorul nucleului.

  În comparații pe 11 mașini reale cross-platform, pe 103 scenarii de benchmark, viteza medie este de ×1,4 față de runtime-urile asincrone Rust mainstream.

- Mii de conexiuni inactive consumă aproape zero memorie:

  Măsurat pe Linux, 20.000 de conexiuni TCP inactive ocupă doar 311,2 KiB de memorie heap, adică 15 de octeți pe conexiune (vezi [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Sesiile inactive pe termen lung sunt automat deshidratate în stare de suspendare, iar memoria fizică eliberată este returnată sistemului de operare.

- Baze de date compacte inactive, fără procese rezidente:

  Organizațiile și bazele de date sunt izolate ușor într-un spațiu cheche unificat, fără alocare de procese separate sau piscine de memorie fixe pentru bazele inactive; un singur nod poate susține un număr masiv de baze în stare de suspendare.

### Reducerea substanțială a costurilor de stocare

- Codificare erasure codată cu compresie transparentă suprapusă:

  Codificarea erasure codată economisește mai întâi 50–58 % din spațiul de disc față de replicarea tradițională în trei copii; suprapunând compresia transparentă pe mai multe niveluri cu `mzstd` și LZ4, ocuparea reală a discului pentru datele structurate și de text poate fi redusă la un sfert până la o optime din dimensiunea unei replicări necomprimate în trei copii.

- Eliminarea facturării pentru stocare de obiecte externă:

  Datele se scriu direct pe discurile proprii, eliminând taxele pe cereri și taxele de trafic outbound asociate stocării cloud de obiecte cumpărate de la terți.

### Depășirea limitelor unei baze de date individuale, cu scalare orizontală lină

- Pornire extrem de ușoară, fără migrare la creșterea bruscă a traficului:

  Deosebit de soluțiile în care o bază de date este limitată la 10 GB și la scriere pe un singur punct, AnyDB se bazează nativ pe stocare distribuită pe shard-uri.

  Bazele de date compacte create la cerință se extind automat pe shard-uri și noduri când traficul crește brusc, fără nevoie de oprire pentru fragmentare sau migrare între motoare.

- Decuparea compactării în fundal de interogările online:

  Combinarea și reciclarea datelor, operații intensive pe disc, pot fi mutate pe mașini separate de cost redus, asigurând latența stabilă a interogărilor la concurență ridicată.

### Un singur fundal acoperă întregul stack, reducând costurile operaționale

- Renunțarea la asamblarea mai multor servicii externe:

  O singură imagine găzduiește pe aceeași platformă baza de date (cu căutare vectorială și pe text integral), stocarea S3 de obiecte, precum și, la necesitate, rezolvarea de nume de domeniu, obținerea automată a certificatelor, serviciul de e-mail, taskurile programate și runtime-ul de funcții serverless.

  Nu mai este necesar să configurați chei între o serie de servicii cloud externe; autorizarea, limitările și revocarea se efectuează uniform pe o singură organizație, cu un singur click.

- Protecție nativă și măsurare pe volum:

  Controlul pe patru niveluri de time-out, cotele de resurse și măsurarea în timp real a consumului acoperă toate protocoalele, permițând atât blocarea taskurilor ieșite de sub control, cât și facturarea directă pe baza consumului real.

## Tutorial de dezvoltare pe un singur nod

Imaginea oficială este publicată pe [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), disponibilă pe arhitecturi dual Linux AMD64 și ARM64, construită pe baza `distroless` ne-privilegiat.

Imaginea include serverul `anydbd`, clientul `anydb` și configurația implicită pentru un singur nod; pornirea activează automat stocarea de obiecte, PostgreSQL, gateway-ul S3 și interfața de administrare și monitorizare.

### Pornire cu o singură comandă

Trageți imaginea și porniți instanța de nod unic cu volum persistent, înlocuind parola cu propria dvs. parolă:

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

Porturile locale implicit expuse sunt:

- `127.0.0.1:5432`: intrare protocol PostgreSQL, cu numele de utilizator și numele bazei de date implicit `anydb`.
- `127.0.0.1:9000`: intrare stocare S3 de obiecte, cu validarea semnării SigV4 activată implicit.
- `127.0.0.1:9187`: intrare de administrare operațională, oferind probe de viabilitate `/livez`, probe de readiness `/healthz` și metrici de monitorizare `/metrics`.

Dacă doriți să atașați datele direct pe un director al mașinii gazdă, se recomandă transmiterea `--user` corespunzător utilizatorului curent, pentru a evita lipsa de permisiuni de scriere în contener ne-privilegiat (UID implicit `65532`):

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Verificarea stării de sănătate a nodului

Confirmați gata de folosință a nodului și verificați ieșirea metricilor:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

De asemenea, puteți rula direct comanda de diagnostic integrată în imagine pentru a verifica stack-ul de protocol PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Conectare la baza de date și verificare a persistenței

Imaginea include clientul `anydb`, astfel încât chiar dacă gazda nu are instalat `psql`, puteți crea tabele și executa interogări direct:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Dacă pe mașina locală este instalat `psql` sau un driver PostgreSQL pentru orice limbă, conectați-vă direct prin metoda standard:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Repornaiți containerul și confirmați că datele au fost persistate în stocarea de segmente de obiecte de nivel inferior:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Management multi-organizație și gateway S3

Creați o organizație cu clientul integrat și afișați lista organizațiilor:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Testați portul gateway-ului S3 de pe același nod. Accesul anonim la ruta rădăcină va returna `403 AccessDenied` conform specificației S3, indicând că lanțul de autentificare este activ:

```sh
curl -i http://127.0.0.1:9000/
```

După emiterea cheilor de acces pentru organizație, puteți dirija orice SDK compatibil S3 sau instrument de linie de comandă către `http://127.0.0.1:9000`, pentru a citi și scrie obiecte în aceeași instanță.

### Orchestrare a mediului de dezvoltare locală cu Compose

Pentru dezvoltare locală pe termen lung, se recomandă utilizarea `compose.yaml` pentru a gestiona parolele, volumurile de date și verificările de sănătate:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Pornește containerul și așteaptă ca verificarea de sănătate să treacă:

```sh
docker compose up -d --wait
docker compose ps
```

Dacă doriți o orchestrare cu un singur clic, cu consolă web fără parolă (pgAdmin 4, DbGate etc.) sau un mediu de referință PostgreSQL nativ, puteți utiliza direct [depozitul de implementare container](https://github.com/anydb-run/docker) (oglindă internă: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Tutorial de implementare a clusterului

De la o singură mașină la cluster, nu este necesară înlocuirea imaginii sau introducerea unui componentă de coordonare externă.

Este suficient să pregătiți un director de configurare [NestedText](https://nestedtext.org/) pentru fiecare gazdă și să-l montați în `/etc/anydb`, pentru a porni un cluster HA cu trei noduri sau a separa ulterior arhitectura de stocare și calcul.

### Planificare porturi și rețea

Pe lângă porturile externe (`5432`, `9000`, `9187`), comunicarea QUIC între noduri ocupă trei porturi UDP consecutive începând de la `peer_listen` (implicit `9200` până la `9202`).

Înainte de implementare, deschideți acest grup de porturi UDP în firewall-ul din rețeaua internă a clusterului.

### Scenariul 1: Cluster HA simetric cu trei noduri

Presupunem că cele trei gazde din rețeaua internă sunt `10.0.0.1` (nod 1), `10.0.0.2` (nod 2) și `10.0.0.3` (nod 3), formând împreună un consens de martori cu trei replici și un rezervor de obiecte cu cod de erasure `2+1`, tolerând prăbușirea unui nod fără pierderea datelor și fără întreruperea serviciului.

Creați directorul de configurare `./conf` pe nodul 1 și scrieți următoarele patru fișiere:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Pe nodurile 2 și 3, folosiți același director, modificând doar `node_id` și `peer_listen` din `node.nt` în `2` / `10.0.0.2:9200` și respectiv `3` / `10.0.0.3:9200`.

Fiecare dintre cele trei gazde montă directoarele locale de configurare și de date, pornind containerul în modul de rețea a gazdei:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

După pornirea tuturor celor trei noduri, verificați starea de gata de folosință a nodurilor și membrii consensului de martori:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

La acest punct, scrierea de date pe portul `5432` sau `9000` al oricărui nod va fi persistată automat între noduri prin rutarea pe fragmente și stratul de obiecte; pe partea de afaceri, este suficient să conectați un echilibrant de încărcare L4 în partea frontală pentru a oferi un punct de intrare unificat.

### Scenariul 2: Cluster de stocare și calcul separate pe roluri

Pe măsură ce traficul de afaceri continuă să crească, puteți desparte stocarea cu stare de punctul de intrare de calcul fără stare și le implementați separat, cu scalare independentă pe fiecare nivel.

- Gateway de protocol fără stare independent (de exemplu, nodul 4 `10.0.0.4`):

  În `node.nt`, dezactivați stocarea locală și consensul, păstrând doar lista de rutare către clusterul backend, și în directorul de configurare plasați doar `pg.nt` sau `s3.nt`.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Nod de compactare asincron independent:

  Configurați `compact.nt` pe o mașină cu cost redus și rulați `anydbd --roles compact` sau daemon-ul independent `anydb-compactd`.

  Mută fuziunea LSM și colectarea de gunoi de pe nodurile de interogare online.

- Întărire TLS bidirecțional între sălile de servere:

  Când nodurile comunică pe rețeaua publică, trebuie configurați în secțiunea `tls` din `node.nt` valorile complete ale `peer_ca_cert`, `peer_cert` și `peer_key`, pentru a activa autentificarea și criptarea QUIC bidirecționale între noduri.

- Scriere directă pe NVMe crud Linux:

  Nodurile de stocare de producție pot declara calea dispozitivului de bloc crud în `nvme_li` din `obj.nt`.

  La prima inițializare a unui disc crud gol, trebuie să confirmați explicit identitatea dispozitivului prin `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>`, pentru a evita scrierea accidentală pe discul de sistem.

### Referință rapidă a opțiunilor de configurare

Descrierea câmpurilor frecvente din `node.nt`:

- `node_id`: numărul unic de nod în cluster.
- `worker_core_cnt`: numărul de nuclee de lucru; sistemul leagă o buclă de evenimente independentă pentru fiecare nucleu de lucru și rezervă suplimentar nuclee de infrastructură pentru colectarea în fundal și fluxul de modificări.
- `pin_cpu_li`: listă opțională de nuclee CPU pentru legare (de exemplu, `1,2,3,4`), folosită pentru izolarea inter-nuclee în mediul de producție.
- `keyspace_prefix`: prefixul logic de spațiu de chei partajat de toate motoarele.
- `data_dir`: calea pe disc pentru segmentele de obiecte locale și metadatele de director.
- `admin_listen`: adresa de ascultare pentru verificările de sănătate, metricile de monitorizare și interfața de administrare.
- `peer_listen`: adresa de ascultare a canalului QUIC intern între noduri.
- `consensus`: identificatorul de cluster `cluster_id`, membrii consensului `consensus_peer_li`, adresele de semănte `seed_li`, lista de martori `witness_li` și numărul inițial de fragmente `shard_count`.
- `tls`: configurarea securității transmisiei între client și nod, incluzând `mode` (`disabled`, `allow`, `require`), `cert`, `key` și, pentru autentificarea bidirecțională între noduri, `peer_ca_cert`, `peer_cert`, `peer_key`.
- Fișiere de rol opționale: în același director, puteți adăuga sau elimina după necesitate `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` și `mail.nt`.

## Construcție din sursă

Dacă doriți să reduceți dimensiunea binarului pe rol sau să participați la dezvoltarea nucleului, puteți inițializa și compila în directorul rădăcină al depozitului principal:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Exemplu de construcție independentă pe combinații de roluri:

```sh
# Doar stocarea de bază (obiecte, chei-valori, consens și compactare)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Doar gateway-urile PostgreSQL și S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Validarea spațiului de lucru monorepo, rularea testelor pe module și instrucțiunile de compilare offline, a se vedea [Compilare și testare monorepo](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repozitorii conexe și lecturi suplimentare

- [Imagini oficiale Docker Hub](https://hub.docker.com/r/anydb/anydb): imagini precompilate pe arhitecturi AMD64 și ARM64 pentru Linux.
- [Orchestrare a containerelor și mediu de dezvoltare cu un singur clic](https://github.com/anydb-run/docker): orchestrare pentru dezvoltare pe nod unic și cu dublă bază de date, mediu de referință PostgreSQL nativ și consolă web.
- [Suită de testare a compatibilității](https://atomgit.com/anydb/compat): verificare a compatibilității end-to-end pentru drivere reale și aplicații open-source.
- [Spațiu de lucru pentru evaluarea performanței](https://atomgit.com/anydb/bench): teste de referință cu sarcini hibride YCSB, TPC-H și stocare de obiecte.
