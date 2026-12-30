# Funkcijų veikimo laikotarpis ir plėtinio paslaugos

Ant objektų saugyklos ir relacinės duomenų bazės pagrindo, AnyDB tame pačiame procese integruoja be serverio funkcijų veikimo laikotarpį, paskirstytas laikotarpio užduotis bei backend'o dažniausiai naudojamą komunikacijos ir domeno infrastruktūrą.

## Be serverio funkcijų veikimo laikotarpio sluoksnis

Integruotas Cloudflare atviro kodo variklis [workerd](https://github.com/cloudflare/workerd) kaip be serverio funkcijų veikimo laikotarpis; palaikomas tiesioginis JavaScript ir WebAssembly kodo paleidimas, leidžiantis agentams ir kūrėjams tiesiogiai diegti verslo logiką šalia duomenų.

- Tame pačiame procese tiesioginis prisijungimas prie duomenų bazės, objektų saugyklos ir pašto:

  Funkcijos veikia tame pačiame AnyDB paslaugų sistemoje; per įsietus ryšius tiesiogiai prieinama prie organizacijos duomenų bazės (tik skaityti arba skaityti ir rašyti), objektų saugyklos ir pašto siuntimo funkcionalumo.

  Verslo kodui nebereikia sudarinėti išorinių prisijungimo eilučių ir trečiųjų šalių API raktų rinkinio, taip pat išvengiama papildomos vėlavos pereinant per išorinio tinklo vartus.

  Taip pat teikiamas šifravimo raktų valdymas, standartiniai `fetch` užklausos bei išsijančio tinklo politikos valdymas.

- Atomiškas paskelbimas ir transakcinio įvykio trigdis:

  Kodo paketai atomiškai paskelbiami ir perjungiami naudojant versijų manifestą; diegiant automatiškai sinchronizuojami susijusių laikotarpio užduočių nustatymai.

  Įsietas, remiantis duomenų bazės transakcijų outbox'u, veikiančių įvykio trigdis mechanizmas: verslo duomenims rašant į duomenų bazę, tos pačios transakcijos metu registruojami triggtučiai, užtikrinant griežtą duomenų įsipareigojimo ir funkcijos trigdis sutapimą; nevykdyti pristatymai automatiškai kartojami su eksponentiniu atoslūgiu.

- Daugelytinės izoliacija ir išteklių saugos barjerai:

  Veikia remiantis V8 izoliuota sandbox aplinka; pagal šerdį kontroliuojamas lygiagretus pavyzdžių skaičius, vienam pavydžiui nustatomi atminties (numatyta 64 MB) ir vieno paleidimo laiko (numatytas 30 sek.) limitai, apsaugant mazgą nuo klaidingo skripto veikslo.

## Laikotarpio užduočių sluoksnis

Vieningas harmoniavimo sluoksnis, pastatytas ant paskirstyto key-value pagrindo: vienas variklis vienu metu apima duomenų bazės ciklines užduotis ir be serverio funkcijų planuotus pabudimus, nereikia atskirai diegti išorinio harmoniavimo sistemos.

- `pg_cron` suderinamumas ir tarp paslaugų harmoniavimas:

  Duomenų bazėje natūraliai suderinama su `pg_cron` 1.6; standartiniu SQL galima valdyti ciklines ir vienkartinės laikuosės užduotys, taip pat peržiūrėti vykdymo istoriją.

  Tas pats harmoniavimo variklis taip pat gali pagal planą tiesiogiai triginti be serverio funkcijas ar įvykių srautus – tinka periodiškai valant duomenis, laiku sudarant apibendrintas ataskaitas ir planuotai budinant agentus.

- Paskirstyta dvigubo vykdymo prevencija ir gedimų savigydymas:

  Harmoniavimo būsena saugoma paskirstytuose key-value shard'uose; derinant šakos epochos barjerą ir užduoties nuominį laiką (numatyta 30 sek.) atliekamas vykdymo perėjimas.

  Kiekviena pasiekusi terminą užduotis tuo pačiu laiko momentu priimama tik vieną kartą ir tik per teisėtą pirminį mazgą; jei vykdymo mazgas viduryje genda, nuominis laikas pasibaigus kiti mazgai automatiškai perima, taip užtikrinama, kad užduotis nei praleista, nei atlikta dukart.

- Įvykių varomo pabudimo ir lygiagretumo valdymas:

  Harmoniavimo ciklas pagal ankstybiausią pasibaigusią terminą tiksliai miega ir pabunda; naujai įrašytoms užduotims ar šakos perjungimui – nedelsiant reaguoja, išvengiama dažno tuščio apklausos, kuris suvartotų CPU; taip pat ribojamas viename mazge maksimalus lygiagretumas, kad koncentruotas trigdis nesugadintų žemesnių grandų.

## Paštas, sertifikatai ir domeno sprendimas

Prie „viena fraze paleisti visą tinklalapį" scenarijaus, pagal poreikį įjungus papildoma tinklalapio backend'o dažniausiai naudojamą tinklo ir komunikacijos infrastruktūrą, bendrinant tuos pačius saugojimo ir daugelytinių teisių sistemą:

- Pašto paslauga: pagal poreikį įgalintas įeinančių laiškų gavimas ir išėjimo laiškų siuntimas, taip pat palaikomas be serverio funkcijų ir pašto apdorojimo susiejimas.
- Sertifikatų automatizuotas prašymas: centralizuotas domeno TLS sertifikatų validavimas, saugojimas ir platinimas, supaprastinant daugelio domeno HTTPS aptarnavimą.
- Autoritetingas domeno sprendimas: įsietas UDP/TCP autoritetingas domeno sprendimo paslaugas; kartu su duomenų baze ir objektų saugykla vienoje vietoje užbaigiant svetainės hostingą.

## Toliau

- [Architektūros apžvalga](./overview.md): prisiminti sluoksnių struktūrą, daugelytinių valdymą ir sluoksnių integravimo mechanizmus.
- [Plėtros aplinka](../deploy/dev.md): per Docker greitai paleisti vienmazgį demonstracinį režimą.
- [Konfigūracijos failų apžvalga](../deploy/config.md): peržiūrėti `worker.nt`, `cron.nt`, `mail.nt` ir `dns.nt` konfigūravimo aprašymą.
- [Funkcijų veikimo laikotarpio aktyvavimas ir diegimas](../fn/provision.md): funkcijų paskelbimas, laiko išraiškų konfigūravimas ir raktų valdymas.
- [Domeno sprendimas](../dns/provision.md): autoritetingos zonos, įrašai ir dinamiški sintetiniai įrašai.
- [Sertifikatų automatizavimas](../cert/provision.md): automatinis išdavimas, pratęsimas ir karšto įkėlimo be perradimo.
- [Pašto paslauga](../mail/provision.md): pašto paslaugos aktyvavimas, domeno patvirtinimas ir maršrutinių paskyrų konfigūravimas.
