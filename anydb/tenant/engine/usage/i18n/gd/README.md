# anydb_usage

Sgrìobh ùine CPU agus atharrachaidhean stòraidh eadar eagrainnean eadar-dhealaichte gu TiKV gu batcha. Bidh iarraidhean aghaidh a' cur an àrdachadh ris a' chiùb ionadail a-mhàin. Bidh seirbheisean PostgreSQL agus Valkey a' cleachdadh `UsageReceiver::into_metered`, ag sgrìobhadh mion-fhiosrachadh cunntais agus adhartas cur-a-steach a-mhàin. Tha comharraichean diagnostach mar chleachdadh rola log-a-steadh, trafaic lìonraidh, àireamhan leugh/sgrìobh air an cumail ann an sealladh cuimhne an taobh riaghlaidh.

## Cruinneachadh CPU a rèir chleachdaiche

Cruinnich sioganasan CPU chrè fìor a rèir eagrann, inneal, eiseimpleach dàta-bhùith, uair UTC agus aonaid chleachdaiche dàta-bhùith. Nuair a bhios iomadh ceangal, rola agus nod a' cleachdadh an aon aonaid chleachdaiche, cuiridh iad an co-chruinneachadh. Bidh an aon aonaid ann an eagrann, inneal no eiseimpleach dàta-bhùith eile neo-eisimeileach. Thèid iarraidhean gun aonaid chleachdaiche air an ceangal a chur air an t-siostam leithid. Chan eil iarraidhean siostam is dàta-bhùith riaghlaidh sònraichte air an cunntas.

Bidh `TiKvUsageStore::cpu_usage` a' leughadh raon uaire slàn aon dhàta-bhùith le `UsagePeriod`, a' toirt a-steach an t-seòladh, a' cur an deireadh a-mach. Le aon leughadh eadar-ùrlar earrainn, gheibhear na sioganasan cruinnichte airson gach cleachdaiche; tha `None` ann an luath a' tilleadh a' ciallachadh chleachdadh neo-chomharrach. Is e suim gach mion-fhiosrachaidh aonaid as cumhachd, gun stòradh no cosg a bharrachd airson an dàta-bhùith gu lèir. Chan eil iomlaid aonadan ach aig an àm a' bhualadh; tha dà aithris de 500 nanosecan gach tè a' toirt 1 mhicrosecond ann an suim.

Is e eadar-aghaidhean sgrùdadh ìosal a th' ann an `cpu_usage`, `storage_usage` agus `database_usage`, a' cleachdadh an raon a bha an neach-gairm a' toirt seachad. Bidh cunntas a' sgaoileadh a' cleachdadh `confirmed_usage`, agus a' dearbhadh adhartas cunbhalach aig an aon àm.

## Cothromachadh dàta-bhùith iomlan

Bidh `TiKvUsageStore::database_usage` a' leughadh CPU agus cumas bho aon dhealbh-fhìne TiKV. Chan eil CPU a' leughadh ach an raon shònraichte. Bidh cumas a' leughadh eachdraidh atharrachaidh an dàta-bhùith le glèidheadair agus uair a-thì, a' cleachdadh atharrachadh glan mus tèid an t-ùine fosglaidh gus cothrom a lorg. Air eadar duilleagan, chan eil ach staid àireamhaig an glèidheadair is lughdan chleachdaiche air an cruinneachadh air an cumail.

Mar eisimpleir, chaidh 24 bheite a sgrìobhadh sa mhìos roimhe, gun obrachadh sam bith air an chiad latha sa mhìos, ach tha 24 bheite·latha ann fhathast airson a' mhòrainn. Nuair a thathar a' leughadh sa chùl-raon, thèid an ùine sin a chunntadh air ais, chan eil feum air clàran uair-a-thì airson dàta-bhùith stèidhichte. Tha atharrachaidhean eachdraidheil cuideachd air an cleachdadh gus cothrom fosglaidh a lorg, feumaidh iad a bhith air an cumail slàn mus tèid clàran còmhdhail a chur an gnìomh.

Tha an luath a' tilleadh a' sgaradh `Share` le aonaid chleachdaiche. Bidh CPU a' buntainn ris an neach-urram, bidh cumas a' buntainn ris an neach-glèidh. Thèid nithean neo-chomharrach a chur air an t-siostam leithid. Chan eil leughadh cleachdaidh air a sgrìobhadh gu TiKV; barrachd atharrachaidhean eachdraidheil, barrachd leughaidean a dh'fheumar airson ath-àireamhachadh.

## Ùrachadh

- Tha `UsageCollector::flush_in` a' tilleadh an ùine gu an ath chur-a-steach. Nuair a tha an neach-sgrìobhaidh clàraichte saor, chan eil e ach a' feitheamh ris an ath-uair UTC, gun timer sònraichte a thòiseachadh airson gach eagrann. Bidh a h-uile eagrann den aon chruinneadaire a' roinn aon chùis.
- Tha mion-fhiosrachadh agus adhartas sgrìobhaidh PostgreSQL aig `<prefix>_pg`, agus Valkey aig `<prefix>_valkey`. Tha atharrachaidhean gach àite-ùrlar earrainn a' tèarrachadh le aonaid, air an cur a-steach ann an blocaichean. Nuair a thathar a' feuchadh a-rithist air batcha chur a-steach, thèid blocaichean deiridheil a chur thar. Bidh eadar-ama atharrachaidh a' gabhail an luath as lugha eadar ùine shonraichte agus 5 diogan, gun fheum a bhith a' feitheamh air iarraidhean ùra.
- Ann an stèidheachadh measgaichte, bidh PostgreSQL agus Valkey gach aca a' cruinneachadh cleachdadh bho gach crè-obraiche. Tha iad a' roinn sealladh taobh riaghlaidh ach a' clàradh adhartas cur-a-steach gu neo-eisimeileach. Chan eil sealladh riaghlaidh ach airson seallaidh, chan urrainn dha a bhith air a chur an cunntas a-rithist.

Nuair a tha an ciùb làn, bidh PostgreSQL a' feuchadh a-rithist mus tèid an ath-thomhas. Ma tha e làn fhathast, thèid aithrisean ùra a dhìon, gus bith a' seachnadh gun aite gabh neach-gairm leataichte a bhith a' feitheamh ris fhèin a bhith a' fuasgladh a' chiùib san aon dhle. Nuair a bhios Valkey a' sgaradh naidhneamh no dàta-bhùith, cumaidh e an comharra seoilleach, a' feitheamh gus am bi àite anns a' chiùb mus tèid a lìbhrigeadh. Chan eil ùine a' feitheamh air a chunntamh ann an CPU. Nuair a dh'fhaillig cunbhalachd agus bidh mion-fhiosrachadh CPU feitheamhach a' ruighinn a' chuing, seachnaidh an cruinneadaire a bhith a' gabhail dàta ùr bhon chiùb, a' cur a-steach a-rithist le a mbatcha tùsail. Nuair a thèid PostgreSQL a dhùnadh, cleachdaidh e `finish_input` gus an dàta fàgailte sa chiùb a ghabhail, an uair sin an batcha mu dheireadh a chur a-steach. Chan urrainn do atharrachadh batcha ach clàran a bheir buaidh fhathast a phròiseas, chan eil e comasach dàta cuimhne nach eil air a chur a-steach mus do dh'fhuair an t-èist an-còmhla a lorg.

## Sgrìobh cumas stòraidh aig a bheil atharrachadh a-mhàin

Bidh gach pròiseas a' cruinneachadh atharrachaidhean cumais ionadail gu neo-eisimeileach. Bidh CPU a' cur a-steach gu batcha gach mionaid sa chleachdadh. Nuair a ghèibh atharrachadh glan stòraidh 128 MB, cuiridh e a-steach air crìoch a' mhionaide. Bidh atharrachaidhean eile a' feitheamh ris an ath-uair UTC. Chan eil clàr air a chruthachadh airson dàta-bhùith gun atharrachadh. Faodaidh sguirp chunbhalach, ùrachadh soilleir agus brùthadh cumais cur-a-steach ro làimh.

## Dà-phluta ioma-nod

Chan eil dà-phluta ach airson atharrachadh san aon batcha. Bidh dà nod gach aca a' caitheamh 5 mhilisegcan, eadhon ma tha an luach co-ionann, feumar 10 mhilisegcan a chur ann an suim. Bidh dà nod gach aca a' cur ris 80 MB, 's e gach tè sa mhaighnneachd ionadail a tha a' feitheamh ris an uair gus a chur a-steach, gun iarrtas eadar-nod a thòiseachadh gus faicinn a bheil e thar 128 MB.

Bidh dà nod gach aca a' cur ris 128 MB, bu chòir 256 MB a bhith air a chur ris ann an suim. Bidh TiKV a' leughadh adhartas cur-a-steach agus loidhnichean atharrachaidh gu batcha san aon ghnìomh, an uair sin a' sgrìobhadh gu atomach às deidh an aonachadh. Bidh atharrachadh cùis-ama a' cleachdadh an àirmean batcha tùsail a-rithist. Thèid blocaichean deiridheil a chur thar, thèid blocaichean coltachd a leughadh a-rithist. Feumaidh gach neach-sgrìobhaidh aonaid nod eadar-dhealaichte a bhith aig, agus chan eil ach aon neach-sgrìobhaidh a ghabhail atharrachadh gnìomhaireachd.

- Bidh measadh ionadail a' cleachdadh an atharrachaidh ghlan a chaidh a chur a-mach leis an seisean, air a chur ris an uair a rèir ùine cruinneachaidh. Bidh PostgreSQL a' cunntamh dàta rai gu fànar, tha e a' call meud làn luath tùsail nuair a thathar a' sguabadh àrd-ìomhaigh. Bidh Valkey a' cunntamh diofar glan airson sgrìobhadh teacsa a sgaradh a rèir an fhaid a chaidh a leughadh sa ghnothach sgrìobhaidh, bidh batcha a' cur aonaid den aon ainm a' cunntamh an luath mu dheireadh a-mhàin. Thèid cumas neo-chomharrach a chur air an t-siostam leithid. Chan urrainn atharrachaidhean a chaidh a chur an aghaidh mus do chaidh an seisean a chur a-mach a lorg.
- Nuair a gheibhear gach atharrachadh, cleachd `StorageBatch::record` gus an glèidheadair, an àm cur-a-steach, agus an àireamh bheitean mus tèid an atharrachadh agus às deidh a chur seachad. Glèidh `advance` leis an mhionaid dearbhte bho thùs, an uair sin glèidh `flush` an cruinneadaire. Airson an aon batcha atharrachaidhean, tagh aon thùs a-mhàin.
- Bidh `TiKvUsageStore::storage_usage` a' tilleadh cumas deireadh ùine agus milisegcan-beite cruinnichte stèidhichte air cumas fosglaidh agus raon uaire cruinnichte dearbhte. Bidh an iarrtas a' cur thar ùine stèidhichte, a' cunntamh gu dìreach le cothrom agus eadar-ama. Às deidh 100 MB a chur ris agus a' glanadh h-uair sa cheàrnaig, ma tha an dà atharrachadh air a chur a-mach, cunntaich 50 MB·uair.

## Dearbhadh a bheil an dàta cruinnichte

Bidh gach nod de gach inneal a' cleachdadh aon loidhne adhartais cur-a-steach a-rithist. Nuair a thòisich an t-seirbheis, glèidh `register_writer` gus an deuchainn pròiseis seo a chlàradh le TiKV. Gabhaidh crè-obraiche iarraidhean gnìomhaireachd às deidh an clàraidh a bhith crìochnaichte. Bidh àireamhan batcha a' meudachadh gu sònraichte airson gach àite-ùrlar earrainn, chan eil ath-aodach a' gabhail còrr air àirde pròiseas innealan eile. Fosgail na cùisean sgaoileadh giling, feumaidh gach neach-sgrìobhaidh a tha a' ruith aig an aon àm aonaid nod eadar-dhealaichte.

Aig gach uair, bidh `flush_metered` a' pròiseasadh dàta anns a' chiùb a' chiad rud, chan eil adhartas air a h-ùrachadh ach às deidh gach bloc a chur a-steach. Eadhon ma chaill am nod seo cleachdadh, chan eil ach an loidhne seo air a h-ùrachadh. Bidh an cruinneadaire a' dearbhadh leis an t-àrdachadh a chaidh a lìbhrigeadh. Bidh CPU a chaidh a lìbhrigeadh às deidh cunntas dùinte air a chur ris an uair nach eil dùinte fhathast, bidh measadh cumais air a chur a-steach aig ùine cruinneachaidh. Chan urrainn atharrachaidhean nach eil air an lìbhrigeadh no air an cur an aghaidh a bhith air an lorg.

Bidh `source_progress` a' tilleadh aonaid nod is staid. Is e uair an luath cùis nach eil a-staigh san raon dearbhte.

- Ciallach `Starting` gu bheil aonaid nod clàraichte, agus gu bheil e a' dearbhadh ùine dearbhaidh gach nod den inneal seo. Chan fhaighear cleachdadh a sgrìobhadh an àite seo. Ma dh'fhaillig an dearbhadh, faodar an aon aonaid nod a chleachdadh a-rithist, chan eil beinne a' nochdadh àn aon rud.
- Ciallach `Active` gu bheil sgrìobhadh cheadaichte. Às deidh do nod a bhith a' sgaradh, stad am pròiseas aig an t-àite mu dheireannach dearbhte.
- Tha `Closed` a' ciallachadh gu bheil stàilidh dearbhaidh air a chrìochnachadh. Nuair a tha fo-ghrìothan ann fhathast, chan fheum feitheamh ri nothan air an dùnadh. Nuair a thèid uile a dhùnadh, faodar na deireadh phuingean a dhearbhadh a leughadh as motha.
- Tha `Gap` a' ciallachadh gabhail thar àbhaisteach, stàilidh gun fhalamhachadh, no chall còrd-àirde. Faighear cruinneachadh a leanadh, agus cha bhi toirt air a-rìr a' cur a' bheàrn a-mach gu fèin-obrachail.
- Tha `Unknown` a' ciallachadh gu bheil fo-ghrìothan gun chlàradh ann. Nuair nach eil eachdraidh chlàraidh sam bith ann no an toiseach neo-aithnichte, ghearrtear dearbhadh.

Tha `confirmed_usage` a' leughadh uile nothan an einninn sin agus caitheamh stòr aonair ann an glèidheadh TiKV aon. Ghabhail an t-àm dearbhaidh bhon luach as lugha eadar nothan gnìomhach agus nothan a chaidh a chall. Chan urrainn do nothan clàraichte ach an t-àm a chrìochnachadh, chan urrainn caitheamh neoni a dhearbhadh gu sònraichte. Beàrn aig aon nodh a' cur a-mach seataichean nas fhaide air adhart aig gach eagarraich air an einninn sin. A' toirt sùil air àireamh an nodh, an t-àm agus mionaidean tùsail an toiseach, a' cumail pròiseas dearbhaidh, a' cur seataichean bho na tracasan buaidhte. Cha deach e a chur air aghaidh eadar deuchainn beàirnean agus ath-dhearbhadh.

Chaidh foirmat dà-uid eadar-obrachaidh a atharrachadh sa chùis seo. Tha an t-arcach eadar-obrachaidh a' cleachdadh àite-uchd-deuchainn falamh. Bhiodh leughadh foirmat seann a' toirt mearachd, chan urrainn loidhnichean pròise a sguabadh air falbh gu dìreach agus na seataichean seann ath-atharrachadh.

Dàta taic-inntinn gun dearbhadh, cruinneachadh cunntach an t-ocais aonair aig iomadh nodh, agus ath-atharrachadh àireamh a bheachd air ath-thòiseachadh uile feumalachd mion-sgrùdadh. Cha bhi dàta tuairim a' pàigheadh gu dìreach.

## Eisimpleir leughaidh

Tha `examples/read_cpu.rs` a' sealltainn leughadh cùil-mhìn air earrann dhearbhte. Tha an eisimplear a' leughadh àite-uchd a tha ann mu thràth a-mhàin, chan eil e a' cruthachadh stòran. Feumaidh luchd-cleachdaidh sìos an sruth a rannsachadh tro earrann cunntais a-mhàin leughaidh, gun chredas TiKV a roinn.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Tha an t-àr a' liostachd pròiseas nodh a tha a' toiseach le `source` an toiseach, an uairsin gach loidhne le àireamh neach-cleachdaidh an stòrain agus ceudmhilidean CPU gu seachdain. Tha àireamh neach-cleachdaidh neoni a' ciallachadh gun bhoiteil. Tha àireamhan uair a' toiseach bhon tùs Unix, feumaidh an t-àm dearbhaidh san eisimplear a chur an àite cùl-tairbhe fìor a chaidh a chur a-steach bhon t-fòin.
