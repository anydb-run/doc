# Relāciju datubāzu slānis

Pār objektu glabāšanas slāni tiek uzbūvēts izplatīts relāciju datubāzes risinājums, kas ir natīvi saderīgs ar PostgreSQL, apvienojot vieglu darbu uz viena servera ar iespēju horizontāli paplašināt sistēmu.

## Saderība ar PostgreSQL

- Natīvi saderīgi protokoli un ekosistēma:

  Tieši saderīga ar PostgreSQL tīkla protokolu — ar `psql` un esošajiem draiveriem dažādās programmēšanas valodās var bez pārtraukumiem izveidot savienojumu, nemainot lietojumprogrammu kodu.

  Atbalsta pilnīgus darījumus, vaicājumu optimizāciju, tabelu modifikācijas tiešsaistē un loģisko replikāciju. Papildus darbībai kā neatkarīga galvenā datubāze, var abonēt esošu PostgreSQL loģiskās replikācijas plūsmu, lai nodrošinātu dublēšanu, tikai lasāmus datu straumes vai raitu pāreju.

- Iebūvēti spraudņi, kas gatavi lietošanai:

  Šādus bieži izmantotos PostgreSQL spraudņus esam pārrakstījuši Rust valodā un tieši iebūvējuši dzinī. Nav nepieciešams instalēt ārējās dinamiskās bibliotēkas — pietiek izpildīt `CREATE EXTENSION`, lai tos aktivizētu:

  - [pgvector](https://github.com/pgvector/pgvector): vektoru glabāšana un līdzības meklēšana, kas paredzēta aģentu atmiņai un semantiskajai meklēšanai.
  - [pg_cron](https://github.com/citusdata/pg_cron): datubāzē iebūvēti plānoti uzdevumi, kas ar standarta Cron sintaksi periodiski izpilda SQL.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): teksta aptuveno saskaņošanu un līdzības meklēšanu, pamatojoties uz trimēm.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): bieži izmantotas šifrēšanas un atšifrēšanas funkcijas, tostarp hašēšana, šifrēšana un parolu kontroļsummas.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): globāli unikālu identifikatoru UUID ģenerēšana vairākos standarta formātos.
  - [citext](https://www.postgresql.org/docs/current/citext.html): lielo un mazo burtu nešķirojošs virkņu tips, ko bieži izmanto e-pasta adresēm un lietotājvārdiem.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): diakritisko zīmju noņemšana dažādās valodās, lai atvieglotu vienotu meklēšanu.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): virkņu rediģēšanas attāluma un izrunas līdzības aprēķināšana.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): vieglu atslēgu un vērtību kolekciju glabāšana vienā kolonnā.

  Turklāt dzinis natīvi atbalsta pilnteksta meklēšanu ķīniešu un vairākās citās valodās, kā arī nodrošina natīvu C paplašinājumu saderības slāni, kas ļauj pēc vajadzības ielādēt ārējos PostgreSQL spraudņus.

## Uz objektu glabāšanas bāzes uzbūvēts atslēgu un vērtību dzinis

- Izplatīts dzinis, kas paredzēts objektu glabāšanai (sk. [SlateDB](https://github.com/slatedb/slatedb)):

  Tradicionālās datubāzes tabulas un indeksus tieši pieraksta lokālās failu kopās, tāpēc tās ir ierobežotas ar viena servera glabāšanas apjomu un failu descriptoru skaitu.

  AnyDB, ievērojot [SlateDB](https://github.com/slatedb/slatedb) pieeju, izveido izplatītu LSM dzinisi tieši virs objektu glabāšanas slāņa: raksti vispirms nonāk priekšrakstīšanas žurnālā, bet pēc datu iztukšošanas diskā veido nemaināmus, sakārtotus datu failus un versiju sarakstus, kas tiek saglabāti objektu glabāšanas slānī.

  Salīdzinājumā ar tradicionālajām izplatītajām datubāzēm ar trim datu kopijām, kurās trīs kopijas tiek atsevišķi dublētas un apvienotas, tieša izmantošana objektu glabāšanas slānī automātiski nodrošina kļūdu korekcijas kodu un pārredzamas saspiešanas priekšrocības. Diska vieta tiek ietaupīta par vairāk nekā pusi, turklāt izzūd papildu rakstīšanas un skaitļošanas resursu patēriņš, ko rada vairāku kopiju atkārtota apvienošana.

  Failu apvienošana un atkritumu savākšana fona režīmā jāveic tikai vienreiz, un šos uzdevumus var uzticēt atsevišķam procesam `anydb-compactd`, kas darbojas uz lētiem serveriem un veic darbības asinhroni, neaizņemot tiešsaistes vaicājumiem paredzētos CPU un diska joslas platumu.

- Objektu glabāšanas un datubāzes dzinēja integrācija novērš attālinātu izsaukumu izmaksas:

  Parastajos risinājumos, kuros datubāzi izmanto kopā ar mākoņa objektu glabāšanu, ikreiz, kad žurnāls tiek pierakstīts diskā vai aukstie dati tiek atgūti no glabāšanas, jāveic HTTPS izsaukums ārējam S3 pakalpojumam, kas ietver domēna vārda atrašanu, šifrētā savienojuma izveidi, parakstu autentifikāciju un starpniekservera tālāku pārraidi. Vienam pieprasījumam parasti nepieciešamas 10–50 milisekundes, bet retākos gadījumos — 50 līdz vairāk nekā 150 milisekundes. Bieži veiktas rakstīšanas darbības rada arī ievērojamus saskarnes izsaukumu rēķinus.

  AnyDB apvieno objektu glabāšanu un datubāzes dzinēju vienā sistēmā, pilnībā apejot ārējā S3 starpniekservera tīkla posmu:

  Uz viena servera vai mezgla, kurā skaitļošana un glabāšana darbojas kopā, datubāzes dzinis viena procesa ietvaros tieši izsauc objektu glabāšanas slāni. Tādējādi netiek patērēti tīkla serializācijas resursi, un dati tiek lasīti un rakstīti tieši caur lokālo NVMe — vienam pārvietošanās ciklam nepieciešamas 0,1–0,5 milisekundes.

  Daudzmezglu klasterī, pat veicot lasīšanu un rakstīšanu starp dažādiem serveriem, mezgli izmanto vieglus, ilgstošus bināros QUIC savienojumus (iekšējā tīklā pēc noklusējuma dati tiek pārraidīti nešifrēti ar CRC32C kontroli; pār publisko internetu pēc vajadzības tiek aktivizēta divvirzienu TLS šifrēšana un autentifikācija). Lokālajā tīklā pārvietošanās cikls parasti aizņem 0,5–2 milisekundes.

  Kopumā, salīdzinājumā ar arhitektūru, kurā tiek izmantota ārēja mākoņa objektu glabāšana, AnyDB abos galvenajos ceļos — darījumu žurnālu sinhronizētā pierakstīšanā diskā un auksto vaicājumu datu atgūšanā no glabāšanas — parasti samazina aizturi 10–50 reižu (no vairākiem desmitiem milisekundēm līdz mazāk par milisekundi vai 1–2 milisekundēm), vienlaikus pilnībā novēršot ārējās objektu glabāšanas maksu par katru pieprasījumu.

  8 kodolu YCSB etalontestā SQL punktveida vaicājumu mediānā aizture bija aptuveni 0,13 milisekundes, savukārt jauktas lasīšanas un rakstīšanas slodzes mediānā aizture bija aptuveni 0,86 milisekundes; kopējā reakcijas ātrums ir tuvs lokālas datubāzes līmenim.

## Divpakāpju jauktā kešatmiņa un aukstā lasīšana pēc vajadzības

- Divpakāpju jauktā kešatmiņa — operatīvā atmiņa un lokālais disks (sk. [foyer](https://github.com/foyer-rs/foyer)):

  Lai apvienotu objektu glabāšanas zemo cenu un neierobežoto ietilpību ar lokālas datubāzes zemo aizturi, dzinis, ievērojot [foyer](https://github.com/foyer-rs/foyer) pieeju, īsteno katram kodolam paredzētu bezbloķēšanas divpakāpju jaukto kešatmiņu.

  Pirmajā pakāpē tiek izmantota operatīvajā atmiņā esošā `S3-FIFO` kešatmiņa, otrajā — lokālā NVMe zonas diska kešatmiņa. Frekvences filtrs nodrošina, ka diskā tiek saglabāti tikai atkārtoti piekļūstamie karstie datu bloki, novēršot situāciju, kad reti veiktas lielu tabulu skenēšanas darbības iztukšo karsto kešatmiņu.

  Vienlaicīgi piekļūšanas pieprasījumi tiem pašiem datu blokiem tiek automātiski apvienoti un novērsti no dublēšanās, tādējādi nepieļaujot kešatmiņas sabrukumu, ko izraisa karsto datu derīguma termiņa beigas.

- Sīkgraudaina aukstā lasīšana pēc vajadzības:

  Aukstā vaicājumā, ja dati kešatmiņā nav atrodami, nav nepieciešams lejupielādēt visu datu failu.

  Punktveida vaicājumos dati tiek precīzi iegūti pēc noklusējuma 16 KB lielos datu blokos (izmēru var pielāgot diapazonā no 4 KB līdz 64 KB). Pirmreizēji lasot aukstā faila beigu daļu, indekss un filtri tiek vienlaikus iegūti vienā 64 KB blokā.

  Diapazona skenēšanas laikā blakus esošie bloki tiek automātiski apvienoti nepārtrauktos lasīšanas blokos ar maksimālo izmēru 1 MB, līdzsvarojot aukstās palaišanas aizturi un secīgās pārraides caurlaides spēju.

## Stāvokli neuzglabājoša skaitļošana un noturīgas glabāšanas garantijas

- Aprēķinu slānis ir bezstāvoklis, tāpēc to var jebkurā brīdī paplašināt vai sašaurināt, un mezglu izkrišana nerada nekādu slodzi:

  SQL vārteja, kas atbild par savienojumiem un vaicājumu izpildi, ir pilnīgi bezstāvoklis un lokāli neglabā nekādus noturīgus datus, tādēļ mezglu skaitu var jebkurā brīdī palielināt vai samazināt atbilstoši slodzei.

  Atslēgu–vērtību aprēķinu mezgli, kas apkalpo fragmentu lasīšanu un rakstīšanu, arī nebalstās uz lokālajiem diskiem, lai glabātu autoritatīvos datus: atmiņas rakstīšanas buferi un divu līmeņu kešatmiņas ir tikai paātrinājuma slāņi, kurus var jebkurā brīdī izmest; mezgls piekļūst fragmentam tikai izmantojot ekskluzīvās tiesības ar nomas termiņu.

  Ja jebkurš aprēķinu mezgls negaidīti zaudē barošanu, tiek izbeigts vai tieši noņemts no tīkla, nav nepieciešama ne manuāla atjaunošana, ne lokālā diska satura kopēšana.

  Kad vecā mezgla nomas termiņš beidzas (pēc noklusējuma pēc 15 sekundēm, taču to var konfigurēt) vai tas apzināti pārtrauc darbību un pabeidz nodošanu, pārējie klastera mezgli automātiski pārņem fragmentu: vispirms objekta glabāšanas slānī atomāri palielina laikmeta numuru, izveidojot šķērsli, un nekavējoties noraida vecā mezgla iespējamos aizkavētos rakstījumus, lai novērstu smadzeņu šķelšanos; pēc tam no objekta glabāšanas tiek nolasīts jaunākais saraksts un atkārtoti atskaņoti vēl uz disku neierakstītie žurnāli, ļaujot ātri atjaunot pakalpojumu.

- Noturības garantija (jau apstiprināti darījumi netiek zaudēti):

  Visi relāciju datubāzes darījumu apstiprinājumi — neatkarīgi no tā, vai tie skar vienu fragmentu vai vairākus — obligāti iziet caur sinhronizētas grupas apstiprināšanas ceļu: vairāku paralēlu darījumu iepriekš rakstītos žurnālus apvieno vienā paketē, un tikai pēc to noturīgas ierakstīšanas objekta glabāšanas slānī un apstiprinājuma saņemšanas klientam tiek atgriezts veiksmīgas apstiprināšanas paziņojums.

  Daudzmezglu klasterī žurnāli tiek dublēti vairākos mašīnu diskos zemākajā slānī; tiklīdz klients saņem veiksmīgu `COMMIT` paziņojumu, jau apstiprinātie dati nekad netiks zaudēti, pat ja aprēķinu mezgls nākamajā milisekundē zaudēs barošanu (nulles datu zudums), savukārt neapstiprinātie darījumi pēc kļūdas atjaunošanas tiek automātiski atcelti.

  Zemākā līmeņa atslēgu–vērtību dzinītis nodrošina arī obligātu, taču izvēles sinhronizētu masveida ierakstīšanu diskā, ko var pēc vajadzības izmantot kešatmiņas scenārijos, kuros pieļaujams datu zudums ļoti īsā laika sprīdī un prioritāte ir maksimālai caurlaides spējai; standarta SQL darījumi pēc noklusējuma stingri garantē sinhronu ierakstīšanu diskā.

## Izplatīto darījumu realizācija

- Bez centra laika sinhronizācijas un vairāku versiju momentuzņēmumi:

  AnyDB nebalstās uz neatkarīgu centra laika sinhronizācijas serveri, tādējādi novēršot centra vienas kļūdas vietas veidoto šaurumu un papildu turp-atpakaļ darbības, kas nepieciešamas laika zīmju iegūšanai starp mezgliem.

  Katrs mezgls izmanto hibrīdo loģisko pulksteni (HLC), lai ģenerētu globāli monotoni augošus versiju laika zīmus; visi dati tiek glabāti vairākās versijās, izmantojot atslēgu un laika zīmju kombināciju, un lasīšanas vaicājumi tieši nolasa atbilstošo momentuzņēmuma versiju, tādēļ lasīšana un rakstīšana nebloķē viena otru.

- Lokālie rakstīšanas buferi un vieglie saglabāšanas punkti:

  Darījuma izpildes laikā veiktie grozījumi vispirms tiek buferēti lokālajā pārklājuma slānī un pirms apstiprināšanas neietekmē zemāk esošo glabāšanu.

  Ieliktie `SAVEPOINT` un daļēja atcelšana atceļ tikai attiecīgā apakšdarījuma veiktos atslēgu grozījumus; izmaksas ir proporcionālas apakšdarījuma izmaiņu apjomam, tādēļ šis risinājums ir piemērots sarežģītai biznesa loģikai un kļūdu apstrādei.

- Ātrais ceļš bez koordinācijas vienā fragmentā:

  Vairumam darījumu, kas skar tikai vienu datubāzi vai vienu fragmentu, nav nepieciešams sākt sarežģītu divu fāžu apstiprināšanu.

  Ja apstiprināšanas brīdī visi grozījumi ietilpst vienā fragmentā, dzinītis fragmenta iekšienē secīgi pārbauda rakstīšanas konfliktus un priekšnosacījumus; ar vienu sinhronizētas grupas apstiprināšanas darbību žurnāla ieraksts kļūst atomāri spēkā, neradot papildu darījuma stāvokļa ierakstus un bez starpmezglu koordinācijas izmaksām.

- Divu fāžu apstiprināšana pēc vajadzības vairākos fragmentos:

  Ja darījums vienlaikus maina vairākus fragmentus, tas automātiski pāriet uz divu fāžu apstiprināšanu, kurā primārā atslēga kalpo par vienīgo atomārās apstiprināšanas punktu:

  Pirmajā fāzē (sagatavošana) visos iesaistītajos fragmentos paralēli tiek ierakstīti noturīgi nodomu slēdzeni (norādot primārās atslēgas atrašanās vietu un derīguma termiņu) un gaidāmie ieraksti, un tie tiek sinhronizēti ar disku; ja kādā fragmentā tiek konstatēts konflikts, process nekavējoties tiek pārtraukts un nodomu slēdzeni tiek iztīrīti.

  Otrajā fāzē (atomāra apstiprināšana pēc primārās atslēgas) fragmentā, kurā atrodas primārā atslēga, tiek ierakstīts apstiprinātais stāvoklis un apstiprināšanas laika zīme, un tas tiek sinhronizēts ar disku. Tiklīdz šis solis ir izpildīts, viss izplatītais darījums kļūst atomāri spēkā; pat ja koordinācijas mezgls tajā brīdī sabojājas, vēlākie vaicājumi, kas atrod atlikušos nodomu slēdženus, automātiski pārbaudīs primārās atslēgas stāvokli, turpinot apstiprināšanu vai iztīrot beidzies slēdženus.

  Trešajā fāzē (spēkā stāšanās pārējos fragmentos) nodomu slēdzeni pārējos iesaistītajos fragmentos paralēli tiek pārvērsti par oficiālajām datu versijām un slēdženu ieraksti tiek iztīrīti.

- Pilns izolācijas līmenis un pesimistiskās rindu bloķēšanas:

  Ir iebūvēts atbalsts PostgreSQL standartiem `READ COMMITTED` (pēc noklusējuma; ikviens vaicājums nolasa jaunāko apstiprināto momentuzņēmumu), `REPEATABLE READ` (darījuma līmeņa momentuzņēmuma izolācija) un izplatītajam `SERIALIZABLE` (apstiprināšanas laikā tiek pārbaudīts lasījumu kopums un predikata laikmets, lai novērstu rakstīšanas nobīdi).

  Tiek atbalstītas arī pesimistiskās rindu bloķēšanas operācijas `SELECT ... FOR UPDATE` un `FOR SHARE`; atjauninot ļoti konkurētspējīgas karstās rindas, vaicājumi tiek automātiski iekārtoti rindā bloķēšanai, tādējādi novēršot optimistisko mēģinājumu veltīgu atkārtošanos.

## Neierobežotas datubāzes un neierobežotas tabulas

Standarta PostgreSQL, izveidojot katru datubāzi vai tabulu, failu sistēmā izveido jaunu direktoriju, vairākus fiziskos failus un kopē sistēmas katalogus; tas aizņem vairākus MB diska vietas, kā arī ievērojamu pastāvīgo atmiņas un failu deskriptoru daudzumu, un, izveidojot desmitiem tūkstošu šādu objektu, mezgls tiek pārslodīts.

AnyDB katrs organizācijas, datubāzes un tabulas objekts ir tikai viegls numurēts prefikss vienotā, sakārtotā atslēgu telpā; visi rindu dati, indeksi un sistēmas katalogi tiek glabāti vienotā atslēgu–vērtību kodējumā.

Datubāzes un tabulas izveide nerada fiziskus failus un nepiešķir neatkarīgus procesus vai fiksētus atmiņas resursus: tukšas organizācijas vai datubāzes izveide diskā pievieno tikai aptuveni 1 KB metadatu; tukšas tabulas izveide pievieno vien dažus simtus baitu tabulas struktūras metadatu.

Darbības laikā metadati un datu bloki tiek ielādēti pēc vajadzības, bet neizmantotie tiek automātiski izmesti. Pat ja klasterī atrodas miljoniem ilgstoši neaktivizētu datubāžu un tabulu, ko izveidojuši intelektuālie aģenti, bez pieprasījumiem to atmiņas patēriņš ir gandrīz nulle; parādoties pieprasījumam, tās nekavējoties reaģē, un strauja slodzes pieauguma gadījumā tas pats zemākā līmeņa fragmentēšanas mehānisms automātiski paplašina klasteri horizontāli.

## Tālākā plānošana

Nākamajā posmā uz tās pašas pamatnes tiks paplašināts Valkey, MariaDB un Oracle protokolu atbalsts.

Šis nav vienkārši vairāku datubāžu ievietošana vienā procesā, bet gan izrieto no zemākā līmeņa atsaistītās arhitektūras:

- Protokola un glabāšanas izpildes atsaistīšana:

  Objekta glabāšana, izplatīto darījumu atslēgu–vērtību slānis, indeksi, pilnteksta meklēšana, kā arī vispārīgie SQL vaicājumu plānotāji un izpildītāji ir pilnībā atsaistīti no konkrētā datubāzes protokola.

  Lai pievienotu jaunu datubāzes protokolu, jāīsteno tikai attiecīgais tīkla protokols un sintakses dialektu atbilstības slānis; pārējais, jau pārbaudītais glabāšanas un izpildes kodols tiek izmantots tieši.

- Vienota daudzuzņēmēju arhitektūra un atslēgu telpas izolācija:

  Tīkla klausīšanās, organizāciju izolācija, tiesību pārbaude un reāllaika resursu izmantošanas uzskaitē jau no paša sākuma ir abstrahētas atbilstoši dzinīša tipam; dažādi protokoli glabā datus ar neatkarīgiem atslēgu telpas prefiksiem, tādēļ tie neietekmē viens otru.

  Nākotnē, ieviešot vairākus datubāzu protokolus, joprojām būs jāuztur tikai viens glabāšanas klasteris un viena uzturēšanas sistēma, nevis katram datubāzes veidam atsevišķi jānodrošina izvietošana un dublēšana.

## Nākamais solis

- [Funkciju izpildlaiks un papildu pakalpojumi](./runtime.md): uzziniet par bezservera funkcijām vienā procesā, grafiskajiem uzdevumiem un vietņu aizmugures infrastruktūru.
- [PostgreSQL aktivizēšana un tiesības](../pg/provision.md): izveidojiet organizāciju, datubāzi, lomu un aktivizējiet iebūvētos papildinājumus.
- [Savienošana un ikdienas lietošana](../pg/usage.md): izmantojiet `psql`, valodu draiverus, vektoru meklēšanu, grafiskos uzdevumus un rēķinu pārbaudi.
- [Tiešsaistes klasteris](../deploy/cluster.md): izvietojiet trīs mezglu augstas pieejamības klasteri vai atsevišķa aprēķina un glabāšanas klasteri.
