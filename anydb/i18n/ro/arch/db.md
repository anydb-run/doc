# Stratul de baze de date relaționale

Deasupra stratului de stocare obiect, se construiește o bază de date relațională distribuită, compatibilă nativ cu PostgreSQL, care combină caracterul ușor al unei instanțe unice cu capacitatea de scalare orizontală.

## Compatibilitate cu PostgreSQL

- Compatibilitate nativă cu protocoalele și ecosistemul:

  Compatibilitate directă cu protocolul PostgreSQL, permițând conectarea fără probleme prin `psql` și cu driverele existente pentru diverse limbaje, fără a modifica codul de business.

  Suportă tranzacții complete, optimizarea interogărilor, modificarea online a tabelelor și replicarea logică; pe lângă rularea ca bază de date principală independentă, se poate abona și la fluxuri de replicare logică PostgreSQL existente pentru backup, partajarea traficului de citire sau migrare lină.

- Module integrate gata de utilizare:

  Am rescris în Rust următoarele module PostgreSQL frecvent utilizate și le-am integrat direct în motor, fără a necesita instalarea de biblioteci dinamice externe; se pot activa pur și simplu prin `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): Stocare de vectori și căutare de similaritate, utilizată pentru memoria agenților inteligenți și căutarea semantică.
  - [pg_cron](https://github.com/citusdata/pg_cron): Sarcini programate integrate în baza de date, care execută SQL periodic folosind sintaxa standard Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Potrivire fuzzy a textului și căutare de similaritate bazată pe trigrame.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Funcții comune de criptare și decriptare, precum hashing, criptare și rezumate criptografice.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Generare de identificatori unici globali (UUID) în diverse formate standard.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Tip de șir de caractere care ignoră diferențele de majuscule/minuscule, utilizat frecvent pentru adrese de e-mail și nume de utilizator.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Eliminarea semnelor diacritice din caractere multilingve pentru a facilita căutarea unificată.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Calcularea distanței de editare și a gradului de asemănare fonetică între șiruri.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Stocarea unor colecții ușoare de perechi cheie-valoare într-o singură coloană.

  În plus, motorul suportă nativ căutarea full-text în chineză și în alte limbi, oferind totodată un strat de compatibilitate pentru extensii C native, permițând încărcarea opțională a modulelor PostgreSQL externe.

## Motor cheie-valoare construit pe stocarea obiect

- Motor distribuit orientat pe stocarea obiect (vezi [SlateDB](https://github.com/slatedb/slatedb)):

  Bazele de date tradiționale scriu direct tabelele și indicii într-un set de fișiere locale, fiind limitate de capacitatea unui singur nod și de numărul de descriptori de fișiere.

  AnyDB, inspirat de conceptul [SlateDB](https://github.com/slatedb/slatedb), construiește direct un motor LSM distribuit deasupra stratului de stocare obiect: scrierile ajung mai întâi într-un jurnal write-ahead, iar după ce datele sunt confirmate pe disc, se formează fișiere de date imuabile, ordonate, împreună cu un catalog de versiuni, toate fiind stocate în stratul de stocare obiect.

  Comparativ cu bazele de date distribuite tradiționale cu trei replici (unde datele sunt stocate în trei copii identice, fiecare fiind fuzionată redundant), implementarea directă pe stocarea obiect moștenește nativ avantajele codurilor de eliminare a erorilor și ale compresiei transparente, reducând utilizarea spațiului pe disc cu peste jumătate și eliminând risipa suplimentară de resurse de scriere și calcul generată de fuzionarea redundantă a replicilor.

  Fuzionarea fișierelor de date și colectarea gunoiului din fundal se execută o singură dată și pot fi delegate unui proces separat, `anydb-compactd`, rulat pe mașini ieftine, pentru finalizare asincronă, fără a concura pentru CPU-ul și lățimea de bandă a discului necesare interogărilor online.

- Integrarea stocării obiect cu motorul bazei de date elimină costurile apelurilor la distanță:

  Soluțiile obișnuite de pe piață, care combină o bază de date cu stocarea obiect din cloud, trebuie să apeleze un serviciu S3 extern prin HTTPS de fiecare dată când un jurnal este scris pe disc sau când datele reci sunt reîncărcate. Procesul implică rezoluția DNS, negocierea criptării, autentificarea prin semnătură și redirecționarea prin gateway, generând de obicei un timp de 10 până la 50 de milisecunde per cerere, cu valori extreme ce pot atinge 50–150 de milisecunde sau mai mult; volumul mare de scrieri generează, de asemenea, costuri considerabile pentru apelurile de interfață.

  AnyDB integrează stocarea obiect și motorul bazei de date într-un singur sistem, eliminând complet legătura cu gateway-ul S3 extern:

  Pe un nod unic sau pe un nod hibrid de calcul și stocare, motorul bazei de date apelează direct stratul de stocare obiect în cadrul aceluiași proces, fără costuri de serializare rețea, folosind direct operațiuni de citire/scriere NVMe locale, cu un timp de dus-întors de 0,1–0,5 milisecunde.

  Într-un cluster cu mai multe noduri, chiar și în cazul citirilor și scrierilor între mașini, nodurile comunică direct printr-o conexiune binară persistentă și ușoară QUIC (în rețeaua internă se utilizează implicit transmisie necriptată, cu verificare CRC32C; pentru rețelele publice se activează opțional criptare și autentificare TLS bidirecțională), iar timpul de dus-întors în rețeaua locală este de obicei între 0,5 și 2 milisecunde.

  În estimare generală, comparativ cu arhitecturile care utilizează stocare obiect din cloud externă, AnyDB poate reduce de obicei latența pe cele două căi principale — sincronizarea jurnalului de tranzacții pe disc și reîncărcarea datelor reci pentru interogări — de 10 până la 50 de ori (de la zeci de milisecunde la sub o milisecundă sau 1–2 milisecunde), eliminând în același timp complet costurile bazate pe numărul de cereri către stocarea obiect externă.

  În teste de referință YCSB pe un sistem cu 8 nuclee, latența mediană a interogărilor punctuale SQL end-to-end este de aproximativ 0,13 milisecunde, iar în cazul unui mix de citiri și scrieri, latența mediană este de aproximativ 0,86 milisecunde, performanța generală apropiându-se de cea a unei baze de date locale.

## Cache hibrid pe două niveluri și citire la cerere a datelor reci

- Cache hibrid pe două niveluri, format din memorie și disc local (vezi [foyer](https://github.com/foyer-rs/foyer)):

  Pentru a combina costul redus și capacitatea nelimitată ale stocării obiect cu latența scăzută specifică bazelor de date locale, motorul implementează, inspirat de [foyer](https://github.com/foyer-rs/foyer), un cache hibrid pe două niveluri, fără blocuri de sincronizare, per nucleu.

  Primul nivel este un cache `S3-FIFO` în memorie, iar al doilea este un cache pe un disc NVMe local; un filtru de frecvență asigură că pe disc ajung doar blocurile de date populare, accesate în mod repetat, prevenind astfel ca scanările ocazionale ale unor tabele mari să epuizeze cache-ul cald.

  Cererile concurente de reîncărcare a aceluiași bloc de date sunt, de asemenea, fuzionate și deduplicate automat, pentru a preveni prăbușirea cache-ului cauzată de invalidarea simultană a datelor populare.

- Citire la cerere, cu granularitate fină, a datelor reci:

  Când o interogare rece nu găsește datele în cache, nu este necesar să se descarce întregul fișier de date.

  Interogările punctuale descarcă cu precizie blocuri de date de 16 KB (valoare ajustabilă între 4 KB și 64 KB); la prima citire a cozii unui fișier rece, indexul și filtrele sunt reîncărcate într-o singură operație, pe un bloc de 64 KB.

  Scanările de interval, pe de altă parte, fuzionează automat blocurile adiacente în operațiuni de citire continue de până la 1 MB, echilibrând latența de pornire rece cu debitul secvențial.

## Calcul fără stare și garanții de persistență

- Stratul de calcul este fără stare, permițând scalarea oricând, fără nicio povară în caz de defecțiune:

  Gateway-ul SQL responsabil de conectare și executarea interogărilor este complet fără stare, nu stochează local nicio dată persistentă și poate adăuga sau elimina noduri oricând, în funcție de trafic.

  Nodurile de calcul key-value care gestionează citirile și scrierile pe fragmente nu se bazează nici ele pe discuri locale pentru a păstra datele de autoritate: bufferul de scriere în memorie și cele două niveluri de cache sunt doar straturi de accelerare care pot fi abandonate oricând, iar nodurile gestionează fragmentele exclusiv prin drepturi exclusive cu închiriere.

  Indiferent dacă un nod de calcul se deconectează neașteptat, este terminat sau scos direct din rețea, nu este necesară nicio intervenție manuală de recuperare sau copiere a discului local.

  După expirarea închirierii nodului vechi (implicit 15 secunde, configurabilă după necesitate) sau predarea activă la oprire, celelalte noduri din cluster preiau automat fragmentul: mai întâi, incrementează atomic numărul de epocă la nivelul stocării de obiecte pentru a stabili o barieră și a respinge direct eventualele scrieri întârziate reziduate de la nodul vechi, prevenind divizarea în doi (split-brain); apoi, citesc cea mai recentă listă din stocarea de obiecte și reexecută jurnalele neîncărcate pe disc, restabilind rapid serviciul.

- Garanția de persistență (zero pierderi pentru tranzacțiile confirmate):

  Toate confirmările de tranzacții din baza de date relațională — fie că sunt pe un singur fragment sau pe mai multe — trec obligatoriu prin calea de confirmare sincronă a grupului: jurnalele de pre-scriere (WAL) ale mai multor tranzacții concurente sunt grupate în loturi, iar confirmarea de succes este returnată clientului abia după ce scrierea persistentă în stocarea de obiecte a fost finalizată și confirmată.

  Într-un cluster cu mai multe noduri, jurnalele sunt stocate redundant pe mai multe mașini la nivel de bază; atâta timp cât clientul primește confirmarea de succes a `COMMIT`, chiar dacă nodul de calcul se deconectează în milisecunda următoare, datele confirmate nu se pierd niciodată (zero pierderi de date), iar tranzacțiile neconfirmate sunt anulate automat la recuperarea după defecțiune.

  Motorul key-value de bază păstrează, de asemenea, un mod opțional de stocare asincronă în loturi, destinat scenariilor de tip cache care pot tolera pierderi de date pe ferestre foarte scurte și urmăresc debitul maxim; tranzacțiile SQL standard garantează prin modul implicit stocarea strictă sincronă.

## Implementarea tranzacțiilor distribuite

- Fără sincronizare centralizată a timpului și snapshot-uri multi-versiune:

  AnyDB nu se bazează pe un server centralizat de sincronizare a timpului, evitând astfel blocajul cauzat de un singur punct central și timpul suplimentar de dus-întors pentru obținerea marcajelor temporale între noduri.

  Fiecare nod folosește un ceas logic hibrid (HLC) pentru a genera marcaje temporale de versiune globale, monotonic crescătoare; toate datele sunt stocate în mai multe versiuni, indexate după cheie și marcaj temporal, iar cererile de citire accesează direct snapshot-ul corespunzător, fără ca citirile și scrierile să se blocheze reciproc.

- Buffer local de scriere și puncte de salvare ușoare:

  Modificările efectuate în timpul execuției unei tranzacții sunt stocate temporar într-un strat de acoperire local, fără a contamina stocarea de bază înainte de confirmare.

  `SAVEPOINT`-urile imbricate și anularea parțială anulează doar cheile modificate de subtranzacția respectivă; costul este proporțional cu volumul de modificări al subtranzacției, ceea ce este potrivit pentru logici de business complexe și gestionarea excepțiilor.

- Cale rapidă fără coordonare pentru un singur fragment:

  Majoritatea tranzacțiilor care implică o singură bază de date sau un singur fragment nu necesită pornirea complexului mecanism de confirmare în două etape.

  La confirmare, dacă toate modificările se află în același fragment, motorul verifică secvențial conflictele de scriere și condițiile prealabile în interiorul fragmentului; o singură scriere sincronă a grupului în jurnal este suficientă pentru a le face efective în mod atomic, fără înregistrări suplimentare ale stării tranzacției și fără costuri de coordonare între noduri.

- Confirmare în două etape la cerere pentru mai multe fragmente:

  Când o tranzacție modifică simultan mai multe fragmente, se trece automat la o confirmare în două etape, cu cheia primară ca punct unic de confirmare atomică:

  Prima etapă (pregătire): se scriu concurent pe toate fragmentele participante blocări de intenție persistente (înregistrând poziția cheii primare și timpul de expirare) și înregistrări provizorii, sincronizate pe disc; dacă oricare fragment detectează un conflict, tranzacția este imediat întreruptă, iar blocările de intenție sunt curățate.

  A doua etapă (confirmare atomică a cheii primare): se scrie starea confirmată și marcajul temporal al confirmării pe fragmentul care deține cheia primară, sincronizând pe disc. Odată ce acest pas reușește, întreaga tranzacție distribuită devine efectivă în mod atomic; chiar dacă nodul de coordonare se defectează în acest moment, cererile ulterioare care întâlnesc blocări de intenție reziduale vor interoga automat starea cheii primare pentru a avansa confirmarea sau a curăța blocările expirate.

  A treia etapă (efectivarea pe fragmentele secundare): blocările de intenție de pe celelalte fragmente participante sunt convertite concurent în versiuni oficiale de date, iar înregistrările de blocare sunt curățate.

- Niveluri complete de izolare și blocări pesimiste pe rânduri:

  Suportă nativ standardele PostgreSQL: `READ COMMITTED` (implicit, fiecare instrucțiune citește cel mai recent snapshot confirmat), `REPEATABLE READ` (izolare la nivel de tranzacție prin snapshot) și `SERIALIZABLE` distribuit (verificarea setului de citire și a epocii predicatului la confirmare, pentru a preveni devierea de scriere).

  Suportă, de asemenea, blocări pesimiste pe rânduri prin `SELECT ... FOR UPDATE` și `FOR SHARE`; actualizările pe rânduri populare, cu concurență ridicată, sunt puse direct la coadă pentru blocare, evitând reîncercările inutile în modul optimist.

## Baze de date și tabele nelimitate

În PostgreSQL nativ, crearea unei baze de date sau a unui tabel implică crearea unui nou director în sistemul de fișiere, a mai multor fișiere fizice și copierea directoarelor de sistem, ocupând câțiva MB de spațiu pe disc, precum și o cantitate considerabilă de memorie rezidentă și descriptori de fișiere; crearea a zeci de mii de astfel de obiecte ar suprasolicita nodul.

În AnyDB, fiecare organizație, bază de date și tabel reprezintă doar un prefix ușor numerotat într-un spațiu de chei unificat și ordonat; toate datele de rând, indicii și directoarele de sistem sunt stocate folosind o codificare unificată key-value.

Crearea unei baze de date sau a unui tabel nu generează fișiere fizice și nu alocă procese independente sau resurse fixe de memorie: crearea unei organizații sau a unei baze de date goale adaugă doar aproximativ 1 KB de metadate pe disc; crearea unui tabel gol adaugă doar câteva sute de octeți de metadate pentru structura tabelului.

Metadatele și blocurile de date sunt încărcate la cerere în timpul rulării și eliminate automat când nu mai sunt utilizate. Chiar dacă în cluster există milioane de baze de date și tabele create de agenți inteligenți care au rămas inactive pentru perioade lungi, consumul de memorie este aproape zero în absența cererilor; la apariția unei cereri, răspunsul este instantaneu, iar în caz de creștere bruscă a traficului, același mecanism de fragmentare de bază se scalează orizontal automat.

## Planuri pe termen lung

Ulterior, se va extinde suportul pentru protocoalele Valkey, MariaDB și Oracle pe aceeași infrastructură de bază.

Aceasta nu înseamnă simpla integrare a mai multor baze de date într-un singur proces, ci rezultă dintr-un design decuplat la nivel de bază:

- Decuplarea între protocol și execuția stocării:

  Stocarea de obiecte, tranzacțiile distribuite key-value, indicii, căutarea full-text, precum și planificatorul și executorul general de interogări SQL sunt toate decuplate de protocolul specific al bazei de date.

  Pentru a adăuga un nou protocol de bază de date, este suficient să se implementeze adaptarea corespunzătoare a protocolului de rețea și a dialectului sintactic, reutilizând direct nucleul de stocare și execuție deja validat.

- Izolare unificată multi-tenant și a spațiului de chei:

  Ascultarea rețelei, izolarea organizațiilor, verificarea permisiunilor și măsurarea în timp real a utilizării au fost abstractizate încă de la proiectare în funcție de tipul motorului; diferitele protocoale stochează datele sub prefixe separate ale spațiului de chei, fără a se interfera reciproc.

  Pe viitor, chiar și atunci când vor fi activate mai multe protocoale de baze de date, va fi necesară menținerea unui singur cluster de stocare și a unui singur sistem de operațiuni și întreținere, fără a fi nevoie de implementări și backup-uri separate pentru fiecare bază de date.

## Următorul pas

- [Rularea funcțiilor și serviciile de extensie](./runtime.md): Aflați despre funcțiile fără server în același proces, sarcinile programate și infrastructura de backend pentru site-uri web.
- [Activarea PostgreSQL și permisiuni](../pg/provision.md): Creați organizații, baze de date, roluri și activați extensiile integrate.
- [Conectare și utilizare zilnică](../pg/usage.md): Utilizați `psql`, drivere de limbaj, căutare vectorială, sarcini programate și interogarea facturării.
- [Cluster online](../deploy/cluster.md): Implementați un cluster cu disponibilitate ridicată pe trei noduri sau un cluster cu separarea calculului și a stocării.
