# Warmhlaai en multi-eindpunte-duwsing

Nadat 'n sertifikaat uitgesteek of vernuw is, versprei AnyDB outomaties sertifikate na interne dienste en eksterne randknoppe, om handmatige kopieë van privatsleutels of herstart van produksieprosesse te vermy.

## Nul-herstart-integrasie met die e-posdiens

Die AnyDB e-posdiens (`465` implisiete TLS en `587` eksplisiete STARTTLS) lees versleutel-gestoor sertifikate en privatsleutels direk uit die stelseltable `anydb.tls_cert_store`:

- Nadat die outomatise sertifikaat-vloei die uitsteek of vernuwing voltooi, word die nuutste sertifikaat na `anydb.tls_cert_store` geskryf.
- Wanneer die e-posdiens 'n sertifikaatweergawe-opdatering opspoor, laai dit outomaties warm op; produksieverbindings word nie onderbreek nie en geen prosese hoef herstart te word nie.
- Om sertifikate handmatig of deur 'n eksterne pyplyn te skryf, kan die administrasiepoort-koppelvlak `POST /api/v1/tls-cert/upsert` aangeroep word (toekomste weergawes sal versleutelde SQL-funksies beskikbaar stel, sien [Beheervlak-opdeling en tokens](../deploy/control.md)).

## Wolk-CDN-koppeling en TCP-duwsing

- CDN-koppeling: Wanneer 'n sertifikaat bygevoeg of opgedateer word, genereer die ontganger nuwe geslagsopdragte vir alle aktiewe CDN-koppelings, met ondersteuning vir Alibaba Cloud CDN / ESA, Cloudflare SaaS en Tencent Cloud EdgeOne vir outomatiese sertifikaatsinkronisasie en daaglikse skoonmaak van verouderde wolk-sertifikate.
- TCP-duwsing: Ondersteuning vir die duw van sertifikate na konfigureerde eksterne teindpunte; wanneer 'n teindpunt geaktiveer word of 'n sertifikaat opgedateer word, word die duwsingsvloeie outomaties opgewek deur die ontganger `anydb.invoke('/cert/push')`.

## Alarme en stroombelaming

- Nadat herpogings vir uitsteek, duw of daaglikse skoonmaak uitgeput is, word dit na `ops.err_log` geskryf en die alarmfunksie word opgewek deur die ontganger `anydb.invoke('/cert/alert')` om 'n kennisgewing te stuur.
- As 'n funksie tydelik onbeskikbaar is, neem die geregistreerde skedule-askoop `cert-scan` outomaties die oorkomende opdragte oor nadat die funksie herstel is.
- Fout- of ringbeskerming-meltingsrekords wat verband hou met die ontganger-lewering self, kan in `anydb.trigger_error` nagegaan word soos beskryf in [Ontganger-roep-funksies](../fn/trigger.md).

## Volgende stappe

- [Aktivering en uitrol](./provision.md): Kyk terug na die uitrolstappe vir die sertifikaat-statustabel, ontgangers en skedule-opdragte.
- [E-pos-aktivering en domeinverifikasie](../mail/provision.md): Gebruik die outomaties reggestelde domein-sertifikate om versleutelde uitsending en ontfanging te aktiveer.
