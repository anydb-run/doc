<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Noklikšķiniet, lai izmēģinātu AnyDB sadalīto datubāzi" />
    </picture>
  </a>
</p>

# AnyDB

Mākslīgā intelekta ērā galvenie datubāzu lietotāji pakāpeniski pāriet no cilvēka uz inteliģentiem aģentiem.

Viena saruna, viens uzdevums, viena lietojumprogrammas ģenerēšana — datubāzes tiek izveidotas jebkurā laikā un vietā, nepārtraukti pieaugot to skaits.

Šis jauns neierobežotu datubāzu modelis tieši sabruka tradicionālo datubāzu arhitektūru:

- Neizturama masu mikrodatabāzu slodze:

  Tradicionālās datubāzes katram instancei piešķir procesus, kopīgo atmiņu un savienojumu krājtuvus, un pat tukšgājienā tās ieņem lielu atmiņas apjomu.

  Kad mikrodatabāzes tiek radītas jebkurā brīdī un ilgstoši atrodas gaidstāvvietā, ne aparatūra, ne izmaksas vairs nesanāk.

- Operatīvās uzturēšanas sarežģītība ir augsta:

  Kad attīstības izmaksas nemainīgi samazinās, «viens teikums — viena tīmlapa» kļūst par standarta praksi.

  Vides izveidošana un atsevišķo atslau konfigūrešana inteliģentiem aģentiem kļūst par jaunu operatīvās uzturēšanas izmaksu.

  Datubāzes, objektu glabātava, domēni, sertifikāti, e-pasts un planētie uzdevumi, un tā tālāk, un tā tālāk.

  Daudzas pakalpojumu kopa strādā katra pa sev, un uzturēšanas izmaksas ir augstas.

- Izpēles iespējas ir ierobežotas:

  Piedāvājumi, piemēram, [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/), balstās uz SQLite un objektu glabātavu — sākumā ir viegli, taču vienas datubāzes tilpuma limits ir tikai 10 GB, un rakstīšana ir ierobežota ar vienpunkta secību.

  Lai tikai kāda nejauši izveidota lietojumprogramma sāk pēkšņi saņemt lielu trafiku vai dati strauji pieaug — ļoti drīz tiks saskarts ar kapacitātes un caurlaidspējas arhitektūras griestiem.

Jaunā laikmetā ir vajadzīga jauna arhitektūra.

AnyDB tika radīta tieši šim mērķim, būvēta no nulles, balstoties uz Rust.

## Tehniskā arhitektūra

AnyDB = objektu glabātava + datubāze + serverless funkciju izpildes vide + planētie uzdevumi + e-pasta servers + sertifikātu automātiska pieprasīšana + domēnu rezolūcija + …

### Objektu glabātavas slānis

Objektu glabātavas slānis ir visa sistēmas persistējamās datu pamats. Tā izmanto vienalgas mezglu arhitektūru, spēj veidot konsensu bez ārēju pakalpojumu atkarības, uzglabā datus, izmantojot kļūdu dzēšanas kodus un caurspēcīgu hierarhisko kompresi, un atbalsta tiešsaistes karšo paplašināšanu bez servisa pārtraukuma.

#### S3 protola saderība

- Standarta saskarne darbā no kastes:

  Ārpuses saskarne nativi saderīga ar S3 protolu; atbalsta parakstu autentifikāciju, fragmentētu augšupielādi, versiju kontroli, servera puses šifrēšanu, piekļuves politiku, starpdoma konfigurāciju un automātisku dzīves cikla beigu tīrīšanu.

  Esošie S3 klienti un rīki dažādās programmēšanas valodās var tikt tieši pieslēgti bez izmaiņām.

- Lielo un mazo objektu vienota optimizācija:

  Mazi objekti pirms rakstīšanas tiek automātiski sapakototi un apvienoti, lai novērstu masu mazo failu indeksa pārpilnību; lieli objekti izmanto straumes rakstīšanu un lasīšanu, nevis visu failu tiek kešots atmiņā.

  Glabātavu un objektu metadati izmanto sadalīto atslēgu-vērtību slāni, bet faktiskie datu bloki tieši tiek rakstīti objektu glabātavas slānī.

#### Kļūdu dzēšanas kodu glabāšana

- Atkarībā no klastera lieluma konfigūre tiek pielāgota pēc nepieciešamības:

  Kļūdu dzēšanas kods sadala datus `K` datu blokos un aprēķina `M` validācijas blokus — kopā `K+M` fragmenti, kas tiek izkliedēti uz dažādiem mezgliem vai cietdatnēm.

  Neatkarīgi no tā, vai bojājas datu bloki vai validācijas bloki, tiklīdz vienlaikus bojājas ne vairāk par `M` fragmentiem, no atlikušajiem jebkuriem `K` fragmentiem var pilnībā atjaunot oriģinālos datus.

  Piemēram, `2+1` — kopā 3 fragmenti; bojājot jebkuru 1 fragmentu, no atlikušajiem 2 var atjaunot. `4+2` — kopā 6 fragmenti; bojājot vienlaikus jebkuru 2 fragmentus, joprojām pilnībā atjauno.

  Viena mezgla noklusējums ir tieša rakstīšana (`1+0`) bez papildu rezerves.

  Jo lielāks klasters, jo validācijas bloki tiek sadalīti starp vairākiem datu blokiem, un vienības efektīvās glabāšanas izmaksas ir zemākas.

  3 mezglu mazam klasteram var iestatīt `2+1` — nepieciešami tikai 1,5× vietas, par 50% ietaupot cietdatnes salīdzinājumā ar trīs rezerves kopijām; 6 un vairāk disku klasteram var iestatīt `4+2` — ar tām pašām 1,5× vietām vienlaikus pacieš divu disku bojājumus; 10 un vairāk disku liels klasters var iestatīt `8+2` vai `16+4` — nepieciešami tikai 1,25× vietas, par 58% un vairāk ietaupot cietdatnes salīdzinājumā ar trīs rezerves kopijām.

- Lento disku apbraukšana un paralēla lasīšana:

  Sistēma reāllaikā seko katras cietdatnes veselības stāvoklim, un saskaroties ar lēnu vai bojātu disku, to automātiski apbrauk.

  Lasot, dati tiek saņemti paralēli no vairākiem diskuiem — tiklīdz ir savākti `K` fragmenti, pilnīgie dati tiek nekavējoties atjaunoti, un neviens lēns disks neiekļauj kopējo atbildes laiku.

- Fona pašdziedēšanās un automātiskā ceļošana:

  Fonā regulāri notiek bojātu vai trūkstošo datu fragmentu pārbaude un atjaunošana.

  Kad tiek konstatēta intensīva tiešsaistes lasīšana-rakstīšana, pašdziedēšanās uzdevumi automātiski samazā ātrumu, atbrīvojot joslas platumu, nepaņemot biznesa joslas platumu.

#### Hierarhiska caurspēcīga kompresija

- Karšo, silto un vēso datu šķirojuma kompresija:

  Pamata slānī integrēta tīra Rust realizācijas `mzstd` (Zstandard) un LZ4.

  Karšie dati izmanto ātrāko kompresi, saglabājot zemu latenci; siltie un vējie dati izmanto augstāku kompresijas koeficientu `mzstd` ar kopīgu vārdnīcu atbalstu; datubāzes ierakstiem, JSON, žurnāliem un tekstam parasti var papildus ietaupīt 50–75% vietas.

- Automātiska nekompresējamu datu apbraukšana:

  Automātiski atpazīst JPEG, PNG, WebP, MP4, GZIP un citus jau kompresētus formātus, kā arī šifrētus augstas entropijas datus — ja kompresija nespēj samazināt izmēru, dati tiek rakstīti nemainīti, neiztērējot CPU; arī tad, ja kompresijas ieguvums ir niecīgs, automātiski tiek saglabāts oriģināls teksts.

- Savienošanas ietaupījumi:

  Kopā ar kļūdu dzēšanas kodu un caurspēcīgo kompresi, salīdzinājumā ar tradicionālo nekompresētu trīskopiju shēmu, parastu teksta un strukturēto datu cietdatņu lietošana parasti var tikt samazināta līdz ceturtdaļai–astoņdaļai.

#### Tiešsaistes karšā paplašināšana un elegantā noņemšana

- Jauna poola tiešsaistes pakāpšana (piemēram, no `2+1` uz `8+2`):

  Esošo glabātavu poolu `K+M` diskos ir nobloķēts — paplašināšanai nav nepieciešams izdzēst vecos diskus un pārrēķināt datus.

  Klasteram, paplašinoties no mazāka mēroga, vajag tikai pieslēgt jaunās mašīnas kā jaunu poolu ar lielāku proporciju (piemēram, `8+2`); sistēma, pirms atomāras tiešsaistes, pārbauda, vai visi jaunie mezgli ir tiešsaistē, vai disku skaits atbilst un vai adresēs nav konfliktu — viss bez servisa pārtraukuma.

  Katrs mezgls fonā nepārtraukti apskata klastera topoloģijas izmaiņas — mezglu pievienošanas, noņemšanas vai adreses maiņas gadījumā savienojumi tiek automātiski silti atsviezināti bez pakalpojuma restartēšanas.

- Svaru balstīta jaunu datu virzīšana:

  Katram poolam rakstīšanas svaru var neatkarīgi regulēt. Jaunam poolam tiešsaistē, svaru palielinot, jauni dati automātiski virzās uz vietas taupīgāko jauno poolu, bet vecie dati paliek iepriekšējam poolam, kur tos var lasīt kā parasti.

- Ātruma ierobežota iztukšošana un veco poolu droša noņemšana:

  Nepieciešamībai noņemt veco `2+1` poolu vai aizstāt vecās mašīnas, veco poola svaru noliek uz 0, un tas ienāk iztukšošanas stāvoklī.

  Fonā ar ātruma ierobežojumu vecie dati tiek pārcelti uz jauno poolu, ar atbalstu turpināšanai pēc pārtraukuma un satura validācijai; pēc indeksa pārslēgšanas vecie dati tiek dzēsti; saskaroties ar paralēlu rakstīšanu, sistēma automātiski atkāpjas — pēc pārlases droši noņem veco poolu vai atbrīvo vecās mašīnas.

#### Konsensa protokols un saskaņots maršrutējums

- QuePaxa liecinieku konsenss:

  Balstoties uz paša izstrādāto [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), tiek pārvaldīti klastera locekļi, fragmentu piederība un primārā/stāvja pārlēšana, neatkarīgi no atsevišķa metadatu klastera.

  Normālos apstākļos viena tīkla ietvēršana pietiek, lai apstiprinātu commit; tīkla traucējumu vai mezgla kļūdu gadījumā automātiski notiek konverģences pārlēšana, lai novērstu smadzeņu skaldīšanu.

- MementoHash saskaņots maršrutējums:

  Balstoties uz [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), fragmenti tiek vienmērīgi karteoti uz dažādiem mezgliem, nebūt nekādi nav nepieciešami smagi virtuālo mezglu gredzeni.

  Jauna mezgla pievienošanas vai noņemšanas gadījumā tiek pārcelti tikai tieši ietekmētie daži dati, izvairīšanās no visa klastera datu liela pārvirzīšanas pie paplašināšanas.

#### Lokālais katalogs un Linux neapstrādātas datnes tieššs rakstīšana

Attīstībai un vieglajai izplatīšanai tieši lasa un raksta lokālajā katalogā — darbojas tieši no kastes.

Linux ražošanas klasteris var tieši pārņemt neapstrādātus cietos diskus, apejot failu sistēmu un samazinot papildu slodzi.

### Relāciju datubāzu slānis

Virs objektu glabāšanas slāņa tiek izveidota izplatīta relāciju datubāze, kas vietēji saderīga ar PostgreSQL un apvieno viena mezgla vieglumu ar horizontālas mērogošanas iespējām.

#### Saderība ar PostgreSQL

- Vietējā protokola un ekosistēmas saderība:

  Tieša saderība ar PostgreSQL virknes protokolu — ar `psql` un esošajiem dažādu valodu draiveriem var bez traucējumiem izveidot savienojumu, nemainot lietojumprogrammas kodu.

  Atbalstīti pilnīgi darījumi, vaicājumu optimizācija, tabulu modifikācija tiešsaistē un loģiskā replikācija; papildus darbībai kā neatkarīgai galvenajai datubāzei to var izmantot arī, abonējot esošo PostgreSQL loģiskās replikācijas plūsmu dublējumkopiju izveidei, tikai lasāmas slodzes sadalei vai nevainojamai migrācijai.

- Gatavi lietotnei iebūvētie spraudņi:

  Mēs Rust valodā no jauna uzrakstījām šādus bieži izmantotos PostgreSQL spraudņus un iebūvējām tos tieši dzinī — nav jāinstalē ārējās dinamiskās bibliotēkas, pietiek izpildīt `CREATE EXTENSION`, lai tos aktivizētu:

  - [pgvector](https://github.com/pgvector/pgvector): vektoru glabāšana un līdzības meklēšana, ko izmanto viedpārstāvju atmiņai un semantiskajai meklēšanai.
  - [pg_cron](https://github.com/citusdata/pg_cron): datubāzē iebūvēti plānoti uzdevumi, kas ar standarta Cron sintaksi periodiski izpilda SQL.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): teksta aptuvenā saskaņošana un līdzības meklēšana, pamatojoties
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html)：Bieži izmantotas šifrēšanas un atšifrēšanas funkcijas, piemēram, hašēšana, šifrēšana un parolu kopsavilkums.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html)：Ģenerē globāli unikālus identifikatorus (UUID) vairākos standarta formātos.
  - [citext](https://www.postgresql.org/docs/current/citext.html)：Reģistrneaizjūtīgs virkņu tips, ko bieži izmanto e-pasta adresēm un lietotājvārdiem.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html)：Noņem diakritiskās zīmes no daudzu valodu rakstzīmēm, lai atvieglotu vienotu meklēšanu.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html)：Aprēķina virkņu rediģēšanas attālumu un izrunas līdzību.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html)：Uzglabā vieglu atslēgu un vērtību kolekciju vienā kolonnā.

  Turklāt dzinējs natīvi atbalsta pilnteksta meklēšanu ķīniešu un daudzos citos valodas, kā arī nodrošina natīvu C paplašinājumu saderības slāni, ļaujot pēc vajadzības ielādēt ārējos PostgreSQL spraudņus.

#### Atslēgu un vērtību dzinējs, kas uzbūvēts uz objekta glabātavas

- Sadalīts dzinējs, kas paredzēts objekta glabātavai (sk. [SlateDB](https://github.com/slatedb/slatedb)):

  Tradicionālās datubāzes tabulas un indeksus tieši ieraksta kā lokālus failus, tādēļ tās ierobežo viena mezgla krātuves apjoms un failu rokturu skaits.

  AnyDB, iedvesmojoties no [SlateDB](https://github.com/slatedb/slatedb) pieejas, tieši uzbūvē sadalītu LSM dzinēju uz objekta glabātavas slāņa: ieraksti vispirms tiek fiksēti priekšrakstīšanas žurnālā, bet pēc datu iztukšošanas diskā izveidojas nemainīgi sakārtoti datu faili un versiju saraksti, kas visi tiek saglabāti objekta glabātavas slānī.

  Salīdzinājumā ar tradicionālām sadalītām datubāzēm ar trim datu kopijām (katra no trim kopijām tiek atsevišķi un atkārtoti apvienota), tieša izvietošana objekta glabātavas slānī no paša sākuma nodrošina izceļošanas kodu un caurredzamas saspiešanas priekšrocības, samazinot diska aizņemto telpu par vairāk nekā pusi un novēršot papildu ierakstīšanas un skaitļošanas resursu izšķērdēšanu, ko rada vairāku kopiju atkārtota apvienošana.

  Fona datu failu apvienošana un atkritumu savākšana jāveic tikai vienreiz; to var arī nodot neatkarīgam procesam `anydb-compactd`, kas tiek ievietots uz lētiem mezgliem un strādā asinhroni, neaizņemot tiešsaistes vaicājumiem paredzēto CPU un diska joslas platumu.

- Objekta glabātavas un datubāzes dzinēja integrācija novērš attālinātu izsaukumu izmaksas:

  Tirgū izplatītajos risinājumos „datubāze kopā ar mākoņa objekta glabātuvi" ikreiz, kad žurnāls tiek ierakstīts diskā vai aukstie dati tiek atgūti no glabātavas, ir jāizmanto HTTPS izsaukums ārējam S3 pakalpojumam — cauri domēna vārda atrašanai, šifrēšanas sasaistei, paraksta autentifikācijai un vārtejas tālākpārdošanai; viens pieprasījums parasti aizņem no 10 līdz 50 milisekundēm, bet garās astes gadījumos sasniedz pat 50–150 milisekundes un vairāk, savukārt bieži ieraksti rada arī ievērojamus saskarnes izsaukumu rēķinus.

  AnyDB apvieno objekta glabātavu un datubāzes dzinēju vienā sistēmā, pilnībā apejot ārējā S3 vārtejas kanālu:

  Uz viena mezgla vai mezgla ar apvienotu skaitļošanu un krātuvi datubāzes dzinējs viena procesa ietvaros tieši izsauc objekta glabātavas slāni, bez nekādām tīkla serializācijas izmaksām, tieši izmantojot lokālo NVMe lasīšanu un rakstīšanu; viena turp un atpakaļ ceļa ilgums ir aptuveni 0,1–0,5 milisekundes.

  Daudzmezglu klasterī, pat veicot lasīšanu un rakstīšanu starp dažādiem mezgliem, mezgli savstarpēji sazinās tieši ar vieglu QUIC bināro ilglaicīgo savienojumu (iekšējā tīklā pēc noklusējuma tiek izmantota nešifrēta tiešā pārraide ar CRC32C pārbaudi, bet pār publisko tīklu pēc vajadzības tiek iespējota abpusēja TLS šifrēšana un autentifikācija); lokālajā tīklā viena turp un atpakaļ ceļa ilgums parasti ir 0,5–2 milisekundes.

  Kopējā novērtējumā, salīdzinājumā ar arhitektūru, kurā izmantota ārēja mākoņa objekta glabātava, AnyDB abos galvenajos ceļos — transakciju žurnāla sinhronizētajā ierakstīšanā diskā un auksto vaicājumu datu atgūšanā no glabātavas — parasti spēj samazināt aizturi 10 līdz 50 reizes (no vairākiem desmitiem milisekundēm līdz zem milisekundes vai 1–2 milisekundēm), vienlaikus pilnībā novēršot ārējās objekta glabātavas maksas par katru pieprasījumu.

  8 kodolu YCSB etalona testā SQL punktveida vaicājumu mediānas aizture bija aptuveni 0,13 milisekundes, savukārt jauktas lasīšanas un rakstīšanas slodzes mediānas aizture — aptuveni 0,86 milisekundes; kopējā atbilde ir tuva lokālas datubāzes līmenim.

#### Divlīmeņu jauktā kešatmiņa un aukstā lasīšana pēc vajadzības

- Divlīmeņu jauktā kešatmiņa — operatīvā atmiņa kopā ar lokālo disku (sk. [foyer](https://github.com/foyer-rs/foyer)):

  Lai apvienotu objekta glabātavas zemo cenu un neierobežoto ietilpību ar lokālas datubāzes zemo aizturi, dzinējs, iedvesmojoties no [foyer](https://github.com/foyer-rs/foyer), īstenoja bezbloķēšanas divlīmeņu jaukto kešatmiņu katram kodolam.

  Pirmajā līmenī tiek izmantota operatīvajā atmiņā esošā `S3-FIFO` kešatmiņa, otrajā — lokālā NVMe zonas diska kešatmiņa; frekvences filtrs nodrošina, ka diskā tiek saglabāti tikai atkārtoti piekļūstamie karstie datu bloki, nepieļaujot, ka reti veiktas lielu tabulu skenēšanas operācijas iztukšo karsto kešatmiņu.

  Vienlaicīgi piekļūšanas pieprasījumi vienam un tam pašam datu blokam tiek automātiski apvienoti un novērsti no dublēšanās, tādējādi nepieļaujot kešatmiņas sabrukumu, ko izraisa karsto datu zudums.

- Sīkgraudaina aukstā lasīšana pēc vajadzības:

  Aukstā vaicājuma trāpījuma trūkuma gadījumā kešatmiņā nav nepieciešams lejupielādēt visu datu failu.

  Punktveida vaicājumos tiek precīzi iegūta vajadzīgā daļa pēc noklusējuma 16 KB lieliem datu blokiem (izmērs pielāgojams diapazonā no 4 KB līdz 64 KB); pirmreizēji lasot aukstā faila beigas, indekss un filtri tiek vienlaikus atgūti, apvienojot 64 KB lielus blokus.

  Diapazona skenēšana automātiski apvieno blakus esošos blokus nepārtraiktos lasīšanas blokos līdz 1 MB apjomam, vienlaikus optimizējot aukstās palaišanas aizturi un secīgo caurlaides spēju.

#### Stāvokli neuzglabājošas skaitļošanas un noturības garantijas

- Skaitļošanas slānis neuzglabā stāvokli, tāpēc to var jebkurā brīdī paplašināt vai sašaurināt, un mezglu atteices nerada papildu slogu:

  SQL vārteja, kas atbild par savienojumiem un vaicājumu izpildi, pilnībā neuzglabā stāvokli un lokāli neglabā nekādus noturīgus datus, tādēļ mezglu skaitu var jebkurā brīdī palielināt vai samazināt atbilstoši slodzei.

  Atslēgu–vērtību skaitļošanas mezgli, kas apstrādā fragmentu lasīšanu un rakstīšanu, arī nebalstās uz lokālajiem diskiem kā autoritatīvo datu glabātavu: atmiņas rakstīšanas buferi un divu līmeņu kešatmiņas ir tikai ātrdarbības slāņi, kurus var jebkurā brīdī izmest; mezgls piekļūst fragmentam tikai izmantojot ekskluzīvas tiesības ar nomas termiņu.

  Ja jebkurš skaitļošanas mezgls negaidīti zaudē barošanu, tiek izbeigts vai tieši noņemts no tīkla, nav nepieciešama ne manuāla atjaunošana, ne lokālā diska satura kopēšana.

  Kad vecā mezgla nomas termiņš beidzas (pēc noklusējuma pēc 15 sekundēm, taču to var konfigurēt) vai tas apzināti pārtrauc darbību un pabeidz nodošanu, pārējie klastera mezgli automātiski pārņem fragmentu: vispirms objektu glabātavas slānī atomāri palielina laikmeta numuru, izveidojot šķērsli, un nekavējoties noraida vecā mezgla iespējamos aizkavētos rakstījumus, lai novērstu smadzeņu šķelšanos; pēc tam no objektu glabātavas tiek nolasīts jaunākais saraksts un atkārtoti izpildīti vēl uz disku neierakstītie žurnāli, ļaujot ātri atjaunot pakalpojumu.

- Noturības garantijas (pilnībā apstiprinātu darījumu zudumu nav):

  Visi relāciju datubāzes darījumu apstiprinājumi — neatkarīgi no tā, vai tie skar vienu fragmentu vai vairākus — obligāti iziet caur sinhronizētas grupas apstiprināšanas ceļu: vairāku paralēlu darījumu iepriekš rakstītos žurnālus apvieno partijās, un tikai pēc to noturīgas ierakstīšanas objektu glabātavas slānī un apstiprinājuma saņemšanas klientam tiek atgriezts veiksmīgas apstiprināšanas paziņojums.

  Daudzmezglu klasterī žurnāli tiek dublēti vairākos mašīnu līmeņa diskos; tiklīdz klients saņem veiksmīgu `COMMIT` paziņojumu, pilnībā apstiprinātie dati nekad netiek zaudēti pat tad, ja skaitļošanas mezgls nākamajā milisekundē zaudē barošanu (datu zudumu nav), savukārt vēl neapstiprinātie darījumi pēc kļūdas atjaunošanas tiek automātiski atcelti.

  Zemākā līmeņa atslēgu–vērtību dzinītis nodrošina arī izvēles iespējamu asinhronu masveida ierakstīšanu diskā, ko var pēc vajadzības izmantot kešatmiņas scenārijos, kuros pieļaujama datu zuduma īsa laika loga apmaiņā pret maksimālu caurlaides spēju; standarta SQL darījumi pēc noklusējuma stingri garantē sinhronu ierakstīšanu diskā.

#### Izplatīto darījumu realizācija

- Decentralizēta laika nodrošināšana un vairāku versiju momentuzņēmumi:

  AnyDB nebalstās uz neatkarīgu centralizētu laika serveri, tādējādi novēršot centralizēta mezgla veidotu šauro vietu un papildu turp-atpakaļ darbības, kas nepieciešamas laika zīmju iegūšanai starp mezgliem.

  Katrs mezgls izmanto hibrīdo loģisko pulksteni (HLC), lai ģenerētu globāli monotoni augošus versiju laika zīmus; visi dati tiek glabāti vairākās versijās, izmantojot atslēgu un laika zīmju kombināciju, un lasīšanas vaicājumi tieši nolasa atbilstošo momentuzņēmuma versiju, tādēļ lasīšana un rakstīšana nebloķē viena otru.

- Lokālie rakstīšanas buferi un vieglie saglabāšanas punkti:

  Darījuma izpildes laikā veiktie grozījumi vispirms tiek buferēti lokālajā pārklājuma slānī un pirms apstiprināšanas netiek ieviesti zemāk esošajā glabātavā.

  Iegultie `SAVEPOINT` un daļēja atcelšana atceļ tikai atslēgas, ko modificējis pats apakšdarījums; izmaksas ir proporcionālas apakšdarījuma veiktajām izmaiņām, tādēļ šis risinājums ir piemērots sarežģītai biznesa loģikai un kļūdu apstrādei.

- Ātrais ceļš bez koordinācijas vienā fragmentā:

  Lielākajai daļai darījumu, kas skar tikai vienu datubāzi vai vienu fragmentu, nav nepieciešams sākt sarežģītu divu fāžu apstiprināšanu.

  Ja apstiprināšanas brīdī visi grozījumi ietilpst vienā fragmentā, dzinītis fragmenta iekšienē secīgi pārbauda rakstīšanas konfliktus un priekšnosacījumus; pēc vienas sinhronizētas grupas apstiprināšanas un ierakstīšanas žurnālā izmaiņas kļūst atomāri spēkā, neradot papildu darījuma stāvokļa ierakstus vai starpmezglu koordinācijas izmaksas.

- Divu fāžu apstiprināšana pēc vajadzības vairākos fragmentos:

  Ja darījums vienlaikus modificē vairākus fragmentus, tas automātiski pāriet uz divu fāžu apstiprināšanu, kurā primārā atslēga kalpo kā vienīgais atomārais apstiprināšanas punkts:

  Pirmajā fāzē (sagatavošana) visos iesaistītajos fragmentos paralēli tiek ierakstīti noturīgi nodomu slēdzeni (norādot primārās atslēgas atrašanās vietu un derīguma termiņu) un gaidošie ieraksti, kuri tiek sinhroni ierakstīti diskā; ja kādā fragmentā tiek konstatēts konflikts, process nekavējoties tiek pārtraukts un nodomu slēdzeni tiek iztīrīti.

  Otrajā fāzē (atomāra apstiprināšana pēc primārās atslēgas) fragmentā, kurā atrodas primārā atslēga, tiek ierakstīts apstiprinātais stāvoklis un apstiprināšanas laika zīme, kas sinhroni tiek ierakstīta diskā. Tiklīdz šis solis ir pabeigts, viss izplatītais darījums kļūst atomāri spēkā; pat ja koordinācijas mezgls tajā brīdī sabrūk, vēlāk saņemtie vaicājumi, kas konstatē atlikušos nodomu slēdzenes, automātiski pārbaudīs primārās atslēgas stāvokli, turpinot apstiprināšanu vai iztīrot beigu termiņu pārsniegušās slēdzenes.

  Trešajā fāzē (spēkā stāšanās pārējos fragmentos) nodomu slēdzenes pārējos iesaistītajos fragmentos paralēli tiek pārveidotas par oficiālajām datu versijām un slēdzeņu ieraksti tiek iztīrīti.

- Pilnīga izolācijas līmeņa un pesimistiskās rindu slēdzenes:

  Sistēma natīvi atbalsta PostgreSQL standartus `READ COMMITTED` (pēc noklusējuma; ikviens vaicājums nolasa jaunāko apstiprināto momentuzņēmumu), `REPEATABLE READ` (darījuma līmeņa momentuzņēmumu izolācija) un izplatīto `SERIALIZABLE` (apstiprināšanas laikā tiek pārbaudīts lasīšanas kopums un predikatu laikmets, lai novērstu rakstīšanas nobīdi).

  Tiek atbalstītas arī pesimistiskās rindu slēdzenes `SELECT ... FOR UPDATE` un `FOR SHARE`; ja notiek intensīva konkurence par karstas rindas atjaunināšanu, vaicājumi tiek automātiski iekārtoti rindā, lai iegūtu slēdzeni, tādējādi izvairoties no optimistiskās atkārtotās izpildes bezjēdzīgām darbībām.

#### Neierobežotas datubāzes un neierobežotas tabulas

Standarta PostgreSQL gadījumā katra jauna datubāzes vai tabulas izveide nozīmē jauna direktorija un vairāku fizisko failu izveidi failu sistēmā, kā arī sistēmas katalogu kopēšanu; tas aizņem vairākus megabaitus diska vietas un ievērojamu pastāvīgās atmiņas apjomu un failu descriptorus, un desmitiem tūkstošu šādu objektu var novest mezglu līdz sabrukumam.

AnyDB gadījumā katra organizācija, datubāze un tabula ir tikai viegls numurēts prefikss vienotā, sakārtotā atslēgu telpā; visi rindu dati, indeksi un sistēmas katalogi tiek glabāti vienotā atslēgu–vērtību kodējumā.

Datubāzes un tabulas izveide nerada fiziskus failus, neatvēl neatkarīgus procesus vai fiksētus atmiņas pulkus: jaunas tukšas organizācijas vai datubāzes izveide diskā pievieno tikai aptuveni 1 KB metadatu; jaunas tukšas tabulas izveide pievieno vien dažus simtus baitu tabulas struktūras metadatu.

Izpildlaikā metadati un datu bloki tiek ielādēti pēc vajadzības, bet neizmantotie tiek automātiski izmesti. Pat ja klasterī atrodas miljoniem ilgstoši neaktivizētu datubāžu un tabulu, ko izveidojuši intelligentie aģenti, bez pieprasījumiem to atmiņas patēriņš ir gandrīz nulle; parādoties pieprasījumam, sistēma reaģē nekavējoties, bet biznesa slodzes strauja pieauguma gadījumā tas pats zemākā līmeņa fragmentēšanas mehānisms automātiski paplašina sistēmu horizontāli.

#### Tālākās attīstības plāni

Nākamajā posmā uz tās pašas pamatnes tiks paplašināts Valkey, MariaDB un Oracle protokolu atbalsts.

Šis nav vienkārši vairāku datubāžu ievietošana vienā procesā, bet gan izrieto no zemākā līmeņa atsaistīta arhitektūras:

- Protokolu un glabāšanas izpildes atsaistīšana:

  Objektu glabātava, izplatīto darījumu atslēgu–vērtību slānis, indeksi, pilnteksta meklēšana, kā arī vispārīgie SQL vaicājumu plānotāji un izpildītāji ir pilnībā atsaistīti no konkrētās datubāzes protokola.

  Lai pievienotu jaunu datubāzes protokolu, nepieciešams īstenot tikai atbilstošo tīkla protokolu un sintakses dialekta pielāgojumu, vienlaikus tieši izmantojot jau pārbaudīto glabāšanas un izpildes kodola daļu.

- Vienota daudzīrnieku izolācija un atslēgu telpas nodalījums:

  Tīkla klausīšanās, organizāciju izolācija, tiesību pārbaude un reāllaika patēriņa uzskaita jau no pašiem izstrādes sākumiem ir abstrahētas atbilstoši dzinīša tipam; dažādi protokoli glabā datus, izmantojot neatkarīgus atslēgu telpas prefiksus, tādēļ tie neietekmē cits citu.

  Nākotnē, ieviešot vairākus datubāzes protokolus, joprojām būs nepieciešams uzturēt tikai vienu glabāšanas klasteri un vienu ekspluatācijas sistēmu, nevis katram datubāzes tipam nodrošināt atsevišķu izvietošanu un dublēšanu.

### Bezserveru funkciju izpildlaika slānis

Sistēma integrē Cloudflare atvērtā pirmkoda dzinīti [workerd](https://github.com/cloudflare/workerd) kā bezserveru funkciju izpildlaiku, ļaujot tieši izpildīt JavaScript un WebAssembly kodu, lai intelligentie aģenti un izstrādātāji varētu ievietot biznesa loģiku blakus datiem.

- Tieša piekļuve datubāzei, objektu glabātavai un e-pastam vienā procesā:

  Funkcijas darbojas vienā AnyDB pakalpojumu sistēmā, un, izmantojot iebūvētos saites, tās var tieši piekļūt attiecīgās organizācijas datubāzei (tikai lasīšanai vai lasīšanai un rakstīšanai), objektu glabātavas tvertnēm un e-pasta sūtīšanas iespējām.

  Biznesa kods vairs nav jāveido no ārēji savienojuma virknēm un dažādu trešo pušu saskarnes atslēgām, un tas izvairās arī no papildu aiztures, ko rada ārējo tīklu vārtejas.

  Tiek nodrošināta arī šifrēšanas atslēgu pārvaldība, standarta `fetch` vaicājumi un izejošo tīkla darbību politikas kontrole.

- Atomāra publicēšana un darījumu notikumu aktivizēšana:

  Koda pakotnes tiek publicētas un pārslēgtas atomāri, izmantojot versiju sarakstu, un izvietošanas laikā tiek automātiski sinhronizētas arī ar tām saistītās grafisko uzdevumu konfigurācijas.

  Iebūvētais notikumu aktivizēšanas mehānisms balstās uz datubāzes darījumu izsūtīšanas kastīti: vienlaikus ar datu ierakstīšanu datubāzē tajā pašā darījumā tiek reģistrēts aktivizēšanas notikums, tādējādi nodrošinot stingru datu apstiprināšanas un funkcijas aktivizēšanas saskaņotību; piegādes neveiksmes gadījumā mēģinājumi tiek automātiski atkārtoti ar eksponenciālu aizkavi.

- Daudzīrnieku izolācija un resursu aizsardzība:

  Izpildes vide darbojas V8 izolētajā smilšu kastē; vienlaicīgo instanču skaits tiek kontrolēts pēc kodola, un katras instances atmiņa (noklusējums 64 MB) un vienas izpildes laika ierobežojums (noklusējums 30 sekundes) tiek ierobežoti, lai neregulāri skripti neizraisītu mezgla sabrukumu.

### Plānoto uzdevumu slānis

Vienota plānošanas slānis, kas balstīts uz izplatītu atslēgvārdu–vērtību pamatu; viens dzinējs vienlaikus apkalpo gan datubāzes periodiskos uzdevumus, gan serverless funkciju plānoto aktivizēšanu, tāpēc nav nepieciešams atsevišķi ieviest ārēju plānošanas sistēmu.

- Saderība ar `pg_cron` un starppakalpojumu plānošana:

  Datubāzē iebūvēta saderība ar `pg_cron` 1.6; ar standarta SQL var pārvaldīt gan periodiskos, gan vienreizējos plānotos uzdevumus un pārbaudīt to izpildes vēsturi.

  Tas pats plānošanas dzinējs pēc plāna var tieši aktivizēt serverless funkcijas vai notikumu plūsmas — piemērots periodiskai datu tīrīšanai, regulārai pārskatu apkopošanai un aģentu plānotai aktivizēšanai.

- Izplatīta aizsardzība pret dubultu izpildi un pašatjaunošanās pēc kļūdām:

  Plānošanas stāvoklis tiek pastāvīgi saglabāts izplatītu atslēgvārdu–vērtību fragmentos; izpildes piešķiršanu nodrošina fragmentu laikmeta barjeras kopā ar uzdevumu nomu (noklusējums 30 sekundes).

  Katrs sasniedzis termiņu uzdevums vienā un tajā pašā brīdī tiek pieņemts tikai vienu reizi likumīgajā galvenajā mezglā; ja izpildes mezgls darbības laikā sabrūk, pēc nomas termiņa beigām to automātiski pārņem cits mezgls — uzdevums netiek ne izlaists, ne izpildīts atkārtoti.

- Notikumu izraisīta aktivizēšana un vienlaicības kontrole:

  Plānošanas cikls miega režīmā darbojas līdz agrākajam termiņa beigām un tiek aktivizēts, tiklīdz tiek pievienots jauns uzdevums vai mainās fragments, lai izvairītos no biežu tukšo aptauju CPU patēriņa; vienlaikus tiek ierobežots maksimālais vienlaicīgo darbību skaits vienā mašīnā, lai koncentrēta aktivizēšana neizraisītu apakšējo pakalpojumu sabrukumu.

### E-pasts, sertifikāti un domēnu vārdu risināšana

Paredzēts scenārijiem «ar vienu frāzi palaiž pilnīgu tīmekļa vietni»; iespējojot pēc vajadzības, tiek papildināta tīmekļa vietnes aizmugurē izmantotā tīkla un komunikācijas infrastruktūra, koplietojot vienu glabātuvi un vairāku nomnieku atļauju sistēmu:

- E-pasta pakalpojums: pēc vajadzības iespējojama ienākošo vēstuļu saņemšana un izejošo vēstuļu sūtīšana, kā arī integrācija ar serverless funkcijām e-pasta apstrādei.
- Sertifikātu automātiska iegūšana: centralizēta domēnu TLS sertifikātu pārbaude, glabāšana un izsniegšana, kas vienkāršo vairāku domēnu HTTPS uzturēšanu.
- Autoritatīva domēnu vārdu risināšana: iebūvēts UDP/TCP autoritatīvas domēnu vārdu risināšanas pakalpojums, kas kopā ar datubāzi un objektu glabātuvi nodrošina pilnīgu tīmekļa vietnes mitināšanu vienā vietā.

### Vairāku nomnieku pārvaldības slānis

Vienots vairāku nomnieku mehānisms aptver visus protokolus, ļaujot lielam organizāciju skaitam droši koplietot vienu klasteri.

- Viegla izolācija:

  Datu telpa un atļaujas tiek izolētas pēc organizācijas un datubāzes; neaktīvas organizācijas gandrīz neaizņem pastāvīgos pavedienus un atmiņu.

- Laika ierobežojumi un kvotas:

  Atbalstīti četrpakāpju laika ierobežojumi organizācijām, datubāzēm, lomām un sesijām, kā arī vienoti resursu kvotu ierobežojumi PostgreSQL un S3.

- Reāllaika uzskaita:

  Pēc organizācijas pastāvīgi tiek uzskaitīti aprēķinu, lasīšanas-rakstīšanas un glabāšanas patēriņi, lai tos varētu tieši integrēt ar rēķināšanu un izmaksu sadali.

### Kā slāņi tiek integrēti

Slāņošana nenozīmē vairāku mikropakalpojumu savstarpēju datu pārsūtīšanu. AnyDB ar diviem mehānismiem apvieno visas iespējas vienotā sistēmā.

- Tieša izsaukšana vienā procesā un pārmezglu pārslēgšanās bez redzamības:

  Vienas mašīnas ieviešanas gadījumā slāņi viena procesa ietvaros izsauc cits citu tieši, neradot tīkla serializācijas izmaksas.

  Iedalot sistēmu vairākās mašīnās, tas pats saskarnes saraksts automātiski pārslēdzas uz mezglu starpniecību ar QUIC tīkla izsaukumiem (iekšējā tīklā noklusējuma šifrēšana netiek izmantota + CRC32C pārbaude samazina izmaksas, bet starp publiskajiem tīkliem tiek aktivizēta abpusēja TLS šifrēšana un autentifikācija); augstākā līmeņa loģika nemainās.

- Moduļu izvēle pēc vajadzības un direktorija tipa lomu konfigurēšana:

  Serveris atbalsta moduļu izvēli kompilācijas laikā; darbības laikā atbilstošā `.nt` faila ievietošana konfigurācijas direktorijā nosaka šīs mašīnas lomu.

  Ar vienu un to pašu tēlu var palaist universālu viena mezgla instanci vai sadalīt sistēmu tīrās glabāšanas mezglos, konsensa liecinieku mezglos, fona apvienošanas mezglos vai bezstāvokļa protokola vārtos.

## Arhitektūras priekšrocības

### Lielas blīvuma mikrodatubāzes un ārkārtīgi zemi neaktivitātes izdevumi

- Viena kodola ārkārtīgi zema pamatīdesma:

  Pamatā izmantots pašu izstrādāts katra kodola viena pavediena izpildlaiks [hio](https://atomgit.com/anydb/hio); viena kodola pastāvīgais atmiņas patēriņš ir mazāks par 64 KB, un kodola iekšējā plānošana notiek bez slēdzenēm.

  11 dažādu platformu reālo mašīnu un 103 veiktspējas testu salīdzinājumā vidējais paātrinājums pret populāriem Rust asinhronajiem izpildlaikiem sasniedz ×1.4.

- Liels neaktīvo savienojumu skaits gandrīz neaizņem atmiņu:

  Linux testos 20 000 neaktīvo TCP savienojumu aizņēma tikai 311.2 KiB kaudzes atmiņas, kas nozīmē 15 baitus uz vienu savienojumu (sk. [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Ilgi neaktīvas sesijas automātiski tiek sažāvētas un ievietotas miega režīmā, bet neizmantotā fiziskā atmiņa tiek atgriezta operētājsistēmai.

- Neaktīvām mikrodatubāzēm nav pastāvīgu procesu:

  Organizācijas un datubāzes tiek viegli izolētas vienotā atslēgvārdu telpā; neaktīvām datubāzēm netiek piešķirti atsevišķi procesi vai fiksēti atmiņas resursi, tāpēc vienā mašīnā var mitināt lielu skaitu miega režīmā esošu datubāžu.

### Ievērojams glabāšanas izmaksu samazinājums

- Paritātes kodi kombinācijā ar pārredzamu saspiešanu:

  Paritātes kodi sākotnēji ietaupa 50 % līdz 58 % diska vietas salīdzinājumā ar tradicionālajām trim datu kopijām; papildus slāņveida pārredzama saspiešana ar `mzstd` un LZ4 samazina strukturētu un teksta datu faktisko diska aizņemtību līdz ceturtajai vai pat astotajai daļai no tradicionālo nesaspiesto trīs datu kopiju apjoma.

- Nav jāmaksā par ārējo objektu glabātuvi:

  Dati tiek glabāti tieši uz pašu disku, tāpēc nav jāmaksā par ārējās mākoņobjektu glabātuves pieprasījumiem un izejošā tīkla datplūsmu.

### Pārsniedz vienas datubāzes robežas un nodrošina vienmērīgu horizontālo paplašināšanu

- Ļoti viegls starts, un apjoma pieauguma gadījumā datubāzes nav jāpārvieto:

  Atšķirībā no risinājumiem, kuros viena datubāze ir ierobežota ar 10 GB un vienu rakstīšanas punktu, AnyDB pamatā izmanto izplatītu fragmentētu glabātuvi.

  Ātri izveidotas mikrodatubāzes, palielinoties datplūsmai, automātiski paplašinās pāri fragmentiem un mezgliem, bez nepieciešamības apturēt darbību, dalīt datubāzes vai migrēt starp dzinējiem.

- Fona apvienošanas un tiešsaistes vaicājumu atdalīšana:

  Datu apvienošanu un atgūšanu, kas intensīvi izmanto disku, var nodot atsevišķām, zemu izmaksu mašīnām, tādējādi saglabājot stabilu vaicājumu aizturi pat pie lielas vienlaicības.

### Viena pamatsistēma aptver visu kaudzi un samazina uzturēšanas izmaksas

- Beidziet salikt kopā vairākus ārējos pakalpojumus:

  Viens tēls vienoti nodrošina datubāzi (ieskaitot vektoru un pilnteksta meklēšanu), S3 objektu glabātuvi, kā arī pēc vajadzības iespējojamas domēnu vārdu risināšanas, sertifikātu automātiskas iegūšanas, e-pasta, plānoto uzdevumu un serverless funkciju izpildlaika iespējas.

  Vairs nav atkārtoti jākonfigurē atslēgas starp vairākiem desmitiem ārējo mākoņpakalpojumu; vienas organizācijas ietvaros var vienoti iestatīt autorizāciju, ierobežojumus un viena klikšķa atgūšanu.

- Iebūvēta aizsardzība un uzskaita pēc patēriņa:

  Četrpakāpju laika ierobežojumu kontrole, resursu kvotas un reāllaika patēriņa uzskaita aptver visus protokolus — tās ne tikai aptur nekontrolētus uzdevumus, bet arī ļauj tieši rēķināt izmaksas pēc faktiskā patēriņa.

## Vienas mašīnas izstrādes pamācība

Oficiālais tēls ir publicēts [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`); tas nodrošina Linux AMD64 un ARM64 arhitektūras un ir izveidots, izmantojot nepilnvarotu `distroless` bāzi.

Tēlā iebūvēti serveris `anydbd`, klients `anydb` un noklusējuma viena mezgla konfigurācija; palaišanas brīdī tiek aktivizēta objektu glabātuve, PostgreSQL, S3 vārti, kā arī pārvaldības un uzraudzības saskarnes.

### Palaišana ar vienu komandu

Ievelciet tēlu un palaidiet viena mezgla instanci ar pastāvīgo diska apjomu; paroli aizstājiet ar savu paroli:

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

Noklusējuma atklātās lokālās ostas ir šādas:

- `127.0.0.1:5432`: PostgreSQL protokola piekļuves punkts; noklusējuma lietotājvārds un datubāzes nosaukums ir `anydb`.
- `127.0.0.1:9000`: S3 objektu glabātuves piekļuves punkts; noklusējuma ir aktivizēta SigV4 paraksta pārbaude.
- `127.0.0.1:9187`: Uzturēšanas un pārvaldības piekļuves punkts, kas nodrošina `/livez` dzīvotspējas pārbaudi, `/healthz` gatavības pārbaudi un `/metrics` uzraudzības rādītājus.

Ja vēlaties datus tieši piesaistīt saimniekmašīnas direktorijai, ieteicams norādīt ar pašreizējo lietotāju atbilstošu `--user`, lai nepilnvarotais konteiners (noklusējuma UID `65532`) nesaņemtu nepietiekamas rakstīšanas atļaujas:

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

### Mezgla veselības stāvokļa pārbaude

Pārliecinieties par mezgla gatavību un apskatiet rādītāju izvadi:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Varat arī tieši palaist attēlā iebūvēto diagnostikas komandu, lai pārbaudītu PostgreSQL protokola kaudzi:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Izveidojiet savienojumu ar datubāzi un pārbaudiet noturīgo glabāšanu

Attēlā ir iekļauts klientrīks `anydb` — pat ja saimniekdatorā nav instalēts `psql`, varat tieši izveidot tabulas un izpildīt vaicājumus:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Ja vietējā datorā ir instalēts `psql` vai jebkuras valodas PostgreSQL draiveris, izveidojiet savienojumu standarta veidā:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Pārstartējiet konteineri un pārliecinieties, ka dati ir noturīgi saglabāti zemākā līmeņa objektu segmentu glabātavā:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Iepazīstieties ar vairāku organizāciju pārvaldību un S3 vārteju

Izmantojot iebūvēto klientrīku, izveidojiet organizāciju un apskatiet organizāciju sarakstu:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Pārbaudiet tā paša mezgla S3 vārtejas ostu. Anonīma piekļuve saknes ceļam atbilstoši S3 specifikācijai atgriezīs `403 AccessDenied`, kas apliecina, ka autentifikācijas ķēde darbojas:

```sh
curl -i http://127.0.0.1:9000/
```

Pēc piekļuves atslēgu izsniegšanas organizācijai jebkura S3 saderīga SDK vai komandrindas rīka galapunktu var norādīt uz `http://127.0.0.1:9000`, lai tajā pašā instancē lasītu un rakstītu objektus.

### Vietējās izstrādes vides orķestrēšana ar Compose

Ilgstošai vietējai izstrādei ieteicams izmantot `compose.yaml`, lai pārvaldītu paroles, datu toļs un veselības pārbaudes:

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

Palaidiet sistēmu un pagaidiet, līdz veselības pārbaude būs sekmīga:

```sh
docker compose up -d --wait
docker compose ps
```

Ja nepieciešama viena klikšķa orķestrēšana ar bezparoles tīmekļa konsoli (piem., pgAdmin 4, DbGate) vai vietēju PostgreSQL paraugvidi, varat tieši izmantot neatkarīgo [konteineru nodošanas repozitoriju](https://github.com/anydb-run/docker) (ķīniešu spogulis: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Klastera nodošanas pamācība

Pārejot no viena mezgla uz klasteri, nav jāmaina attēls vai jāievieš ārējas koordinācijas komponentes.

Katram saimniekdatoram tikai sagatavojiet [NestedText](https://nestedtext.org/) konfigurācijas direktoriju un piesaistiet to pie `/etc/anydb`, lai palaistu trīs mezglu augstās pieejamības klasteri vai tālāk sadalītu to atsevišķās skaitļošanas un glabāšanas arhitektūrās.

### Ostu un tīkla plānošana

Papildus ārēji pieejamajām ostām (`5432`, `9000`, `9187`) mezglu savstarpējai QUIC saziņai tiks izmantotas trīs secīgas UDP ostas, sākot no `peer_listen` (noklusējums: no `9200` līdz `9202`).

Pirms nodošanas atveriet šo UDP ostu grupu klastera iekšējā tīkla ugunsmūrī.

### Pirmais scenārijs: simetrisks trīs mezglu augstās pieejamības klasteris

Pieņemsim, ka trīs iekšējā tīkla saimniekdatori ir `10.0.0.1` (1. mezgls), `10.0.0.2` (2. mezgls) un `10.0.0.3` (3. mezgls). Tie kopā veido trīs kopiju liecinieku konsensa sistēmu un `2+1` izlīdzinošās kodēšanas objektu pulku, kas iztur viena mezgla atteici bez datu zuduma un pakalpojuma pārtraukuma.

1. mezglā izveidojiet konfigurācijas direktoriju `./conf` un ierakstiet tajā šādus četrus failus:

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

2. un 3. mezglā izmantojiet to pašu direktoriju, tikai failā `node.nt` mainiet `node_id` un `peer_listen` attiecīgi uz `2` / `10.0.0.2:9200` un `3` / `10.0.0.3:9200`.

Katrā no trim saimniekdatoriem piesaistiet vietējo konfigurācijas un datu direktoriju un palaidiet konteineri saimniekdatora tīkla režīmā:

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

Kad visi trīs mezgli ir palaisti, pārbaudiet mezglu gatavības statusu un liecinieku konsensa dalībniekus:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Tagad dati, kas ierakstīti jebkura mezgla ostā `5432` vai `9000`, tiks automātiski noturīgi saglabāti starp mezgliem, izmantojot fragmentu maršrutēšanu un objektu slāni; darījumu pusei priekšpusē pietiek pieslēgt parastu ceturtā līmeņa slodzes līdzsvarotāju, lai nodrošinātu vienotu ārējo piekļuves punktu.

### Otrais scenārijs: sadalīšana atsevišķās skaitļošanas un glabāšanas klasterī atbilstoši lomām

Turpinot pieaugt darījumu caurlaides spējai, stāvokli glabājošos komponentus un stāvokli neuzglabājošos skaitļošanas piekļuves punktus var nodot atsevišķi, lai katrs slānis varētu tikt paplašināts un sašaurināts neatkarīgi.

- Neatkarīga bezstāvokļa protokola vārteja (piem., 4. mezgls `10.0.0.4`):

  Failā `node.nt` atspējojiet vietējo glabāšanu un konsensu, atstājot tikai maršrutēšanas sarakstu uz aizmugurējo klasteri, un konfigurācijas direktorijā ievietojiet tikai `pg.nt` vai `s3.nt`.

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

- Neatkarīgs asinhronās kompaktēšanas mezgls:

  Uz lēta datora konfigurējiet `compact.nt` un palaidiet `anydbd --roles compact` vai neatkarīgu fona procesu `anydb-compactd`.

  Pārnesiet LSM apvienošanu un atkritumu savākšanu ārpus tiešsaistes vaicājumu mezgliem.

- Divvirzienu TLS aizsardzība starp datu centriem:

  Kad mezgli sazinās pa publisko tīklu, faila `node.nt` sadaļā `tls` obligāti jākonfigurē pilnīgi `peer_ca_cert`, `peer_cert` un `peer_key`, lai aktivizētu mezglu savstarpējo QUIC autentifikāciju un šifrēšanu.

- Linux tieša rakstīšana NVMe ierīcē:

  Ražošanas glabāšanas mezglā faila `obj.nt` sadaļā `nvme_li` var norādīt tiešās bloku ierīces ceļu.

  Pirmreizēji inicializējot tukšu tiešo disku, ierīces identitāte jāapstiprina ar `--roles obj --init-raw-cluster <32 bitu sešpadsmitnīklas klastera identifikators> --init-raw-device <galvenais_ierīces_numurs:apakšierīces_numurs:baitu_skaits>`, lai izvairītos no nejaušas rakstīšanas uz sistēmas disku.

### Konfigurācijas elementu ātrā atsauce

Biežāk izmantoto faila `node.nt` lauku apraksts:

- `node_id`: mezgla unikālais numurs klasterī.
- `worker_core_cnt`: darba kodu skaits. Sistēma katram darba kodam piesaistīs atsevišķu notikumu cilpu un papildus rezervēs infrastruktūras kodus fona atgūšanas un izmaiņu plūsmu apstrādei.
- `pin_cpu_li`: nepamatīgs CPU kodu piesaistes saraksts (piem., `1,2,3,4`), ko izmanto kodu izolācijai ražošanas vidē.
- `keyspace_prefix`: loģiskais prefikss, ko kopīgi izmanto visi dzinēji.
- `data_dir`: ceļš, kurā lokāli tiek ierakstīti objektu segmenti un direktoriju metadati.
- `admin_listen`: veselības pārbaudes, monitoringu rādītāju un pārvaldības saskarnes klausīšanās adrese.
- `peer_listen`: mezglu savstarpējā QUIC iekšējā kanāla klausīšanās adrese.
- `consensus`: klastera identifikators `cluster_id`, konsensa dalībnieki `consensus_peer_li`, sākuma adreses `seed_li`, liecinieku saraksts `witness_li` un sākuma fragmentu skaits `shard_count`.
- `tls`: klienta un mezglu savstarpējās saziņas drošības konfigurācija, tostarp `mode` (`disabled`, `allow`, `require`), `cert`, `key` un mezglu savstarpējai autentifikācijai paredzētie `peer_ca_cert`, `peer_cert`, `peer_key`.
- Nepamatīgi lomu faili: tajā pašā direktorijā pēc vajadzības var pievienot vai noņemt `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` un `mail.nt`.

## Būvēšana no pirmkoda

Ja nepieciešams samazināt bināro failu apjomu, izvēloties konkrētas lomas, vai piedalīties kodola izstrādē, galvenā repozitorija saknes direktorijā varat inicializēt un kompilēt projektu:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Neatkarīgas būvēšanas piemēri ar dažādu lomu kombinācijām:

```sh
# Uzbūvēt tikai glabāšanas pamatu (objektus, atslēgu-vērtību pārus, konsensu un kompaktēšanu)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Uzbūvēt tikai PostgreSQL un S3 vārteju
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Vienas repozitorijas darba vides validācija, testu izpilde pa moduļiem un offline būves apraksts — skatiet [Vienas repozitorijas būve un testēšana](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Saistītie repozitoriji un papildu lasāmviela

- [Docker Hub oficiālie tēli](https://hub.docker.com/r/anydb/anydb): Linux AMD64 un ARM64 arhitektūru iepriekšveidoti tēli.
- [Konteinoru orķestrēšana un izstrādes vide ar vienu klikšķi](https://github.com/anydb-run/docker): vienserversa un divu datubāzu izstrādes orķestrēšana, natīva PostgreSQL salīdzinājuma vide un tīmekļa konsole.
- [Savietojamības testu komplekts](https://atomgit.com/anydb/compat): galu galu savietojamības validācija, izmantojot reālus draiverus un atvērtā koda lietojumprogrammas.
- [Veiktspējas novērtēšanas darba vide](https://atomgit.com/anydb/bench): YCSB, TPC-H un objektu krātuves jaukto slodžu etalontesti.
