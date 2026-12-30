# anydb_usage

Dažādu organizāciju CPU laiku un glabātavas apjoma izmaiņas tiek ierakstītas TiKV partijās. Priekšplāna pieprasījumi nodod tikai pieaugumus vietējai rindai. PostgreSQL un Valkey pakalpojumi izmanto `UsageReceiver::into_metered`, rakstot tikai aprēķina detalizācijas un pārraidīšanas progresu. Diagnostikas rādītāji, piemēram, pieslēgšanās lomas, tīkla plūsma un lasīšanas/rakstīšanas reižu skaits, tiek saglabāti pārvaldības puses atmiņas skatā.

## CPU kopkopojums pēc lietotāja

Pēc organizācijas, dzinēja, datubāzes parauga, UTC stundas un datubāzes lietotāja numura tiek kumulētas faktiskās sētas CPU nanosekundes. Ja vairākas savienības, lomas un mezgli lieto vienu un to pašu lietotāja numuru, tos apvieno. Dažādas organizācijas, dzinēji vai datubāzes paraugi ar vienādu numuru tiek glabāti atsevišķi. Pieprasījumi bez piešķirta lietotāja numura tiek uzskaitīti atsevišķi. Sistēmas pieprasījumi un izstrādātas pārvaldības datubāzes netiek aprēķinātas.

`TiKvUsageStore::cpu_usage` pēc `UsagePeriod` izlasa vienas datubāzes pilnu stundas intervālu, ieskaitot sākumpunktu, neieskaitot beigu punktu. Vienā atslēgas diapazona lapojumā tiek izlasītas visu lietotāju kumulatīvās nanosekundes; atgrieztajā vērtībā `None` norāda lietojumu bez piesaītes. Datubāzes kopsumma ir visu detalizāciju summa, netiek papildus saglabāta vai iekasēta kopējā daļa par visu datubāzi. Mērvienību pārveidošana notiek tikai izvades brīdī – divi izteikumi, katrs 500 nanosekunžu, kopā dod 1 mikrosekundi.

`cpu_usage`, `storage_usage` un `database_usage` ir pamatkontroles interfeisi, kas izmanto izsauceja norādīto intervālu. Rēķina publicēšanai izmanto `confirmed_usage`, vienlaikus pārbaudot noturēto progresu.

## Datubāzes pilnā saskaņošana

`TiKvUsageStore::database_usage` izmanto to pašu TiKV momentuzņēmumu, lai izlasītu CPU un tilpumu. CPU izlasa tikai norādīto intervālu. Tilpums pēc turētāja un stundas lapās izlasa šīs datubāzes izmaiņu vēsturi, izmantojot neto izmaiņas, kas notikušas pirms perioda sākuma, lai atjaunotu sākotnējo saldo. Starplapu apmaiņā tiek saglabāts tikai pašreizējā turētāja aprēķina stāvoklis un apkopotie lietotāja rādītāji.

Piemēram, pagājušajā mēnesī tika ierakstīti 24 baiti, šī mēnesa pirmajā dienā netika veikta neviena darbība, taču visu dienu joprojām tiek aizņemti 24 baiti·dienas. Fonā, lasot, šis periods tiek papildus aprēķināts, nav nepieciešams rakstīt stundas ierakstus neaktīvajai datubāzei. Vēsturiskās izmaiņas tiek izmantotas arī, lai atjaunotu perioda sākuma saldo, – pirms ieviest pārnes ierakstus, tos ir jāglabā pilnībā.

Atgrieztā vērtība izdala `Share` pēc lietotāja numura. CPU tiek pieskarta izpildītājam, tilpums – turētājam. Nepiesaistītie elementi tiek uzskaitīti atsevišķi. Lasīšanas lietojums netiek ierakstīts TiKV; jo vairāk vēsturisko izmaiņu, jo vairāk lasīšanas nepieciešams pārskaitīšanai.

## Pārraidīšana

- `UsageCollector::flush_in` atgriež laiku līdz nākamajai pārraidīšanai. Reģistrētie ierakstītāji, atrodoties tukšgaitā, gaida tikai nākamo UTC pilno stundu, neiestatot katras organizācijas atsevišķu saskaitītāju. Viens kolektors visām organizācijām koplieto vienu galveno laika robežu.
- PostgreSQL detalizācijas un rakstīšanas progress atrodas `<prefix>_pg`, Valkey – `<prefix>_valkey`. Katras mērķa atslēgu telpas izmaiņas tiek kārtotas pēc atslēgas un pārraidītas blokos. Pārtrauktās partijas atkārtotajā mēģinājumā pāriet pāri jau pabeigtiem blokiem. Atkārtotā mēģinājuma intervāls ir mazākā no konfigurācijas cikla un 5 sekundēm, jaunu pieprasījumu nav jāgaida.
- Hibridā izvietojumā PostgreSQL un Valkey katrs atsevišķi apkopo visu darba mezglu lietojumu. Abi koplieto pārvaldības puses skatu, bet pārraidīšanas progresu reģistrē atsevišķi. Pārvaldības puses skats ir domāts tikai novērošanai un to nedrīkst atkārtoti ieskaitīt.

Kad rinda ir pilna, PostgreSQL atkārtoti mēģina pirms nākamā mērījuma. Ja atkārtotajā mēģinājumā rinda joprojām ir pilna, jauni izteikumi tiek noraidīti, lai iebūvētais izsaucejs tajā pašā uzdevumā negaidītu, kamēr pats atbrīvo rindu. Valkey, pārslēdzot identitāti vai datubāzi, saglabā iepriekšējo piederību un gaida, kamēr rindā ir brīva vieta, pirms piegādes. Gaidīšanas laiks netiek ieskaitīts CPU. Ja noturēšana neizdodas un norakstāmajām CPU detalizācijām sasniedz slieksni, kolektors pārtrauc ņemt jaunus datus no rindas un atkārtoti pārraida sākotnējās partijas. PostgreSQL apturot, ar `finish_input` tiek izlasīti visi atlikušie dati no rindas, pēc kuras tiek pārraidīta pēdējā partija. Partijas atkārtotais mēģinājums var apstrādāt tikai vēl atjaunojamus ierakstus, nevar atgriezt nepārraidītu atmiņas datu, ko zaudēja pirms procesa neparastās iziešanas.

## Raksta tikai mainītos datu krājumu apjomus

Kats process neatkarīgi kumulē lokālos kapacitātes izmaiņas. CPU noklusējuma režīmā katru minūti nosūta datus partijā. Ja kopējās tīrās datu krājumu izmaiņas sasniedz 128 MB, dati tiek nosūtīti minūtes robežā. Pārējās izmaiņas gaida līdz nākamajam UTC pilnajam stundas brīdim. Krājumi bez izmaiņām nededzina ierakstus. Normāla iziešana, eksplīta atsvaidzināšana un kapacitātes spiediens ļauj pārcelt nosūtīšanu uz agrāku laiku.

## Daudzmezla duplikātu novēršana

Deduplikācija tiek veikta tikai tās pašas partijas atkārtotajām izpildēm. Katrs no diviem mezgliem patērē 5 milisekundes, un pat ja vērtības sakrīt, kopsumma ir 10 milisekundes. Katrs no diviem mezgliem pievieno 80 MB, un katrs saglabā datus vietējā mezglā, gaidot stundas sākumu, lai tos iesniegtu; starpmezglu vaicājumi, lai noteiktu, vai tiek pārsniegts 128 MB, netiek veikti.

Divi mezgli katrs pievieno 128 MB, kopā ir jāpievieno 256 MB. TiKV vienas transakcijas ietvaros partijā izlasa apstiprinājuma progresu un mainītās rindas, apvieno un atomāri uzraksta. Pēc laika izskaita atkārtotajā izpildē tiek izmantots sākotnējais partijas numurs. Apstiprinātie bloki tiek izlaisti, konfliktējošie bloki tiek pārlasīti. Katram rakstītājam ir jābūt ar unikālu mezgla numuru, un katra biznesa izmaiņa tiek nodota tikai vienam rakstītājam.

- Vietējais aprēķins izmanto sesijās ziņotos tīros izmaiņu apjomus, un tos izsaka stundās, pamatojoties uz savākšanas laiku. PostgreSQL pagaidām uzskaita rindu datus; indeksu dzēšanai trūkst pilnīgas informācijas par sākotnējo apjomu. Valkey virkņu aizvietošanai tīro starpību aprēķina pēc tā vecā garuma, ko lasīja rakstīšanas transakcija; partijā iestatot viena un tā paša nosaukuma atslēgas, tiek ņemts vērā tikai pēdējā vērtība. Jaudu, kuras piederība nav nosakāma, atzīmē atsevišķi. Izmaiņas, kuras ir kompensētas pirms sesijas ziņošanas, vairs nav atjaunojamas.
- Ja ir pieejama katras izmaiņas informācija, izmantojiet `StorageBatch::record`, lai pārnestu turētāju, apstiprinājuma laiku un bajtu skaitu pirms un pēc izmaiņām. Atbilstoši avotam apstiprinātajai minūtei izsaukiet `advance`, tad izsaukiet vācotāja `flush`. Tām pašas partijas izmaiņām izvēlieties tikai vienu avotu.
- `TiKvUsageStore::storage_usage` atgriež beigu ietilpumu un kumulatīvos baitu milisekundes, balstoties uz sākotnējo ietilpumu un apstiprinātajiem pilno stundu intervāliem. Vaicājumi izlaiž neaktīvos periodus un tieši aprēķina pēc atlikuma un intervāla. Pievienojot 100 MB un pusstundu vēlāk notiek iztīrīšana; ja abas izmaiņas ir ziņotas, tiek aprēķināts 50 MB·stunda.

## Pārbaudīt, vai ziņošana ir pilnīga

Katram dzinēja mezlam tiek izmantota viena rinda iesniegšanas progresam. Pakalpojuma palaišanas laikā izsauc `register_writer`, lai reģistrētu šī procesa laika zīmogu TiKV. Darba kodols pieņem biznesa pieprasījumus pēc reģistrācijas pabeigšanas. Partijas secības numurs pieaug atsevišķi katrā mērķa atslau telpā; atskaņošanas laikā nav atkarīgs no citu dzinēju apstrādes secības. Slīdošās publicēšanas laikā katram vienlaikus strādājošam rakstītājam ir nepieciešams atsevišķs mezla numurs.

Katrā pilnajā stundā `flush_metered` vispirms apstrādā rindā esošos datus, un progresu atjauno tikai pēc visu bloku iesniegšanas. Pat ja šajā mezlā nav lietojuma, tiek atjaunota tikai šī rinda. Kolektors apstiprina piegādāto pieaugumu. CPU, kas piegādāts pēc stundas nogalvošanas, tiek iekļauts vēl nenogalvotajā stundā; ietilpuma novērtējums tiek iekļauts savākšanas brīdī. Nav iespējams atjaunot vēl nesniegtās vai kompensētās izmaiņas.

`source_progress` atgriež mezla numuru un statusu. Stunda ir slēguma vērtība, kura nav iekļauta apstiprinātajā intervālā.

- `Starting` norāda, ka mezla numurs ir reģistrēts un notiek šī dzinēja mezlu apstiprināšanas laiku pārbaude. Šajā laikā lietojumnes var rakstīt. Ja pārbaude nav izdevusies, var mēģināt ar to pašu mezla numuru — neradīsies plaisa.
- `Active` norāda, ka rakstīšana ir atļauta. Pēc mezla savienojuma zuduma progress paliek pie pēdējā apstiprinājuma pozīcijas.
- `Closed` apzīmē pabeigtu apstādināšanas reģistrēšanu. Kad joprojām ir aktīvi rakstošie galu, nav jāgaida aizvērtie mezgli. Kad visi ir aizvērti, lasa tikai pēdējo apstiprināto veselo stundu.
- `Gap` apzīmē ārkārtas pārņemšanu, apstādināšanu bez pilnas izplūdes vai zudušu kapacitātes reģistru. Turpmāka datu krāšana var turpināties, restarts automātiski nenolasa sprāaudus.
- `Unknown` apzīmē nezināmu rakstītāju esamību. Ja nav nekādu reģistra ierakstu vai ir nezināma rakstītāja izcelsme, apstiprināšana tiek atteikta.

`confirmed_usage` tajā pašā TiKV snapshotā izlasa attiecīgā dzinī visu mezglu un atsevišķu datubāzu lietojumus. Apstiprināšanas laiku nosaka aktīvo un neziņojošo mezglu minimums. Reģistrācijā esošie mezgli var tikai ierobežot šo laiku, bet nevar atsevišķi pierādīt, ka lietojums ir nulle. Viena mezgla trūkums novērš visu organizāciju turpmāko laika periodu publicēšanu tajā pašā dzinī. Diagnosticējot, vispirms pārbaudiet mezgla numuru, laiku un sākotnējos sīkdatus, saglabājiet iesniegšanas progresu un apturiet aprēķināšanu ietekmētajos laikposmos. Trūkumu labošana un pārapstiprināšana vēl nav savienota.

Šajā izmaiņā pielāgots reģistrācijas progresu binārais formāts. Prototipa sinhhronizētajā testēšanā izmantota tukša testēšanas taču telpa. Vecā formāta lasīšana radīs kļūdu; nav iespējams vienkārši dzēst progresu rindiņu un atkārtoti apstrādāt iepriekšējo partiju.

Nereģistrēti atmiņas dati, daudzu mezglu dubultā tā paša notikuma krāšana un partijas numura maiņa pēc restarta atkārtai apstrādei — visam ir jābūt kalibrētam no augšupstrāves avota. Aptuveni aprēķināti dati netiek tieši izmantoti aprēķinos.

## Lasīšanas piemērs

`examples/read_cpu.rs` parāda uzticamu fona režīmā veiktu lasīšanu no apstiprināta intervāla. Piemērs lasa tikai esošo taču telpu, nerada resursus. Apakšupstrāves lietotājiem jāveic vaicājumi, izmantojot pilnvarotu lasīšanas rēķina interfeisu, nesagādājot TiKV akreditācijas datus.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Izejiena vispirms uzrāda mezglu progresu, kas sākas ar `source`, pēc tam katrā rindiņā secīgi — datubāzes lietotāja numurs un CPU nanosekundes. Lietotāja numurs nulle apzīmē nepiešķirtu. Stundu numuri sākas no Unix ēras, un piemērā apstiprināšanas laiku ir jāaizvieto ar faktiskajiem avota pilnībā iesniegtajiem laika datumiem.
