# Strat de stocare obiecte

Stratul de stocare obiecte este fundația de persistență a întregului sistem. Aproximat pe un design de noduri egale, stabilește consens fără a depinde de servicii externe, stochează datele pe baza codurilor de erasure și a comprimării transparente pe straturi și suportă extindere online în timp real fără întrerupere.

## Compatibilitate cu protocolul S3

- Interfață standard, gata de utilizare imediat:

  Compatibil nativ extern cu protocolul S3, cu suport pentru autentificare prin semnătură, încărcare în fragmente, control de versiuni, criptare la nivel de server, politici de acces, configurare cross-origin și curățare automată la expirarea ciclului de viață.

  Toate clientele și instrumentele S3 existente, în diverse limbi, se conectează direct, fără nicio modificare.

- Optimizare integrată pentru obiecte mici și mari:

  Obiectele mici sunt împachetate automat în loturi înainte de scriere, pentru a evita depășirea limitelor indexului din cauza unui volum masiv de fișiere mici; obiectele mari folosesc citire/scriere în flux, fără a stoca întregul fișier în memorie.

  Metadatele coșurilor de stocare și ale obiectelor reutilizează stratul distribuit de perechi cheie-valoare, iar blocurile de date propriu-zise sunt scrise direct în stratul de stocare de obiecte.

## Stocare cu cod de erasure

- Configurare flexibilă în funcție de dimensiunea clusterului:

  Codul de erasure taie un set de date în `K` blocuri de date, apoi calculează `M` blocuri de paritate, rezultând în total `K+M` fragmente, stocate pe noduri sau discuri diferite.

  Indiferent dacă sunt corupte blocuri de date sau blocuri de paritate, atâta timp cât numărul de fragmente defectate simultan nu depășește `M`, oricare `K` fragmente rămase permit reconstruirea completă a datelor originale.

  De exemplu, configurația `2+1` (total 3 fragmente) permite recuperarea oricărui fragment individual; `4+2` (total 6 fragmente) permite recuperarea completă chiar și în cazul în care două fragmente se defectează simultan.

  Pe un nod individual, scrierea directă (`1+0`) este implicită, fără redundanță suplimentară.

  Cu cât clusterul are mai multe noduri, cu atât blocurile de paritate se distribuie pe un număr mai mare de blocuri de date, reducând costul pe unitate de stocare efectivă.

  Un cluster mic cu 3 noduri poate folosi `2+1`, necesitând doar 1,5 ori spațiul de stocare și economisind 50% din discuri față de soluția cu trei replici; de la 6 discuri în sus se poate configura `4+2`, tolerând simultan defecțiunea a două discuri cu același factor de 1,5; un cluster mare de peste 10 discuri poate folosi `8+2` sau `16+4`, necesitând doar 1,25 ori spațiul de stocare și economisind peste 58% din discuri față de soluția cu trei replici.

- Ocolirea discurilor lente și citire concurentă:

  Sistemul monitorizează în timp real starea de sănătate a fiecărui disc și ocolește automat discurile lente sau defecte.

  La citire, mai multe discuri furnizează date în paralel; îndată ce se adună `K` fragmente, datele complete sunt reasamblate instantaneu, fără ca un disc lent să încetinească întreaga operație.

- Auto-reparare în fundal și cedare automată de bandă:

  În fundal, sistemul execută inspecții periodice și repară fragmentele de date corupte sau lipsă.

  La detectarea traficului intens de citire/scriere în linie, sarcinile de auto-reparare reduc automat viteza, fără a prelua banda destinată operațiilor de business.

## Compresie transparentă pe straturi

- Compresie diferențiată pe grade de temperatură a datelor:

  Stratul de bază integrează implementări pure în Rust: `mzstd` (Zstandard) și LZ4.

  Datele fierbinți folosesc compresie ultra-rapidă pentru a menține latența scăzută, iar datele călduroase/ reci folosesc `mzstd` cu raport de compresie ridicat și suport pentru dicționare partajate; pentru tipuri comune de date precum înregistrări de baze de date, JSON, jurnale și text, se mai economisește în mod uzual 50%–75% din spațiu.

- Omisiune automată a datelor incompresibile:

  Sistemul identifică automat formate deja compresate (JPEG, PNG, WebP, MP4, GZIP) și date criptate cu entropie ridicată; dacă compresia nu este posibilă, datele sunt scrise pe disc nemodificate, fără a cheltui resurse de CPU; și când beneficiul compresiei este neglijabil, se păstrează automat forma originală.

- Reducere cumulată a costurilor:

  Combinând codul de erasure cu compresia transparentă, ocuparea pe disc pentru texte și date structurate comune este de obicei redusă la o sfert–opta față de soluția tradițională cu trei replici necompresate.

## Extensibilizare fierbinte online și dezactivare elegantă

- Actualizare online a unui pool nou (de ex. de la `2+1` la `8+2`):

  Schema `K+M` a pool-urilor de stocare existente rămâne blocată pe disc; extensibilizarea nu impune recalcularea datelor de pe discurile vechi.

  După extinderea clusterului de la o scară mică, este suficient să se configureze nodurile noi într-un pool nou cu un raport mai larg de economisire a spațiului (de ex. `8+2`); sistemul execută o preverificare (toate nodurile noi online, număr de discuri corespunzător, adrese fără conflicte) și le adaugă atomic, fără întreruperea serviciului.

  Fiecare nod monitorizează în fundal, în permanență, modificările topologiei clusterului; la adăugarea, eliminarea sau schimbarea adresei unui nod, conexiunile se actualizează dinamic, fără restart al serviciului.

- Redirecționarea datelor noi în funcție de ponderi:

  Fiecare pool permite ajustarea independentă a ponderii de scriere. După aducerea online a unui pool nou, creșterea ponderii sale face ca datele noi să circule automat către pool-ul mai eficient din punct de vedere al spațiului, în timp ce datele vechi rămân în pool-ul original și pot fi citite normal.

- Golire cu limitare de viteză și retragere sigură a pool-urilor vechi:

  Pentru retragerea unui pool `2+1` vechi sau pentru eliminarea unor noduri obosite, se configurează ponderea pool-ului vechi la 0, intrând în starea de golire.

  În fundal, datele vechi sunt migrate către pool-ul nou cu limitare de viteză, cu suport pentru reluare după întrerupere și verificare a conținutului; după comutarea indexului, datele vechi sunt eliminate; în prezența scrierilor concurente, operația cedează automat, iar după completarea migrării, pool-ul vechi poate fi retras sau nodurile vechi pot fi recuperate în siguranță.

## Protocol de consens și rutare de consistență

- Consens martorat QuePaxa:

  Pe baza implementării proprii [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), gestionează membrii clusterului, aținarea fragmentelor și comutarea primar/replicat, fără a depinde de un cluster de metadate independent.

  În condiții normale, o singură rotunjire rețea este suficientă pentru confirmarea commit-ului; în caz de instabilitate a rețelei sau defecțiune a unui nod, sistemul converge automat, prevenind split-brain.

- Rutare de consistență MementoHash:

  Pe baza [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), fragmentele sunt distribuite uniform pe toate nodurile, fără a menține un inel de noduri virtuale masiv.

  La adăugarea sau eliminarea unui nod, se migrează doar cea mai mică parte de date afectate, evitând relocarea masivă a datelor pe întreaga rețea.

## Director local și scriere directă pe disc crud Linux

Pentru dezvoltare și deploy-uri ușoare, citirea/scrierea se face direct pe un director local, gata de utilizare imediat.

Pe cluster-ele de producție Linux, se poate prelua direct controlul unui disc crud, ocolind sistemul de fișiere pentru a reduce suprasarcina.

## Următorul pas

- [Stratul de bază de date relațională](./db.md): descoperiți motorul distribuit de perechi cheie-valoare construit peste stocarea de obiecte, implementarea cu două niveluri de cache și compatibilitatea cu PostgreSQL.
- [Activarea și implementarea stocării de obiecte](../storage/provision.md): configurarea pool-urilor de stocare și a cheilor de acces.
- [Citire/scriere și integrarea clientului](../storage/usage.md): utilizarea AWS CLI și SDK pentru operații pe obiecte.
- [Extensibilizare online și operațiuni](../storage/ops.md): preverificare, atașarea unui pool nou, redirecționare pe ponderi și golirea pool-urilor vechi.
- [Referință fișiere de configurare](../deploy/config.md): documentarea completă a parametrilor din `obj.nt` și `s3.nt`.
