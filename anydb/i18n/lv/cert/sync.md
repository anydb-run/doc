# Dinamiskā ielāde un daudzgālu pārraida

Pēc sertifikāta izdošanas vai atjaunošanas pabeigšanas AnyDB automātiski izplatīs sertifikātus iekšējiem pakalpojumiem un ārējiem malu mezgliem, lai izvairītos no privāto atslēgu manuālas kopēšanas vai tiešraides procesu restartēšanas.

## Sasaiste ar e-pasta pakalpojumu bez restartēšanas

AnyDB e-pasta pakalpojums (`465` implīcija TLS un `587` eksplīcija STARTTLS) tieši no sistēmas tabulas `anydb.tls_cert_store` lasa šifrētos uzglabātos sertifikātus un privātās atslēgas:

- Pēc sertifikātu automatizācijas procesa izdošanas vai atjaunošanas pabeigšanas jaunākais sertifikāts tiek ierakstīts tabulā `anydb.tls_cert_store`.
- E-pasta pakalpojums, konstatējot sertifikāta versijas atjaunojumu, automātiski veic dinamisko ielādi — tiešraides savienojumiem nav jāpārtrauc, un procesu restartēšana nav nepieciešama.
- Ja sertifikāts jāieraksta manuāli vai ar ārēju ūdensplūsmu, var izsaukt administrācijas porta

## Mākoņa CDN saistīšana un TCP piegāde

- CDN saistīšana: pievienojot jaunu sertifikātu vai to atjaunojot, trigeris visiem iespējotajiem CDN saistījumiem ģenerē jaunās paaudzes uzdevumus; atbalsta Alibaba Cloud CDN / ESA, Cloudflare SaaS un Tencent Cloud EdgeOne automātisku sertifikātu sinhronizāciju un ikdienas notīrīšanu noaudejušiem sertifikātiem mākonī.
- TCP piegāde: atbalsta sertifikātu piegādi konfigurētajiem ārējiem mērķa punktiem; iespējojot mērķi vai atjaunojot sertifikātu, trigeris `anydb.invoke('/cert/push')` automātiski aktivizē piegādes plūsmu.

## Brīdinājumi un kļūdu meklēšana

- Pēc izsniegšanas, nospiešanas vai ikdienas tīrīšanas uzdevuma atkārtoto mēģinājumu izsistešanas tiek rakstīts ieraksts `ops.err_log`, un trigeris `anydb.invoke('/cert/alert')` pamoda brīdinājuma funkciju paziņojumu nosūtīšanai.
- Ja funkcija pagaidu laiku nav pieejama, reģistrētais planotais skenēšanas uzdevums `cert-scan` pēc funkcijas atjaunošanas automātiski kā drošības tīkls pārņem tos uzdevumus, kas joprojām gaida apstrādi.
- Kļūdas, kas saistītas ar paša trigeru nodošanu, vai cietu aizsardzības bloķēšanas reģistrus var meklēt `anydb.trigger_error`, izmantojot [trigeru, kas izsauk funkciju](../fn/trigger.md).

## Nākamie soļi

- [Ieslēgšana un izvietošana](./provision.md): skatieties atpakaļ uz sertifikātu statusa tabulas, trigeru un planoto uzdevumu izvietojuma soļiem.
- [E-pasta ieslēgšana un domēna verifikācija](../mail/provision.md): izmantojot automātiski sagatavoto domēna sertifikātu, ieslēgt šifrētu sūšanu un saņemšanu.
