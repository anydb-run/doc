# Funtzio-runtimea eta hedapen zerbitzuak

Objektu biltegiratzailearen eta erlazio datu-basearen oinarriaren gainean, AnyDB prozesu berean integratzen ditu serverless funtzio-runtimea, banatutako denbora-tasak eta web-guneen atzealdean ohikoak diren komunikazio- eta domenio-infraegiturak.

## Serverless funtzio-runtime maila

Cloudflare-ren kode irekiko [workerd](https://github.com/cloudflare/workerd) motorra integratzen da serverless funtzio-runtime gisa, JavaScript eta WebAssembly kodea zuzenean abiarazteko aukera emanez, agenteek eta garatzaileek negozio-logika zuzenean datuen ondoan deploy dezaten.

- Prozesu berean datu-basearekin, objektu biltegiratzailearekin eta e-postarekin zuzeneko konexioa:

  Funtzioak AnyDB-ren zerbitzu-sistema berean exekutatzen dira; barneko binden bidez, zuzenean sar ditzake erakundearen datu-basea (irakurketa-sobera edo irakur-erdi), objektu biltegiratzaileko kubilla eta e-posta bidalketa-gaitasuna.

  Negozio-kodeak ez du berriro kanpoko konektio-kateak eta hirugarrenetako API gako multzoak osatu behar, eta kanpoko sare-gainaztearen gehiko atzerapena ere ez du.

  Gainera, enkriptazio-gako kudeaketa, estandarra den `fetch` eskaera eta kanpora doazen sare-estrategia kontrola eskaintzen ditu.

- Argitalpen atomikoa eta transakzio-gertaka aktibaketa:

  Kode-paketeak bertsio-zerrendarekin argitalpen atomikoan argitbatzen eta aldatzen dira; deployean, erlazionatutako denbora-tasen konfigurazioa automatikoki sinkronizatzen da.

  Datu-base transakzioen posta-kaxaan oinarritutako barneko gertaka aktibaketa-mekanismoa: negozio-kodeak datu-basean idazten duenean, transakzio berean aktibaketa-gertakia erregistratzen da, datuen berresteketa eta funtzioren aktibaketa estuki bat egotea bermatuz; biltegiratzean akatsak gertatzen direnean, esponentzial atzerapenarekin automatikoki saiatzen da berriz.

- Anitz-inquilinok isolamendua eta baliabide-mugak:

  V8 isolatutako sandbokean abiarazten da; nukleoen arabera paralelismo-stantzia kopurua kontrolatzen da, eta instantzia bakoitzaren memoria (lehiakorra 64 MB) eta exekuzio bakarreko denbora-muga (lehiakorra 30 segundo) mugaratzen dira, akats-askerak nodoak erortzea saihesteko.

## Denbora-tasa maila

Banatutako clave-balio oinarrian eraikitako eskema-maila bakarra; motor berean, datu-baseen denbora-tasak eta serverless funtzioten denbora-aktibaketa estali egiten ditu, kanpoko eskema-sistema banaka deploytu behar ez izateko.

- Egokitasun `pg_cron` eta zerbitzu arteko eskemaketa:

  Datu-base barruan, `pg_cron` 1.6 moduan egokia da; SQL estandarrarekin denbora-tasak eta behin-kotan egindako denbora-tasak kudea daitezke, eta exekuzio-istoria kontsulta daiteke.

  Eskema-motor bereak, gainera, plana jarraian serverless funtziok edo gertaera-urrilak zuzenean aktiba ditzake, datu garbiketa periodikoak, orrialde agregazioak eta agenteen denbora-aktibaketa egokienak direla.

- Banatutako bikoiztasun-eragozketa eta akats-berreskurapena:

  Eskema-egoera banatutako clave-balio zatiketetan gordetzen da; zatiketaren epocha-eragozketa eta lasterketa (lehiakorra 30 segundo) erabiliz exekuzioa esleitzen da.

  Irristaldiko laster bakoitza unedo berean, lege-primario batek bakarrik behin esleitzen du; exekuzio-nodoa erdibidean erortzen bada, lasterketa iraungitzean beste nodo batek automatikoki hartzen du, ez ezkututik exekutatzen eta ez bikoiztuz.

- Gertaera-aktibaketa eta paralelismo-kontrola:

  Eskema-zikloa, lehen irristaldiko unera zehazki lo egiten du; laster berriak idazten edo zatiketak aldatzen direnean, berehala erantzuten du, pollingu altuaren CPU-kostua saihesten; eta, gainera, makinan paralelismo-muga ezartzen da, beherako zerbitzuak erortzea saihesteko.

## E-posta, ziurtagiriak eta domenio konponketa

"Ezpidetara web orrialde osoa linean jartzea" eszenatokorrean, behar izanez gero gaitu eta web-guneen atzealdean ohikoak diren sare- eta komunikazio-infraegiturak osatu, biltegiratze eta anitz-inquilinok baimen-sistema berean partekatuz:

- E-posta zerbitzua: sarrera-posta jasotzeko eta irteera-posta bidaltzeko gaitasunak behar izanez gero gaitu, serverless funtzioren e-posta-prozesamenduekin lotura posible da.
- Ziurtagiri automatikoko eskakizuna: domenio TLS ziurtagiriak zentralizatuta balidatu, gordu eta banatu, anitz-domenio HTTPS mantentzea sinplifikatuz.
- Eskumenetsu dominio konponketa: barneko UDP/TCP eskumenetsu DNS zerbitza, datu-basearekin eta objektu biltegiratzailearekin bat etortzen baita gune ostalkizunerako.

## Hurrengo urratsak

- [Arkitektura orokorra](./overview.md): maila-egitura, anitz-inquilinok gobernantza eta maila arteko integrazio-mekanismoak berriro ikus.
- [Garapen ingurunea](../deploy/dev.md): Docker-rekin nodo bakarra azkar abiarazi.
- [Konfigurazio-fichielen erreferentzia](../deploy/config.md): `worker.nt`, `cron.nt`, `mail.nt` eta `dns.nt` konfigurazio-instrukzioak ikus.
- [Funtzio-runtimea gaitzea eta deploytea](../fn/provision.md): funtziok argitbatu, denbora-ehpenak konfiguratu eta gakok kudeatu.
- [Dominio konponketa](../dns/provision.md): eskumenetsu-eremuak, erregistroak eta dinamiko sintesi-erregistroak.
- [Ziurtagiri automatizazioa](../cert/provision.md): automatiko sinadura berrizpena eta zero-reboot bero-karga.
- [E-posta zerbitzua](../mail/provision.md): e-posta zerbitzua gaitu, dominio balidazioa eta bide-lagundu kontu konfigurazioa.
