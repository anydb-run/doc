# An srait stórála eontais

Is é an srait stórála eontais bonn buan an chórais iomláin: dearadh nód peiriúil, gan spleáchas ar sheirbhísí seachtracha le comhaontú a bhunú, stóráil bhunaithe ar chóid díobháilte agus comhbhrú traslúch leibhéil, agus tacaíocht le síneadh teasa ar líne gan staonadh.

## Comhoiriúnach le comhchian S3

- Comhéadan caighdeánach, réidh as an bhosca:

  Comhoiriúnach go hinbhuanach le comhchian S3: feadmhairí shínithe, uilith roinnte, rialú leagan, criptiú ar thaobh an aeagair, polasaí beartaithe, socruithe tras-réigiún agus glantachán uathoibríoch de réir saolré.

  Is féidir gach cliaint S3 atá ann cheana i ngach teanga agus gach uirlis a cheangal go díreach gan aon athrú a dhéanamh.

- Optamú aonairí do na n-einnte móra agus bheaga:

  Pacáiltear eintí beaga agus iad a chomhcheangal go huathoibríoch sula gscríobhtar iad, chun bhriseadh an chaighdeáin a chosc faoi mhéad mór eintí beaga; úsáideann eintí móra léamh agus scríobh sreabhach, gan an comhad iomlán a chosaint sa chach chuimhne.

  Athúsáidtear an srait eochraí-eallair dáileachta do bhaic stórála agus meiteashonraí eontais; titíonn bloic shonraí fíora go díreach ar an srait stórála eontais.

## Stóráil chód díobháilte

- Cumthaigh lúibheach de réir mhéid an ghrúpa:

  Díchúnaíonn an cód díobháilte sonraí ina `K` bhloc sonraí, ansin ríomhtar `M` bhloc seiceála – `K+M` roinn i bhfoirneacha, scartha agus stóráilte ar nóid éagsúla nó ar dhiscí gasta éagsúla.

  Cén áit a bhfuil na bloic dhíchurtha, sonraí nó seiceála, má tá níos lú ná `M` ag am céanna díobraithe, is féidir an t-ábhar bunaidh a athrú go hiomlán ó na `K` roinn a fhanann.

  Mar shampla `2+1` – 3 roinn i ngiéar, má dhíchuraítear 1, athfhorghaítear ó 2 a fhanann; `4+2` – 6 roinn i ngiéar, má dhíchuraítear 2 ag am céanna, athfhorghaítear go hiomlán iad freisin.

  Ar aon mhaisín amháin, is é scríobh díreach (`1+0`) an réamhshoc – gan aon mhúchán breise.

  Dá bhfaighéar níos mó nód sa ghrúpa, is féidir na bloic sheiceála a scaipeadh thar níos mó blocanna sonraí, agus ísliúítear costas stórála éifeachtaigh in aghaidh an aonaid.

  Grúpa beag 3 nóid: `2+1`, 1.5× spás amháin, sábhálach 50% de dhiscí i gcomparáid le trí chóip; 6 dhisc nó níos mó: `4+2`, i 1.5× spás céanna in ann 2 dhisc faillíochta a dhíoláin; 10 dhisc nó níos mó mór-grúpa: `8+2` nó `16+4`, 1.25× spás amháin, sábhálach 58% nó níos mó de dhiscí.

- Leapadh slána mall agus léamh comhpharailte:

  Leanaíonn an córas sláinte gach disc go díreach, agus leimpíonn sé slána mall nó briste go huathoibríoch nuair a aimsíonn sé iad.

  Ar leabhair, tarraingítear ó mhalartaí go comhpharailte; má bhailítear na `K` roinn, chomhdaítear na sonraí iomlána díreach, gan an freagra iomlán a mhalartú le slán amháin mall.

- Féinchóireacht cúl-fhillte agus láithreacht uathoibríoch:

  Déanann an córas séiceáil ríomhaireachta ar bhonn rialta agus déanann sé ceartú ar roinnte sonraí briste nó in easnamh.

  Nuair a bhraitear go bhfuil an-leabhair/scríobh ar líne an-bhruiseach, laghdaíonn tasc na féinchóireachta a luas go huathoibríoch agus ligfidh sé don ghnóthas an bandaleithead a úsáid gan chomórtas.

## Comhbhrú traslúch leibhéil

- Comhbhrú leibhéil te agus fuar:

  Ag an mbun-srát, tá `mzstd` (Zstandard) agus LZ4 curtha ar leith, deartha go hiomlán i Rust glan.

  Sonraí te – comhbhrú an-treolmha chun moill a choinneáil íseal; sonraí fuar – `mzstd` le cóimheas comhbhrú ard agus tacaíocht le feidhm chomhroinnte; i gcás sonraí coitianta mar tháblaí sonraí, JSON, loggáil agus téacs, féadfar 50%–75% níos mó spás a shábháil go tipiciúil.

- Leapadh uathoibríoch ar shaor ó chomhbhrú:

  Aithníonn sé go huathoibríoch formáidí atá gonta cheana (JPEG, PNG, WebP, MP4, GZIP) agus sonraí criptithe ard-entróipe; má ní féidir iad a chomhbhrú, scríobhtar iad go díreach mar atá iad ar an ndisc gan CPU a chailleadh; nuair a bhíonn tairbhe an chomhbhrú an-bheag, stóráiltear an bunfhoinse go huathoibríoch.

- Láimhseáil chomhtháthaithe chostas:

  I gcomhar le cód díobháilte agus comhbhrú traslúch, i gcomparáid le bealach coitianta aon chóip trí gan comhbhrú, is féidir folús disc do théacs agus sonraí struchtúrtha coitianta a shocrú go dtí an ceathrtán go dtí an ocht gcuid den bhunmheáchan.

## Síneadh teasa ar líne agus aschur gréasánach

- Nuashonrú baile stórála ar líne (m.sh. `2+1` go `8+2`):

  Tá `K+M` i mbaile stórála atá ann cheana gafa ar an ndisc; ní gá do scartú na ndísinn a dhíobháil agus sonraí a athrú chun síneadh a dhéanamh.

  Tar éis an ghrúpa a mhéadú ó mhéid beag, cuir na máisíní nua i mbaile nua de réir cóimheas níos mó spáis (m.sh. `8+2`). Seiceálann an córas go bhfuil gach nód nua ar líne, go bhfuil na huimhreacha dísc ag teacht le chéile, agus nach bhfuil aon chomhartha ann, agus ansin cuitear an baile go hiomlán. Gan staonadh ar aon cheann de na gcéimeanna.

  Céibhíonn gach nód ag éisteacht go leanúnach ar aghaidh le hathruithe ar an ghrúpa; nuair a chuirtear nóid nua ar líne nó a bhaintear iad, nó nuair a athraítear seolta, nuashonraítear na ceangail go huathoibríoch gan an seirbhís a athcheannap.

- Sreabhadh sonraí nua de réir meáchain:

  Is féidir meáchain scríobh a choigeartú go neamhspleách do gach baile. Nuair a chuirtear baile nua ar líne agus a mheáchan a ardú, sreabhann na sonraí nua go huathoibríoch chuig an mbaile nua spás-aontuithe. Fanann an sean-shonraí sa bhun-bhaile á lathairt go gnáthach.

- Eangú luais dréimnigh asghreamú agus aschur sábháilte an bhile stórála:

  Nuair a bhíonn an t-aschur ar bhaile `2+1` nó an mhaisín a bhaint gá, cuir meáchain an bhile stórála ar 0 chun staid dréimnigh a bhaint amach.

  Ar chúl, gluaiseoidh an sean-shonraí go huathoibríoch le leasc dréimnigh. Tacaítear le leanúint ó phointe agus le seiceáil ábhair. Nuair a athraítear an chaighdeán, scriostar na sonraí sean. Nuair a bhíonn comhscríobh ann, leimpítear go huathoibríoch. Nuair a bhíonn an gluaiseacht críochnaithe, is féidir an baile a chur in aschur nó na máisíní a chur ar ais go sábháilte.

## Comhchian comhaontaithe agus comhghuaith comhsheasmhach

- Comhaontú QuePaxa le treorú:

  Bunaithe ar [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) atá forbartha in-úsáid, rialaíonn sé baill an ghrúpa, áitiú roinnt agus malartú príomha/iseal, gan spleáchas ar ghrúpa meiteashonraí neamhspleách.

  I gcás gasta, ceannaíonn taisme aonair ar an eangú an t-ionsú; nuair a bhíonn an eangú briste nó miansonraí, athraíonn sé go huathoibríoch go dtí aon-staid, chun bhearna-dheighil a sheachaint.

- Comhghuaith comhsheasmhach MementoHash:

  Bunaithe ar [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), cuireann sé roinnte go cothrom le gach nód, gan gá le fáinne nód virthiúil mór a choinneáil.

  Nuair a chuirtear nóid nua ar líne nó a bhaintear iad, aistrítear an roinn bheag ábhartha amháin, chun mionscoilshreabhadh iomlán an ghrúpa a sheachaint de bhíonn síneadha ag déanamh.

## Comhaid áitiúla agus scríobh díreach ar dhisc ghlan Linux

Le haghaidh forbartha agus cuimsiú éadomhain, úsáidtear comhaid áitiúla go díreach, as an bhosca.

Is féidir le grúpaí táirgthe Linux dliscí glana a ghlacadh go díreach, an córas comhad a sheachaint, agus costas breise a laghdú.

## An chéad chéim eile

- [An srait bhunachair sonraí ghaolmhara](./db.md): Iarrat ar an inninne eochraí-eallaire dáileachta a thógáil os cionn stórála eontais, an chéad dhá leibhéal caca, agus an chomhtháthú PostgreSQL atá comhoiriúnach.
- [Stóráil eontais a oscailt agus a chur i gcur i láthair](../storage/provision.md): Socraigh bailte stórála agus eochracha beartaithe.
- [Léamh agus scríobh agus ceangal cliant](../storage/usage.md): Úsáid AWS CLI agus SDK chun eintí a léamh agus a scríobh.
- [Síneadh ar líne agus oibríocht](../storage/ops.md): Réamhchúram, baile nua a chur ar an gcóras, sreabhadh meáchain agus dréimniú baile stéireachta.
- [Tagairt ar ghnéithe comhaid](../deploy/config.md): Féach ar mhothú mionsonraithe ar na gnéithe i `obj.nt` agus `s3.nt`.
