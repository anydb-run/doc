# Funkciju izpildes vide un papildpakalpojumi

Uz objektu krātuves un attiecību datubāzu pamata AnyDB tajā pašā procesā integrē serverless funkciju izpildes vidi, izplatītos plānotos uzdevumus, kā arī tīmekļa vietņu aizmugurējajām daļām raksturīgo saziņas un domēnu infrastruktūru.

## Serverless funkciju izpildes vides slānis

Integrēta Cloudflare atvērtā koda [workerd](https://github.com/cloudflare/workerd) kā serverless funkciju izpildes vide, kas atbalsta tiešu JavaScript un WebAssembly koda izpildi, ļaujot aģentiem un izstrādātājiem biznesa logiku tieši izvietot blakus datiem.

- Tajā pašā procesā tieša piekļuve datubāzei, objektu krātuvei un e-pastam:

  Funkcijas darbojas AnyDB tajā pašā pakalpojumu kopā — ar iebūvētajām saitēm var tieši piekļūt organizācijas datubāzei (tikai lasīšanai vai lasīšanai un rakstīšanai), objektu krātuves tvertņu un e-pasta nosūtīšanas iespējām.

  Biznesa kodam vairs nav jāsaloka ārējās savienības virknes un trešo pušu interfeisu atslēgas, kā arī tiek izvairīts no papildu aizkavēšanās, pārejot caur ārējā tīkla vārtiem.

  Tiek nodrošināta arī šifrēšanas atslēgu pārvaldība, standarta `fetch` pieprasījumi un izejošā tīkla politikas kontrole.

- Atomāra publikācija un transakciju notikumu aktivizēšana:

  Koda pakas tiek atomāri publicētas un pārslēgtas pēc versiju saraksta, un izvietojot tās, saistīto plānoto uzdevumu iestatījumi tiek automātiski sinhronizēti.

  Iebūvēts notikumu aktivizācijas mehānisms, balstīts uz datubāzes transakciju izsūta kasti: rakstot datubāzē, aktivizējošie notikumi tiek reģistrēti tajā pašā transakcijā, garantējot stingru saskaņu starp datu apstiprināšanu un funkciju aktivizāciju; piegādes kļūdu gadījumā notiek automātiska atkārtota mēģināšana ar eksponenciālu atpakaļeju.

- Daudznomniekotāja izolācija un resursu aizsargierobežojumi:

  Darbojas izmantojot V8 izolācijas smilšu kasti; paralēlo instances skaits tiek kontrolēts pēc procesora kodola, un ir ierobežota vienas instances atmiņa (pēc noklusējuma 64 MB) un vienas izpildes laika limits (pēc noklusējuma 30 sekundes), lai novērstu nepareizu skriptu izsaukto mezgla saslēgšanos.

## Plānoto uzdevumu slānis

Vienkots plānošanas slānis, uzcelts uz izplatītas atslēgu-vērtību pamata: viens dzinītis vienlaikus apvieno datubāzes periodiskos uzdevumus un serverless funkciju laika aktivizēšanu, bez nepieciešamības atsevišķi izvietot ārējo plānošanas sistēmu.

- Saderība ar `pg_cron` un starppakalpojumu plānošana:

  Datubāzē iebūvēta natīvā saderība ar `pg_cron` 1.6 — periodiskos un vienkārtējos plānotos uzdevumus var pārvaldīt ar standarta SQL, un var izvēlēties izpildes vēsturi.

  Tajā pašā plānošanas dzinī var arī pēc plāna tieši aktivizēt serverless funkcijas vai notikumu plūsmas — piemērots regulārai datu tīrīšanai, periodiskām kopsavilkuma atziņām un aģentu laika aktivizācijai.

- Izplatīta dubultizpildes novēršana un kļūdu atjausinošanās:

  Plānošanas stāvoklis tiek ilgtspējīgi saglabāts izplatītos atslēgu-vērtību šķēlēs, izmantojot šķēles ēras barjeru un uzdevuma līgumu (pēc noklusējuma 30 sekundes), lai pieprastu izpildi.

  Kats izbeidzies uzdevums tajā pašā laika punktā tiek pieprasts tikai vienu reizi no likumīgā galvenā mezgla; ja izpildes mezgls ceļā nogriest, pēc līguma beigām to automātiski pārņem cits mezgls — neviens uzdevums netiek palaists garām, un neviens netiek izpildīts divreiz.

- Notikumu aktivizēta modināšana un paralēlības kontrole:

  Plānošanas cikls guļ ar precīzu modināšanu pēc agrākās beigu laika, uzreiz reaģē uz jaunu uzdevumu rakstīšanu vai šķēles pārslēgšanos, izvairoties no augstas frekvences tukšās aprites CPU patēriņa; vienlaikus ir ierobežota vienas mašīnas maksimālā paralēlība, lai novērstu masveida aktivizāciju, kas sabruktu lejpus esošajiem pakalpojumiem.

## E-pasts, sertifikāti un domēnu vārdu nozīmēšana

Scenārijam «pilna tīmekļa vieta ar vienu rindiņu» — pēc nepieciešamības ieslēdzot, pilnveido tīmekļa vietņu aizmugurējajām daļām raksturīgo tīkla un saziņas infrastruktūru, koplietojot to pašu krātuvi un daudznomniekotāja tiesību sistēmu:

- E-pasta pakalpojums: pēc nepieciešamības ieslēdz ienākošo e-pasta saņemšanu un izejošo nosūtīšanu, atbalsta sadarbību ar serverless funkcijām e-pasta apstrādei.
- Sertifikātu automatizēts pieprasījums: centralizēta domēna TLS sertifikātu pārbaude, uzglabāšana un izplatīšana, vienkāršojot daudzu domēnu HTTPS ekspluatāciju.
- Autoritatīva domēnu vārdu nozīmēšana: iebūvēts UDP/TCP autoritatīvs domēnu vārdu nozīmēšanas pakalpojums, kas kopā ar datubāzi un objektu krātuvi ļauj vienkpusi sniegt tīmekļa vietas mitināšanu.

## Nākamie soļi

- [Arhitektūras kopsavilkums](./overview.md): atgādinājums par slāņaino struktūru, daudznomniekotāja pārvaldību un integrācijas mehānismiem starp slāņiem.
- [Attīstības vide](../deploy/dev.md): ar Docker ātri palaižiet viena mezgla pieredzi.
- [Konfigurācijas failu atsauce](../deploy/config.md): skatiet `worker.nt`, `cron.nt`, `mail.nt` un `dns.nt` iestatījumu aprakstus.
- [Funkciju izpildes vides aktivizācija un izvietojums](../fn/provision.md): funkciju publikācija, laika izteiksmju iestatīšana un atslēgu pārvaldība.
- [Domēnu vārdu nozīmēšana](../dns/provision.md): autoritatīvās zonas, ieraksti un dinamiski sintezētie ieraksti.
- [Sertifikātu automatizācija](../cert/provision.md): automātiska izsniegšana, pagarināšana un bezrestarta karā ielāde.
- [E-pasta pakalpojums](../mail/provision.md): e-pasta pakalpojuma aktivizācija, domēna verifikācija un maršrutēšanas konta iestatīšana.
