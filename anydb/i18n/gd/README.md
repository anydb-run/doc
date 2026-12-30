<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Cliog gus bunait-dàta sgapte AnyDB a dh'fheuchainn" />
    </picture>
  </a>
</p>

# AnyDB

Ann an ùine an eangailein dàimheil, tha na cleachdaichean prìomhach de dh'bhunaitichean-dàta ag atharrachadh bho dhaoine gu ginealaichean.

Aon chriathrag, aon tasg, aon chruthachadh aplacaid – cruthaichear bunaitichean-dàta suidh is seò, agus tha iad a' fàs gun sgòr.

Tha an modh ùr seo de bhunaitichean-dàta gun chrìoch a' briseadh gu dìreach troimhe chruthachd bunait-dàta traidiseanta:

- Micro-bunaitichean ann an àireamhan nach gabh dèiligeadh riutha:

  Tha bunaitichean-dàta traidiseanta a' roinn pròiseasan, cuimhne cho-roinnte is baidean ceangail a rèir instans, agus eadhon nuair a tha iad a' ruith falamh, thathar a' cleachdadh mòran chomharran chomharran.

  Face a' chruthachadh aig àm sam bith is còrd gun chrìoch, chan eil càraich no cosgaisean a' gabhail ris.

- Dùbhlanachd obrachaidh àrd:

  Mar a tha cosgais leasachaidh a' tuiteam, tha "àit-lìn le aon fhacal" a' bhith àbhaisteach.

  A bhith a' togail àrainneachd do ginealaichean is a' cur foirmleann nan eileag, tha seo a' tighinn gu bhith na chosgais obrachaidh ùr.

  Bunaitichean-dàta, stòradh raon, daimh, teisteanasan, puist-d is ghnìomhan taigh-ama, msaa msaa.

  Tasglannan de sheirbheisean a' dol dhan aghaidh a chèile, cosgais cùraim àrd.

- Leudachadh cuingealaichte:

  Tha planaichean mar [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) air an togail air SQLite is stòradh raon – ged a tha iad a' tòiseachadh aotrom, chan eil ach 10 GB mar chrìoch gach bunait, agus tha sgrìobhadh cuingealaichte gu sreath singilte.

  Aon uair 's gu bheil sruth aon aplacaid air a cruthachadh air an làimh a' leum is gu bheil dàta a' fàs gu tur, bualaidh e ris an t-sùilean àirde cruthachd còmhdach is tairbhe sa bhad.

Feumaidh an t-àm ùr cruthachd ùr.

Rinn AnyDB airson a' chùis seo, air Rust bho dhìreach o.

## Cruthachd teicnigeach

AnyDB = stòradh raon + bunait-dàta + ruith gun-fhostaire + ghnìomhan taigh-ama + seirbheiseach puist-d + iarrtas teisteanais fèin-ghluasadach + mìneachadh daimh + …

### An t-ùrachd stòraidh-raon

Is e an t-ùrachd stòraidh-raon bun-fha-leth an siostaim gu lèir. Cleachdaidh e dealbhadh nòdan co-ionann – gun urrainn seirbheisean taobh a-muigh airson co-aontachadh – a' stòradh dàta le còd-criochnachaidh is brùthadh soilleir ìre-àire, le taic do leudachadh beò gun stad seirbheise.

#### Co-chòrdalachd ri phrotocal S3

- Eadar-aghaidhean staitseach, deiseil as tìde:

  A' toirt taic gu fìor-ghnìomh ri protocal S3, le dearbhadh soidhne, urram sgainne, smachd dreach, crioptachadh an-taobh an fhostair, poileasaidhean ruigsinn, rèiteachadh tro-àrainneachd is glanadh fad-beatha fèin-ghluasadach.

  Faodar cliontaichean is uitsichean S3 anns gach cànan a chleachdadh gun atharrachadh.

- Optimization aon-ghnìomhachaidh dha raonan beaga is mòra:

  Bidh raonan beaga gan cur còmhla gu fèin-ghluasadach mus sgrìobhar, gus seòrsaichean mòra de dh'fhaidhlichean beaga a chur air falbh; bidh raonan mòra a' cleachdadh sreath-lèite le sgrìobhadh is leughadh, gun a bhith a' cur faidhle slàn ann an cuimhne.

  Bidh stullaichean is meata-dàta raon a' cur an aonais an t-ùrachd eileag-dàta sgapte, agus bidh blocaichean dàta fìor a' dol dìreach dhan t-ùrachd stòraidh-raon.

#### Stòradh le còd-criochnachaidh

- Rèiteachadh seasmhach a rèir meud an t-cnuasach:

  Scilleas còd-criochnachaidh pìos dha `K` bhloca dàta, an uair sin nì e `M` bhloca dearbhaidh, `K+M` sgain gu lèir, air an sgaoileadh gu nòdan no draibhean eadar-dhealaichte.

  Ciamar a bhith e, ma 's e bloca dàta no bloca dearbhaidh a th' ann an dainntir, fad 's nach eil barrachd na `M` sgain air an dainnreachd aig an aon àm, ghabhar `K` sgain sam bith eile a chleachdadh gus an dàta tùsail a ath-lorg gu tur.

  Mar eisimpleir, `2+1` = 3 sgain, ma bhriseas 1 sgain sam bith, ghabhar an 2 a th' air fhàgail a ath-lorg; `4+2` = 6 sgain, ma bhriseas 2 sgain sam bith aig an aon àm, ghabhar an dàta gu lèir ath-lorg.

  Sgrìobhadh dìreach aon-mheicair mar sheasamh (`1+0`), gun chomharrachd.

  Cuimhin chunn nòdan anns an t-cnuasach, 's ann as fhaide a sgaoilear blocaichean dearbhaidh thairis air blocaichean dàta, is 's ann as ìsle an cosgais stòraidh gach aonad.

  Faodar `2+1` a chleachdadh air cnuasach beag 3-nòd, a' gabhail dìreach 1.5 uair an àite, a' sàbhaladh 50% dràibhean an coimeas ri cothagan trì; faodar `4+2` a chleachdadh le 6 draibh no barrachd, a' gabhail 1.5 uair an àite agus a' gabhail 2 draibh a' briseadh aig an aon àm; faodar `8+2` no `16+4` a chleachdadh air cnuasach mòr 10-draibh no barrachd, a' gabhail dìreach 1.25 uair an àite, a' sàbhaladh 58% no barrachd dràibhean an coimeas ri cothagan trì.

- Seachd draibh mall is leughadh co-fhillteach:

  Tha an siostam a' lorg slàinte gach draibh gu beò; nuair a tha draibh mall no dùmhlach ann, gheibhear seachd e gu fèin-ghluasadach.

  Nuair a th' thu a' leughadh, bidh iad a' tarraing bho iomadh draibh aig an aon àm; aon uair 's gu bheil `K` sgain deiseil, bidh an dàta gu lèir air a phuingeadh air ais sa bhad, gun aon draibh mall a' slaodadh an fhreagairt gu lèir.

- Sealan a-muigh is seachd fèin-ghluasadach:

  Tha siostam a-muigh a' ruigsinn gu cunbhalach agus a' dìon sgain dàta dainntir no a dhìth.

  Nuair a gheibh e eolas gu bheil leughadh is sgrìobhadh air-loidhne fada, lùghdaichidh an obair-aghaidh gu fèin-ghluasadach gus àite a dhèanamh, gun a bhith a' gabhail leathad gnothachais.

#### Brùthadh soilleir ìre-àire

- Brùthadh le ìrean teth is fuar:

  Tha `mzstd` (Zstandard) is LZ4, air an dèanamh gu tur ann an Rust, co-mheasgaichte san t-sealladh fo dheas.

  Bidh dàta teth a' dol tro bhrùthadh luath gus dà-mhì a chumail; bidh dàta talmhaidh is fuar a' cleachdadh `mzstd` le co-mheas brùthaidh àrd agus a' taic ri facal-cnuimheachd; airson dàta àbhaisteach – taic ri bunaitichean-dàta, JSON, logaichean is teacsa – faodaidh 50% gu 75% a bhith a' sàbhaladh tuilleadh.

- Seachd dàta neo-bhrùthaidh gu fèin-ghluasadach:

  Tha e a' aithneachadh gu fèin-ghluasadach formaidean brùthaidh roimhe mar JPEG, PNG, WebP, MP4, GZIP is dàta crioptaichte le entropy àrd – ma cha b' urrainn a bhith air a bhruadh, sgrìobhar e air a mhàthair gun atharrachadh, gun chosgal CPU; nuair a tha buannachd brùthaidh glè bheag, bidh e a' stòradh an t-seinn tùsail gu fèin-ghluasadach.

- Lùghdachadh cosgais leathainn:

  Còd-criochnachaidh còmhla ri brùthadh soilleir, an coimeas ri plana traidiseanta troich gach triùir gun bhrùthadh, faodaidh àite dràibh airson teacsa cumanta is dàta stèidhte a bhith aig aon cheàrte no aon ochd-cheàrte den t-seann mheud.

#### Leudachadh beò air-loidhne is falbh gràiseach

- Ùrachadh pòla ùr air-loidhne (m.e. `2+1` gu `8+2`):

  Tha `K+M` a' pòla stòraidh a bha ann mu thràth glaiste air an t-sealladh, agus chan fheum leudachadh draibhean a' bhaile a sgaradh is dàta ath-obrachadh.

  Nuair a tha an t-cnuasach a' fàs nas motha, feumaidh tu na meacairean ùra a chur còmhla mar phòla ùr aig co-mheas nas fheàrr (m.e. `8+2`); aon uair 's gu bheil an siostam a' dearbhadh gu bheil gach nòd ùr air-loidhne, gu bheil an àireamh dràibhean co-ionann is nach eil co-chonglach ann, gheibhear e air-loidhne gu atomach, gun stad seirbheise tron fhaidhle gu lèir.

  Tha gach nòd a' laithneachadh gu cunbhalach air atharrachaidhean ann an topaid an t-cnuasach; nuair a tha nòdan air an cur ris no air an toirt air falbh, no nuair a thèid seòladh atharrachadh, bidh ceanglaichean gan ùrachadh gu fèin-ghluasadach gun ath-thòiseachadh seirbheise.

- Stiùir dàta ùr le cuideam:

  Faodar cuideam sgrìobhaidh gach pòla a ghearradh gu eil. Aon uair 's gu bheil an pòla ùr air-loidhne, ma thèid a chuideam a thogail, lùghdaichidh dàta ùr gu fèin-ghluasadach dhan phòla nas motha; bheidh an dàta seann a' fuireach san pòla tùsail airson leughadh mar a bha.

- Fàgail fhalamh le luathachd is aghaidh-saor sàbhailte airson pòlaichean sinns:

  Ma tha pòla seann `2+1` no meacair a' feum aghaidh-saor, cuir cuideam a' pòla aig 0 gus dol a-steach don staid fhalamhachaidh.

  Bheir an siostam a-muigh dàta seann gu fàgail anns a' phòla ùr le luathachd, a' taic ri leantainneachd brisg is dearbhadh susbaint, agus an uair sin a' sguabadh dàta a' bhaile an dèidh an in-bhallachd a ghluasad; nuair a tha sgrìobhadh co-fhillte ann, gheibhear seachd gu fèin-ghluasadach, agus aon uair 's gu bheil e falamh, faodar a' phòla a chur gu aghaidh-saor gu sàbhailte no na meacairean sinns ath-thilleadh.

#### Protocal co-aontachaidh is roth cothromach

- Co-aontachadh fàs-ghluasad QuePaxa:

  Stèidhichte air [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) (an co-dhiù againn), tha e a' riaghladh ballachdan an t-cnuasach, bhuaidh-sgaon is sgeama phrìomh-fhulang, gun urrainn cnuasach meata-dàta air leth.

  Ann an suidheachaidhean àbhaisteach, bidh aon chuairt-lùba lìonaid gu leòr airson cur-a-mach a dhearbhadh; nuair a tha lùibhiridh lìonaid no dùmhlach nòd ann, gheibhear sgeama fèin-ghluasadach gus aghaidh-ghlacadh a sheachnadh.

- Roth cothromach MementoHash:

  Stèidhichte air [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), tha sgain gan càradh gu còmhnard air gach nòd, gun feum fàinne nòd-virtual trom a chumail.

  Nuair a tha nòd air a chur ris no air a dhìon, gheibheadh am pàirt bheag a bha buaidh air an atharrachadh a-mhàin, gus aghaidh-sgaradh dàta air an lìon gu lèir a sheachnadh.

#### Pasgan ionadail is sgrìobhadh dìreach air draibh cruaidh Linux

Ann an leasachadh is cur an cèil aotrom, gheibhear sgrìobhadh is leughadh dìreach ann am pasganan ionadail – deiseil airson cleachdadh.

Faodaidh clustair cinneasachaidh Linux diosc cruaidh lom a ghabhail os làimh gu dìreach, a' seachnadh an t-siostaim fhaidhle gus cosgais a bharrachd a lùghdachadh.

### Sreath bunachd-dàta dàimheach

Os cionn sreath stòraidh oibseactan, togar bunachd-dàta dàimheach sgaoilte a tha tùsail-chomhoibhneach ri PostgreSQL, a' cothromachadh aotromachd air inneal singilte ri comas leudachaidh chòmhnard.

#### Co-chòrdail ri PostgreSQL

- Co-chòrdalachd tùsail a thaobh phròtacalan agus an eag-shiostam:

  Tha e dìreach co-chòrdail ri pròtacal loidhne PostgreSQL, agus faodar `psql` agus na dràibhearan a th' ann mar-thà ann an diofar chànanan a chleachdadh airson ceangal gun bheàrn, gun chòd gnìomhachais ath-sgrìobhadh.

  Tha e a' toirt taic do ghnìomhan iomlan, optamachadh ceistean, atharrachadh clàran air-loidhne agus lethbhreacadh loidsigeach; a bharrachd air obrachadh mar phrìomh bhunachd-dàta neo-eisimeileach, faodar fo-sgrìobhadh ri sruth lethbhreacaidh loidsigeach PostgreSQL a th' ann mar-thà airson lethbhreac, sgaoileadh leughaidh-dìle no gluasad rèidh.

- Plugs-in togte deiseil airson cleachdadh:

  Sgrìobh sinn na plugs-in PostgreSQL cumanta a leanas a-rithist ann an Rust agus chuir sinn annta dìreach a-steach don einnsean, gun fheum air leabharlannan dinimigeach taobh a-muigh a stàladh; dìreach ruith `CREATE EXTENSION` gus an comasachadh:

  - [pgvector](https://github.com/pgvector/pgvector): Stòradh vectar agus lorg coltachd, airson cuimhne gnìomhaichean tuigseach agus lorg semantach.
  - [pg_cron](https://github.com/citusdata/pg_cron): Gnothaichean ùine-stèidhichte togte sa bhunachd-dàta, a' cleachdadh cànan Cron àbhaisteach gus SQL a ruith gu cunbhalach.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Co-fhreagairt teacsa neo-shoilleir agus lorg coltachd stèidhichte air trì-chàraidean.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Gnìomhan cumanta crioptachaidh is de-chrioptachaidh, leithid hashadh, crioptachadh agus geàrr-chunntasan facal-faire.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): A' gineadh UUIDan sònraichte gu h-iomlan ann an diofar fhoirmean àbhaisteach.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Seòrsa sreang a leigeas seachad diofar chùis-litreach, air a chleachdadh gu tric airson post-d agus ainmean-cleachdaiche.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): A' toirt air falbh comharran-accent bho charactaran ioma-chànanach gus lorg aon-ghnèitheach a dhèanamh nas fhasa.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): A' tomhas astar deasachaidh agus coltachd fuaimneachaidh eadar sreangan.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): A' stòradh cruinneachaidh aotrom de chàraidhean iuchair-luach taobh a-staigh aon cholbh.

  A bharrachd air sin, tha an t-einnsean a' toirt taic thùsail do lorg teacsa iomlan ann an Sìonais agus ioma-chànanan, agus tha e cuideachd a' solarachadh sreath co-chòrdail leudachaidh C thùsail, gus plugs-in PostgreSQL taobh a-muigh a luchdadh a rèir feumalachdan.

#### Einnsean iuchair-luach air a thogail air stòradh oibseactan

- Einnsean sgaoilte airson stòraidh oibseactan (faic [SlateDB](https://github.com/slatedb/slatedb)):

  Bidh bunachdan-dàta traidiseanta a' sgrìobhadh clàran agus clàran-amais gu dìreach mar bhuidheann de fhaidhlichean ionadail, agus mar sin tha iad cuingichte le comas inneil shingilte agus àireamh nan fosglaidhean faidhle.

  A' leantainn beachd [SlateDB](https://github.com/slatedb/slatedb), togaidh AnyDB einnsean LSM sgaoilte gu dìreach os cionn sreath stòraidh oibseactan: bidh sgrìobhaidhean a' dol an toiseach gu log ro-sgrìobhte, agus an dèidh an dàta a bhith air a spùrladh chun an diosca, cruthaichear faidhlichean dàta òrdaichte neo-atharraichte agus liostaichean dreachan, agus cruinnichear iad uile ann an sreath stòraidh oibseactan.

  An coimeas ri bunachdan-dàta sgaoilte traidiseanta le trì lethbhrichean (far a bheil trì lethbhrichean den dàta air an cur an cèill agus air an co-aonadh a-rithist), tha an t-sreath stòraidh oibseactan dìreach a' ghabhail brath gu nàdarra air còd sguabadh agus brùthadh follaiseach, a' sàbhaladh còrr is leth de ghrunnamh an diosca agus a' toirt air falbh an sgudal a bharrachd ann an sgrìobhadh agus cumhachd coimpiutaireachd a dh'adhbhraicheas co-aonadh ioma-lethbhrichean.

  Chan fheumar ach aon turas a dhèanamh airson co-aonadh faidhle dàta agus glanadh sgudail san cùl-raon; faodar an obair a roinn eadar pròiseas neo-eisimeileach `anydb-compactd` agus a chur air dòigh air innealan saor, gus a dèanamh gu asioncronach gun ghabhail thar CPU no leud-banna an diosca aig na ceistean air-loidhne.

- A' cothlamadh stòraidh oibseactan agus einnsean bunachd-dàta, a' sàbhaladh cosgais ghairmean iomallach:

  Ann am fuasglaidhean cumanta "bunachd-dàta a bharrachd air stòradh oibseactan neòil", feumaidh gach sgrìobhadh log no tilleadh dàta fuair a dhol tro ghairm HTTPS gu seirbheis S3 taobh a-muigh; le rèiteachadh ainm-ùrlair, làmh-shàmhla crioptaichte, dearbhadh comharraichte agus ath-sgaoileadh geata, bidh aon ghairm mar as trice eadar 10 agus 50 ms, agus faodaidh na h-amannan fada ruighinn 50 gu 150 ms no barrachd; a bharrachd air sin, bidh sgrìobhaidhean tric a' cruthachadh cosgaisean gairmean eadar-aghaidh mòra.

  Tha AnyDB a' cur stòradh oibseactan agus einnsean bunachd-dàta còmhla ann an aon shiostam, a' seachnadh slighe geata S3 taobh a-muigh gu tur:

  Air inneal singilte no nòd co-mheasgaichte stòraidh-cumhachd, bidh einnsean a' bhunachd-dàta a' gairm sreath stòraidh oibseactan dìreach taobh a-staigh a' phròiseis chòmhnaidh, gun chosgais sreathachaidh lìonraidh agus a' cleachdadh leughadh-sgrìobhadh NVMe ionadail; tha aon turas a-steach is a-mach mar as trice eadar 0.1 agus 0.5 ms.

  Ann an clustair ioma-nòd, fiù 's nuair a thathar a' leughadh no a' sgrìobhadh thar innealan, bidh nòdan a' conaltradh gu dìreach tro cheanglaichean fada binnearach QUIC aotrom (air an lìonra a-staigh, thèid sgaoileadh dìreach gun chrioptachadh a chleachdadh mar àbhaist còmhla ri dearbhadh CRC32C; thar an eadar-lìn phoblaich, thèid crioptachadh agus dearbhadh TLS dà-shligheach a chur an gnìomh a rèir feumalachdan); air lìonra ionadail, mar as trice bidh aon turas eadar 0.5 agus 2 ms.

  A rèir tuairmse choileanta, an coimeas ri ailtireachd a bhios a' ceangal ri stòradh oibseactan neòil taobh a-muigh, faodar an dà phrìomh shlighe — sioncronachadh is sgrìobhadh logaichean gnìomhan agus tilleadh ceistean fuair — ann an AnyDB a dhèanamh 10 gu 50 uiread nas luaithe mar as trice (bho dheichean de mhìleasan diogan gu fo-mhìleasan diogan no 1 gu 2 ms), agus aig an aon àm cosgaisean gairm gach turas aig stòradh oibseactan taobh a-muigh a thoirt air falbh gu tur.

  Ann an deuchainn benchmark YCSB le 8 chridheachan, bha meadhan-làthaireachd ceistean puing SQL ceann-deiridh mu 0.13 ms, agus meadhan-làthaireachd luchd-obrachaidh measgaichte leughadh-sgrìobhaidh mu 0.86 ms; bha freagairt iomlan faisg air ìre bunachd-dàta ionadail.

#### Tasgadh-còmhnaidh measgaichte dà-ìre agus leughadh fuair a rèir feumalachdan

- Tasgadh-còmhnaidh measgaichte dà-ìre le cuimhne agus diosc ionadail (faic [foyer](https://github.com/foyer-rs/foyer)):

  Gus an cosgais ìosal agus an comas gun chrìoch aig stòradh oibseactan a chumail còmhla ris an dàileadh ìosal aig bunachd-dàta ionadail, tha an t-einnsean, a' leantainn [foyer](https://github.com/foyer-rs/foyer), a' cur tasgadh-còmhnaidh measgaichte dà-ìre gun ghlas a gach cridhe an gnìomh.

  Cleachdaidh an chiad ìre tasgadh-còmhnaidh `S3-FIFO` ann an cuimhne, agus cleachdaidh an dàrna ìre tasgadh-còmhnaidh dràibhear raoin NVMe ionadail; tro chriathran tricead, cha tèid ach blocaichean dàta teth a thathar a' ruighinn a-rithist is a-rithist a chur chun an diosca, gus casg a chur air scanadh mòr air clàran a thachras gu h-ionadail bho bhith a' falmhachadh an tasgaidh-còmhnaidh theth.

  Thèid gairmean aon-ùine airson tilleadh dàta bho na h-aon bhlocaichean dàta a chur còmhla agus a sguabadh às gu fèin-obrachail, gus casg a chur air briseadh tasgaidh-còmhnaidh nuair a thèid dàta teth a dhì-cheadachadh.

- Leughadh fuair mionaideach a rèir feumalachdan:

  Nuair nach eil ceistean fuair anns an tasgadh-còmhnaidh, chan fheumar an faidhle dàta gu lèir a luchdadh a-nuas.

  Airson ceistean puing, thèil raon mionaideach a luchdadh a rèir blocaichean dàta àbhaisteach 16 KB (atharraichte bho 4 KB gu 64 KB); nuair a thèil deireadh faidhle fuair a leughadh airson a' chiad uair, thèil an clàr-amais agus an criathar a tharraing air ais còmhla ann an aon ghairm 64 KB.

  Nì sganadh raoin blocaichean ri taobh a chèile a cho-aonadh gu fèin-obrachail airson leughadh leantainneach suas ri 1 MB, a' cothromachadh dàil tòiseachaidh fhuar agus toradh sreathach.

#### Coimpiutaireachd gun staid agus cinnteachd seasmhachd

- Tha an sreath coimpiutaireachd gun staid: faodar a leudachadh no a lùghdachadh uair sam bith, agus chan eil dragh ann ma thuiteas i às a chèile:

  Tha an geata SQL a tha os cionn ceanglaichean agus giùlan ceistean gu tur gun staid; chan eil e a' cumail dàta seasmhach sam bith gu h-ionadail, agus faodar nòdan a chur ris no a thoirt air falbh a rèir trafaig uair sam bith.

  Chan eil na nòdan coimpiutaireachd iuchair-luach a tha a' giùlan leughadh is sgrìobhadh sgarraichte an urra ri diosg ionadail airson dàta ùghdarrasach a chumail: chan eil ann am bufer sgrìobhaidh cuimhne agus còmhdaig dà-ìre ach sreathan luathachaidh a ghabhas leigeil seachad uair sam bith; chan eil nòdan a' seirbheiseachadh sgarraidhean ach tro sheirbheis chunntachail aig a bheil còraichean eòlaiche.

  Ma thèid cumhachd à nòd coimpiutaireachd sam bith, ma thèid a mharbhadh, no ma thèid a thoirt far-loidhne gu dìreach, chan eil feum air làimhseachadh làimhe no air a choipeadh diosg ionadail.

  Nuair a ruigeas cùmhnant an t-seann nòd a cheann (15 diog mar bhun-roghainn, ach faodar a chur air dòigh a rèir feumalachd), no às dèidh dha stad gu gnìomhach agus an obair a thoirt seachad, gabhaidh nòdan eile sa chruinneachadh os làimh an sgarraidh gu fèin-obrachail: an toiseach, meudaichidh iad àireamh-ìre gu h-atomach aig ìre stòrais nithean gus balla a thogail, agus diùltaidh iad sa bhad sgrìobhaidhean dàilichte a dh'fhaodadh a bhith air fhàgail leis an t-seann nòd gus sgaradh-inntinn a chasg; an uair sin leughaidh iad an liosta as ùire bhon stòras nithean agus ath-chluichidh iad na logaichean nach deach a sgrìobhadh dhan diosg, gus an t-seirbheis a thilleadh gu luath.

- Cinnteachd seasmhachd (gun chall airson gnothaichean air an cur a-steach):

  Feumar gach cur a-steach gnothaich ann an stòr-dàta dàimheach — ge bith an e aon sgarraidh a th' ann no iomadh sgarraidh — a chur tro shlighe cur a-steach buidhne co-òrdanaichte: thèid pre-logaichean grunn gnothaichean co-shìnte a chruinneachadh ann am buidhnean, agus feumar feitheamh gus an tèid an sgrìobhadh gu seasmhach dhan stòras nithean agus dearbhadh fhaighinn mus tèid "cur a-steach soirbheachail" a thoirt air ais don neach-cleachdaidh.

  Ann an cruinneachadh ioma-nòd, thèid na logaichean a sgrìobhadh gu cùl-taice air iomadh inneal aig an ìre ìosal; cho fhad 's a gheibh an neach-cleachdaidh dearbhadh soirbheachail airson `COMMIT`, cha tèid an dàta a chaidh a cur a-steach a chall idir, fiù 's ma thèid cumhachd à nòd coimpiutaireachd an ath mhìle-diog (neoni chall dàta); thèid gnothaichean nach deach a cur a-steach a chur air ais gu fèin-obrachail às dèidh ath-bheothachadh.

  Tha an einnsean iuchair-luach ìosal cuideachd a' cumail modh sgrìobhaidh buidhne asionach roghnach airson suidheachaidhean còmhdaich far a bheil gabhail ri call dàta thar ùine glè ghoirid ceart agus far a bheil an toradh as àirde na phrìomh amas; ge-tà, nì gnothaichean SQL àbhaisteach cinnteach gu teann airson sgrìobhadh co-òrdanaichte mar bhun-roghainn.

#### Cruthachadh gnothaichean sgaoilte

- Gun t-siostam meadhanach airson ùine agus còmhdaig ioma-sheòrsa:

  Chan eil AnyDB an urra ri frithealaiche meadhanach airson ùine, agus mar sin seachnaidh e bottleneck aon-phuing meadhanach agus an dà-shiubhal a bharrachd a dh'fheumar airson stampaidhean-ùine fhaighinn eadar nòdan.

  Bidh gach nòd a' cleachdadh cloc loidsig measgaichte (HLC) gus stampaidhean-ùine seòrsa a chruthachadh a tha àrdachail gu h-iomlan san t-saoghal; thèid an dàta uile a chumail ann an ioma-sheòrsa a rèir iuchair agus stampadh-ùine, agus faodaidh iarrtasan-leughaidh an còmhdaig iomchaidh a leughadh gu dìreach gun bhadh eadar leughadh agus sgrìobhadh.

- Bufer sgrìobhaidh ionadail agus puingean-glèidhidh aotrom:

  Thèid na h-atharrachaidhean a thèid a dhèanamh rè giùlan gnothaich a chumail an toiseach ann am bufer ionadail air an sreath còmhdachaidh, gun bhuaidh a thoirt air an stòras ìosal mus tèid an cur a-steach.

  Chan eil `SAVEPOINT` nestichte agus tilleadh pàirtail a' cur às ach do na h-iuchraichean a chaidh atharrachadh leis an fho-gnothach fhèin; tha a' chosgais co-rèireach ri meud atharrachaidhean an fho-gnothaich, rud a tha freagarrach airson loidsig ghnìomhachais iom-fhillte agus làimhseachadh mearachdan.

- Slighe luath gun cho-òrdanachadh airson aon sgarraidh:

  Chan eil feum air cur a-steach dà-ìre iom-fhillte airson a' mhòr-chuid de gnothaichean a tha air aon stòr-dàta no aon sgarraidh.

  Ma tha na h-atharrachaidhean uile aig àm cur a-steach taobh a-staigh an aon sgarraidh, nì an t-einnsean dearbhadh sreathach air còmhstrì sgrìobhaidh agus cumhachan-roimhe taobh a-staigh an sgarraidh; thèid an cur a-steach gu h-atomach le aon sgrìobhadh co-òrdanaichte dhan loga, gun chlàran staid gnothaich a bharrachd no cosgais co-òrdanachaidh eadar nòdan.

- Cur a-steach dà-ìre a rèir feumalachd thar iomadh sgarraidh:

  Nuair a dh'atharraicheas gnothach iomadh sgarraidh aig an aon àm, thèid a àrdachadh gu fèin-obrachail gu cur a-steach dà-ìre aig a bheil an iuchair-phrìomh mar aon phuing cur a-steach atomach:

  A' chiad ìre (ullaichidh): thèid glaodhaichean-intinn seasmhach (a' clàradh suidheachadh na h-iuchair-phrìomh agus an ùine-dhì-dhualgas) agus clàran fo smachd a sgrìobhadh gu co-shìnte ris na sgarraidhean uile a ghabh pàirt, agus thèid an cur dhan diosg gu co-òrdanaichte; ma lorgas sgarraidh sam bith còmhstrì, cuiridh e stad air sa bhad agus glanaidh e na glaodhaichean-intinn.

  Dàrna ìre (cur-a-mach atamach a' phrìomh-euchd): Sgrìobh stàdas air a chur air dòigh is seantalbhar cur-a-mhail do an t-sgìre far a bheil a' phrìomh-euchd, agus dèan sùbail sioncronach air an inneal. Aon uair 's gu bheil an t-ìre seo soirbh, thathar a' dearbhadh gu bheil an transaighear sgaoilte gu lèir air a chur air dòigh gu atamach; eadhon ma thuit an nòd co-rdhachaidh aig an àm sin, nì tagrgean a lorgas còigead-mùchaidh fàsach a fhaighneachd gu fèin-ghluasad air stàdas a' phrìomh-euchd, a' togail an cur-a-mhail no a' glanadh còigeadan àbhaisteach.

  Treas ìre (cur-a-mach nan sgìrean eile): Tòisich gu fo-sheòlta còigead-mùchaidh nan sgìrean eile a' toirt a-steach gu dreachan dàta foirmeil agus glan nan clàran-còigead.

- Ìrean eadar-dhealachaidh gu ìomhaireach agus còigead pàirtean le sealladh dhoirche:

  Tha taic làithreach ann airson `READ COMMITTED` (osnadh, bidh gach abairt a' leughadh an t-snàmh mu dheireadh a chaidh a chur air dòigh), `REPEATABLE READ` (eadar-dhealachadh snàmh transaighear) agus `SERIALIZABLE` sgaoilte (aig àm cur-a-mhail, thathar a' dearbhadh an t-seata leughaidh is earrannan seirbheise, a' cur às dha caolachadh-sgrìobhaidh).

  Tha còigead pàirtean le sealladh dhoirche ann le `SELECT ... FOR UPDATE` is `FOR SHARE` cuideachd; bidh ùrachadh pàirtean le ciad-thar-ràinig teth a' cur sèile a-steach air còigead gu dìreach, a' cur às dha ùrachadh fialaidh le ath-ghluasad.

#### Dàta-bhàsan gan chrìoch agus clàran gan chrìoch

Ann an PostgreSQL foirmeil, nuair a tha thu a' togail dàta-bhàis no clàr, feumaidh tu àireamh àraidh a chruthachadh air an t-siostam-faidhle, ioma fhaidheil fiosaigeach is lethbhreac de chlaon-riaghailtean a chur ris, a' gabhail beagan MB de dh'inneal agus cuimhne stailmeach is làimhsean-faidhle àbhaisteach; ma thèid faguiltean de mhìltean, thèid an nòd a bhriseadh.

Ann an AnyDB, tha gach bunait, dàta-bhàs is clàr dìreach roimh-ràta tairbhneachd aon-fhillte ann an spàs-euchd aon-fhillte, agus tha gach pàirt-dàta, clàr-is-siostam-clàran air a stòradh ann an codadh-euchd-dàta aon-fhillte.

Chan eil togail dàta-bhàis no clàr a' cruthachadh fiosaigheachd sam bith, gun phròiseas fa leth no tairbhe-chuimhne stèidhichte: ma chuireas tu bunait bhunaiteach no dàta-bhàs falamh a-steach, chan eil ach timneall 1 KB de mhedara-dàta a' fàs air an inneal; ma chuireas tu clàr falamh a-steach, chan eil ach ceudan de bhiadair de mhedara-dàta clàra a' fàs.

Bidh medara-dàta is blocaichean-dàta ga leudachadh air iarrtas, agus ga glanadh gu fèin-ghluasad nuair a bhios iad saor. Eadhon ma tha milleanan de dhàta-bhàsan is clàran le fèin-ghluasad a chaidh a chruthachadh anns a' bhuidheann-chumhachd a' fuireach còrr, tha cosgais cuimhne cha mhòr aig neoni nuair nach eil iarrtas ann, bidh e a' freagairt sa bhad nuair a thèid iarrtas a dhèanamh, agus nuair a bhios còmhdhail air a bhith a' fàs, bidh an t-òir-sgìre aig a' bhun-seòrs a' leudachadh gu farsaingeachd gu fèin-ghluasad.

#### Pleanadh fada air adhart

Air òr-dhùil, thathar a' leudachadh taic a chur ri Valkey, MariaDB is Oracle air an aon bhun-seòrs.

Chan e seo dìreach dàta-bhàsan iomlaid a chur ann an aon phròiseas, ach tha e a' tighinn bho dhà-rèiteachadh fo-sheòlta:

- Dà-rèiteachadh protocol is stòradh-chur-a-maigh:

  Stòradh-uidheim, còigead-euchd-dàta sgaoilte, clàran, lorg slàn-ainmneach is plannan is aisteirean SQL choitcheann, uile le protocol sreabha stèidhichte air pròisean dàta-bhàis fa leth.

  Nuair a bhios tu a' ceangal protocol dàta-bhàis ùr, chan eil ach protocol lìonaidh is eadar-dhealachadh ghràmar a dh'fheumas tu a chur an gnìomh, agus faodaidh tu an t-adhbhar stòraidh is aistis a bharrachd a chleachdadh.

- Eadar-dhealachadh ioma-chuidiche is spàs-euchd aon-fhillte:

  Luchdachadh lìonaidh, eadar-dhealachadh bunaitean, dearbhadh còigead is tomhas chosgais beò air fèin-ghluasad, uile air an toirt airson seòrsaichean einnise, le pròisean eadar-dhealaichte a' stòradh dàta fo roimh-ràtasan spàs-euchd fa leth, gun bhruthadh a chèile.

  Nuair a thèid pròisean ioma-dhàta-bhàis a chur an gnìomh anns na latha a thig, chan eil ach aon bhuidheann stòraidh is siostam-obrachaidh aig a bheil feum air, gun a bhith a' stàladh is a' dèanamh cùpail fa leth do gach seòrsa dàta-bhàis.

### Ìre-runnachaidh ghnìomh gun fhritheadair

Tha [workerd](https://github.com/cloudflare/workerd) einnise fosgailte Cloudflare air a ghluasad a-steach mar ìre-runnachaidh ghnìomh gun fhritheadair, a' cur taic ris JavaScript is còd WebAssembly a rith gu dìreach, a' leigeil le fèin-ghluasad is leasachadairean an loidhne-obrach a chur gu tur aig taobh an dàta.

- Ceangal fo-sheòlta ri dàta-bhàs, stòradh-uidheim is post-d:

  Bidh ghnìomh a' ruith ann an aon sheirbheis AnyDB, le ceanglaichean a-staigh faodaidh e co-dhiù a choimhead no a sgrìobhadh gu dàta-bhàis a' bhunait (leugh-fàil no sgrìobh-fàil), stòran-uidheim is comas post-d.

  Chan fheum a' phrògram-obrach a bhith a' dèanamh snàmh-lìonaidh às an taobh a-muigh no iuchraichean API teirmeasach, agus thathar a' cur às dha dàil-atharrachaidh tron gheata lìonaidh a-muigh.

  Tha anail-seirbheise iuchraichean crioptaig, `fetch` àbhaisteach is smachd poileasaidh lìonaidh a-mach cuideachd.

- Cur-a-mach atamach is tachartas transaighear a' togail:

  Bidh pacaid-còd air a chur air dòigh is air a thilgeil le liosta-dreachd atamach, nuair a chuireas tu an t-suidheachadh, thathar a' cur na socrachaidhean obair-timneil co-cheangailte gu sioncronach.

  Tha siostam tachartais stèidhichte air bogsa-phost transaighear stàidhichte stèidhichte: bidh an loidhne-obrach a' sgrìobhadh gu bàs-dàta a' clàradh tachartas anns an aon transaighear, a' dèanamh cinnteach gu bheil cur-a-mach dàta is togail gnìomh co-shìnte, ma dh'fhailligheas an togail, bidh e a' toiseachadh a-rithist le slighe-atharrachaidh.

- Eadar-dhealachadh ioma-chuidiche is fàinne-cùis:

  Ruit taobh sàbh-alt sgaraidh V8, smachd air àireamh nan ionstadan far-procaisear gach niùclas, crìochan air cuimhne gach ionstann (64 MB a rè fo-sheachradh) is àm-fualach aon ruith (30 diogan a rè fo-sheachradh), gus dèanamh cinnteach nach brosd sgriobt àbhaisteach am nòd.

### Cèic nan obrachan fìnealta

Cèic clàraichidh aon-ghnèitheach air a thogail os cionn bun-chloich dàta-sgaoilte, aon einninsinn a' còmhdhainn obrachan cearcallach bunas-dhàta is tuchaidhean fìnealta gnìomhan gun fhrithealaiche, gun feum siostam clàraichidh taobh a-muigh air dòigh fa leth.

- Co-ionann ri `pg_cron` is clàraichidh eadar-sheirbheisean:

  Co-ionann gu inntinn `pg_cron` 1.6 ann am bunas-dhàta; faodar obrachan cearcallach is obrachan fìnealta aon-uair a riaghladh le SQL stannard, agus faodaidh tu eachdraidh ruith a sgrùdadh.

  Faodaidh an aon einninsinn clàraichidh gnìomhan gun fhrithealaiche no sreathan-tachartasan a thogail gu dìreach a rè phlana, freagarrach airson dàta a ghlanadh gu cunbhalach, taigheadasan a chruinneachadh gu fìnealtach, is tuchadh aig-ghinealach gu fìnealtach.

- Cosg-dhìon sgaoilte is fìor-thaghadh:

  Cùm staid clàraichidh ann am pròifil sgaoilte dàta, le geata-ghinealach pròifil is còmhlan gnìomh (30 diogan a rè fo-sheachradh) a' gabhail a-steach an obair.

  Tha gach obair a tha air fàgail air a gabhail aig an aon àm le prìomh nòd dligheach aon uair; ma tha nòd ruith a' losgadh sa mheadhan, às dèidh don chòmhlan dol thar, gabh nòd eile gu fèin-ghluasadach a-steach, gun obair a chall no a dhèanamh dà uair.

- Tuchadh tro thachartasan is smachd far-procaisear:

  Bidh cearcall clàraichidh a' cadal gu mionaideach a rè an ùine as tràithe a tha ri fàgail, a' freagairt gu saor gu tur nuair a chithear obair ùr no nuair a nìthear atharrachadh pròifil, gus pòlaidh farsaich a sheachnadh; a bharrachd air sin, crìoch air àireamh as motha de phrocesan far-procaisear air a' chomhairle, gus dèanamh cinnteach nach brosd tuchadh meadhanach na seirbheisean fo-stèidh.

### Post-d, teisteanasan is mìneachd ainm-einnsean

Airson an t-seallaidh 'làimhseachadh làraich-lìn gu lèir ann an aon abairt', faodaidh tu bun-structar reatach is cumhachd-lìn a chur ris nuair a tha feum air, a' roinn an aon tsiostam stòraidh is ceadan iomairt-iarrachd:

- Seirbheis puist: Faodaidh tu cumhachd puist a thogail is a chur a-mach a chur an sàs nuair a tha feum air, agus faodaidh e gnìomhan gun fhrithealaiche a chur an sàs ri phuist a phròiseasadh.
- Iarrtas fèin-ghluasadach teisteanasan: Dearbh, stòr, is sgaoil teisteanasan TLS do dh'ainmean-einnsean gu lorg, a' sìmpleachadh obrachadh HTTPS iomairt-iarrachd.
- Mìneachd ainm-einnsean stèidhich: Seirbheis mìneachd UDP/TCP stèidhich air a chur a-steach, a' gabhail le bunas-dhàta is stòradh-objactaichean gus làraich a chumail ann an aon àite.

### Cèic riaghlaid iomairt-iarrachd

Mecanais iomairt-iarrachd aon-ghnèitheach a' dol tro gach pròtacal, a' leigeil le mòran eagraichean roinn an aon chlastair gu sàbhailte.

- Sgaradh so-ghluasad:

  Sgaradh àrainneachd dàta is ceadan a rè eagrachd is bunas-dhàta, le eagrachdan an-còmhnaidh cha dhèid iad ach beagan thrèid is cuimhne còmhla.

- Àm-fualach is còtaidh:

  Taic ri crìochan-ama farsaing, bunas-dhàta, rola is seisean, a' cur crìoch aon-ghnèitheach air còtaidh goireasan PostgreSQL is S3.

- Tomhas beò:

  Tomhas cunbhalach air obrachadh, leughadh/sgrìobhadh is stòradh a rè eagrachd, gus ceangal gu dìreach ri còstachd is sgaoileadh còtaidh.

### Mar a tha na cèicean a' freagairt ri chèile

Chan eil cèic a' ciallachadh iomairt seirbheisean beaga a' gabhail a-mach a chur a-steach. Tha AnyDB a' cleachdadh dà mheacanais gus gach cumhachd a chur an sàs mar aon chuid.

- Ceangal dìreach san aon phròiseas is atharrachadh eadar-nòd gu fèin-ghluasadach:

  Nuair a tha aon chomhairle, bidh gach cèic a' cur an sàs sa phròiseas aon-ghnèitheach, gun chosgaisean sreabhadh reatach.

  Nuair a sgaraidh tu eadar ioma chomhairlean, bidh an aon eadar-aghaidh a' tionndadh gu fèin-ghluasadach gu gairm QUIC eadar-nòd (gun chrioch-fhillteachd air an eadar-nèid + dearbhadh CRC32C airson cosgais a lughdachadh, crioch-fhillteachd TLS dà-thaobhach air an eadar-phoblach), gun atharrachadh sa lojik cèic as àirde.

- Gnàthachadh a rè feum is earrachd rolaichean a rè chatalog:

  Taic ris an t-seirbheiseach gus aonadan a ghearradh a rè fo-sheachradh, agus aig ùine ruith, chan eil feum air ach faill `.nt` a chur anns an roinn-ranighe gus pàrraist na comhairle ionadail a ghiorrachadh.

  An aon ìomhaigh, faodaidh tu aon nòd iomairt-iarrachd a thogail no sgaoileadh e gu nòd stòraidh fìor-fhìor, nòd-fiosrachaidh, nòd-chonnsaich no bràigh-protocol gun staid.

## Buntàistean a' chràithe

### Buaidhean beaga-dhàta is cosgais an-còmhnaidh fìor-ìosal

- Fonn fìor-ìosal aon niùclas:

  Air bun chùrsa-fadainn fìor-aon-ghnèitheach gach niùclas [hio](https://atomgit.com/anydb/hio), tha cuimhne còmhla fo 64 KB aig aon niùclas, gun chosnadh ceannasach taobh a-staigh niùclas.

  Ann an 11 comhairle eadar-plataform, ann an 103 susbaint bhun-stèidh, tha e ×1.4 nas luaithe na cùrsa-fadainn as trice Rust far-procaisear.

- Cearcallan an-còmhnaidh mòr cha dhèid iad ach beagan chomharran:

  Air Linux, cha dh'fhaod e ach 20,000 ceangal TCP an-còmhnaidh a chumail ann an 311.2 KiB de chumhachd-chomharran, a' gabhail ri 15 bytes gach ceangal (faic [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Bidh seiseanan an-còmhnaidh fada a' fàs gu fèin-ghluasadach is a' lèig a-mach cuimhne fiosaigeach an-còmhnaidh air an t-siostam-obrachaidh.

- Fàs-beaga an-còmhnaidh gun phròiseas còmhla:

  Sgaradh so-ghluasad eagrachdan is bunas-dhàta anns an aon rian-ainm dàta, gun phròiseas fa leth no lùb cuimhne stèidhichte airson leabharlann an-còmhnaidh, faodaidh aon chomhairle mòran leabharlann an-còmhnaidh a chumail.

### Cosgais stòraidh a' tuiteam gu mòr

- Còd ceàrrachdh còmhla ris an chomharradh tursanach:

  Tha còd ceàrrachdh a' lughdachadh àite-diasg eadar 50% is 58%+ an toiseach an aghaidh trì-còip traidiseanta, an uair sin còmhla ris an chomharradh tursanach `mzstd` is LZ4, faodaidh an t-àite-diasg fìor airson dàta structarail is teacsa tuiteam gu ceàrnaidh no òidhche àite-diasg trì-còip gun chomharradh.

- Eadhon gun chosgais stòraidh-objactaichean taobh a-muigh:

  Tha an dàta a' tighinn a-steach gu dìreach do dhiasgain dhutsa fhèin, a' seachnadh cosgais gairm is cosgais sruthaich a-mach air stòradh-objactaichean cùlaidh.

### Thuit fo bhriseadh aon leabharlann, leudachadh còmhsaichte còmhla

- Tòisich beag, chan fheum tu leabharlann a ghluasad nuair a tha an sruth a' bàsachadh:

  Eu-coltach ri seirbheis aon-leabharlann air a chur an sàs gu 10 GB is sgrìobhadh aon-phuing, tha bun-structar AnyDB stèidhichte gu nàdarra air stòradh sgaoilte.

  Bidh leabharlann a chuir thu air dòigh gu luath a' leudachadh gu fèin-ghluasadach eadar phroifilean is nòdan nuair a tha an sruth a' bàsachadh, gun stad no gluais eadar einninsinean.

- Còmhla cùlaig is sgrùdadh beò air fhaicinn:

  Faodaidh tu co-dhiugh dàta-dhàimh is thuaircear a ghearradh a-mach air chomhairle fìor-ìosal cost, gus dèanamh cinnteach gu bheil ùine-freagairt sgrùdaidh seasmhach aig àireamh iomraidh iomairt.

### Aon bhun-chloich a' còmhdhainn an t-siostam gu lèir, cosgais obrachaidh a lughdachadh

- Slàn le sgaoileadh ioma-sheirbheis taobh a-muigh:

  Aon ìomhaigh a' còmhdhainn bunas-dhàta (a' gabhail a-steach sreabhadh vector is rannsachadh slànain), stòradh-objactaichean S3, is mìneachd ainm-einnsean, iarrtas fèin-ghluasadach teisteanasan, post-d, obrachan fìnealta is cùrsa-fadainn gnìomhan gun fhrithealaiche a rè fo-sheachradh.

  Chan eil feum a bhith a' dearbhadh iuchraichean eadar deich seirbheis cùlaidh taobh a-muigh; faodaidh tu cead, crìoch is toirt air ais le aon bhrùthadh a dhèanamh ann an aon eagrachd.

- Dìon tùsail is tomhas a rè chòtaidh:

  Smachd-ama farsaing, còtaidh goireasan is tomhas cunbhalach a' còmhdhainn gach pròtacal, a' gabhail a-steach cumadh cùil is cosgais a rè chleachdadh fìor.

## Teagaisg leasachaidh aon chomhairle

Tha an ìomhaigh oifigeil air fhoillseachadh air [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), a' toirt a-steach Linux AMD64 is ARM64, air a thogail air `distroless` neo-bhuidneach.

Tha an ìomhaigh a' toirt a-steach frithealaiche `anydbd`, foillseach `anydb` is ro-innleachd aon-nòd, a' toirt a-steach stòradh-objactaichean, PostgreSQL, bràigh S3 is eadar-aghaidh riaghlaid is sgrùdadh.

### Aon gairm gus tòiseachadh

Tug air an ìomhaigh agus thòisich tu nòd aonach le leabharlann-phasga pearsanta, cailleadh an t-ainm-uidhir ris a' phas faca agad:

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

Seo na portan ionadail air an cur a-mach a rè fo-sheachradh:

- `127.0.0.1:5432`: Pròtacal PostgreSQL, ainm-uidhir is ainm leabharlann a rè fo-sheachradh `anydb`.
- `127.0.0.1:9000`: Bràigh stòraidh-objactaichean S3, dearbhadh SigV4 air a chur an sàs a rè fo-sheachradh.
- `127.0.0.1:9187`: Bràigh riaghlaid oibris, a' toirt a-steach `/livez` sgrùdadh beò, `/healthz` sgrùdadh deiseil is `/metrics` tomhasan sgrùdaidh.

Ma tha thu ag iarraidh an dàta a chur gu dìreach ann an roinn-ranighe na seòrsaichean, tha e a' moladh `--user` a chur a-steach a tha co-ionann ris an t-seòrsaiche reatach gus dèanamh cinnteach nach eil cead sgrìobhadh leabharlann-phasga neo-bhuidneach (UID `65532` a rè fo-sheachradh):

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

### Sgrùd staid shlàinte na nòid

Dèan cinnteach gu bheil na nòdan deiseil agus sùil a thoirt air toraidhean nam meatairean:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Faodar an t-òrdugh sgrùdaidh a tha air a thogail a-steach don ìomhaigh a ruith gu dìreach gus stac-protacal PostgreSQL a dhearbhadh:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Ceangail ris a' bhunachd-dàta agus dearbhaich an stòradh maireannach

Tha an cliant `anydb` air a ghabhail a-steach san ìomhaigh; fiù 's mura h-eil `psql` air a stàladh air an t-siostam host, faodar clàran a chruthachadh agus ceistean a chur gu dìreach:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Ma tha `psql` no draibhear PostgreSQL airson cànan sam bith air an inneal, ceangail gu dìreach san dòigh àbhaisteach:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Ath-thòisich an coimeas agus dearbhaich gun deach an dàta a stòradh gu maireannach ann an stòradh sreathan-oibseactan an t-sreath ìosal:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Feuch riaghladh ioma-eagrachaidh agus geata S3

Cruthaich eagrachadh leis a' chliant a tha air a thogail a-steach agus faic liosta nan eagrachaidhean:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Sgrùd port geata S3 air an aon nòd. Nuair a nìthear cothrom gun urra air a' phrìomh shlighe, thèid `403 AccessDenied` a thoirt air ais a rèir shònrachadh S3, rud a tha a' sealltainn gu bheil an t-sreath dearbhaidh-àicheadh air a ghnìomhachadh:

```sh
curl -i http://127.0.0.1:9000/
```

Às dèidh iuchair cothromachaidh a thoirt don eagrachadh, faodar ceann-uidhe SDK no inneal loidhne-òrduigh sam bith a tha co-chòrdail ri S3 a stiùireadh gu `http://127.0.0.1:9000` gus oibseactan a leughadh agus a sgrìobhadh taobh a-staigh an aon eisimpleir.

### Cleachd Compose gus àrainneachd leasachaidh ionadail a chur air dòigh

Airson leasachadh fad-ùine air an inneal, thathar a' moladh `compose.yaml` a chleachdadh gus facal-faire, vòlaidhean dàta agus sgrùdaidhean slàinte a riaghladh:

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

Tòisich agus feith gus an tèid an sgrùdadh slàinte seachad:

```sh
docker compose up -d --wait
docker compose ps
```

Ma tha feum agad air coimeas aon-bhiog aig a bheil còmhdal-lìn gun fhacal-faire (leithid pgAdmin 4, DbGate, msaa.) no àrainneachd coimeasach PostgreSQL thùsail, faodar an [stòras cur-chur coimeasach fa leth](https://github.com/anydb-run/docker) a chleachdadh gu dìreach (ìomhaigh dachaigh: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Stiùireadh cur-chur clustair

Gus gluasad bho aon inneal gu clustair, chan eil feum air an ìomhaigh atharrachadh no co-phàirtean co-òrdanachaidh taobh a-muigh a thoirt a-steach.

Chan eil agad ach fo-thaobh rèiteachaidh [NestedText](https://nestedtext.org/) ullachadh airson gach host agus a chur suas gu `/etc/anydb`; an uair sin faodar clustair àrd-ruigsinneachd trì-nòd a thogail, no a roinn nas fhaide gu h-àrachiteactar stòraidh agus coimpiutaireachd sgarraichte.

### Planaidh phortan agus lìonraidh

A bharrachd air na portan a tha fosgailte don taobh a-muigh (`5432`, `9000`, `9187`), bidh conaltradh QUIC eadar nòdan a' gabhail suas trì portan UDP leantainneach a' tòiseachadh bho `peer_listen` (gu h-àbhaisteach `9200` gu `9202`).

Mus tèid a chur air bhog, fosgail an sgioba de phortan UDP seo ann am fireallach lìonraidh a-staigh a' chlustair.

### Suidheachadh a h-aon: clustair àrd-ruigsinneachd co-chothromach trì-nòd

Gabhamaid ris gur e `10.0.0.1` (nòd 1), `10.0.0.2` (nòd 2) agus `10.0.0.3` (nòd 3) na trì innealan lìonraidh a-staigh, agus gun dèan iad còmhla co-sheirm dearbhaidh trì-choip agus pùl oibseactan còd-iomlanachaidh `2+1`; faodaidh iad fàilligeadh aon nòd a sheasamh gun dàta no seirbheis a chall.

Air nòd 1, cruthaich an fo-thaobh rèiteachaidh `./conf` agus sgrìobh na ceithir faidhlichean a leanas ann:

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

Air nòd 2 agus nòd 3, cleachd an aon fho-thaobh, ach atharraich `node_id` agus `peer_listen` ann an `node.nt` gu `2` / `10.0.0.2:9200` agus `3` / `10.0.0.3:9200` fa leth.

Air gach host, suas an fo-thaobh rèiteachaidh ionadail agus an taobh-dàta, agus tòisich an coimeas ann am modh lìonraidh an host:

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

Às dèidh trì na nòdan uile a thòiseachadh, dearbhaich staid deisealachd nan nòdan agus ballrachd co-sheirm an dearbhaidh:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Aig an ìre seo, bidh dàta sam bith a thèid a sgrìobhadh gu port `5432` no `9000` air nòd sam bith air a roinn agus air a stòradh gu fèin-obrachail thar nòdan tro an t-sreath oibseactan; faodaidh an taobh iomairt inneal cothromachaidh luchd-cosnaidh ceithir-shreath àbhaisteach a chur air beulaibh gus aon phuing-inntrigidh a thoirt seachad don taobh a-muigh.

### Suidheachadh a dhà: roinn gu stòradh agus coimpiutaireachd sgarraichte a rèir dreuchdan

Nuair a dh'fhàsas trafaig a' ghnìomhachais nas àirde fhathast, faodar an stòradh le staid agus na puingean-inntrigidh coimpiutaireachd gun staid a chur air bhog air leth, agus gach sreath a leudachadh no a lùghdachadh gu neo-eisimeileach.

- Geata protacal gun staid fa leth (mar eisimpleir nòd 4 `10.0.0.4`):

  Ann an `node.nt`, cuir dheth an stòradh ionadail agus an co-sheirm, cum dìreach an liosta ruitheamaidh a tha a' sealltainn chun a' chlustair chùil, agus cuir dìreach `pg.nt` no `s3.nt` ann am fo-thaobh an rèiteachaidh.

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

- Nòd dùmhlachaidh asioncronach fa leth:

  Air inneal saor, rèitich `compact.nt` agus ruith `anydbd --roles compact` no am pròiseas-fala fa leth `anydb-compactd`.

  Gluais co-aonadh LSM agus cruinneachadh sgudail a-mach à na nòdan ceistean air-loidhne.

- Dìon TLS dà-thaobhach eadar ionadan:

  Nuair a bhios nòdan a' conaltradh thar an eadar-lìn phoblach, feumar `peer_ca_cert`, `peer_cert` agus `peer_key` coileanta a rèiteach ann am bloighean `tls` de `node.nt` gus dearbhadh dà-thaobhach agus crioptachadh QUIC eadar nòdan a ghnìomhachadh.

- Sgrìobhadh dìreach NVMe falamh air Linux:

  Air nòdan stòraidh cinneasachaidh, faodar slighe inneil bhloca fhalamh ainmeachadh ann an `nvme_li` de `obj.nt`.

  Airson diosg fhalamh ùr a thòiseachadh, feumar

### Ath-fhaicneachd luath air nithean rèiteachaidh

`node.nt` Mìneachadh air raointean cumanta:

- `node_id`: Àireamh nòd sònraichte taobh a-staigh a' chruinneachaidh.
- `worker_core_cnt`: Àireamh nan cridhean obrach; ceanglaidh an siostam cearcall tachartais fa leth ri gach cridhe obrach, agus cumaidh e cridheachan bun-structair a bharrachd airson cùl-ath-chuingealachadh agus sruthan atharrachaidh a làimhseachadh.
- `pin_cpu_li`: Liosta roghainneil de chridheachan CPU ri ceangal (mar eisimpleir `1,2,3,4`), airson sgaradh eadar chridheachan ann an àrainneachdan cinneasachaidh.
- `keyspace_prefix`: Ro-ràdh loidsigeach a tha co-roinnte eadar gach einnsean airson a' spàs-iuchra.
- `data_dir`: Slighe far a bheil pasganan oibseactan ionadail agus meata-dhàta pasganan air an sàbhaladh air an diosg.
- `admin_listen`: Seòladh èisteachd airson sgrùdaidhean slàinte, tomhasan-monatais agus eadar-aghaidhean riaghlaidh.
- `peer_listen`: Seòladh èisteachd airson an t-sianail a-staigh QUIC eadar nòdan.
- `consensus`: Aithne a' chruinneachaidh `cluster_id`, ballrachd a' cho-sheirm `consensus_peer_li`, seòlaidhean sìl `seed_li`, liosta fianaisean `witness_li` agus àireamh nan sgàineadh tùsail `shard_count`.
- `tls`: Rèiteachadh tèarainteachd ceadachaidh eadar luchd-cleachdaidh agus nòdan, a' gabhail a-steach `mode` (`disabled`, `allow`, `require`), `cert`, `key`, agus dearbhadh dà-thaobhach eadar nòdan le `peer_ca_cert`, `peer_cert`, `peer_key`.
- Faidhlichean roghainneil airson dreuchdan: faodar `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` agus `mail.nt` a chur ris no a thoirt air falbh mar a dh'fheumar san aon phasgan.

## Togail bho thùs-còd

Ma tha feum air meud an fhaidhle inbhich a ghearradh a rèir dhreuchd no airson leasachadh a dhèanamh air a' chridhe, cuir air bhog agus co-dhùin ann am bun-fhòlder a' phrìomh repo:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Eisimpleir de thogail neo-eisimeileach a rèir chothlamadh dhreuchd:

```sh
# Togail bun-structair stòraidh a-mhàin (oibseactan, iuchair-luach, co-sheirm agus dùmhlachadh)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Togail PostgreSQL agus geata S3 a-mhàin
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Dearbhadh an àrainn-obrach aon-reic, ruith deuchainnean a rèir moduil agus stiùireadh togail far-loidhne, faic [Togail agus deuchainn aon-reic](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Reic co-cheangailte agus leughadh a bharrachd

- [Ìomhaighean oifigeil Docker Hub](https://hub.docker.com/r/anydb/anydb): ìomhaighean ro-thogte airson Linux AMD64 is ARM64.
- [Eagrachadh coimeadaichean is àrainn leasachaidh le aon bhriog](https://github.com/anydb-run/docker): eagrachadh leasachaidh aon-inneal is dà-stòr-dàta, àrainn iompair PostgreSQL thùsail, agus còmhdal-lìn.
- [Paca deuchainn co-chòrdalachd](https://atomgit.com/anydb/compat): dearbhadh co-chòrdalachd ceann-ri-ceann airson dràibhearan fìor is aplacaidean stòr-fosgailte.
- [Àrainn-obrach measaidh coileanaidh](https://atomgit.com/anydb/bench): deuchainnean-mionaid YCSB, TPC-H is luchdan-mheasgaichte stòraidh-oibseactan.
