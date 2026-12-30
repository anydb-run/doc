<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klaku por provi la distribuitan datumbazon AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

En la epoko de arteficia inteligenteco, la ĉefaj uzantoj de datumbazoj iĝas agentoj anstataŭ homoj.

Unu dialogo, unu tasko, unu aplikaĵa generado; datumbazoj estas kreataj ĉiame kaj ĉie, konstante kreskantaj.

Tiu nova modelo de senfinaj datumbazoj rekte rompas la tradician arkitekturon de datumbazoj:

- Masmaj mikroduoj, kiujn ne eblas subteni:

  Tradiciaj datumbazoj asignas procezojn, komunan memoron kaj konektujojn laŭ instanco; eĉ sentaska ekzistado okupas grandan kvanton da memoro.

  Funte de la senfinaj mikroduoj, kiuj estas kreataj ĉiam kaj longatemaj dormantaj, nek aŭarataĵoj nek fakturoj kalkuliĝas.

- Alta komplekseco de funkciado:

  Kun la malkreskantaj kostoj de disvolvo, «krei retservilon per unu frazo» iĝas normala.

  Krei mediojn por agentoj kaj agordi ŝlosiloj fariĝas novaj operaciaj kostoj.

  Datumbazoj, objekta konservado, domajnoj, atestiloj, retpoŝto kaj horloĝigitaj taskoj, kaj tiel plu.

  Multaj servoj agas sendependaj, kaj la manuteno estas altkosta.

- Limitebleco de skalebleco:

  Solvo reprezentata de [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) baziĝas sur SQLite kaj objekta konservado; kvankam ĝi komencas lege, la kapacita limo de unu datumbazo estas nur 10 GB, kaj la skribado ankaŭ estas limigita per unuopa punkta sekvenco.

  Kiam ajn la trafiko de iu laŭvole kreita apliko eksplodas kaj la datumoj rapide kreskas, ĝi baldaŭ renkontos la arkitekturajn plafonojn de kapacito kaj trafluoj.

Nova epoko bezonas novan arkitekturon.

AnyDB naskiĝis por tio, konstruita de nulo bazite sur Rust.

## Teknika arkitekturo

AnyDB = objekta konservado + datumbazo + ekzecaĵo por sen-servilaj funkcioj + horloĝigitaj taskoj + retpoŝta servilo + aŭtomatizado de atestila peto + domajna solvo + …

### Objekta Konservada Piko

La objekta konservada piko estas la persista bazo de la tuta sistemo, kun par-dizajno; ĝi ne dependas de eksteraj servoj por starigi konsenson, uzas korektajn kodojn kaj nivelajn travideblajn kompremojn por konservi datumojn, kaj subtenas sen-paŭzan varman skalon.

#### Kongruo kun la S3 protokolo

- Laŭnormaj interfaĉoj pretas uzeblaj ekde la komenco:

  Eksteraj konektoj nature kongruas kun la S3 protokolo, subtenante subskriban aŭtentigon, pecetitan alŝutadon, versian kontrolon, servila-nivlan ĉifradon, alirajn strategiojn, interdomenan konfiguracion kaj aŭtomatan forigon de eksplodinta vivodaŭro.

  Ekzistantaj S3 klientoj kaj iloj de diversaj programlingvaĵoj konektas rekta kaj sen ŝanĝoj.

- Unuiga optimumigo de grandaj kaj malgrandaj objektoj:

  Malgrandaj objektoj aŭtomate pakatas kaj kunfandatas antaŭ la skribo, evitante la superŝarĝon de la indekso per masoj da malgrandaj dosieroj; grandaj objektoj uzas fluan legadon kaj skribadon, ne kaŝante la tutan dosieron en memoro.

  Konserviluj kaj metadatumoj de objektoj reuzas la distribuitan ŝlosil-valoran pikon, dum la faktaj datumaj blokoj rekte falas en la objektan konservadan pikon.

#### Konservado per korektaj kodoj

- Fleksibla konfiguro laŭ la skalo de la kungrupo:

  Korektaj kodoj dividas unuon da datumoj en `K` datumaj blokoj, kaj poste komputas `M` kontrolajn blokojn, totale `K+M` fragmentojn, kiuj estas disdividitaj al diversaj nodoj aŭ diskoj.

  Ne grave, ĉu la damaĝitaj estas datumaj blokoj aŭ kontrolaj blokoj, dum la samtempa damaĝo ne superas `M` unuojn, la restantaj ajnaj `K` fragmentoj eblas rekonstrui la originalajn datumojn.

  Ekzemple, `2+1` estas totale 3 unuoj; se ajna 1 unuo difektas, la restantaj 2 sufiĉas por restarigi; `4+2` estas totale 6 unuoj, eĉ se ajnaj 2 samtempe difektas, oni povas plene restarigi.

  Sur unuopa maŝino, la defaŭto estas rekta skribo (`1+0`), sen ajna aldona redundo.

  Kiam pli da nodoj en la kungrupo, la kontrolaj blokoj povas esti disdividitaj al pli da datumaj blokoj, kaj la kostoj por unuo da efika konservado falkas.

  Malgranda kungrupo kun 3 nodoj povas uzi `2+1`, kiu bezonas nur 1.5 fojan spacon, ekonomigante 50% de la diskoj kompare al triobla kopio; por 6 aŭ pli da diskoj, oni povas uzi `4+2`, kiu, en la sama 1.5 foja spaco, toleras samtempe du diskaj difektojn; granda kungrupo kun 10 aŭ pli da diskoj povas uzi `8+2` aŭ `16+4`, kiu bezonas nur 1.25 fojan spacon, ekonomigante pli ol 58% de la diskoj kompare al triobla kopio.

- Preterigo de malrapidecaj diskoj kaj paralela legado:

  La sistemo trairas realtempe la sanon de ĉiu disko, aŭtomate preteriguante malrapidecajn aŭ difektitajn diskojn.

  Dum legado, pluraj diskoj paralele aliras; kiam sufiĉe da `K` fragmentoj estas kolektitaj, la plena datumo estas tuj kombinita, ne malrapidecigante la ĝeneralan respondon pro iu ajna unuopa malrapida disko.

- Fona mem-riparado kaj aŭtomata cedi-vojo:

  En la fono, la sistemo faras regulajn kontroladojn kaj riparas difektitajn aŭ mankantajn datumajn fragmentojn.

  Kiam ĝi detektas, ke legado kaj skribo en la retpordo estas tre aktivaj, la mem-riparaj taskoj aŭtomate reduktas sian rapidon por cedi la vojon, ne forprenante la larĝebalon de la aferaj procezoj.

#### Nivela Travidebla Kompreso

- Kompresado laŭ varma-malvarma niveloj:

  La baza nivelo enhavas `mzstd` (Zstandard) kaj LZ4, ambaŭ realigitajn en pura Rust.

  Varma datumo uzas tre rapidan kompremon por konservi la malgrandan latoncojn, dum marmvarma datumo uzas altnivelan `mzstd` kun subteno de komuna vortaro; por kutimaj datumoj kiel datumbazaj registoj, JSON, protokoloj kaj teksto, oni kutime povas ekonomigi pliajn 50% ĝis 75% de la spaco.

- Aŭtomata preterigo de ne-kompresindaj datumoj:

  Aŭtomate rekoni jam kompreditajn formatojn kiel JPEG, PNG, WebP, MP4, GZIP, kaj ĉifritajn alt-entropiajn datumojn; se kompresado ne funkcias, oni skribas ilin rekte sur la diskoj sen perdi CPU; eĉ se la kompresita gajno estas tre malgranda, la originala teksto estas konservita aŭtomate.

- Kunkuluro por ekonomio:

  Kun la kombino de korektaj kodoj kaj travidebla kompresado, kompare al tradiciaj ne-kompretitaj triobla kopiaj solvoj, la disk-uzo de kutimaj tekstaj kaj strukturotaj datumoj kutime falkas al kvarono aŭ okono de la origina.

#### Retvarma Senpaŭza Skalo kaj Gracia Forigo

- Plifortigo de nova piko en la retpordo (ekz. de `2+1` al `8+2`):

  La skribitaj `K+M` de la ekzistantaj konservaj piko estas lokaj, do skalo ne postulas renversi malnovajn diskojn kaj rekalkuli la datumojn.

  Post kiam la kungrupo etendiĝas de malgranda skalo, nur necesas organizi novajn maŝinojn en novan pikon kun pli ekonomia larĝa proporcio (ekz. `8+2`); post kiam la sistemo antaŭekzamenas, ke ĉiuj novaj nodoj estas retpordaj, la nombro de diskoj kongruas, kaj ne havas adresan kolizion, ĝi povas atomi-aktivi ilin, sen ajna paŭzo de servado tutvoje.

  La nodoj en la fono konstante aŭskultas la ŝanĝojn de la kungrupa topologio; kiam nodoj estas aldonitaj aŭ forigitaj aŭ iliaj adresoj ŝanĝiĝas, la konektoj estas varme ĝisdatigitaj aŭtomate, sen bezono restarti la servojn.

- Directi novan datumon laŭ pezoj:

  Ĉiu piko povas sendinde agordi siajn skribopezon. Post la aktivigo de nova piko, la pezoj altas, tiel la novaj datumoj flugas aŭtomate al la pli ekonomia nova piko, dum la malnovaj datumoj restas en la origina piko por normala legado.

- Rapideca limigo, malplenigo kaj sekura forigo de malnovaj piko:

  Se necesas forigi malnovan `2+1` pikon aŭ senvalidigi malnovajn maŝinojn, agordu la pezojn de la malnova piko al 0 por eniri la staton de malplenigo.

  La fona sistemo rapidece limigas la translokadon de la malnovaj datumoj al la nova piko, kun subteno de paŭzita retpordo daŭrigo kaj enhava kontrolo; la malnovaj datumoj estas forigitaj nur post la ŝanĝo de la indekso. Aŭtomate evitigante paralelan skribadon, post kiam la translokado estas kompleta, oni povas sekure forigi la malnovan pikon aŭ rekuperi la malnovajn maŝinojn.

#### Konsensa Protokolo kaj Kohera Rurbo

- QuePaxa Atestita Konsenso:

  Bazita sur la propra [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) por administri la kungrupan membron, fragmentan apartenecon kaj ŝanĝon de ĉefa al rezervita, ne dependante de memstara metadatumo kungrupo.

  En normalaj cirkonstancoj, unu raŭndo de retaj veturoj sufiĉas por konfirmi la submetadon; kiam okazas retaj trempoj aŭ nodaj difektoj, aŭtomata ŝanĝo kaj konverĝo evitas la dividadon de cerboj (split-brain).

- MementoHash Kohera Rurbo:

  Bazita sur [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), la fragmentoj estas egale mapitaj al ĉiuj nodoj, sen bezoni administri pezajn virtualajn nodajn ringojn.

  Dum la aldonado aŭ forigo de nodo, nur la efektita malsanga parto de datumoj estas translokebla, evitante ke skalo kauzu masivan retpordan translokon de datumoj.

#### Loka Dosierujo kaj Rekt-Skribo al Nura Disko en Linux

Por disvolvo kaj maldensa deplojado, rekta legado kaj skribo al la loka dosierujo, pretuzaĵo.

Linux-produktaj klustroj povas rekte preni kontrolon de nudaj harddiskoj, preterirante la dosiersistemon por redukti kromajn elspezojn.

### Rilata-tavolo de datumbazoj

Sur la objekta-konservado-tavolo konstruas oni distribuitan rilatan datumbazon, origine kompatiblan kun PostgreSQL, kiu kombinas malpezan funkciadon sur unu maŝino kun kapablo de horizontala eksterigo.

#### Kompatibileco kun PostgreSQL

- Kompatibileco de originaj protokoloj kaj ekosistemo:

  Rekte kompatas kun la linia protokolo de PostgreSQL; oni povas senprobleme konekti per `psql` kaj ekzistantaj stiriloj de diversaj programlingvoj, sen bezono reverki la komercan kodon.

  Subtenas plenajn transakciojn, optimumigon de demandoj, retan tabelŝanĝon kaj logikan kopiadon; krom funkciado kiel sendependa ĉefa datumbazo, ĝi ankaŭ povas aboni ekzistantajn logikajn kopiadfluojn de PostgreSQL por sekurkopiado, nur-lega demando-divido aŭ glata migrado.

- Enkonstruitaj kromprogramoj pretaj el la skatolo:

  Ni reskribis per Rust la jenajn ofte uzatajn kromprogramojn de PostgreSQL kaj rekte enkonstruis ilin en la motoron; sen bezono instali eksterajn dinamajn bibliotekojn, sufiĉas plenumi `CREATE EXTENSION` por aktivigi ilin:

  - [pgvector](https://github.com/pgvector/pgvector): vektora konservado kaj simileca serĉado, uzata por memoro de inteligentaj agentoj kaj semantika serĉado.
  - [pg_cron](https://github.com/citusdata/pg_cron): enkonstruitaj tempigitaj taskoj en la datumbazo, kiuj periodige plenumas SQL per la norma Cron-sintakso.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): neklara teksta kongruigo kaj simileca serĉado bazita sur trigramoj.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): oftaj funkcioj por kriptado kaj dekriptado, inkluzive de hasado, ĉifrado kaj kriptografiaj resumo.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): generas tutmondajn unikajn identigilojn UUID en pluraj normaj formatoj.
  - [citext](https://www.postgresql.org/docs/current/citext.html): senkazaĉa ĉenotipo, ofte uzata por retpoŝtaj adresoj kaj uzantonomoj.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): forigas akcentajn signojn de pluraj lingvoj por faciligi unuigitan serĉadon.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): kalkulas la redistancon kaj laŭpronuncan similecon inter ĉenoj.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): konservas malpezan kolekton de ŝlosilo-valora paroj ene de unu kolumno.

  Krome, la motoro origine subtenas tuttekstan serĉadon en la ĉina kaj pluraj aliaj lingvoj, kaj ankaŭ provizas originan kongruecan tavolon por C-ekstendoj, per kiu eksteraj PostgreSQL-kromprogramoj povas esti ŝarĝataj laŭbezone.

#### Ŝlosil-valora motoro konstruita sur objekta konservado

- Distribuita motoro celita al objekta konservado (vidu [SlateDB](https://github.com/slatedb/slatedb)):

  Tradiciaj datumbazoj rekte skribas tabelojn kaj indeksojn kiel amason da lokaj dosieroj, kaj estas limigitaj de la kapacito de unu maŝino kaj la nombro de dosiermanĝiloj.

  AnyDB, inspirite de la ideo de [SlateDB](https://github.com/slatedb/slatedb), rekte konstruas distribuitan LSM-motoron sur la objekta-konservado-tavolo: skriboj unue iras al antaŭskriba logaro, kaj post kiam datumoj estas ĵetitaj sur diskon, ili formas nemuteblajn ordigitajn datumdosierojn kaj versiajn listojn, kiuj ĉiuj estas konservataj en la objekta-konservado-tavolo.

  Kompare kun tradiciaj distribuigitaj datumbazoj kun tri kopioj (kie datumoj estas konservataj en tri kopioj, kaj ĉiuj tri estas aparte kaj ripetite kunmetataj), rektaj skriboj al objekta konservado nature heredas la avantaĝojn de eraraĵ-korekta kodo kaj travidebla kunpremado, reduktante la diskokapacitan konsumon je pli ol duono kaj ankaŭ forigante la kromajn skribajn kaj komputajn elspezojn kaŭzitajn de ripetita kunmetado de pluraj kopioj.

  Fondusa kunmetado de datumdosieroj kaj rubokolektado devas esti plenumitaj nur unufoje; la taskoj ankaŭ povas esti dividitaj al sendependa procezo `anydb-compactd` funkciigata sur malmultekostaj maŝinoj por fari ilin asinkrone, sen konkuri pri CPU kaj diska larĝbendo de retaj demandoj.

- Fuzio de objekta konservado kaj datumbaza motoro forigas elspezojn de malproksimaj alvokoj:

  En la kutimaj merkataj solvoj, kiuj kombinas datumbazon kun nuba objekta konservado, ĉiu skribo de logaro aŭ revenigo de malvarma datumo devas uzi HTTPS por alvoki eksteran S3-servon, transante DNS-resolvon, ĉifran manŝakadon, subskriban aŭtentigon kaj gatan antaŭenigon; unuopa peto kutime bezonas 10 ĝis 50 milisekundojn, kun longaj vostoj ofte atingantaj 50 ĝis 150 milisekundojn aŭ pli, kaj altfrekvencaj skriboj ankaŭ generas rimarkindajn fakturojn por interfacaj alvokoj.

  AnyDB integras objektan konservadon kaj la datumbazan motoron en unu sistemon, tute preterirante la eksteran S3-gatan ligilon:

  Sur unuopa maŝino aŭ nodo kun miksa komputado kaj konservado, la datumbaza motoro rekte alvokas la objekta-konservado-tavolon en la sama procezo, sen retaj sekvigaj elspezoj, rekte uzante lokajn NVMe-legojn kaj -skribojn; unuopa vetur-reveno daŭras ĉirkaŭ 0,1 ĝis 0,5 milisekundojn.

  En plurnoda klustro, eĉ dum lega kaj skriba operadoj inter maŝinoj, la nodoj komunikas rekte per malpezaj binaraj longdaŭraj QUIC-konektoj (en la interna reto oni defaŭlte uzas neĉifritan rektan transsendon kun CRC32C-kontrolo, dum trans la publika reto oni laŭbezone aktivigas duflankan TLS-ĉifradon kaj -aŭtentigon); en loka reto unuopa vetur-reveno kutime daŭras ĉirkaŭ 0,5 ĝis 2 milisekundojn.

  Laŭ komprehava takso, kompare kun arkitekturoj konektitaj al nuba objekta konservado, AnyDB povas redukti la prokraston sur la du ĉefaj vojoj — sinkrona konservado de transakciaj logaroj kaj revenigo de malvarmaj demandoj — ĝenerale je 10 ĝis 50 fojoj (de pluraj dekoj da milisekundoj ĝis submilssekundoj aŭ 1 ĝis 2 milisekundoj), samtempe tute forigante la pagokoston por ĉiu peto al ekstera objekta konservado.

  En realaj benchmark-testoj per YCSB sur 8-kerna sistemo, la mediana fino-fina prokrasto de SQL-punkta serĉo estis ĉirkaŭ 0,13 milisekundoj, dum tiu de miksa lega-skriba ŝarĝo estis ĉirkaŭ 0,86 milisekundoj; la ĝenerala respondo proksimas al tiu de loka datumbazo.

#### Du-nivela miksa bufermemoro kaj malvarma legado laŭbezone

- Du-nivela miksa bufermemoro el memoro kaj loka disko (vidu [foyer](https://github.com/foyer-rs/foyer)):

  Por kombini la malaltan koston kaj senliman kapaciton de objekta konservado kun la malalta prokrasto de loka datumbazo, la motoro, inspirite de [foyer](https://github.com/foyer-rs/foyer), efektivigis senŝlosilan du-nivelan miksitan bufermemoron por ĉiu kerno.

  La unua nivelo uzas `S3-FIFO`-bufermemoron en la memoro, kaj la dua nivelo uzas lokan NVMe-regionan diskon; frekvencfiltrilo certigas, ke nur ripetate alirataj popularaj datumblokoj estas konservataj sur la disko, evitante ke okazaj grandaj tabelskanadoj plenigu la varman bufermemoron.

  Samtempaj petoj por revenigo de la sama datumbloko ankaŭ estas aŭtomate kunmetataj kaj duoblaĵoj forigitaj, por malhelpi ke malvalidiĝo de popularaj datumoj kaŭzu bufermemoran travojo.

- Granulareca malvarma legado laŭbezone:

  Kiam malvarma demando ne trafas la bufermemoron, ne neceszas elŝuti la tutan datumdosieron.

  Punkta serĉo elprenas la bezonatan intervalon laŭ la defaŭlta datumbloko de 16 KB (agordebla inter 4 KB kaj 64 KB); kiam la fino de malvarma dosiero estas legata unuafoje, la indekso kaj filtrilo estas kunmetite revenigitaj en unu bloko de 64 KB.

  Intervala skana aŭtomate kunigas najbarajn blokojn en kontinuan legadon de maksimume 1 MB, por ekvilibri malvarmstartan prokraston kaj sekvencan trafluon.

#### Senstata komputado kaj daŭrecogarakioj

- La komputa tavolo estas senstata; ĝin eblas ĉiam vastigi aŭ malvastigi, kaj nodo-falado ne imponas ŝarĝon:

  La SQL-pordego, kiu regas konektojn kaj plenumas intergogojn, estas tute senstata; ĝi ne konservas lokajn daŭrajn datumojn, kaj nodoj povas esti aldonataj aŭ forigataj laŭ la trafiko je ajna tempo.

  La ŝlosil-valora komputa nodo, kiu portas legadojn kaj skribojn inter fragmentoj, ankaŭ ne dependas de la loka disko por konservi aŭtoritativajn datumojn: la memora skribo-bufero kaj la du-nivela kaŝmemoro estas nur akcelaj tavoloj, kiujn oni povas ĉiuokaze forĵeti; la nodo servas la fragmenton nur per la liztena ekskluza rajto.

  Ĉu komputa nodo atendite perdas ene aliron, estas detruita aŭ rekte malaktivigita, ĉiam ne bezonas homa savado nek kopio de la loka disko.

  Post kiam la lizo de la malnova nodo ekspiras (defaŭlte 15 s, laŭbezone agordebla) aŭ ĝi propraŭte haltas kaj transdonas, aliaj nodoj en la klastero aŭtomate prenas la fragmenton: unue ili atomike pliigas la epoknombron ĉe la objekta konservotavolo por starigi baron, rekte rifuzante ajnan prokrastitan skribon, kiu eble restas de la malnova nodo, por preventi cerebradividaron; poste ili legas la plej novan manifeston el la objekta konservo kaj replayas la protokolojn ankoraŭ ne skribitajn sur diskon, do rapide restarigas la servon.

- Daŭrecogarakio (nulperdo de jam konfirmitaj transakcioj):

  Ĉiu transakcia konfirmo en la rilata datumbazo — ĉu en unu fragmento, ĉu trans fragmentoj — estas devigite laŭ la sinkrona grupkonfirma vojo: la antaŭskribaj protokoloj de pluraj samtempaj transakcioj estas kunigitaj en fajnojn, kaj la konfirma sukceso al la kliento estas sendata nur post kiam la daŭra skribo al la objekta konservotavolo estas konfirmata.

  En plurnoda klastero, protokoloj estas daŭre skribitaj per suba multmaŝina redondanco; tuj kiam la kliento ricevas sukcesan `COMMIT`, eĉ se la komputa nodo perdas ene aliron en la sekva milisekundo, la konfirmita datumo estas absolute ne perdata (nuldatumperdo), kaj nekonfirmitaj transakcioj estas aŭtomate reruligitaj post la faltarresto.

  La suba ŝlosil-valora motoro ankaŭ konservas opcion por asinkrona grupskribo al disko, disponebla laŭbezone por kaŝmemoraj scenaroj, kiuj toleras tre mallongan fenestron de datumperdo kaj celas maksimuman trafluon; standardaj SQL-transakcioj defaŭlte strikte garantias sinkronan skribon al disko.

#### Distribuata transakcia realigo

- Sen centra tempodonado kaj plurversiaj momentbildoj:

  AnyDB ne dependas de sendependa centra tempodonada servilo, evitante la centralan unupunktan blozon kaj la kromajn transirojn por akiri tempomarkojn inter nodoj.

  Ĉiu nodo uzas miksitan logikan horloĝon (HLC) por generi tutmonde monotone kreskantajn versiajn tempomarkojn; ĉiuj datumoj estas konservataj en pluraj versioj laŭ (ŝlosilo, tempomarko), kaj legpetoj rekte aliras la respondan momentbildan version, do legado kaj skribado reciproke ne blozas.

- Loka skribo-bufero kaj malpezaj konservopunktoj:

  Ŝanĝoj dum la plenumo de transakcio estas unue buferitaj en la loka supermeto, antaŭ konfirmo ne poluante la suban konservadon.

  Ennestitaj `SAVEPOINT`-oj kaj partaj reruligoj nuligas nur la ŝlosilojn ŝanĝitajn de tiu subtransakcio mem; la kosto estas proporcia al la ŝanĝkvanto de la subtransakcio, do taŭga por kompleksa komerca logiko kaj erartraktado.

- Nulkunordiga rapida vojo por unu fragmento:

  Plej parto da unudatumbazaj aŭ unufragmentaj transakcioj ne bezonas lanĉi kompleksan du-fazan konfirmadon.

  Ĉe konfirmo, se ĉiuj ŝanĝoj falas en la saman fragmenton, la motoro sinsekve validas skribajn konfliktojn kaj antaŭkondiĉojn ene de la fragmento; unu sinkrona grupkonfirma skribo al la protokolo efikas atome, sen kromaj transakciostataj registroj kaj sen transnodaj kunordigaj kostoj.

- Trans-fragmenta laŭbezona du-faza konfirmado:

  Kiam transakcio samtempe modifas plurajn fragmentojn, ĝi estas aŭtomate superrigardata al du-faza konfirmado, uzante la ĉefŝlosilon kiel unuopan atoman konfirmopunkton:

  Unua fazo (preparo): samtempe skribu daŭrajn intencajn lukkojn (registrante la ĉefŝlosilan lokon kaj elspiron) kaj pendantajn registrojn en ĉiuj partoprenantaj fragmentoj, sinkrone skribitaj sur diskon; se iu fragmento trovas konflikton, ĝi tuj ĉesas kaj forigas la intencajn lukkojn.

  Dua fazo (atoma konfirmado ĉe la ĉefŝlosilo): skribu la konfirmitan staton kaj la konfirmtempomarkon en la fragmenton, kie troviĝas la ĉefŝlosilo, sinkrone skribitaj sur diskon. Tuj kiam ĉi tiu paŝo sukcesas, la tuta distribuata transakcio estas deklarata atome efika; eĉ se la kunordiga nodo tiam krizos, postaj petoj, kiuj trovas restintajn intencajn lukkojn, aŭtomate kontrolas la ĉefŝlosilan staton por antaŭenigi la konfirmadon aŭ purigi la eksvalidiĝintajn lukkojn.

  Tria fazo (efikiĝo ĉe la sekvantaj fragmentoj): samtempe konvertu la intencajn lukkojn en la aliaj partoprenantaj fragmentoj en formalajn datumversiojn kaj purigu la lukregistrojn.

- Pliena izoleco-niveloj kaj pesimismaj liniaj lukoj:

  Origine subtenas la PostgreSQL-standardajn `READ COMMITTED` (defaŭlte; ĉiu instrukcio legas la plej novan konfirmitan momentbildon), `REPEATABLE READ` (transakcia-nivela momentbilda izoleco) kaj la distribuatan `SERIALIZABLE` (ĉe konfirmo validas la legkolekton kaj predikatan epokon por preventi skriban deviiĝon).

  Ankaŭ subtenas `SELECT ... FOR UPDATE` kaj `FOR SHARE` pesimismajn liniajn lukojn; ĝisdatigoj de alte konkuremataj varmo-linioj estas rekta vica lukigo, evitante vakan turnadon de optimisma repeto.

#### Senlimaj datumbazoj kaj senlimaj tabeloj

En nura PostgreSQL, por krei ĉiun datumbazon aŭ tabelon, necesas krei novan direktorion kaj plurajn fizikajn dosierojn en la dosiersistemo kaj kopii sistemajn katalogojn, okupante plurajn MB da disko kaj konsiderindan konstantan memoron kaj dosieraj pruntoj; krei dekojn da miloj superos la nodon.

En AnyDB, ĉiu organizaĵo, datumbazo kaj tabelo estas nur malpeza numerita prefikso en la unuigita ordita ŝlosilspaco; ĉiuj linidatumoj, indeksoj kaj sistemaj katalogoj estas konservataj per unuigita ŝlosil-valora kodado.

Kreado de datumbazo aŭ tabelo ne kreas fizikajn dosierojn nek asignas sendependan procezon aŭ fiksan memorpoolon: nova malplena organizaĵo aŭ datumbazo aldonas nur ĉirkaŭ 1 KB da metadatumoj sur diskon; nova malplena tabelo aldonas nur kelkcentojn da bajtoj de tabelstruktura metadatumo.

Funkciada metadatumo kaj datumblokoj estas ŝarĝataj laŭbezone kaj aŭtomate forpelataj kiam senaktivaj. Eĉ se en la klastero kuŝas milionoj da datumbazoj kaj tabeloj kreitaj de inteligentaj agentoj kaj longe dormantaj, la memora kosto sen petoj estas preskaŭ nula; kiam peto alvenas, la respondo estas tuj; kaj kiam komerca ŝarĝo eksplodas, la sama suba fragmenta mekanismo aŭtomate vastigas horizontalmente.

#### Longtempan planoj

Estonte oni vastigos la saman suban bazon por subteni ankaŭ la Valkey-, MariaDB- kaj Oracle-protokolojn.

Tio ne estas simple enmeti plurajn datumbazojn en la saman procezon, sed fontas de la suba malkupligita dezajno:

- Mankupligo de protokolo de konservado kaj plenumado:

  Objekta konservo, distribuata transakcia ŝlosil-valoro, indeksoj, plena-teksta serĉado kaj la ĝenerala SQL-demando-planilo kaj -plenumilo estas ĉiuj malkuplitaj de specifa datumbaza drata protokolo.

  Por aldoni novan datumbazan protokolon, sufiĉas realigi la respondan retan protokolon kaj sintaksan dialektan adapton, kaj reuzi la jam kontrolitan konservan kaj plenan keron.

- Unuigita multtena kaj ŝlosilspaca izoleco:

  Retaj aŭskultoj, organiza izoleco, rajtiga kontrolado kaj realtempa uza mezurado estas abstraktitaj laŭ motorotipo jam de la komenca dezajno; diversaj protokoloj konservas datumojn sub sendependaj ŝlosilspacaj prefiksoj, reciproke ne malhelpante.

  Kiam estonte diversaj datumbazaj protokoloj estos aktivigitaj, ankoraŭ nur bezonas prizorgi unu konservan klasteron kaj unu operacian sistemon, sen bezono aparte deploji kaj sekurkopii ĉiun datumbazon.

### Senservera funkcio-rultavolo

Integrata la Cloudflare-malfermfonta motoro [workerd](https://github.com/cloudflare/workerd) kiel senservera funkcio-rultavolo, subtenante rektan ekzadon de JavaScript kaj WebAssembly kodo, perante al agentoj kaj programistoj deploji komercan logikon rekte apud la datumoj.

- En la sama procezo rekte konekti al datumbazo, objekta konservo kaj poŝto:

  Funkcioj funkcias en la sama serva sistemo kiel AnyDB; per enkonstruitaj ligiloj ili povas rekte aliri la datumbazon de sia organizaĵo (nurlegu aŭ legu-skribu), la objekta konserva ujon kaj la sendadon de retpoŝto.

  Komerca kodo plu ne bezonas kunmeti eksterajn konektajn katenon kaj grandan aron da triarangaj interfaca ŝlosilo, kaj ankaŭ evitas la kroman prokraston de transanta eksterreta pordego.

  Ankaŭ provizas ĉifrajn ŝlosilan administradon, standardan `fetch` peton kaj eliran retran politikan kontrolon.

- Atoma publikigo kaj transakcia eventa aktivigo:

  Kodpakoj estas atomike publikigitaj kaj ŝanĝitaj per versia listo; dum deplojo la rilataj tempigitaj taskaj agordoj estas aŭtomate sinkronigitaj.

  Enkonstruita eventa aktivigomekanismo bazita sur la datumbaza transakcia sendkesto: dum la komerca kodo skribas en la datumbazon, ĝi samtempe registaras la aktivigan eventon en la sama transakcio, garantante striktan kongruecon inter la datuma konfirmo kaj la funkcian aktivigon; livero-malsukceso aŭtomate repetas laŭ eksponenta malrapidiĝo.

- Multtena izoleco kaj rimedaj protektoj:

  Rulas en izola V8-ŝandkesto; la samtempa instancnombro estas regata laŭ kerno, kaj al unuopa instanco limiĝas memorkapacito (defaŭlte 64 MB) kaj plenumtempo (defaŭlte 30 sekundoj), por malhelpi ke anomaliaj skriptoj faligu la nodon.

### Tempigata taskotavolo

Unuigita ordigtavolo konstruita sur distribuita ŝlosil-valora fundo; unu motoro samtempe kovras periodajn taskojn de datumbazoj kaj tempigitan vekiĝon de senserveraj funkcioj, do ne plu bezonas aparte deploji ekstera ordigsistemo.

- Kongrua kun `pg_cron` kaj inter-servaj ordigadoj:

  En la datumbazo native kongrua kun `pg_cron` 1.6; per norma SQL oni povas administri periodajn kaj unufojajn tempigitajn taskojn kaj konsulti la plenumhistorion.

  La sama ordigmotoro povas laŭhorare rekte ekigi senserverajn funkciojn aŭ eventfluojn; taŭga por regula datumforigo, tempigita raportresumado kaj tempigita vekiĝo de agentoj.

- Distribuita malhelpo de dubla plenumo kaj aŭtomata resaniĝo post avario:

  La ordiga stato estas daŭrigita en distribuitaj ŝlosil-valoraj fragmentoj; per fragmenta era-barilo kaj taska lizenco (defaŭlte 30 sekundoj) oni atribuas la plenumon.

  Ĉiu eksvalidiĝinta tasko estas akceptita nur unufoje kaj nur de unu valida ĉefa nodo en la sama momento; se la plenumnodo paneas meze, post eksvalidiĝo de la lizenco alia nodo aŭtomate transprenas, tiel ke nenio estas preterlasita nek plenumita dufoje.

- Eventdriva vekiĝo kaj samtempa regado:

  La ordigciklo precize dormas kaj vekiĝas laŭ la plej frua eksvalidiĝa tempo; ĝi tuj reagas al skribo de nova tasko aŭ fragmenta ŝanĝo, evitante CPU-konsumon pro oftega malplena sondado; samtempe oni limigas la maksimuman samtempone por unuopa maŝino, por malhelpi ke amasaj ekigoj kolapsigu la malsupran servon.

### Retpoŝto, atestiloj kaj domajna nomresolvo

Por la scenaro «lanĉi plenan retejon per unu frazo»: aktiveblu laŭbezone por kompletigi la kutimajn retpajn kaj komunikajn infrastrukturojn de retpaĝa malantaŭflanko, dividante saman deponejon kaj multi-tenantan aŭtorizadsistemon:

- Retpoŝtservo: laŭbezone aktivigu enir-ricevon kaj elir-sendon de retpoŝto, kaj subtenu kunligon kun senserveraj funkcioj por retpoŝtoprilaboro.
- Aŭtomata peto de atestiloj: unuige kontrolu, konservu kaj distribuu TLS-atestilojn de domajnoj, simpligante la funkciadon de HTTPS por pluraj domajnoj.
- Aŭtoritata domajna solvado: Enkonstruita UDP/TCP aŭtoritata DNS-servo, kun datumumbazo kaj objekta deponejo por unu-stacia gastigado de retejoj.

### Plurloĝantara administratavolo

Unuigita plurloĝantara mekanismo trapenetras ĉiujn protokolojn, permesante al grandegaj nombroj da organizaĵoj sekure kundividi la saman klustern.

- Malpeza izolo:

  Datumsparojn kaj rajtojn estas izolitaj laŭ organizaĵo kaj datumbazo; neaktivaj organizaĵoj preskaŭ ne okupas konstantajn fadenon aŭ memoron.

- Tempolimoj kaj kvotoj:

  Subtenas kvarnivelajn tempolimojn por organizaĵo, datumbazo, rolo kaj sesio, kaj unuige limigas la rimedkvotojn de PostgreSQL kaj S3.

- Realtempa mezurado:

  Daŭre kolekti statistikon pri komputado, lego-skribo kaj deponejo laŭ organizo, por rekta konekto al fakturado kaj kosta aloko.

### Kiel la tavoloj integriĝas

Tavoligo ne signifas reciprokajn transsendojn inter pluraj mikroservoj. AnyDB integras ĉiujn kapablojn en unu tuton per du mekanismoj.

- Rekta voko en la sama procezo kaj travidebla ŝanĝo inter nodoj:

  Ĉe unumashina deplojo la tavoloj rekte vokas unu la alian en la sama procezo, sen retaj kostoj de seriad.

  Post divido inter pluraj maŝinoj, la sama interfaco aŭtomate ŝanĝiĝas al QUIC-retaj vokoj inter nodoj (en interna reto defaŭlte sen ĉifrado + CRC32C-kontrolo por redukti kostojn; trans publika reto aktivigiĝas duflanka TLS-ĉifrado kaj aŭtentiko), dum la supra logiko restas senŝanĝa.

- Laŭbezona forĉizado kaj katalog-baza rola ordo:

  La servilo subtenas kompila-periodan forĉizadon de moduloj; dum funkciado sufiĉas meti la koncernan dosieron `.nt` en la agordkatalogon por decidi la rolon de la loka maŝino.

  La sama bildo povas lanĉi ĉiuflankan ununodan sistemon aŭ esti dividita en puran stokadnodon, konsensvidnan nodon, fona kunigodon aŭ senstatan protokoponton.

## Arkitekturaj avantaĝoj

### Mikrobibliotekoj kun alta denseco kaj tre malalta neaktiva kosto

- Tre malalta fona konsumo por unu kerno:

  La suba tavolo baziĝas sur la memevolvita unufadena rultempo por ĉiu kerno [hio](https://atomgit.com/anydb/hio); la konstanta memoro por unu kerno estas malpli ol 64 KB, kun senŝlosila ordigo ene de kerno.

  En komparo sur 11 realaj maŝinoj de diversaj platformoj kaj 103 bazskuraj scenaroj, la averaĝa akcelo estas ×1.4 kompare kun ĉeffluaj asinkronaj Rust-rultempoj.

- Grandega nombro da neaktivaj konektoj preskaŭ ne okupas memoron:

  Sur Linux, laŭmezuro 20 000 neaktivaj TCP-konektoj okupas nur 311.2 KiB da stakmemoro, aŭ 15 bajtoj por konekto (vidu [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Longe idlejantaj sesioj aŭtomate malsekige eniras dormon, kaj rezignas idlean fizikan memoron al la operaciumo.

- Neaktivaj mikrobibliotekoj nul konstantajn procezojn:

  Organizaĵoj kaj datumbazoj estas malpeze izolitaj en unuigita ŝlosilspaco; por neaktivaj datumbazoj ne estas asignataj apartaj procezoj aŭ fiksitaj memopoj, do unu maŝino povas gastigi grandegan nombron da dantaj datumbazoj.

### Granda redukto de stokadkostoj

- Erar-korekta kodo kun travidebla kunpremado:

  Erar-korekta kodo mem ŝparas 50% ĝis pli ol 58% da diska spaco kompare kun tradicia tri-kopiaĵa sistemo; kun aldonita tavolita travidebla kunpremado per `mzstd` kaj LZ4, la efektiva diska okupo por strukturitaj kaj tekstaj datumoj povas malpliiĝi ĝis unu kvarono ĝis unu oka parto de tiu de tradicia nekunpremita tri-kopiaĵa sistemo.

- Forigo de eksteraj objekta-stokadaj fakturoj:

  Datumoj estas rekte konservataj sur propraj diskoj, forigante la petkostojn kaj elretajn trafikokostojn de ekstere aĉetita nuba objekta stokado.

### Rompi la limon de unu datumbazo, glata horizontala vastigo

- Tre malpeza ekstarto, sen datumbaza transloko ĉe trafikoesplodo:

  Male al unuuma datumumbaza solvo limigita al 10 GB kaj unupunkta skribo, AnyDB nature bazas sur distribuita ĉiopieca deponeja strukturo.

  Mikrodatabumbazo kreita laŭvole aŭtomate etendiĝas tra ĉiopiecoj kaj nodoj kiam trafiko eksplodas, sen neceso de serva ĉesigo, splito aŭ inter-ilo migrado.

- Disigo de fona kunigo kaj reta petado:

  La diskpezaj datumkuniĝo kaj reakuirebleco povas esti transmetitaj al aparta malmultekosta maŝino por funkcii, garantiantan stabilan petan prokraston eĉ sub granda samtempa ŝarĝo.

### Unu fundo kovras la tutan stackon, reduktante funkciadkostojn

- Adio al kombinaĵo da multaj eksteraj servoj:

  Unu imago unue portas datumumbazon (inkluzive de vektora kaj plenteksa serĉo), S3-objektan deponejon, kaj laŭbezone aktiveblan domajnan solvadon, aŭtomatan certifikatan peton, retpoŝton, tempotaskojn kaj sen-servan funkcian ekzecaĵon.

  Ne plu necesas ripetite konfiguri ŝlosilojn inter dek eksteraj kludservoj; ĉirkaŭ unu organizo eblas unuigi aŭtorizon, limojn kaj unu-klakan revokon.

- Indigena protekto kaj uzadomezurado:

  Kvar-nivela tempo-punkta kontrolo, resursa kvoto kaj realtempa mezurado kovras ĉiujn protokolojn, ĉepluas forpelitajn taskojn kaj faciligas fakturadon laŭ fakte konsumita.

## Unu-maŝina developa gvidlibro

La ofica imago estas eldonita ĉe [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), provante Linux AMD64 kaj ARM64 du-arkitekturon, konstruita sur nepaŝa `distroless`.

La imago enhavas servan `anydbd`, klientan `anydb` kaj defaŭtan unu-nodan konfiguracion; post ekigo, objekta deponejo, PostgreSQL, S3-gateyo kaj administra-monitora interfaĝoj estas aktiveblitaj.

### Ekigi per unu komando

Treni la imagon kaj ekigi unu-nodan instancon kun daŭra volumo; anstataŭu la pasvordon per via propra:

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

La defaŭte ekspozitaj lokaj pordoj estas jenaj:

- `127.0.0.1:5432`: PostgreSQL-protokola eniro; defaŭta uzonuma nomo kaj bazonoma nomo estas `anydb`.
- `127.0.0.1:9000`: S3-objekta deponeja eniro; defaŭte aktivigita SigV4-signa kontrolado.
- `127.0.0.1:9187`: Operacia-administra eniro; provante `/livez` vivecon, `/healthz` gvestan kontrolon kaj `/metrics` monitorajn metriksojn.

Se vi deziras rekte monti la datumojn al gastuma direktorio, rekomendas enigi `--user` konsenton al la nuna uzanto por eviti skrib-permesan mankon de nepaŝa kontejnero (defaŭta UID `65532`):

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

### Kontroli nodan sanecon

Konfirmu ke la nodo pretas kaj rigardu la eldonon de la indikiloj:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Oni ankaŭ povas rekte ekzerci la enkonstruan diagnozkomandon de la imago por detekti la PostgreSQL-protokolan stakon:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Kunligu al la databazo kaj kontrolu la daŭrecon

La imago mem portas la klienton `anydb`, do eĉ se la gastigila komputilo ne havas instalitan `psql`, oni povas rekte krei tabelojn kaj fari demandojn:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Kiam la loka maŝino havas instalitan `psql` aŭ PostgreSQL-stirilon en iu ajn programlingvo, oni povas rekte konekti per la standarda metodo:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Relanĉu la kontejneron, konfirmante ke la datumoj estis daŭrigite al la suba objekta segmenta stokado:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Provu la plurorganizan administradon kaj la S3-pordegon

Kreu organizon per la enkonstruita kliento kaj rigardu la organizliston:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Detektu la S3-pordegan pordon de la sama nodo. Anonima aliro al la radika vojo respondos `403 AccessDenied` laŭ la S3-speco, indikante ke la aŭtentigĉeno jam validas:

```sh
curl -i http://127.0.0.1:9000/
```

Post eldono de la alira ĉavo por la organizo, oni povas direkti ĉiun ajnan S3-kompatan SDK-on aŭ komandlinian ilon al `http://127.0.0.1:9000`, legante kaj skribante objektivarojn en la sama instanco.

### Ordonu lokan disvolvan ĉirkaŭaĵon per Compose

Por longa loka disvolvo, rekomendas uzi `compose.yaml` por administri pasvortojn, datavolumojn kaj sanekontrolojn:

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

Lanĉu kaj atendu la pasadon de la sanekontrolo:

```sh
docker compose up -d --wait
docker compose ps
```

Se oni bezonas unuklakan ordonon kun senpaswortan retpaĝan konsolon (kiel pgAdmin 4, DbGate) aŭ nativan PostgreSQL-komparan ĉirkaŭaĵon, oni povas rekte uzi la sendepidan [kontejneran ĝisinstalan deponejon](https://github.com/anydb-run/docker) (loka speglo: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Klustraj ĝisinstalaj tutlernoj

De unu maŝino al klustro, oni ne bezonas ŝangi la imagon aŭ enigi eksteran koordinilan komponenton.

Sufiĉas prepari por ĉiu maŝino [NestedText](https://nestedtext.org/)-agordan dosieraron kaj monti ĝin al `/etc/anydb`, do eblas lanĉi trinodezan alt-aveblan klustron, aŭ eĉ dividi ĝin en stok-komputo-separitan arkitekturon.

### Porda kaj reta planado

Krom la eksteraj pordoj (`5432`, `9000`, `9187`), la inter-noda QUIC-komunikado okupos tri sekvajn UDP-pordojn komencante de `peer_listen` (defaŭte `9200` ĝis `9202`).

Antaŭ la ĝisinstalado, bonvolu malfermi tiujn UDP-pordojn en la klustra difendmuro.

### Scenaro 1: Tri-nodeza simetria alt-avebla klustro

Supozu ke tri internretaj maŝinoj estas `10.0.0.1` (nodo 1), `10.0.0.2` (nodo 2), `10.0.0.3` (nodo 3), kune formante tri-replikian atestkonsenton kaj `2+1` korekt-kodan objektpulon, tolerante unu nodon ĉesi sen datumperdo kaj sen servomanko.

Kreu la agordan dosieraron `./conf` sur nodo 1 kaj enmetu la sekvantajn kvar dosierojn:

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

Sur nodo 2 kaj nodo 3, uzu saman dosieraron, sed nur ŝangu la `node_id` kaj `peer_listen` en `node.nt` respektive al `2` / `10.0.0.2:9200` kaj `3` / `10.0.0.3:9200`.

La tri maŝinoj respektive montu lokajn agordajn kaj datumdosierojn, kaj lanĉu la kontejneron en gastiga reta reĝimo:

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

Kiam ĉiuj tri nodoj estas lanĉitaj, kontrolu la nodan pretan staton kaj la atestkonsentajn membrojn:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Nun, skribante datumojn al la pordo `5432` aŭ `9000` de iu ajn nodo, la datumoj aŭtomate transiros tra la fragmendorigo kaj la objekta nivelo por atingi inter-nodan daŭrecon; la komerca aplikflanko povas ligi regulan kvarcigan ebeneckonduktilon antaŭe por provi unuecan eksteran enirejon.

### Scenaro 2: Divi laŭ roloj en stok-komputo-separitan klustron

Kiam la komerca trafiko daŭre kreskas, oni povas divide ĝisinstali la statan stokadon kaj la senstanajn komputajn enirejojn, ĉiu nivelo sendepende etendata kaj redunda.

- Sendepa senstana protkola pordego (ekz. nodo 4 `10.0.0.4`):

  En `node.nt`, malaktivu lokan stokadon kaj konsenton, konservante nur la rigliston direktan al la malantaŭa klustro, kaj metu nur `pg.nt` aŭ `s3.nt` en la agordan dosieraron.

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

- Sendepa asinkrona premadonodo:

  Sur malpreza maŝino, agordu `compact.nt` kaj ekzercu `anydbd --roles compact` aŭ sendepan gardproceson `anydb-compactd`.

  Elportu la LSM-fandadon kaj rubĉesigadon de la interagaj demandaj nodoj.

- Inter-serviloĉambra duvoja TLS-inklino:

  Kiam la nodoj komunikas tra la publika interreto, oni devas en la `tls` sekcio de `node.nt` agordi la plenan `peer_ca_cert`, `peer_cert` kaj `peer_key`, aktivigante inter-nodan duvojan aŭtentigon kaj ĉifradon por QUIC.

- Linux-randa NVMe-rektasporto:

  Produktaj stokaj nodoj povas deklari la crus blokdispozician vojon en `nvme_li` de `obj.nt`.

  Por unua fojo initiali blankan crus diskon, oni devas per `--roles obj --init-raw-cluster <32-bitia seksedeca klustra identigilo> --init-raw-device <ĉefa dispozicia nombro:suba dispozicia nombro:baĵnombro>` eksplicite konfirmi la dispozician identon, evitante miskluzon al la sistema disko.

### Agordaj kampoj: rapidspeglo

Kutimaj kampoj de `node.nt` eksplikite:

- `node_id`: Unika nodo-numero en la klustro.
- `worker_core_cnt`: Nombro de laboraj kerno; la sistemo ligos sendependan eventan cirklo al ĉiu labora kerno, kaj plu reservos infrastrukturan keron por fona rubĉesigado kaj ŝanĝfluxo.
- `pin_cpu_li`: Elekta CPU-kerna ligspeglo (ekz. `1,2,3,4`), uzata por produkta kernointerla izolo.
- `keyspace_prefix`: Logika antaŭsufikso de la kunhaviga ĉeospaco por ĉiuj motoroj.
- `data_dir`: Loka skribo-vojo por objekta segmento kaj katalogmeta datumoj.
- `admin_listen`: Adreso por sanekontrolo, monitoraj indikiloj kaj administrativa interfaco.
- `peer_listen`: Adreso por la inter-noda QUIC-interna kanalo.
- `consensus`: Klustra identigilo `cluster_id`, konsentaj membroj `consensus_peer_li`, semajaj adresoj `seed_li`, atestlisto `witness_li` kaj komenca fragmendnumero `shard_count`.
- `tls`: Sekura transporto inter klientoj kaj nodoj, enhavante `mode` (`disabled`, `allow`, `require`), `cert`, `key` kaj la duvojan inter-nodan aŭtentigon `peer_ca_cert`, `peer_cert`, `peer_key`.
- Elektaj rolaj dosieroj: En la sama dosieraro, oni povas aldoni aŭ forpreni `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` kaj `mail.nt` laŭ bezono.

## Konstrui de la fontkodo

Se oni bezonas reduktili la binaran grandon per rolo aŭ partopreni en la kernan disvolvan, oni povas initiali kaj kompili en la radika dosieraro de la ĉefa deponejo:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Ekzemplo de sendepa kombina konstruado laŭ roloj:

```sh
# Konstrui nur la stokadan bazon (objektoj, ĉejvaloroj, konsento kaj premado)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Konstrui nur PostgreSQL kaj la S3-pordegon
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Informoj pri validado de la unu-repozoria laborspaco, modulo-bazaj testoj kaj senretaj konstruadoj; vidu [Unu-repozoria konstruado kaj testado](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Rilataj repozitorioj kaj plia legado

- [Oficialaj bildoj ĉe Docker Hub](https://hub.docker.com/r/anydb/anydb): antaŭkonstruitaj bildoj por ambaŭ arkitekturoj, Linux AMD64 kaj ARM64.
- [Kontejna orkestrado kaj unuklaka disvolva medio](https://github.com/anydb-run/docker): orkestrado por unu-maŝina kaj du-datumbaza disvolvo, kompara medio kun nativa PostgreSQL kaj reta konsolo.
- [Kompatibla testaro](https://atomgit.com/anydb/compat): ekde-finĝara kompatibla kontrolo por realaj drajviloj kaj malfermfontaj aplikoj.
- [Laborspaco por rendimentaj taksoj](https://atomgit.com/anydb/bench): benchmarkaj testoj per YCSB, TPC-H kaj miksitaj ŝarĝoj de objekta stokejo.
