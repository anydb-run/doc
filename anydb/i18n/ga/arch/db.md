# Sraith bunachra sonraí gaolmhaireachta

Os cionn na sraithe stórála oibiachtaí, tógtaar bunachar sonraí gaolmhaireachta dáilte atá comhoiriúnach go dúchasach le PostgreSQL, agus éadromacht aon mheaisín le cumas leathnúcháin cothrománach araon á gcuardach.

## Comhoiriúnacht le PostgreSQL

- Comhoiriúnacht dúchasach phrótacal agus éiceachórais:

  Tá sé comhoiriúnach go díreach le prótacal sreinge PostgreSQL; is féidir nascadh gan choinbhás le `psql` agus tiománaithe atá ann cheana i ngnáthchainteanna éagsúla, gan aon chóid ghnó a athscríobh.

  Tacaíonn sé le trasdultanna iomlána, barrfheabhsú cuardaigh, athrú tábla ar líne agus cóipeáil loighciúil; ina theannta a bheith ina phríomhbhunachar neamhspleách, is féidir é a fho-scríobh chuig sruthanna cóipeála loighciúil PostgreSQL atá ann cheana le haghaidh cúltacaí, roinnt léitheoireachta amháin nó aistriú réidh.

- Leasáin ionsuite réidh le húsáid:

  Scríobh muid na leasáin choitianta PostgreSQL seo a leanas arís in Rust agus cuireamar iad ionsuite go díreach san inneall; ní gá leabharlanna dinimiciúla seachtracha a shuiteáil — ní gá ach `CREATE EXTENSION` a rith chun iad a chur i bhfeidhm:

  - [pgvector](https://github.com/pgvector/pgvector): Stóráil veicteoirí agus cuardach comhchosúlachta, le húsáid le haghaidh cuimhne gníomhairí agus cuardach semantach.
  - [pg_cron](https://github.com/citusdata/pg_cron): Tascanna sceidealaithe ionsuite sa bhunachar sonraí, a rithann SQL go tráthrialta de réir chomhréiteach caighdeánach Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Meaitseáil doiléir téacs agus cuardach comhchosúlachta bunaithe ar thriúir.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Feidhmeanna coitianta criptithe agus díchriptithe, lena n-áirítear haisí, criptiú agus achoimre phasfhocail.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Gineann UUIDanna uathúla uilemhara i bhformáidí caighdeánacha éagsúla.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Cineál teaghráin nach mbreathnaíonn ar mhéid litreacha, a úsáidtear go minic le haghaidh seoláidí ríomhphoist agus ainmneacha úsáideoirí.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Baineann comharthaí fuaimníochta de charachtair i dteangacha éagsúla chun cuardach aonfhoirmeach a éascú.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Ríomhann fad eagarthóireachta agus comhchosúlacht fuimh idir theaghráin.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Stóráiltear bailiúcháin éadroma de phéirí eochra-luach i gcolún aonair.

  Ina theannta sin, tacaíonn an t-inneall go dúchasach le cuardach téacs iomláin i Sínis agus i dteangacha iolracha, agus soláthraíonn sé sraith chomhoiriúnachta le sínte C dúchasacha, ionas gur féidir leasáin PostgreSQL seachtracha a luchtú de réir mar is gá.

## Inneall eochra-luach atá tógtha ar stóráil oibiachtaí

- Inneall dáilte atá dírithe ar stóráil oibiachtaí (féach [SlateDB](https://github.com/slatedb/slatedb)):

  Scríobhann bunachair sonraí traidisiúnta tábláin agus innéacsanna go díreach mar bhailiúchán comhad áitiúil, agus bíonn siad teoranta ag acmhainn aon mhaise amháin agus ag líon na n-íosfháin chomhaid.

  Agh, agus smaoineamh [SlateDB](https://github.com/slatedb/slatedb) á ghlacadh mar thagartha, tógann AnyDB inneall dáilte LSM go díreach os cionn na sraithe stórála oibiachtaí: scríobhtar sonraí isteach ar dtús chuig log preabhscriofa, agus tar éis iad a bhrú chuig diosca cruthaítear comhaid shonraí ordaithe neamhathraitheacha agus liostaí leagain, agus stóráiltear iad go léir sa sraith stórála oibiachtaí.

  I gcomparáid le bunachair sonraí dáilte traidisiúnta a bhfuil trí chóip acu (stóráiltear trí chóip den sonra agus déantar comhtháthú iomarcach ar gach ceann acu féin), tugann stóráil dhíreach ar an sraith oibiachtaí buntáistí deireandéanamh agus comhbhrú follasacha leo féin; laghdaítear an spás diosca a théann amach faoi leath ar a laghad, agus cuireann sé deireadh leis an gcaitheamh breise ar chumhacht scríofa agus ríomhaireachta a eascraíonn as comhtháthú iomarcach na gcóipeanna il-líneacha.

  Ní gá ach comhtháthú comhad sonraí sa chúlra agus glanadh bruscair a dhéanamh uair amháin; is féidir iad a roinnt chuig próiseas neamhspleách `anydb-compactd` a shuitear ar mheaisín saor, chun iad a chríochnú go neamhshioncronach gan CPU ná leathbhanda diosca na gcuardach beo a ghabháil.

- Comhtháthú stórála oibiachtaí agus inneall bunachair sonraí, chun costas glaochta iargúlta a bhaint:

  I réiteach coitianta an mhargaidh 'bunachar sonraí in aice le stóráil oibiachtaí scamaill', caithfear glao HTTPS chuig seirbhís sheachtrach S3 a dhéanamh gach uair a scríobhtar log chuig diosca nó a thugtar sonraí fuara ar ais; tar éis réiteach ainm fearainn, láimhseáil chriptithe, fíordheimhniú sinseacha agus aistriú tríd an ngéata, is minic a thógann glao aonair idir 10 agus 50 milleasoicind, agus is féidir leis an gcod fada dul suas go 50–150 milleasoicind nó níos mó; cruthaíonn scríbhneoireacht ardminicíochta billí suntasacha freisin as glaochta comhéadain.

  Cuireann AnyDB stóráil oibiachtaí agus inneall bunachair sonraí le chéile i gcóras amháin, ag seachain lánchlár gheata seachtrach S3 go hiomlán:

  Ar aon mhais amháin nó ar nód meascachta stórála-ríomhaireachta, glaoann inneall an bhunachair sonraí go díreach ar an sraith stórála oibiachtaí laistigh den phróiseas céanna; níl aon chostas seicheamhaithe líonra ann, agus úsáidtear léitheoireacht agus scríbhneoireacht áitiúil NVMe go díreach, le ham a fhilleadh aonair idir 0.1 agus 0.5 milleasoicind.

  I gclúster ilnód, fiú ag dul thar mheaisíní le léitheoireacht agus scríbhneoireacht, úsáideann na nóid nascadh díreach le comhchónaíocht fhada bhinéireach QUIC éadrom (tugtar seoladh gan chriptiú go huathoibríoch i bpríomhshreabhadh an líonra inmheánaigh le fíordheimhniú CRC32C, agus cuirtear criptiú agus fíordheimhniú TLS dhá-threo i bhfeidhm de réir mar is gá thar an gcóras poiblí); is minic a bhíonn an t-am a fhilleadh laistigh den líonra áitiúil thart ar 0.5 go 2 milleasoicind.

  De réir meastachán cuimsitheach, i gcomparáid le harchaiteacht a bhaineann le stóráil oibiachtaí scamaill sheachtrach, is féidir le AnyDB an moill ar na bealaí lárnacha dhá — comhchruithiú log trasdultacha ar dhiosca go comhghaolmhach agus aisghabháil chuardaigh fhuara — a laghdú idir 10 agus 50 huaire de ghnáth (ó na dosaenacha milleasoicindí go fo-mhilleasoicind nó 1–2 mhilleasoicind), agus na costais gach ghlao ag stóráil oibiachtaí seachtrach a bhaint go hiomlán.

  I dtástáil bhunaidh YCSB le 8 chroí, bhí moill mheánach cuardaigh phointe SQL ó thosch go deireadh thart ar 0.13 milleasoicind, agus moill mheánach faoi ualach measctha léitheoireachta-scríbhneoireachta thart ar 0.86 milleasoicind; bhí an freagra iomlán gar do leibhéal bunachair sonraí áitiúil.

## Taisceadh measctha dhá leibhéil agus léitheoireacht fhuar de réir mar is gá

- Taisceadh measctha dhá leibhéil le cuimhne agus diosca áitiúil (féach [foyer](https://github.com/foyer-rs/foyer)):

  Chun costas íseal agus acmhainn éigríochta stórála oibiachtaí a chomhcheangal leis an moill íseal atá ag bunachar sonraí áitiúil, chuir an t-inneall, agus [foyer](https://github.com/foyer-rs/foyer) á ghlacadh mar thagartha, taisceadh measctha dhá leibhéal gan ghlas gach croí i bhfeidhm.

  Úsáidtear taisceadh `S3-FIFO` sa chuimhne mar an chéad leibhéal, agus úsáidtear taisceadh ar diosca réigiúnach NVMe áitiúil mar an dara leibhéal; trí scagaire minicíochta, ní cheadaítear ach do bhloic shonraí teasa a rochtanaítear arís agus arís eile dul isteach sa diosca, chun cosc a chur ar scanadh mórthábla aonair an taisceadh te a fholmhú.

  Comhtháthaítear agus baintear as a chéile go huathoibríoch glaochta comhuaineacha chun sonraí a tharraingt ar ais ar an mbloc chéanna, rud a chuireann cosc ar theip ar an dtaisceadh a eascraíonn as teasa a fholmhú.

- Léitheoireacht fhuar mhionsonraithe de réir mar is gá:

  Nuair nach mbíonn cuardach fuar sa taisceadh, ní gá an comhad sonraí iomlán a íoslódáil.

  Agus cuardach pointe á dhéanamh, tarraingítear sonraí go cruinn de réir bhloc 16 KB de ghnáth (is féidir iad a choigeartú idir 4 KB agus 64 KB); nuair a léitear deireadh comhaid fhuara den chéad uair, tarraingítear an t-innéacs agus na scagairí le chéile i mbluig amháin de 64 KB.

  Agus scanadh raoin á dhéanamh, comhtháthaítear bloic chomharsanacha go huathoibríoch ina léitheoireacht leanúnach suas le 1 MB, rud a choinníonn cothromaíocht idir moill tosaithe fhuara agus toradh ordaithe.

## Ríomh gan staid agus cinntiú buanaithe

- Tá an sraith ríomhaireachta stádasach; is féidir leathnú nó laghdú ag am ar bith, gan aon mheáchan nuair a bhuaileann nóid faoi:

  Tá an geata SQL, atá i gceannas ar naisc agus ar rúin fhioscún, go hiomlán stádasach; ní stóráiltear aon dháta inbhuanach go háitiúil, agus is féidir nóid a chur leis nó a bhaint astu ag am ar bith de réir an tsreaimh.

  Ní bhí na nóid ríomhaireachta eochrach-isluach, a iompraíonn léamha agus scríobha sna gannáin, ag brath ar dhioscaí áitiúla chun sonraí údaraithe a choinneáil: is straitéise ghéarú iad buafraí scríobhaimh i gcuimhne agus cosáin dhá stairsce, a d'fhéadfadh a bheith caillte ag am ar bith; ní tháirgeann nóid gannáin ach trí chearta exclsúive le áras.

  Nóid ríomhaireachta ar bith a bhuaileann faoi go héiginnte, a mharaítear, nó a chuirtear as feidhm go díreach – ní gá aon réisiú lámha ná comhachair dhiosca áitiúil.

  Nuair a bhíonn áras an nóid sin caite (15 soicind go hionann, in athshocrú de réir riachtanais) nó nuair a bhíonn tarchur déanta go gineasta, glacann nóid eile sa chlúster leis na gannáin go huathoibríneach: ar dtús, méadaíonn siad go huathoibríneach an uimhir eipoc ar an sraith stórála oibiacht chun garraí a bhogadh, ag diúltaí go díreach do scríobhaimh moillithe a d'fhéadfadh an nóid sin a bheith fágtha ina gcóras, chun roinnt-eagna a chosc; ansin, léann siad an leathanach is déanaí ón stóráil oibiachta agus athchlúdaíonn siad logaí nach raibh scríofa fós, agus athnóscarfar an tseirbhís go tapa.

- Ráthú inbhuanachta (gan aon chaillteanas ar ghníomhtráiste gearraithe):

  Leanann gach gearradh gníomhtráiste san ástar ginearálta – an gannán amháin nó idir gannáin – an cosán comhghinearálta: cuitear logaí réamhscríobha na gníomhtráistí comhghinearálta iolra in aicmí, agus ní ceannófar an gearradh don ghnóthacháin go dtí go mbeidh na sonraí scríofa go hinbhuanach ar an sraith stórála oibiacht agus go mbeidh deimhniú faighte.

  I nclúster ilnóide, téann logaí tríd an gcóras iolrú ilmháchanach ar an leibhéal íseal; má faigheann an gnóthacháin `COMMIT` rathúil, fiú má dhéanann an nód ríomhaireachta titim sa mhíleach a leanas, ní chailltear an dáta gearraithe go deo (gan aon chaillteanas), agus athchuingiltear gníomhtráiste nach raibh gearrtha go huathoibríneach tar éis athchóiriú an ghearradh.

  Coinníonn an t-innill eochrach-isluach ar an leibhéal íseal cuibheas asinchronach aicmithe a shcríobh ar dhiosca, in úsáid de réir riachtanais ag cásanna a bhaineann le cosáin a nglacfaidh caillteanas an-ghar de dháta agus a bhfuil gnáthaimh a uasmhéid á lorg acu; agus leanann gníomhtráiste SQL chaighdeánach ráthú ginearálta go deas.

## Cur chun feidhme gníomhtráistí caighdeánacha

- Gan ama lárphointe, agus gáire leagananna ilchúig:

  Ní bhraitheann AnyDB ar fhreastalaí seirbhíse ama lárthreonna neamhspleácha, rud a sheachmaíonn an mhilleáin aonphointí láir agus na rith amach-araon breise trasna-nóid le stampaí ama a fháil.

  Gineann gach nód stampaí ama leaganacha monatónaicsaí go dtíocht trí Chlog Laifric Mhuilteach (HLC); stóradh iolarchúiseach de réir eochra in aice le stampa ama ar gach sonraí; léann iarratais léite an leagan radhairc chomhfhreagrach go díreach; ní bhlocálann léite ná scríbhneacha a chéile.

- Buafar scríbe áitiúil agus pointeanna sábháilte éadroma:

  Caitcítear na hathruithe a dhéantar le linn an trasdúil ar dtús sa sraith dhromchla áitiúil, gan an stóráil bhunúsach a chnoclú sula gceadaítear.

  Ní dhíoltann `SAVEPOINT` nisteachta agus cealaíocht páirteach ach na h-eochracha a athraigh an fho-thrasdúil féin; tá an costas comhréireach le méid athruithe an fho-thrasdúil; oiriúnach do loighic ghnóthacha casta agus do láimhseáil earráidí.

- Bealach tapa le nialas comhordaithe ar an scaipéad amháin:

  Níl gá ag an mór-mhórchuid trasdúilí aon-ábhair nó aon-scaipéid ceadaíocht dhá chéime chasta a thosú.

  Ag an am ceadais, má fiteann gach athrú laistigh den scaipéad céanna, déanann an t-innse scrúdú séireach ar choinneálacha scríbe agus ar choinníollacha tosaigh laistigh den scaipéad féin; scríobhtar an loga trí cheadaíocht ghrúpa ghléise amháin, ag dul i bhfeidir go hiomaíneach; níl aon chláráil bhreis stáit trasdúla ann, agus níl aon chostas comhordaithe trasna-nóid ann.

- Ceadaíocht dhá chéime de réir gáis tras-scaipéad:

  Nuair a athraíonn trasdúil amháin il-scaipéad ag an am céanna, uasghraideadh uathoiriúnach chuig ceadaíocht dhá chéime a bhfuil an phríomh-eochair mar phointe ceadais aonair aonair ann:

  An chéad chéim (earrú): scríobhtar glasanna comhair buana (a gcláraíonn suíomh na príomh-eochrach agus an t-am éifeachta) agus taifid féachainte go comhghreosach ar gach scaipéad rannpháirtí; má fheiceann aon scaipéad ceannachas, stopfar ar fad agus glanfar na glasanna comhair.

  An dara céim (ceadaí aonair príomh-eochrach): scríobhtar státh ceadais agus stampa ama ceadais ar an scaipéad ar a bhfuil an phríomh-eochair, agus iascaítear iad go comhghreosach. Nuair a sháraítear an chéim seo, tugtar deis don chomhghua dhá chéime; fiú má thréilleann an nód comhordaithe ag an am céanna, beidh iarratais ina dhiaidh sin a léann glasanna comhair fágtha ag cuardach uathoiriúnach ar státh na príomh-eochrach, ag treolú an cheadais nó ag glanadh na nglasanna mianach.

  An tríú céim (ón roinn éifeachtach): go comhthreomhar, tionlacáil slatáin-thionchair na roinne eile isteach ina leagan sonraí oifigiúil agus glanadh taifsead na slatán.

- Leibhéil iomlána scarthachta agus slatáin mhíni ríonoraí neamh-optimistic:

  Tacaíonn go huasmhionaidis le caighdeán `READ COMMITTED` (réamhshuite; léann gach sonas an tsnáip is déanaí a chomhcheanglaíodh) de PostgreSQL, `REPEATABLE READ` (scarthacht snáip ar leibhéal an ghníomhaigh) agus `SERIALIZABLE` seachbhunaithe (bailíochtú an tacair léite agus éra na réamhfhocail ag am an chomhcheangail, chun easpéiris scríobh a chosc).

  Tacaíonn san am céanna le slatáin mhíni ríonoraí neamh-optimistic `SELECT ... FOR UPDATE` agus `FOR SHARE`; nuashonrú ríonoraí teo ar mheaitseacht ard — cuítear iad in ciú agus slatáiltear go díreach, chun imchríochta athchúrsáite optúil a sheachaint.

## Bonnacha sonraí gan teorainn agus táblaí gan teorainn

I bPostgreSQL úiltíamach, nuair a chruthaítear bonnbhailte nó tábla amháin, caithfear nódóire nua, ilghnámh fhísiciúil agus cóipe de nódóir an chórais a chruthú ar an gcóras comhad, a ghlacadh roinnt MB díslis, cuimhe chónaithe shuntasach agus láimhseálaithe comhad; nuair a bhíonn faoi mhíle déanta, titseoidh an nod.

I n-AnyDB, is réamhthéarmaí uimhriúla éadomhain iad gach eagraíocht, bonnbhailte agus tábla sa spás eochair áirithe aonaid, agus tá gach sonraí ríonoraí, innéacs agus catalóg córais á gcaomhdú le codú eochairluach aonaid.

Ní chruthaítear comhaid fhísiciúla, ní mhonaraítear próiseas neamhspleách ná poirt cuimhe sheasaimh nuair a chruthaítear bonnbhailte agus táblaí: nuair a chruthaítear eagraíocht bhfolait nó bonnbhailte folait, níl ach thart ar 1 KB meiteashonraí á cur leis ar an díslis; nuair a chruthaítear tábla folait nua, ní mhéadú ach cúpla céad bheic ceite meiteashonraí struchtúir an tábla.

Lódáiltear meiteashonraí agus bloic sonraí ag am rith ar iarratas, agus éiríonn siad as go huathoibríoch nuair atá siad saor. Fiú má tá milliún bonnbhailte agus táblaí ina leighim fada sa chlúster, a cruthaíodh ag áibítí, is beagnach nialas an mearn-chaite cuimhe nuair nach bhfuil iarratais ann; freagairt láithreach nuair atá iarratas ann, agus leathnú cothrománach uathoibríoch trí an meicníocht shnaipe bunúis chéanna nuair a bhíonn sáruithe gnó.

## Pleanáil fadtéarmach

Ina dhiaidh sin, leathfaimid tacaíocht do phrótacail Valkey, MariaDB agus Oracle ar an mbunús céanna.

Ní hionann é le bonnbhailte il a iompú go príomha ar phróiseas amháin; tagann sé as dearadh scoite ar an mbhunús:

- Prótacal agus gníomhú stórála scoite:

  Tá stóras oibreoidí, eochairluach ghníomhaigh seachbhunaithe, innéacs, cuimsiú slánachta sláin agus pleanáilí agus gníomhaire cinnimh SQL ginearálta, ar fhar ar fhar, scoite ó phrótacal cáballa sonrach bonnbhailte.

  Le prótacal nua bonnbhailte a cheangal, ní mór ach an prótacal gréasáin chomhfhreagrach agus oiriúint dhiailéige na sintseach a chur in gníomh, agus an croí stórála agus gníomhaithe atá cruthaithe a athúsáid go díreach.

- Il-éistrithe aonaid agus scarthacht spáis eochrach:

  Tá éisteacht gréasáin, scarthacht eagrálach, bailíochtú ceadúnas agus tomhas úsáide in am réidh, ó dhí dhíreacht an chéad dhisean, aonaithe de réir cineál innil; cuimhníonn prótacail éagsúla sonraí faoi réamhthéarmacha neamhspleácha spáis eochrach, gan a bheith ag cur isteach ar a chéile.

  Nuair a chuirfear prótacail il bonnbhailte i bhfeidhm amach sa todhchaí, ní mór ach an t-ardán stórála céanna agus an córas oibriúcháin a choinneáil; níl suíomh ná cúltaisce ar leith riachtanach do gach bonnbhailte.

## Ar aghaidh

- [Rith-ama fheidhmeanna agus seirbhísí leathnithe](./runtime.md): Tuigfeadh tú faoi fheidhmeanna gan fhreastalaí sa phróiseas céanna, tascanna sceidealaithe agus bunstrucht cúil shuíomh gréasáin.
- [Cinneadh PostgreSQL agus ceadúnas](../pg/provision.md): Cruthaigh eagraíocht, bonnbhailte, páirtithe agus cuir leathnuithe ionadaí i bhfeidhm.
- [Ceangal agus úsáid laethúil](../pg/usage.md): Úsáid `psql`, tiomóirí teanga, cuimsiú veicteora, tascanna sceidealaithe agus ceistí cisteacháin.
- [Clúster táirgeachta](../deploy/cluster.md): Cuireadh clúster ard-inbhraibhsithe tsnódach nó clúster le scarthacht stórála-ríomhaireachta in áit.
