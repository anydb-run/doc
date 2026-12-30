# Tavo de la Relata Datumaro

Super la tavolo de objekta konservado, konstruas distribuitan relatan datumaron, nature kongruan kun PostgreSQL, kun kapablo de malpeza funkciiĝo sur unu maŝino kaj horizontala vastigo.

## Kongrueco kun PostgreSQL

- Nature kongrueca protokolo kaj ekosistemo:

  Rekte kongruas kun la liniprotokolo de PostgreSQL; per `psql` kaj la ekzistantaj peliloj de diversaj lingvoj eblas senfrikie konekti, sen la bezono deŝanĝi la aplikkodon.

  Subtenas kompletajn transakciojn, demandoptimumigon, retan tabelŝanĝon kaj logikan kopiadon; krom funkciado kiel memstara ĉefa datumaro, ĝi ankaŭ povas aboni ekzistantajn logikajn kopiadfluojn de PostgreSQL por rezervkopiado, nur-lega ŝarĝdistribuo aŭ glata migrado.

- Enkonstruitaj kromprogramoj tuj uzeblaj:

  Ni reskribis per Rust la jenajn ofte uzatajn kromprogramojn de PostgreSQL kaj rekte enkonstruis ilin en la motoron; eksteraj dinamaj bibliotekoj ne bezonas instali – simple plenumu `CREATE EXTENSION` por aktivigi ilin:

  - [pgvector](https://github.com/pgvector/pgvector): vektora konservado kaj simileca serĉado, uzata por la memoro de inteligentaj agentoj kaj semantika serĉado.
  - [pg_cron](https://github.com/citusdata/pg_cron): en-datumaraj tempigitaj taskoj, kiuj per la norma Cron-sintakso regulare plenumas SQL.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): neklara teksta kongruo kaj simileca serĉado bazitaj sur trigramoj.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): oftaj kriptaj funkcioj kiaj haŝado, ĉifrado kaj pasvorta resumo.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): generas tutmondajn unikajn identigilojn UUID en pluraj normaj formatoj.
  - [citext](https://www.postgresql.org/docs/current/citext.html): ĉenotipo, kiu ne distinktas inter majuskloj kaj minuskloj; ofte uzata por retpoŝtaj adresoj kaj uzantonomoj.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): forigas akcentsignojn de plurlingvaj signoj por faciligi unuigitan serĉadon.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): kalkulas la redakcian distancon de ĉenoj kaj la proksimecon de elparolo.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): konservas malpezan kolekton de ŝlosilaj kaj valoraj paroj en unu kolumno.

  Krome, la motoro nature subtenas tuttekstan serĉadon en la ĉina kaj en pluraj aliaj lingvoj, kaj ankaŭ provizas nature kongruan tavolon por C-ekstendoj, per kio eksteraj PostgreSQL-kromprogramoj povas esti ŝargitaj laŭbezone.

## Ŝlosilvalora Motoro Konstruita sur Objekta Konservado

- Distribuita motoro celita al objekta konservado (vidu [SlateDB](https://github.com/slatedb/slatedb)):

  Tradiciaj datumaroj rekte skribas tabelojn kaj indeksojn kiel amason da lokaj dosieroj, limigitaj de la kapacito de unu maŝino kaj de la nombro de dosiermanĝiloj.

  AnyDB, inspirite de la ideo de [SlateDB](https://github.com/slatedb/slatedb), rekte konstruas distribuitan LSM-motoron sur la tavolo de objekta konservado: skriboj unue eniras antaŭskriban logon; post kiam datumoj estas surdiskigitaj, ili formas nemuteblajn ordigitajn datumdosierojn kaj versian liston, ĉio konservata en la tavolo de objekta konservado.

  Kompare kun tradiciaj tri-kopiataj distribuitaj datumaroj (kie datumoj estas konservataj en tri kopioj, kaj ĉiu kopio estas aparte kunfandata), rektaj skriboj al objekta konservado nature heredas la avantaĝojn de erarkorekta kodo kaj travidebla kunpremado: la diskuzokupo malpliiĝas je pli ol duono, kaj la kroma malŝparo de skriboj kaj komputforto pro plurfoja kunfandado de kopioj tute malaperas.

  La fona kunfandado de datumdosieroj kaj forĵetado de rubo necesas nur unufojan plenumon; ĝin ankaŭ eblas dividi al la memstara procezo `anydb-compactd`, deplojita sur malmultekostaj maŝinoj por asinkrone plenumi la taskon, sen konkuri pri CPU kaj diskbendo kun retaj demandoj.

- Fuzio de objekta konservado kaj datumara motoro forigas la koston de malproksimaj alvokoj:

  En la kutimaj merkataj solvoj de la tipo «datumaro pluse nuba objekta konservado», ĉiu surdiskigo de logo aŭ revenigo de malvarmaj datumoj devas fari HTTPS-alvokon al ekstera S3-servo, transante domajnan analizadon, ĉifran manpremon, subskriban aŭtentikon kaj pordegan transsendon; unu demando kutime bezonas 10 ĝis 50 milisekundojn, kaj la longaj vostoj ofte atingas 50 ĝis 150 milisekundojn aŭ pli; altfrekvencaj skriboj ankaŭ generas rimarkindajn fakturojn por interfaĉaj alvokoj.

  AnyDB integras objektan konservadon kaj la datumaran motoron en unu sistemon, tute preterirante la eksteran S3-pordegan ligilon:

  Sur unuopa maŝino aŭ nodo kun miksa komputado kaj konservado, la datumara motoro rekte alvokas la tavolon de objekta konservado en la sama procezo, sen retaj seriojaj kostoj, rekte uzante lokan NVMe-legadon kaj -skribadon; unufoja veturado daŭras je la nivelo de 0,1 ĝis 0,5 milisekundoj.

  En plurnoda klastero, eĉ kiam legado kaj skribo okazas inter maŝinoj, la nodoj komunikas rekte per malpezaj binaraj longtempaj QUIC-konektoj (en la interna reto oni defaŭlte uzas neĉifritan rektan transsendon kun CRC32C-kontrolo; trans la publika reto oni laŭbezone aktivigas duflankan TLS-ĉifradon kaj aŭtentigon); en loka reto, unufoja veturado kutime daŭras ĉirkaŭ 0,5 ĝis 2 milisekundojn.

  Laŭ komprehena takso, kompare kun arkitekturoj uzantaj eksteran nuban objektan konservadon, AnyDB povas redukti la prokraston sur la du ĉefaj vojoj – sinkrona surdiskigo de transakciaj logoj kaj revenigo de malvarmaj demandoj – je 10 ĝis 50 fojojn (de plurdekoj da milisekundoj ĝis submilssekundoj aŭ 1 ĝis 2 milisekundoj), samtempe tute forigante la koston de eksteraj objektkonservaj alvokoj laŭ nombro.

  En reala benchmarko per 8-kora YCSB, la meza fino-fina prokrasto de SQL-punkta serĉo estis ĉirkaŭ 0,13 milisekundoj, kaj tiu de miksa lego-skriba ŝarĝo ĉirkaŭ 0,86 milisekundoj; la ĝenerala respondo proksimas al la nivelo de loka datumaro.

## Du-Nivela Miksa Bufermemoro kaj Laŭbezona Malvarma Legado

- Du-nivela miksa bufermemoro el memoro kaj loka disko (vidu [foyer](https://github.com/foyer-rs/foyer)):

  Por kombini la malaltan koston kaj senliman kapaciton de objekta konservado kun la malalta prokrasto de loka datumaro, la motoro, inspirite de [foyer](https://github.com/foyer-rs/foyer), efektivigis senŝlosilan du-nivelan miksitan bufermemoron por ĉiu koro.

  La unua nivelo uzas la `S3-FIFO`-bufermemoron en memoro; la dua nivelo uzas lokan NVMe-regionan diskbufermemoron. Frekvencfiltrilo certigas, ke nur ripetate alirataj varmaj datumblokoj estas konservataj sur la disko, evitante ke okazaj grandaj tabelaj skanadoj forlavu la varman bufermemoron.

  Samtempaj alvokoj por revenigi la saman datumblokon aŭtomate kunfandiĝas kaj forigas duplikaĵojn, por preventi bufermemoran kolapson pro la malvalidiĝo de varmaj datumoj.

- Granulareca laŭbezona malvarma legado:

  Kiam malvarma demando ne trafas la bufermemoron, ne neceszas elŝuti la tutan datumdosieron.

  Por punkta serĉo, datumoj estas precize alportitaj laŭ la defaŭlta 16 KB-datumbloko (agordebla de 4 ĝis 64 KB). Kiam la fino de malvarma dosiero estas unuafoje legata, la indekso kaj filtrilo estas kunfandite alportitaj en unu 64 KB-peto.

  Por gamskanado, apudaj blokoj estas aŭtomate kunfanditaj en kontinuan legadon de maksimume 1 MB, por trovi ekvilibron inter la prokrasto de malvarma starto kaj la sekvencada trafluo.

## Senstata Komputado kaj Daŭrigebla Garanto

- La komputa tavolo estas senstata: oni povas ĉiam vastigi aŭ malvastigi ĝin, kaj paneo ne kaŭzas ŝarĝon.

  La SQL-pordego, kiu prizorgas konektojn kaj plenumadon de demandoj, estas tute senstata: ĝi ne konservas ajnan lokan daŭrajn datumojn, do oni povas laŭ la trafiko ĉiam aldoni aŭ forigi nodojn.

  Ankaŭ la ŝlosil-valora komputnodoj, kiuj prizorgas legadon kaj skribadon al fragmentoj, ne dependas de lokaj diskoj por konservi aŭtoritatajn datumojn: la memora skribbufero kaj la du-nivela kaŝmemoro estas nur rapidigaj tavoloj, kiujn oni povas ĉiam forĵeti; la nodoj administras fragmentojn nur per ekskluzivaj rajtoj kun kontrakta periodo.

  Se iu komputnodo neatendite perdas elektron, estas forigata aŭ rekte malaktivigata, ne necesas homa interveno nek kopiado de la loka disko.

  Post kiam la kontrakta periodo de malnova nodo expiras (defaŭlte 15 sekundoj, agordeble laŭbezone) aŭ kiam ĝi propraŭte transdonas sian rolon, la aliaj nodoj en la klastero aŭtomate transprenas la fragmenton: unue ili atomike pliigas la epoknumeron en la objekta konservotavolo por starigi barilon kaj rekte rifuzi eventuale restintajn prokrastitajn skribojn de la malnova nodo, tiel malhelpante cerbofendon; poste ili legas la plej novan liston el la objekta konservotavolo kaj replayas la logojn, kiuj ankoraŭ ne estis skribitaj sur diskon, kaj rapide reakiras la servon.

- Garantio pri daŭrigo (nula perdo de jam konfirmitaj transakcioj):

  Ĉiuj transakciaj konfirmoj en la rilata datumbazo — ĉu ili koncernas unu fragmenton, ĉu plurajn — devas sekvi la sinkronan grupan konfirman vojon: la antaŭskribitaj logoj de pluraj samtempaj transakcioj estas kunigitaj en partioj, kaj la konfirmon de sukceso al la kliento oni sendas nur post kiam ili estas daŭre skribitaj en la objekta konservotavolo kaj la konfirmo estis ricevita.

  En klastero kun pluraj nodoj, la logoj estas redunde konservataj sur pluraj maŝinoj per la suba tavolo; tuj kiam la kliento ricevas sukcesan `COMMIT`, la konfirmitaj datumoj neniel perdiĝas, eĉ se la komputnodo perdas elektron en la sekva milisekundo (nula datumperdo); nekonfirmitaj transakcioj estas aŭtomate reruligitaj post la paneo-restarigo.

  La suba ŝlosil-valora motoro ankaŭ ofertas opcian modon de asinkrona amasa konservo sur diskon, por ke kaŝmemoraj scenaroj, kiuj toleras datumperdon dum tre mallonga fenestro kaj celas maksimuman trafluon, elektu ĝin laŭbezone; standardaj SQL-transakcioj defaŭlte strikte garantias sinkronan konservadon sur diskon.

## Realigo de distribuataj transakcioj

- Sen centra horloĝ-servo kaj kun plurversiaj momentbildoj:

  AnyDB ne dependas de sendependa centra horloĝ-servilo, tiel evitante la unuopan ŝtoppunkton kaj la kromajn vetur-revenajn komunikojn por akiri tempomarkojn inter nodoj.

  Ĉiu nodo uzas miksan logikan horloĝon (HLC) por generi tutmonde monotone kreskajn versiajn tempomarkojn; ĉiuj datumoj estas konservataj en pluraj versioj laŭ ŝlosilo plus tempomarko, kaj legpetoj rekte legas la respondan momentbildan version, do legado kaj skribado ne malhelpas unu la alian.

- Loka skribbufero kaj malpezaj konservpunktoj:

  Modifoj dum la plenumado de transakcio estas unue buferitaj en la loka supermettavolo kaj ne poluas la suban konservadon antaŭ la konfirmo.

  Ennestitaj `SAVEPOINT` kaj partaj reruligoj nuligas nur la ŝlosilojn modifitajn de la koncerna subtransakcio; la kosto estas proporcia al la kvanto de ŝanĝoj en la subtransakcio, kio taŭgas por kompleksa negoca logiko kaj erartraktado.

- Rapida vojo sen kunordigo por unu fragmento:

  Plej multaj transakcioj koncernantaj unu datumbazon aŭ unu fragmenton ne bezonas lanĉi la kompleksan du-fazan konfirmon.

  Se ĉiuj modifoj de konfirmo troviĝas en la sama fragmento, la motoro rekte sinsekve kontrolas skribajn konfliktojn kaj antaŭkondiĉojn ene de la fragmento; per unu sinkrona grupa konfirmo ĝi skribas en la logon kaj la ŝanĝoj atomie validiĝas, sen kromaj registroj pri transakcia stato kaj sen kosto de internoda kunordigo.

- Du-faza konfirmo laŭbezone por pluraj fragmentoj:

  Kiam transakcio samtempe modifas plurajn fragmentojn, ĝi aŭtomate supreniras al du-faza konfirmo, kies unika atoma konfirmopunkto estas la ĉefŝlosilo:

  Unua fazo (preparo): intencolokoj (registrantaj la pozicion de la ĉefŝlosilo kaj ĝian expirtempon) kaj atendantaj registroj estas samtempe skribataj en ĉiuj partoprenantaj fragmentoj kaj sinkrone konservataj sur diskon; se iu fragmento trovas konflikton, ĝi tuj interrompas kaj forigas la intencolokojn.

  Dua fazo (atoma konfirmo laŭ la ĉefŝlosilo): la konfirmita stato kaj la konfirmtempomarko estas skribataj en la fragmenton, kie troviĝas la ĉefŝlosilo, kaj sinkrone konservataj sur diskon. Tuj kiam ĉi tiu paŝo sukcesas, la tuta distribuata transakcio atomie validiĝas; eĉ se la kunordiga nodo paneas tiam, postaj petoj, kiuj trovas restintajn intencolokojn, aŭtomate kontrolas la staton de la ĉefŝlosilo, antaŭenigas la konfirmon aŭ forigas la eksvalidiĝintajn lokojn.

  Tria fazo (validiĝo en la ceteraj fragmentoj): la intencolokoj en la aliaj partoprenantaj fragmentoj estas samtempe konvertataj en oficialajn datumversiojn, kaj la lokaj registroj estas forigitaj.

- Plenaj izolecaj niveloj kaj pesimismaj vicolokoj:

  Ĝi origine subtenas la normojn de PostgreSQL: `READ COMMITTED` (defaŭlte, ĉiu instrukcio legas la plej novan jam konfirmitan momentbildon), `REPEATABLE READ` (izoleco per transakcia momentbildo) kaj distribuata `SERIALIZABLE` (konfirmtempa kontrolado de la legado-kolekto kaj la predikata epoko por malhelpi skriban malŝoviĝon).

  Ĝi ankaŭ subtenas `SELECT ... FOR UPDATE` kaj `FOR SHARE` por pesimismaj vicolokoj; ĝisdatigoj de popularaj vicoj kun granda konkurenco estas rekte metataj en vicon por akiri lokojn, tiel evitante senutilan turniron pro optimisma repripeto.

## Senlimaj datumbazoj kaj senlimaj tabuloj

En origina PostgreSQL, por ĉiu nova datumbazo aŭ tabulo necesas krei novan direktorion en la dosiersistemon, plurajn fizikajn dosierojn kaj kopii la sistemajn katalogojn; tio okupas plurajn MB da disko kaj rimarkindan konstantan memoron kaj dosierajn pruntojn, kaj kiam la nombro atingas dekojn da miloj, ĝi povas kolapsigi la nodon.

En AnyDB, ĉiu organizaĵo, datumbazo kaj tabulo estas nur malpeza numerita prefikso en la unuigita ordita ŝlosilspaco; ĉiuj datumvicoj, indeksoj kaj sistemaj katalogoj estas konservataj per unuigita ŝlosil-valora enkodado.

Kreado de datumbazo aŭ tabulo ne kreas fizikajn dosierojn nek asignas sendependan procezon aŭ fiksan memorpulon: nova malplena organizaĵo aŭ datumbazo aldonas nur ĉirkaŭ 1 KB da metadatumoj sur diskon; nova malplena tabulo aldonas nur kelkcent bajtojn da metadatumoj pri la tabulstrukturo.

Metadatumoj kaj datumblokoj estas ŝarĝataj laŭbezone dum funkciado kaj aŭtomate forigitaj kiam ili senaktivas. Eĉ se en la klastero kuŝas milionoj da datumbazoj kaj tabuloj kreitaj de agentoj kaj longe senaktivaj, la memorokosto sen petoj estas preskaŭ nula; kiam peto alvenas, la sistemo tuj respondas, kaj dum eksplodo de negoca ŝarĝo la sama suba fragmenta mekanismo aŭtomate horizontale vastiĝas.

## Longtempaj planoj

Poste oni vastigos la saman suban bazon por subteni ankaŭ la protokolojn de Valkey, MariaDB kaj Oracle.

Ĉi tio ne estas simple enmeti plurajn datumbazojn en la saman procezon, sed rezulto de la malkupla arkitekturo de la suba tavolo:

- Malkuplo inter protokolo kaj konservada plenumo:

  La objekta konservotavolo, la ŝlosil-valora sistemo por distribuataj transakcioj, indeksoj, plena-teksta serĉado, kaj la ĝeneralaj planilo kaj plenumilo de SQL-demandoj estas ĉiuj malkuplitaj de la specifaj datumbazaj protokoloj.

  Por aldoni novan datumbazan protokolon, necesas nur realigi la respondan retan protokolon kaj adapti la sintaksan dialekton; oni povas rekte reuzi la jam kontrolitan konservadan kaj plenan kernon.

- Unuigita plur-luanta izoleco kaj ŝlosilspaco:

  La retaj aŭskultiloj, organizaĵa izoleco, permeskontrolado kaj realtempa mezurado de uzado estis abstraktitaj laŭ la motorotipo jam ekde la komenca projektado; diversaj protokoloj konservas datumojn sub sendependaj ŝlosilspacaj prefiksoj kaj ne malhelpas unu la alian.

  Kiam diversaj datumbazaj protokoloj estos aktivigitaj estonte, oni ankoraŭ bezonos nur unu konservan klasteron kaj unu operacian sistemon, sen neceso aparte deploji kaj sekurkopii ĉiun datumbazon.

## Sekva paŝo

- [Tempo de funkciado de funkcioj kaj etendaj servoj](./runtime.md): eksciu pri senserveraj funkcioj en la sama procezo, tempigataj taskoj kaj infrastrukturo por retejaj backendoj.
- [Aktivigo de PostgreSQL kaj permesoj](../pg/provision.md): kreu organizaĵojn, datumbazojn kaj rolojn, kaj aktivigu enkonstruitajn etendojn.
- [Konekto kaj ĉiutaga uzado](../pg/usage.md): uzu `psql`, lingvajn stirilojn, vektoran serĉadon, tempigatajn taskojn kaj fakturajn demandojn.
- [Reta klastero](../deploy/cluster.md): deploju tri-nodan altdisponan klasteron aŭ klasteron kun apartigita komputado kaj konservado.
