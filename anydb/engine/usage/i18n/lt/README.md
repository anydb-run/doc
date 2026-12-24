# anydb_usage

Skirtingų organizacijų CPU laiko ir saugyklos pokyčiai grupiniu būdu įrašomi į TiKV. Priekinio plano užklausos teikia tik prieauglius šios mašinos eilei. PostgreSQL ir Valkey tarnybos naudoja `UsageReceiver::into_metered` ir rašo tik apmokėjimo detales bei pateikimo progresą. Prisijungimo rolės, tinklo srautas, skaitymų ir rašymų skaičius bei kiti diagnostiniai rodikliai išlaikomi administravimo pusės atminties vaizde.

## CPU suvestis pagal vartotoją

Organizaciją, variklį, duomenų bazoos pavyzdį, UTC valandą ir duomenų bazoos vartotojo numerį naudojant kaupiamos faktiškos gijų CPU nanosekundės. Kai kelios jungtys, rolės ir mazgai naudoja tą patį vartotojo numerį, jos suglaudžiamos. Tas pats numeris skirtingose organizacijose, su skirtingais varikliais ar duomenų bazoos pavyzdžiais yra nepriklausomas. Užklausos su nepriskirtu vartotojo numeriu atskirai nurodomos. Sisteminės užklausos ir skirta valdymo duomenų bazė nemomos.

`TiKvUsageStore::cpu_usage` pagal `UsagePeriod` skaito visą duomenų bazoos valandų intervalą, įskaitant pradžią, neįskaitant pabaigos. Vienu raktų diapazono puslapio skaitymu gaunamos visų vartotojų sukaupotos nanosekundės; grąžomoje reikšmėje `None` reiškia nepriskirtą naudojimą. Visos duomenų bazės bendra suma yra visų detalių suma – papildomai nesaugoma ar nemota visa duomenų bazė vienu metu. Vienetų konversija atliekama tik išėjime: du po 500 nanosekundžių komandos kartu sudaro 1 mikrosekundę.

`cpu_usage`, `storage_usage` ir `database_usage` yra žemo lygio patikros sąsajos, naudojamos skambintojo nurodytame intervale. Sąskaitų paskelbimui naudojamas `confirmed_usage`, tuo pačiu patvirtinant nuolatinį progresą.

## Visos duomenų bazės susitaikymas

`TiKvUsageStore::database_usage` to pačio TiKV snapšto pagrindu skaito CPU ir talpą. CPU skaitomas tik nurodytame intervale. Talpos istorija skaitoma puslapiu pagal turėtoją ir valandą; balansas atkuriamas iš gryno pokyčio prieš pradžios laikotarpį. Per puslapius išsaugoma tik dabartinio turėtojo skaičiavimo būsena ir jau suvesti vartotojų rodmenys.

Pavyzdžiui, praėjusį mėnesį įrašyti 24 baitai, šio mėnesio pirmąją dieną nepavyksta jokių operacijų, tačiau visą parą vis dar užimta 24 baitai·diena. Fone skaitymo metu šis laikotarpis papildomai apskaičiuojamas, nereikia rašyti valandinių įrašų tylos duomenų bazei. Istoriniai pokyčiai taip pat naudojami atkurti pradžios balansą; prieš įvedant perkėlimo įrašus jie turi būti pilnai išlaikomi.

Grąžomoji reikšmė pagal vartotojo numerį skirsto `Share` dalis. CPU priskiriama vykdytojui, talpa – turėtojui. Nepriskirtos pozicijos atskirai nurodomos. Skaitymo naudojimas į TiKV nerašomas; kuo daugiau istorinių pokyčių, tuo daugiau skaitymų reikia perkaičiavimui.

## Išvalymas

- `UsageCollector::flush_in` grąžina laiką iki kito pateikimo. Įregistruotiems rašytojams, esant be veiklos, laukiama tik kito UTC apvalaus valandos brūkšnio – kiekviena organizacija atskiro laiko matiklio neįjungia. To paties kolektoriaus visos organizacijos dalijasi vienu pabaigos terminu.
- PostgreSQL detaliai ir rašymo progresas yra `<prefix>_pg`, Valkey – `<prefix>_valkey`. Kiekvienos tikslinės raktų erdvės pokyčiai raktų tvarka surūšiuojami ir dalimis pateikiami. Pateiktos dalys pakartojant praleidžiamos. Pabandymų tarpas – mažesnė iš konfigūracijos ciklo ir 5 sekundžių reikšmių; naujoms užklausoms tikėtis nereikia.
- Mišriame diegime PostgreSQL ir Valkey atskirai suveda visų darbinio branduolio naudojimą. Abi dalijasi administravimo pusės vaizdu, nepriklausomai fiksuodamos pateikimo progresą. Administravimo pusės vaizdas skirtas tik stebėsenai – jo negalima pakartotinai apmokestinti.

Kai eilė pilna, PostgreSQL pabando prieš kitą matavimą. Jei pabandant vis tiek pilna, naujos komandos atmetamos, kad įterptas skambintojas to paties užduoties viduje ne lauktų, kol eilė atsigaus. Valkey keičiant tapatybę ar duomenų bazę sena priskyrima išlaikoma, kol eilėje bus laisva vieta. Laukimo laikas į CPU neatliekamas. Jei nuolatinis rašymas nepavyksta ir laukiančių CPU detalių pasiekia slenkstį, kolektorius sustabdo naujų duomenų ėmimą iš eilės ir iš naujo pateikia tas pačias dalis. PostgreSQL sustojus, `finish_input` nuseda likusius eilės duomenis, po to pateikiama paskutinė dalis. Dalių kartojimas gali atkurti tik dar gaunamus įrašus, bet ne atkurti procesui staigiai sustojus praėjusius atminties duomenis.

## Rašyti tik pasikeitusią saugyklos naudojimą

Kiekvienas procesas atskirai sukaupia vietinius talpos pokyčius. CPU numatytoji – kas minutę grupiniu būdu pateikiama. Kai talpos grynas pokytis pasiekia 128 MB, pateikiama minutės riboje. Kiti pokyčiai paliekami iki kito UTC apvalaus valandos brūkšnio. Duomenų bazės be pokyčių įrašų negeneruoja. Normalus baigimas, aiškus išvalymas ir talpos slėgis gali pateikti anksčiau.

## Dviejų mazgų deduplikacija

Deduplikacija taikoma tik to pačio pabandymo kartojimui. Du mazgai, vartoję po 5 milisekundes, net ir tuo atveju, jei reikšmės vienodos, sudaro 10 milisekundžių. Du mazgai, padidinę po 80 MB, atskirai išlaikomi savo mašinoje iki valandos brūkšnio; siekiant nustatyti, ar 128 MB slenkstis viršytas, tarpmažgių užklausos negrįžtamos.

Du mazgai atskirai padidina 128 MB, bendras didėjimas – 256 MB. TiKV to pačio sandorio grupiniu skaitymu gauna pateikimo progresą ir pokyčių eilutes, sujungia ir atomiškai įrašo. Laiko viršijimas kartojant naudoja tą patį pabandymo numerį. Pateiktos dalys praleidžiamos, konfliktuojančios perskaityti. Kiekvienas rašymo galas turi turėti unikalų mazgo numerį; tas pats verslo pokytis perduodamas tik vienam rašymo galui.

- Vietinis vertinimas naudoja sesijai praneštą gryną pokytį, priskiriamą valandai pagal surinkimo laiką. PostgreSQL laikinai apskaičiuoja eilučių duomenis; indeksų panaikinimas neturi pilnos pirminės reikšmės talpos. Valkey eilučių perraidymui grynas skirtumas skaičiuojamas pagal seną ilgį, užfiksuotą rašymo sandoryje; vienodų raktų grupinis nustatymas skaito tik paskutinę reikšmę. Nepriskirta talpa atskirai nurodoma. Prieš sesijos pranešimą jau susiejami pokyčiai atkurti negalimi.
- Galint kiekvienam pokyčiui gauti reikšmių, `StorageBatch::record` perduoda turėtoją, pateikimo laiką ir baitų skaičių prieš ir po pokyčio. Pagal patvirtintą šaltinį minutei skambinama `advance`, tada – kolektoriaus `flush`. Tiesi pokyčiai naudoja tik vieną šaltinį.
- `TiKvUsageStore::storage_usage` pagal pradžios talpą ir patvirtintus pilnus valandų intervalus grąžina pabaigos talpą ir sukauptus baitmilisekundes. Užklausa praleidžia tylos laikotarpius ir tiesioginais balansu bei intervalais skaičiuoja. Padidėjus 100 MB ir po pusvalandžio išvalius, jei abu pokyčiai pranešti, skaičiuojama 50 MB·valanda.

## Ar pranešta pilnai

Kiekvienas variklio mazgas vieno pateikimo progreso eilutę naudoja pakartotinai. Tarnybai paleidžiant, `register_writer` registruoja šio proceso laiko žymę TiKV. Darbinis branduolis verslo užklausas priima tik užregistravus. Pabandymo numeriai kiekvienai tikslinei raktų erdvei didinami atskirai; perkraukiant kitiems varikliams tvarka nereikalinga. Sukamajame paskelbimo metu kiekvienas vienu metu veikiantis rašymo galas turi turėti unikalų mazgo numerį.

Kiekvieną valandą `flush_metered` pirmiausia apdoroja eilėje esančius duomenis, o progresas atnaujinamas tik visoms dalims pateikus. Net jei šis mazgas neturi naudojimo, atnaujinama tik ši eilutė. Kolektorius patvirtina pagal perduotus prieauglius. CPU, perduotas po apskaitos, priskiriamas dar neaprašytai valandai; talpos vertinimas priskiriamas pagal surinkimo momentą. Nepradavus ar jau susiejusių pokyčių atkurti negalima.

`source_progress` grąžina mazgo numerį ir būseną. Valanda – tai apibrėžimo taškas, neįtraukiamas į patvirtintą intervalą.

- `Starting` reiškia, kad mazgo numeris užregistruotas ir vyksta šio variklio mazgų patvirtinimo laiko patikra. Šiuo metu naudojimo rašyti negalima. Patikrai nepavykus, galima kartoti su tuo pačiu mazgo numeriu – spragos neatidaromos.
- `Active` reiškia, kad rašymui leidžiama. Mazgui atjungus, progresas sustoja paskutinio patvirtinimo vietoje.
- `Closed` rodo, kad sustabdymo pateikimas užbaigtas. Dar esant rašančiųjų, nereikia laukti jau uždarų mazgų. Visiems mazgams uždarus skaitoma daugiausia paskutinį patvirtintą valandą.
- `Gap` rodo nenormalų perėjimą, nepilną ištušinimą sustabdymo metu arba prarastą talpos registrą. Toliau galima tęsti duomenų rinkimą, perkrovimas spragos automatiškai nešalina.
- `Unknown` rodo, kad yra neregistruotų rašymų. Registracijos įrašų nėra arba šaltinis nežinomas, patvirtinimas atmetamas.

`confirmed_usage` toje pačioje TiKV snapelyje skaito visus šio variklio mazgus ir vieno duomenų bazių tal

Šį kartą pakoreguotas įsipakavimo progreso binarasis formatas. Proteinio derinimui naudojama tuščia testinė raktų erdvė. Seno formato skaitymas sukels klaidą – negalima tiesiogiai ištrinti progreso eilučių ir paleisti senas partijas.

Viršutinio sluoksnio kalibrės reikalauja: neįsipakuoti atminties duomenys, kelių mazgų tas pats įvykis keliskart surinktas ir po perkrovos nauju partijos numeriu perkrautas duomenys. Įvertinti duomenys nėra tiesiogiai apskaitomi.

## Skaitymo pavyzdys

`examples/read_cpu.rs` demonstruoja patikimo foninio skaitymo iš patvirtinto intervalo pavyzdį. Pavyzdys skaito tik esamą raktų erdvę, nekurią resursų. Žemutinio sluoksnio naudotojai užklausas turėtų vykdyti per autorizuotą tik skaitymo sąskaitų sąsają, neplatinti TiKV autentifikacijos duomenų.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Išvestyje pirmiausia išvardijami mazgų progreso įrašai, prasidedantys žodžiu `source`, toliau kiekvienoje eilutėje iš eilės – duomenų bazės naudotojo numeris ir CPU nanosekundės. Nulinis naudotojo numeris reiškia nepriskirtą. Valandų numerai skaičiuojami nuo Unix epocho; pavyzdžio patvirtinimo laiką reikia pakeisti šaltinio faktiškai pranešto duomenų pateikimo terminu.
