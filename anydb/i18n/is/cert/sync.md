# Hitalæsing og fjölendasending

Þegar skjalútgáfa eða skjalarendurnýjun er lokið, dreifir AnyDB sjálfkrafa skjalinu til innri þjónusta og ytri jaðarnóða, til að forðast handvirk afritun einkalykla eða endurræsingu virkra ferla.

## Samvirkni við póstþjónustu án endurræsingar

Póstþjónusta AnyDB (sjálfvirk TLS á `465` og skýrt STARTTLS á `587`) les beint kóðuð skjal og einkalykil úr kerfastöflunni `anydb.tls_cert_store`:

- Eftir að sjálfvirk flæði fyrir skjalagerð hefur lokið útgáfu eða endurnýjun, er nýjasta skjalið skrifað inn í `anydb.tls_cert_store`.
- Þegar póstþjónustan greinir uppfæringu á skjalaversioni, hitalesist sjálfkrafa; virkar tengingar óhaggaðar og engin endurræsing er þörf.
- Ef skjal þarf að skráð í handvirkt eða með ytri vinnslufæð, er hægt að kalla stýringsgáttina `POST /api/v1/tls-cert/upsert` (kóðað SQL fall verður í boði í framtíðarútgáfum; sjá [Hlutaskipti stýringarsvæðis og auðkenningareitar](../deploy/control.md)).

## Ský-CD-tengingar og TCP-sending

- CDN-tenging: Þegar skrá er búið til eða uppfærð, stofnar hrunnari nýjar verkefni fyrir öll virk CDN-tengingar. Studd er sjálfvirk samstilling skráa fyrir Alibaba Cloud CDN / ESA, Cloudflare SaaS og Tencent Cloud EdgeOne, ásamt daglegri hreinsun ógildra skýskjala.
- TCP-flutningur: Studd er að senda skrár út í stillta ytri endapunkta. Þegar endapunktur er virkjaður eða skrá er uppfærð, hvetur hrunninn `anydb.invoke('/cert/push')` sjálfvirka flutningsferli.

## Varnir og eyðublað

- Þegar endurneytir skráaútgáfu, flutnings eða daglegrar hreinsunar eru orðnir til á enda, er skrifað í `ops.err_log` og hrunninn `anydb.invoke('/cert/alert')` hvetur varnarfall til að senda tilkynningu.
- Ef fall er tímabundið ótengja, tekur skráð reglulegt skref `cert-scan` sjálfvirkt við ólokuð verkefni þegar fall verður endurnýtt.
- Gallar eða hringvörn/öryggisjóna tengd hrunnarsendingu sjálfró má leita að í [hrunnarfall](../fn/trigger.md) í `anydb.trigger_error`.

## Næsta skref

- [Uppsetning og útfærsla](./provision.md): Endurskoðaðu útfærsluskref skráastöðutöflu, hrunnara og reglulegra verkefna.
- [Útpóstuppgjör og lénstilkynning](../mail/provision.md): Notaðu lénsskrá sem er sjálfvirk kláruð til að virkja kryptaðan útpóst og innpóst.
