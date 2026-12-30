<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klik om AnyDB se verspreide databasis te probeer" />
    </picture>
  </a>
</p>

# AnyDB

In die era van kunsmatige intelligensie verander die hoofgebruikers van databasisse van mense na intelligente agente.

Met een gesprek, een taak, een gegenereerde toepassing: databasisse word enige tyd, oral geskep en groei hulle voortdurend.

Hierdie nuwe model van oneindige databasisse breek die tradisionele databasisargitektuur direk deur:

- Ongaanbare hoeveelhede mikro-databasisse:

  Tradisionele databasisse ken prosesse, gedeelde geheue en verbindingspoole per instansie toe; selfs wanneer hulle ledig loop, beset hulle baie geheue.

  Teenoor oneindige mikro-databasisse wat enige tyd geskep word en lank in slaaptoestand bly, kan nog nie die hardeware nie ook nie die rekeninge die koste byhou nie.

- Hoë bedryfs- en instandhoudingskompleksiteit:

  Nodate ontwikkelingskoste voortdurend daal, word "een sin, een webwerf" die norm.

  Om omgewings vir intelligente agente op te stel en sleutels te konfigureer, word die nuwe bedryfs- en instandhoudingskoste.

  Databasisse, objekberging, domeinnames, sertifikate, e-pos, geplande take, en so aan.

  Verskeie dienste funksioneer elk vir homself; instandhoudingskoste is hoog.

- Beperkte skaleerbaarheid:

  Oplossings soos [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) is gebou op SQLite en objekberging. Hoewel hulle lig begin, is die kapasiteitslimiet van een databasis slegs 10 GB, en skryfwerk word deur een enkele punt se seriële verwerking beperk.

  Sodra die verkeer en datavolume van 'n terloops geskepte toepassing skielik toeneem, bots dit vinnig teen die argitektoniese plafonne van kapasiteit en deurslag.

'n Nuwe era vereis 'n nuwe argitektuur.

AnyDB is hiervoor geskep en is van die begin af in Rust gebou.

## Tegniese argitektuur

AnyDB = objekberging + databasis + serverless-funksie-uitvoeringsomgewing + geplande take + e-posbediener + geoutomatiseerde sertifikaataanvraag + domeinnaamoplossing + …

### Objekberginglaag

Die objekstallaslaag is die persistensiefundament van die hele stelsel. Dit gebruik 'n peer-knoopontwerp, vereis geen eksterne dienste om konsensus te bereik nie, stoor data met erasure coding en gelaagde deursigtige kompressie, en ondersteun aanlyn uitsmeking sonder diensonderbreking.

#### Versoenbaar met die S3-protokol

- Die standaardkoppelvlak is reguit uit die boks bruikbaar:

  Dit is oorspronklik versoenbaar met die S3-protokol en ondersteun ondertekeningsgoedkeuring, gedeelde oplaai, weergawebeheer, bedienerkant-kodeer, toegangbeleid, kruisdomeinkonfigurasie en outomatiese verstryking en skoonmaak volgens lewensiklus.

  Bestaande S3-kliënte en -hulpmiddels in verskillende tale kan sonder enige wysigings direk aangesluit word.

- Geïntegreerde optimalisering van groot en klein objekte:

  Klein objekte word voor skryf outomaties saamgepak en saamgevoeg om te voorkom dat 'n enorme aantal klein lêers die indeks oorlaai; groot objekte word gestroom gelees en geskryf, sonder om die hele lêer in geheue te buffer.

  Die metadata van bergingsbakke en objekte word hergebruik van die verspreide sleutel-waarde-laag; die werklike datablokke word direk na die objekberginglaag geskryf.

#### Uitwisingskodeberging

- Buigsame konfigurasie volgens klusterskaal:

  Uitwisingskodes verdeel een datastelsel in `K` datablokke en bereken daarna `M` kontrolblokke, wat altesaam `K+M` skyfies vorm wat oor verskillende knope of hardeskyfies versprei word.

  Ongeag of datablokke of kontrolblokke beskadig word, solank nie meer as `M` skyfies gelyktydig beskadig word nie, kan die oorspronklike data volledig uit enige oorblywende `K` skyfies herlei word.

  Byvoorbeeld, met `2+1` is daar altesaam 3 skyfies; as enige 1 beskadig, kan die oorblywende 2 dit herstel. Met `4+2` is daar altesaam 6 skyfies; selfs as enige 2 gelyktydig beskadig, kan die data volledig herstel word.

  Standaard skryf direk na een masjien (`1+0`), sonder enige bykomende oorbodigheid.

  Hoe meer knope die kluster het, hoe meer datablokke kan die kontrolblokke oor versprei word, en hoe laer is die koste per eenheid bruikbare berging.

  'n Klein kluster met 3 knope kan met `2+1` gekonfigureer word en benodig slegs 1,5 keer die ruimte, wat 50% minder hardeskyfruimte as drie replikas bespaar. Met 6 of meer skyfies kan `4+2` gekonfigureer word, wat teen dieselfde 1,5 keer die ruimte twee skyfiefoute gelyktydig kan verdra. Vir groot klusters met 10 of meer skyfies kan `8+2` of `16+4` gekonfigureer word, wat slegs 1,25 keer die ruimte benodig en meer as 58% hardeskyfruimte teenoor drie replikas bespaar.

- Oorlewing van stadige skyfies en gelyktydige lees:

  Die stelsel monitor voortdurend die gesondheid van elke hardeskyf en slaan stadige of beskadigde skyfies outomaties oor.

  Tydens lees word data gelyktydig van verskeie skyfies ingetrek. Sodra `K` skyfies versamel is, word die volledige data onmiddellik saamgestel, sodat 'n enkele stadige skyfie nie die algehele reaksie vertraag nie.

- Agtergrondselfherstel en outomatiese voorrang:

  Die agtergrond voer gereeld inspeksies uit en herstel beskadigde of ontbrekende dataslyfies.

  Wanneer besige aanlyn lees- en skryfwerk bespeur word, vertraag die selfherstel-taak outomaties om voorrang te gee en beset dit nie die besigheidsbandbreedte nie.

#### Hiërargiese deursigtige kompressie

- Koue-warm-gegradeerde kompressie:

  Die onderliggende laag integreer `mzstd` (Zstandard) en LZ4, beide volledig in Rust geïmplementeer.

  Warm data gebruik vinnige kompressie om latensie te handhaaf; matig-koue en koue data gebruik `mzstd` met 'n hoë kompressieverhouding en ondersteun gedeelde woordeboeke. Vir algemene data soos databasisrekords, JSON, logboeke en teks kan dit gewoonlik nog 50% tot 75% ruimte bespaar.

- Outomatiese oorlewing van onkomprimeerbare data:

  Reeds gekomprimeerde formate soos JPEG, PNG, WebP, MP4 en GZIP, asook gekodeerde data met hoë entropie, word outomaties herken. As dit nie gekomprimeer kan word nie, word dit direk in sy oorspronklike vorm op die skyf geskryf sonder om CPU te mors; wanneer die kompressievoordeel uiters klein is, word die oorspronklike data ook outomaties gestoor.

- Voortgesette kostevermindering:

  Deur uitwisingskodes met deursigtige kompressie te kombineer, kan die hardeskyfbesetting van algemene teks en gestruktureerde data teenoor tradisionele ongekompimeerde drie-replika-oplossings gewoonlik tot 'n kwart tot 'n agste van die oorspronklike vlak verlaag word.

#### Aanlyn skaleerbaarheid sonder diensonderbreking en ordelike buitetrade

- Aanlyn opgradering van nuwe poole (byv. `2+1` na `8+2`):

  Die `K+M`-skyfies van bestaande bergingspoele word op die skyf vergrendel; skaleerbaarheid vereis nie dat ou skyfies afgebreek en data weer bereken word nie.

  Nadat die kluster van 'n klein skaal uitgebrei is, hoef nuwe masjiene slegs volgens 'n ruimtebesparender wye verhouding (byv. `8+2`) as 'n nuwe poel saamgestel te word. Nadat die stelsel geverifieer het dat al die nuwe knope aanlyn is, die aantal skyfies ooreenstem en daar geen adresbotsing is nie, kan dit atomies aanlyn gebring word, sonder enige diensonderbreking.

  Elke knoop luister agtergrond na topologieveranderinge in die kluster. Wanneer knope bygevoeg of verwyder word, of adresse verander word, word verbindings outomaties aanlyn bygewerk sonder om die diens te herbegin.

- Nuwe data volgens gewig stuur:

  Elke poel se skryfgewig kan onafhanklik verstel word. Nadat 'n nuwe poel aanlyn is, word die gewig verhoog, waardeur nuwe data outomaties na die meer spasie-effektiewe nuwe poel vloei, terwyl ou data in die oorspronklike poel bly en soos gewoonlik gelees word.

- Spoedbeperkte leegmaak en veilige aftrede van ou poele:

  Wanneer 'n ou `2+1`-poel afgedank moet word of ou masjiene uitgefaseer moet word, stel die ou poel se gewig op 0 om in 'n leegmaaktoestand te gaan.

  Die agtergrondproses beperk die tempo waarby ou data na die nuwe poel verskuif, ondersteun hervatting vanaf onderbrekingspunte en inhoudsverifikasie, en skakel die indeks oor voordat die ou data uitgevee word; gelyktydige skrywings word outomaties vermy, en sodra die oordrag voltooi is, kan die ou poel veilig afgedank of die ou masjiene herwin word.

#### Konsensusprotokol en konsekwente roetebepaling

- QuePaxa-getuiekonsensus:

  Gebaseer op die eie [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) om klusterlede, fragmenttoewysing en hoof-/reserwe-oorskakeling te bestuur, sonder om op 'n onafhanklike metadatakluster staat te maak.

  Onder normale omstandighede is een netwerkronde-rit voldoende om 'n bevestiging te bevestig; by netwerkfluktuasies of knoopstoring skakel die stelsel outomaties oor en herstel konvergensie om breinskeuring te voorkom.

- MementoHash-konsekwente roetebepaling:

  Gebaseer op [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) om fragmente eweredig oor die knope te beeld, sonder om 'n swaar virtuele knoopring te handhaaf.

  Wanneer knope bygevoeg of uitgefaseer word, word slegs die beïnvloede klein deel data oorgeplaas, sodat uitsmeking nie 'n groot dataverskuiwing oor die hele netwerk veroorsaak nie.

#### Plaaslike gids en reguit-skrif na naakte Linux-skynke

Vir ontwikkeling en ligte implementering word plaaslike gidsse direk gelees en geskryf, gereed vir onmiddelse gebruik.

Linux-produksiekluisters kan blote hardeskywe direk oorneem en die lêerstelsel oorslaan om bykomende oorhead te verminder.

### Relasionale databasislaag

Bo-op die objekberginglaag word 'n gedistribueerde relasionale databasis gebou wat van oorsprong met PostgreSQL versoenbaar is, en wat sowel enkelmasjien-likheid as horisontale skaalbaarheid bied.

#### Versoenbaar met PostgreSQL

- Oorspronklike protokol- en ekosisteemversoenbaarheid:

  Direk versoenbaar met PostgreSQL se lynprotokol; kan met `psql` en bestaande drywers in verskeie tale naatloos verbind word sonder om sakekode te herskryf.

  Ondersteun volledige transaksies, navraagoptimalisering, aanlyn tabelwysigings en logiese replikasie; benens werking as 'n onafhanklike hoofdatabasis kan dit ook bestaande PostgreSQL-logiese replikasiestrome inteken vir rugsteun, slegs-lees-verdeling of gladde migrasie.

- Ingeboude byvoegings wat regstreeks gereed is vir gebruik:

  Ons het die volgende algemeen gebruikte PostgreSQL-byvoegings met Rust herskryf en direk in die enjin ingebou; eksterne dinamiese biblioteke hoef nie geïnstalleer te word nie. Voer bloot `CREATE EXTENSION` uit om dit in te skakel:

  - [pgvector](https://github.com/pgvector/pgvector): Vektorberging en soortgelykheidsnavrae, gebruik vir agentgeheue en semantiese soektogte.
  - [pg_cron](https://github.com/citusdata/pg_cron): Ingeboude getyde take in die databasis wat SQL gereeld volgens die standaard-Cron-sintaksis uitvoer.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Tekenfuzzy-matching en soortgelykheidsnavrae gebaseer op trigramme.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Algemene kriptografiese funksies soos hashering, kodering en wagwoordopsommings.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Genereer globale unieke identifikasies (UUID's) in verskeie standaardformate.
  - [citext](https://www.postgresql.org/docs/current/citext.html): 'n Tekenreegstipe wat hoof- en kleinletters ignoreer, algemeen gebruik vir e-posadresse en gebruikersname.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Verwyder aksenttekens uit veeltaaltekens om eenvormige navrae te vergemaklik.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Bereken string-redigerafstande en uitspraaksoortgelykheid.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Berg ligte sleutel-waarde-pare binne 'n enkele kolom.

  Daarbenewens ondersteun die enjin van oorsprong volledige teksnavrae in Chinees en ander tale, en bied dit 'n oorspronklike C-uitbreidingsversoenbaarheidslaag waarmee eksterne PostgreSQL-byvoegings na behoefte gelaai kan word.

#### Sleutel-waarde-enjin gebou op objekberging

- 'n Gedistribueerde enjin wat op objekberging gemik is (verwys na [SlateDB](https://github.com/slatedb/slatedb)):

  Tradisionele databasisse skryf tabelle en indekse direk as 'n klomp plaaslike lêers, wat deur die kapasiteit van 'n enkele masjien en die aantal lêerhandvatsels beperk word.

  AnyDB volg die benadering van [SlateDB](https://github.com/slatedb/slatedb) en bou die gedistribueerde LSM-enjin direk bo-op die objekberginglaag: skrywings gaan eers na die voorafgeskrewe log; nadat data na die skyf gespoel is, vorm dit onveranderlike, geordende datalêers en weergawelyste, wat alles in die objekberginglaag neergeslaan word.

  Vergeleke met tradisionele gedistribueerde databasisse met drie replika's (waar data in drie kopieë gestoor word en elke kopie herhaaldelik saamgevoeg word), erf 'n direkte implementering op die objekberginglaag vanself die voordele van uitskakelingskodering en deursigtige kompressie. Dit bespaar meer as die helfte van hardeskyfruimte en skakel ook die bykomende skryf- en rekenkragverspilling uit weg wat deur die herhaalde samesmelting van verskeie replika's veroorsaak word.

  Agtergrondsamesmelting en vullisversameling van datalêers hoef net een keer uitgevoer te word; dit kan ook na die onafhanklike proses `anydb-compactd` verdeel en op goedkoop masjiene ontplooi word om asynchronies voltooi te word, sonder om die CPU en skyfbandwydte van aanlyn navrae in beslag te neem.

- Die integrasie van objekberging en die databasisenjin skakel die oorhead van afstandoproepe uit:

  Gangbare "databasis plus wolkobjekberging"-oplossings op die mark moet elke keer wanneer 'n log na die skyf geskryf word of koue data na die bron teruggevoer word, 'n eksterne S3-diens via HTTPS aanroep. Ná domeinnaamoplossing, kriptografiese ooreenkoms, ondertekeningsverifikasie en poortaalvoortsetting neem 'n enkele versoek gewoonlik 10 tot 50 millisekondes, met langstertwaardes wat dikwels 50 tot 150 millisekondes of meer bereik. Hoëfrekwensieskrywings veroorsaak ook aansienlike faktuurkoste vir API-oproepe.

  AnyDB integreer objekberging en die databasisenjin in een stelsel en skakel die eksterne S3-poortaalroete heeltemal uit:

  Op 'n enkele masjien of 'n node met gekombineerde reken- en bergingsvermoë roep die databasisenjin die objekberginglaag direk binne dieselfde proses aan. Daar is geen netwerkseerialiseringsoorhead nie, en plaaslike NVMe-lees- en -skryfoperasies word direk gebruik, met 'n enkele heen-en-weer-tyd van ongeveer 0,1 tot 0,5 millisekondes.

  In 'n meervoudige-node-kluister, selfs wanneer lees- en skryfoperasies oor masjiene heen plaasvind, kommunikeer die nodes direk via ligte QUIC-binêre langverbindinge (binne die plaaslike netwerk word standaard onversleutelde direkte oordrag met CRC32C-verifikasie gebruik; oor die openbare internet word tweerigting-TLS-kodering en -verifikasie na behoefte ingeskakel). Heen-en-weer-tye binne 'n plaaslike netwerk is gewoonlik tussen 0,5 en 2 millisekondes.

  Volgens 'n algehele raming kan AnyDB se vertraging op die twee kernroetes—transaksie-log-sinkronisering en -neerslag, en die terugvoer van koue data vir koue navrae—gewoonlik 10 tot 50 keer verminder word (van tientalle millisekondes tot submillisekondes of 1 tot 2 millisekondes), vergeleke met argitekture wat eksterne wolkobjekberging gebruik. Terselfdertyd word die per-versoek-koste van eksterne objekberging heeltemal uitgeskakel.

  In 'n 8-kern YCSB-benchmark is die mediaan-einde-tot-einde-vertraging vir SQL-puntnavrae ongeveer 0,13 millisekondes, en vir gemengde lees- en skryflaaie ongeveer 0,86 millisekondes. Die algehele reaksie is naby dié van 'n plaaslike databasis.

#### Tweevlak-hibriede kas en koue lees na behoefte

- Tweevlak-hibriede kas met geheue en plaaslike skyf (verwys na [foyer](https://github.com/foyer-rs/foyer)):

  Om sowel die lae koste en onbeperkte kapasiteit van objekberging as die lae vertraging van 'n plaaslike databasis te verkry, het die enjin, met verwysing na [foyer](https://github.com/foyer-rs/foyer), 'n kerngebonde, slotvrye tweevlak-hibriede kas geïmplementeer.

  Die eerste vlak gebruik 'n `S3-FIFO`-kas in geheue, terwyl die tweede vlak 'n plaaslike NVMe-skyfgebiedkas gebruik. 'n Frekwensiefilter sorg daarvoor dat slegs herhaaldelik toeganklike warm datablokke na die skyf geskryf word, sodat sporadiese skandeeroperasies op groot tabelle nie die warm kas oorlaai nie.

  Gelyktydige versoek om dieselfde datablok van die bron af te haal, word outomaties saamgevoeg en gedupliseer om te voorkom dat die uitskakeling van warm data 'n kaskasbreuk veroorsaak.

- Finmaat-koue lees na behoefte:

  Wanneer 'n koue navraag nie in die kas voorkom nie, hoef nie die hele datalêer afgelaai te word nie.

  Vir puntnavrae word data presies volgens die verstekdatablok van 16 KB (aanpasbaar tussen 4 KB en 64 KB) opgehaal. Wanneer die einde van 'n koue lêer vir die eerste keer gelees word, word die indeks en filter saam in een versoek van 64 KB teruggehaal.

  Omvangskandering koppel aangrensende blokke outomaties saam tot aaneenlopende leesoperasies van hoogstens 1 MB, wat kouestartvertraging en opeenvolgende deurspoed in balans hou.

#### Toestandlose berekening en duursaamheidsgaransie

- Die berekeningslaag is toestandloos en kan enige tyd uitgebrei of ingekrimp word sonder laste by nodus-uitval:

  Die SQL-gateway wat vir verbindings en navraaguitvoering verantwoordelik is, is volledig toestandloos, stoor geen duursame data plaaslik nie en kan nodusse na gelang van die verkeer enige tyd byvoeg of verwyder.

  Die sleutel-waarde-berekeningsnodusse wat fragmentlees- en -skryfoperasies hanteer, steun eweneens nie op plaaslike skywe om gesaghebbende data te bewaar nie: geheue-skryfbuffer en tweevlak-kas is slegs versnellingslae wat enige tyd weggegooi kan word; nodusse bedien fragmente slegs deur middel van eksklusiewe regte met 'n huurtydperk.

  Of 'n berekeningsnodus nou onverwags van krag afgesny word, beëindig of direk uit die kluster ontkoppel word, geen handmatige herstel of kopiëring van die plaaslike skyf is nodig nie.

  Nadat die ou nodus se huurtydperk verstryk het (standaard 15 sekondes, kan na behoefte gekonfigureer word) of dit aktief oorgedra het voordat dit afgeskakel word, neem ander nodusse in die kluster die fragment outomaties oor: eers verhoog hulle atomies die era-nommer op die objekberginglaag om 'n versperring op te rig en moontlike vertraagde skrywings van die ou nodus direk te weier, wat breinsplijting voorkom; daarna lees hulle die jongste lys vanaf die objekberging en speel hulle ongeskryfde logboeke af om die diens vinnig te herstel.

- Duursaamheidsgaransie (nul verlies van reeds bevestigde transaksies):

  Alle transaksiebevestigings in die relasionele databasis—of dit nou binne een fragment of oor verskeie fragmente plaasvind—moet die pad van sinchroniese groepbevestiging volg: voorafgeskrewe logboeke van verskeie gelyktydige transaksies word in groepe saamgevoeg, en die kliënt ontvang slegs 'n suksesvolle bevestiging nadat dit duursaam na die objekberginglaag geskryf en bevestig is.

  In 'n kluster met verskeie nodusse word logboeke op die onderliggende vlak oor verskeie masjiene redundante geskryf; solank die kliënt `COMMIT`-sukses ontvang, sal reeds bevestigde data beslis nie verlore gaan nie, selfs al word die berekeningsnodus die volgende milliseconde van krag afgesny (nul dataverlies); onbevestigde transaksies word ná herstel van die storing outomaties teruggerol.

  Die onderliggende sleutel-waarde-enjin behou ook 'n opsionele asinkrone groepskryfmodus, wat na behoefte deur kasgevalle gekies kan word wat 'n baie kort venster van dataverlies kan verdra en uiterste deurspoed nastreef; standaard-SQL-transaksies waarborg daarenteen streng sinchroniese skryf na die skyf.

#### Implementering van verspreide transaksies

- Sonder sentrale tydverskaffing en met multiweergave-snapshots:

  AnyDB steun nie op 'n onafhanklike sentrale tydverskaffingsbediener nie, wat die sentrale enkelvoudige knelpunt en die ekstra heen-en-weer-verkeer vir tydstempels tussen nodusse vermy.

  Elke nodus gebruik 'n gemengde logikaklok (HLC) om globale, monotoon stygende weergavetydstempels te genereer; alle data word met 'n sleutel plus tydstempel as multiweergawes bewaar, en leesversoekies lees direk die ooreenstemmende snapshot-weergawe, sodat lees- en skryfoperasies mekaar nie blokkeer nie.

- Plaaslike skryfbuffer en ligte sparpunte:

  Veranderinge tydens transaksie-uitvoering word eers in die plaaslike oordeklaag gebuffer en besoedel nie die onderliggende berging voordat die transaksie bevestig word nie.

  Geneste `SAVEPOINT`-instruksies en gedeeltelike terugrolle kanselleer slegs die sleutels wat deur daardie subtransaksie self verander is; die koste is eweredig aan die veranderinge van die subtransaksie, wat geskik is vir komplekse sake-logika en foutbehandeling.

- Vinnige pad sonder koördinering vir een fragment:

  Die oorgrote meerderheid transaksies wat op een databasis of een fragment beperk is, hoef nie die ingewikkelde tweefasebevestiging te begin nie.

  As alle veranderinge tydens bevestiging binne dieselfde fragment val, verifieer die enjin direk binne die fragment skryfkonflikte en voorafgaande voorwaardes; deur een sinchroniese groepbevestiging na die logboek te skryf, word die transaksie atomies van krag, sonder bykomende transaksietoestandsrekords of koördineringskoste tussen nodusse.

- Tweefasebevestiging na behoefte oor fragmente:

  Wanneer 'n transaksie verskeie fragmente gelyktydig verander, word dit outomaties opgegradeer na tweefasebevestiging met die primêre sleutel as die enkele atomiese bevestigingspunt:

  Eerste fase (voorbereiding): Intensieslote (wat die primêre sleutels se posisie en vervaltyd aanteken) en voorlopige rekords word gelyktydig na alle betrokke fragmente geskryf en duursaam na die skyf gesinkroniseer; as enige fragment 'n konflik ontdek, word die proses onmiddellik gestaak en die intensieslote skoongemaak.

  Tweede fase (atomiese bevestiging by die primêre sleutel): Die bevestigde status en bevestigingstydstempel word na die fragment waar die primêre sleutel geleë is geskryf en duursaam na die skyf gesinkroniseer. Sodra hierdie stap suksesvol voltooi is, word die hele verspreide transaksie atomies van krag verklaar; selfs al val die koördineringsnodus op daardie oomblik uit, sal latere versoek wat oorblywende intensieslote vind outomaties die primêre sleutels se status nagaan en die bevestiging voortsit of verouderde slote skoonmaak.

  Derde fase (aktivering vanaf die ander fragmente): Die intensieslote in die ander betrokke fragmente word gelyktydig na amptelike dataweergawes omskep en die slotrekords word skoongemaak.

- Volledige isolasievlakke en pessimistiese reekslote:

  Dit ondersteun inheems PostgreSQL se standaarde `READ COMMITTED` (standaard, elke instruksie lees die jongste reeds bevestigde snapshot), `REPEATABLE READ` (transaksievlak-snapshotisolasie) en die verspreide `SERIALIZABLE` (verifieer die leesversameling en predikaat-era tydens bevestiging om skryfverdraaiing te voorkom).

  Dit ondersteun eweneens `SELECT ... FOR UPDATE` en `FOR SHARE`-pessimistiese reekslote; bygewerkings aan gewilde reëls met hoë mededinging word direk in die tou geplaas vir slottoekenning, wat nuttelose optimistiese herprobeerings vermy.

#### Oneindige databasisse en oneindige tabelle

In standaard-PostgreSQL moet die aanmaak van elke databasis of tabel nuwe gidsse en verskeie fisiese lêers in die lêerstelsel skep, asook die stelselkatalogusse kopieer; dit beslaan verskeie MB skyfruimte en 'n aansienlike hoeveelheid permanente geheue en lêerhandvatsels, en die aanmaak van tienduisende daarvan sal nodusse oorlaai.

In AnyDB is elke organisasie, databasis en tabel slegs 'n ligte, genommerde voorvoegsel binne 'n eenvormige, geordende sleutelruimte; alle rydata, indekse en stelselkatalogusse word met 'n eenvormige sleutel-waarde-kodering gestoor.

Die aanmaak van databasisse en tabelle skep geen fisiese lêers nie en ken geen onafhanklike prosesse of vaste geheuepoele toe nie: die aanmaak van 'n leë organisasie of databasis voeg slegs ongeveer 1 KB metagegewens op die skyf by; die aanmaak van 'n leë tabel voeg slegs 'n paar honderd grepe se tabelstruktuurmetagegewens by.

Metagegewens en datablokke word tydens bedryf na behoefte gelaai en outomaties uitgeskakel wanneer hulle onbenut is. Selfs al lê miljoene databasisse en tabelle wat deur intelligente agente geskep en lank onaktief gehou is in die kluster, is die geheueverbruik byna nul wanneer daar geen versoek is nie; wanneer 'n versoek inkom, word dit onmiddellik beantwoord, en tydens 'n skielike toename in besigheid brei dieselfde onderliggende fragmentmeganisme outomaties horisontaal uit.

#### Langtermynbeplanning

Later sal ondersteuning vir Valkey, MariaDB en Oracle-protokolle op dieselfde onderliggende platform uitgebrei word.

Dit is nie bloot 'n kwessie daarvan om verskeie databasisse in dieselfde proses te prop nie, maar spruit voort uit die ontkoppelde ontwerp van die onderliggende argitektuur:

- Ontkoppeling tussen protokolle en bergingsuitvoering:

  Objekberging, sleutel-waarde-uitvoering vir verspreide transaksies, indekse, volteksoek, asook algemene SQL-navraagbeplanners en -uitvoerders is alles ontkoppel van die spesifieke databasisprotokolle.

  Om 'n nuwe databasisprotokol aan te sluit, hoef slegs die ooreenstemmende netwerkprotokol en sintaktiese dialek aangepas te word; die beproefde bergings- en uitvoeringskern kan direk hergebruik word.

- Eenvormige multi-tenancy en sleutelruimte-isolasie:

  Netwerkluistering, organisasie-isolasie, magtigingsverifikasie en werklike-tydgebruikmeting is van die ontwerp af volgens enjintipe geabstraheer; verskillende protokolle stoor data met onafhanklike sleutelruimtevoorvoegsels en steur mekaar nie.

  Wanneer verskeie databasisprotokolle in die toekoms geaktiveer word, sal steeds net een stel bergingsklusters en bedryfs- en instandhoudingstelsels onderhou hoef te word, sonder dat elke databasis afsonderlik ontplooi en ruggekoop hoef te word.

### Serverlose funksie-uitvoeringslaag

Die integrasie van Cloudflare se oopbron-enjin [workerd](https://github.com/cloudflare/workerd) as 'n serverlose funksie-uitvoeringsomgewing maak dit moontlik om JavaScript- en WebAssembly-kode direk uit te voer, sodat intelligente agente en ontwikkelaars sake-logika reg langs die data kan ontplooi.

- Regstreekse verbinding met die databasis, objekberging en e-pos binne dieselfde proses:

  Funksies word binne AnyDB se eie diensstelsel uitgevoer en kan deur ingeboude bindings direk toegang verkry tot die databasis van hul organisasie (lees-slegs of lees-skryf), objekbergingbakkies en e-posstuurvermoëns.

  Sakekode hoef nie langer eksterne verbindingsreekse en 'n klomp derdeparty-integrasiesleutels bymekaar te stel nie, en die bykomende vertraging van gateways oor eksterne netwerke word ook vermy.

  Dit bied ook koderingsleutelbestuur, standaard `fetch`-versoekondersteuning en beheer oor uitgaande netwerkbeleide.

- Atomiese vrystellings en transaksiegebaseerde gebeurtenisaktivering:

  Kodepakkette word atomies volgens 'n weergawelys vrystel en oorgeskakel, en die gekoppelde geskeduleerde take word tydens ontplooiing outomaties gesinkroniseer.

  'n Ingeboude gebeurtenisaktiveringsmeganisme gebaseer op die databasis se transaksie-uitboks registreer aktiveringsgebeurtenisse binne dieselfde transaksie waarin data na die databasis geskryf word, wat verseker dat databevestiging en funksieaktivering streng konsekwent is; indien aflewering misluk, word outomatiese herprobeerings volgens eksponensiële terugtrekking uitgevoer.

- Multi-tenancy-isolasie en hulpbronbeheer:

  Werkin binne 'n V8-geïsoleerde sandkist; beheer die aantal gelyktydige instansies per kern en stel perke aan die geheue per instansie (standaard 64 MB) en die uitvoertydperk per aanroep (standaard 30 sekondes) om te voorkom dat abnormale skripte die nodus oorweldig.

### Gelyktydige taakplanningslaag

'n Geverifieerde planningslaag bo-op 'n verspreide sleutel-waarde-grondslag; een en dies

- Versoenbaarheid met `pg_cron` en diens-oorhebbende beplanning:

  Die databasis bied inheemse versoenbaarheid met `pg_cron` 1.6. Met standaard-SQL kan jy herhalende take en eenmalige getyde take bestuur, en uitvoeringsgeskiedenis opvra.

  Dieselfde beplanningsenjin kan ook volgens 'n skedule direk serverless-funksies of gebeurtenisstrome aktiveer. Dit is geskik vir gereelde dataopruiing, getyde verslagopstelling en die getyde ontwaak van intelligente agente.

- Verspreide beskerming teen dubbele uitvoering en selfherstel ná storing:

  Die beplanningsstatus word in verspreide sleutel-waardefragmente aangehou. Deur fragment-era-barrières en taakhuurkontrakte (standaard 30 sekondes) te gebruik, neem nodusse take vir uitvoering aan.

  Elke taak waarvan die tyd verstryk het, word op dieselfde tydstip slegs een keer deur 'n wettige hoofnodus aangeneem. As die uitvoeringsnodus midde-in die proses uitval, neem ander nodusse outomaties oor nadat die huurkontrak verstryk het—sodat take nie oorgeslaan of herhaal word nie.

- Gebeurtenisgedrewe ontwaak en gelyktydigheidsbeheer:

  Die beplanningslus slaap presies volgens die vroegste vervaltyd en word dan ontwaak. Wanneer nuwe take geskryf word of fragmente wissel, reageer dit onmiddellik, wat gereelde leë opvragings en CPU-verbruik voorkom. Terselfdertyd word die maksimum gelyktydige take per masjien beperk om te verhinder dat gekonsentreerde aktivering die onderstroomdienste oorweldig.

### E-pos, sertifikate en domeinnaamoplossing

Vir die scenario 'n volledige webwerf met een enkele opdrag aanlyn plaas', kan dié dienste na behoefte geaktiveer word om die algemene netwerk- en kommunikasie-infrastruktuur vir 'n webwerf se agterkant aan te vul, terwyl dieselfde stoor- en multi-tenant-toegangstelsel gedeel word:

- E-posdiens: Aktiveer inkomende ontvangs en uitgaande verstuur na behoefte. Dit ondersteun ook koppeling met serverless-funksies vir e-posverwerking.
- Geoutomatiseerde sertifikaataanvraag: Sentraliseer die verifikasie, stoor en uitreiking van TLS-sertifikate vir domeine, en vereenvoudig die bedryf en instandhouding van HTTPS oor verskeie domeine.
- Gesaghebbende domeinnaamoplossing: 'n Ingeboude UDP/TCP-gesaghebbende domeinnaamoplossingsdiens voltooi saam met die databasis en objekstooring die hele webwerfhosting in een plek.

### Multi-tenant-bestuurslaag

'n Eenvoudige multi-tenant-meganisme loop deur al die protokolle en maak dit moontlik vir talle organisasies om dieselfde kluster veilig te deel.

- Ligte isolasie:

  Data-ruimtes en toegangsregte word volgens organisasie en databasis geïsoleer. Inaktiewe organisasies gebruik feitlik geen permanente draadjies of geheue nie.

- Tysluitings en kwotas:

  Ondersteun viervlak-tydsluitingsbeperkings vir organisasies, databasisse, rolle en sessies, en pas hulpbronkwotas eenvormig toe op PostgreSQL en S3.

- Werklike-tydmeting:

  Volg deurgaans die berekenings-, lees-, skryf- en stoorverbruik per organisasie, sodat dit direk met fakturering en kostetoewysing gekoppel kan word.

### Hoe die verskillende lae geïntegreer word

Laagindeling beteken nie dat verskeie mikrodiense data heen en weer moet deurstuur nie. AnyDB integreer al die vermoëns tot een geheel deur twee meganismes.

- Direkte verbinding binne dieselfde proses en deursigtige wisseling tussen nodusse:

  Wanneer dit op een masjien ontplooi word, roep die verskillende lae mekaar direk binne dieselfde proses aan, sonder die oorhead van netwerkseerialisering.

  Wanneer dit oor verskeie masjiene verdeel word, skakel dieselfde koppelvlak outomaties oor na QUIC-netwerkaanroepe tussen nodusse (binnennetwerk gebruik standaard onversleutelde kommunikasie + CRC32C-verifikasie om oorhead te verminder, terwyl tweerigting-TLS-versleuteling en -verifikasie oor die openbare internet geaktiveer word), sonder dat die bovlaklogika verander.

- Na-behoefte-afkap en gidsgebaseerde rol-orkestrasie:

  Die bediener ondersteun die afkap van modules tydens kompilasie na behoefte. Tydens uitvoering hoef jy slegs die toepaslike `.nt`-lêer in die konfigurasiegids te plaas om die masjien se rol te bepaal.

  Met dieselfde beeld kan jy óf 'n alles-in-een-nodus start, óf dit verdeel in 'n suiwer stooringsnodus, 'n konsensus-waarnemingsnodus, 'n agtergrondsamevoegingsnodus of 'n toestandlose protokolhek.

## Argitektuurvoordele

### Hoëdigtheidsmikrobasisse en uiters lae ongebruikte oorhead

- Uiters lae grondruis per kern:

  Die onderlaag is gebaseer op die selfontwikkelde enkelkern-enkel-draadjie-uitvoeringstyd [hio](https://atomgit.com/anydb/hio). Die permanente geheuegebruik per kern is minder as 64 KB, en die beplanning binne elke kern is slotvry.

  In 'n vergelyking oor 103 maatstapscenario's op 11 werklike masjiene met verskillende platforms, is dit gemiddeld ×1.4 vinniger as gangbare Rust-async-uitvoeringstye.

- Talle inaktiewe verbindings gebruik feitlik geen geheue nie:

  Op Linux beslaan 20,000 inaktiewe TCP-verbindings in die praktyk slegs 311.2 KiB hoopgeheue—gemiddeld 15 bytes per verbinding (sien [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Lank inaktiewe sessies word outomaties uitgedroog en in slaapmodus geplaas, waarna die beskikbare fisiese geheue aan die bedryfstelsel teruggegee word.

- Inaktiewe mikrobasisse het geen permanente proses nie:

  Organisasies en databasisse word liggies geïsoleer binne dieselfde sleutelruimte. Geen onafhanklike prosesse of vaste geheuepoole word aan inaktiewe databasisse toegeken nie, sodat een masjien talle slapende databasisse kan huisves.

### Beduidend laer stooringskoste

- Eraser-kodes gekombineer met deursigtige kompressie:

  Eraser-kodes bespaar reeds 50% tot meer as 58% hardeskyfruimte vergeleke met die tradisionele drie-replika-metode. Wanneer dit verder gekombineer word met gelaagde, deursigtige kompressie deur `mzstd` en LZ4, kan die werklike hardeskyfgebruik vir gestruktureerde en teksgebaseerde data tot tussen 'n kwart en 'n agtste van dié van ongekompresseerde tradisionele drie-replika-stoorings daal.

- Vermy fakture vir eksterne objekstooring:

  Data word direk op jou eie hardeskywe gestoor, wat aanvraagfooie en uitgaande netwerkverkeerfooie vir gekoopte wolk-objekstooring oorbodig maak.

### Oorskry die beperkings van 'n enkele databasis en skaal glad horisontaal uit

- Begin uiters lig en skaal sonder dat databasisse oorgeplaas hoef te word wanneer die volume toeneem:

  Anders as oplossings wat deur 'n enkele databasis tot 10 GB beperk word en 'n enkele skryfpunt het, is AnyDB se onderlaag van nature gebaseer op verspreide fragmentstooring.

  Mikrobasisse wat sommer geskep is, skaal outomaties oor fragmente en nodusse wanneer die verkeer skerp toeneem—sonder dat dit afgeskakel, opgesplits of na 'n ander uitvoeringstyd oorgeplaas hoef te word.

- Ontkoppeling tussen agtergrondsamevoeging en aanlyn navrae:

  Swaar hardeskyf-gebaseerde data-samevoeging en -herwinning kan na onafhanklike, goedkoop masjiene verskuif word, sodat navraaglatensie stabiel bly selfs onder hoë gelyktydigheid.

### Een onderlaag dek die volledige stek en verminder bedryfskoste

- Sê vaarwel tot die samevoeging van verskeie eksterne dienste:

  Een enkele beeld dra eenvormig die databasis (insluitend vektor- en volledigetekssoektogte), S3-objekstooring, asook domeinnaamoplossing, geoutomatiseerde sertifikaataanvraag, e-pos, getyde take en 'n serverless-funksie-uitvoeringstyd wanneer dit geaktiveer word.

  Jy hoef nie meer herhaaldelik sleutels tussen 'n tiental eksterne wolkdienste te konfigureer nie. Vir 'n enkele organisasie kan jy magtiging, limiete en herwinning eenvormig bestuur.

- Ingeboude beskerming en meting volgens werklike verbruik:

  Viervlak-tydsluitingsbeheer, hulpbronkwotas en werklike-tydverbruikmeting dek al die protokolle. Dit kan beheer verlore take keer en terselfdertyd maklike fakturering volgens werklike verbruik moontlik maak.

## Handleiding vir ontwikkeling op een masjien

Die amptelike beeld word op [Docker Hub](https://hub.docker.com/r/anydb/anydb) bekendgestel (`anydb/anydb`). Dit bied Linux AMD64- en ARM64-argitektuurweergawes en is gebou op die nie-privilegieerde `distroless`-basis.

Die beeld bevat die bediener `anydbd`, die kliënt `anydb` en die standaardkonfigurasie vir een nodus. By die start word objekstooring, PostgreSQL, 'n S3-hek en die bestuur- en moniteringskoppelvlakke geaktiveer.

### Start met een enkele opdrag

Laai die beeld af en start 'n een-nodus-instantie met 'n volhoubare volume. Vervang die wagwoord met jou eie wagwoord:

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

Die standaard blootgestelde plaaslike poorte is soos volg:

- `127.0.0.1:5432`: PostgreSQL-protokoltoegangspunt. Die standaardgebruikersnaam en databasenaam is albei `anydb`.
- `127.0.0.1:9000`: S3-objekstooringtoegangspunt. SigV4-handtekeningverifikasie is standaard geaktiveer.
- `127.0.0.1:9187`: Bedryfsbestuurtoegangspunt. Dit bied `/livez`-lewendigheidsopsporing, `/healthz`-gereedheidsopsporing en `/metrics`-moniteringsmetrieke.

As jy die data direk aan 'n gids op die gasheermasjien wil koppel, word dit aanbeveel dat jy dieselfde `--user` as die huidige gebruiker oordra om onvoldoende skryfregte in 'n nie-privilegieerde houer (standaard UID `65532`) te voorkom:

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

### Kontroleer die nodus se gesondheidstoestand

Bevestig dat die nodus gereed is en kyk na die metriekuitvoer:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Jy kan ook direk die ingeboude diagnose-opdrag in die beeld uitvoer om die PostgreSQL-protokolstapel te toets:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Verbind met die databasis en verifieer persistering

Die beeld bevat die ingeboude kliënt `anydb`; selfs as `psql` nie op die gasheermasjien geïnstalleer is nie, kan jy direk tabelle skep en navrae uitvoer:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

As `psql` of 'n PostgreSQL-aandrywer vir enige taal reeds op die plaaslike masjien geïnstalleer is, verbind dan direk op die standaardwyse:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Herbegin die houer en bevestig dat die data na die onderliggende objeksegmentberging gepersisteer is:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Ervaar multi-organisasiebestuur en die S3-gateway

Gebruik die ingeboude kliënt om 'n organisasie te skep en kyk na die organisasielyste:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Kontroleer die S3-gateway-poort op dieselfde nodus. Anonieme toegang tot die wortelpad sal volgens die S3-standaard `403 AccessDenied` teruggee, wat aandui dat die magtigingsketting reeds aktief is:

```sh
curl -i http://127.0.0.1:9000/
```

Nadat toegangssleutels vir die organisasie uitgereik is, kan enige S3-kompatibele SDK of opdragreëlinstrument se eindpunt na `http://127.0.0.1:9000` gerig word om binne dieselfde instansie objekte te lees en te skryf.

### Gebruik Compose om 'n plaaslike ontwikkelingsomgewing te orkestraas

Vir langtermynplaaslike ontwikkeling word aanbeveel dat `compose.yaml` gebruik word om wagwoorde, datavolumes en gesondheidskontroles te bestuur:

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

Stig dit en wag totdat die gesondheidskontrole slaag:

```sh
docker compose up -d --wait
docker compose ps
```

As jy 'n een-klik-orkestrasie met 'n wagwoordvrye webkonsole (soos pgAdmin 4, DbGate ens.) of 'n inheemse PostgreSQL-vergelykingsomgewing benodig, kan jy direk die onafhanklike [houer-ontplooiingsrepotory](https://github.com/anydb-run/docker) gebruik (plaaslike spieël: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Handleiding vir klusterontplooiing

By die oorgang van 'n enkele nodus na 'n kluster, hoef jy nie die beeld te vervang of eksterne koördineringskomponente in te voer nie.

Jy hoef net vir elke gasheermasjien 'n [NestedText](https://nestedtext.org/)-konfigurasiekatalogus voor te berei en dit na `/etc/anydb` te koppel; dan kan jy 'n drie-nodus-hoogbeskikbaarheidskluster opstel, of dit verder opsplits in 'n argitektuur met geskeide berging en berekening.

### Poort- en netwerkbeplanning

Benewens die eksterne poorte (`5432`, `9000` en `9187`), sal QUIC-kommunikasie tussen nodusse drie aaneenlopende UDP-poorte vanaf `peer_listen` beset (standaard `9200` tot `9202`).

Maak voor ontplooiing seker dat hierdie groep UDP-poorte deur die kluster se interne netwerkbrandmuur toegelaat word.

### Scenario 1: Simmetriese drie-nodus-hoogbeskikbaarheidskluster

Veronderstel dat die drie interne netwerkgasheermasjiene onderskeidelik `10.0.0.1` (nodus 1), `10.0.0.2` (nodus 2) en `10.0.0.3` (nodus 3) is. Saam vorm hulle 'n drie-replika-witness-konsensus en 'n `2+1`-erasure-code-objekpoel, wat die uitval van een nodus kan verdra sonder dataverlies of diensonderbreking.

Skep op nodus 1 die konfigurasiekatalogus `./conf` en skryf die volgende vier lêers daarin:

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

Gebruik dieselfde katalogus op nodus 2 en nodus 3, maar verander slegs `node_id` en `peer_listen` in `node.nt` onderskeidelik na `2` / `10.0.0.2:9200` en `3` / `10.0.0.3:9200`.

Koppel elke gasheermasjien aan sy plaaslike konfigurasie- en datavolumes en begin die houers in die gasheermasjien se netwerkmodus:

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

Nadat al drie nodusse begin het, verifieer die nodusse se gereedheidstoestand en die konsensuslede:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Wanneer data nou na die `5432`- of `9000`-poort van enige nodus geskryf word, word dit deur fragmentroete en die objeklaag outomaties tussen nodusse gepersisteer; die besigheidslaag kan eenvoudig 'n gewone vierlaaste-loadbalanser aan die voorkant koppel om 'n eenvormige eksterne toegangspunt te bied.

### Scenario 2: Opsplitsing volgens rolle in 'n kluster met geskeide berging en berekening

Wanneer die besigheidsdoringsvolgende toeneem, kan staatvolle berging en staatlose berekeningsingange afsonderlik ontplooi word, sodat elke laag onafhanklik uitgebrei en gekrimp kan word.

- Onafhanklike staatlose protokolgateway (byvoorbeeld nodus 4 `10.0.0.4`):

  Deaktiveer plaaslike berging en konsensus in `node.nt`, behou slegs die rotelys wat na die agtergrondkluster verwys, en plaas net `pg.nt` of `s3.nt` in die konfigurasiekatalogus.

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

- Onafhanklike asinchrone kompakteringsnodus:

  Konfigureer `compact.nt` op 'n laagkoste-masjien en voer `anydbd --roles compact` of die onafhanklike agtergrondproses `anydb-compactd` uit.

  Verplaas LSM-samesmelting en rommelversameling weg van die aanlyn-navraagnodusse.

- Wederzijdse TLS-versterking oor datacenters:

  Wanneer nodusse oor die openbare netwerk kommunikeer, moet die `tls`-gedeelte in `node.nt` die volledige `peer_ca_cert`, `peer_cert` en `peer_key` bevat om wederzijdse nodus-QUIC-autentifikasie en -kodering in te skakel.

- Regstreekse skrywing na Linux-bare NVMe:

  Produksiebergingsnodusse kan die pad na die blote blokktoestel in `obj.nt` se `nvme_li` spesifiseer.

  Wanneer 'n leë blote skyf vir die eerste keer geïnisialiseer word, moet die toestelidentiteit uitdruklik goedgekeur word met `--roles obj --init-raw-cluster <32-karakter-heksadesimale-klusteraanduiding> --init-raw-device <hooftoestelnummer:subtoestelnummer:byteaantal>` om onbedoelde skryfwerk na die stelselskyf te voorkom.

### Vinnige verwysing na konfigurasievelde

Verduideliking van algemeen gebruikte velde in `node.nt`:

- `node_id`: Die unieke nodusnommer binne die kluster.
- `worker_core_cnt`: Die aantal werkkerns. Die stelsel bind 'n onafhanklike gebeurtenislus aan elke werkkern en hou ook bykomende infrastruktuurkerns vir agtergrondrommelversameling en veranderingsstrome.
- `pin_cpu_li`: 'n Opsionele lys van CPU-kerns om aan te koppel (byvoorbeeld `1,2,3,4`), gebruik vir kernisolasie in produksieomgewings.
- `keyspace_prefix`: Die logiese voorvoegsel wat deur alle enjins vir die sleutelruimte gedeel word.
- `data_dir`: Die plaaslike pad waar objeksegmente en katalogusmetadata op die skyf gestoor word.
- `admin_listen`: Die adres waar die gesondheidskontrole, moniteringsmetriek en bestuurskoppelvlak luister.
- `peer_listen`: Die adres waar die interne QUIC-kanaal tussen nodusse luister.
- `consensus`: Die klusteraanduiding `cluster_id`, konsensuslede `consensus_peer_li`, saadadresse `seed_li`, witness-lys `witness_li` en die aanvanklike aantal fragmente `shard_count`.
- `tls`: Tveerligting-beveiligingskonfigurasie tussen kliënt en nodus, insluitend `mode` (`disabled`, `allow`, `require`), `cert`, `key` asook `peer_ca_cert`, `peer_cert` en `peer_key` vir tweerigtingse outentisering tussen nodusse.
- Opsionele rollelêers: In dieselfde gids kan `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` en `mail.nt` na vereiste bygevoeg of verwyder word.

## Bou vanaf bronkode

As jy die binêre grootte volgens rol wil beperk of aan kernontwikkeling wil deelneem, kan jy in die wortelgids van die hoofrepo initialiseer en kompileer:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Voorbeelde van onafhanklike bou volgens rolkombinasies:

```sh
# Bou slegs die stoorfundament (objekte, sleutel-waarde, konsensus en kompaksie)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Bou slegs die PostgreSQL- en S3-gate
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Vir inligting oor enkel-repository-werkruimte-verifiëring, modulêre toetsuitvoering en aflyn-bougids, sien [Enkel-repository-bou en -toets](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Verwante repositories en verdere leeswerk

- [Amptelike Docker Hub-beeld](https://hub.docker.com/r/anydb/anydb): Vooraf geboude beelde vir Linux AMD64- en ARM64-argitektuures.
- [Container-orkestrasie en een-klik-ontwikkelingsomgewing](https://github.com/anydb-run/docker): Orkestrasie vir een-enkele rekenaar- en dubbel-database-ontwikkeling, oorspronklike PostgreSQL-vergelykingsomgewing en webkonsol.
- [Versoenbaarheidstoetspakket](https://atomgit.com/anydb/compat): End-to-end-versoenbaarheidsverifikasie vir werklike drywers en oopbron-toepassings.
- [Prestasie-evaluering-werkruimte](https://atomgit.com/anydb/bench): Grondlyntoetse met gemengde lasse vir YCSB, TPC-H en objekberging.
