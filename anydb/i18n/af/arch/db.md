# Relasioneledatabasislaag

Bo-oor die objekstowarlaag word 'n gedistribueerde relasionele databasis gebou wat inheems versoenbaar met PostgreSQL is, wat sowel ligte enkelmasjien-bedryf as horisontale opskaling dien.

## Versoenbaarheid met PostgreSQL

- Inhemse protokol- en ekosisteemversoenbaarheid:

  Direk versoenbaar met die PostgreSQL-lynprotokol; `psql` en bestaande drywers in verskeie tale kan naatloos verbind word sonder om sakekode te herskryf.

  Ondersteun volledige transaksies, navraagoptimalisering, aanlyn tabelwysigings en logiese replikasie; benewens werking as 'n onafhanklike primêre databasis kan dit ook bestaande PostgreSQL-logiese replikasiestrome inteken vir rugsteun, slegs-lees-afleiding of gladde migrasie.

- Klaar-om-te-gebruik ingeboude byvoegings:

  Ons het die volgende algemeen gebruikte PostgreSQL-byvoegings met Rust herskryf en direk in die enjin ingebou; eksterne dinamiese biblioteke hoef nie geïnstalleer te word nie, voer slegs `CREATE EXTENSION` uit om dit in te skakel:

  - [pgvector](https://github.com/pgvector/pgvector): Vektorstowering en gelykheidsoektogte, gebruik vir agentgeheue en semantiese soektogte.
  - [pg_cron](https://github.com/citusdata/pg_cron): Ingeboude getyde take in die databasis wat SQL gereeld volgens die standaard-Cron-sintaks uitvoer.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Teken-vasvange en gelykheidsoektogte gebaseer op trigramme.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Algemene kriptografiese funksies soos hasering, kodering en wagwoordopsommings.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Genereer universele unieke identifikasies (UUID's) in verskeie standaardformate.
  - [citext](https://www.postgresql.org/docs/current/citext.html): 'n Tekenreegstipe wat hoof- en kleinletters ignoreer, algemeen gebruik vir e-posadresse en gebruikersname.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Verwyder aksenttekens uit veeltaaltekens om eenvormige soektogte te vergemaklik.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Bereken tekenreeks-redigerafstande en uitspraakgelykheid.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Berg ligte sleutel-waardeversamelings binne 'n enkele kolom.

  Daarbenewens ondersteun die enjin inheems volledige-teksoektogte in Chinees en verskeie tale, en verskaf ook 'n inhemse C-uitbreidingsversoenbaarheidslaag waarmee eksterne PostgreSQL-byvoegings na behoefte gelaai kan word.

## Sleutel-waarde-enjin op objekstowering gebou

- 'n Gedistribueerde enjin wat op objekstowering gemik is (verwys na [SlateDB](https://github.com/slatedb/slatedb)):

  Tradisionele databasisse skryf tabelle en indekse direk na 'n aantal plaaslike lêers, en word deur die kapasiteit van 'n enkele masjien en die aantal lêerhandvatsels beperk.

  AnyDB volg die benadering van [SlateDB](https://github.com/slatedb/slatedb) en bou die gedistribueerde LSM-enjin direk bo-oor die objekstowarlaag: skrywings gaan eers na die voorafskryfjoernaal; nadat data na die skyf gespoel is, vorm dit onveranderlike, geordende datalêers en weergawelyste, wat alles in die objekstowarlaag neergeslaan word.

  Vergeleke met tradisionele gedistribueerde databasisse met drie replika's (waar data in drie kopieë gestoor word en elke kopie onafhanklik saamgevoeg word), erf 'n direkte implementering op die objekstowarlaag vanself die voordele van uitwisingskodering en deursigtige kompressie. Dit bespaar meer as die helfte van die skyfruimte en elimineer ook die oortollige skryf- en rekenkragverbruik wat deur die herhaalde saamvoeging van verskeie replika's veroorsaak word.

  Agtergrondsaamvoeging en vullisversameling van datalêers hoef net een keer uitgevoer te word; dit kan ook na die onafhanklike proses `anydb-compactd` verskuif word, wat op goedkoop masjiene asinkronies voltooi word sonder om die CPU- en skyfbandwydte van aanlyn navrae in beslag te neem.

- Integrasie van objekstowering en die databasisenjin, wat afstandaanroepkoste uitmaak:

  Die algemene "databasis plus wolk-objekstowering"-oplossings op die mark moet elke keer wanneer joernaaldata na die skyf geskryf word of koue data na die bron teruggevoer word, 'n HTTPS-aanroep na 'n eksterne S3-diens doen. Dit behels domeinnaamoplossing, kriptografiese onderhandeling, handtekeninggoedkeuring en poortaaldoorgifte; 'n enkele versoek neem gewoonlik 10 tot 50 millisekondes, met langstertwaardes wat dikwels 50 tot 150 millisekondes of meer bereik. Hoëfrekwensieskrywings veroorsaak ook aansienlike koppelvlakaanroepfaktura's.

  AnyDB integreer objekstowering en die databasisenjin in een stelsel en omseil die eksterne S3-poortaalroete volledig:

  Op 'n enkele masjien of 'n gemengde reken-en-stoor-knooppunt roep die databasisenjin die objekstowarlaag direk binne dieselfde proses aan, met nul netwerkseerialiseringskoste; lees- en skryfoperasies gebruik direk plaaslike NVMe-toegang, met 'n enkele heen-en-weer-tyd op die 0,1 tot 0,5 millisekondes-vlak.

  In 'n meerknooppuntkluster kommunikeer knooppunte selfs oor masjiengrense heen direk met ligte QUIC-binêre langverbindinge (binne die plaaslike netwerk word standaard onversleutelde direkte oordrag met CRC32C-verifikasie gebruik; oor die openbare internet word tweerigtings-TLS-kodering en -verifikasie na behoefte ingeskakel). Heen-en-weer-tye binne 'n plaaslike netwerk is gewoonlik 0,5 tot 2 millisekondes.

  Volgens 'n algehele raming kan AnyDB, vergeleke met 'n argitektuur wat eksterne wolk-objekstowering gebruik, die vertraging op die twee kernpaaie—transaksiejoernaal-sinkrones neerslag en koue navraag-terugvoer na die bron—gewoonlik met 10 tot 50 keer verminder (van tientalle millisekondes tot submillisekondes of 1 tot 2 millisekondes), terwyl die per-versoek-koste van eksterne objekstowering volledig uitgeskakel word.

  In 'n 8-kern YCSB-benchmark is die mediaan-einde-tot-einde-vertraging vir SQL-puntnavrae ongeveer 0,13 millisekondes, en vir gemengde lees-en-skryflaai ongeveer 0,86 millisekondes; die algehele reaksie is naby dié van 'n plaaslike databasis.

## Tweevlak-hibriede kaskader en koue lees na behoefte

- Tweevlak-hibriede kaskader met geheue en plaaslike skyf (verwys na [foyer](https://github.com/foyer-rs/foyer)):

  Om sowel die lae koste en onbeperkte kapasiteit van objekstowering as die lae vertraging van 'n plaaslike databasis te behaal, het die enjin, met verwysing na [foyer](https://github.com/foyer-rs/foyer), 'n per-kern slotvrye tweevlak-hibriede kaskader geïmplementeer.

  Die eerste vlak gebruik 'n `S3-FIFO`-kaskader in geheue; die tweede vlak gebruik 'n plaaslike NVMe-skyfgediens-kaskader, en 'n frekwensiefilter sorg dat slegs herhaaldelik toeganklike warm datablokke na die skyf geskryf word, sodat sporadiese skandeeraksies op groot tabelle nie die warm kaskader leegmaak nie.

  Gelyktydige versoek om dieselfde datablok van die bron af te haal, word outomaties saamgevoeg en gedupliseer om te voorkom dat die uitskakeling van warm data 'n kaskader-ineenstorting veroorsaak.

- Fynkorrelige koue lees na behoefte:

  Wanneer 'n koue navraag nie in die kaskader voorkom nie, hoef nie die hele datalêer afgelaai te word nie.

  Vir puntnavrae word data presies volgens die standaarddatablok van 16 KB (aanpasbaar van 4 KB tot 64 KB) opgelaai. Wanneer die einde van 'n koue lêer vir die eerste keer gelees word, word die indeks en filter saam in 'n enkele 64 KB-versoek teruggehaal.

  Reesskanneerbeurte voer aangrensende blokke outomaties saam tot aaneenlopende leesoperasies van hoogstens 1 MB, wat koue-opstartvertraging en opeenvolgende deurset in balans hou.

## Toestandslose berekening en duursaamheidsgarantoe

- Die berekeningslaag is toestandloos; skale enige tyd op of af, en uitval dra geen last nie:

  Die SQL-gateway wat vir verbindings en navraaguitvoering verantwoordelik is, is heeltemal staatloos; daar word geen volhoubare data pla

  Die sleutel-waarde-berekeningstae wat shard-les- en skryfbeskikbare is, vertrou ook nie op plaaslike skywe om outoritêre data te bewaar nie: geheue-skryfbuffe en twee-vlak-kasse is slegs versnellerlae wat enige tyd kan weggewerp word; die stae bedien slegs shards deur middel van huurgebaseerde eksklusiwiteit.

  Enige ongewensde kragverlies, beëindiging of deaktivering van 'n berekeningstae vereis geen handmatige redding of kopieëring van die plaaslike skyf nie.

  Nadat 'n ouer stae se huurtermyn verstryk (standaard 15 sekondes, aanpasbaar) of dit aktief oorhandig, neem ander stae in die kluster outomaties die shard oor: eers word die epooknommer in die objeekstoorlaag atoomdig verhoog as 'n spog, sodat moontlike uitgestelde skrywings van die ouer stae direk geweier word om split-brain te voorkom; daarna word die nuutste manifest uit die objeekstoor gelees en die nog nie op die skyf geskryf log herspeel, sodat diens vinnig herstel word.

- Persistensiegewaarborg (nul verlies van toegewysde transaksies):

  Alle transaksietogewysings van die relasionele databasis – of dit nou 'n enkele shard of oor meerdere shards strek – word streng via die sinkrone groep-togewysingpad gedwing: die voor-skryflogs van verskeie gelyktydige transaksies word in 'n batch gekombineer en moet wag totdat die persistente skryf na die objeekstoorlaag bevestig is, voordat sukses aan die kliënt teruggegee word.

  In 'n multi-stae-kluster word logs via onderliggende multi-maaskin-redundante skrywings op skyf bewaar; sodra die kliënt `COMMIT`-sukses ontvang, verloor selfs die volgende millisekonde se kragverlies van 'n berekeningstae nie reeds toegewysde data nie (nul data-verlies), en ontoewysde transaksies word outomaties teruggerol ná storing-herstel.

  Die onderliggende sleutel-waarde-enjin behou ook 'n opsionele asinkrone batch-skyf-skryfmodus, vir kas-tipes scenario's wat 'n uiters kort venster van data-verlies kan verdra en uiterste deurgangstempo soek, terwyl standaard SQL-transaksies per verstek streng sinkrone skyf-skrif waarborg.

## Gedistribueerde transaksie-implementasie

- Geen sentrale tydstempel en multi-weergawe-snapshot nie:

  AnyDB vertrou nie op 'n onafhanklike sentrale tydstempelserver nie, wat 'n sentrale enkele punt van faal en ekstra rondes vir tydstempels oor stae vermy.

  Elke stae gebruik 'n gemengde logiese klok (HLC) om 'n globale monotonisendende weergaetydstempel te genereer; alle data word volgens sleutel-plus-tydstempel in multi-weergawes bewaar, leesaanduidings lees direk die ooreenkomsende snapshot-weergawe, en lees en skryf blok mekaar nie.

- Plaaslike skryfbuffe en ligte stelpunte:

  Wyserings tydens transaksie-uitvoering word eers in 'n plaaslike oorklaag gebuffer en besmoeg die onderliggende stoor nie vóór togewysing nie.

  Geneste `SAVEPOINT` en plaaslike terugrols ongedaan maak slegs die sleutels wat deur daardie subtransaksie self gewysig is; die oopkoms is eweredig aan die subtransaksie se wyserik, wat geskik is vir komplekse sakelogiëk en uitsonderinghantering.

- Enkele-shard nul-kordinasie vinnige pad:

  Die meeste enkele-databasis of enkele-shard transaksies benodig nie 'n komplekse twee-fase togewysing om aan te stoot nie.

  By togewysing, indien alle wyserings in dieselfde shard val, verifieer die enjin direk binne die shard skryf-konflikte en voorvoorwaardes, en skryf een enkele sinkrone groep-togewysing tot die log wat atoomdig van krag word, sonder bykomende transaksie-toestandopskrif en sonder oor-stae kordinasie-opekoms.

- Oor-shard soosvereis twee-fase togewysing:

  Wanneer 'n transaksie gelyktydig meer as een shard wysig, word dit outomaties opgewaardeer na 'n twee-fase togewysing met die primêre sleutel as die enkele atoom-togewysingpunt:

  Eerste fase (bereid): Gelyktydig skryf persistente intensiesluitsels (wat die primêre sleutelligging en versagtingstyd registreer) en wagrende rekords na alle deelnemende shards en skryf sinkroon; indien enige shard 'n konfleksie ontdek, word dit onmiddellik gestaak en die intensiesluitsels skoon gemaak.

  Tweede fase (primêre sleutel atoom-togewysing): Skryf die toegewysde toestand en togewysingstydstempel na die shard waar die primêre sleutel is, en skryf sinkroon. Sodra hierdie stap sukses is, word die hele gedistribueerde transaksie as atoomdig van krag verklaar; selfs al crash die kordinasiestae op daardie oomblik, sal latere versoekies wat resensiale intensiesluitsels lees outomaties die primêre sleuteltoestand naskat en togewysing bevorder of verouderde sluitsel skoonmaak.

  Derde fase (sekondêre shards van krag): Gelyktydig skakel die intensiesluitsels van die ander deelnemende shards na formele data-weergawes om en word die sluitselopname skoon gemaak.

- Volledige isolasieniweau's en pessimistiese ry-sluitsels:

  Ondersteun inheems die PostgreSQL-standaard `READ COMMITTED` (standaard, elke stelling lees die nuutste toegewysde snapshot), `REPEATABLE READ` (transaksievlak snapshot-isolasie) en gedistribueerde `SERIALIZABLE` (by togewysing word die leesversameling en predikaat-epook geverifieer om skryf-skas te voorkom).

  Ondersteun gelyktyd `SELECT ... FOR UPDATE` en `FOR SHARE` pessimistiese ry-sluitsels; hoë-kompetisie hot-spot ry-opdaterings word direk in 'n slag geplaas vir sluiting, wat optimistiese hervatting-ronde voorkom.

## Oneindige databasis en oneindige tae

Inheemse PostgreSQL moet vir elke nuwe databasis of tafel nuwe gidses, verskeie fisiese lêers op die lêerstelsel skep en stelselgidses kopeer, wat verskeie MB skyf en aansienlike permanente geheue en lêerklepsels gebruik; as dit tot duisende uitbrei, word die stae oorweldig.

In AnyDB is elke organisasie, databasis en tafel slegs 'n ligte getalvoorvoegsel in 'n samehangende gesorteerde sleutelruimte, en alle rydata, indekse en stelselgidses word in 'n samehangende sleutel-waarde-opskrif bewaar.

Databasis- en tafelskepping skep geen fisiese lêers nie, allokeer geen onafhanklike prosesse of vaste geheuepoele nie: 'n nuwe leë organisasie of databasis voeg slegs ongeveer 1 KB metadata by op die skyf; 'n nuwe leë tafel voeg slegs 'n paar honderd bytes tafelstruktuur-metadata by.

Uitvoertyd-metadata en datablokke word soosvereis gelaai en outomaties verwerp wanneer hulle inaktiv is. Selfs al bevat die kluster miljoene databasise en tae deur intelligensies geskep wat langdurig slaap, is die geheue-opekoms byna nul sonder versoekies, en word versoekies onmiddellik gedien; by sak-uitbruite skakel dieselfde onderliggende shard-meganisme outomaties horisontaal uit.

## Verre-term plan

Later word Valkey-, MariaDB- en Oracle-protokol-onthouding op dieselfde basis uitbrei.

Dit is nie 'n eenvoudige saamvoeging van meerdere databasise in dieselfde proses nie, maar spruit uit die ontkoppelingsontwerp aan die onderkante:

- Protokol- en stooruitvoering-ontkoppeling:

  Objekstoor, gedistribueerde transaksie-sleutel-waarde, indekse, voltekst-soektog, en die universele SQL-opsigplan en -uitvoerder, almal is ontgekoppel van spesifieke databasis-lynprotokols.

  'n Nuwe databasisprotokol in te sluit vereis slegs die implementasie van die ooreenkomsende netwerkprotokol en sintaksdialek-aanpassing, en hergebruik direk die bewaarde stoor- en uitvoerkern.

- Samehangende multi-huurder- en sleutelruimte-isolasie:

  Netwerkluisteling, organisasie-isolasie, regteverifikasie en reële tyd-verbruik-meting word reeds van ontwerp af per enjintipe abstrak, en verskillende protokols bewaar data onder onafhanklike sleutelruimte-voorvoegsele sonder mekaar te store.

  Wanneer verskeie databasisprotokols in die toekoms geaktiveer word, sal steeds net dieselfde stoor-kluster en bedryfstelsel onderhou hoef te word, sonder om elke databasis afsonderlik te implementeer en te stuur.

## Volgende stap

- [Funksie-uitvoertyd en uitbreidingsdiens](./runtime.md): Verken serverlose funksies, geskeduleerde taake en webtuiste-agterkantsinfrastruktuur in dieselfde proses.
- [PostgreSQL-aktivering en regte](../pg/provision.md): Skep organisasies, databasise, rolle en aktiveer ingeboude uitbreidings.
- [Verbinding en daaglikse gebruik](../pg/usage.md): Gebruik `psql`, taal-stuurprogramme, vektorkoortsog, geskeduleerde taake en faktuur-navraag.
- [Linie-kluster](../deploy/cluster.md): Implementeer 'n drie-stae hoë-beskikbaarheids- of stoor-berekendingskeide-kluster.
