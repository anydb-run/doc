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

  Antaŭ senfinaj mikrobazoj kreblaj ajnmomente kaj longtempe dormantaj, la hardenaro streĉiĝas ĝis la rando kaj nur senpove suspiras.

- Alta komplekseco de funkciado:

  Kun la malkreskantaj kostoj de disvolvo, «krei retservilon per unu frazo» iĝas normala.

  Krei mediojn por agentoj kaj agordi ŝlosiloj fariĝas novaj operaciaj kostoj.

  Datumbazoj, objekta konservado, domajnoj, atestiloj, retpoŝto kaj horloĝigitaj taskoj, kaj tiel plu.

  Multaj servoj agas sendependaj, kaj la manuteno estas altkosta.

- Limitebleco de skalebleco:

  Solvo reprezentata de [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) baziĝas sur SQLite kaj objekta konservado; kvankam ĝi komencas lege, la kapacita limo de unu datumbazo estas nur 10 GB, kaj la skribado ankaŭ estas limigita per unuopa punkta sekvenco.

  Kiam ajn la trafiko de iu laŭvole kreita apliko eksplodas kaj la datumoj rapide kreskas, ĝi baldaŭ renkontos la arkitekturajn plafonojn de kapacito kaj trafluoj.

Nova epoko bezonas novan arkitekturon.

AnyDB naskiĝis precize por tio: konstruita de nulo sur Rust, ĝi estas plustaka fundamento por senfinaj databazoj en la erao de artefita inteligenteco.

AnyDB = objekta konservado + datumbazo + ekzecaĵo por sen-servilaj funkcioj + horloĝigitaj taskoj + retpoŝta servilo + aŭtomatizado de atestila peto + domajna solvo + …

## Arkitekturaj avantaĝoj

### Subteno de senfinaj databazoj kaj senfinaj tabeloj

Tradiciaj databazoj por ĉiu nova bazo aŭ tabalo kreos novan dosierujon kaj plurajn fizikajn dosierojn en la dosiersistemo, kopios sisteman katalogon, kaj okupos plurajn MB da diskspaco kaj konsiderindan kvanton da memoro kaj dosieraj poĉoj; post dek miloj la nodo kolapsas.

En AnyDB, ĉiu organizaĵo, databazo kaj tabalo estas nur leĝera numerita prefikso en unuigita ŝlosila spaco; oni ne kreas fizikajn dosierojn, ne asignas sendependajn procezojn aŭ fiksajn memorpoŝojn。

Kreo de malplena organizaĵo aŭ malplena databazo aldonas nur ĉirkaŭ 1 KB da metadatoj sur la disko; kreco de malplena tabalo aldonas nur kelkcentojn da bajtoj da metadatoj.

Datumoj kaj metadatoj ŝargiĝas laŭ demando kaj aŭtomate foriĝas kiam senaktivaj: eĉ se en la grupo kuŝas miloj da databazoj kaj tabeloj kreitaj de agentoj kaj longtempe dormantaj, la memora kosto sen petoj estas preskaŭ nula, kaj kun petoj la respondo estas tuj.

### Unu fundo kovras la tutan stackon, reduktante funkciadkostojn

Unu imago kunigas ĉiujn kapablojn bezonatajn por tuta rettabla fono, aktivigeblaj laŭ demando:

- Distribuita relacia databazo (PostgreSQL-kongrua, kun enkonstruita vektora kaj plenteksta serĉo)
- Objekta stokado S3-kongrua
- Sen-servera funkciruna tempo
- Distribuitaj planitaj taskoj
- Poŝta servilo
- Aŭtomata atestila apliko
- Aŭtoritata domajna rezolvo

Ne plu necesas ripetite konfiguri ŝlosilojn inter dek eksteraj kludservoj; ĉirkaŭ unu organizo eblas unuigi aŭtorizon, limojn kaj unu-klakan revokon.

Kunigo de la sen-servera funkciruna tempo, databaza inĝeno kaj objekta stokado en sama procezo rekte forigas inter-servan komunikan koston kaj donas konsiderindan rendimentan plibonigon:

- Forigo de pluraŭda retera kaj ŝluzeja kosto:

  En tradicia kluva arĥitekturo funkcio serĉanta en databazo devas trapasi reton, TLS-manŝaklon kaj ligan poĉan agenton (samejo kutime 1–5 ms; zono-traversa aŭ tra HTTP-ŝluzo ofte 10–30 ms); funkcio aŭ databazo leganta/skrabanta kluvan objekta stokadon ankoraŭ devas uzi HTTPS, subskriban aŭtentigon kaj ŝluzan transdonadon (unufoje 10–50 ms; longa vosto ofte 50–150 ms).

  Unu biznesa peto, enhavante kelkajn databazajn serĉojn kaj unu-du dosierajn leg/skrabojn, jam konsumas dekonojn ĝis centoj da milisekundoj nur pro inter-serva reta irado-veno.

- Direkta konekto ene de procezo, substara fin-ĝis-fin akcelo:

  AnyDB kunligas la enkorpon `workerd` funkcirunan tempon, databazan inĝenon kaj objekta stokadon en sama procezo, dividanta saman `hio` eventan ciklon; funkcioj alirantaj la nodan databazon, objekta stokadon kaj eventajn trigerilojn rekte uzas procezaŭjn kanalojn – nula HTTP, nula kroma cifriga manŝako, nula eksterŝluza transdonado.

  En la nodo unufoja databaza serĉo kaj objekta leg/skrabo malaltiĝas al 0,1–0,5 ms (interserĉa inter-noda tra enreta QUIC-rekta konekto estas nur 0,5–2 ms).

  Kompare al tradicia multserva kunmetita arĥitekturo la latenco de unufoja stokado kaj databaza komunko reduktetas 10–50 foje; por tipaj interfacoj kaj agentaj taskoj kun konsekutivaj databazaj serĉoj, dosieraj leg/skraboj kaj kolumvokoj en unu peto la fina fina responda rapido kutime pliboniĝas 5–20 foje, kaj la longa-vosta latenco sub alta konkureco ankaŭ ampleksmalpliĝas.

### Granda redukto de stokadkostoj

- Objekta stokado: Forigokodo kun etapa travidebla kompresio

  Kompare al tradicia trikopio kiu okupas 3-foldan diskon, forigokodo bezonas nur 1,5-foldon (malgrandaj grupoj `2+1`, `4+2`) eĉ 1,25-foldon (grandaj grupoj `8+2`, `16+4`); per la reduneca maniero sola oni ŝparas 50%–58% aŭ pli da spaco.

  Aldonante puran Rust-bazitan `mzstd` kaj LZ4-etapan travideblan kompresion, por ĵurnaloj, JSON kaj tekstaj objektoj oni kutime pliaŭ ŝparas 50%–75% (jam kompresitaj aŭdiovideoj kaj bildoj aŭtomate preteratariĝas, ne ĝenante komputkapaciton).

- Relacia databazo: Substara kostoreduktado kompare al tradicia PostgreSQL trikopio

  Tradicia altehavebla PostgreSQL kutime uzas unu ĉefan kaj du servan kopiojn; tabulaj datumoj, indicoj kaj ĵurnaloj ĉiuj stokatas trioble.

  Samtempe PostgreSQL defaŭte nur aktivigas unuvaloran kompresion (TOAST, uzante `pglz` aŭ `lz4`) por kampoj super 2 KB; en kutimaj negocaj tabeloj granda kvanto da malgrandaj linioj, mallongaj tekstoj kaj indicaj paĝoj estas preskaŭ ne kompresataj.

  AnyDB kompresas tabelojn kaj indicojn po datumaj blokoj etape (varma etapo per LZ4; varmetala kaj malvarma etapoj per `mzstd` kun pli alta kompresa proporcio kaj subteno de dividita vortaro), poste skribas per forigokodo (1,5- aŭ 1,25-foldo) al disko, kaj la fona tasko bezonas nur unufojan kunmeton.

  Kun kompresia proporcio kaj forigokoda avantaĝo: eĉ se la negoco ĉefe konsistas el grandaj tekstoj (PostgreSQL jam aktivigis TOAST-kompresson), la tuta diska uzado kutime estas nur la triona ĝis kvina parto de tradicia trikopio; se la negoco ĉefe konsistas el normalaj malgrandaj linioj kaj multaj indicoj, la diska uzado eĉ povas malaltiĝi al la kvina ĝis dekua parto.

### Rompi la limon de unu datumbazo, glata horizontala vastigo

- Tre malpeza ekstarto, sen datumbaza transloko ĉe trafikoesplodo:

  AnyDB fone nature baziĝas sur distribuita pecuma stokado.

  Mikrodatabumbazo kreita laŭvole aŭtomate etendiĝas tra ĉiopiecoj kaj nodoj kiam trafiko eksplodas, sen neceso de serva ĉesigo, splito aŭ inter-ilo migrado.

- Senstata komputa etoso:

  Ĉiuj persistantaj datumoj depoviĝas en la objekta stokada etoso; la komputa nodo loke tenas nur akcelan kaŝmemoron, kiun oni povas ajnmomente ĵeti for.

  Komputaj nodoj povas ajnmomente aldoniĝi aŭ foriri laŭ trafiko; eĉ ĉe neatendita falado ne bezonas savado de lokaj diskoj – post la lojka periodo (defaŭte 15 sekundoj, agordebla laŭ bezono) aliaj nodoj aŭtomate prenas, kun nula perdo de jam submetitaj transakcioj.

- Subteno de varma plivastigo:

  Stokaj nodoj kaj stokaj poŝoj dum la tuta procezo subtenas enretan etendadon sen haltigo; ne bezonas haltado por datumtransloko nek refabro de malnovaj datumoj。

  Ekzemple en la komenco oni kreis `2+1`-stokan poĉon per 3 maŝinoj; post aldono de novaj maŝinoj laŭ datumkresko, oni povas rekte ŝargi novan poĉon laŭ pli spacaŭta `8+2`-proporcio, kaj simple altigante la pezon de la nova poĉo, novaj datumoj aŭtomate fluas al ĝi.

  Kiam necesas forigi malnovan maŝinion, reduktu la pezon de la malnova poĉo al 0; la fona tasko aŭtomate limos la rapidecon por transloki malnovajn datumojn al la nova poĉo kaj cedi la vojon al enretaj leg/skraboj – post plena transloko la malnova poĉo povas sekure retiriĝi.

- Disigo de fona kunigo kaj reta petado:

  Diska-intensa datumkunmeto kaj rubo-ĝisigo povas esti eligitaj al aparta malkarisma maŝino kaj ruli asinkrone, ne preante la komputkapaciton aŭ diskbanĝon de enretaj enketadoj, garantante latencstabilecon sub alta konkureco.

### Propra fona rultempo kaj konekta dormo

- Propra asinkrona rultempo kaj reta biblio:

  Fone baziĝas sur propra [hio](https://atomgit.com/anydb/hio), ĉipavume kovrante asinkronan disponadon, dosieran I/O kaj TCP-, UDP-, TLS-, HTTP- kaj QUIC-retajn stakojn; sur Linux defaŭte aktivigas `io_uring` kaj aŭtomate kongruas kun `epoll`.

  Uzante unufaditan arkitekturon po kerno, laborfadetoj estas unu-al-unu ligitaj al CPU-kerno; ĉiu kerno posedas ekzkluzivan eventaĵan ciklon kaj memoran poĉon, forigante interkernan ŝlosilan konkurecon kaj kontekstŝanĝon en varmpintaj vojoj.

  En komparo sur 11 realaj maŝinoj de diversaj platformoj kaj 103 bazskuraj scenaroj, la averaĝa akcelo estas ×1.4 kompare kun ĉeffluaj asinkronaj Rust-rultempoj.

- Grandega nombro da neaktivaj konektoj preskaŭ ne okupas memoron:

  Sur Linux mezuriĝis, ke 20 000 idle TCP-konektoj okupas nur 311,2 KiB da stakmemoro, ekvivalente al 15 bajtoj po konekto.

  Kiam konekto fariĝas idle, la sistemo liberigas ĝian leg/skrab-kaŝmemoron kaj ekzektan kontekston, lasante nur tre etan markon por la aŭskulta pordo, ne plu malplene konsumante memoron.

  Por longtempe neaktivaj konektoj sesiaj statoj estas plue kolektite pakaĵigitaj; la liberiĝinta fizika memoro estas regule ordigata kaj restarata al la operaciumo.

  Poste kiam la kliento sendas novan peton la sistemo momente vigliĝas kaj restarigas la lokon, sen perceptebla efiko al la negoco.

## Rapida sperto

Per unu Docker-ordono lanĉu ununodecan instancon kun daŭra volumo (anstataŭu la pason vian ŝifron):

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

Pli pri loka evoluo, sanaĵkontrolo kaj Compose-organizado vidi [Milda medio](./deploy/dev.md); por produksa nura-maŝina binara instalado kaj altehavebla grupo vidi [Enreta grupo](./deploy/cluster.md)。

`ANYDB_POSTGRESQL_PASSWORD` estas nur uzata por fiksi la defaŭtan PostgreSQL-pasfrazon; se vi samtempe bezonas ankaŭ inicii la S3-objektostor-akcesojn, rigardu [Iniciado kaj Kredencadministrado](./deploy/init.md).

## Dokumenta Navigado

- [Arkitektura Supervido](./arch/overview.md): tutaĵa etaga poziciado, plutenanta administrado kaj sam-procesa integriĝ-mekanismo de ĉiuj etagoj.
- [Objektostora Etage](./arch/storage.md): S3-protokola kongruo, forigokodado, etaga kompresado, varma etendo, konsensa itinero kaj rektaj rakordoj al nuan diskon.
- [Reldatumumbaza Etage](./arch/db.md): PostgreSQL-kongruo, objektorientita klava-valora inĝeno, duetaĵa kaŝmemoro, senstata komputado kaj distribuitaj transakcioj.
- [Funkcia Runtimo kaj Etendaj Servoj](./arch/runtime.md): enmetita `workerd`-funkcia runtimo, distribuitaj planitaj taskoj, poŝto, atestiloj kaj domajna rezolvo.
- [Dumeza Medio](./deploy/dev.md): Docker-ununoda rapida ekfaro, valida daŭrigo, plurorganiza administrado kaj Compose-aranĝo.
- [Lindra Klustro](./deploy/cluster.md): Linux-binara instaldosiero kaj systemd-deployo, tri-noda alte disponebla kaj stok-komputa separateca klustro.
- [Iniciado kaj Kredencadministrado](./deploy/init.md): unumasha pasfrazo, plena inĝena iniciado (PostgreSQL kaj S3 ŝlosiloj) kaj restarigo de kradministranto.
- [Kontrolplana Taskodivido kaj Pastroj](./deploy/control.md): datumumbaza kaj HTTP-interfa taskodivido kiel ankaŭ unuigita pastro-modelo.
- [PostgreSQL-Provizado kaj Permesoj](./pg/provision.md): plurorganiza plurdatumumbaza administrado, rola permesigo kaj enkonstruitaj etendoj.
- [Objektostora Provizado kaj Deployo](./storage/provision.md): stokpulo, akcesaj ŝlosiloj, klientala aliro kaj retempa etendo.
- [Funkcia Runtima Provizado kaj Deployo](./fn/provision.md): publikigo de funkcioj, alvoko de kaŝantuloj kaj enprocesa ligo.
- [Agorddosiera Referenco](./deploy/config.md): `node.nt` kaj ĉiuj elekteblaj rola `.nt`-dosieroj, kune kun tuta priskribo de medivariabloj.
- [Domajna Rezolvo](./dns/provision.md): aŭtoritataj zonoj kaj registraroj, dinamike sintezitaj poŝtaj registraroj.
- [Atestila Aŭtomatigo](./cert/provision.md): ACME-aŭtomata emisiado kaj renovigo, varmŝarĝo kaj multronduma puŝo.
- [Poŝta Servo](./mail/provision.md): poŝta domajna provizado, DKIM, itinera transigo kaj sendanta konto.

## Konstrui de la fontkodo

Se vi bezonas redukti la binaran volumon laŭ rolo aŭ partopreni en kerna disvolvo, vi povas rekte kloni la malferman fontodeponejon `anydb` por konstrui (antaŭe instalu la Rust-ilaron kaj [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Preni la fiksan version de la memstara workerd (necesa por rezolvi la interdependecojn de la aplika laborspaco)
./sync.js

# Konstrukti la servan flankon (anydbd) kaj la komandlinian ilon (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

La defaŭlta konstruo jam enhavas la kapablojn de PostgreSQL, S3, objektostoko, distribuita klava-valora etoso, konsenso, planitaj taskoj, domajna rezolvo kaj poŝto; ne necesas instali Bazel. Se vi volas ankaŭ enmeti la sen-servan funkcian runtimon (`workerd`), post instalo de Bazel simple aktivigu la `worker_workerd`-traion.

Ekzemplo de sendepa kombina konstruado laŭ roloj:

```sh
# Konstrui nur la stokadan bazon (objektoj, ĉejvaloroj, konsento kaj premado)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Konstrui nur PostgreSQL kaj la S3-pordegon
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Se vi volas partopreni en disvolvo kaj ruli la provpakon, eksploru `./init.sh` por instali la komunajn devajn skriptojn, tiam rulu `./test.sh`; antaŭ konstruado vi ankaŭ povas uzi `./sync.js --dry-run` por antaŭkontroli la laborspacajn dosierujojn. Pri pluaj laborspacaj validoj, modulaj provoj kaj senreta konstruado, vidu [Unudeponeja Konstruo kaj Provoj](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Rilataj repozitorioj kaj plia legado

- [Oficialaj bildoj ĉe Docker Hub](https://hub.docker.com/r/anydb/anydb): antaŭkonstruitaj bildoj por ambaŭ arkitekturoj, Linux AMD64 kaj ARM64.
- [Kontejna orkestrado kaj unuklaka disvolva medio](https://github.com/anydb-run/docker): orkestrado por unu-maŝina kaj du-datumbaza disvolvo, kompara medio kun nativa PostgreSQL kaj reta konsolo.
- [Kompatibla testaro](https://atomgit.com/anydb/compat): ekde-finĝara kompatibla kontrolo por realaj drajviloj kaj malfermfontaj aplikoj.
- [Laborspaco por rendimentaj taksoj](https://atomgit.com/anydb/bench): benchmarkaj testoj per YCSB, TPC-H kaj miksitaj ŝarĝoj de objekta stokejo.
