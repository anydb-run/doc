# Objektu krātuves slānis

Objektu krātuves slānis ir visas sistēmas ilgtspējīgais pamats. Tas izmanto līdzcilvēku mezglu arhitektūru, spēj izveidot konsensu bez ārējo pakalpojumu atkarības, saglabā datus, balstoties uz kļūdu korekcijas kodu un hierarhisku caurspīdīgo kompresiju, un atbalsta tiešsaistes karu paplašināšanu bez darbības pārtraukšanas.

## S3 protola saderība

- Standarta saskarne lietojama tūlīt pēc atvēršanas:

  Ārēji natīvi saderīgs ar S3 protolu; atbalsta parakstītu autentifikāciju, šķeltu augšupielādi, versiju kontroli, servera puses šifrēšanu, piekļuves politiku, starpzonu konfigurāciju un dzīves cikla automātisko beigšanās tīrīšanu.

  Eksistējoši S3 klienti un rīki dažādās valodās var tieši pieslēgties bez izmaiņām.

- Liela un maza objektu vienotā optimizācija:

  Mazi objekti pirms rakstīšanas tiek automātiski iepakoti un apvienoti, lai izvairītos no masīva mazo failu skaita, kas pārpludinātu indeksi；lieli objekti izmanto plūsmas lasīšanu/rakstīšanu, nekešojot visu failu atmiņā。

  Krātuves un objektu metadati atkārtoti izmanto sadalīto atslēgu-vērtību slāni, bet faktiskie datu bloki tiek tieši ievietoti objektu krātuves slānī.

## Kļūdu korekcijas koda uzglabāšana

- Elastīga konfigurācija atkarībā no klastera mēroga:

  Kļūdu korekcijas kods sadala datus `K` datu blokos, tad aprēķina `M` pārbaudes blokus — kopā `K+M` šķēles, kas tiek sadalītas dažādos mezglos vai cietajos diskos.

  Neatkarīgi no tā, vai bojāti ir datu vai pārbaudes bloki, ja vien vienlaikus sabojāto skaite nepārsniedz `M`, jebkuras atlikušās `K` šķēles ļauj pilnībā atjaunot sākotnējos datus.

  Piemēram, `2+1` kopā 3 šķēles — ja bojājas jebkura 1, atlikušās 2 pietiek atjaunošanai; `4+2` kopā 6 šķēles — pat ja vienlaikus bojājas jebkuras 2, pilnīga atjaunošana ir iespējama.

  Viena mašina noklusējuma režīmā raksta tieši (`1+0`), bez papildu pārmērības.

  Jo vairāk klastera mezglu, jo pārbaudes bloki tiek izplatīti uz lielāku datu bloku skaita, un vienības efektīvās krātuves izmaksas ir zemākas.

  3 mezglu mazam klasterim var iestatīt `2+1` — nepieciešama tikai 1,5 reizes vieta, par 50% mazāk diska nekā trīs kopijām; 6 disku vai vairāk klasterim var iestatīt `4+2` — pie tā paša 1,5 reizes vietas tiek izturētas divu disku kļūdas vienlaikus; 10 disku vai vairāk lielam klasterim var iestatīt `8+2` vai `16+4` — nepieciešama tikai 1,25 reizes vieta, par vairāk nekā 58% mazāk diska nekā trīs kopijām.

- Lēnu disku aplokošana un paralēlā lasīšana:

  Sistēma reāllaikā uzrauga katra diska veselības stāvokli; saskaroties ar lēnu vai bojātu disku, to automātiski aploko.

  Lasīšanas laikā diski strādā paralēli; tiklīdz ir savāktas `K` šķēles, dati tiek pilnībā atjaunoti — nevienam lēnam diskam nav iespējas palēnināt vispārējo atbilžu laiku.

- Fona automātiskā atgūšana un autoapakļošanās:

  Fona uzdevumi regulāri pārbauda un labo bojātus vai trūkstošus datu šķēles.

  Konstatējot intensīvu tiešsaistes lasīšanu/rakstīšanu, atgūšanas uzdevums automātiski samazā ātrumu, nepievienojot biznesa joslas platumu.

## Hierarhiska caurspīdīgā kompresija

- Siltu/austu līmeņu kompresija:

  Pamata slānī integrēts tīrā Rust iekšā `mzstd` (Zstandard) un LZ4.

  Silti dati izmanto ātrāko kompresiju, saglabājot latenci; silto/austo datu izmanto augstas kompresijas `mzstd` ar kopīgu vārdnīcu. Datubāzu ierakstiem, JSON, žurnāliem un teksta datiem parasti var ietaupīt vēl 50–75% vietas.

- Automātiski izlaist nekompressējamus datus:

  Automātiski atpazīst jau kompresētus formātus — JPEG, PNG, WebP, MP4, GZIP u. c. — kā arī šifrētus augstas entropijas datus; ja kompresija nav iespējama, dati tiek tieši ierakstīti uz diska, neiztērējot CPU; arī ja kompresijas peļņa ir ārkārtīgi maza, automātiski tiek saglabāts oriģināls.

- Kumulatīva izmaksu samazināšana:

  Kļūdu korekcijas kods kopā ar caurspīdīgo kompresiju, salīdzinot ar tradicionālo nekompresēto trīs kopiju risinājumu, parastu teksta un strukturēto datu disk aizpildījumu parasti samazina līdz ceturtdaļai vai astotdaļai no sākotnējā.

## Tiešsaistes karā paplašināšana un elegantā izslēgšana

- Jauna pulka tiešsaistes uzlabojums (piem., no `2+1` uz `8+2`):

  Esošo krātuves pulku `K+M` diska uzpildījums ir fiksēts — paplašināšanai nav nepieciešams sakraut vecos diskus un pārrēķināt datus.

  Pēc klastera paplašināšanas no mazāka mēroga jaunos serverus var iekļaut jaunā pulkā ar vietas ekonomiskāku attiecību (piem., `8+2`) — sistēma veic vispārēju pārbaudi, ka visi jaunie mezgli ir tiešsaistē, diski atbilst un adreses nesakrīt, pēc tam atomāri pieslēdz, bez darbības pārtraukšanas.

  Katrs mezgls fona režīmā nepārtraukti uzrauga klastera topoloģijas izmaiņas; pievienojot, izdzēšot vai mainot mezgla adresi, savienojumi tiek automātiski karī atjaunoti bez pakalpojuma restartēšanas.

- Datu redirects pēc svara:

  Katram pulkam var neatkarīgi pielāgot rakstīšanas svaru. Jaunam pulkam, kad tas ir pieslēgts, palielina svaru — jauni dati automātiski plūst uz vietas ekonomiskāku jauno pulku, bet vecie dati paliek savā pulkā un joprojām ir lasāmi.

- Ātruma ierobežota iztukšošana un droša veco pulku atsaukšana:

  Ja ir jāatceļ vecais `2+1` pultis vai jāizmet vecie serveri, vecajam pulkam iestatiet svaru uz 0, lai tas nonāktu iztukšošanas stāvoklī.

  Fona uzdevumi ar ātruma ierobežojumu pārvieto vecos datus uz jauno pulku, atbalstot pārtraukšanas atgriešanu un satura validāciju — pēc indeksa pārslēgšanas vecie dati tiek izdzēsti; saskaroties ar konkurentu rakstīšanu, automātiski tiek izlaists, un pēc pilnīgas pārvietošanas vecais pultis var droši tikt atcelts vai vecie serveri atbrīvoti.

## Konsensa protokols un konsekents maršruta

- QuePaxa liecību konsensa:

  Pamatojoties uz pašu izstrādāto [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), pārvalda klastera locekļus, šķēļu piederošanu un primārā/backup pārslēgšanu, bez atsevišķa metadatu klastera atkarības.

  Parastā gadījumā viena tīkla reiza pietiek apstiprināšanai; tīkla traucējumu vai mezgla kļūdu gadījumā automātiski pārslēdzas konverģēšanā, novēršot smadzeņu plaisu.

- MementoHash konsekents maršruta:

  Pamatojoties uz [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), šķēles tiek vienmērīgi kartotas uz dažādiem mezgliem, bez nepieciešamības uzturēt smagu virtuālo mezglu apli.

  Pievienojot vai izslēdzot mezglu, tiek pārvietota tikai mazā, ietekmētā datu daļa, novēršot visa tīkla datu pārvietošanos.

## Lokālā direktorija un Linux irdiska diska tiešraksts

Attīstībai un vieglai izvietojumai tieši lasa/raksta lokālo direktoriju — lietojams tūlīt.

Linux produkcijas klasteri var tieši pārņemt irdiskos diskus, apetējot failu sistēmu un samazinot papildu izmaksas.

## Nākamais solis

- [Relacionālās datubāzes slānis](./db.md): uzziniet par sadalīto atslēgu-vērtību dzinēju, divu līmeņu buferi un PostgreSQL saderīgo ieviešanu, kas uzcelta uz objektu krātuves.
- [Objektu krātuves ierīkošana un izvietošana](../storage/provision.md): konfigurējiet krātuves pulkus un piekļuves taustiņus.
- [Lasīšana/rakstīšana un klienta pieslēgšana](../storage/usage.md): izmantojiet AWS CLI un SDK, lai lasītu un rakstītu objektus.
- [Tiešsaistes paplašināšana un uzturēšana](../storage/ops.md)：pārbaude, jauna pulka pievienošana, svara redirects un vecā pulka iztukšošana。
- [Konfigurācijas faila atsauce](../deploy/config.md): skatiet pilno `obj.nt` un `s3.nt` konfigurācijas opciju aprakstu.
