# Runtimu ya Kazi na Huduma za Upanuzi

Juu ya msingi wa hifadhi ya vitu na hifadhi ya taarifa ya uhusiano, AnyDB inajumuisha katika mchakato mmoja runtumu ya kazi isiyo na server, majira ya kudhibitiwa ya usambazaji, na msingi wa mawasiliano na huduma ya jina la domain linalotumika kawaida kwenye upakani wa tovuti.

## Tabaka la Runtimu ya Kazi Isiyo na Server

Imejumuisha injini ya chanzo huru cha Cloudflare [workerd](https://github.com/cloudflare/workerd) kama runtumu ya kazi isiyo na server, inayowaruhusu kuteleza kodi ya JavaScript na WebAssembly moja kwa moja, na kuwezesha wakala na watoa programu kuweka mantiki ya biashara karibu na data.

- Uwasilisho wa moja kwa moja ndani ya mchakato mmoja kwenye hifadhi ya taarifa, hifadhi ya vitu na barua pepe:

  Kazi husoma ndani ya mzunguko mmoja wa huduma wa AnyDB, na kwa kuunganishwa kwa ndani unaweza kufikia moja kwa moja hifadhi ya taarifa ya shirika lako (soma tu au soma naandika), hifadhi ya vitu na uwezo wa kutuma barua pepe.

  Kodi ya biashara sio lazima tena kukusanya mfululuo wa muunganisho wa nje na usiri wa huduma za kati nyingi, pia inaondoa uchezo wa ziada wa kupitia kigambino cha mtandao wa nje.

  Pia inatoa usimamizi wa usiri wa kumbea, ombi za `fetch` za kawaida na udhibiti wa sera za mtandao wa kutoka nje.

- Utelezi wa atomiki na kufanyika kwa matukio ya mwingiliano:

  Kamari za kodi hutumwa na kubadilishwa kwa atomiki kulingana na orodha ya toleo, wakati wa utelezi muundo wa majira ya kudhibitiwa ya uhusiano husawazishwa kiotomatiki.

  Mbinu ya kufanyika kwa matukio inayotegemea sifa ya kutuma ya mwingiliano wa hifadhi ya taarifa: wakati biashara inanyesha kwenye hifadhi ya taarifa, matukio ya kufanyika yanarejishwa ndani ya mwingiliano mmoja, ili kuhakikisha kuwa kuthibitisha data na kufanyika kwa kazi ni sawa kwa ukwasi; kushindwa kwa kutuma kunatawazishwa kiotomatiki kwa mbinu ya kufutia hatua.

- Utenganishaji wa watumiaji wengi na usimamizi wa rasilimali:

  Inaendeshwa kwenye sanduku la V8 lililoingizwa, inadhibiti idadi ya mifano zinazofanyika kwa pamoja kulingana na kiini, na kurekebisha kumbukumbu ya mfano mmoja (msingi 64 MB) na kikomo cha muda wa kuteleza mara moja (msingi sekunde 30), ili kuzuia skiripu za kufutia kutishia nodi.

## Tabaka la Majira ya Kudhibitiwa

Tabaka la kudhibitiwa kwa umoja lililojengwa juu ya msingi wa hifadhi ya kizige na thamani ya usambazaji, injini moja inajumuisha kwa pamoja majira ya awamu za hifadhi ya taarifa na kufanyika kwa wakati maalum kwa kazi zisizo na server, bila hitaji la kuteleza mfumo wa kudhibitiwa wa nje wa kimuungano.

- Ulinganifu na `pg_cron` na kudhibitiwa kati ya huduma:

  Ndani ya hifadhi ya taarifa ina ulinganifu wa asili na `pg_cron` 1.6, kwa SQL ya kawaida unaweza kufanya kazi na majira ya awamu na majira ya kudhibitiwa ya mara moja, na pia unaweza kutafuta historia ya utelezi.

  Injini hiyo ile ya kudhibitiwa pia inaweza kufanyia moja kwa moja kazi zisizo na server au mzunguko wa matukio kulingana na mpango, inafaa kwa kusafisha data kwa wakati, kuripoti kwa wakati maalum na kufanyia wakala kwa wakati maalum.

- Kuzuia kufanyika tena kwa usambazaji na kujirekebisha:

  Hali ya kudhibitiwa inahifadhiwa kwa kudumu kwenye vipande vya hifadhi ya kizige na thamani ya usambazaji, ikilinganishwa na kizuizi cha kipindi cha vipande na mkataba wa janga (msingi sekunde 30) kufikisha utelezi.

  Kila janga la hadi muda linatengwa mara moja tu na nodi kuu halali katika hatua ileile ya muda; ikiwa nodi ya kuteleza inavunjika nusi, baada ya kikomo cha mkataba kupita, nodi nyingine inachukua kiotomatiki, ikilinganisha kutohumisha na kutokufanyika mara mbili.

- Kufanyika kwa matukio na udhibiti wa kufanyika kwa pamoja:

  Mzunguko wa kudhibitiwa unang'oa na kuamisha kwa usahihi kwa wakati wa kwanza wa kumalizika, unatoa jibu mara moja wakati majira mapya yanaandikishwa au vipande vinabadilishwa, ukizuia mzunguko mwingi wa utafutaji utupu unaotumia CPU; pia unakamata idadi ya juu zaidi ya kufanyika kwa pamoja kwenye kompyuta moja, kizuia kufanyika kwa pamoja kutisha mzunguko wa chini。

## Barua pepe, sertifiki na ufufanyaji wa majina ya domain

Kwa hali ya "kutenga tovuti kamili kwa maneno matatu", unaweza kuweka kazi kwa mahitaji ili kukamilisha msingi wa mtandao na mawasiliano linalotumika kawaida kwenye upakani wa tovuti, ukiwa na uhifadhi mmoja na mifumo ya ruhusa za watumiaji wengi:

- Huduma ya barua pepe: Kuwekwa kwa mahitaji uwezo wa kupokea na kutuma barua pepe, na inashirikiana na kazi zisizo na server kuchakata barua pepe.
- Ombi la otomatiki la sertifiki: Uthibitisho, uhifadhi na utengenezo wa sertifiki za TLS za jina la domain kwa pamoja, kurahisisha utendaji wa HTTPS ya majina mengi。
- Ufufanyaji wa jina la domain la uaminifu: Huduma ya ufufanyaji wa jina la domain la uaminifu ya UDP/TCP inayojengwa ndani, ikilinda hifadhi ya taarifa na hifadhi ya vitu ili kufufuisha tovuti kwa nafasi moja。

## Hatua Ifuatayo

- [Muhtasari wa Mfumo](./overview.md): Kurudia muundo wa vitambaa, usimamizi wa watumiaji wengi na mifumo ya kushirikiana kati ya vitambaa vyote。
- [Mazingira ya Uandishi](../deploy/dev.md): Kuanzisha nodi moja kwa haria kwa Docker。
- [Marejeo ya Muundo](../deploy/config.md): Tazama maelezo ya muundo wa `worker.nt`, `cron.nt`, `mail.nt` na `dns.nt`。
- [Kuanzisha na Kuteleza Runtimu ya Kazi](../fn/provision.md): Kutuma kazi, kusanisi muundo wa muda na usimamizi wa usiri。
- [Ufufanyaji wa Jina la Domain](../dns/provision.md): Eneli za uaminifu, rekodi na rekodi zinazoundwa。
- [Otomatiki ya Sertifiki](../cert/provision.md): Uthibitisho na uendelezaji wa otomatiki na kupakishwa kwa joto bila kuanzisha tena。
- [Huduma ya Barua Pepe](../mail/provision.md): Kuanzisha huduma ya barua pepe, uthibitisho wa jina la domain na usanisi wa akaunti za mzunguko。
