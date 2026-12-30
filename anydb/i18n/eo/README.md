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

  Fronte al senlimigitaj mikro-bazoj, kiuj povas esti kreitaj en ajna momento kaj resti longtempe dormantaj, la aparataro estas severe limigita kaj povas nur senpove rigardi.

- Alta komplekseco de funkciado:

  Kun la malkreskantaj kostoj de disvolvo, «krei retservilon per unu frazo» iĝas normala.

  Krei mediojn por agentoj kaj agordi ŝlosiloj fariĝas novaj operaciaj kostoj.

  Datumbazoj, objekta konservado, domajnoj, atestiloj, retpoŝto kaj horloĝigitaj taskoj, kaj tiel plu.

  Multaj servoj agas sendependaj, kaj la manuteno estas altkosta.

- Limitebleco de skalebleco:

  Solvo reprezentata de [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) baziĝas sur SQLite kaj objekta konservado; kvankam ĝi komencas lege, la kapacita limo de unu datumbazo estas nur 10 GB, kaj la skribado ankaŭ estas limigita per unuopa punkta sekvenco.

  Kiam ajn la trafiko de iu laŭvole kreita apliko eksplodas kaj la datumoj rapide kreskas, ĝi baldaŭ renkontos la arkitekturajn plafonojn de kapacito kaj trafluoj.

Nova epoko bezonas novan arkitekturon.

AnyDB estis kreita ĝuste por tio: konstruita ekde nulo per Rust, ĝi estas tuta-staka fundamento speciale desegnita por la epoko de artefarita inteligenteco, kiu subtenas senlimigitajn datumbazojn.

AnyDB = objekta konservado + datumbazo + ekzecaĵo por sen-servilaj funkcioj + horloĝigitaj taskoj + retpoŝta servilo + aŭtomatizado de atestila peto + domajna solvo + …

## Arkitekturaj avantaĝoj

### Subteno por senlimigitaj datumbazoj kaj senlimigitaj tabeloj

En tradiciaj datumbazoj, ĉiu nova datumbazo aŭ tabelo postulas novan direktorion kaj plurajn fizikajn dosierojn en la dosiersistemo, kune kun kopioj de sistemaj direktorioj; tio okupas plurajn MB da diskejo, rimarkindan memoron kaj multajn dosierajn pruntojn, kaj kiam la nombro atingas dekojn da miloj, la nodoj kolapsas.

En AnyDB, ĉiu organizaĵo, datumbazo kaj tabelo estas nur malpezaj numeritaj prefiksoj en unuigita ŝlosilspaco; neniu fizika dosiero estas kreata, kaj nek aparta procezo nek fiksa memoraro estas asignata.

Krei novan malplenan organizaĵon aŭ datumbazon aldonas nur ĉirkaŭ 1 KB da metadatoj al la diskejo; krei novan malplenan tabelon aldonas nur kelkcent bajtojn da metadatoj.

Datumoj kaj metadatoj estas ŝarĝataj laŭbezone kaj aŭtomate forigitaj kiam ne uzataj: eĉ se en la klastero kuŝas milionoj da datumbazoj kaj tabeloj, kreitaj de inteligentaj agentoj kaj longtempe dormantaj, la memorokosto sen petoj estas preskaŭ nula, dum kun petoj ili reagas tuj.

### Unu fundo kovras la tutan stackon, reduktante funkciadkostojn

Unu sola bildo portas ĉiujn kapablojn bezonatajn de la tuta malantaŭa flanko de retejo, kaj ili povas esti aktivigitaj laŭbezone:

- Distribuita rilata datumbazo (kongrua kun PostgreSQL, kun enkonstruitaj vektoraj kaj plen-tekstaj serĉkapabloj)
- Valkey por ŝlosil-valora legado kaj skribado, Lua-skriptoj kaj nur-legaj kopioj (aktivigeblaj laŭbezone)
- S3-kongrua objekta konservado
- Senservera funkci-rundiga medio
- Distribuitaj tempigitaj taskoj
- Retpoŝta servilo
- Aŭtomata petado de atestiloj
- Aŭtoritata domajna nomresolvo

Ne plu necesas ripetite konfiguri ŝlosilojn inter dek eksteraj kludservoj; ĉirkaŭ unu organizo eblas unuigi aŭtorizon, limojn kaj unu-klakan revokon.

Integri la senserveran funkci-rundigan medion, la datumbazan motoron kaj la objektan konservadon en la saman procezon ankaŭ forigas rekte la koston de komunikado inter servoj kaj alportas rimarkindan plibonigon de rendimento:

- Forigi la koston de pluraj retaj saltetoj kaj pordegoj:

  En tradiciaj nubaj arkitekturoj, funkcio kiu serĉas datumbazon devas trapasi la reton, TLS-manoskatadon kaj konektan poŝan antaŭenigilon (kutime 1 ĝis 5 milisekundoj en la sama datumcentro, sed ofte 10 ĝis 30 milisekundoj inter regionoj aŭ per HTTP-pordegilo); kiam funkcio aŭ datumbazo legas aŭ skribas en nuban objektkovradon, ĝi devas ankaŭ uzi HTTPS, signatur-bazitan aŭtentigon kaj pordegan antaŭenigon (10 ĝis 50 milisekundoj por unu operacio, kun longaj vostoj ofte atingantaj 50 ĝis 150 milisekundojn).

  Se unu komerca peto enhavas nur kelkajn datumbazajn serĉojn kaj unu aŭ du legojn aŭ skribojn de dosieroj, la retaj vetiroj inter servoj mem povas konsumi de dekoj ĝis pli ol cent milisekundojn.

- Rekta konekto ene de procezo signife akcelas la tutan vojon:

  AnyDB integras la enkonstruitan funkcian rundigan medion `workerd`, la datumbazan motoron kaj la objektan konservadon en la saman procezon, kaj ili kune uzas la saman event-ciklon `hio`; kiam funkcio aliras la datumbazon, objektkovradon aŭ event-lanĉilon sur la sama nodo, ĝi rekte uzas internprocezan kanalon — nula HTTP, nulo pliaj ĉifraj manoskatadoj, nula ekstera pordega antaŭenigo.

  Unuopa datumbaza serĉo aŭ objekta legado-scribo sur la sama nodo falas al 0,1 ĝis 0,5 milisekundoj; eĉ interklastera komunikado per interna reta rekta konekto per QUIC daŭras nur 0,5 ĝis 2 milisekundojn.

  Kompare kun tradiciaj arkitekturoj el pluraj kunmetitaj servoj, la komunikada prokrasto por unuopa konservado aŭ datumbaza serĉo povas malpliiĝi de 10 ĝis 50 fojoj; por tipaj interfacoj kaj taskoj de inteligentaj agentoj, kiuj en unu peto sinsekve serĉas datumbazon, legas aŭ skribas dosierojn kaj lanĉas revenvokojn, la fino-fina respondrapideco kutime pliiĝas de 5 ĝis 20 fojoj, kaj la longaj vostoj de prokrasto ĉe alta samtempeco ankaŭ multe malpliiĝas.

### Granda redukto de stokadkostoj

- Objekta konservado: forĉifraj kodoj plus tavoligita travidebla kunpremado

  Kompare kun la tradicia tri-kopia sistemo, kiu okupas 3-oblan diskejan spacon, forĉifraj kodoj bezonas nur 1,5-oblan (en malgrandaj klasteroj `2+1`, `4+2`) aŭ eĉ 1,25-oblan (en grandaj klasteroj `8+2`, `16+4`); nur per la maniero de redundeco ili do ŝparas 50% ĝis pli ol 58% da spaco.

  Aldone, la tavoligita travidebla kunpremado per `mzstd` kaj LZ4, ambaŭ tute realigitaj per Rust, kutime ŝparas pliajn 50% ĝis 75% por logoj, JSON-datumoj kaj tekstaj objektoj; jam kunpremitaj aŭd- kaj videodokumentoj kaj bildoj estas aŭtomate preterlasataj, por ne malŝpari komputan potencon.

- Rilata datumbazo: granda kostoredukto kompare kun tradicia tri-kopia PostgreSQL

  Tradicia alta-disponebla PostgreSQL kutime estas deplojita kiel unu ĉefa nodo kaj du sekvaj nodoj (tri kopioj), kaj tabelaj datumoj, indeksoj kaj logoj ĉiuj devas esti konservataj en tri kopioj.

  Samtempe, PostgreSQL defaŭlte kunpremas nur grandajn valorojn super 2 KB per unuvalora kunpremado (TOAST, uzante `pglz` aŭ `lz4`); en ordinaraj komercaj tabeloj granda kvantumo da malgrandaj vicoj, mallongaj tekstoj kaj indekspagejaj blokoj restas esence nekunpremitaj.

  AnyDB tavolige kunpremas tabelojn kaj indeksojn laŭ datumblokoj (varma tavolo uzas LZ4; varmega kaj malvarma tavoloj uzas la pli altan kunpremrapordon `mzstd` kaj subtenas komunan vortaron), poste konservas ilin sur diskejo laŭ forĉifraj kodoj (1,5- aŭ 1,25-obla spaco), kaj ankaŭ la fona kunfandado bezonas nur unu paŝon.

  Pro la kombinitaj avantaĝoj de kunpremado kaj forĉifraj kodoj: eĉ se la komercaj datumoj konsistas ĉefe el longa teksto (kiam PostgreSQL jam aktivigis TOAST-kunpremado), la totala diskeja okupo kutime estas nur unu triono ĝis unu kvina parto de tiu de la tradicia tri-kopia sistemo; se la datumoj konsistas ĉefe el ordinaraj malgrandaj vicoj kaj multaj indeksoj, la diskeja okupo povas eĉ falis ĝis unu kvina aŭ unu deka parto.

### Rompi la limon de unu datumbazo, glata horizontala vastigo

- Tre malpeza ekstarto, sen datumbaza transloko ĉe trafikoesplodo:

  La suba tavolo de AnyDB nature baziĝas sur distribuita fragmentita konservado.

  Mikrodatabumbazo kreita laŭvole aŭtomate etendiĝas tra ĉiopiecoj kaj nodoj kiam trafiko eksplodas, sen neceso de serva ĉesigo, splito aŭ inter-ilo migrado.

- Senstata komputa tavolo:

  Ĉiuj daŭraj datumoj estas konservataj en la objekta konservada tavolo; komputaj nodoj loke tenas nur rapidigan bufradon, kiun oni povas forĵeti en ajna momento.

  Komputaj nodoj povas je ajna momento esti aldonataj aŭ forigitaj laŭ la trafiko; eĉ ĉe subita malfunkcio ne neceszas savi la lokan diskon — post la eksvalidiĝo de la lezo (defaŭlte 15 sekundoj, agordebla laŭ bezono), aliaj nodoj aŭtomate transprenas ĝin, kaj nula la perdo de jam konfirmitaj transakcioj.

- Subteno por varma plivastigo:

  Konservaj nodoj kaj konservaj basenoj subtenas enretan plivastigon sen interrompo de la servo, tra tuta la procezo; ne neceszas haltigi la sistemon por transmeti datumbazojn aŭ rekonstrui malnovajn datumojn.

  Ekzemple, en la komenca etapo oni konstruis `2+1`-stokadan puŝon per 3 maŝinoj; kiam la datumoj kreskis kaj oni aldonis novajn maŝinojn, oni povis rekte monti novan puŝon laŭ la pli sparema proporcio `8+2` kaj per altigo de la pezo de la nova puŝo igi novajn datumojn aŭtomate flui tien.

  Kiam necesas forigi malnovan maŝinon, oni faligu la pezon de la malnova puŝo al 0; la fona sistemo aŭtomate limos la trapaseblecon kaj translokos la malnovajn datumojn al la nova puŝo, donante prioritatecon al retaj legado kaj skribado. Post kiam la malnova puŝo estos malplenigita, oni povos sekure ĝin forlasi.

- Disigo de fona kunigo kaj reta petado:

  Diskointensivaj datum-kunfandiĝo kaj ruba rikoltado povas esti transigitaj al sendependa malmultekosta maŝino por asinkrona funkcii, ne konkure pri la komputa kapablo kaj diska bandaĝo de retaj demandoj, garantante stabilan latentecon eĉ ĉe alta samtempa aliro.

### Proprietara suba rultempo kaj konekta dormigo

- Proprietara asinkrona rultempo kaj reta biblioteko:

  La suba tavolo baziĝas sur la proprietara [hio](https://atomgit.com/anydb/hio), kiu plene kovras asinkronan ordigadon, dosieran I/O kaj la retajn stakojn TCP, UDP, TLS, HTTP kaj QUIC. Sub Linux ĝi defaŭlte aktivigas `io_uring` kaj aŭtomate kongruas kun `epoll`.

  Ĝi uzas arkitekturon de unu fadeno per kerno: laborfadenoj estas unu-al-unu ligitaj al CPU-kernoj, kaj ĉiu kerno havas ekskluzivan eventociklon kaj memorpuŝon, forigante interkernan seruran konkuron kaj kuntekstajn ŝanĝojn sur varmaj vojoj.

  En komparo sur 11 realaj maŝinoj de diversaj platformoj kaj 103 bazskuraj scenaroj, la averaĝa akcelo estas ×1.4 kompare kun ĉeffluaj asinkronaj Rust-rultempoj.

- Grandega nombro da neaktivaj konektoj preskaŭ ne okupas memoron:

  Sur Linux, praktika testado montris, ke 20 000 senaktivaj TCP-konektoj okupas nur 311,2 Ki

  Kiam la konekto trankviliĝas, la sistemo liberigas ĝiajn leg-skriv-buferejojn kaj ekzekan kontekston, lasante nur tre malgrandan markilon aŭskulti la havenon, kaj ne plu senutile konsumante memoron.

  Konektoj, kiuj longe restis neaktivaj, havas siajn sesiajn statojn plu centralizite pakotajn; la tiel liberigita fizika memoro estas regule ordenata kaj redonata al la operaciumo.

  Tuj kiam la kliento sendas novan peton, la sistemo en momento vekiĝas kaj restarigas la antaŭan staton, kaj la negoco tion ne rimarkas.

## Rapida provado

Per unu sola Docker-komando vi povas lanĉi ununodan ekzemplon kun daŭraj volumenoj (anstataŭigu la ŝablonan pasvorton per via propra):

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

Pli da informoj pri loka programado, sanokontroloj kaj Compose-aranĝado konsultu en [Loka programmedio](./deploy/dev.md); produktada binara instalado sur nuda maŝino kaj alt disponebla klastero konsultu en [Retklastero](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` estas nur por agordi la defaŭltan parolon de PostgreSQL; se vi samtempe bezonas inicialigi la alirŝlosilojn de la S3-objekta konservilo, bonvolu konsulti [Inicialigo kaj administrado de kredencialoj](./deploy/init.md).

## Dokumenta navigado

- [Arkitektura superrigardo](./arch/overview.md): poziciigo de la tuta stako laŭ tavoloj, plur-tenanta administrado kaj mekanismoj de integriĝo inter tavoloj en la sama procezo.
- [Tavolo de objekta konservilo](./arch/storage.md): kongrueco kun la S3-protokolo, forviŝkodo, tavolita kunpremado, varma plivastigo, konsensa rutadado kaj rekta skribo al nudaj diskoj.
- [Tavolo de rilataj datumbazoj](./arch/db.md): kongrueco kun PostgreSQL, ŝlosil-valora motoro por objektorientita konservado, du-nivela bufermemoro, senstata komputado kaj distribuataj transakcioj.
- [Funkcia rultempo kaj kromservoj](./arch/runtime.md): enkonstruita funkcirultempo `workerd`, distribuataj tempigataj taskoj, retmesaĝado, atestiloj kaj domajna nomresolvo.
- [Disvolvmedio](./deploy/dev.md): rapida ununoda startigo per Docker, kontrolo de daŭreco, plur-organiza administrado kaj orkestrado per Compose.
- [Reta klastero](./deploy/cluster.md): binaraj instalpaketoj por Linux kaj deplojo per systemd, tri-noda althaveco kaj klastero kun apartigitaj komputado kaj konservado.
- [Inicialigo kaj administrado de kredencialoj](./deploy/init.md): ununoda parolo, inicialigo de ĉiuj motoroj (PostgreSQL kaj S3-ŝlosiloj) kaj restarigo de la ĉefadministranto.
- [Divido de roloj kaj jetonoj en la kontroltavolo](./deploy/control.md): divido de laboroj inter la datumbazo kaj HTTP-interfacoj, permesado laŭ nativaj roloj kaj unuigita jetona modelo.
- [Aktivigo kaj permesoj por PostgreSQL](./pg/provision.md): plur-organiza kaj plur-databaza administrado, rola permesado kaj enkonstruitaj kromprogramoj.
- [Aktivigo kaj permesado por Valkey](./valkey/provision.md), inkluzive de [Konekto kaj legado-skribo](./valkey/usage.md), [Plenumado de Lua-skriptoj](./valkey/lua.md), [Nurlegaj kopioj](./valkey/replica.md) kaj [Kontrolo de uzokvanto](./valkey/metering.md).
- [Aktivigo kaj deplojo de objekta konservilo](./storage/provision.md): konservaj poŝeloj, alirŝlosiloj, klientaj konektoj kaj reta pliv
- [Aktivigo kaj deplojo de funkcirundiro](./fn/provision.md)：eldonado de funkcioj, alvokado de stimuloj kaj interna ligado.
- [Referenco pri agorddosieroj](./deploy/config.md)：plena priskribo de `node.nt`, diversaj opcionaj rolaj `.nt`-dosieroj kaj mediovariabloj.
- [Domajna nomrezolvo](./dns/provision.md)：aŭtoritataj zonoj kaj enskriboj, dinamike sintezataj poŝtaj enskriboj.
- [Aŭtomatigo de atestiloj](./cert/provision.md)：aŭtomata eldonado kaj renovigo de ACME, varmlaŝado kaj pluraplikata puŝado.
- [Poŝta servo](./mail/provision.md)：aktivigo de poŝta domajno, DKIM, reĝisorado kaj antaŭenigo, kaj sendkontoj.

## Konstrui de la fontkodo

Se necesas redukti la binaran volumon laŭ rolo aŭ partopreni en kernprogramado, oni povas rekte kloni la malfermfontan repozitorion `anydb` por konstrui (antaŭe instalu la Rust-ilaron kaj [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Elprenu fiksitan version de sendependa workerd (necesa por rezolvi dependecojn de la aplika laborspaco)
./sync.js

# Konstruu la servilan flankon (anydbd) kaj la komandlinian ilon (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

La defaŭlta konstruo jam enhavas kapablojn pri PostgreSQL, S3, objekta stokado, distribuŝlosvalora, konsento, tempigaj taskoj, domajna nomrezolvo kaj poŝto; Bazel ne bezonas esti instalita. Se bezonas ankaŭ enkonstrui la senserveran funkcirundiron (`workerd`), instalu Bazel kaj aktivigu la trajton `worker_workerd`.

Ekzemplo de sendepa kombina konstruado laŭ roloj:

```sh
# Konstrui nur la stokadan bazon (objektoj, ĉejvaloroj, konsento kaj premado)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Konstrui nur PostgreSQL kaj la S3-pordegon
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Se vi volas partopreni en programado kaj ruli la testaron, plenumu `./init.sh` por instali la kundivitajn evoluigajn skriptojn, kaj poste rulu `./test.sh`; antaŭ konstruado vi ankaŭ povas uzi `./sync.js --dry-run` por antaŭkontroli la laborspacajn dosierojn. Por pliaj informoj pri laborspaca kontrolado, modulaj testoj kaj senretaj konstruoj, vidu [Konstruado kaj testado en unu repozitorio](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Rilataj repozitorioj kaj plia legado

- [Oficialaj bildoj ĉe Docker Hub](https://hub.docker.com/r/anydb/anydb): antaŭkonstruitaj bildoj por ambaŭ arkitekturoj, Linux AMD64 kaj ARM64.
- [Kontejna orkestrado kaj unuklaka disvolva medio](https://github.com/anydb-run/docker): orkestrado por unu-maŝina kaj du-datumbaza disvolvo, kompara medio kun nativa PostgreSQL kaj reta konsolo.
- [Kompatibla testaro](https://atomgit.com/anydb/compat): ekde-finĝara kompatibla kontrolo por realaj drajviloj kaj malfermfontaj aplikoj.
- [Laborspaco por rendimentaj taksoj](https://atomgit.com/anydb/bench): benchmarkaj testoj per YCSB, TPC-H kaj miksitaj ŝarĝoj de objekta stokejo.
