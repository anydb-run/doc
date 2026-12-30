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

  I gcoinne na míribunchair éigeantach a chruthaítear de réir riachtanais agus a bhíonn ina codladh ar feadh tréimhsí fada, ní choinníonn críoch don chruaearráid ná do na billi.

- Castacht oibríochta ard:

  De réir a chéile, tá costas an fhorbairta ag tithe, agus "sleach amháin a chunnaíonn suíomh gréasáin" ag éirí normálta.

  Timpeallacht a shocrú do ghine, eochracha a chumhachtaigh, ag éirí ina chostas oibríochta nua.

  Bunachar sonraí, stóráil oibiachtach, ainmneacha fearainn, teastais, ríomhphost agus tascanna amaithe, agus mar sin de.

  Oibríonn gach seirbhís féinamhlaid, costas aoinbhraiste ard.

- Inscalacht teoranta:

  Tá réitigh mar [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) suite ar SQLite agus stóráil oibiachtach, éasca i mbun aithris, ach ní thagann comhordú bunachair aonair thar 10 GB, agus tá scríobhann teoranta go srlach aonphointe.

  Nuair a chuaigh sruth an aipe a cruthaíodh ar an gcéad chéad áit a mhéadú agus sonraí a fás, bheidh sé ag bualadh le neamhlae an ghnéasáin agus an tríthreolais go luath.

Tá struchtúr nua ag teastáil ón naoi aghaidh nua seo.

Rugadh AnyDB don phurús seo, togtha ón gcéad chéad chéad áit i Rust.

## Struchtúr Teicniúil

AnyDB = stóráil oibiachtach + bunachar sonraí + rith-am feidhme gan sheirbhéireach + tascanna amaithe + freastalaí ríomhphosta + iarratas uathoibríoch ar theastas + réiteag ainm fearainn + …

### Ciseal Stórála Oibiachtach

Is é ciseal stórála oibiachtach bunús pártaithe an chórais. Déantar dearadh nóid chomhionanna, ní gá seirbhísí sheachtracha chun comhaontú a bhunú. Stóráiltear sonraí bunaithe ar chóid éilime agus ar chomhbhrú glan struchtúrach, agus tacaítear le sáruithe teo beo gan stad.

#### Comhoiriúnú Le Comhchomhara S3

- Inaigéad caighdeánach as an bpléasc:

  Comhoiriúnú dúchasach le comhchomhara S3 amach, tacaíocht le cinntiú síniú, uaslódáil slisníní, rialú leagan, criptiú ar thaobh an tseirbhíse, polasait chomhair, socruit tras-domain agus glanadh uathoibríoch saolré.

  Ní gá aon athrú ar chliaintí S3 is uirlisí i dteangacha éagsúla chun cumhacht a thabhairt díreach.

- Optamú comhcheangailte oibiacht mhór is bheag:

  Déantar oibiacht beaga a phacáil go huathoibríoch sula scríobhtar iad, chun seachaint go mbeadh taca mór beag-failí ag briseadh an innéics; úsáideann oibiacht mhóra léamh/scríobh sreabhach, gan an comhaid iomlán a choinneáil sa chomhfhios.

  Athúsáideann tairne agus meiteashonraí oibiacht an ciseal eanglíon dáilte, agus scríobhtar tairseach shonraí go díreach go ciseal stórála oibiachtach.

#### Stóráil Chód Éilime

- Cumhachtaigh lúthchúramach de réir méide an chluistreach:

  Rogha cóid éilime: roinntear cóip amháin sonraí ina `K` bhloc sonraí, agus ríomhtar `M` bhloc dearctha, iomlán `K+M` sáithíre, scaipthe ar nóid éagsúla nó dísanna éagsúla.

  Is cuma an bloc sonraí nó bloc dearctha atá briste, má bhíonn níos lú ná `M` sáithíre briste ag an am céanna, is féidir na sonraí bhunaidh a fháil ó `K` sáithíre ar bith a fágtha.

  Mar shampla, `2+1` iomlán 3 sáithíre, má tá 1 briste, is féidir 2 a aisghabháil; `4+2` iomlán 6 sáithíre, má tá 2 briste ag an am céanna, is féidir a fháil go hiomlán.

  Ar nod amháin, scríobh díreach in aonmhar (`1+0`), gan aon aonad cuspóireach.

  D'fhéadfadh níos mó nóid a bheith sa chlúistir, is féidir blocanna dearctha a dháileadh thar níos mó bloic sonraí, is í an costas stórála éifeachtach in aghaidh aonaid níos ísle.

  Is féidir `2+1` a chumhachtaigh do chlúistir beag 3 nod, níl ach 1.5 uair chomhordú ann, níos ísle ná 50% dísanna ná trí theastas; is féidir `4+2` a chumhachtaigh do 6 dís nó níos mó, sa chomhordú céanna 1.5 uair, is féidir faillíocht dhá dhís a dhéanamh; is féidir `8+2` nó `16+4` a chumhachtaigh do chlúistir mór 10 dís nó níos mó, níl ach 1.25 uair chomhordú ann, níos ísle ná 58% dísanna ná trí theastas.

- Slanú díreach dísanna mall agus léamh comhcheangailte:

  Léineachtaíonn an córas sláinte gach díon i ngnáthbhunús, má bhíonn díon mall nó díon briste, léimfidh sé go huathoibríoch.

  Ag léamh, tugtar iolrún dísanna, má tá `K` sáithíre cruinnithe, gheibhear sonraí iomlán ar aonmhar, gan dul níos faide le díon mall aonair.

- Feasacht feasa ar an gcúlra agus athchur uathoibríoch:

  De réir a chéile ar an gcúlra, déanann sé deimhneáil ar sháithíre briste nó imithe.

  Má aimsítear go bhfuil léamh/scríobh ar líne gasta, laghdaíonn an t-ghníomh feasachta uathoibríoch, ní ghlacann sé banda na gnó.

#### Comhbhrú Glan Struchtúrach

- Comhbhrú céimeach teo/fuar:

  Tá `mzstd` (Zstandard) agus LZ4 suite istigh, rialaithe i Rust glan.

  Téann sonraí teo trasna comhbhrú luasach chun éad a chothabháil, téann sonraí cúile/fuar trasna comhbhrú `mzstd` ard-réitigh le tacaíocht foclóir roinnte; le sonraí bunaithe ar thaifid bhunachar sonraí, JSON, logaí agus téacs coitianta, is féidir 50% go 75% chomhordú a shábháil go minic.

- Imigh go huathoibríoch ó dhátaí neamh-chomhbhrúite:

  Aithníonn sé JPEG, PNG, WebP, MP4, GZIP formáidí comhbhrúithe cheana féin agus sonraí crioptaithe ard-éintróipe, má níl féidir é a chomhbhrú, cuirtear ar dhísanna as an mbun, gan CPU a chailliúint; nuair a bhíonn buaicomhbhrú an-bheag, cuirtear an t-athar i gcónaí.

- Cuimsiú laghdaithe costais:

  Le cóid éilime in aghaidh comhbhrú glan, in aghaidh modhanna gan chomhbhrú trí theastas traidisiúnta, is féidir le sonraí téacs agus struchtúracha coitianta a bheith ag stóráil iomláneach dísanna a laghdú go dtí ceathairt go haonoid den fhoirm bhunaidh.

#### Sáruithe Teo Beo agus Ascair Ghaolmhara

- Ardláigh nua ar líne (mar shampla `2+1` go `8+2`):

  Tá `K+M` ciseal stórála atá ann cheana scríofa go cruinn, ní gá dísanna seo a bhriseadh chun sonraí a athrú.

  Nuair a mhéadaíonn an clúistir ó mhéid beag, ní gá ach na miasa nua a chur isteach i gcéim níos lú chomhordú (mar shampla `8+2`) mar bhuiséad nua, agus nuair a bhíonn an córas ar an gcinn ceann go léir go bhfuil gach nod nua beo, go gcruthaíonn sé líon dísanna ceart agus go bhfuil seoladh ceart ann, cuirtear ar líne ar aonmhar, gan stad ar aon nóiméad.

  Tá gach nod ag féachaint go leanúnach ar athruithe toipeolaíochta an chluistreach, nuair a chuireann nóid leis nó a bhaint, athnuaitear ceangail go huathoibríoch, gan gá leis an tseirbhís a athsheoladh.

- Dáil sonraí nua de réir meáchain:

  Is féidir meáchain scríobh a chumhachtaigh ar gach buiséad ar leith. Nuair a chuirtear buiséad nua ar líne agus a mheáchain a mhéadú, déanfaidh sonraí nua sruthú go huathoibríoch chuig an mbuiséad nua a shábhálann spás, agus fanfaidh sonraí sean sa bhuiséad céanna le léamh ar aonmhar.

- Scaoileadh le spúid agus ascair shábháilte buiséid sheana:

  Nuair a theastaíonn buiséad `2+1` a ascair nó míosa shean a aistril, cuir meáchain an bhuiséid shaini go 0 chun an stát folamhaithe a chur isteach.

  Ar an gcúlra, iompóidh sonraí sean go spúidte chuig an mbuiséad nua, le tacaíocht ascair ar aonmhar agus deimhniú ábhartha; athrú innéics ansin agus ansin an t-ábhá a scrios; má bhíonn scríobh comhcheangailte, léimfidh sé, agus nuair a bhíonn sé folamhaithe, is féidir an bhuiséad sean a ascair in aonmhar nó na míosa a aistril.

#### Comhchomhara Comhaontaithe agus Rúiteáil Chomhsheasmhach

- Comhaontú léiriúcháin QuePaxa:

  Bunaithe ar [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) chun baill an chluistreach, áitrithe sáithirí agus aithrí príomha/earráidh a bhainistiú, gan brath ar chlúistir meiteashonraí ar leith.

  I gcásanna gnáth, is leor timpeall amháin ar an eanglann chun an t-athrú a dheimhniú; nuair a bhíonn creath an eanglainn nó faillíocht nód, déanfar aithriú uathoibríoch, ag seachaint croí-tharling.

- Rúiteáil chomhsheasmhach MementoHash:

  Bunaithe ar [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) chun sáithíre a mhapáil go cothrom ar gach nod, gan gá le fáinne nóid fíorúil throm a choinneáil.

  Nuair a chuirtear nod leis nó a bhaint, aistrítear an t-aon chuid bheag sonraí atá buailte, ag seachaint aistril mhór sonraí ar an eanglann go léir.

#### Comhaid Áitiúil agus Scríobh Díreach Dís Ghluaiseach Linux

Le haghaidh fhorbairt agus suiteáil éagsúl, léamh/scríobh ar chomhaid áitiúla, as an bpléasc.

Is féidir le clúdar táirgthe Linux draon dhíscaí nocha a ghlacadh ar leataobh na gcóras comhais, ag laghdú ceannachán breise.

### Sraith an Bhunachar Sonas Coite

Os cionn sraith an stórála oibiéid, tógtaar bundathar coite scartha atá comhoighrithe go dúchasach le PostgreSQL, ag cuimsiú éascaíocht mheaisín amháin agus cumas leathnú cothrománach.

#### Comhoiriúnú le PostgreSQL

- Comhoiriúnú dúchaslach le haghaidh an phrótóil agus an éiceachórais:

  Comhoiriúnú díreach le prótóil shreinge PostgreSQL; is féidir le `psql` agus treoraithe atá ann cheana i dteangacha éagsúla nasc a dhéanamh gan stracáil, gan gá le cód gnó a athscríobh.

  Tacaíonn sé le trasdúin iomlána, optamaithe cuairte, athrú táblaí ar líne agus cóipeáil loighciúil; in aite feidhmithe mar phríomhbhundathar féin-standach, is féidir leathanach sruthanna cóipeála loighcigh PostgreSQL atá ann cheana a ghlacadh le haghaidh cúltaca, anailísiú amhain-leanúint nó aistear cothrom.

- Cearnóin intearnacha atá ar fáil as an bhosca:

  Athscríobhadar na cearnóin PostgreSQL coitianta seo a leanas i Rust agus tógadh isteach sa innil iad go díreach, gan gá le leabharlainn dinimiciúil seachtrach a shuitiú; le `CREATE EXTENSION` in ann iad a chumasú:

  - [pgvector](https://github.com/pgvector/pgvector): Stóráil veicteoireach agus lorgán cosúlachta, le haghaidh cuimhne ghníomhóraí agus lorgán ciallmhíneach.
  - [pg_cron](https://github.com/citusdata/pg_cron): Tascanna tacaireachta atá tógtha isteach sa bhundathar, a chuireann SQL i bhfeidhm go rialta de réir na sintioma Cron chaighníúla.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Comhtháthú doiléir téacs bunaithe ar thréipéid agus lorgán cosúlachta.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Feidhmeanna criptiú agus díchriptiú coitianta amhail hasaigh, criptiú agus achoimre fiaille.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Gineadh aitheantais uileghlósacha uathúla UUID i bhfoirmeacha caighníúla éagsúla.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Cineál sreanga a dhéanann dearmad um mhéid litreacha, iasca in úsáid do phoist r-phost agus ainmneanna úsáideoir.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Bhaint comharthaí deaschuí as carachtair iolrteangacha, chun lorgán aonair a éascú.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Ríomh dhúl athraithe sreanga agus leibhéal cosúlachta fuaimniúil.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Stóráil tacar uathair uach-luatha i gcolún amháin.

  Chomh maith leis seo, tacaíonn an innil go dúchasach le lorgán iomlán i nSínis agus iolrteangacha, agus soláthraíonn sí sraith chomhoiriúnach leathán C dúchasach, chun cearnóin PostgreSQL seachtracha a lódáil ar éileamh.

#### Innil Uach-Ábhair a bhfuil bunaithe ar Stóráil Oibiéid

- Innil scartha a bhfuil díriú uirthi ar stóráil oibiéid (fearr [SlateDB](https://github.com/slatedb/slatedb)):

  Scriobhann bunachair sonas traidisiúnta táblaí agus innéacsanna go díreach ina n-éadard comhaid áitiúla, srianta ag aolraíocht mheaisín amháin agus líon lámh chomhaid.

  De réir chléire [SlateDB](https://github.com/slatedb/slatedb), tógann AnyDB innil LSM scartha ar leataobh sraith an stórála oibiéid go díreach: sula scríobhtar, scríobhtar log fósóla ar dtús, agus nuair a ghlacfear sonraí ar an bhfridse, cruthaítear comhaid sonais ordaithe nach féidir a athrú agus clár leaganacha, agus stóráiltear iad uile ar an leibhéal stórála oibiéid.

  I gcomparáid le bunachair sonas scartha aon-ghloine aonair thraidisiúnta (sonas stóráilte i ngloine aonair, gach gloine aonair ag meascadh aonair), nuair a chuireann tú go díreach ar an leibhéal stórála oibiéid, faigheann tú go nádúrtha buntáistí cóid cheartaigh agus compordha trasnua, cúltaca dhíscaí níos lú ná leath, agus bainteadh an ceannachán breise scríobh agus cumhachta ríomha a bhí le gá mar thoradh ar mheascadh aonair aonair.

  Ní gá comhpháid chomhaid sonais sa chúlra agus glacadh dramhaíl a dhéanamh ach uair amháin, agus is féidir é a scaineadh chuig próiseas neamhspleách `anydb-compactd` a shuiteáil ar mheaisíní saoire, chomhlánaithe go neamhshaorgach gan CPU agus leibhéal fridse anailíse ar líne a ghlacadh.

- Iomaíocht idir stóráil oibiéid agus innil an bhunachair sonais, ag sábháil ghearnachán gairthe cian:

  I mbealach a bhfuil tairgte ar an gcaighdeán ginearálta "bundathar agus stóráil oibiéid scoip", gach uair a chuireann tú log ar an bhfridse nó a thugtar sonraí fuara ar ais, caithfidh tú gairid HTTPS a dhéanamh chuig freastalaí S3 seachtrach, ag dul trí réiteacht ainmheala, croimíneacht criptiúil, aitheantas comhartha agus aistear cala, agus de ghnáth 10 go 50 milliseicind ar ghearrth, agus fad an tsilíne go minic 50 go 150 milliseicind nó níos mó, agus scriobh mheán ard ag baint le billiúin gairthe API a mheas.

  Cuardaíonn AnyDB stóráil oibiéid agus innil an bhunachair sonais i gcóras amháin, agus déanann sé an slat S3 seachtrach a sheachaint go hiomlán:

  Ar mheaisín amháin nó ar nod pointí meascacha stórála-riomha, gairid an tinnil stórála oibiéid laistigh den phróiseas céanna, gan aon cheannachán sraithshrutha, agus scriobh/léamh áitiúil NVMe go díreach, le huair amháin in aisle 0.1 go 0.5 milliseicind.

  I gclúdar il-nod, fiú le scriobh/léamh tras-mheaisín, déanann na nod pointí gáireacht binéid dhíreach QUIC éasca idir a chéile (ar líonra istigh, gan criptiú go réamhshocrúil le CRC32C seiceála, agus ar an idirlíon éighníomhach, TLS daicheada chun aitheantais a chur i bhfeidhm de réir éileamha), de ghnáth 0.5 go 2 milliseicind ar an aisle in aice láina.

  Mar mheasúnachta ghinearálta, i gcomparáid le comhordanáocht stórála oibiéid scoip sheachtrach, laghdaíonn AnyDB an t-éagláim go 10 go 50 huaire ar na bpointí ábhartha dhá chua: log trasdúin shioncronach ar an bhfridse agus aisghaireacht anailíse fuara (ó dhéantaí milliseicind go fad níos lú ná milliseicind amháin nó 1 go 2 milliseicind), agus aghaidh a thabhairt ar chostas gairthe API stórála oibiéid seachtrach.

  I dteacht YCSB 8 nóchlaí, b'fheadh an éagláim meánach ar an gcuar SQL deireanach gach 0.13 milliseicind, agus ar lucht mheascach scríobh/léim ar 0.86 milliseicind, le freagairt iomlán gar do leibhéal bunachar sonais áitiúil.

#### Dá Chéim Cachadh Measctha agus Léamh Fuar ar Éileamh

- Dá chéim cachadh measctha meabhair agus fridse áitiúil (fearr [foyer](https://github.com/foyer-rs/foyer)):

  Chun go mbeadh costas íseal agus comhsheasmhacht gan teorainn stórála oibiéid, in aite éagláim íseal mar a bhíonn i gcomhordanáid bunachar sonais áitiúil, threalaoir an tinnil cachadh measctha dá chéim gan-láimh gach nócl de réir [foyer](https://github.com/foyer-rs/foyer).

  Úsáideann an chéad chéim cachadh `S3-FIFO` sa mheabhair, agus an dara céim cachadh fridse réigiún NVMe áitiúil, agus trí shionrú tréimhse a ghearradh, ní ligtear ach bloic sonais teo a shroichtear go minic a chur ar an bhfridse, ag seachaint scanú mórthaibhle ó chéad chéim a dhéanamh ar an gcachadh teo.

  Gach gairid gairid ar an mbloc céanna a dhéantar go comhfhreagrach a cheanglaítear go huathoibríoch, ag seachaint briseadh cacaigh ó ghaol gan smál a bhíonn mar thoradh ar bhristeán teo.

- Léamh Fuar Ginearálta ar Éileamh:

  Nuair a bhíonn cuairt fuar gan smál le cachadh, níl gá le comhad sonais iomlán a íoslódáil.

  Cuairt phointe a dhéanann gacha bloic 16 KB (in athrú ó 4 KB go 64 KB) a shíneadh beartaithe, agus ar an chéad léamh deireadh comhad fuar, aistrítear innéacs agus scagaire i mbloc 64 KB amháin.

  Déanann scanadh raoin na bloic comharsanacha a chomhcheangal go huathoibríoch ina léitheoireachtaí leanúnacha suas le 1 MB, ag cothromaíocht idir moill an chéadbhosca agus toradh seicheamhach.

#### Ríomh gan staid agus ráthaíochtaí buanaithe

- Tá an chiseal ríomhaireachta gan staid; is féidir í a leathnú nó a laghdú tráth ar bith agus ní bhíonn aon ualach ann nuair a theipeann ar nód:

  Tá an geata SQL atá freagrach as naisc a dhéanamh agus fiosrúcháin a chur chun feidhme go hiomlán gan staid; ní choinníonn sé aon sonraí buana go háitiúil agus is féidir nóid a chur leis nó a bhaint de réir an trácht tráth ar bith.

  Ní bhraitheann na nóid ríomhaireachta eochair–luach a láimhseálann léamh agus scríobh sna roinntí ar dhiosca áitiúil chun sonraí údarais a choinneáil ach oiread: níl sa bhafar scríobha in cuimhne ná sna cacháin dhá leibhéil ach ciseil luasghéaraithe ar féidir iad a dhiúscairt tráth ar bith, agus ní sheirvbhíonn na nóid ach roinntí trí chomhfhreagracht eisiúil a bhfuil cíos aici.

  Má scriosann briseadh cumhachta gan choinne nóid ríomhaireachta, má scriostar é nó má dhícheanglaítear é go díreach, ní gá aon téarnamh láimhe ná cóipeáil ón diosca áitiúil.

  Nuair a théann cíos an tseannnóid in éag (15 soicind mar réamhshocruithe, ach is féidir é a chumrú de réir mar is gá) nó tar éis dó stopadh go gníomhach agus an t-ualach a thabhairt ar aghaidh, glacann nóid eile sa chluiche na roinntí go huathoibríoch: ar dtús, méadaíonn siad uimhir an réimhe go huathoibríoch ar chiseal stórála rudaí chun fáinne a chur i bhfeidhm agus na scríobhanna moillithe a d’fhéadfadh fágáil ag an seannnód a dhiúltú go díreach, chun scoilteadh inchinn a chosc; ansin léann siad an liosta is déanaí ón stóras rudaí agus athsheinnfidh siad na logaí nach raibh scrubán diosca acu, rud a fhágann gur féidir an tseirbhís a athbhunú go tapa.

- Ráthaíochtaí buanaithe (gan aon chailliúint i dtrascainí a cuireadh i gcrích):

  Caithfear gach cur i gcrích trasain i mbunachar sonraí gairid — bíodh sé i roinnt amháin nó tras roinntí — a rith trí phas comhghrupa comhthráthach: comhcheanglaítear logaí réamhscríbe trasain chomhthrátha i mbaitscanna, agus ní fhreagraítear do chliaint go raibh an cur i gcrích rathúil go dtí go mbeidh siad buanaithe go ríomhthráth ar chiseal stórála rudaí agus go bhfaightear deimhniú.

  I gcluaisín ilnóid, scríobhtar na logaí go buan ar roinnt meaisíní ag an gciseal íochtair; a luaithe a fhaigheann an cliant deimhniú rathúil `COMMIT`, ní chaillfear na sonraí a cuireadh i gcrích ar chor ar bith fiú má scriosann an cumhacht an nód ríomhaireachta sa mhíleasoicind ina dhiaidh sin (gan aon chailliúint sonraí), agus déanfar na trasain nach raibh curtha i gcrích acu a aisghabháil go huathoibríoch tar éis an téarnaimh.

  Coinníonn an t-inneall eochair–luach íochtair mód roghnach scríobh buan baitscanna as comhthráth freisin, le húsáid de réir mar is gá i gcásanna caché a ghlacfaidh le cailliúint sonraí thar fuinneog an-ghairid agus a dhíríonn ar an toradh is airde; mar sin féin, ráthaíonn trasain ghnáth SQL go docht scríobh buan chomhthráth mar réamhshocrú.

#### Cur chun feidhme trasain dháileaithe

- Gan seirbhís lárnach ama agus grianghraif illeagain:

  Ní bhraitheann AnyDB ar fhreastalaí lárnach neamhspleách chun ama a sholáthar, rud a sheachnaíonn bacainn aonphointe lárnach agus na turais ar aghaidh is ar ais breise a bheadh ag teastáil chun stampanna ama a fháil idir nóid.

  Úsáideann gach nód clog lógach meascach (HLC) chun stampanna ama leagain uilíocha atá monatórach ag ardú go leanúnach a ghiniúint; stóráiltear gach sonra mar illeagan le haghaidh eochair agus stamp ama, agus léann iarratais léite an leagan grianghraif chomhfhreagrach go díreach, gan cur isteach ag léamh ar scríobh ná a mhuiníneach.

- Bafar scríobh áitiúil agus pointí sábhála éadroma:

  Coinnítear na hathruithe a dhéantar le linn chur chun feidhme trasain i gciseal clúdaigh áitiúil ar dtús, agus ní chuirtear isteach ar an stóráil íochtair iad sula gcuirtear i gcrích iad.

  Ní dhéanann `SAVEPOINT` nestaithe ná aisghabháil pháirteach ach na hathruithe a rinne an fho-thrasain féin a chas; tá an costas comhréireach le méid athruithe na fo-thrasain, rud a fhágann go bhfuil sé oiriúnach do lógáin ghnó casta agus do láimhseáil eisceachtaí.

- Pas tapa gan aon chomhordú i roinnt amháin:

  Ní gá don chuid is mó de thrasain a bhaineann le bunachar sonraí amháin nó roinnt amháin an próiseas casta chur i gcrích dhá chéim a chur i gcrích.

  Má thiteann na hathruithe go léir sa roinnt chéanna agus an trasain á cur i gcrích, déanann an t-inneall comhréiteach scríobha agus coinníollacha réamhriachtanacha a sheiceáil go seicheamhach laistigh den roinnt; scríobhtar iad go buan trí chomhghrúpa comhthráthach amháin agus bíonn siad i bhfeidhm go huathoibríoch, gan aon taifead staid breise trasain ná costas comhordaithe idir nóid.

- Cur i gcrích dhá chéim de réir mar is gá tras roinntí:

  Nuair a athraíonn trasain amháin roinntí iolracha ag an am céanna, déanfar í a uasghrádú go huathoibríoch go cur i gcrích dhá chéim a úsáideann an phríomheochair mar phointe aonair chur i gcrích:

  Céim a haon (ullmhúchán): scríobhtar glasanna toigheach buana (a thaifeadann suíomh na príomheochrach agus a tréimhse éaga) agus taifeadanna le cur i gcrích chuig gach roinnt páirteach go comhthráthach, agus scríobhtar iad go buan; má aimsíonn aon roinnt comhréiteach, cuirtear deireadh leis an bpróiseas láithreach agus glantar na glasanna toigheach.

  Céim a dó (cur i gcrích atóimic na príomheochrach): scríobhtar an staid chur i gcrích agus stamp ama an chur i gcrích chuig an roinnt ina bhfuil an phríomheochair, agus scríobhtar iad go buan. A luaithe a éiríonn leis an gcéim seo, bíonn an trasain dháileaithe iomlán i bhfeidhm go huathoibríoch; fiú má theipeann ar an nód comhordaithe anois, déanfaidh iarratais a léann glasanna toigheach fágtha an staid na príomheochrach a sheiceáil go huathoibríoch, ag cur an chur i gcrích ar aghaidh nó ag glanadh glasanna atá éagtha.

  Céim a trí (feidhmiú sna roinntí eile): athraítear na glasanna toigheach sna roinntí páirteacha eile go leagananna oifigiúla sonraí go comhthráthach agus glantar na taifid ghlasanna.

- Leibhéil scartha iomlána agus glasanna líne pesimistéacha:

  Tacaíonn sé go dúchasach le caighdeáin PostgreSQL `READ COMMITTED` (an réamhshocrú, ag léamh an ghrianghraif is déanaí a cuireadh i gcrích i ngach abairt), `REPEATABLE READ` (scaradh grianghraif ar leibhéal trasain) agus `SERIALIZABLE` dáileaithe (ag seiceáil an tsraithe léite agus réimh na gcomhhuairní ag an gcur i gcrích, chun claonadh scríobha a chosc).

  Tacaíonn sé freisin le glasanna líne pesimistéacha `SELECT ... FOR UPDATE` agus `FOR SHARE`; nuair a bhíonn iomaíocht ard ag teastáil chun línte tete a nuashonrú, cuirtear iad i scuaine chun glasanna a fháil, rud a sheachnaíonn iarrachtaí athdhéanta optimistéacha gan toradh.

#### Bunachair sonraí gan theorainn agus táblaí gan theorainn

I PostgreSQL dúchasach, nuair a chruthaítear bunachar sonraí nua nó tábla, caithfear fillteán nua agus comhaid fhisiceacha iolracha a chruthú sa chóras comhaid agus na comhaid chórais a chóipeáil; glacann sé MBanna de spás diosca agus méid suntasach de chiuimhe seasta agus de fhoscnadh comhaid, agus má chruthaítear na mílte acu, tarraingfidh sé an nód síos.

In AnyDB, níl i ngach eagraíocht, bunachar sonraí ná tábla ach réimse rogha éadrom uimhrithe laistigh den spás eochair aonair ordaithe; stóráiltear gach sonra líne, innéacs agus comhad córais mar chódú eochair–luach aonair.

Ní chruthaíonn bunachar sonraí ná táblaí nua comhaid fhisiceacha, ní dháiltear próiseas neamhspleách nó pool cuimhne sheasta dóibh: ní chuireann eagraíocht folamh nua nó bunachar sonraí folamh nua ach thart ar 1 KB de mheiteashonraí leis an diosca; ní chuireann tábla folamh nua ach roinnt céad baithe de mheiteashonraí struchtúir tábla leis.

Lódáiltear meiteashonraí agus bloic sonraí le linn feidhmithe de réir mar is gá, agus dícheanglaítear iad go huathoibríoch nuair nach mbíonn siad in úsáid. Fiú má tá na milliúin bunachar sonraí agus táblaí a chruthaigh gníomhairí cliste agus atá ina gcodladh le fada sa chluiche, beagnach níl aon chostas cuimhne ann nuair nach bhfuil aon iarratas ann; freagraíonn siad láithreach nuair a thagann iarratas, agus nuair a mhéadaíonn an gnó go tobann, leathnaíonn an meicníocht rointhe íochtair chéanna go cothrománach go huathoibríoch.

#### Pleananna fadtéarmacha

Sa todhchaí, leathnófar an bunáistrí chéanna chun tacaíocht a thabhairt do phrótacail Valkey, MariaDB agus Oracle.

Ní hé seo díreach an t-iarracht roinnt bunachar sonraí a bhrú isteach sa phróiseas céanna; tagann sé as dearadh scoite ag an gciseal íochtair:

- Scailt idir an prótacal agus an stóráil agus an cur chun feidhme:

  Tá an stóras rudaí, an stóras eochair–luach do thrasain dháileaithe, na hinnéacsanna, an t-archáil téacs iomláin, chomh maith le pleananna agus feidhmchláraitheoirí fiosrúcháin SQL ginearálta, go léir scoite ó phrótacal líne bunachar sonraí ar leith.

  Chun prótacal nua bunachar sonraí a chur isteach, ní gá ach an prótacal líonra agus an oiriúnú canúinte gramadaí chomhfhreagrach a chur chun feidhme; is féidir an croí stórála agus feidhmithe a bhfuil cruthúnas déanta air a athúsáid go díreach.

- Scaradh ilchónraithe agus spás eochair aonaithe:

  Ó thús an dearaidh, rinneadh an t-éisteáil líonra, an scaradh eagraíochta, an fíordheimhniú ceadanna agus an tomhas úsáide in am fíor a abstracht de réir cineáil inneall; stóráiltear sonraí prótacail éagsúla faoi réimseanna rogha eochair neamhspleácha, gan cur isteach ar a chéile.

  Nuair a chuirfear prótacail bhunachar sonraí ilchineálacha i bhfeidhm san am atá le teacht, ní bheidh de dhíth ach an cluaisín stórála agus an córas oibríochta céanna a chothabháil; ní bheidh gá le cur i bhfeidhm ná cúltaca ar leith a dhéanamh do gach bunachar sonraí.

### Ciseal feidhmithe feidhmeanna gan freastalaí

Comhtháthaítear an t-inneall foinse oscailte Cloudflare [workerd](https://github.com/cloudflare/workerd) mar chiseal feidhmithe feidhmeanna gan freastalaí, ag tacú le rith chód JavaScript agus WebAssembly go díreach, ionas gur féidir le gníomhairí cliste agus le forbróirí an lógán ghnó a fhoilsiú díreach in aice leis na sonraí.

- Nascadh díreach sa phróiseas céanna le bunachar sonraí, stóras rudaí agus ríomhphost:

  Riteann na feidhmeanna laistigh den chóras seirbhíse céanna AnyDB, agus trí naisc inionchais is féidir leo rochtain dhíreach a fháil ar bhunachar sonraí an eagraíochta (léamh-amháin nó léamh/scríobh), ar bhaisc stórála rudaí agus ar chumas seolta ríomhphoist.

  Ní gá don chód ghnó sreanganna nasc seachtracha ná sraith eochair chumais comhéagaire tríú páirtí a chomhcheangal a thuilleadh, agus seachnaítear an mhóill bhreise a bheadh ag teastáil chun geataí líonra seachtracha a thrasnú.

  Soláthraítear freisin bainistíocht eochracha criptiúcháin, iarratais `fetch` chaighdeánacha agus rialú beartais líonra amach.

- Foilsiú atóimic agus spreagadh eachtraí trasain:

  Foilsítear agus athraítear pacáistí cód go huathoibríoch trí liosta leagain atóimic, agus comhthráthaítear socruithe tascanna sceidealaithe gaolmhara go huathoibríoch le linn an fhoilsithe.

  Tá meicníocht bhunúsach ann chun eachtraí a spreagadh bunaithe ar bhosca seolta trasain bunachar sonraí: agus an gnó á scríobh chuig an mbunachar sonraí, taifeadtar gach eachtra spreagtha sa trasain chéanna, rud a chinntíonn comhsheasmhacht docht idir cur i gcrích na sonraí agus spreagadh na feidhme; má theipeann ar an seoladh, déanfar iarrachtaí athdhéanta go huathoibríoch de réir aisghabhála easpónantúil.

- Scaradh ilchónraithe agus srianadh acmhainní:

  Ríomhtar i sáibhéasc scartha V8, rialaítear líon na samhlacha comhuaineacha de réir chroí, agus cuirtear teorainneacha le cuimhne gach samhla (64 MB mar rogha réamhshocraithe) agus le himeall ama gach feidhmithe (30 soicind mar rogha réamhshocraithe), chun cosc a chur ar scripteanna míghnáchta an nód a bhriseadh.

### Sraith na n-úllmhóireachtaí sceidealaithe

Sraith sceidealaithe aonfhoirmeach atá bunaithe ar bhonn eochair-luach dáilte; clúdaíonn inneall amháin úllmhóireachtaí tréimhsiúla bunachair sonraí agus dúiseacht sheachtrastacha gníomhartha gan fhreastalaí, gan gá le córas sceidealaithe seachtrach a chur chun feidhme ar leith.

- Comhoiriúnach le `pg_cron` agus le sceidealú tras-seirbhís:

  Comhoiriúnacht dhúchasach le `pg_cron` 1.6 laistigh den bhunachar sonraí; is féidir úllmhóireachtaí tréimhsiúla agus úllmhóireachtaí sceidealaithe aonuaire a bhainistiú le hSQL chaighdeánach, agus stair na bhfeidhmithe a chuardach.

  Is féidir leis an inneall sceidealaithe céanna gníomhartha gan fhreastalaí nó sreafaí eachtraí a spreagadh go díreach de réir sceidil; oiriúnach do shíobhadh rialta sonraí, tuairiscí comhcheangailte sceidealaithe agus dúiseacht sceidealaithe aigintí.

- Cosaint dháilte ar athfheidhmiú agus féinchorru i gcás teip:

  Koinnítear staid an sceidealaithe go buan i scarradh eochair-luach dáilte, agus úsáidtear bacainní réama scarrtha agus cíosanna tasc (30 soicind mar rogha réamhshocraithe) chun feidhmiú a ghlacadh.

  Ní ghlacann ach nód ceannasach bailí le gach tasc a théann in éag ag an am céanna uair amháin; má theipeann ar an nód feidhmithe i lár na feidhmithe, glacann nód eile isteach go huathoibríoch tar éis don chiós dul in éag, gan tasc a fhágáil ar lár ná é a dhéanamh arís.

- Dúiseacht arna spreagadh ag eachtraí agus rialú comhuaineachta:

  Codlaíonn agus dúisíonn an timthriall sceidealaithe go cruinn de réir an ama is luaithe a théann tasc in éag; freagraíonn sé láithreach nuair a scríobhtar tasc nua nó nuair a athraítear scarradh, rud a sheachnaíonn cuardach folamh minic a íocsaíonn CPU; ag an am céanna, cuireann sé teorainn le líon uasta na gcomhuaineachta ar aon aonad amháin chun cosc a chur ar shpreagadh comhchruinnithe a bhriseadh ar na córais íochtaracha.

### Ríomhphost, teastais agus réiteach ainmneacha domhain

I gcás "suíomh gréasáin iomlán a chur ar líne le haon abairt amháin", cuirtear bunáiseanna líonra agus cumarsáide chúlshuíomh i bhfeidhm de réir mar is gá, agus roinntear an chomhchumraíocht stórála agus córas ceadanna il-ionónach céanna:

- Seirbhís ríomhphoist: cuirtear cumas ghlacadh ríomhphoist isteach agus ríomhphoist a sheoladh amach i bhfeidhm de réir mar is gá, agus tugtar tacaíocht do ghníomhartha gan fhreastalaí chun ríomhphoist a phróiseáil.
- Iarratas uathoibríoch teastais: déantar teastais TLS do dhomhain a fhíorú, a stóráil agus a seoladh go láraithe, rud a shimplíonn oibríocht HTTPS il-domhain.
- Réiteach ainmneacha domhain údarásach: tá seirbhís réitigh ainmneacha domhain údarásach UDP/TCP ionsuite ann; i gcomhar leis an mbunachar sonraí agus an stóráil oibiachtaí, críochnaítear óstáil suíomh in aon áit amháin.

### Sraith rialachais il-ionónach

Cuimsíonn sásra aonfhoirmeach il-ionónach gach prótacal, rud a ligeann d'orgánaíochtaí ollmhóra an clúster céanna a roinnt go sábháilte.

- Scaradh éadrom:

  Scarfar spásanna sonraí agus ceadanna de réir eagraíochta agus bunachair sonraí; ní ghlacann eagraíochtaí neamhghníomhacha beagnach aon snáithín seasta ná cuimhne.

- Teorainneacha ama agus cótaí:

  Tacaíonn sé le teorainneacha ama ceithre leibhéal — eagraíocht, bunachar sonraí, ról agus seisiún — agus cuireann sé srian aonfhoirmeach ar chótaí acmhainní PostgreSQL agus S3.

- Tomhas fíor-ama:

  Déantar úsáid ríomhaireachta, léite/scríobha agus stórála a chomhaireamh go leanúnach de réir eagraíochta, rud a fhágann gur furasta é a nascadh go díreach le táille agus le roinnt costais.

### Conas a chomhtháthaítear na sraitheanna

Ní chiallaíonn sraitheáil go gcaithfear microseirbhísí iolracha a sheoladh ar ais agus ar aghaidh. Comhtháthaíonn AnyDB na cumais uile ina n-iomlán trí dhá shásra.

- Nascadh díreach sa phróiseas céanna agus aistriú trédhearcach idir nód:

  Nuair a chuirtear chun feidhme ar aon aonad amháin é, glaotar gach sraith go díreach laistigh den phróiseas céanna, gan costas seicheamhaithe líonra.

  Nuair a roinntear é ar roinnt meaisíní, athraíonn an chomhéadan céanna go huathoibríoch go glaocha líonra QUIC idir nód (gan criptiú mar rogha réamhshocraithe ar an líonra inmheánach + CRC32C chun costas a laghdú; criptiú agus fíorú TLS dhá-threo ar an líonra poiblí), agus fanann an loighic uachtarach gan athrú.

- Gearradh de réir mar is gá agus eagrú ról ar bhealach treorach:

  Tacaíonn an freastalaí le modúil a ghearradh ag an am comhpháirte de réir mar is gá; ag an am rith, ní gá ach an comhad `.nt` comhfhreagrach a chur sa chomhadlann socrúcháin chun ról an mheaisín áitiúil a chinneadh.

  Is féidir an íomhá chéanna a úsáid chun nód aonair ilchumhachta a thosú, nó é a roinnt ina nód stórála glan, nód fianaise comhthoil, nód comhcheangail cúlaigh nó gateway prótacal gan staid.

## Buntáistí ailtireachta

### Micreabhunachair ardlánais agus costas neamhghníomhaigh thar a bheith íseal

- Toinn bhunaidh thar a bheith íseal in aghaidh an chroí:

  Tá an bunleibhéal bunaithe ar an rithchlár aon-snáithíne in aghaidh an chroí a fhorbairtíomar féin [hio](https://atomgit.com/anydb/hio); níl níos mó ná 64 KB de chuimhne seasta in aghaidh an chroí, agus déantar sceidealú gan ghlasáil laistigh den chroí.

  I gcomparáid ar 11 fíor-mheaisín ilardánach agus 103 scéal bainimhéadrachta, bhí sé ×1.4 níos tapa ar an meán ná rithchláir asionadaigh Rust coitianta.

- Beagnach gan chuimhne a ghlacadh ag ceanglaí neamhghníomhacha ollmhóra:

  Ar Linux, ní ghlacann 20,000 ceangal TCP neamhghníomhach ach 311.2 KiB de chuimhne huilleán i dtástáil, is é sin 15 bít in aghaidh gach ceangail (féach [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Téann seisiúin a bhíonn neamhghníomhach ar feadh tréimhse fhada i codladh tirim go huathoibríoch, agus aisíocann siad an chuimhne fhísiciúil neamhghníomhach leis an gcóras oibriúcháin.

- Gan próisis sheasta ag micreabhunachair neamhghníomhacha:

  Scarfar eagraíochtaí agus bunachair sonraí go héadrom laistigh den spás eochair aonfhoirmeach; ní dháiltear próisis ar leith ná loinnirí cuimhne seasta do bhunachair neamhghníomhacha, rud a ligeann do aon aonad amháin líon ollmhór bunachar codlata a iompar.

### Laghdú mór ar chostais stórála

- Cód ceartaigh i gcomhar le comhbhrú trédhearcach:

  Sábhalaíonn cód ceartaigh 50% go 58% nó níos mó de fhost diosca i gcomparáid le trí chóipe traidisiúnta ar dtús, agus ansin cuireann sé comhbhrú sraitheach trédhearcach `mzstd` agus LZ4 leis; is féidir an fíor-úsáid diosca do shonraí struchtúrtha agus téacsúla a laghdú go ceathrú cuid go hochtú cuid de na trí chóipe neamhbhrúite traidisiúnta.

- Gan táillí stórála oibiachtaí scamaill sheachtracha:

  Stóráiltear na sonraí go díreach ar dhioscaí féiniúla, rud a chuireann deireadh le táillí iarratais agus táillí srutha amach stórála oibiachtaí scamaill cheannaithe go seachtrach.

### Teorainn bunachair aonair a shárú agus leathnú go réidh go cothrománach

- Tús thar a bheith éadrom, gan aistriú bunachair nuair a mhéadaíonn an tráchta:

  Murab ionann agus réiteach aon bhunachair atá teoranta ag 10 GB agus ag pointe amháin scríbhneoireachta, tá bunleibhéal AnyDB bunaithe go nádúrtha ar stóráil scarrtha dháilte.

  Nuair a mhéadaíonn an tráchta go tobann, leathnaíonn micreabhunachair a chruthaítear go héasca go huathoibríoch thar scarradh agus thar nód, gan gá le stopadh chun iad a roinnt ná le haistriú idir rithchláir.

- Scaradh idir comhcheangal cúlaigh agus cuardach ar líne:

  Is féidir comhcheangal agus athchúrsáil sonraí atá trom ar an diosca a scaradh agus a rith ar mheaisín saor-chostais ar leith, rud a choinníonn moill na gcuardaigh cobhsaí faoi chomhuaineacht ard.

### Aon bhonn amháin a chlúdaíonn an stack iomlán, ag laghdú costais oibríochta

- Deireadh le córas a thógáil as seirbhísí seachtracha iolracha:

  Iompraíonn íomhá amháin go comhchuibheasach bunachar sonraí (lena n-áirítear cuardach veicteora agus cuardach téacs iomlán), stóráil oibiachtaí S3, chomh maith le réiteach ainmneacha domhain, iarratas uathoibríoch teastais, ríomhphost, úllmhóireachtaí sceidealaithe agus rithchlár gníomhartha gan fhreastalaí, agus iad go léir á gcur i bhfeidhm de réir mar is gá.

  Ní gá ailtireachtaí a chumrú arís agus arís eatarthu idir dosaen seirbhís scamaill sheachtracha; is féidir údarú, teorainneacha agus athghabháil aon-bhrioscáin a bhainistiú go comhchuibheasach timpeall ar eagraíocht amháin.

- Cosaint dhúchasach agus tomhas de réir úsáide:

  Clúdaíonn rialuithe ama ceithre leibhéal, cótaí acmhainní agus tomhas úsáide fíor-ama gach prótacal; cuireann siad cosc ar thascanna as smacht agus fágann siad gur furasta táille a dhéanamh go díreach de réir an fhiachta iompair.

## Treoir forbartha ar aon aonad amháin

Foilsítear an íomhá oifigiúil ar [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), agus tá leaganacha Linux AMD64 agus ARM64 ar fáil; tá sí bunaithe ar `distroless` gan phreavilégí.

Tá an freastalaí `anydbd`, an cliant `anydb` agus socrú réamhshocraithe aon-nóid ionsuite san íomhá; nuair a thosaítear í, cuirtear stóráil oibiachtaí, PostgreSQL, gateway S3 agus comhéadan bainistíochta agus monatóireachta i bhfeidhm láithreach.

### Tosú le haon chumhánd amháin

Tarraing an íomhá agus tosú sampla aon-nóid a bhfuil tomlachán buan aige; cuir do phasfhocal in áit an phasfhocail réamhshocraithe:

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

Seo a leanas na portáin áitiúla atá nochttha mar rogha réamhshocraithe:

- `127.0.0.1:5432`: iontráil do phrótacal PostgreSQL; is é `anydb` an t-ainm úsáideora agus an t-ainm bunachair mar rogha réamhshocraithe.
- `127.0.0.1:9000`: iontráil do stóráil oibiachtaí S3; tá fiosrú comhartha SigV4 ar siúl mar rogha réamhshocraithe.
- `127.0.0.1:9187`: iontráil bainistíochta oibríochta; cuireann sí ar fáil `/livez` le haghaidh tástáil maireachtála, `/healthz` le haghaidh tástáil réidhe agus `/metrics` le haghaidh méadrachtaí monatóireachta.

Más mian leat sonraí a nascadh go díreach le comhadlann ar an meaisín óstach, moltar `--user` a chur isteach atá comhionann leis an úsáideoir reatha, chun easpa cead scríbhneoireachta i gcoimeádán gan phreavilégí (UID réamhshocraithe `65532`) a sheachaint:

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

### Staid sláinte an nóid a sheiceáil

Deimhnigh go bhfuil an nód réidh agus féach ar aschur na dtáscairí:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Is féidir freisin an t-ordú diagnóiseach atá ionsuite san íomhá a rith go díreach chun stac prótacail PostgreSQL a sheiceáil:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Ceangail leis an mbunachar sonraí agus deimhnigh an stóráil sheasta

Tá cliant `anydb` ionsuite san íomhá; fiú mura bhfuil `psql` suiteáilte ar an t-óstach, is féidir táblaí a chruthú agus fiosrúcháin a dhéanamh go díreach:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Má tá `psql` nó tiománaí PostgreSQL i gceann ar bith de theangacha suiteáilte ar an ríomhaire áitiúil, ceangail go díreach ar bhealach caighdeánach:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Atosaigh an coimeádán agus deimhnigh gur stóráladh na sonraí go seasta i stóráil chonairí oibiachta an tsraithe íochtaigh:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Bain triail as bainistíocht il-eagraíochta agus geata S3

Cruthaigh eagraíocht leis an gcliant ionsuite agus féach ar liosta na n-eagraíochtaí:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Seiceáil port geata S3 an nód céanna. Nuair a rochtantar an cosán fréimhe go hanamach, cuirfear `403 AccessDenied` ar ais de réir shonraíochta S3, rud a léiríonn go bhfuil an slabhra deimhnithe i bhfeidhm:

```sh
curl -i http://127.0.0.1:9000/
```

Tar éis eochair rochtana a eisiúint don eagraíocht, is féidir pointe deiridh aon SDK nó uirlis líne-ordaithe atá comhoiriúnach le S3 a threorú chuig `http://127.0.0.1:9000` chun oibiachtaí a léamh agus a scríobh laistigh den chomhpháirt céanna.

### Bain úsáid as Compose chun timpeallacht forbartha áitiúil a eagrú

Le haghaidh forbairt fhadtéarmach áitiúil, moltar `compose.yaml` a úsáid chun pasfhocail, toirteanna sonraí agus seiceálacha sláinte a bhainistiú:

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

Tosaigh agus fan go dtí go n-éireoidh leis an seiceáil sláinte:

```sh
docker compose up -d --wait
docker compose ps
```

Má theastaíonn eagrú aon-chliceáil le comhéadan gréasáin gan pasfhocal (pgAdmin 4, DbGate, etc.) nó timpeallacht chomhthomhaise PostgreSQL dúchasach, is féidir [stór leaganaithe coimeádán](https://github.com/anydb-run/docker) neamhspleách a úsáid go díreach (íomhá in-áitiúil: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Treoir leaganaithe gréasáin

Chun dul ó nód aonair go gréasán, ní gá an íomhá a athrú ná comhpháirteanna comhordaithe seachtracha a thabhairt isteach.

Ní gá ach treoraíl chumraíochta [NestedText](https://nestedtext.org/) a ullmhú do gach t-óstach agus í a fheistiú chuig `/etc/anydb` chun gréasán ard-ardmhíniúil trí nóid a thionscnamh, nó é a dhíghabháil ina ailtireacht stórála agus ríomhaireachta ar leithligh.

### Pleanáil portanna agus líonra

Seachas na portanna seachtracha (`5432`, `9000`, `9187`), glacfaidh cumarsáid QUIC idir nóid trí phort UDP leantúla a thosaíonn ag `peer_listen` (beartaithe `9200` go `9202`).

Sula ndéantar an leaganacht, ceadnaigh an grúpa portanna UDP seo i bhfirewall líonra inmheánach an ghréasáin.

### Cás 1: Gréasán ard-ardmhíniúil siméadrach trí nóid

Glactar leis gur `10.0.0.1` (nód 1), `10.0.0.2` (nód 2) agus `10.0.0.3` (nód 3) iad na trí t-óstach inmheánacha, agus go gcruthóidh siad le chéile comhthoil fhianaise trí cháipíní agus iasca oibiachtaí cód ceartaithe `2+1`, in aghaidh titim nód amháin gan sonraí ná seirbhís a chailleadh.

Ar nód 1, cruthaigh an treoraíl chumraíochta `./conf` agus scríobh na ceithre chomhad seo a leanas:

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

Ar nód 2 agus nód 3, úsáid an treoraíl chéanna, ach athraigh `node_id` agus `peer_listen` in `node.nt` go `2` / `10.0.0.2:9200` agus `3` / `10.0.0.3:9200` faoi seach.

Feistigh na treoraíl áitiúla cumraíochta agus sonraí ar na trí t-óstach faoi seach, agus tosaithe na gcoimeádán i mód líonra an t-óstach:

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

Tar éis na trí nóid go léir a thosú, deimhnigh stádas réidh na dtrí nóid agus ballraíocht comhthoil na bhfianaise:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Nuair a scríobhtar sonraí chuig port `5432` nó `9000` aon nód, déanfar stóráil sheasta idir nóid go huathoibríoch trí rútaireacht roinne agus an tsraith oibiachta; is leor do thaobh an ghno a chur load-balancer céim cheathair ghinearalta os a chionn chun pointe iontrála aonair a sholáthar go seachtrach.

### Cás 2: Díchur de réir ról ina ghréasán stórála agus ríomhaireachta ar leithligh

Nuair a leanann toradh an ghno ag méadú, is féidir an stóráil le staid agus pointí iontrála ríomhaireachta gan staid a leagan amach ar leith, agus gach sraith a leathnú agus a laghdú go neamhspleách.

- Geata prótacail neamhspleách gan staid (mar shampla nód 4 `10.0.0.4`):

  In `node.nt`, múch an stóráil áitiúil agus an comhthoil, agus coinneáil liosta rútaireachta chuig an ngréasán cúil amháin; sa treoraíl chumraíochta, cuir `pg.nt` nó `s3.nt` amháin.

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

- Nód neamhspleách comhbhrúcháin asiontrach:

  Ar mheaisín íseaglachoiste, cumraigh `compact.nt` agus reathaigh `anydbd --roles compact` nó an próiseas cónaithe neamhspleách `anydb-compactd`.

  Bain comhtháthú LSM agus bailiú bruscair as na nóid fiosrúcháin ar líne.

- Neaslaghdú TLS dhá-threo idir ionaid:

  Nuair a chumarsáideann nóid thar an idirlíon poiblí, ní mór `peer_ca_cert`, `peer_cert` agus `peer_key` iomlána a chumrú i rannán `tls` de `node.nt` chun deimhniú agus criptiú dhá-threo QUIC idir nóid a ghníomhachtú.

- Scríobh díreach NVMe fola ar Linux:

  Ar nóid stórála táirgeachta, is féidir bealaí feistí bloic fola a shainiú in `nvme_li` de `obj.nt`.

  Le haghaidh tosaithe arís diosca fola fholamh, ní mór dearbhú feistí a dhéanamh go sainráite trí `--roles obj --init-raw-cluster <32-bit hexadecimal cluster identifier> --init-raw-device <main_device:secondary_device:bytes>`, chun scríobh dearmadta ar dhiosca córais a sheachaint.

### Réamhfhéachaint ar mhíreanna cumraíochta

Míniú ar réimsí coitianta `node.nt`:

- `node_id`: uimhir nód uathúil laistigh den ghréasán.
- `worker_core_cnt`: líon na gcroí oibre; nascfaidh an córas ciorcad imeachta neamhspleách le gach croí oibre agus coinníonn sé croí bonneagair bhreise chun bailiú cúlfhoirnéis agus sruthanna athraithe a láimhseáil.
- `pin_cpu_li`: liosta roghnach croí CPU le ceangal (mar shampla `1,2,3,4`), le haghaidh scaradh idir croí i dtimpeallachtaí táirgeachta.
- `keyspace_prefix`: réimse loighciúil roinnte ag na hinneall go léir.
- `data_dir`: bealach áitiúil chun conairí oibiachta agus mheitashonraí treoraíl a stóráil ar dhiosca.
- `admin_listen`: seoladh éisteachta do sheiceálacha sláinte, táscairí monatóireachta agus comhéadan bainistíochta.
- `peer_listen`: seoladh éisteachta do chainéal inmheánach QUIC idir nóid.
- `consensus`: aithníoitheoir an ghréasáin `cluster_id`, ballraíocht comhthoil `consensus_peer_li`, seoltaí síolta `seed_li`, liosta fianaise `witness_li` agus líon tosaigh na ngabhál `shard_count`.
- `tls`: cumraíocht sábháilteachta iompra eadaigh idir cliant agus nóid, lena n-áirítear `mode` (`disabled`, `allow`, `require`), `cert`, `key`, ina theannta sin `peer_ca_cert`, `peer_cert` agus `peer_key` le haghaidh deimhniú dhá-threo idir nóid.
- Comhaid ról roghnacha: is féidir `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` agus `mail.nt` a chur leis nó a bhaint de réir mar is gá sa treoraíl chéanna.

## Tógáil ón gcód foinse

Má theastaíonn méid an bhainéir a ghearradh de réir ról nó páirt a ghlacadh i bhforbairt an chroí, is féidir é a thionscnamh agus a chompíláil i bhfearadh an phríomhstórais:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Samplaí tógála neamhspleácha de réir chomhcheangail ról:

```sh
# Tóg bunús stórála amháin (oibiachtaí, luach-eochair, comhthoil agus comhbhrú)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Tóg PostgreSQL agus geata S3 amháin
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Seiceáil spáis oibre an monairpháirc, tástálacha a rith de réir mhoduile, agus tuairiscíocht tógála as líne, féach [Tógáil agus Tástáil an Monairpháirc](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Cónaidim ghaolmhara agus léitheoireacht bhreise

- [Íomhánna oifigiúla Docker Hub](https://hub.docker.com/r/anydb/anydb): íomhánna réamhthógtha do dhá ailtireacht — Linux AMD64 agus ARM64.
- [Eagrú coimeád agus timpeallacht forbartha aon-chliceáil](https://github.com/anydb-run/docker): eagrú forbartha aon-inneall agus dhá stór, timpeallacht chomparáide PostgreSQL dhúchasach agus comhéadan gréasáin.
- [Sraith tástála chomhoiriúnachta](https://atomgit.com/anydb/compat): fíordheimhniú comhoiriúnachta ceann-go-cheann do thiománaithe fíor agus feidhmchláir foinse oscailte.
- [Spás oibre meastóireachta feidhmíochta](https://atomgit.com/anydb/bench): tástálacha bunlíne YCSB, TPC-H agus ualach measctha stórála oibiachtaí.
