# Fallkeyrúntími og viðbótarþjónusta

Á grundvelli hlutastöðugeymslu og sambandsgagnagrunns er AnyDB samþætt í sömu ferli fallkeyrúntíma án þjónu, dreifð áætluð verkefni og almennt notuð skilaboð- og dómænisgrunnvættir í vefbakhverfi.

## Fallkeyrúntímalað án þjónu

Opinskufarakerfi Cloudflare [workerd](https://github.com/cloudflare/workerd) er samþætt sem fallkeyrúntími án þjónu, sem styður beina keyrslu á JavaScript- og WebAssembly-kóða og gerir gervihugvitar og þróendum kleift að keyra viðskiptaauka beint við gögnin.

- Beint tengi í sömu ferli að gagnagrunni, hlutastöðugeymslu og pósti:

  Föll keyra innan sama þjónustukerfis og AnyDB, og með innbyggðum bindingum fæst beint aðgengi að gagnagrunni samtakanna (aðeins-las eða las/skrifa), hlutastöðugeymslushólfa og póstsendingu.

  Þarf ekki lengur að setja saman ytri tengisträngu og fjölda þriðja aðila API-lykla í viðskiptakóða, og fjarlægir aukaöflyingu yfir ytra netgátt.

  Einnig er boðið stjórnun á dulkóðaðum lyklum, staðlað `fetch` beiðir og stjórnun á útgeðsum netstefnum.

- Atómísk framburð og skráningaratburðavíxlun:

  Kóðapakkar eru frambornir og skiptir atómískt með útgáfuskrá, og tengd áætluð verkefnasetting er sjálfvirkni samhæfð við framburð.

  Innbyggt atburðavíxlunarvélbúnaður byggð á skráningarpósti gagnagrunns: þegar viðskiptaauki skrifar í gagnagrunn er atburðavíxlun skráð í sömu skráning, sem tryggir að gagnaskráning og fallkviknun séu strangt samræmd, og sendi villur endurteynir sjálfvirkni með veldisvöxt.

- Aðskilnaður fjölleiguheimila og auðlindavernd:

  Keyrt í einangruðum V8 sandkassa, takmarkar fjölda samhliðandi eininga samkvæmt kjörnum, og setur takmörk á minni fyrir einstaka einingu (sjálfgefið 64 MB) og yfirburðartíma fyrir einstaka keyrslu (sjálfgefið 30 sekúndur) til að koma í veg fyrir að gallabundnir forritir dragi niður hnútið.

## Áætlað verkefnalað

Samtengt skipulagslag byggt á dreifðum lykla-gilda grundvelli, ein vélin samstundis tekur um endurtekkin gagnagrunn verkefni og áætlaða kvikningu falla án þjónu, án þess að þarf að setja upp ytri skipulagskerfi.

- Samhæfing við `pg_cron` og skipulag yfir þjónustur:

  Innbyggin samhæfing við `pg_cron` 1.6 innan gagnagrunns; með stöðugri SQL er hægt að stýra endurteknum verkefnum og einu skiptis áætluðum verkefnum og leita í keyrslusögu.

  Sama skipulagsvél getur einnig beint kviknað fall án þjónu eða atburðastrauma samkvæmt áætlun, hentar vel til reglulegrar gögnhreinsunar, áætlaðrar tölusamantektar og áætlaðrar kvikningar gervihugvita.

- Dreifð endurtektavernd og sjálfvirk niðurstöðulækning:

  Skipulagsstaða er varðbergð í dreifðum lykla-gilda flögum, í samræmi við flógu-aldarvegg og verkefna leigu (sjálfgefið 30 sekúndur) til að taka á móti keyrslu.

  Hvert verkefni þegar tími er er aðeins tekið fyrir af löglegum yfirhnúti einu sinni á sama tímapunkt; ef keyrsluhnútur fellur niður um miðju, tekur annar hnútur sjálfvirkni við eftir að leiga rennur út, hvorki missir keyrslu né endurtekur.

- Atburðadrifin kviknun og stjórntungl á samhliðun:

  Skipulagshringur hvílur og kviknar nákvæmlega samkvæmt eldasta endatíma, svarar strax við nýjum verkefnum skráðum eða flógu-skiptingum til að forðast háþrýstings tómarými sem eyðir CPU; samtakmarkar hámarks samhliðun á einni vélinni til að koma í veg fyrir að samfelld kviknun dragi niður niðurstöðu.

## Póstur, vottar og dómænisleitin:

Til þess að „komast á net með fullkominn vef í einu setningu", getur þú kveikja á eftir þörf og fylla inn almennt notuð net- og skilaboðagrunnvættir í vefbakhverfi, samþýða sömu geymslu og fjölleiguheimila leyfiskerfi:

- Póstþjónusta: kveikja á innkomandi og útganga póst eftir þörf, og styður tengsl við fall án þjónu til að meðhöndla póst.
- Sjálfvirk beið um vottun: sameinda athugun, varðberg og dreifa dómæni TLS vottun, einfalda fjöldadómæni HTTPS rekstri.
- Lögfræðileg dómænisleitin: innbyggt UDP/TCP lögfræðileg dómænisleitin þjónusta, ásamt gagnagrunni og hlutastöðugeymslu til að klára vefveflun í einu lagi.

## Næstu skref

- [Lagamynd](./overview.md): endurskoða laga uppbygging, fjölleiguheimila stjórnun og samþætting milli laga.
- [Þróunarumhverfi](../deploy/dev.md): komdu í gang við einhnút á skamm tíma með Docker.
- [Stillingarskrá yfirlit](../deploy/config.md): skoða stillingarlýsing fyrir `worker.nt`, `cron.nt`, `mail.nt` og `dns.nt`.
- [Fallkeyrúntími virkjun og framburð](../fn/provision.md): framburð fall, stilling áætlaðra segða og stjórnun á lyklum.
- [Dómænisleitin](../dns/provision.md): lögfræðilegt svæði, skrár og sjálfvirk samþættaðar skrár.
- [Sjálfvirk vottun](../cert/provision.md): sjálfvirk útgefnir og endurnýjun og kaldur keyrslu hita lesning.
- [Póstþjónusta](../mail/provision.md): virkjun póstþjónustu, dómænisstaðfesting og leiðslu notanda stilling.
