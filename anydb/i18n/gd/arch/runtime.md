# Ruith-lann foincsein is seirbheisean leudachaidh

Air a' bhun-bhùird stòraidh stuthan is bun-dàta dàimheach, tha AnyDB a' co-cheangal sa phròiseas aon: ruith-lann foincsein gun fhreum-àite, obair shuidhichte sgaoilte, agus bun-structar cothromachaidh is fuasgladh ainm-ràidh a chleachdar gu tric ann an cùl-rathaid làrach-lìn.

## Ìre ruith-lann foincsein gun fhreum-àite

Tha an inneal fòir-innleachdach fosgailte Cloudflare [workerd](https://github.com/cloudflare/workerd) air a chur na bhroinn mar ruith-lann foincsein gun fhreum-àite, a' cur taic ri JavaScript is còd WebAssembly a ruith gu dìreach, gus am faod agent is leasadairean an loidsig ghnìomhaichte a chur gu dìreach ri taobh a' dhàta.

- Ceangal dìreach ris a' bhun-dàta, ris an stòradh stuthan is ris a' phost-d sa phròiseas aon:

  Tha foincseanan a' ruith taobh a-staigh an t-siostam seirbheisean aon-sona AnyDB, agus tro cheanglaichean a-staigh faodar bun-dàta a' bhuidhnein (leughadh no leughadh-sgrìobhadh), cothaidhean stòraidh stuthan agus comas post-d a chur, a ruigsinn gu dìreach.

  Chan fheum am còd gnothaiche sreangan ceangail taobh a-muigh no coilearrach euslaidhean eadar-aghaidh phàrtaidh eile a chur ri chèile tuilleadh, agus chan eil dàil a bharrachd tro gheataichean lìonra taobh a-muigh air a bhith ann.

  Tha riaghladh euslaidhean crioptaichte, iarrtasan `fetch` stannardach, agus smachd phoileasaidh lìonra a-mach air an tabhann cuideachd.

- Foillseachadh atamach is briogadh-tro thachartasan transaction:

  Tha pàighistean còd air an foillsich gu atamach le liosta dreach, agus nuair a thathar a' cur a-steach, tha suidhachaidhean obrachadh shuidhichte co-cheangailte air an sioncronachadh gu fèin-ghluasadach.

  Tha meacanaism bhriogadh-tro thachartasan stèidhichte air bhothainn postaidh transaction a' bhun-dàta a-staigh: nuair a tha gnìomh a' sgrìobhadh don bhun-dàta, tha tachartas briogaidh air a chlàradh san aon transaction, gus dèanamh cinnteach gu bheil seasmhachd transaction agus briogadh-tro foincsean co-ionann gu teann, agus ma tha lìbhrigeadh a' dol ceàrr, thèid ath-riaghladh gu fèin-ghluasadach le taosgladh easponantail.

- Earrantachd ioma-chòmhraiche is sgrìonadan tasgairidh:

  Tha e a' ruith ann an sand-bhog earrant V8, a' smachd àireamh eòlasan co-chòmhrradh a rèir cridhe, agus a' cur crìochan air cuimhe gach eolais (64 MB mar dhìomhair) agus dàil aon ghnìomhachaidh (30 diogan mar dhìomhair), gus casg a chur air sgriobhteabhan mì-chumanta nod a shabhadh.

## Ìre obrachaidh shuidhichte

Ìre sgeulachaidh aonaichte air a togail os cionn bun-bhùird euchd-luach sgaoilte, aon inneal a' còmhdach obair chuairt-bhun-dàta is obair shuidhichte foincsein gun fhreum-àite a bhriogadh-tro san aon àm, gun feum siostam sgeulachaidh taobh a-muigh a chur gu sònraichte.

- Co-chleachdteach ri `pg_cron` is sgeulachadh eadar-sheirbheis:

  Tha e gu fìor-àbhaisteach co-chleachdteach ri `pg_cron` 1.6 taobh a-staigh a' bhun-dàta, far a bheil obair chuairt-shuidhichte is obair shuidhichte aon uair air an riaghladh le SQL stannardach, le eachdraidh ghnìomhachaidh ri lorg.

  Faodaidh an aon inneal sgeulachaidh foincsean gun fhreum-àite no sreathan thachartasan a bhriogadh-tro gu dìreach a rèir plana, freagarrach airson dàta a ghlanadh gu cuairteil, aiseirmean a chruinneachadh gu cuairteil, agus agent a bhriogadh-tro gu cuairteil.

- Casg dhùblachaidh sgaoilte is leighears fèin-ghhluasadach:

  Tha suidheachadh sgeulachaidh air a sheasmhachadh ann an roinne euchd-luach sgaoilte, a' cleachdadh crioch eadhraig is iasgairt-obrachaidh (30 diogan mar dhìomhair) gus ghnìomhachadh a ghabhail.

  Tha gach obair a tha a' dol thairis air a ghabhail aig aon àm le prìomh-nod dligheach a-mhàin aon turas; ma thuit nod gnothachaidh ann an meadhan, gabhail nod eile a thòir air gu fèin-ghluasadach nuair a thèid an iasgairt a dh'èirigh, gun leagain no ath-runn.

- Briogadh-tro thachartasan is smachd co-chòmhrraidh:

  Tha a' chuairt sgeulachaidh a' cadal gu mionaideach a rèir an t-ama as tràithe a dh'fhalbhas, a' freagairt sa bhad nuair a tha obair ùr air a sgrìobhadh no nuair a thèid roinn a thionndadh, a' seachnadh polladh uaimh trast-thuinn àrd a bhrùthadh CPU; aig an àm fhèin, tha i a' cur crìoch air a' chòrr as motha co-chòmhrraidh air aon inneal, gus casg a chur air bhriogadh-tro mheadhanach an fho-stuth a shabhadh.

## Post-d, teisteanasan is fuasgladh ainm-ràidh

Airson an t-seòrsaidh "làrach-lìn slàn a chur air-loidhne le aon sheancha", faodar an bun-structar lìonra is cothromachaidh a chleachdar gu tric ann an cùl-rathaid làrach-lìn a chrìochnachadh a rèir feum, a' roinn an aon t-siostam stòraidh is cùis-fhaighte ioma-chòmhraiche:

- Seirbheis post-d: a' cur an comas post a ghabhail a-steach agus a chur a-mach a rèir feum, le comas pròiseas post-d a leasachadh còmhla ri foincsean gun fhreum-àite.
- Iarrtas teisteanais fèin-ghhluasadach: dearbhadh, stòradh is seòladh teisteanasan TLS ainm-ràidh gu meadhanaichte, a' dèanamh sìmplidh cumail-suidhe HTTPS ioma-ainm-ràidh.
- Fuasgladh ainm-ràidh àrd-ùrdh: seirbheis fuasglaidh ainm-ràidh àrd-ùrdh UDP/TCP a-staigh, a' co-obrachadh còmhla ri bun-dàta is stòradh stuthan gus caitreamh làraich a chrìochnachadh aig aon àite.

## An ath cheum

- [Tuarmsgeul air an t-siostam](./overview.md): a' coimhead air ais air an structar sreath, riaghladh ioma-chòmhraiche is meacanaism aonachaidh gach sreath.
- [Àrainn leasachaidh](../deploy/dev.md): tòir a-steach nod singilte gu luath le Docker.
- [Iomraidh faidhle suidhichte](../deploy/config.md): sgrìobh gu `worker.nt`, `cron.nt`, `mail.nt` is `dns.nt` airson mìneachaidhean suidhichte.
- [Toirt a-steach ruith-lann foincsein is cur a-steach](../fn/provision.md): foillsich foincsean, suidhich abharrachdan cuairteil is riaghlaich euslaidhean.
- [Fuasgladh ainm-ràidh](../dns/provision.md): roimn àrd-ùrdh, clàran is clàran co-chreutair dhiònach.
- [Teisteanas fèin-ghhluasadach](../cert/provision.md): foillsich is leudaich fèin-ghhluasadach le lùdh teoth gun ath-thòiseachadh.
- [Seirbheis post-d](../mail/provision.md): toirt a-steach seirbheis post-d, dearbhadh ainm-ràidh is suidhichte cunntas stiùiridh.
