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

  Voor die eindelose mikrodatabasisse wat enige oomblik geskep en daarna lank in rustestand bly, is die hardeware te krap en kan dit daarvoor maar net hulpeloos toekyk.

- Hoë bedryfs- en instandhoudingskompleksiteit:

  Nodate ontwikkelingskoste voortdurend daal, word "een sin, een webwerf" die norm.

  Om omgewings vir intelligente agente op te stel en sleutels te konfigureer, word die nuwe bedryfs- en instandhoudingskoste.

  Databasisse, objekberging, domeinnames, sertifikate, e-pos, geplande take, en so aan.

  Verskeie dienste funksioneer elk vir homself; instandhoudingskoste is hoog.

- Beperkte skaleerbaarheid:

  Oplossings soos [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) is gebou op SQLite en objekberging. Hoewel hulle lig begin, is die kapasiteitslimiet van een databasis slegs 10 GB, en skryfwerk word deur een enkele punt se seriële verwerking beperk.

  Sodra die verkeer en datavolume van 'n terloops geskepte toepassing skielik toeneem, bots dit vinnig teen die argitektoniese plafonne van kapasiteit en deurslag.

'n Nuwe era vereis 'n nuwe argitektuur.

AnyDB is juis hiervoor ontwikkel: vanaf nul in Rust gebou, as ’n volledige stakbasis vir eindelose databasisse, spesifiek vir die era van kunsmatige intelligensie.

AnyDB = objekberging + databasis + serverless-funksie-uitvoeringsomgewing + geplande take + e-posbediener + geoutomatiseerde sertifikaataanvraag + domeinnaamoplossing + …

## Argitektuurvoordele

### Ondersteuning vir eindelose databasisse en eindelose tabelle

By tradisionele databasisse vereis die skepping van elke databasis of tabel die aanmaak van nuwe gidsse en verskeie fisiese lêers in die lêerstelsel, asook die duplisering van stelselgidsse. Dit beslaan etlike MB skyfruimte en aansienlike geheue en lêerhandvatsels; wanneer tienduisende daarvan geskep word, kan dit die nodus oorlaai.

In AnyDB is elke organisasie, databasis en tabel bloot ’n ligte, genommerde voorvoegsel binne ’n eenvormige sleutelruimte. Geen fisiese lêers word geskep nie, en geen onafhanklike prosesse of vaste geheuepoole word toegewys nie.

Die skepping van ’n leë organisasie of databasis voeg slegs ongeveer 1 KB meta-data op die skyf by; ’n leë tabel voeg net ’n paar honderd grepe meta-data by.

Data en meta-data word na behoefte gelaai en outomaties uit die geheue verwyder wanneer dit onbenut is: selfs al lê miljoene databasisse en tabelle wat deur intelligente agente geskep is lank in rustestand in die kluster, is die geheueverbruik byna nul wanneer daar geen versoeke is nie, en reageer dit onmiddellik wanneer versoeke inkom.

### Een onderlaag dek die volledige stek en verminder bedryfskoste

Een enkele spieël bevat al die vermoëns wat ’n volledige webwerf se agterkant benodig, en kan na behoefte geaktiveer word:

- Verspreide relasionele databasis (versoenbaar met PostgreSQL, met ingeboude vektor- en volledigetekssoektogte)
- Valkey-sleutelwaarde-lees- en skryfoperasies, Lua-skripte en lees-enige-replika's (op aanvraag ingeskakel)
- S3-versoenbare objekberging
- Bedryfstyd vir bedienerslose funksies
- Verspreide beplande take
- E-posbediener
- Geoutomatiseerde sertifikaasaanvrae
- Gesaghebbende domeinnaamoplossing

Jy hoef nie meer herhaaldelik sleutels tussen 'n tiental eksterne wolkdienste te konfigureer nie. Vir 'n enkele organisasie kan jy magtiging, limiete en herwinning eenvormig bestuur.

Deur die bedryfstyd vir bedienerslose funksies, die databasismotor en objekberging in dieselfde proses te integreer, kan die kommunikasiekoste tussen dienste ook direk uitgeskakel word, wat ’n aansienlike prestasieverbetering meebring:

- Vermy netwerkkoste oor verskeie oorgange en gateways:

  In tradisionele wolkargitektuur moet ’n funksie wat ’n databasis bevra, deur die netwerk, ’n TLS-onderhandeling en ’n verbindingspoelproksi beweeg (gewoonlik 1 tot 5 millisekondes in dieselfde datacenter, maar dikwels 10 tot 30 millisekondes oor verskillende streke of deur ’n HTTP-gateway); lees- en skryfoperasies tussen funksies of databasisse en wolkobjekberging moet ook deur HTTPS, ondertekeningsverifikasie en gateway-omleiding beweeg (10 tot 50 millisekondes per operasie, met langstertgevalle wat dikwels 50 tot 150 millisekondes bereik).

  As ’n enkele sakeversoek net ’n paar databasisvrae en een of twee lêerlees- of -skryfoperasies behels, kan die netwerkrondereise tussen dienste alleen reeds tientalle tot honderde millisekondes opslok.

- Direkte verbindings binne dieselfde proses versnel end-tot-end aansienlik:

  AnyDB integreer die ingeboude `workerd`-funksiebedryfstyd, databasismotor en objekberging in dieselfde proses, waar hulle dieselfde `hio`-gebeurtenislus deel. Wanneer ’n funksie op die databasis, objekberging of gebeurtenisuitlokkers op dieselfde nodus toegaan, gebruik dit direk interne proseskanale — sonder HTTP, sonder bykomende kriptografiese onderhandelings en sonder omleiding deur eksterne gateways.

  ’n Enkele databasisvraag of objeklees- en -skryfoperasie op dieselfde nodus word tot die 0,1- tot 0,5-millisekondevlak verminder (selfs ’n direkte QUIC-verbinding tussen nodusse in die kluster neem slegs 0,5 tot 2 millisekondes).

  Vergeleke met tradisionele argitekture wat uit verskeie dienste saamgestel is, kan die kommunikasievertraging per bergings- en databasisvraag met 10 tot 50 keer verminder word. Vir tipiese koppelvlakke en intelligente agenttake wat binne een versoek opeenvolgend ’n databasis bevra, lêers lees en skryf, en terugroepe aktiveer, kan die end-tot-end-responstempo gewoonlik met 5 tot 20 keer verbeter, terwyl die langstertvertraging onder hoë mededinging ook aansienlik ingeperk word.

### Beduidend laer stooringskoste

- Objekberging: uitwisingskode plus gelaagde deursigtige kompressie

  In vergelyking met tradisionele drievoudige replikasie, wat 3 keer soveel skyfruimte benodig, vereis uitwisingskode slegs 1,5 keer soveel (klein klusters: `2+1`, `4+2`) of selfs 1,25 keer soveel (groot klusters: `8+2`, `16+4`). Slegs deur redundansie te gebruik, spaar dit 50% tot meer as 58% ruimte.

  Wanneer dit verder gekombineer word met die suiwer Rust-geïmplementeerde `mzstd` en LZ4 se gelaagde deursigtige kompressie, kan dit tipies nog 50% tot 75% ruimte bespaar op logboeke, JSON- en teksagtige objekte (reeds gekomprimeerde klank- en videobestande, asook prente, word outomaties oorgeslaan sodat rekenkrag nie vermors word nie).

- Relasionele databasis: aansienlike kostevermindering vergeleke met tradisionele drievoudige PostgreSQL-replika’s

  Hoogbeskikbare PostgreSQL word tradisioneel as een hoofnodus en twee ondergeskikte nodusse, oftewel ’n drievoudige replika-uitplasing, ontplooi, waarbij tabeldata, indekse en logboeke almal in drie volledige kopieë bewaar word.

  Terselfdertyd aktiveer PostgreSQL standaard slegs enkelswaarde-kompressie (TOAST, met `pglz` of `lz4`) vir groot velders groter as 2 KB. In tipiese sake-tabelle met talle klein reëls, kort teks en indeksblaaie word daar dus basies geen kompressie toegepas nie.

  AnyDB pas gelaagde kompressie op datablokke toe vir hele tabelle en indekse (LZ4 vir die warm laag, en `mzstd` met ’n hoër kompressieverhouding vir die warm- en koue lae, met ondersteuning vir gedeelde woordeboeke). Daarna word die data volgens uitwisingskode (1,5- of 1,25-voudig) op die skyf geskryf, en die agtergrondproses hoef dit slegs een keer saam te voeg.

  Met die kombinasie van kompressie- en uitwisingskodevoordele beslaan die totale skyfruimte gewoonlik slegs een derde tot een vyfde van tradisionele drievoudige replika’s, selfs wanneer die data hoofsaaklik uit lang teks bestaan (waar PostgreSQL reeds TOAST-kompressie toegepas het). As die data hoofsaaklik uit tipiese klein reëls en talle indekse bestaan, kan die skyfruimte selfs tot een vyfde of een tiende gereduseer word.

### Oorskry die beperkings van 'n enkele databasis en skaal glad horisontaal uit

- Begin uiters lig en skaal sonder dat databasisse oorgeplaas hoef te word wanneer die volume toeneem:

  AnyDB se onderliggende argitektuur is van nature gebaseer op verspreide, gesplete berging.

  Mikrobasisse wat sommer geskep is, skaal outomaties oor fragmente en nodusse wanneer die verkeer skerp toeneem—sonder dat dit afgeskakel, opgesplits of na 'n ander uitvoeringstyd oorgeplaas hoef te word.

- Toestandlose berekeningslaag:

  Alle persistente data word in die objekberglag gestoor; berekeningsnodusse behou lokaal slegs versnellingstempore wat enige tyd weggegooi kan word.

  Berekeningsnodusse kan enige tyd volgens die verkeer bygevoeg of verwyder word. Selfs as ’n nodus onverwags uitval, hoef die plaaslike skyf nie gered te word nie. Wanneer die huurperiode verstryk (standaard 15 sekondes, maar aanpasbaar), neem ander nodusse outomaties oor, sonder enige verlies aan reeds ingediende transaksies.

- Ondersteuning vir warm uitbreiding:

  Bergingsnodusse en bergingspoole kan deurgaans aanlyn uitgebrei word sonder om die diens af te haal, sonder dat databasisse tydelik oorgedra of bestaande data herbou hoef te word.

  Byvoorbeeld, ’n `2+1`-bergingspool kan aanvanklik met 3 masjiene opgestel word. Namate die data groei en nuwe masjiene bygevoeg word, kan ’n nuwe pool met die meer ruimtebesparende `8+2`-verhouding direk aangesluit word. Deur die gewig van die nuwe pool te verhoog, word nuwe data outomaties daarna oorgelei.

  Wanneer ou masjiene afgehaal moet word, stel die gewig van die ou pool eenvoudig op 0. Die agtergrondproses sal dan die oordrag van ou data na die nuwe pool vertraag om ruimte te maak vir aktiewe lees- en skryfoperasies. Sodra die ou pool leeg is, kan dit veilig afgedank word.

- Ontkoppeling tussen agtergrondsamevoeging en aanlyn navrae:

  Diskintensiewe data-samesmelting en rommelversameling kan na onafhanklike, goedkoop masjiene verskuif word en asynk uitgevoer word, sodat dit nie die rekenkrag of skyfbandwydte van aanlyn navrae beslag lê nie en vertraging onder hoë mededinging stabiel bly.

### Eie onderliggende bedryfstyd en verbindingsrustestand

- Eie asynkroniese bedryfstyd en netwerkbiblioteke:

  Die onderliggende laag is gebaseer op die eie [hio](https://atomgit.com/anydb/hio), wat asynkroniese beplanning, lêer-I/O en die TCP-, UDP-, TLS-, HTTP- en QUIC-netwerkstappe volledig dek. Op Linux word `io_uring` standaard geaktiveer en is dit outomaties versoenbaar met `epoll`.

  Dit gebruik ’n argitektuur met een draad per kern, waar werksdrae een-tot-een aan CPU-kerns gekoppel is. Elke kern beskik oor sy eie gebeurtenislus en geheuepool, wat mededinging om slotte oor kerngrense en konteksverwisselings op kritieke paaie uitskakel.

  In 'n vergelyking oor 103 maatstapscenario's op 11 werklike masjiene met verskillende platforms, is dit gemiddeld ×1.4 vinniger as gangbare Rust-async-uitvoeringstye.

- Talle inaktiewe verbindings gebruik feitlik geen geheue nie:

  Op Linux beslaan 20 000 onaktiewe TCP-verbindings in toets slegs 311,2 KiB hoopgeheue, oftewel 15 grepe per verbinding.

  Sodra ’n verbinding onaktief word, stel die stelsel die lees- en skryftempore en uitvoeringskonteks daarvan vry en behou slegs ’n uiters klein merker om die poort dop te hou, sonder om verder geheue te vermors.

  Vir verbindings wat lank onaktief bly, word die sessietoestand verder saamgepak en sentraal gestoor; die vrygestelde fisiese geheue word gereeld opgeruim en aan die bedryfstelsel terugbesorg.

  Sodra ’n kliënt ’n nuwe versoek stuur, word die verbinding onmiddellik ontwaak en die vorige toestand herstel, sonder dat die toepassing dit raaksien.

## Vinnige begin

Gebruik een Docker-opdrag om ’n enkelnodus-instantie met persistente volumes op te stel (vervang die wagwoord met jou eie):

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

Vir meer inligting oor plaaslike ontwikkeling, gesondheidskontroles en Compose-orkestrasie, sien [Ontwikkelingsomgewing](./deploy/dev.md); vir produksie-installasie van binêre lêers op barebone-masjiene en beskikbare klusters, sien [Aanlyn kluster](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` word slegs gebruik om die verstek-PostgreSQL-wagwoord in te stel; as u terselfdertyd die S3-objekberging-toegangssleutels wil initialiseer, raadpleeg asseblief [Initialisering en bewysbestuur](./deploy/init.md).

## Dokumentasienavigasie

- [Argitektuuroorsig](./arch/overview.md): posisionering van elke laag in die volledige stek, multi-tenant-bestuur en integrasie van al die lae binne dieselfde proses.
- [Objekberginglaag](./arch/storage.md): S3-kompatibele protokol, erasiekodering, gelaagde kompressie, warm uitbreiding, konsensusroetes en regstreekse skryf na blote skyf.
- [Relasionele databaselaag](./arch/db.md): PostgreSQL-kompatibiliteit, 'n objekgeoriënteerde sleutelwaarde-enjin, tweevlak-kas, staatlose berekening en verspreide transaksies.
- [Funksie-uitvoeringstyd en uitbreidingdienste](./arch/runtime.md): ingeboude `workerd`-funksie-uitvoeringstyd, verspreide geboekte taken, e-pos, sertifikate en domeinnaamoplossing.
- [Ontwikkelingsomgewing](./deploy/dev.md): vinnige eenknooppunt-opstart met Docker, verifikasie van duursamenheid, bestuur van verskeie organisasies en Compose-orkestrasie.
- [Aanlynkluster](./deploy/cluster.md): Linux-binêre pakkette en systemd-uitrol, drie-knooppunt-hoogbeskikbaarheid en 'n kluster met geskeide berging en berekening.
- [Initialisering en bewysbestuur](./deploy/init.md): enkelmasjien-wagwoorde, initialisering van alle enjins (PostgreSQL en S3-sleutels) en herstel van die stamadministrator.
- [Kontrolevlak-taakverdeling en tokens](./deploy/control.md): taakverdeling tussen databasis en HTTP-koppelvlakke, inheemse roltoekennings en 'n eenvormige tokenmodel.
- [PostgreSQL-aktivering en regte](./pg/provision.md): bestuur van verskeie organisasies en -databases, roltoekennings en ingeboude uitbreidings.
- [Valkey-aktivering en -toekennings](./valkey/provision.md), insluitend [verbindings- en lees-/skryfwerk](./valkey/usage.md), [Lua-skripte uitvoer](./valkey/lua.md), [lees-enige-replika's](./valkey/replica.md) en [gebruiksnavrae](./valkey/metering.md).
- [Aktivering en uitrol van objekberging](./storage/provision.md): bergingspoel, toegangssleutels, kliëntekoppelvlak en aanlyn-uitbreiding.
- [Aktivering en uitrol van die funksie-uitvoeringstyd](./fn/provision.md): publiseer funksies, trigger-aanroepies en bind binne die proses.
- [Verwysing na konfigurasielêers](./deploy/config.md): volledige beskrywings van `node.nt` en die `.nt`-lêers vir elke opsionele rol, asook omgewingsvariabele.
- [Domeinnaamoplossing](./dns/provision.md): gesaghebbende sones en rekords, dinamies gesintetiseerde e-posrekords.
- [Sertifikaatoutomatisering](./cert/provision.md): ACME-outomatiese uitreiking en hernuwing, warm laai en verspreiding na verskeie eindpunte.
- [E-posdiens](./mail/provision.md): aktiveer e-posdomeine, DKIM, roete-omleiding en verstuuringsrekenings.

## Bou vanaf bronkode

As u die binêre grootte volgens rol wil verklein of aan kernontwikkeling wil deelneem, kan u die oopbron-repositorium `anydb` direk kloon en bou (installeer vooraf die Rust-werktuigketting en [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Haal die vasgestelde weergawe van die onafhanklike workerd op (nodig om die toepassingswerkruimte se afhanklikhede op te los)
./sync.js

# Bou die bediener (anydbd) en die opdragtregtern-hulpmiddel (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Die verstekbou sluit PostgreSQL, S3, objekberging, verspreide sleutelwaarde, konsensus, geboekte taken, domeinnaamoplossing en e-pos in; Bazel hoef nie geïnstalleer te word nie. As u die serverlose funksie-uitvoeringstyd (`workerd`) ook wil insluit, installeer Bazel en skakel dan die `worker_workerd`-eigenskap aan.

Voorbeelde van onafhanklike bou volgens rolkombinasies:

```sh
# Bou slegs die stoorfundament (objekte, sleutel-waarde, konsensus en kompaksie)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Bou slegs die PostgreSQL- en S3-gate
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

As u aan ontwikkeling wil deelneem en die toetspakket wil uitvoer, voer `./init.sh` uit om die gedeelde ontwikkelingskripte te installeer en voer daarna `./test.sh` uit; voor die bouproses kan u ook `./sync.js --dry-run` gebruik om die werksruimtekatalogus vooraf te kontroleer. Vir meer inligting oor werksruimteverifikasie, modulêre toetse en aflynbou, sien [Enkele-repository-bou en -toetsing](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Verwante repositories en verdere leeswerk

- [Amptelike Docker Hub-beeld](https://hub.docker.com/r/anydb/anydb): Vooraf geboude beelde vir Linux AMD64- en ARM64-argitektuures.
- [Container-orkestrasie en een-klik-ontwikkelingsomgewing](https://github.com/anydb-run/docker): Orkestrasie vir een-enkele rekenaar- en dubbel-database-ontwikkeling, oorspronklike PostgreSQL-vergelykingsomgewing en webkonsol.
- [Versoenbaarheidstoetspakket](https://atomgit.com/anydb/compat): End-to-end-versoenbaarheidsverifikasie vir werklike drywers en oopbron-toepassings.
- [Prestasie-evaluering-werkruimte](https://atomgit.com/anydb/bench): Grondlyntoetse met gemengde lasse vir YCSB, TPC-H en objekberging.
