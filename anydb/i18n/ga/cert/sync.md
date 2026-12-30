# Lucháil te agus tairgheada ilspriocacha

Nuair a bhíonn seoladh nó athnuachan teastas críochnaithe, scarann AnyDB an teastas go huathoibríoch chuig seirbhísí inmheánacha agus nodanna imeallach seachtracha, agus seachnaítear cóipeáil láimhe eochair phríbhheach nó atosghú próiseas beo.

## Comhghaolamh neamh-atosgha le seirbhís ríomhphoist

Léann seirbhís ríomhphoist AnyDB (TLS impléachtach ar phort `465` agus STARTTLS gháireach ar phort `587`) teastais agus eochracha príbhheacha criptithe go díreach ón tábla córais `anydb.tls_cert_store`:

- Nuair a bhíonn seoladh nó athnuachan críochnaithe ag an tsreabhadh uathoibríochta teastas, scríobhtar an teastas is déanaí isteach i `anydb.tls_cert_store`.
- Nuair a aithníonn an seirbhís ríomhphoist nuashonrú ar leagan an teastais, déanann sí lucháil te uathoibríoch, gan gá le ceangal beo a bhriseadh agus gan gá le próiseas a atosghú.
- Má tá gá le teastas a scríobh ar láimh nó trí phíblíne seachtrach, is féidir freisin comhéadan an phorta riaracháin `POST /api/v1/tls-cert/upsert` a ghlaon (beidh feidhm SQL chriptithe curtha ar fáil go comhsheasmhánach i leaganacha ina dhiaidh; féach ar [Rannú an aghaidh rialaithe agus teicíní](../deploy/control.md) in aghaidh).

## Ceangal CDN scíle agus tairgheada TCP

- Ceangal CDN: nuair a chuirtear teastas nua leis nó a nuashonraítear, gineann an truaiceán gníomh ginealaigh nua do gach ceangal CDN cumasaithe, agus tacaítear le hAlibaba Cloud CDN / ESA, Cloudflare SaaS agus Tencent Cloud EdgeOne chun teastais a chomhsynchrú go huathoibríoch agus teastais scaoite ar an gcéad a ghlanadh ar bhonn lae.
- Tairgheada TCP: tacaítear le teasta a bhrú chuig pointí sprioc seachtracha socraithe; nuair a chumhaistear sprioc nó a nuashonraítear teastas, breabann an truaiceán `anydb.invoke('/cert/push')` an sreabhadh tairgheada go huathoibríoch.

## Rabhdartáin agus dearmhad

- Nuair a bhíonn athiógairteacha ar an tasc seoladh, tairgheada nó glantachán lae éiríodach, scríobhtar i `ops.err_log` agus breabann an truaiceán `anydb.invoke('/cert/alert')` an fheidhm rabhdairt chun tuairisc a chur.
- Má bhíonn an fheidhm sealadach míinláigh, glacann an tasc scana cinníochta cláraithe `cert-scan` leis na tascanna ar fead mar chosaint chúl nuair a thagann an fheidhm ar ais.
- Féadfar taifid teipthe a bhaineann le seachadadh an truaiceáin féin nó srian ciorclach a cheistiú de réir [Feidhm glaoch truaiceáin](../fn/trigger.md) i `anydb.trigger_error`.

## Céadacha eile

- [Cruthú agus suiteáil](./provision.md): féach ar cheadacha suiteála don tábla stádais teastas, do thruaiceáin agus do thascanna cinníochta.
- [Cruthú ríomhphoist agus dearbhú ábharainne](../mail/provision.md): gniomhú ríomhphost criptithe a chur in gníomh do sheoladh agus glacadh ag baint úsáide as an teastas ábharainne atá réidh go huathoibríoch.
