# Tabaka ya Hifadhidata Mahusiano

Juu ya tabaka la hifadhidata ya vitu, tunajenga hifadhidata mahusiano iliyogawanywa inayolingana asili na PostgreSQL, ikilenga urahisi wa kifaa kimoja na uwezo wa kupanua kwa kando.

## Ulinganifu na PostgreSQL

- Ulinganifu wa asili wa itifaki na ikolojia:

  Inalingana moja kwa moja na itifaki ya waya ya PostgreSQL; unaweza kuunganishwa bila tatizo kupitia `psql` na bidhaa zilizopo za lugha mbalimbali bila kuhitaji kubadilisha msimbo wa biashara.

  Inaunga mkono maamuzi kamili, uboreshaji wa mahojiano, ubadilishaji wa meza mtandaoni na nakala ya kimantiki; mbali na kutoa kama hifadhidata kuu huru, pia unaweza kufuatilia mtiririko wa nakala ya kimantiki wa PostgreSQL iliyoipo kwa ajili ya nakala rudufu, mgawanyo wa maombi ya kusoma tu, au uhamishaji laini.

- Viambatisho vilivyojengewa ndani na vinavyotumika mara moja:

  Tumeanzisha upya kwa Rust viambatisho vya PostgreSQL vinavyotumiwa sana hivi, tukuviunda moja kwa moja ndani ya injini; hakuna haja ya kusakinisha maktaba za dinamikali za nje, na unaweza kuvifungua kwa kutekeleza `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): Uhifadhi wa vekta na utafutaji wa ufanano, unaotumiwa kwa kumbukumbu za ajen mwenendo na utafutaji wa kimaanisha.
  - [pg_cron](https://github.com/citusdata/pg_cron): Majukumu ya muda yaliyojengwa ndani ya hifadhidata, yanayotekeleza SQL mara kwa mara kwa kutumia lugha sanifu ya Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Ulinganishaji wa maandishi kwa njia ya ukamilifu na utafutaji wa ufanano kwa kutumia trigramu.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Vitendaji vya kawaida vya uifungishaji na ufungashaji, kama vile hashing, uifungishaji na muhtasari wa siri.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Huzalisha UUID za kitambulisho kipekee duniani katika maumbo mbalimbali ya msingi.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Aina ya mfululizo inayopuuza tofauti ya herufu kubwa na ndogo, inayotumiwa mara nyingi kwa anwani za barua pepe na majina ya watumiaji.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Huondoa alama za msisitizo kutoka kwa herufu za lugha mbalimbali ili kurahisisha utafutaji uliojumuishwa.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Hukokotoa umbali wa urekebishaji wa mfululizo na kiasi cha ufanano wa matamshi.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Huhifadhi mkusanyiko hafifu wa jozi funguo-thamani ndani ya safu moja.

  Zaidi ya hayo, injini inaunga mkono asili utafutaji kamili wa maandishi kwa Kichina na lugha nyingine, na pia inatoa tabaka la asili la upanuzi wa C ili kuweza kuyaapakia viambatisho vya PostgreSQL vya nje kadiri inavyohitajika.

## Injini ya Funguo-Thamani Iliyoundwa Juu ya Hifadhidata ya Vitu

- Injini iliyogawanywa iliyojengwa juu ya hifadhidata ya vitu (tazama [SlateDB](https://github.com/slatedb/slatedb)):

  Hifadhidata za jadi huandika meza na fahirisi moja kwa moja kama mkusanyiko wa faili za ndani, hivyo kuzuiwa na uwezo wa kifaa kimoja na idadi ya vinywele vya faili.

  AnyDB, ikifuata wazo la [SlateDB](https://github.com/slatedb/slatedb), huunda injini ya LSM iliyogawanywa moja kwa moja juu ya tabaka la hifadhidata ya vitu: uandikivu huanza kwa kuweka kwenye logi ya kuandikia mapema, na baada ya data kuandikwa kwenye diski huzalisha faili zisizobadilika za data zilizoandaliwa na orodha ya toleo; zote huhifadhiwa katika tabaka la hifadhidata ya vitu.

  Ikilinganishwa na hifadhidata za jadi zilizogawanywa zenye nakala tatu (ambapo data huhifadhiwa katika nakala tatu, kila moja ikiunganishwa tena kwa kujirudia), uwekaji moja kwa moja juu ya tabaka la hifadhidata ya vitu hupokea asili faida za msimbo wa uondoaji hitilafu na ukandamizaji wa kupendeza; nafasi kwenye diski hupunguzwa kwa zaidi ya nusu, na pia huondoa upotevu wa ziada wa uandikivu na nguvu ya kompyuta unaosababishwa na kuunganisha tena nakala nyingi.

  Uunganishaji wa faili za data kwenye mandharinyuma na ukusanyaji wa takataka huhitaji kutekelezwa mara moja tu; pia unaweza kugawanywa na kuendeshwa kiotomatiki na mchakato huru `anydb-compactd` uliojengwa kwenye mashine za bei nafuu kwa ajili ya kufanyika kwa usynkoni, bila kuteka CPU na upana wa bendi wa diski wa mahojiano ya mtandaoni.

- Ujumuishaji wa hifadhidata ya vitu na injini ya hifadhidata, ukiwa bila gharama ya mawasiliano ya mbali:

  Suluhisho zinazotumiwa sana sokoni za "hifadhidata pamoja na hifadhidata ya vitu ya wingu" hutumia mawasiliano ya HTTPS kuelekea huduma ya nje ya S3 kila mara logi inapohifadhiwa au data baridi inaporudishwa; mchakato huu unaofanyika kupitia utafutaji wa jina la kikoa, mkubaliano wa uifungishaji, uthibitishaji wa saini na uendeshaji kupitia lango, ombi moja kwa kawaida huchukua milisecundo 10 hadi 50, huku matokeo ya mwisho mara nyingi kifikia zaidi ya milisecundo 50 hadi 150. Uandikivu wa mara kwa mara pia husababisha gharama kubwa za mawasiliano ya API.

  AnyDB huunganisha hifadhidata ya vitu na injini ya hifadhidata katika mfumo mmoja, hivyo kuondoa kabisa njia ya lango la nje la S3:

  Kwenye kifaa kimoja au nodi inayounganisha uchakataji na hifadhidata, injini ya hifadhidata hutumia moja kwa moja tabaka la hifadhidata ya vitu ndani ya mchakato mmoja, bila gharama yoyote ya uundaji wa data ya mtandao na kwa kutumia moja kwa moja uandikivu na usomaji wa NVMe wa ndani; safari ya kwenda na kurudi ya ombi moja huchukua takribani milisecundo 0.1 hadi 0.5.

  Katika kikundi cha nodi nyingi, hata wakati wa kuandika na kusoma kati ya mashine tofauti, nodi hujisambazana moja kwa moja kwa kutumia muunganiko wa muda mrefu wa data ya binary ya QUIC yenye gharama ndogo (ndani ya mtandao wa ndani, mawasiliano ya moja kwa moja yasiyo na uifungishaji hutumiwa chini ya ukaguzi wa CRC32C, huku uifungishaji na uthibitishaji wa TLS pande mbili ukiwasha kadiri inavyohitajika kwenye mtandao wa umma); ndani ya mtandao wa eneo, safari ya kwenda na kurudi kwa kawaida huchukua milisecundo 0.5 hadi 2.

  Kwa makadirio ya jumla, ikilinganishwa na usanifu unaotumia hifadhidata ya vitu ya wingu ya nje, AnyDB hupunguza kwa kawaida kuchelewa kwa njia kuu mbili—usawazishaji na uwekaji wa logi za maamuzi pamoja na kurudishwa kwa data baridi—kwa mara 10 hadi 50 (kutoka milisecundo kadhaa hadi chini ya milisecundo 1 au milisecundo 1 hadi 2), huku ikiondoa kabisa gharama za ombi moja baada ya jingine za hifadhidata ya vitu ya nje.

  Katika majaribio halisi ya kipimo cha YCSB kwa vichwa 8, kuchelewa kwa kati kwa uchunguzi wa pointi wa SQL kutoka mwanzo hadi mwisho ni takribani milisecundo 0.13, huku kuchelewa kwa kati chini ya mzigo mseto wa uandikivu na usomaji ukiwa takribani milisecundo 0.86; mwitikio wa jumla unakaribia kiwango cha hifadhidata ya ndani.

## Kachio Mseto wa Viwango Viwili na Usomaji Baridi Kadiri Inavyohitajika

- Kachio mseto wa viwango viwili kwa kutumia kumbukumbu na diski ya ndani (tazama [foyer](https://github.com/foyer-rs/foyer)):

  Ili kuunganisha gharama ndogo na uwezo usio na kikomo wa hifadhidata ya vitu na kuchelewa kwa chini kama hifadhidata ya ndani, injini, ikifuata [foyer](https://github.com/foyer-rs/foyer), imeanzisha kachio mseto wa viwango viwili usiotumia kufulu kwa kila kichwa.

  Kiwango cha kwanza hutumia kachio ya `S3-FIFO` iliyoko kwenye kumbukumbu, huku kiwango cha pili kikitumia kachio ya diski ya eneo ya NVMe ya ndani; kwa kutumia kichujio cha marudio, ni sehemu za data maarufu zinazofikiwa tena na tena pekee ndizo zinazoruhusiwa kuingia kwenye diski, ili kuepuka ukaguzi wa mara moja wa meza kubwa kutoa matokeo ya kupoteza kachio maarufu.

  Maombi ya kurudisha sehemu ileile ya data kwa wakati mmoja pia huunganishwa na kuondolewa kiotomatiki, ili kuzuia kachio kuporomoka kutokana na kupoteza data maarufu.

- Usomaji baridi wa undani kadiri inavyohitajika:

  Wakati uchunguzi baridi haupati data kwenye kachio, hakuna haja ya kupakua faili nzima ya data.

  Uchunguzi wa pointi hupakua data kwa usahihi kulingana na sehemu ya data ya kawaida ya 16 KB (inayoweza kurekebishwa kutoka 4 KB hadi 64 KB); wakati wa kusoma kwa mara ya kwanza sehemu ya nyuma ya faili baridi, fahirisi na kichujio huvurugwa pamoja kwa sehemu ya 64 KB.

  Ukaguzi wa masafa hukuwa huunganisha sehemu zilizo karibu na kuunda usomaji mfululizo wa hadi 1 MB, huku ukilenga zote kuchelewa wakati wa kuanza na kasi ya upakiaji wa mfululizo.

## Uchakataji Usio na Hali na Uhakikisho wa Uhifadhi wa Kudumu

- Tabaka la ukokotoaji halina hali; linaweza kupanuliwa au kupunguzwa wakati wowote, na kushindwa hakina matokeo:

  Gateway ya SQL inayohusika na uunganishaji na utekelezaji wa maombi, halina hali kabisa; haishiriki data yoyote ya kudumu ndani, na nodi zinaweza kuongezwa au kupunguzwa wakati wowote kulingana na mkondo.

  Nodi za ukokotoaji za key-value zinazobeba uandikaji na usomaji wa vipande pia hazitegemei diski ya ndani kuhifadhi data rasmi: vibarua vya uandikaji vya kumbukumbu na kacheshi za viwango viwili ni tabaka za kuoresha tu zinazoweza kufutwa wakati wowote; nodi hutumia kipande tu kupitia haki ya kipekee yenye mkataba wa muda.

  Nodi yoyote ya ukokotoaji ikikatwa umeme, kuuawa au kuondolewa moja kwa moja, hakuna haja ya kuokoa kwa mkono wala kunakili diski ya ndani.

  Baada ya mkataba wa muda wa nodi ya zamani kumalizika (kwa uwazi sekunde 15, unaweza kusanidiwa kulingana na mahitaji) au nodi kujitoa kwa hiari na kushinda, nodi nyingine kwenye kundi huchukua kipande moja kwa moja: kwanza huongeza namba ya zama kwa njia ya atomiki katika tabaka la uhifadhi wa vitu ili kuweka kizuizi na kukataa moja kwa moja uandikaji uliochelewa ambao nodi ya zamani ingeweza kuacha, kuzuia mgongano wa hali; kisha husoma orodha ya hivi karibuni kutoka katika uhifadhi wa vitu na kucheza upya rekodi zisizozidi kuandikwa kwenye diski, hivyo kurejesha huduma haraka.

- Uhakikisho wa kudumu (maamuzi yaliyowasilishwa hayapotei kabisa):

  Maamuzi yote ya hifadhidata ya uhusiano—iwe ya kipande kimoja au yanayovuka vipinge—lazima yapitie njia ya kuthibitisha kwa pamoja kwa usawazishaji: rekodi za awali za maamuzi mengi yanayotekelezwa kwa wakati mmoja hupangwa pamoja, na lazima zisubiri hadi ziandikwe kwenye tabaka la uhifadhi wa vitu na kupokea uthibitisho kabla ya kurudisha mteja ujio wa mafanikio ya kuthibitishwa.

  Katika kundi lenye nodi nyingi, rekodi hupitia uwekaji diski wa ziada kwenye mashine nyingi katika tabaka la chini; mradi mteja amepokea `COMMIT` kama mafanikio, hata kama nodi ya ukokotoaji ikakatwa umeme sekunde ifuatayo, data iliyowasilishwa haitapotei kabisa (kupotea sifuri kwa data), huku maamuzi yasiyowasilishwa yakirudishwa moja kwa moja baada ya kurejesha kutoka kwa hitilafu.

  Injini ya key-value ya chini pia hudumisha hali ya hiari ya kuandika kwa jumla kwa usawazishaji usio sawa, ili itumike kulingana na mahitaji katika mazingira ya kacheshi yanayoweza kuvumilia kupoteza data kwa muda mfupi sana na yanayotafuta uzalishaji wa juu kabisa; lakini maamuzi ya kawaida ya SQL huhakikisha kwa ukali uandikaji diski kwa usawazishaji.

## Utekelezaji wa maamuzi yaliyotawanyika

- Usawazishaji wa wakati usio na kituo na picha za toleo nyingi:

  AnyDB haitegemei seva huru ya usawazishaji wa wakati, hivyo kuepuka kuziba kwa kituo kimoja na safari za ziada za kutafuta muhuri wa wakati kati ya nodi.

  Kila nodi hutumia saa ya kimantiki mseto (HLC) kuzalisha muhuri wa wakati wa toleo unaokua kwa ulinganifu kote; data zote huhifadhiwa katika toleo nyingi kwa kuunganisha ufunguo na muhuri wa wakati, na maombi ya usomaji husoma moja kwa moja toleo la picha linalolingana, bila usomaji na uandikaji kuzuia kila mmoja.

- Vibarua vya uandikaji vya ndani na sehemu nyepesi za uhifadhi:

  Mabadiliko yanayofanywa wakati wa utekelezaji wa uamuzi huanza kwa kuhifadhiwa kwenye tabaka la juu la ndani, bila kuchafua hifadhi ya chini kabla ya kuthibitishwa.

  `SAVEPOINT` zilizofungwa na kurejeshwa kwa sehemu hufuta tu ufunguo uliobadilishwa na uamuzi huo mdogo; gharama inalingana na kiasi cha mabadiliko ya uamuzi huo mdogo, hivyo inafaa kwa mantiki tata ya biashara na ushughulikiaji wa hitilafu.

- Njia ya haraka isiyo na usawazishaji kwa kipande kimoja:

  Maamuzi mengi zaidi ya hifadhidata moja au kipande kimoja hayahitaji kuanzisha utaratibu tata wa kuthibitisha kwa hatua mbili.

  Wakati wa kuthibitisha, ikiwa mabadiliko yote yako ndani ya kipande kimoja, injini huhakikisha mizozo ya uandikaji na masharti ya awali kwa mpangilio ndani ya kipande hicho, kisha huandika rekodi kwenye log kwa kuthibitisha kwa pamoja kwa usawazishaji mara moja; hivyo huwa na athari ya atomiki bila kurekodi hali ya ziada ya uamuzi wala gharama ya usawazishaji kati ya nodi.

- Kuthibitisha kwa hatua mbili kulingana na mahitaji yanapovuka vipinge:

  Uamuzi unapobadilisha vipinge vingi kwa wakati mmoja, huongezwa moja kwa moja kuwa kuthibitisha kwa hatua mbili ambapo ufunguo mkuu hutumiwa kama sehemu pekee ya kuthibitisha kwa atomiki:

  Hatua ya kwanza (maandalizi): kwa wakati mmoja huandikwa misiba ya nia iliyoandikwa kwenye diski kwenye vipinge vyote vinavyohusika (ikirekodi nafasi ya ufunguo mkuu na muda wake wa kuthibitishwa), pamoja na rekodi zinazosubiri, kisha zinasawazishwa kwenye diski; ikiwa kipande chochote kinagundua mzozo, huacha mara moja na kufuta misiba ya nia.

  Hatua ya pili (kuthibitisha kwa atomiki kwa ufunguo mkuu): huandikwa hali ya kuthibitishwa pamoja na muhuri wa wakati wa kuthibitisha kwenye kipande kilipo ufunguo mkuu, kisha zinasawazishwa kwenye diski. Mara tu hatua hii inapofanikiwa, uamuzi wote uliotawanyika huwa na athari ya atomiki; hata kama nodi ya usawazishaji ingeporomoka wakati huo, maombi yanayosoma misiba ya nia iliyobaki baadaye yatachunguza moja kwa moja hali ya ufunguo mkuu, yakasukuma mbele kuthibitishwa au kufuta misiba iliyopita muda wake.

  Hatua ya tatu (kuanza kutumika kwenye vipinge vya ziada): kwa wakati mmoja, misiba ya nia kwenye vipinge vingine vinavyohusika hubadilishwa kuwa toleo rasmi la data na rekodi za misiba hufutwa.

- Kiwango kamili cha upatikanaji na misiba ya mistari ya hali ya hofu:

  Inaunga mkono asili viwango vya PostgreSQL vya `READ COMMITTED` (kwa uwazi, kila kauli husoma picha ya hivi karibuni iliyowasilishwa), `REPEATABLE READ` (upatikanaji wa picha wa kiwango cha uamuzi), na `SERIALIZABLE` iliyotawanyika (huhakikisha mkusanyiko wa usomaji na zama za masharti wakati wa kuthibitisha ili kuzuia upotokaji wa uandikaji).

  Pia inaunga mkono `SELECT ... FOR UPDATE` na `FOR SHARE` kwa misiba ya mistari ya hali ya hofu; masasisho ya mistari yenye ushindani mkubwa hupangwa moja kwa moja katika folo ya kuweka misiba, hivyo kuepuka kurudia kwa kutumia mkakati wa kutegemea bahati bila faida.

## Hifadhidata na meza zisizo na kikomo

Katika PostgreSQL ya kawaida, kila hifadhidata au meza inayoundwa huhitaji kuunda direktori mpya kwenye mfumo wa faili, faili kadhaa za kimwili, na kunakili direktori za mfumo, hivyo kutumia MB kadhaa za diski pamoja na kumbukumbu ya kudumu na vifungu vya faili vingi; kuunda maelfu au makumi ya maelfu yake kunaweza kuzibisha nodi.

Katika AnyDB, kila shirika, hifadhidata na meza ni kiambishi kidogo cha namba tu katika nafasi ya pamoja ya ufunguo uliopangwa; data zote za mistari, fahirisi na direktori za mfumo huhifadhiwa kwa utambulisho wa pamoja wa key-value.

Kuunda hifadhidata na meza hakunaundaji faili za kimwili, wala kugawia mchakato huru au kundi la kumbukumbu lisilo badilika: kuunda shirika au hifadhidata tupu huongeza takribani 1 KB tu ya metadeta kwenye diski; kuunda meza tupu huongeza metadeta ya muundo wa meza ya baadhi ya baitea tu.

Metadeta na vizuizi vya data vya wakati wa uendeshaji hupakuliwa kulingana na mahitaji na kufutwa moja kwa moja vinapokuwa visivyo na matumizi. Hata kama kuna mamilioni ya hifadhidata na meza zilizoundwa na viumbe mahiri zilizobaki zikiwa zimeshuka kwa muda mrefu kwenye kundi, gharama ya kumbukumbu karibu ni sifuri wakati hakuna maombi; maombi yanapokuwapo, huduma hujibu mara moja, na wakati biashara inapopanda sana, mfumo uleule wa vipinge wa chini huongeza uwezo kwa upana moja kwa moja.

## Mpango wa siku zijazo

Baadaye, utendaji wa protokoli za Valkey, MariaDB na Oracle utapanuliwa kwenye msingi uleule.

Hii si tu kuweka hifadhidata nyingi ndani ya mchakato mmoja, bali inatokana na muundo wa chini uliotenganishwa:

- Kutenganisha protokoli na utekelezaji wa hifadhi:

  Uhifadhi wa vitu, key-value ya maamuzi yaliyotawanyika, fahirisi, utafutaji wa maandishi yote, pamoja na mipango ya maombi ya SQL na viatekelezaji vya jumla, vyote vimejitenga na protokoli mahususi za hifadhidata.

  Kuongeza protokoli mpya ya hifadhidata kunahitaji tu kutekeleza protokoli ya mtandao na kurekebisha lugha ya kanuni inayolingana, huku ukitumia moja kwa moja kiini kilichothibitishwa cha hifadhi na utekelezaji.

- Utegemezi wa pamoja wa wateja wengi na utenganishaji wa nafasi ya ufunguo:

  Kusikiliza mtandao, utenganishaji wa mashirika, uthibitishaji wa idhini na upimaji wa matumizi ya wakati halisi vimefanywa kuwa vifaa vya jumla kulingana na aina ya injini tangu mwanzo; protokoli tofauti huhifadhi data kwa viambishi tofauti vya nafasi ya ufunguo bila kuingiliana.

  Wakati protokoli nyingi za hifadhidata zitaanzishwa baadaye, bado itahitaji tu kudumisha kundi moja la hifadhi na mfumo mmoja wa uendeshaji na matengenezo, badala ya kuweka na kuiga kila hifadhidata kando.

## Hatua inayofuata

- [Muda wa uendeshaji wa vitendaji na huduma za ziada](./runtime.md): Jifunze kuhusu vitendaji visivyo na seva ndani ya mchakato mmoja, majukumu ya muda na miundo ya msingi ya upande wa nyuma wa tovuti.
- [Kuwasha PostgreSQL na idhini](../pg/provision.md): Unda mashirika, hifadhidata, majukumu na washa viendeshaji vilivyowekwa ndani.
- [Uunganishaji na matumizi ya kila siku](../pg/usage.md): Tumia `psql`, viendeshaji vya lugha, utafutaji wa vekta, majukumu ya muda na uchunguzi wa bili.
- [Kundi la mtandaoni](../deploy/cluster.md): Weka kundi lenye upatikanaji wa juu wa nodi tatu au kundi linalotenganisha uhifadhi na ukokotoaji.
