<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Cliceáil chun bunachar sonraí scaipthe AnyDB a thriail" />
    </picture>
  </a>
</p>

# AnyDB

Sa haoi intleachta fuinnimh, tá príomhúsáideoirí bunachar sonraí ag athrú ó dhaoine go gine.

Comhrá amháin, tasc amháin, aipe a ghníontachtú — bunachar sonraí á chruthú ar aon nóis, ag fás gan stad.

Tá an mhúnla éigeantach bunachar sonraí seo ag bualadh díreach ar struchtúr chunbhalach bunachar sonraí:

- Na míribunchair mhairgheacha nach féidir leo a lábhú:

  Le bunachar sonraí chunbhalacha, déantar dáil próisis, cuimhne roinnte agus taca ceangail ar bhonn sampla. Cailleann siad méid mór cuimhne fiú nuair atá siad in oibríocht fhálach.

  I gcomparáid le mírc-bhaseáin deáta neamhréanta — is féidir iad a chruthú ag am ar bith agus bíonn siad ina marú don fhada — bíonn an chrua-earraí ar an gcóim, agus is é an t-aon mian atá ann ná breathnú ar an méid mór sin gan aon bhealach aige.

- Castacht oibríochta ard:

  De réir a chéile, tá costas an fhorbairta ag tithe, agus "sleach amháin a chunnaíonn suíomh gréasáin" ag éirí normálta.

  Timpeallacht a shocrú do ghine, eochracha a chumhachtaigh, ag éirí ina chostas oibríochta nua.

  Bunachar sonraí, stóráil oibiachtach, ainmneacha fearainn, teastais, ríomhphost agus tascanna amaithe, agus mar sin de.

  Oibríonn gach seirbhís féinamhlaid, costas aoinbhraiste ard.

- Inscalacht teoranta:

  Tá réitigh mar [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) suite ar SQLite agus stóráil oibiachtach, éasca i mbun aithris, ach ní thagann comhordú bunachair aonair thar 10 GB, agus tá scríobhann teoranta go srlach aonphointe.

  Nuair a chuaigh sruth an aipe a cruthaíodh ar an gcéad chéad áit a mhéadú agus sonraí a fás, bheidh sé ag bualadh le neamhlae an ghnéasáin agus an tríthreolais go luath.

Tá struchtúr nua ag teastáil ón naoi aghaidh nua seo.

Rugadh AnyDB as an gcomhthéacs seo — tógta ón nua ar bhonn Rust, cruthaithe go sonrach don eora aigéintí dhaingreáin a intleachta chun bonn iomlán iomlán do bhunaithe neamhréanta a chur ar fáil.

AnyDB = stóráil oibiachtach + bunachar sonraí + rith-am feidhme gan sheirbhéireach + tascanna amaithe + freastalaí ríomhphosta + iarratas uathoibríoch ar theastas + réiteag ainm fearainn + …

## Buntáistí ailtireachta

### Tacaíocht le bunaithe deáta neamhréanta agus le táblaí neamhréanta

I mbaseáin deáta traidisiúnta, nuair a chruthaítear bun nó tábla amháin, caithtear córas comhad nua agus ilchomhad fisiciúil a chruthú ar an gcóras comhad, cóipeáil a dhéanamh ar chórais chomhionanna, agus ceann mhaith de MB den ghearrán, muine agus comhaid-lúb a úsáid; má théonn tú thar déag míle acu, titfeidh an nód.

I nAnyDB, is réamhír shimplí, éasca é gach eagraíocht, bun deáta agus tábla i spás eochraí aontaithe — ní dhéantar comhad fisiciúil a chruthú, ná próiseas neamhspleách ná bonn muine sheasta a dháileáil.

Nuair a chruthaítear eagraíocht nó bun deáta folamh, níl ach timpeall 1 KB meiteashonra a chuirtear leis ar an ngearrán; nuair a chruthaítear tábla folamh, níl ach cúig chéad bhiadán meiteashonra a chuirtear leis.

Lódáiltear sonraí agus meiteashonra ar dhéanamh, agus scaoiltear iad go huathoigh nuair atá siad saor: fiú má tá mílíonta bunaithe deáta agus táblaí a chruthaíodh ag aigéintí agus atá ina marú don fhada sa chlúistan, is beagnach nialas é an costas muine nuair nach bhfuil aon iarratas ann, agus freagrófar láithreach nuair a bhfuil iarratas ann.

### Aon bhonn amháin a chlúdaíonn an stack iomlán, ag laghdú costais oibríochta

Seachra aonair a iompráil na hábaltachtaí iomlána atá uaithe chun teirreim shuíomh gréasáin a bhaint — féadfar iad a chumasú ar dhéanamh:

- Bun deáta gaolmhach caipilte (comhoibríoch le PostgreSQL, cuimsithe ag veicteoirí agus amlíonchuardach)
- Léamh agus scríobh eochair-luach Valkey, scripteanna Lua agus leagain léamh-amháin (gníomhachtaithe de réir mar is gá)
- Stóráil eintitigh a oireann do S3
- Rithse mar ghnáthaí gan seirbhís
- Dashairtí ama caipilte
- Freastalaí ríochta
- Iarratas uathoigh ar chruithe
- Réiteach ainmheoirléaráid uathúil

Ní gá ailtireachtaí a chumrú arís agus arís eatarthu idir dosaen seirbhís scamaill sheachtracha; is féidir údarú, teorainneacha agus athghabháil aon-bhrioscáin a bhainistiú go comhchuibheasach timpeall ar eagraíocht amháin.

Tríd an rithse gnáthaí gan seirbhís, an t-inneall bun deáta agus an stóráil eintitigh a chomhcheangal sa phróiseas céanna, féadfar costas cumarsáide idir sheirbhísí a dhíothú go díreach, rud a thugann méadú suntasach ar an gcoibhéis:

- Costas na n-uaire beo ar an ngréasán agus costas an gheáit a sheachaint:

  Sa ghláir cloin traidisiúnta, nuair a dhéanann gnáth cuardach ar bhun deáta, caithfidh sé dul trasna an ghréasáin, lámhdháil TLS agus aghaidh ar phóca ceangail (timpeall 1 go 5 millisieúid sa chomhchumarsamh chéanna, 10 go 30 millisieúid idir réigiúin nó trí gheáit HTTP); má dhéanann gnáth nó bun deáta léamh nó scríobh ar stóráil eintitigh cloin, caithfidh sé HTTPS, deimhniú líníocht agus aghaidh ar gheáit (10 go 50 millisieúid ar uaire beo, go 50 go 150 millisieúid ar an gcinn fada).

  Má tá cúpla cuardach ar bhun deáta agus ceann a dhá oibríocht chomhaid ina n-áiltear i n-iarratas gnó amháin, úsáidfidh an turas idir sheirbhísí ar an ngréasán féin ó chuid de chead go dtí cuid mhór de chead millisieúid.

- Ceangal díreach laistigh den phróiseas, luasú suntasach ón deire go deire:

  Chuimsíonn AnyDB an rithse gnáthaí inmholta `workerd`, an t-inneall bun deáta agus an stóráil eintitigh sa phróiseas céanna agus roinneann siad an luathas imeachta `hio` céanna; nuair a oibríonn gnáth ar bhun deáta, stóráil eintitigh agus brúchórais imeachta an nóid áirithe, dulann siad trasna an phróisis go díreach — nialas HTTP, nialas lámhdháil chriptiúcháin bhreise, nialas aghaidh ar gheáit sheachtrach.

  Laistigh den nód áirithe, titeann cuardach amháin ar bhun deáta agus léamh/scríobh eintitigh go leibhéal 0.1 go 0.5 millisieúid (fiú idir nódanna sa chlúistan trasna an ghréasáin inmhuighil QUIC, níl ann ach 0.5 go 2 millisieúid).

  I gcomparáid le cláir aighníomhaithe measta traidisiúnta, féadfar módar an chostais chumarsáide stórála agus cuardaigh bun deáta a laghdú 10 go 50 huaire; i n-ábhar ginearálta interfeise agus tasc aigéintí a dhéanann sraithe chuardach bun deáta, léamh/scríobh comhaid agus brúchórais iarratais amháin, is féidir luas freagra ón deire go deire a mhéadú 5 go 20 huaire de ghnáth, agus leathnaíonn an módar fada faoi iolrú ard é.

### Laghdú mór ar chostais stórála

- Stóráil eintitigh: códú ceartúcháin le comhbhrú tráipeach tanaí

  I gcomparáid le trí chopa traidisiúnta a theastaíonn 3 huaire den spás ghearráin uaidh, ní mór do chód ceartúcháin ach 1.5 huaire (clúistín beag: `2+1`, `4+2`) nó fiú 1.25 huaire (clúistín mór: `8+2`, `16+4`); le bealach na réidhreacha amháin, sábháiltear 50% go 58% nó níos mó spás.

  Cuirtear comhbhrú tráipeach tanaí `mzstd` agus LZ4 (gníomhaíocht Rust amháin) ar mhéad, agus do chhlog, JSON agus eintitigh téacs sábháiltear 50% go 75% níos mó de ghnáth (seachnaíonn siad uathoigh físeáin, fuaime agus íomhanna atá comhbhréite cheana, gan cumas ríomhaireachta a chailleadh).

- Bun deáta gaolmhach: laghdú suntasach ar chostas i gcomparáid le PostgreSQL traidisiúnta le trí chopa

  I gPostgreSQL le h-ard-uasgháilteacht traidisiúnta, úsáideann siad de ghnáth suiteáil amháin phríomha le dhá leantóir (trí chopa), agus caithfear sonraí na dtáblach, innéacsanna agus cloga a shábháil sa trí chopa ar fad.

  Ag an am céanna, níl PostgreSQL ag comhbhrú go huathoigh ach na réimse mór atá thar 2 KB (TOAST, ag baint úsáide as `pglz` nó `lz4`); i dtáblaí gnó gnáth, níl mórán róin beaga, téacs gairid agus leathanach innéise comhbhréite ar fad.

  Déanann AnyDB chomhbhrú tráipeach iomlán ar bhloic sonraí na dtáblach agus innéacsanna (LZ4 don ghníomhgha, `mzstd` le cóimheas níos airde don ghníomhgha fuar/fuine le déictúnaráid rannaithe), ansin é a shábháil ar an ngearrán de réir chód ceartúcháin (1.5 huaire nó 1.25 huaire), agus níl ach cuach amháin ag teastáil sa chúlra.

  Tairbhe an chomhbras agus an chód ceartúcháin le chéile: fiú má bhí gnó bunaithe ar theacs mór (TOAST comhbhrú PostgreSQL cheana féin), is minic nach bhfuil ach an tríú cuid go aon chéid chuid den spás ghearráin i gcomparáid le trí chopa traidisiúnta; má tá gnó bunaithe ar róin beaga gnáthta agus go leor innéacsanna, is féidir leis an spás a bheith chomh híseal sin leis an gcúigiú cuid nó an deichiú cuid.

### Teorainn bunachair aonair a shárú agus leathnú go réidh go cothrománach

- Tús thar a bheith éadrom, gan aistriú bunachair nuair a mhéadaíonn an tráchta:

  Sa bhunstruchtúr, is bunaithe ar stóráil scoipithe caipilte é AnyDB go nádúrtha.

  Nuair a mhéadaíonn an tráchta go tobann, leathnaíonn micreabhunachair a chruthaítear go héasca go huathoibríoch thar scarradh agus thar nód, gan gá le stopadh chun iad a roinnt ná le haistriú idir rithchláir.

- Hais ríomhaireachta stáitneamha:

  Tá gach sonraí buan sa chise stórála eintitigh, agus níl sa nód ríomhaireachta áitiúil ach tuaslagadh luasach is féidir a dhiscard ag am ar bith.

  Féadfaidh nód ríomhaireachta a bheith méadaithe nó laghdaithe de réir an truaigh ag am ar bith; fiú má thiteann siad go hidíreach, níl gá le ghearrán áitiúil a shalbháil — nuair a shrooicheann an cheada (15 soicind de réir réamhshocraithe, in-athrú de réir gá), glacfaidh nód eile go huathoigh, gan aon chailllean iarratais a cuireadh i gcrích.

- Tacaíonn le leathnú te:

  Tacaíonn nódanna stórála agus poill stórála le leathnú ar líne gan seirbhís a stopadh ar fud an phróisis, gan gá le haillteamh nó bunadh seanchúla a athbhunú.

  Mar shampla, má dh'fhoghlaigh tú poll stórála `2+1` le 3 mheaisín ag an tús, agus nuair a mheadaíonn na sonraí, is féidir leat meaisín nua a sholáthar agus poll nua a chroite de réir an chomhrais `8+2` a shábhálann níos mó spás; nuair a ardaítear meáchan an pholraigh nua, scaoileann sonraí nua go huathoigh chuig an bpoll nua.

  Nuair a theastaíonn an seanchóras a bhaint as líne, cuir meáchan an pholraigh sheana i 0; bogfaidh an chúlra go huathoigh an sean-sonraí go dtí an poll nua ag ráta srianta, ag ligean do léamh agus do scríobh ar líne dul in aice, agus nuair a bheidh an poll sean folamh, féadfaidh sé a bheith as an gcumhacht go sábháilte.

- Scaradh idir comhcheangal cúlaigh agus cuardach ar líne:

  Is féidir comhcheangal sonraí agus glanadh gáire ar dhéine mhéid a bhaint as ghearrán a chur ar mheaisín neamhspleách ar costas íseal go himeartha, gan cumas ríomhaireachta nó bandaleithead ghearráin na gcuardach ar líne a ghlacadh, agus ráta seasmhach a choinneáil faoi iolrú ard.

### Rithse bonn chomharthaíoch agus marú ceangal

- Rithse asioncaireach agus leabharlann ghréasáin chomharthaíoch:

  Ar an bhunstruchtúr, bunaithe ar [hio](https://atomgit.com/anydb/hio) chomharthaíoch, cuimsíonn sé iomlán: socrú asioncaireach, I/O comhaid, agus stac ghréasáin TCP, UDP, TLS, HTTP agus QUIC. Ar Linux, cuirtear `io_uring` chomh maith le comhoibriú `epoll` go huathoigh.

  Úsáidtear cláir aon ghearnán ar gach cró, ceangailte gealltán le gealltán le hainmneacha CPU, ag baint úsáide as luathas imeachta neamhspleách agus bonn muine neamhspleách ar gach cró, ag scriosú comhshíntigh gloine agus athruithe comhthéacs ar na bealaí te.

  I gcomparáid ar 11 fíor-mheaisín ilardánach agus 103 scéal bainimhéadrachta, bhí sé ×1.4 níos tapa ar an meán ná rithchláir asionadaigh Rust coitianta.

- Beagnach gan chuimhne a ghlacadh ag ceanglaí neamhghníomhacha ollmhóra:

  Ar Linux, i dtrealú 20,000 gha ceangal TCP saor, níl ach 311.2 KiB muine chloiche ann, a bhreathnaíonn ar 15 bhiadán in aghaidh gach ceangail.

  Nuair a shrooíonn ceangal staid shaor, scaoileann an córas a chuid tuaslagaidh léimh/scríobha agus comhthéacs ríomhaireachta, ag fágáil comhartha an-bheag ag glúineadh an phorta, gan tuilleadh muine a chailleadh go míchuí.

  I gcás ceangal ar feadh tréimhse fhada gan aon ghníomh, bailíonn agus comhcheanglaítear staid na seisiúin níos mó; glanann agus filleadh an muine fhísiciúil a saoraíodh go réidh ar an oiriúnacht chórais.

  Nuair a fhreagraíonn an gcliaint iarratas nua, cailleann an córas an luathas go léir agus athchuirtear an t-aonad, gan tionchar ar an ngno.

## Tástáil tapa

Le hordú amháin Docker, ardáil sampla nód amháin le huillin buan (athraigh an fhocal-folais le do phasfhocal fhéin):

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

Feic go leor eolais faoi fhorbairt áitiúil, seiceáil fíorais agus comhordanacht Compose i [Comhthéacs Forbairt](./deploy/dev.md); suiteáil dhé-ghnás ar bhealach díreach agus clúistín ard-uasgháilteach i [Clúistín Ar Líne](./deploy/cluster.md).

Úsáidtear `ANYDB_POSTGRESQL_PASSWORD` chun pasfhocal réamhshocraithe PostgreSQL a shocrú amháin; má theastaíonn uait eochracha rochtana stórála oibiachtaí S3 a thionscnamh ag an am céanna, féach [Tionscnamh agus Bainistiú Creidiúnais](./deploy/init.md).

## Náigheán na Doiciméadachta

- [Forbhreathnú ar an Ailtireacht](./arch/overview.md): suíomhú sraitheach an tseirbhís iomláin, rialú il-thénaínt agus meicníocht chomhtháthaithe na sraitheanna sa phróiseas céanna.
- [Sraith Stórála Oibiachtaí](./arch/storage.md): comhoiriúnacht le prótacal S3, códú scriosta, comhbhrú sraitheach, leathnú te, rúthú comhthoilte agus scríobh díreach ar dhioscaí gan chraiceann.
- [Sraith Bunachair Sonraí Caidrimh](./arch/db.md): comhoiriúnacht le PostgreSQL, inneall eochair-luach do stóráil oibiachtaí, taisceadh dhá leibhéal, ríomh gan staid agus idirghabhálacha dáilte.
- [Rithchomhthéacs Feidhmeanna agus Seirbhísí Leathnaithe](./arch/runtime.md): rithchomhthéacs feidhmeanna `workerd` ionsuite, tascanna ama dáilte, ríomhphost, teidil agus réiteach ainmneacha fearainn.
- [Comhshaol Forbartha](./deploy/dev.md): tosú tapa aon-nóid le Docker, fíorú maise, bainistiú il-eagraíochtaí agus eagrú Compose.
- [Grúpa ar Líne](./deploy/cluster.md): pacáiste suiteála binéireach Linux agus cur chun feidhme le systemd, grúpaí trí-nóid ard-inbhuaite agus grúpaí le stóráil agus ríomh scartha.
- [Tionscnamh agus Bainistiú Creidiúnais](./deploy/init.md): pasfhocal aon-nóid, tionscnamh na n-inneall ar fad (PostgreSQL agus eochracha S3) agus aisghabháil riarthóra bunaidh.
- [Rannán tráchta an aghaidh rialaithe agus teidil](./deploy/control.md): rannán tráchta idir bunachar sonraí agus comhéadan HTTP, údarú rólanna bunaidh agus samhail aontaithe teidil.
- [Cumasú PostgreSQL agus Ceadanna](./pg/provision.md): bainistiú il-eagraíochtaí agus ilbhunachar sonraí, údarú rólanna agus leathnuithe ionsuite.
- [Gníomhachtú agus údarú Valkey](./valkey/provision.md), lena n-áirítear [Nascadh agus léamh/scríobh](./valkey/usage.md), [Scripteanna Lua a chur chun feidhme](./valkey/lua.md), [Leagain léamh-amháin](./valkey/replica.md) agus [Fiosrú úsáide](./valkey/metering.md).
- [Cumasú agus Cur chun Feidhme Stórála Oibiachtaí](./storage/provision.md): sáinn stórála, eochracha rochtana, rochtain chliaint agus leathnú ar líne.
- [Cumasú agus Cur chun Feidhme Rithchomhthéacs Feidhmeanna](./fn/provision.md): foilsiú feidhmeanna, glaoch spreagthóraí agus nascadh inphróiseas.
- [Tagairt do Chomhaid Chumraíochta](./deploy/config.md): míniú iomlán ar `node.nt` agus ar chomhaid `.nt` do gach ról roghnach, chomh maith le hathróga timpeallachta.
- [Réiteach Ainmneacha Fearainn](./dns/provision.md): limistéir údarais agus taifeadtaí, agus taifeadtaí ríomhphoist dinimiciúla.
- [Uathoibriú Teidil](./cert/provision.md): eisiúint agus nuashonrú uathoibríoch ACME, luchtú te agus seoladh chuig il-llorga.
- [Seirbhís Ríomhphoist](./mail/provision.md): cumasú ainm fearainn ríomhphoist, DKIM, tarchur rúta agus cuntais seolta.

## Tógáil ón gcód foinse

Má theastaíonn uait méid na binéireachta a laghdú de réir ról nó páirt a ghlacadh i bhforbairt an chroíleagain, is féidir leat an stór fósa `anydb` a chlónáil go díreach chun é a thógáil (suiteáil slabhairt uirlisí Rust agus [Bun](https://bun.sh) roimh ré):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Tarraing leagan glasáilte de workerd neamhspleách (riachtanach chun spleáchais an spáis oibre an fheidhmchláir a réiteach)
./sync.js

# Tóg an freastalaí (anydbd) agus an uirlis líne ordaithe (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Cuimsíonn an tógáil réamhshocraithe PostgreSQL, S3, stórála oibiachtaí, eochair-luach dáilte, comhthoil, tascanna ama, réiteach ainmneacha fearainn agus cumais ríomhphoist; ní gá Bazel a shuiteáil. Más gá an rithchomhthéacs feidhmeanna gan fhreastalaí (`workerd`) a chur san áireamh freisin, suiteáil Bazel agus cuir an saintréith `worker_workerd` i bhfeidhm.

Samplaí tógála neamhspleácha de réir chomhcheangail ról:

```sh
# Tóg bunús stórála amháin (oibiachtaí, luach-eochair, comhthoil agus comhbhrú)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Tóg PostgreSQL agus geata S3 amháin
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Má theastaíonn uait páirt a ghlacadh sa fhorbairt agus an tacar tástálacha a rith, reanna `./init.sh` chun na scriptí forbartha comhroinnte a shuiteáil, agus ansin reanna `./test.sh`; roimh an tógáil, is féidir leat `./sync.js --dry-run` a úsáid freisin chun an spás oibre a sheiceáil roimh ré. Chun tuilleadh faisnéise a fháil faoi ailíocht an spáis oibre, tástáil de réir mhodúl agus tógáil as an líne, féach [Tógáil agus Tástáil i nStór Aonair](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Cónaidim ghaolmhara agus léitheoireacht bhreise

- [Íomhánna oifigiúla Docker Hub](https://hub.docker.com/r/anydb/anydb): íomhánna réamhthógtha do dhá ailtireacht — Linux AMD64 agus ARM64.
- [Eagrú coimeád agus timpeallacht forbartha aon-chliceáil](https://github.com/anydb-run/docker): eagrú forbartha aon-inneall agus dhá stór, timpeallacht chomparáide PostgreSQL dhúchasach agus comhéadan gréasáin.
- [Sraith tástála chomhoiriúnachta](https://atomgit.com/anydb/compat): fíordheimhniú comhoiriúnachta ceann-go-cheann do thiománaithe fíor agus feidhmchláir foinse oscailte.
- [Spás oibre meastóireachta feidhmíochta](https://atomgit.com/anydb/bench): tástálacha bunlíne YCSB, TPC-H agus ualach measctha stórála oibiachtaí.
