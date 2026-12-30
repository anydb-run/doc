# Hot-Loading na Uhamisho Kwa Vipengele Nyingi

Baada ya utoaji au utoaji upya wa vyeti kukamilika, AnyDB itasambaza kiotomatiki vyeti kwenye huduma za ndani na nodi za pwani nje, na hivyo kumpisha upakishaji wa vidonge siri kwa mkono au kufungua upya michakato inayofanya kazi mtandaoni.

## Uhusishaji usiohitaji Kufungua Upya na Huduma ya Barua pepe

Huduma ya barua pepe ya AnyDB （`465` TLS isiyo wazi na `587` STARTTLS iliyo wazi） inasoma vyeti na vidonge siri vilivyosakindwa na kuhifadhiwa kwa usalama moja kwa moja kutoka jedwali la mifumo `anydb.tls_cert_store`:

- Baada ya mchakato wa kugawanya vyeti kwa kiotomatiki kukamilisha utoaji au utoaji upya, vyeti hicho hicho hicho hicho hicho vinawekwa kwenye `anydb.tls_cert_store`.
- Muda wa huduma ya barua pepe ilitambua sasisho la toleo la vyeti, inafanya uingizaji wa hot-load kwa kiotomatiki; mwingiliano wa mtandaoni hauhitaji kukatishwa, na hakuna haja ya kufungua upya michakato.
- Ikiwa unahitaji kuandika vyeti kwa mkono au kupitia mchakato wa nje, unaweza pia kufungia interface ya port ya usimamizi `POST /api/v1/tls-cert/upsert`（katika vito vyote vijazo, kazi za SQL zenye usalama zitatoshelewa kwa wakati huo huo, angali [Mchakato wa Usimamizi na Vitambulisho](../deploy/control.md)）.

## Ufunguaji wa CDN ya Wingu na Uhamisho wa TCP

- Ufunguaji wa CDN: Ili vyeti vizidimishwe au kusasa, kizuizi kinazalisha kazi mpya za kizazi kwa ufunguaji wote wa CDN uliowashwa, ikitoa usaidizi kwa Aliyun CDN / ESA, Cloudflare SaaS na Tencent Cloud EdgeOne kupata usafirishaji wa vyeti kwa kiotomatiki na kusafisha vyeti vya wavuti vilivyoisha muda kwa siku.
- Uhamisho wa TCP: Kutumia vyeti kuelekea kwenye mipaka ya nje iliyowekwa inaruhusiwa; wale ambao wanawasha kilele au kusasa vyeti wanafunika mchakato wa uthibitishaji kupitia kizuizi `anydb.invoke('/cert/push')` kwa kiotomatiki.

## Vitambulisho na Utafutaji Tatizo

- Baada ya kila jaribio la kushindwa katika utoaji, usafirishaji, au kazi ya usafishaji wa kila siku, huandikishwa kwenye `ops.err_log` na kupitia kizuizi `anydb.invoke('/cert/alert')` kufunika kazi ya vitambulisho ili kutuma arifa.
- Ikiwa kazi haipo katika hali ya kutumika kwa wakati, kazi ya kutafuta katika siku maalum iliyoandikishwa `cert-scan` itaendelea kufanikiwa kama msimamizi wa kugawanywa mabado ya kazi zisizowahi kwa kiotomatiki baada ya kazi hiyo kupona.
- Kushindwa au rekodi za kumfuta kizuizi kama huo kugawanyika, zinaweza kupitiwa kinyume kulingana na [Kuzuia Kugawanyika](../fn/trigger.md) kwenye `anydb.trigger_error`.

## Hatua Zifuatazo

- [Kutolewa na Uwekaji](./provision.md): Rudi na kuingilia hatua za uwekaji wa jedwali la hali ya vyeti, kizuizi, na mabado ya kazi ya mtaala.
- [Kutolewa kwa Barua Pepe na Uthibitishaji wa Domain](../mail/provision.md): Tumia vyeti vya domain vilivyo tayari kwa kiotomatiki ili kuanzisha utumishaji na kupokea barua pepe kwa usalama.
