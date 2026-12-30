<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Egin klik AnyDB datu-base banatua probatzeko" />
    </picture>
  </a>
</p>

# AnyDB

Adimen artifizialaren aroan, datu-baseen erabiltzaile nagusiak gizakietatik agente adimendunetara pasatzen ari dira.

Elkarrizketa bat, zeregin bat, aplikazio bat sortzea: datu-baseak edonon eta edonoiz sortzen dira, etengabe hazten.

Datu-base infinituen eredu berri honek zuzenean hautsi egiten ditu datu-base tradizionalen arkitektura:

- Kargu izugarriko mikrodatu-baseak eutsin ezin:

  Datu-base tradizionalek instantzia bakoitzari prozesuak, memoria partekatua eta konexio-poolak esleitzen dizkiete; inaktibo dauden ere, memoria handia erabiltzen dute.

  Edozein unetan sortu eta luzaroan inaktibo geratzen diren mikro-datu-base mugagabeen aurrean, hardwareak muga gogorrak erakusten ditu; baliabideak ez dira nahikorik, eta baliagabe geratzen da.

- Operazio-lanen konplexutasun handia:

  Garapen-kostuak etengabe jaitsi ahala, «webgune bat esaldi batez sortzea» ohitura bihurtu da.

  Agente adimendunei inguruneak prestatzea eta giltzak konfiguratzeari lotutako lanak operazio-kostu berriak bihurtzen ari dira.

  Datu-baseak, objektu-biltegiratzea, domeinu-izenak, ziurtagiriak, posta elektronikoa, zeregin programatuak eta abar, eta abar.

  Zerbitzu-multzo asko bakoitza bere buruaren kabuz jarduten du, mantentze-kostu handiarekin.

- Hedagarritasun mugatua:

  [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) bezalako soluzioak SQLite-n eta objektu-biltegiratzean oinarrituta daude; hasiera arina izan arren, datu-base baten edukiera-muga 10 GB besterik ez da, eta idazketak puntu bakarreko kateamenduari jarraitzen dio.

  Edozein unetan sortutako aplikazio baten trafikoak edo datu-kopuruak bat-batean gora egiten badu, berehala talka egingo du edukieraren eta zama-ahalmenaren arkitektura-murriarekin.

Aro berriak arkitektura berria behar du.

AnyDB horretarako sortu da; Rust-en oinarrituta hasieratik eraiki da, adimen artifizialaren aroan datu-base mugabeak eusteko oinarri integrala ezartzeko.

AnyDB = objektu-biltegiratzea + datu-basea + zerbitzari gabe funtzioen exekuzio-ingurunea + zeregin programatuak + posta-zerbitzaria + ziurtagirien eskaera automatikoa + domeinuen izen-ebazpena + …

## Arkitekturaren abantaiak

### Datu-base mugabeak eta taula mugabeak eusten

Datu-base tradizional batean, datu-base edo taula bakoitzera sortzean, fitxategi-sisteman direktorio berriak eta fitxategi fisiko zenbait sortu behar dira, sistema-direktorioak kopiatu, eta zenbatetako MB diskoko espazioa, memoria nabarmena eta fitxategi-erremintzak erabiltzen dira. Hog mila baino gehiago sortzean, nodoa gainditzen du.

AnyDB-n, antolaera, datu-base eta taula bakoitza gako-espazio unitario baten barruko aurrakari arin eta zenbatetakoak dira; ez dira fitxategi fisikoak sortzen, ez prozesu independenteak ezta memoria-pila finkorik esleitzen dira.

Antolaera edo datu-base hutsa berria sortzean, diskoko metadatu gutxi gorabehera 1 KB gehitzen dira; taula hutsa berria sortzean, ehun byte inguruko metadatuak gehitzen dira.

Datuak eta metadatuak behar izatean kargatzen dira, inaktiboan automatikoki kanpo geratzen dira: multzoan milioika adimen-agenteek sortu eta luzaroan inaktibo geratutako datu-base eta taula dauden arren, eskaerarik ez dagoenean memoria-kostua ia nulua da, eta eskairik dagoenean berehara erantzuten du.

### Oinarri bakarrak stack osoa estaltzen du, kudeaketa-kostua murriztuz

Irudi bakarrak webgunearen atzealdearen funtzionamendu osoa jasotzen du, behar izatean gaituzteko:

- Datu-base erlazioan distribuitua (PostgreSQLarekin bateragarria, bektore eta testu-osoko bilaketak barne)
- Valkey-ren giltza-balio irakurketa-idazketa, Lua eskuizkribuak eta irakurketa-soilik erreplikak (beharren arabera aktibatuz)
- S3-rekin bateragarria den objektu biltegia
- Serverless funktzioen exekuzio-ingurunea
- Zerbitzu banatutako eginkizun programatuak
- Posta zerbitzaria
- Ziurtagirien eskaera automatizatua
- DNS aitzindariaren azterketa

Ez dagoela behar kanpoko hodei-zerbitzu askotan giltzak berriro konfiguratzeko; antolamendu bakarrarekin baimenak, mugak eta berdute bateko baliogabetea bateratu ahal dira.

Serverless funktzioen exekuzio-ingurunea, datu-base motorra eta objektu biltegia prozesu berean integratzeak zehazki elkar-zerbitzuen komunikazio-kostua ezabatzen du, eta errendimendu aipagarria ematen du:

- Sare salto askotakoa eta atezariaren kostua ezabatzen dira:

  Arkitektura hodei tradizionalean, funktzio batek datu-basea kontsultatzean sarea, TLS esku-petuak eta konexio-piloi agentea zeharkatu behar ditu (mahai-gela berean 1 eta 5 milisegundo inguru, eremu artean edo HTTP atezaria zeharkatuz 10 eta 30 milisegundo inguru); funktzio edo datu-baseak hodeiko objektu biltegia irakurtzeko edo idazteko HTTPS, sinadura autorketa eta atezariaren bideraketa behar ditu (10 eta 50 milisegundo maiztasun handian, isilean 50 eta 150 milisegundo ere).

  Zeregina komertzial baten eskaera batek datu-base kontsultu batzuk eta fitxategi irakurketa/idazketa edo bi izan baditu, zerbitzu arteko sare zeharkatzeak berak dozena milisegundo batzuk eta ehun milisegundo batzuk erabiltzen ditu.

- Prozesu barruko zuzeneko konektatzeak, hasieratik bukaerara azelerazio nabarmena ematen du:

  AnyDB kargatutako `workerd` funktzioen exekuzio-ingurunea, datu-base motorra eta objektu biltegia prozesu berean integratzen ditu, eta `hio` gertaera-ziklo berdinak partekatzen ditu; funktzioak nodoaren datu-basea, objektu biltegia eta gertaera-eragileak eskatzen dituenean zuzenean prozesu barruko kanalak erabiltzen du, HTTP baliabekoa, enkriptazio esku-peturen gehugarrik eta kanpoko atezari bideraketarik gabe.

  Nodo beraren barruan datu-base kontsulta eta objektu irakurketa/idazketa bakarrean 0,1 eta 0,5 milisegundo mailara jaisten da (multzoan nodoen artean barruko sareko QUIC zuzeneko konektatzeak ere 0,5 eta 2 milisegundo baino ez).

  Zerbitzu asko elkarrekin lotutako arkitektura tradizioarekin alderatuta, biltegi eta datu-base komunikazio atzerapena 10 eta 50 aldiz txikiagoa izan daiteke; eskaera berean datu-basea jarraian kontsultatzea, fitxategiak irakurri eta idatzi eta deitu-zuzenak piztea egin ohi duten interfaze tipikoetan eta agente zereginetan, hasieratik bukaerara erantzun-abiadura 5 eta 20 aldiz handiagoa izan daiteke, eta paralelotasun handiko atzerapena ere nabarmen txikiena.

### Gordetzeko kostuak asko murrizten dira

- Objektu biltegia: kode ezabagarriak eta mailakatze transparenteko konpresioa

  Tradizionalak diren hiruren erreplikoak diskoaren espazioa 3 aldiz erabiltzen duen bitartean, kode ezabagarriak 1,5 aldiz besterik ez behar du (multzo txikietan `2+1`, `4+2`) edo 1,25 aldiz (multzo handietan `8+2`, `16+4`); redundantzia modu horrekin berak 50% eta 58% espazioa aurrezten du.

  Horri Rust-ekin erabat eraikitako `mzstd` eta LZ4 mailakatze transparenteko konpresioa gehituta, erregistro, JSON eta testu motako objektuetan 50% eta 75% gehiago aurreten da (konprimatutako audio-bideoak eta irudiak automatikoki saltatzen dira, indarra ez galtzeko).

- Datu-base erlazioan: PostgreSQL tradizioaren hiruren erreplikoarekin alderatuta nabarmen gutxitzen da

  PostgreSQL eskuragarritasun handia tradizionala, maiz, buru baten eta bi meneko hiruren errepliko bidez egiten da; taulako datuak, erakusleiak eta erregistroak hirutan gordetzen dira.

  Gainera, PostgreSQL defaultean 2 KB baino handiagoak diren eremu handietan bakarrik balio sinpleko konpresioa pizten du (TOAST, `pglz` edo `lz4` erabiliz); zeregina erregularrako taula nagusietan lerro txikiak, testu laburrak eta erakusle orrialdeak ia konprimatzen ez dira.

  AnyDB taulak eta erakusleak datu bloke osorako mailakatze konpresioa egiten ditu (berotzako mailan LZ4, epel eta hotz mailetan konpresio-erraztasun handiagoa duen `mzstd`, hiztegi partekatuak onartuz), eta gero kode ezabagarri bidez (1,5 edo 1,25 aldiz) diskoan gordetzen du; atzealdean ezkerbehere bakarra elkartu behar da.

  Konpresio-tasa orokorra eta kode ezabagarriaren abantajeak guztira: testu handiak nagusi diren zerreginen kasuan ere (PostgreSQL-k TOAST konpresioa piztako), disko osoa tradizionalak diren hiruren erreplikoaren hiruranean edo bostean geratzen da; lerro txiki eta erakusle anitz nagusi direnean, diskoaren erabilerak bostean edo hamarnakain ere jaitsi daiteke.

### Datu-base bakarreko muga gainditzea, horizontalko hedaketa leuna

- Hasiera oso arina, datu-basea ez da mugatzen gainkarian:

  AnyDB-ren oinarria naturalki banakatutako zatiketa bidezko gordetzeari oinarritzen da.

  Ezkontzeko mikro-datubasea trafikoa igotzean automatikoki zati eta nodo artean hedatzen da, geldialdirik gabeko zatiketa edo motor arteko mugimendurik gabe.

- Estat gu gabeko kalkulua maila:

  Datu iraunkor guztiak objektu biltegi mailan gordetzen dira; kalkulu nodoen lokalitatean edozein unetan baztertu daitekeen azelerazio-cache bakarra dago.

  Kalkulu noduak trafikoa jarraian gehitu edo kentzen dira; akatsa gertatzen bada ere ez da lokal diskoa berreskuratzen; kontratua amaitzean (lehenetsita 15 segundoko, beharren arabera konfigura daiteke) beste nodo batek automatikoki hartzen du, konprometitutako transakziok ezinbestekik galtzen dira.

- Zabalkunde beroa onartzen da:

  Gordetze nodoak eta gordetze basanak jarraian zabaldu daitezke etendurarik gabe, datu-baseak kargatu edo datu zaharrak berreraikitzen ez dutenik.

  Adibidez, hasierako fasean 3 makinarekin `2+1` gordetze basana eraikitzen bada, datuak haztean makin berriak gehitu ondoren, `8+2` proporcio espazioagoa duen basana zuzenean gehi daiteke, eta basana berriaren pisua igoz datu berriak automatikoki basana berriara bideratzen dira.

  Makin zaharrak kentzeko, basana zaharraren pisua 0-ra jaitsi behar da, eta atzealdeak automatikoki abiadura mugatuz datu zaharrak basana berriara mugitzen ditu, online irakurketa/idazketari bidea uztearako; garbitu ondoren basana zaharra seguru erretiratu daiteke.

- Atzekalderako batuera lineako kontsultetatik bereizita:

  Diskoan zabora biltzea eta datuak elkartzea makina independente eta kostu baxu batera asinkronoan burutzera bereizi daitezke, online bilaketek ez duten indarra eta diskoan zabalera eskatzen, eta paralelotasun handiko atzerapena egonkorra mantentzen da.

### Oinarri exekuzio-inguruna eta konexioen hila

- Asinkrono exekuzio-inguruna eta sare libreria garatuak:

  Oinarria berretik garatutako [hio](https://atomgit.com/anydb/hio) da, asinkrono zuzendaritza, fitxategi I/O eta TCP, UDP, TLS, HTTP eta QUIC sare-stack osoa barne hartzen duena; Linux-en lehenetsita `io_uring` aktibatzen da, eta `epoll`-rekin automatikoki bateragarria da.

  Buri bakoitzeko hila ardatzak erabiltzen dira: lan-hilak CPU burrekin berdin-berdin lotuta daude, eta buri bakoitzak gertaera-ziklo eta memoria-pila independenteak ditu; bide beroetan nukleo arteko lock lehia eta testuinguru aldaketak ezabatzen dira.

  11 plataforma arteko gailu errealeetan eta 103 benchmark-eszenatoki konparazioetan, Rust async runtime nagusiekin alderatuta batez besteko abiztasun-igoera ×1.4.

- Konexio inaktibo masiboek ia ez dute memoria inongo:

  Linux-en neurtu duen 20.000 konexio TCP inaktibok 311,2 KiB pila memoria erabiltzen dute, konexio bakoitzeko 15 byte.

  Konexioa inaktibo geratzen denean, sistemak irakurketa/idazketa cachea eta exekuzio-testuingurua askatzen ditu, markatze txiki batzuekin porta zaindari bakarra utziz, eta ez da memorian berriro galdu.

  Luze inaktibo geratzen diren konexioen sesio egoera gehiago biltzen eta paketatzen da; askatutako memoria fisikoa erregularri antolatzen da eta eraginkizun-sistemai berretzen zaio.

  Bezero berriak eskaera berria bidaltzen duenean, sistemak berehalakoan pizten eta eszena berehara berreskuratzen du, zergetan ez litzateke sentituko.

## Esperientzia azkarra

Docker komando bakarrarekin nodo bakarreko instantzia bolumen iraunkor batekin abiarazi (pasahitza zurekin ordezkatuz):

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

Garapen lokal gehiagorako osasun egiaztapena eta Compose antolamendua [Garapen ingurunea](./deploy/dev.md) ikusi; ekoizpen makina zuzenean binario instalaketa eta eskuragarritasun handiko multzoa [Multzo online](./deploy/cluster.md) ikusi.

`ANYDB_POSTGRESQL_PASSWORD` PostgreSQL-en lehenespeneko pasahitza ezartzeko baino ez da erabiltzen; S3 objektu-biltegiratzearen sarbide-gakoa aldi berean hasieratzeko, ikusi [Hasieraketa eta kredituak kudeatzea](./deploy/init.md).

## Dokumentazioko nabigazioa

- [Arkitekturaren ikuspegi orokorra](./arch/overview.md): pila osoaren geruzen kokapena, erabiltzaile anitzeko gobernua eta geruza bakoitzeko prozesu bereko integrazio-mekanismoak.
- [Objektu-biltegiratze-geruza](./arch/storage.md): S3 protokoloarekin bateragarria, ezabatze-kodea, geruzatutako konpresioa, beroan eskalatzea, kontsentsuzko bideratzea eta disko biluzira zuzeneko idazketa.
- [Datu-base erlazionalaren geruza](./arch/db.md): PostgreSQL-rekin bateragarria, objektu-biltegiratzerako giltza-balio motorra, bi mailako cachéa, egoerarik gabeko konputazioa eta transakzio banatuak.
- [Funtzioen exekuzio-ingurunea eta hedapen-zerbitzuak](./arch/runtime.md): `workerd` funtzioen exekuzio-ingurunea barnean integratuta, zeregin programatu banatuak, posta elektronikoa, ziurtagiriak eta domeinu-izenen ebazpena.
- [Garapen-ingurunea](./deploy/dev.md): Docker bidezko nodo bakarreko abiarazte azkarra, iraunkortasuna egiaztatzea, erakunde anitzeko kudeaketa eta Compose bidezko orkestrazioa.
- [Lineako klusterra](./deploy/cluster.md): Linux-eko binario-paketeak eta systemd bidezko instalazioa, hiru nodoko erabilgarritasun handia eta biltegiratze-konputazio bereiziko klusterra.
- [Hasieraketa eta kredituak kudeatzea](./deploy/init.md): nodo bakarreko pasahitzak, motor guztien hasieraketa (PostgreSQL eta S3 giltzak) eta administratzaile nagusiaren berreskuratzea.
- [Kontrol-geruzaren lan-banaketa eta tokenak](./deploy/control.md): datu-basearen eta HTTP interfazearen lan-banaketa, jatorrizko rolen baimenak eta token-eredu bateratua.
- [PostgreSQL aktibatzea eta baimenak](./pg/provision.md): erakunde eta datu-base anitzeko kudeaketa, erabiltzaile-rolentzako baimenak eta barneko hedapenak.
- [Valkey aktibatzea eta baimentzea](./valkey/provision.md), non barne [konexioa eta irakurketa-idazketa](./valkey/usage.md), [Lua eskuizkribuak exekutatzea](./valkey/lua.md), [irakurketa-soilik erreplikak](./valkey/replica.md) eta [erabilera-kontsultak](./valkey/metering.md).
- [Objektu-biltegiratzea aktibatzea eta instalatzea](./storage/provision.md): biltegiratze-putzuak, sarbide-gakoa, bezeroen konexioa eta lineako eskalatzea.
- [Funtzioen exekuzio-ingurunea aktibatzea eta instalatzea](./fn/provision.md): funtzioak argitaratzea, pizgarrien bidezko deiak eta prozesu barruko lotura.
- [Konfigurazio-fitxategien erreferentzia](./deploy/config.md): `node.nt` fitxategiaren eta aukerako rol bakoitzeko `.nt` fitxategien, baita ingurune-aldagaien ere, azalpen osoa.
- [Domeinu-izenen ebazpena](./dns/provision.md): eremu autoritatiboak eta erregistroak, baita posta elektronikorako erregistro dinamikoen sorkuntza ere.
- [Ziurtagirien automatizazioa](./cert/provision.md): ACME bidezko automatikoa bideratzea eta berritzea, beroan kargatzea eta muturreko hainbatetara bidaltzea.
- [Posta elektronikoko zerbitzua](./mail/provision.md): posta elektronikoko domeinua aktibatzea, DKIM, bideratze-berbideratzea eta mezuak bidaltzeko kontuak.

## Iturri-kodetik eraikitzea

Rol bakoitzaren arabera binarioaren tamaina murriztu edo kernelaren garapenean parte hartu nahi baduzu, zuzenean klonatu dezakezu `anydb` kode irekiko biltegia eta eraiki (aurretik Rust tresna-katea eta [Bun](https://bun.sh) instalatuta):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Deskargatu bertsio finko duen workerd independentea (aplikazioaren lan-espazioko mendekotasunak ebazteko beharrezkoa)
./sync.js

# Eraiki zerbitzaria (anydbd) eta komando-lerroko tresna (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Lehenetsitako eraikuntzak PostgreSQL, S3, objektu-biltegiratzea, giltza-balio banatua, kontsentsua, zeregin programatuak, domeinu-izenen ebazpena eta posta elektronikoa barne hartzen ditu; ez da Bazel instalatu behar. Funtzio serverlessen exekuzio-ingurunea (`workerd`) ere barnean sartu nahi baduzu, Bazel instalatu eta `worker_workerd` ezaugarria aktibatu.

Rolen konbinazioen eraikuntza independenteen adibideak：

```sh
# Biltegiratze oinarra bakarrik eraiki (objektuak, giltza-balioak, kontsentsua eta konpaktazioa)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# PostgreSQL eta S3 ateak bakarrik eraiki
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Garapenean parte hartu eta proba-sorta exekutatzea nahi baduzu, exekutatu `./init.sh` garapeneko script partekatuak instalatzeko eta ondoren exekutatu `./test.sh`; eraiki aurretik, `./sync.js --dry-run` erabil dezakezu lan-espazioko direktorioa aldez aurretik egiaztatzeko. Lan-espazioko egiaztapen gehiago, moduluen arabera egindako probak eta lineatik kanpoko eraikuntzaren jarraibideak ikusi [Biltegi bakarreko eraikuntza eta probak](https://atomgit.com/anydb/anydb/blob/main/BUILD.md) dokumentuan.

## Erlazionatutako errepisatorioak eta irakurketa gehigarria

- [Docker Hub-en irudi ofiziala](https://hub.docker.com/r/anydb/anydb): Linux AMD64 eta ARM64 bi arkitekturarako aurrez eraikitako irudiak.
- [Ontzi orkestrazioa eta klik bakarreko garapen-ingurunea](https://github.com/anydb-run/docker): makina bakarreko eta bi datu-baseko garapen-orkestrazioa, PostgreSQL natiboaren ingurune-erreferentzia eta web kontsola.
- [Konpatibiltasuneko proba-multzoa](https://atomgit.com/anydb/compat): driver errealei eta kode irekiko aplikazioei zuzendutako amaiera-amarako konpatibiltasun-egiaztapena.
- [Errendimendu-ebaluazio lan-espazioa](https://atomgit.com/anydb/bench): YCSB, TPC-H eta objektu-biltegiko karga mistoen erreferentzia-probak.
