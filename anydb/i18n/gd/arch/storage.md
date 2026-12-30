# Sreath Stòraidh Oibcheat

Tha sreath stòraidh oibcheat a' cumail bun-bheanais pherstaideach an t-siostaim gu lèir, le dealbhaidh nodan co-ionann nach feum seirbheis sheachd airson co-thàthachd, stòradh dàta tro chòd callaidh is comharrachd fèin-ghluasadach, agus taic do leudachadh teasa on-làin gun ùine sgurtaidh.

## Co-fhreagarrach ri Protocol S3

- Eadar-aghaidh stannardach, deiseil airson a chleachdadh dìreach às a' bhogsa:

  Gu nàdarra co-fhreagarrach ri protocol S3 do dh'fhaighnichean a-muigh, le taic airson fìrinn-shoilleireachd fo-sgrìobhaidh, ùghdhrachd leagan a-steach, smachd dreachan, criopta-chur taobh an t-seirbheis, poileasaidhean tagraidh, suidheachadh eadar-dhealbhachd, agus glanadh fèin-ghhnìomhachaidh a' bheatha-chuairt.

  Faodaidh clionaidean S3 is uidheamachdan anns gach cànan a tha ann mu thràth ceangal gu dìreach gun atharrachadh sam bith.

- Optamachadh co-ghnàthach airson oibcheatan mòra is beaga:

  Tha oibcheatan beaga air an pacaich is air an cur còmhla gu fèin-ghhnìomhachail ro sheòladh, a' cur às do leòd fhadh nan fadhnan beaga a thògadh an t-earrèid; tha oibcheatan mòra a' cleachdadh leughadh is sgrìobhadh sruthach, gun a' fadhn gu lèir a chumail ann an cuimhne.

  Tha cionn stòraidh is meata-dhàta oibcheat a' cleachdadh an t-sreath earràid-dhàta sgaoilte a-rithist, agus tha blocaichean dàta fìor a' tuiteam gu dìreach san t-sreath stòraidh oibcheat.

## Stòradh Còd Callaidh

- Suidhichte gu sùbail le meud an chruinne:

  Gearraidh còd callaidh aon dàta gu `K` blocaichean dàta, an uair sin nì e àireamh `M` blocaichean dearbhadh, gu h-iomlan `K+M` sgeilpich, air an stòradh air nodan no draibhean eadar-dhealaichte.

  Na b' e bacadh a th' air blocaichean dàta no blocaichean dearbhadh, cho fad 's nach tèid barrachd air `M` a bhriseadh aig an aon àm, is urrainn do bharàim `K` sgeilpiche a tha air fhàgail an dàta tùsail a thogail gu h-iomlan.

  Mar eisimpleir, `2+1` a' ceadachadh 3 sgeilpich gu lèir; faodaidh 1 a bhith briste, is le 2 a thòisich faodar ath-thogail; `4+2` a' ceadachadh 6 sgeilpich gu lèir; faodaidh 2 a bhith briste aig an aon àm, is fhathast ath-thogail iomlan.

  Air nòd singilte, tha sgrìobhadh dìreach (`1+0`) mar àbhaist, gun iomadh-dhàth eile sam bith.

  Mar a bhios barrachd nodan sa chruinn, faodaidh barrachd blocaichean dearbhadh a bhith air an roinn thar barrachd blocaichean dàta, agus 's e cosgais stòraidh èifeachdaich a tha nas saoire a' tighinn a-mach.

  Cruinn beag le 3 nòdan faodar `2+1` a shuidhich, a' feumachdainn a-mhàin 1.5 uair an àite, a' sàbhaladh 50% de dhraibhean an coimeas ri triopla-chopaid; le 6 draibhean no barrachd faodar `4+2` a shuidhich, a' gabhail 2 draibhean air briseadh aig an aon àm anns an aon 1.5 uair àite; le 10 draibhean no barrachd sa chruinn mòr, faodar `8+2` no `16+4` a shuidhich, a' feumachdainn a-mhàin 1.25 uair an àite, a' sàbhaladh 58% no barrachd de dhraibhean an coimeas ri triopla-chopaid.

- Leum oifrichean slaodaich is leughadh comharrach:

  Tha an siostam a' leantainn slàinte gach draibh ann an àm fìor, a' leum thar draibhean slaodach no briste gu fèin-ghhnìomhachail.

  Nuair a leughaidh, thèid iomadh draibh a tharraim gu comharrach; cho luath 's a bhios `K` sgeilpich air an cruinneachadh, thèid an dàta gu lèir a thogail a-rithist sa bhad, gun aon draibh slaodach a' toinn air freagairt an t-siostaim.

- Fèin-shlànachadh cùlaigidh is fàgail slighe fèin-ghhnìomhachail:

  Tha an t-siostam cùlaigidh a' sireadh gu cunbhalach is a' slànachadh sgeilpichean dàta air an sgrios no air an call.

  Nuair a chloinneas an t-siostam luaths leughadh is sgrìobhadh on-làin, lùghdaichidh obair a' bheothachaidh fèin gu fèin-ghhnìomhachail, gun a bhith a' groidheam air lethdhubh na buisneise.

## Comharrachd Fèin-ghluasadach

- Comharrachd gèilleach is fuaimeach:

  Tha an t-sreath bhunasach a' toirt a-steach `mzstd` (Zstandard) is LZ4, air an cur an gnìomh ann an Rust pur.

  Tha dàta teas a' gabhail comharrachd luath is fada airson luaths a chumail; tha dàta blàth is fuar a' cleachdadh `mzstd` le abairt àrd is taic do chànan co-roinneach; airson dàta cumanta mar thaobh an dàta-bhùthaig, JSON, logaichean is teacsa, is urrainn 50% gu 75% a bharrachd de àite a shàbhaladh.

- A leum thar dàta nach gabh a chomharrachadh gu fèin-ghhnìomhachail:

  Tha e a' aithneachadh gu fèin-ghhnìomhachail cruthan mu thràth air an comharrachadh leithid JPEG, PNG, WebP, MP4, GZIP agus dàta crioptaichte àrd-enthalpy; ma dh'fheumas e a chomharrachadh, sgrìobhaidh e gu dìreach ris an t-seòrsa sa chumhachd àbhaisteach, gun CPU a chall; nuair a bhios buannachd a' chomharrachaidh glè bheag, tha e a' stòradh a' chànain thùsail gu fèin-ghhnìomhachail cuideachd.

- Lughdachadh cosgais cumhachd:

  Le còd callaidh is comharrachd fèin-ghluasadach còmhla, an coimeas ri plana triopla-chopaid gun chomharrachadh traidiseanta, faodaidh cleachdadh draibhean airson teacsa cumanta is dàta structarail a bhith air an lughdachadh gu a' cheàrtdhe gu a' chùiteamh den àite tùsail.

## Leudachadh Teasa On-làin is Deiseachd Sònraichte

- Leudachadh nòbhta on-làin (m., `2+1` gu `8+2`):

  Tha `K+M` nan cionn stòraidh as aithne air an tairbhte, gun feum air draibhean a-staiche a bhriseadh no dàta a' àireamh a-rithist airson leudachadh.

  An dèidh a' chruinne a leudachadh bhon t-meadhain bheag, nì iad namhaid a-mhach nam maighean ùra gu cionn ùr le ìre nas fharsainge is nas saoire (m., `8+2`); an dèidh don t-siostam a' sgrùdadh ro-làimh a chinneachadh gu bheil gach nòd ùr on-làin, gu bheil àireamhan nan draibhean a' freagairt is nach eil co-dhùnadh seòladaichean ann, faodaidh e a thighinn on-làin gu atomach, gun aon ùine sgurtaidh san t-siostam gu lèir.

  Bios gach nòd a' leughadh atharrachaidhean tùs an chruinne gu cunbhalach sa chùlaig; nuair a bhios nodan air an cur ris, air an toirt air falbh no seòladaichean air an atharrachadh, nì iad ath-nuadhachadh teasa ceanglaichean gu fèin-ghhnìomhachail, gun feum air an t-seirbheis a thòiseachadh a-rithist.

- Suidheachadh dàta ùr le cuibhreann:

  Faodaidh gach cionn cuibhreann sgrìobhaidh a ghleusadh gu neo-eisimeach. An dèidh don chionn ùr a thighinn on-làin, tog an cuibhreann, is ruithidh an dàta ùr gu fèin-ghhnìomhachail don chionn ùr nas saoire; bidh an dàta seann anns a' chionn tùsail, a' leughadh mar as àbhaist.

- Falamhachadh le luaths cuibheanach is cead seirbheise a' chionn seann gu sàbhailte:

  Nuair a tha cion seann `2+1` no maighean aithne a' feumalachd a dhoimhneachadh, cuir cuibhreann a' chionn seann gu 0 gus staid fhalamhachaidh a dh'fhàgail.

  Nì an siostam cùlaigidh falamhachadh luaths-chuimhneach air a' chuid seann dàta don chionn ùr, a' toirt taic do leantainn bho phuing stàighe agus deimhneachadh susbaint; an dèidh an t-earrèid a thionndachadh, sguir an dàta seann; ma thachras sgrìobhadh comharrach, lùghdaichidh an t-siostam gu fèin-ghhnìomhachail; an dèidh a bhith air a ghluasad gu tur, faodaidh a' chionn seann a bhith air a dh'fhalbhadh gu sàbhailte no na maighean seann air an ath-thilleadh.

## Protocol Co-thàthachd is Rùth Co-thaobhach

- Co-thàthachd ùr-sheallaidh QuePaxa:

  Stèidhichte air [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) fèin-chuid, a' stiòradh buill a' chruinne, dligheas sgeilpich agus sgioblachadh prìomh/eadar-ghnìomhach, gun dhioghaltas air cruinn meata-dhàta eadar-dhealaichte.

  Anns na cùisean àbhaisteach, bho chuireadh aon chuibhlidh lìonra gu leòr gus a' bhallachadh a dhearbhadh; nuair a thachras teannachas lìonra no teip nòid, nì e sgioblachadh gu fèin-ghhnìomhachail gus an t-seòrsa a dhèanamh, a' seachnadh eadar-dhealbhachd eanchainn.

- Rùth co-thaobhach MementoHash:

  Stèidhichte air [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), a' mapadh sgeilpichean gu co-ionann a gach nòd, gun feum air cearcall nòdan-virtual tro mheas a chumail.

  Nuair a bhios nòd ùr air a chur ris no air a dh'fhalbhadh, gluais a-mhàin a' phàirt bheag dàta a bhuaidh, a' seachnadh leudachadh a bhith a' toirt air dàta an lìonra gu lèir a ghluasad.

## Cairt-ionadail is Sgrìobhadh Dìreach ris an Draibh Gualach Linux

Airson leasachadh is stàlachadh saor, bidh leughadh is sgrìobhadh chun an t-sgrìobhain ionadail a' tighinn a-mach sa bhad, deiseil às a' bhogsa.

Faodaidh cruinn pròifiseanta Linux draibhean gualach a ghabhail a-steach gu dìreach, gan leum thar siostam fadhn a ghabhail gus cosgais a bharrachd a lughdachadh.

## An ath cheum

- [Sreath Dàta-bhùthaig Dàimhseach](./db.md): Ionnsaich mu innleachd earràid-dhàta sgaoilte a chaidh a thogail os cionn stòraidh oibcheat, còighear dà-ìre is dachaigh co-fhreagarrach ri PostgreSQL.
- [Cunntas Stòraidh Oibcheat is Stàlachadh](../storage/provision.md): Suidhich cionn stòraidh is earràid-athar.
- [Leugh/Sgrìobh is Ceangal Clònaide](../storage/usage.md): Cleachd AWS CLI is SDK airson leughadh is sgrìobhadh oibcheatan.
- [Leudachadh On-làin is Obrachadh](../storage/ops.md): Sgrùdadh ro-làimh, ceangal cionn ùr, stiùireadh cuibhreann is falamhachadh cionn seann.
- [Taga Suidheachadh Faidhne](../deploy/config.md): Faic mìneachadh làn air na nithean suidheachaidh airson `obj.nt` is `s3.nt`.
