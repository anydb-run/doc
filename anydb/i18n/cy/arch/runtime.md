# Amser-rhedeg Ffwythiannau a Gwasanaethau Estynedig

Ar sail storfa gwrthrychau a datadenbas perthnasing, mae AnyDB yn cyfuno amser-rhedeg ffwythiannau heb weinydd, tasgau amseru gwasgaredig, ac infrastrwythur cyfathrebu a dolen sy'n aml cael eu defnyddio mewn cynffridd gwe, o fewn yr un broses.

## Haen Amser-rhedeg Ffwythiannau Heb Weinydd

Mae'n integru jinell agored Cloudflare [workerd](https://github.com/cloudflare/workerd) fel amser-rhedeg ffwythiannau heb weinydd, sy'n cefnogi rhedeg JavaScript a chod WebAssembly yn uniongyrchol, gan alluogi agennydd a datblygwyr i ddiffoddu llaith fusnes yn union ger y data.

- Cysylltiad uniongyrchol o fewn yr un broses â datadenbas, storfa gwrthrychau a gwasanaeth ebost:

  Mae ffwythiannau'n rhedeg o fewn system wasanaethau AnyDB, ac gellir mynedo'n uniongyrchol i ddatenbas yr unorganig (darlliw neu darllen-a-sgrifennu), tob storfa gwrthrychau a gwasanaeth anebost trwy ddefnyddio rhwymaniadau fewnfuddodedig.

  Nid oes angen i'r cod busnes gyfuno cyfresi cysylltiad allanol neu nifer o allweddau rhyngwyneb treidd bellach, ac nid oes angen oedi ychwanegol o basio porthau allanol.

  Mae hefyd yn darparu rheoli allweddau cryfys, ceisiadau `fetch` safonol, a rheoli polis rhwydwaith allforol.

- Datgyhoeddi atomig a thrwyddedu digwyddiadau trawsactor:

  Mae pacynnau cod yn cael eu datgyhoeddi a'u newid yn atomig drwy ddefnyddio manifest fersiynau, ac ar y pwynt difodus, mae gweithgofnodion tasgau amseru cysylltiedig yn cael eu cydsynio'n awtomatig.

  Mecanwaith trwyddedu digwyddiadau fewnfuddodedig sy'n seilio ar bocs allbwn trawsactor datadenbas: wrth i gynnwys busnes sgrifennu i'r datadenbas, mae digwyddiad trwydded yn cael ei gofrestru yn yr un trawsactor, gan sicrhau cysonder âmlwg rhwng cyflwyno data a thrwyddedu ffwythiannau; os oes methiant gyrraedd, mae'n ail-geisio'n awtomatig gyda throsglwyddo esponentiol.

- Gollyngiad llawer-tenant a chlawr adnoddau:

  Yn seilio ar sbaenbocs gollyngiad V8, yn rheoli nifer yr unedau golyngol yn ôl cronni, a gosod terfynau ar gofod un uned (64 MB yn rhagosodol) a therfyn amser gweithrediad unigol (30 eiliad yn rhagosodol), gan atal sgriptiau anomalaidd o daro nodyn.

## Haen Tasgau Amseru

Haen trefnu unedig a adeiladwyd ar sail allwedd-gwerth gwasgaredig; mae un jinell yn gorchuddio tasgau cylchol datadenbas a gwrydu amseru ffwythiannau heb weinydd ar yr un pryd, heb orfod eu defodu'n annibynnol.

- Cydnaws â `pg_cron` a thrwyddedu rhyngwasanaethau:

  O fewn y datadenbas, mae'n gydnaws yn naturo â `pg_cron` 1.6; gellir rheoli tasgau cylchol a thasgau unwaith amseru gyda SQL safonol, ac mae'n bosibl chwilio am hystor gweithredu.

  Gall yr un jinell trefnu trwyddedu ffwythiannau heb weinydd neu lifo digwyddiadau'n uniongyrchol yn ôl y cynllun; mae'n addas ar gyfer glanhau data'n rheolaidd, crynodebau adroddyn amseru, a gwrydu agennydd yn ôl amser.

- Gwrthwynebu ail-rhedeg gwasgaredig a chadw adferiant gwaedlyd:

  Mae cyflwr trefnu yn cael ei gadw'n barhaol mewn fracsiynau allwedd-gwerth gwasgaredig, gan gyfuno clawr hynafadnwd fracsiwn a hirdrefn tasgau (30 eiliad yn rhagosodol) i dderbyn a gweithredu.

  Mae pob tasg sy'n cyrraedd ei thymor yn cael ei chymeri'n unig gan nodyn prif dderfynol ar yr un bwynt amser; os yw'r nodyn gweithredol yn gwympo'n hanner ffordd, ar pryd hirderfnnau, mae nodyn arall yn ei gymeri'n awtomatig, heb ei etholi na'i ail-rhedeg.

- Gwrydu a ddysgir gan ddigwyddiadau a rheoli golyngoldeb:

  Mae cylch trefnu'n gwympo i gwrydu adfeil union yn ôl amser cyrraedd cynharaf; mae'n ymateb ar unwaith pan sgrifennir tasg newydd neu pan fydd newid fracsiwn, gan atal pollio gwasg gweithredol uchel o ledur CPU; ar yr un pryd, mae'n cyfyngu nifer uchaf weithrediadau golyngol ar un gweinydd, gan atal trwyddedu cydgyfnewidol o daro gwasanaethau dilynol.

## Epost, Tystysgrif a Dadansoddi Enwau Dolen

Ar gyfer y senario 'lleoli gwefan lawn mewn un ymadrodd', mae'n bosibl cyflawni infrastrwythur rhwydwaith a chyfathrebu sy'n aml cael eu defnyddio mewn cynffridd gwe trwy eu hawdu ar ofr, gan rhannu'r un system storfa a hawdderau llawer-tenant:

- Gwasanaeth ebost: hawdu gallu derbyn a anfon post ar ofr, gyda chefnogaeth i gydweithredu â ffwythiannau heb weinydd i brosesu ebost.
- Cais awtomatig am dystysgrif: gwirio canolig, storio a dosbarthu tystysgrif TLS enw dolen, gan sympleiddio gweithrediadau HTTPS llawer-enw dolen.
- Dadansoddi enw dolen awdurdodol: gwasanaeth fewnfuddodedig dadansoddi enw dolen awdurdodol UDP/TCP, ynghyd â datadenbas a storfa gwrthrychau i gyflawni tynnu safle mewn un lle.

## Nes ymlaen

- [Owgled carchydoriaeth](./overview.md): adolygu strwythur haenog, llywodraethu llawer-tenant a mechanweithiau integreu pob haen.
- [Amgylchedd datblygu](../deploy/dev.md): cychwyn profiant un nodyn yn gyflym gyda Docker.
- [Cyfeiriad at feil osod](../deploy/config.md): archwilio esboniadau osod `worker.nt`, `cron.nt`, `mail.nt` a `dns.nt`.
- [Cychwyn a chynhyrchu amser-rhedeg ffwythiannau](../fn/provision.md): datgyhoeddi ffwythiannau, gosod mynegiadau amseru a rheoli allweddau.
- [Dadansoddi enw dolen](../dns/provision.md): ardaloedd awdurdodol, recordiau a recordiau synthetig dynamig.
- [Awtomeiddio tystysgrif](../cert/provision.md): ysgrydennu a adnewyddu awtomatig a llwytho poeth heb ailgychwyn.
- [Gwasanaeth ebost](../mail/provision.md): cychwyn gwasanaeth ebost, dilysu enw dolen a gosod cyfrif rhwydwaith post.
