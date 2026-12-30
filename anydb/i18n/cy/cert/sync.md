# Llwytho Poeth a Gwthio i Nifer o Benodau

Ar ôl i allan neu adnewyddu tystysgrifau orffen, bydd AnyDB yn dosbarthu'r tystysgrifau'n awtomatig i wasanaethau mewnol a nodaun allanol ar y mynediad, gan osgoi copïo allweddi preifat yn llaw neu ailgychwynnu prosesau ar-lein.

## Cydweithrediad Ailgychwynnu Sero â Gwasanaeth Bost

Mae gwasanaeth bost AnyDB (`465` TLS ymplith a `587` STARTTLS esblydd) yn darllen tystysgrifau a allweddi preifat a storir yn amgueddig yn uniongyrchol o'r tabl system `anydb.tls_cert_store`:

- Ar ôl i'r gweithlwyth ymreolaethol tystysgrifau orffen allan neu adnewyddu, bydd y tystysgrif ddiweddaraf yn cael ei hysgrifennu i `anydb.tls_cert_store`.
- Pan mae gwasanaeth bost yn canfod diweddariad fersiwn tystysgrif, mae'n llwytho'n poeth yn awtomatig; nid oes angen torri cysylltiadau ar-lein na hailgychwynnu prosesau.
- Os oes angen ysgrifennu tystysgrif yn llaw neu drwy lwybr allanol, gellir hefyd galw'r rhyngwyneb porth arweini `POST /api/v1/tls-cert/upsert` (bydd fersiynau dilynol hefyd yn darparu ffwythiannau SQL amgueddig ar yr un pryd; gweler [Gweithgareddau Wyneb Rheoli a Thocynnau](../deploy/control.md)).

## Cysylltu CDN y Cwm a Gwthio TCP

- Cysylltu CDN: Pan ychwanegir neu ddiweddarir tystysgrif, bydd y treiswr yn creu tasgau cyfnod newydd ar gyfer pob cysylltiad CDN a weithredir, gan gynnig cynsodi tystysgrifau'n awtomatig ar CDN/ESA Alibaba Cloud, SaaS Cloudflare a EdgeOne Tencent Cloud, a glanhau tystysgrifau cwm sydd wedi dod i ben yn ddigrini.
- Gwthio TCP: Mae'n cefnogi gwthio tystysgrifau i bwyntiau terfyn alladol sydd wedi eu cyfraddio; pan weithredir pwynt neu ddiweddarir tystysgrif, bydd y treiswr `anydb.invoke('/cert/push')` yn golygu'r gweithlwyth gwthio'n awtomatig.

## Rhybuddion a Thrawiad Gwallau

- Pan mae ail-ychwanegiadau tasgau allan, gwthio neu glanhau dyddiol yn gorffen, caiff eu hysgrifennu i `ops.err_log` a chaff ffwythiant rhybudd ei olygu drwy'r treiswr `anydb.invoke('/cert/alert')` i anfon hysbysiad.
- Os yw ffwythiant ddim ar gael dros dro, bydd y dasg sganiad parodol `cert-scan` a gofrestrwyd yn cymryd drosodd tasgau ar gefn yn awtomatig ar ôl i'r ffwythiant adfer.
- Gallwch chwilio `anydb.trigger_error` am fethiannau neu gofnodion treiswyr atal cylchoedd sy'n gysylltiedig ag ymfud y treiswyr eu hunain, yn ôl [Treiswyr Galw Ffwythiannau](../fn/trigger.md).

## Camau Nesaf

- [Agor a Rhaddio](./provision.md): Edrych yn ôl ar gamau rhaddio'r tabl cyflwr tystysgrif, treiswyr a thasgau parodol.
- [Agor Bost a Dilysu Enw Parth](../mail/provision.md): Defnyddiwch y tystysgrif enw parth sydd wedi'i paratoi'n awtomatig i weithredu anfon a derbyn amgueddig.
