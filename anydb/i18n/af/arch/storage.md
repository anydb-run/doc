# Objekstoorlaag

Die objekstoorlaag is die aanhoudende fondament van die stelsel; dit gebruik 'n gelykstaande-knoppies-ontwerp wat konsensus kan vestig sonder eksterne dienste, stoor data met foutkorrigenderende kode en gelaagde deursigtige kompressie, en ondersteun on-line termiese uitbreiding sonder dienstopstanding.

## Kompatibel met S3-protokol

- Standaardklemme wat out-dos klaar werk:

  Die stelsel is outomaties kompatibel met S3-protokol en ondersteun handtekening-outentikasi, segment-ooplaai, weergawebeheer, bedienerkant-versleuteling, toegangsbeleid, kruisdomaine-instelling en outomatiese lewensiklus-verouderingsopskoon.

  Bestaande S3-kliënte en gereedskap in verskeie programmeertale kan sonder aanpassings direk koppel.

- Geïntegreerde optimalisering van groot en klein objekte:

  Klein objekte word outomaties ingepak en saamgevoeg voor skrywing om te voorkom dat 'n groot aantal klein lêers die indeks oormatig belas; groot objekte gebruik stroom-lees-en-skrif sonder om die hele lêer in geheue te kassere.

  Stoorhouers en objek-metadata hergebruik die gedistribueerde sleutel-waarde-laag; werklike datablokke word direk na die objekstoorlaag geskryf.

## Foutkorrigenderende-kode-opberging

- Fleksibel konfigureer volgens klustermaat:

  Foutkorrigenderende kode verdeel 'n data-eenheid in `K` datablokke en bereken `M` kontroleblokke – `K+M` fragmente in totaal – wat versprei oor verskillende knoppies of skywe gestoor word.

  Of die beskadigde fragment 'n datablok of kontroleblok is: so lank nie meer as `M` fragmente gelyktyd beskadig word nie, kan die oorspronklike data volledig uit enige `K` oorblywende fragmente herstel word.

  Byvoorbeeld `2+1` (3 fragmente in totaal): as enige een beskadig, kan die oorblywende twee herstel; `4+2` (6 fragmente in totaal): selfs as twee gelyktyd beskadig word, kan die data volledig herstel word.

  Enkeleskorter gebruik standaard direkte skryf (`1+0`), sonder enige ekstra redundantie.

  Hoe meer knoppies in die kluster, hoe meer kan kontroleblokke oor datablokke versprei word, wat die effektiewe opbergingskoste per eenheid verlaag.

  'n Klein kluster van 3 knoppies kan `2+1` konfigureer – slegs 1,5 keer ruimte benodig, 50% skyfruimte bespaar teenoor triple kopie; 6 skywe of meer kan `4+2` konfigureer, wat dieselfde 1,5 keer ruimte met die vermoë om twee skyffale gelyktyd te verdra; 'n groot kluster van 10 skywe of meer kan `8+2` of `16+4` konfigureer – slegs 1,25 keer ruimte, meer as 58% skyfruimte bespaar teenoor triple kopie.

- Oorslaan van stadse skywe en gelyktydige lees:

  Die stelsel volg die gesondheidstoestand van elke skyf in regte tyd en sla stadse of gestoorde skywe outomaties oor.

  Tydens lees word gelyktyd van verskeie skywe gelaa; sodra `K` fragmente verkry is, word die volledige data onmiddellik saamgestel sonder dat een stadse skyf die algehele respons vertraag.

- Agtergrond-selfherstel en outomatiese opsy-gewing:

  Agtergrondprosesse inspekteer en herstel beskadigde of ontbrekende data-fragmente gereeld.

  Wanneer druk op lewens-lyne gedetecteer word, traag selfherstel-take outomaties af en gee opsy aan bedrywings-bandwyte.

## Gelaagde deursigtige kompressie

- Kompressie volgens kou-warm-kategorieë:

  Die onderliggende laag integreer `mzstd` (Zstandard) en LZ4, albei in suiwer Rust geïmplementeerd.

  Warme data gebruik ultrasonde kompressie om latency te behou; warm-koue data gebruik hoë-kompressieverhouding-`mzstd` met gedeelde woordeboek-ondersteuning; vir algemene data soos databaserekords, JSON, loglêers en teks kan gewoonlik nog 50% tot 75% ruimte bespaar word.

- Outomatiese oorslaan van onkomprimeerbare data:

  Herken outomaties reeds gekomprimeerde formate soos JPEG, PNG, WebP, MP4, GZIP, asook versleutelde hoë-entropie-data; as kompressie nie help nie, word data ongewysig na skyf geskryf sonder CPU-verspilling; as die kompressievoordeel baie klein is, word die oorspronklike inhoud outomaties gestoor.

- Gekombineerde kostebesparing:

  Foutkorrigenderende kode gekombineer met deursigtige kompressie verminder die skyfgebruik vir algemene teks en gestruktureerde data gewoonlik tot 'n kwart tot 'n agste van die tradisionele ongekomprimeerde triple-kopie-aanpak.

## On-line termiese uitbreiding en elegante offline

- Nuwe poel se on-line opgradering (bv. `2+1` na `8+2`):

  Die `K+M` op skyf vir bestaande stoorpoele is vergrendel; uitbreiding benodig nie dat ou skywe afgebreek en data herberekend word nie.

  Nadat die kluster van klein na groter skaal uitgebrei word, hoef nuwe masjiene net volgens 'n wyer, meer ruimtebesparende verhouding (bv. `8+2`) as nuwe poel georganiseer te word; nadat die stelsel bevestig dat alle nuwe knoppies aanlyn is, die skyftelling ooreenstem en geen adreskonflikte bestaan nie, kan die poel atomies aanlyn kom – sonder enige dienstopstanding.

  Elke knoop se agtergrondprosesse monitor die klustertopologie voortdurend; wanneer knoppies bygevoeg, verwyder of adressewissel word, word verbindinge outomaties termies verfris sonder diens-heroprigting.

- Gewigsgebaseerde nuwe data-afleiding:

  Elke poel kan onafhanklike skryf-gewigte hê. Nadat 'n nuwe poel aanlyn kom, word die gewig verhoog sodat nuwe data outomaties na die meer ruimtebesparende nuwe poel vloei; ou data bly in die oorspronklike poel en word normaal geleen.

- Bepaalde-spoed ontleeg en veilige pensioen van ou poel:

  Wanneer 'n ou `2+1`-poel of oud masjiene uitskakeer word, stel die ou poel se gewig na 0 om in ontleeg-stand te gaan.

  Agtergrondprosesse beperk die spoed waarmee ou data na die nuwe poel verskuif; hervatting vanaf breekpunt en inhoudverifikasie word ondersteun. Na indekswisseling word ou data verwyder; by gelyktydige skryf word outomaties opsy gegee; nadat alles verskuif is, kan die ou poel veilig gepensioneer of oud masjiene herwin word.

## Konsensusprotokol en konsekwente rotering

- QuePaxa getuie-konsensus:

  Gebaseer op selfontwikkelde [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) bestuur klusterlede, fragment-toewysing en primêr-standby-skakeling, sonder 'n aparte metadata-kluster.

  Onder normale omstandighede bevestig een rondte netwerkkommunikasie die opdraag; by netwerkskommeling of knoopfale word outomaties konvergensie geaktiveer om brein-kloofing te voorkom.

- MementoHash konsekwente rotering:

  Gebaseer op [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) karteer fragmente gelykmatig oor alle knoppies, sonder 'n swaar virtuele-knoppie-ring te handhaaf.

  Wanneer knoppies bygevoeg of verwyder word, word slegs die beïnvloede klein dataportie geskuif, om te voorkom dat uitbreiding 'n volledige data-omsweping oor die hele netwerk veroorsaak.

## Plaatslike gids en Linux-rale-skyfse direkte skryf

Plaaslik word die gids direk geleen en geskryf, out-dos werk.

Linux-produksieklusters kan kale skywe direk oorneem en die lêerstelsel oorslaan om ekstra oorkomste te verminder.

## Volgende stap

- [Relasiedatabasis-laag](./db.md): Leer oor die gedistribueerde sleutel-waarde-enjin wat op objekstoor gebou is, twee-vlak kassering en PostgreSQL-kompatibele implementasie.
- [Objekstoor-aktivering en verspreiding](../storage/provision.md): Konfigureer stoorpoele en toegangssleutels.
- [Lees-skrif en kliëntkoppeling](../storage/usage.md): Gebruik AWS CLI en SDK om objekte te lees en skryf.
- [On-line uitbreiding en bedrywighede](../storage/ops.md): Vooraans, nuwe poel aanhang, gewig-afleiding en ontleeg van ou poel.
- [Konfigurasie-lêer-verwysing](../deploy/config.md): Sien die volledige konfigurasie-item-verduidelikings vir `obj.nt` en `s3.nt`.
