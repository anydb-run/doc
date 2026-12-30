# Sreath a' bhunachd-dàta dàimheach

Os cionn sreath an stòrais oibseact, thèid bunachd-dàta dàimheach sgaoilte a thogail a tha co-chòrdail gu tùsail ri PostgreSQL, a' cothromachadh aotromachd air inneal singilte ri comas leudachaidh chòmhnard.

## Co-chòrdalachd ri PostgreSQL

- Co-chòrdalachd tùsail a thaobh phròtacalan is an eco-chiost:

  Tha e dìreach co-chòrdail ri pròtacal sreath PostgreSQL; faodar `psql` agus na dràibhearan a th' ann mar-thà ann an diofar chànanan a chleachdadh gus ceangal a dhèanamh gun chnas, gun a bhith a' còd gnìomhachais ath-sgrìobhadh.

  Tha e a' toirt taic do ghnìomhan slàn, optamachadh ceistean, atharrachadh clàran air-loidhne is lethbhreacadh loidsigeach; a bharrachd air obrachadh mar phrìomh bhunachd-dàta neo-eisimeileach, faodar fo-sgrìobhadh ri sruthan lethbhreacaidh loidsigeach bho PostgreSQL a th' ann mar-thà airson taice, sgaoileadh leughaidh-dìreach no gluasad rèidh.

- Pluganaichean togte deiseil airson cleachdadh sa bhad:

  Tha sinn air na pluganaichean PostgreSQL cumanta a leanas ath-sgrìobhadh ann an Rust agus an togail dìreach a-steach don einnsean; chan eil feum air leabharlannan dinimigeach taobh a-muigh a stàladh, agus faodar an comasachadh le bhith a' ruith `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): Stòradh vectar is lorg coltachd, airson cuimhne ginearan tuigseach is lorg semantach.
  - [pg_cron](https://github.com/citusdata/pg_cron): Gnìomhan ùineachaidh togte sa bhunachd-dàta, a' cleachdadh cànan Cron àbhaisteach gus SQL a chur an gnìomh gu cunbhalach.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Co-fhreagairt teacsa neo-shoilleir is lorg coltachd stèidhichte air thrì-phàirtean.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Gnìomhan cumanta crioptachaidh is de-chrioptachaidh, leithid hashadh, crioptachadh is geàrr-chunntasan facal-faire.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): A' gineadh UUIDan sònraichte gu h-àrd-sgoile ann an iomadh cruth àbhaisteach.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Seòrsa sreang a leigeas seachad diofar eadar litrichean mòra is beaga, air a chleachdadh gu tric airson post-d is ainmean-cleachdaiche.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): A' toirt air falbh comharran-accent bho charactaran ann an iomadh cànan gus lorg aon-ghnèitheach a dhèanamh nas fhasa.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): A' tomhas astar deasachaidh sreangan is coltachd fuaimneach.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): A' stòradh seata beag de phàirtean iuchair-luach taobh a-staigh aon cholbh.

  A bharrachd air sin, tha an t-einnsean a' toirt taic tùsail do lorg teacsa iomlan ann an Sìonais is iomadh cànan, agus tha e cuideachd a' solarachadh sreath cho-chòrdail airson leudachaidhean C tùsail, gus pluganaichean PostgreSQL taobh a-muigh a luchdadh a rèir feumalachdan.

## Einnsean iuchair-luach a tha air a thogail air stòras oibseact

- Einnsean sgaoilte airson stòras oibseact (faic [SlateDB](https://github.com/slatedb/slatedb)):

  Bidh bunachdan-dàta traidiseanta a' sgrìobhadh clàran is clàran-amais gu dìreach mar shreath de fhaidhlichean ionadail, agus mar sin tha iad cuingichte le comas inneil shingilte is àireamh nan fosglaidhean faidhle.

  A' leantainn beachd [SlateDB](https://github.com/slatedb/slatedb), tha AnyDB a' togail einnsean LSM sgaoilte dìreach os cionn sreath an stòrais oibseact: thèid sgrìobhaidhean an toiseach a chur gu log ro-sgrìobhaidh, agus às dèidh an dàta a sgrìobhadh dhan diosg, cruthaichear faidhlichean dàta òrdaichte neo-atharraichte is clàran dreach; thèid uile a stòradh ann an sreath an stòrais oibseact.

  An coimeas ri bunachdan-dàta sgaoilte traidiseanta le trì lethbhric (far a bheil an dàta air a stòradh trì tursan agus gach lethbhric air a mheasgachadh a-rithist), tha an stòradh dìreach air sreath an stòrais oibseact a' ghabhail brath gu nàdarra air còd ceartachaidh is brùthadh follaiseach, a' sàbhaladh còrr is leth de spàs air an diosg, agus a' cur às don sgudal a bharrachd ann an sgrìobhadh is cumhachd coimpiutaireachd a dh'adhbhraicheas measgachadh ioma-lethbhric.

  Cha tèil ach aon turas de mheasgachadh faidhleachan dàta is glanadh sgudail a dhèanamh sa chùl-raon; faodar a roinn cuideachd gu pròiseas neo-eisimeileach `anydb-compactd` air uidheamachd saor is a chrìochnachadh gu neo-cho-shioncronach, gun a bhith a' gabhail CPU no leud-banna diosg bho cheistean air-loidhne.

- Co-aonadh stòrais oibseact is einnsean bunachd-dàta a' toirt às cosgais ghairmean iomallach:

  Ann an ro-innleachdan cumanta "bunachd-dàta a bharrachd air stòras oibseact neòil", feumaidh gach sgrìobhadh loga no tilleadh dàta fuair a dhol tro ghairm HTTPS gu seirbheis S3 taobh a-muigh; le fuasgladh ainm-sgìre, làmh-shàibhreachadh crioptaichte, dearbhadh comharrachaidh is ath-sgaoileadh geata, bidh gairm fa leth mar as trice a' gabhail 10 gu 50 ms, agus faodaidh na h-amannan fada ruighinn 50 gu 150 ms no barrachd; a bharrachd air sin, bidh sgrìobhaidhean tric a' cruthachadh cosgaisean mòra airson gairmean eadar-aghaidh.

  Tha AnyDB a' dèanamh stòras oibseact is einnsean bunachd-dàta na aon shiostam, a' seachnadh slighe geata S3 taobh a-muigh gu tur:

  Air inneal singilte no nòd measgaichte stòrais is coimpiutaireachd, bidh an t-einnsean bunachd-dàta a' gairm sreath an stòrais oibseact taobh a-staigh a' phròiseis chéanna, gun chosgais sreathachaidh lìonraidh agus a' cleachdadh leughadh-sgrìobhadh NVMe ionadail; bidh turas a-steach is a-mach fa leth aig ìre 0.1 gu 0.5 ms.

  Ann an sgioba ioma-nòd, fiù 's nuair a thèid leughadh is sgrìobhadh thar innealan, bidh na nòdan a' cumail conaltradh dìreach tro cheanglaichean binary QUIC aotrom (air an lìonra a-staigh, thèid an cur an gnìomh gu h-àbhaisteach gun chrioptachadh le dearbhadh CRC32C; thar an eadar-lìn phoblach, thèid crioptachadh is dearbhadh TLS dà-shligheach a chur an gnìomh a rèir feumalachdan); air lìonra ionadail, bidh turas a-steach is a-mach mar as trice a' gabhail 0.5 gu 2 ms.

  A rèir tuairmse choileanta, an coimeas ri ailtireachd a bhios a' ceangal ri stòras oibseact neòil taobh a-muigh, faodar an dà phrìomh shlighe — sioncronachadh is sgrìobhadh loga gnìomhan agus tilleadh dàta fuair airson ceistean — ann an AnyDB a dhèanamh 10 gu 50 uair nas luaithe (bho dheichean de mhìleasan diogan gu fo-mhìleasan diogan no 1 gu 2 ms), agus aig an aon àm a' cur às gu tur do chosgaisean gairm gach turas aig stòras oibseact taobh a-muigh.

  Ann an deuchainn bhonkmarq YCSB le 8 chridheachan, bha meadhan-dàil ceist phuing SQL ceann-deiridh mu 0.13 ms, agus meadhan-dàil fo-chuideam measgaichte leughaidh-sgrìobhaidh mu 0.86 ms; bha an fhreagairt iomlan faisg air ìre bunachd-dàta ionadail.

## Tasgadh-còmhnaidh measgaichte dà-ìre is leughadh fuair a rèir feumalachdan

- Tasgadh-còmhnaidh measgaichte dà-ìre le cuimhne is diosg ionadail (faic [foyer](https://github.com/foyer-rs/foyer)):

  Airson comas saor is gun chrìoch stòrais oibseact a chumail còmhla ri dàil ìosal mar a bhiodh aig bunachd-dàta ionadail, tha an t-einnsean, a' leantainn [foyer](https://github.com/foyer-rs/foyer), air tasgadh-còmhnaidh measgaichte dà-ìre gun ghlas gach cridhe a chur an gnìomh.

  Tha an chiad ìre a' cleachdadh tasgadh-còmhnaidh `S3-FIFO` ann an cuimhne, agus an dàrna ìre a' cleachdadh tasgadh-còmhnaidh air diosg NVMe ionadail; le criathradair tricead, chan eilear a' cur ach blocaichean dàta teth a thathar a' ruighinn a-rithist is a-rithist dhan diosg, gus casg a chur air scanadh mòr air clàran a thachras gu h-ionadail bho bhith a' falmhachadh an tasgaidh-còmhnaidh teth.

  Thèid gairmean aon-ùine airson tilleadh dàta bho chianalas airson an aon bhloc dàta a mheasgachadh is a thoirt air falbh gu fèin-obrachail cuideachd, gus casg a chur air briseadh tasgaidh-còmhnaidh nuair a dh'fhàilligeas dàta teth.

- Leughadh fuair mionaideach a rèir feumalachdan:

  Nuair nach eil ceist fuair sa tasgadh-còmhnaidh, chan eil feum air an fhaidhle dàta gu lèir a luchdadh a-nuas.

  Airson ceistean puing, thèid an raon a tharraing gu mionaideach a rèir bloca dàta àbhaisteach 16 KB (atharraichte bho 4 KB gu 64 KB); nuair a thèilear deireadh faidhle fuair a leughadh airson a' chiad uair, thèilear an clàr-amais is an criathar a tharraing air ais còmhla ann an aon ghairm 64 KB.

  Airson scanadh raoin, thèilear blocaichean ri taobh a chèile a mheasgachadh gu fèin-obrachail gu leughadh leantainneach suas ri 1 MB, a' cothromachadh dàil tòiseachaidh fuair le toradh sreathach.

## Coimpiutaireachd gun staid is barantas seasmhachd

- An t-sreath coimpiutaireachd gun staid: faodaidh a leudachadh no lughdachadh uair sam bith, gun chuideam ma thuiteas nòd às a chèile:

  Tha an geata SQL, a tha os cionn ceanglaichean agus cur an gnìomh rannsachaidhean, gu tur gun staid: cha chum e dàta maireannach sam bith gu h-ionadail, agus faodaidh nòdan a chur ris no a thoirt air falbh a rèir trafaig uair sam bith.

  Chan eil na nòdan coimpiutaireachd iuchair-is-luach a tha a' giùlan leughadh is sgrìobhadh sgaoiltean an urra ri diosg ionadail airson dàta ùghdarrasach a chumail: chan eil an t-subbaint-ruith sgrìobhaidh san chuimhne no an tasgadh-cachaidh dà-ìre ach sreathan luathachaidh a ghabhas leigeil seachad uair sam bith; chan eil nòdan a' seirbheiseach sgaoiltean ach tro chòras eòlaiche le cunntas-àrachas.

  Ma theasaidh cumhachd gu h-èigneach bho nòd coimpiutaireachd, ma thèid a chur às, no ma thèid a thoirt far-loidhne gu dìreach, chan eil feum air càineadh làimhe no air dàta a chopaigeadh bhon diosg ionadail.

  Nuair a thig cunntas-àrachas an t-seann nòid gu crìch (15 diog mar roghainn àbhaisteach, ach faodar a chur air dòigh a rèir feumalachd), no às dèidh dha stad gu pro-ghramail agus an obair a thoirt seachad, gabhaidh nòdan eile san sgioba os làimh an sgaoilte gu fèin-obrachail: an toiseach, meudaichidh iad àireamh an linn gu h-atomach aig ìre an stòrais nithean gus bac a chur air sgrìobhaidhean le dàil a dh'fhaodadh a bhith air fhàgail leis an t-seann nòd, gus sgaradh-cinn a chasg; an uair sin leughaidh iad an liosta as ùire bhon stòras nithean agus ath-chluichidh iad logaichean nach deach a sgrìobhadh dhan diosg, agus gheibh iad an t-seirbheis air ais gu luath.

- Barantas maireannachd (gun chall-dàta sam bith airson gnothaichean air an cur a-steach):

  Feumar gach cur a-steach gnothaich ann an stòr-dàta dàimheach — ge b' e air aon sgaoilte no thar sgaoiltean — a chur tro shlighe cur a-steach buidhne cho-thè: thèid pre-logaichean sgrìobhaidh grunn gnothaichean co-shìnte a chruinneachadh ann am buidhnean, agus cha tèid dearbhadh soirbheachail an cur a-steach a chur air ais don neach-cleachdaidh gus an tèid an sgrìobhadh gu maireannach dhan ìre stòrais nithean agus gus an tèid dearbhadh fhaighinn.

  Ann an sgioba ioma-nòd, thèid logaichean a sgrìobhadh gu cùl-taice air grunn mhiachainnean aig an ìre ìosal; cho fad 's a gheibh an neach-cleachdaidh dearbhadh soirbheachais airson `COMMIT`, cha tèid an dàta a chaidh a chur a-steach a chall idir (neoni chall-dàta), eadhon ma theasaidh cumhachd bho nòd coimpiutaireachd san ath mhìlisecound; thèid gnothaichean nach deach a chur a-steach a thilleadh gu fèin-obrachail às dèidh ath-bheothachadh fheartachd.

  Cumaidh an t-einnsean iuchair-is-luach ìosal modh sgrìobhaidh buidhne asionach roghnach cuideachd, airson suidheachaidhean tasgaidh-cachaidh a ghabhas fuireach ri call-dàta thar uinneag glè ghoirid agus a tha ag iarraidh toradh-obrachaidh a' char as àirde; ge-tà, bidh gnothaichean SQL àbhaisteach a' barantachadh sgrìobhadh co-thè gu teann mar roghainn àbhaisteach.

## Cur an gnìomh gnothaichean sgaoilte

- Gun ùine-chunntas meadhanach agus snapshanan ioma-sheòrsaich:

  Chan eil AnyDB an urra ri frithealaiche meadhanach neo-eisimeileach airson ùine a chur an còrdadh, agus mar sin seachnaidh e bottleneck aon-phuing meadhanach agus an dà-shiubhal a bharrachd eadar nòdan gus stampadh-ùine fhaighinn.

  Cleachdaidh gach nòd cloc loighseach measaichte (HLC) gus stampaidhean-ùine sheòrsa a chruthachadh a tha ag èirigh gu monotonach gu h-iomlan; thèid an dàta gu lèir a chumail ann an ioma-sheòrsaichean a rèir iuchair agus stampadh-ùine, agus gheibh iarrtasan-leughaidh an snapshan iomchaidh gu dìreach, gun bacadh eadar leughadh agus sgrìobhadh.

- Subbaint-ruith sgrìobhaidh ionadail agus puingean-glèidhidh aotrom:

  Thèid atharrachaidhean a thèid a dhèanamh rè gnothach a chur ann an tasgadh-cachaidh air an t-sreath chòmhdachaidh ionadail an toiseach, gun truailleadh a dhèanamh air an stòras ìosal mus tèid an cur a-steach.

  Le `SAVEPOINT` nestichte agus tilleadh pàirtail, chan eil ach na h-iuchraichean a chaidh atharrachadh leis an fho-gnothach fhèin air an gearradh air ais; tha a' chosgais co-rèireach ri meud atharrachaidhean an fho-gnothaich, freagarrach do loidsig ghnìomhachais iom-fhillte agus làimhseachadh mearachdan.

- Slighe luath gun cho-òrdanachadh airson aon sgaoilte:

  Chan eil feum air cur a-steach dà-ìre iom-fhillte a thòiseachadh airson a' mhòr-chuid de gnothaichean aon stòr-dàta no aon sgaoilte.

  Nuair a thèid cur a-steach, ma tha gach atharrachadh taobh a-staigh an aon sgaoilte, nì an t-einnsean dearbhadh sreathach air còmhstri sgrìobhaidh agus cumhachan-roimhe taobh a-staigh an sgaoilte; thèid an cur a-steach gu h-atomach le aon sgrìobhadh co-thè dhan loga, gun chlàran staid gnothaich a bharrachd no cosgais cho-òrdanachaidh eadar nòdan.

- Cur a-steach dà-ìre a rèir feumalachd thar sgaoiltean:

  Nuair a dh'atharraicheas gnothach iomlan sgaoiltean aig an aon àm, thèid a àrdachadh gu fèin-obrachail gu cur a-steach dà-ìre a chleachdas an iuchair-phrìomh mar aon phuing cur a-steach atomach:

  A' chiad ìre (ullachadh): thèid glaodhaichean-rùn a sgrìobhadh gu maireannach (a' clàradh suidheachadh na h-iuchair-phrìomh agus an ùine-dùileachd) agus clàran fo-chur ris a h-uile sgaoilte a tha an sàs, agus thèid an cur gu maireannach aig an aon àm; ma lorgas sgaoilte sam bith còmhstri, cuiridh e stad air sa bhad agus glanaidh e na glaodhaichean-rùn.

  An dàrna ìre (cur a-steach atomach na h-iuchair-phrìomh): thèid staid cur-a-steach agus stampadh-ùine an cur a-steach a sgrìobhadh dhan sgaoilte far a bheil an iuchair-phrìomh, agus thèid an cur gu maireannach aig an aon àm. Cho luath 's a nì seo soirbheachas, bidh an gnothach sgaoilte gu lèir air a chur a-steach gu h-atomach; fiù 's ma thuiteas an nòd co-òrdanaiche às a chèile an uair sin, nì iarrtasan nas fhaide air adhart a lorgas glaodhaichean-rùn air fhàgail staid na h-iuchair-phrìomh a sgrùdadh gu fèin-obrachail, a' cur a' chur a-steach air adhart no a' glanadh glaodhaichean a tha air an ùine.

  An treas ìre (cur an gnìomh bho na sgaoiltean-taice): thèid glaodhaichean-rùn nan sgaoiltean eile a tha an sàs a thionndadh gu seòrsaichean-dàta oifigeil agus thèid na clàran-glaodha a ghlanadh aig an aon àm.

- Ìrean iomlan de eadar-dhealachadh agus glaodhan loidhne phesimisteach:

  Tha taic thùsail aige do `READ COMMITTED` àbhaisteach PostgreSQL (an roghainn àbhaisteach, a' leughadh an snapshain as ùire a chaidh a chur a-steach le gach abhardsan), `REPEATABLE READ` (eadar-dhealachadh snapshain aig ìre gnothaich), agus `SERIALIZABLE` sgaoilte (a' dearbhadh an t-seata-leughaidh agus linn a' chumha aig àm cur a-steach gus claonadh sgrìobhaidh a chasg).

  Tha taic cuideachd aige do `SELECT ... FOR UPDATE` agus `FOR SHARE` le glaodhan loidhne phesimisteach; nuair a bhios iomairt àrd airson ùrachadh air loidhnean teth, cuiridh iad ann an sreath airson glaodh, seach ath-dheuchainn fhalamh le dòigh optimisteach.

## Stòran-dàta gun chrìoch agus clàran gun chrìoch

Ann an PostgreSQL tùsail, gach uair a thèid stòr-dàta no clàr a chruthachadh, feumar pasgan ùr a dhèanamh san t-siostam-faidhle, grunn fhaidhlichean corporra a chruthachadh, agus clàran an t-siostaim a chopaigeadh; caitheas seo grunn MB de dhiosg, cuimhne maireannach chunbhalach agus fosglaidhean-faidhle, agus ma thèid deichean mhìltean a chruthachadh, cuiridh sin teannas mòr air an nòd.

Ann an AnyDB, chan eil gach eagrachadh, stòr-dàta no clàr ach na ro-ràdh àireamhach aotrom taobh a-staigh àite-iuchair aon-ghnèitheach agus òrdaichte; thèid an dàta-loidhneach uile, na clàran-amais agus clàran an t-siostaim a chumail ann an còdachadh iuchair-is-luach aon-ghnèitheach.

Chan eil cruthachadh stòran-dàta no clàran a' cruthachadh faidhlichean corporra, agus chan eil e a' toirt seachad pròiseasan neo-eisimeileach no stoc-cuimhne seasmhach: nuair a thèid eagrachadh no stòr-dàta falamh ùr a chruthachadh, cha chuir e ach mu 1 KB de mheata-dàta ris an diosg; nuair a thèid clàr falamh ùr a chruthachadh, cha chuir e ach beagan cheudan de bhait de mheata-dàta structar-clàir ris.

Thèid meata-dàta agus blocaichean-dàta a luchdadh a rèir feumalachd rè obrachaidh, agus thèid an fheadhainn nach eil gan cleachdadh a thoirt air falbh gu fèin-obrachail. Fiù 's ma tha milleanan de stòran-dàta agus clàran anns an sgioba a chruthaich gnìomhaichean agus a tha air a bhith fo chadal fad ùine mhòr, cha mhòr nach eil cosgais-cuimhne ann nuair nach eil iarrtas ann; nuair a thig iarrtas, freagairidh iad sa bhad, agus nuair a dh'èireas tomhas-gnìomhachais gu h-obann, leudaichidh an t-siostam sgaoilte ìosal aon-ghnèitheach gu còmhnard gu fèin-obrachail.

## Planaichean fad-ùine

San àm ri teachd, leudaichidh sinn taic do phròtacolan Valkey, MariaDB agus Oracle air an aon bhunait.

Chan e dìreach cur grunn stòran-dàta a-steach don aon phròiseas a th' ann; tha e ag èirigh bho dhealbhadh sgaraidh aig an ìre ìosal:

- Pròtacal agus cur an gnìomh stòrais air an sgaradh:

  Tha stòras nithean, an t-einnsean iuchair-is-luach airson gnothaichean sgaoilte, clàran-amais, rannsachadh teacsa-làn, agus planaichean agus einnseanan gnìomhachaidh rannsachaidh SQL coitcheann uile air an sgaradh bho phròtacal loidhne-sònraichte stòir-dàta sam bith.

  Gus pròtacal stòir-dàta ùr a chur a-steach, chan eil agad ach an pròtacal lìonraidh a chur an gnìomh agus an diofar chànan a ghabhail a-steach, agus faodaidh tu an t-einnsean stòrais agus gnìomhachaidh a chaidh a dhearbhadh a chleachdadh gu dìreach.

- Eadar-dhealachadh ioma-chleachdaiche agus àite-iuchair aon-ghnèitheach:

  Bho thùs, chaidh èisteachd lìonraidh, eadar-dhealachadh eagrachaidh, dearbhadh còraichean agus tomhas cleachdaidh beò a chur a-steach a rèir seòrsa einnsean; bidh pròtacalan eadar-dhealaichte a' stòradh dàta fo ro-ràdh àite-iuchair neo-eisimeileach, gun bhuaidh a thoirt air a chèile.

  Nuair a thèid iomadh pròtacal stòir-dàta a chur an gnìomh san àm ri teachd, cha bhi feum ach air an aon sgioba stòrais agus an aon siostam obrachaidh is gleidhidh, seach a bhith a' cur gach stòr-dàta air dòigh agus a' dèanamh cùl-taic air leth.

## An ath cheum

- [Àm ruith gnìomhan agus seirbheisean leudachaidh](./runtime.md): ionnsaich mu ghnìomhan gun fhrithealaiche taobh a-staigh an aon phròiseis, gnìomhan àm-stèidhichte, agus bun-structar cùl-taice làrach-lìn.
- [Cruthachadh PostgreSQL agus còraichean](../pg/provision.md): cruthaich eagrachaidhean, stòran-dàta, dreuchdan agus cuir leudachaidhean togte an gnìomh.
- [Ceangal agus cleachdadh làitheil](../pg/usage.md): cleachd `psql`, draibhearan cànan, rannsachadh vectar, gnìomhan àm-stèidhichte agus ceistean cunntais.
- [Sgioba air-loidhne](../deploy/cluster.md): cuir sgioba àrd-ruigsinneachd trì-nòd no sgioba le stòras agus coimpiutaireachd air an sgaradh an gnìomh.
