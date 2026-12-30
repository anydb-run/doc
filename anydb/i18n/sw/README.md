<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Bofya kuanza kutumia hifadhidata iliyosambazwa ya AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

Katika enzi ya akili bandia, watumiaji wakuu wa hifadhidata wanabadilika kutoka binadamu kwenda viumbe mahiri.

Kwa mazungumzo mmoja, kazi moja, au uzalishaji wa programu moja—hifadhidata inaweza kuundwa wakati wowote na mahali popote, huku ikikua kimya kimya.

Muundo huu mpya wa hifadhidata zisizo na kikomo unavunja moja kwa moja miundo ya jadi ya hifadhidata:

- Hifadhidata ndogo nyingi zisizokidhi:

  Hifadhidata za jadi hugawanya michakato, kumbukumbu inayoshirikiwa na makundi ya viungano kwa kila mfano—hata bila kazi, hutumia kumbukumbu nyingi.

  Kukabili hifadhidata ndogo zisizo na kikomo zinazoundwa wakati wowote na kukaa kimya kwa muda mrefu, wala vifaa wala bili haziwezi kukidhi.

- Uchanganifu wa uendeshaji na matunzo ni wa juu:

  Kadiri gharama za uendelezaji zinavyopungua, "kutengeneza tovuti kwa sentensi moja" kimekuwa jambo la kawaida.

  Kuwazidia viumbe mahiri mazingira na kuweka fungu za siri kunakuwa gharama mpya ya uendeshaji.

  Hifadhidata, hifadhidata ya vitu, majina ya kikoa, vyeti, barua pepe, majukumu ya muda, na nyingine nyingi zaidi.

  Huduma nyingi zinafanya kazi zenyewe mwenyewe, na gharama za matengenezo ni kubwa.

- Uwezo wa kupanukiwa ni mdogo:

  Suluhisho kama [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) limejengwa kwa kutumia SQLite na hifadhidata ya vitu. Ingawa linaanza kwa urahisi, ukomo wa ukubwa wa hifadhidata moja ni GB 10 pekee, na uandikaji pia unakabiliwa na kikomo cha mfululuo wa sehemu moja.

  Mara tu trafiki ya programu iliyoundwa kwa urahisi inapopanda ghafla na data inazidi, hifadhidata hupanda haraka kwenye ukomo wa muundo wa ukubwa na kasi ya mchakato.

Enzi mpya inahitaji muundo mpya.

AnyDB iliundwa hasa kwa ajili hii—imejengwa kutoka mwanzo kwa kutumia Rust.

## Muundo wa kiufundi

AnyDB = hifadhidata ya vitu + hifadhidata + mazingira ya utekelezaji ya vitendaji visivyo na seva + majukumu ya muda + seva ya barua pepe + maombi ya vyeti ya kiotomatiki + utambuzi wa majina ya kikoa + …

### Tabaka la hifadhidata ya vitu

Tabaka la hifadhidata ya vitu ndilo msingi wa uhifadhi wa kudumu wa mfumo mzima. Lina usanifu wa nodi zinazolingana, ambao huunda makubaliano bila kutegemea huduma za nje. Linahifadhi data kwa kutumia msimbo wa kurekebisha makosa na ukandamizaji wa tabaka ulio wazi, huku likiunga mkono upanuzi wa joto mtandaoni bila kukomesha huduma.

#### Ulinganifu na itifaki ya S3

- Kiolesura cha kawaida kitako tayari kutumia:

  Linalingana asili na itifaki ya S3 kwa nje, likiunga mkono uthibitishaji wa saini, upakiaji wa vipande, udhibiti wa toleo, ufichaji wa upande wa seva, sera za upataji, usanidi wa kuingiliana na uondoaji wa kiotomatiki wa data iliyopita muda wake.

  Wateja na zana za S3 zilizopo katika lugha mbalimbali zinaweza kuunganishwa moja kwa moja bila kurekebishwa.

- Uboreshaji wa pamoja wa vitu vikubwa na vidogo:

  Vitu vidogo huvunjikwa na kuunganishwa kiotomatiki kabla ya kuandikwa, ili kuepuka faili nyingi mno vidogo kuziba fahirisi; vitu vikubwa vinatumia usomaji na uandikaji wa mtiririko, bila kuhifadhi faili nzima kwenye kumbukumbu.

  Metadeta ya vyungu vya uhifadhi na vitu hutumia tena tabaka lililosambazwa la ufunguo-thamani, huku vizuizi vya data vikiwaandikwa moja kwa moja katika tabaka la hifadhidata ya vitu.

#### Uhifadhi kwa msimbo wa kurekebisha makosa

- Uwekaji usanidi unaokwenda na ukubwa wa kundi:

  Msimbo wa kurekebisha makosa hugawanya data moja kuwa vizuizi `K` vya data, kisha ukakokotoa vizuizi `M` vya uthibitishaji, hivyo kupata jumla ya vipande `K+M` vinavyohifadhiwa kwenye nodi au diski tofauti.

  Iwe ni vizuizi vya data au vya uthibitishaji vilivyoiharibika, mradi visivyo zaidi ya `M` vya haribika kwa wakati mmoja, data asili inaweza kukokotolewa upya kikamilifu kwa kutumia vipande `K` vyovyote vilivyosalia.

  Mfano, katika vipande 3 vya `2+1`, ikiwa kipande 1 kitaharibika, vipande 2 vilivyosalia vinaweza kurejesha data; katika vipande 6 vya `4+2`, hata ikiwa vipande 2 vitaharibika kwa wakati mmoja, data bado inaweza kurejesha kikamilifu.

  Diski moja huandika moja kwa moja kiotomatiki (`1+0`), bila uzito ziada wowote.

  Kadiri idadi ya nodi za kundi inavyoongezeka, ndivyo vizuizi vya uthibitishaji vinavyoweza kugawanywa kwenye vizuizi vingi zaidi vya data, na gharama ya kila kipimo cha uhifadhi wenye manufaa hupungua.

  Kundi dogo lenye nodi 3 linaweza kuwekwa kwenye `2+1`, likihitaji nafasi mara 1.5 tu na kuokoa diski kwa 50% ikilinganishwa na nakala tatu; diski 6 au zaidi zinaweza kuwekwa kwenye `4+2`, likivumilia kuharibika kwa diski mbili kwa wakati mmoja kwa nafasi hiyo hiyo ya mara 1.5; makundi makubwa yenye diski 10 au zaidi yanaweza kuwekwa kwenye `8+2` au `16+4`, yakihitaji nafasi mara 1.25 tu na kuokoa diski kwa zaidi ya 58% ikilinganishwa na nakala tatu.

- Kupuuza diski polepole na kusoma kwa wakati mmoja:

  Mfumo hufuatilia hali ya afya ya diski kila moja kwa wakati halisi na kupuuza kiotomatiki diski polepole au zilizoharibika.

  Wakati wa kusoma, diski nyingi hupakia data kwa wakati mmoja; mara tu vizuizi `K` vinapokamilika, data kamili hupangwa upya bila kucheleweshwa na diski moja polepole.

- Ujipyaaji wa nyuma na kutoa nafasi kiotomatiki:

  Ukaguzi wa nyuma hufanywa mara kwa mara ili kurekebisha vipande vya data vilivyoiharibika au vilivyopotea.

  Ukigundua kuwa usomaji na uandikaji mtandaoni vimezidi, kazi za kujipyausha hupunguza kasi kiotomatiki ili kutoa nafasi na kutorodhi upande wa mawasiliano ya biashara.

#### Ukandamizaji wa tabaka ulio wazi

- Ukandamizaji uliogawanywa kwa tabaka za moto na baridi:

  Tabaka la chini linaunganisha `mzstd` (Zstandard) na LZ4, zote zilizotekelezwa kwa Rust pekee.

  Data moto hutumia ukandamizaji wa kasi ili kudumisha ucheleweshaji, huku data ya wastani na baridi zikitumia `mzstd` yenye uwiano mkubwa wa ukandamizaji na kuunga mkono dikshinari inayoshirikiwa; kwa data ya kawaida kama rekodi za hifadhidata, JSON, rekodi za matukio na maandishi, kwa kawaida nafasi inaweza kuokolewa zaidi kwa 50% hadi 75%.

- Kupuuza kiotomatiki data isiyoweza kukandamizwa:

  Mfumo hutambua kiotomatiki maumbo yaliyokandamizwa tayari kama JPEG, PNG, WebP, MP4 na GZIP, pamoja na data yenye entropia ya juu iliyofichwa; ikiwa haiwezi kukandamizwa, huandikwa kwenye diski kama ilivyo bila kutumia CPU bure; ikiwa manufaa ya ukandamizaji ni madogo mno, data asili pia huhifadhiwa kiotomatiki.

- Kupunguza gharama kwa kuunganisha mbinu:

  Kwa kuunganisha msimbo wa kurekebisha makosa na ukandamizaji ulio wazi, ukilimbikizi wa diski kwa maandishi ya kawaida na data iliyopangwa kwa kawaida unaweza kupunguzwa hadi sehemu 1 ya 4 hadi 1 ya 8 ya kiwango cha awali ikilinganishwa na suluhisho la jadi la nakala tatu zisizokandamizwa.

#### Upanuzi wa joto mtandaoni na kuondoa huduma kwa utulivu

- Usanidi upya mtandaoni wa bwawa jipya (kwa mfano, kutoka `2+1` hadi `8+2`):

  Diski za `K+M` za bwawa la uhifadhi lililopo huzibwa, hivyo upanuzi hauhitaji kuangusha diski za zamani na kukokotoa data upya.

  Baada ya kundi kupanuliwa kutoka ukubwa mdogo, ni lazima tu kuunganisha mashine mpya katika bwawa jipya kwa uwiano unaohifadhi nafasi zaidi (kama `8+2`). Baada ya mfumo kuthibitisha kwamba nodi zote mpya ziko mtandaoni, idadi ya diski inalingana na anwani hazina mgongano, bwawa hilo linaweza kuunganishwa mtandaoni kwa hatua moja bila kukomesha huduma.

  Nodi kila moja hufuatilia mabadiliko ya muundo wa kundi nyuma ya pazia; nodi zinapoongezwa au kuondolewa, anwani zinapobadilishwa, viungano huvunjwa na kupangwa upya kiotomatiki bila kuzindua huduma upya.

- Kuelekeza data mpya kwa kuzingatia uzani:

  Bawa kila moja linaweza kubadilisha uzani wake wa uandikaji kwa kujitegemea. Baada ya bwawa jipya kuunganishwa mtandaoni, ukizidi kuongeza uzani wake, data mpya itaelekezwa kiotomatiki kwenye bwawa jipya linalohifadhi nafasi zaidi, huku data ya zamani ikiendelea kusomwa kwenye bwawa la awali.

- Kupunguza kasi, kutumia data na kuondoa bwawa la zamani kwa usalama:

  Wakati wa kuondoa bwawa la zamani la `2+1` au kuondoa mashine za zamani, uzani wa bwawa hilo la zamani hupangwa kwenye 0 ili liingie katika hali ya kutumia data.

  Ukaguzi wa nyuma huanza kusogeza data ya zamani kwenye bwawa jipya kwa kasi iliyopunguzwa, ukidaiwa kuendelea kutoka mahali ulipoacha na kuthibitisha maudhui; baada ya kubadilisha fahirisi, data ya zamani huondolewa. Ikiwa kuna uandikaji unaofanywa kwa wakati mmoja, mfumo huuepuka kuingiliana nayo; baada ya data yote kusogezwa, bwawa la zamani linaweza kuondolewa kwa usalama au mashine za zamani kurejeshwa.

#### Itifaki ya makubaliano na uelekezaji ulio na uthabiti

- Makubaliano ya ushahidi ya QuePaxa:

  Inatumia [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) iliyotengenezwa ndani ya kampuni kudhibiti wanachama wa kundi, umiliki wa vipande na kubadilisha kati ya mkuu na mbadala, bila kutegemea kundi jingine la metadeta.

  Hali ya kawaida, mzunguko mmoja wa mawasiliano ya mtandao unatosha kuthibitisha uwasilishaji; mtandao unapotetemeka au nodi zinapoharibika, mfumo hubadilika na kujilimbikiza kiotomatiki ili kuepuka mgawanyiko wa ubongo.

- Uelekezaji ulio na uthabiti wa MementoHash:

  Unatumia [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) kuweka vipande sawa kwenye nodi zote bila kuhitaji kudumisha pete nzito ya nodi bandia.

  Wakati nodi zinapoongezwa au kuondolewa mtandaoni, ni sehemu ndogo tu ya data inayoathiriwa ndiyo inayosogezwa, hivyo kuepuka uhamishaji mkubwa wa data kwenye mtandao wote unapopanuliwa.

#### Faida ya ndani na uandikaji moja kwa moja kwenye diski za Linux

Kwa ajili ya uendelezaji na uwekaji hafifu, data inaweza kusomwa na kuandikwa moja kwa moja kwenye faida za ndani, ikawa tayari kutumia mara tu.

Kikundi cha uzalishaji cha Linux kinaweza kuchukua moja kwa moja diski za msingi, hupita mfumo wa faili na kupunguza gharama za ziada.

### Tabaka la hifadhidata ya mahusiano

Juu ya tabaka la uhifadhi wa vitu, jenga hifadhidata ya mahusiano iliyosambazwa inayolingana asili na PostgreSQL, huku ikisawazisha urahisi wa kompyuta moja na uwezo wa kupanua kwa mstari.

#### Ulinganifu na PostgreSQL

- Ulinganifu wa asili wa itifaki na ikolojia:

  Inalingana moja kwa moja na itifaki ya kiungo ya PostgreSQL; unaweza kuungana bila tatizo kwa `psql` na madhayifu yaliyopo ya lugha mbalimbali, bila kuhitaji kubadilisha msimbo wa biashara.

  Inaunga mkono masharti kamili, uboreshaji wa mahojiano, ubadilishaji wa muundo wa meza mtandaoni na nakala ya kimantiki; mbali na kufanya kazi kama hifadhidata kuu huru, pia inaweza kujisajili kwenye mtiririko wa nakala ya kimantiki wa PostgreSQL uliopo kwa ajili ya nakala rudufu, ugawaji wa maombi ya kusoma au uhamishaji laini.

- Viambatisho vilivyojengewa ndani na tayari kutumika:

  Tumeandika upya kwa Rust viambatisho vya PostgreSQL vinavyotumiwa sana vifuatavyo, na kuvijenga moja kwa moja ndani ya injini; hakuna haja ya kusakinisha maktaba za dinamikia za nje, unaweza kuvifungua kwa kutekeleza `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): Uhifadhi wa vekta na utafutaji wa ufanano, unavyotumika kwa kumbukumbu za wakala na utafutaji wa kimaanisha.
  - [pg_cron](https://github.com/citusdata/pg_cron): Majukumu ya muda yaliyojengewa ndani ya hifadhidata, yanayotekeleza SQL mara kwa mara kwa kutumia lugha sanifu ya Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Ufananishaji wa maandishi na utafutaji wa ufanano kwa kutegemea trigramu.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Vitendaji vya kawaida vya uifunguaji na ufunuo, kama vile hashing, uifunguaji na muhtasari wa nenosiri.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Kuzalisha kitambulisho kipekee duniani UUID katika maumbo mbalimbali sanifu.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Aina ya mstari inayopuuza tofauti ya herufi kubwa na ndogo, inavyotumika kwa barua pepe na majina ya watumiaji.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Kuondoa alama za msisitizo kutoka herufi za lugha nyingi, ili kurahisisha utafutaji uliounganishwa.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Kukokotoa umbali wa uhariri wa mstari na kiasi cha ufanano wa matamushi.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Kuhifadhi mkusanyiko hafifu wa jozi funguo-thamani ndani ya ngome moja.

  Zaidi ya hayo, injini inaunga mkono asili utafutaji kamili wa maandishi kwa Kichina na lugha nyingine, na pia inatoa tabaka la uendeshanifu kwa upanuzi wa C asili, ili viambatisho vya nje vya PostgreSQL viweze kupakuliwa kulingana na mahitaji.

#### Injini ya funguo-thamani iliyoundwa juu ya uhifadhi wa vitu

- Injini iliyosambazwa ya uhifadhi wa vitu (tazama [SlateDB](https://github.com/slatedb/slatedb)):

  Hifadhidata za jadi huandika meza na fahirisi moja kwa moja kama mkusanyiko wa faili za ndani, huku zikidharauliwa na uwezo wa kompyuta moja na idadi ya vifungu vya faili.

  AnyDB inafuata wazo la [SlateDB](https://github.com/slatedb/slatedb) na kujenga injini ya LSM iliyosambazwa moja kwa moja juu ya tabaka la uhifadhi wa vitu: uandikaji huanza kwenye logi ya uandikaji wa mapema, na baada ya data kuandikwa kwenye diski, huunda faili zisizobadilika za data zilizoandaliwa kwa mpangilio na orodha ya toleo, zote zikihifadhiwa kwenye tabaka la uhifadhi wa vitu.

  Ikiwa ikilinganishwa na hifadhidata za jadi zilizosambazwa zenye nakala tatu (data inahifadhiwa katika nakala tatu, kila moja ikiunganisha upya kwa kujirudia), kuweka data moja kwa moja kwenye tabaka la uhifadhi wa vitu kunarithi asili faida za erasure coding na ukandamizaji wa uwazi, kutemwisha zaidi ya nusu ya nafasi ya diski, na kuuondoa upotevu wa ziada wa uandikaji na nguvu ya kompyuta unaosababishwa na kuunganisha upya nakala nyingi.

  Uunganishaji wa faili za data na uondoaji wa takataka kwenye mandharinyuma hutakiwa kutekelezwa mara moja tu, na unaweza kugawanywa na kutekelewa na mchakoto huru `anydb-compactd` uliowekwa kwenye mashine za bei nafuu kwa njia isiyo ya wakati halili, bila kuteka CPU na upana wa bendi wa diski wa maombi ya mtandaoni.

- Ujumuishaji wa uhifadhi wa vitu na injini ya hifadhidata huondoa gharama za maitikio ya mbali:

  Suluhisho zinazojulikana sokoni za "hifadhidata na uhifadhi wa vitu wa wingu" zinahitaji maitikio ya HTTPS kwenye huduma ya nje ya S3 kila mara logi inapohifadhiwa au data baridi inapotafutwa; baada ya utafutaji wa jina la kikoa, mikataba ya uifunguaji, uthibitishaji wa saini na uendeshaji kupitia lango, ombi moja kwa kawaida huhitaji milisecundo 10 hadi 50, huku mwisho mrefu ukiwa mara nyingi 50 hadi 150 milisecundo zaidi. Uandikaji wa mara kwa mara pia huleta gharama kubwa za maitikio ya API.

  AnyDB hujumuisha uhifadhi wa vitu na injini ya hifadhidata katika mfumo mmoja, ikivuka kabisa njia ya lango la nje la S3:

  Kwenye kompyuta moja au nodi inayounganisha kuhesabu na kuhifadhi, injini ya hifadhidata hutumia moja kwa moja tabaka la uhifadhi wa vitu ndani ya mchakoto mmoja, bila gharama yoyote ya uandikishaji wa data ya mtandao, ikisoma na kuandika moja kwa moja kwenye NVMe ya ndani, huku safari ya kwenda-kurudi ya ombi moja ikiwa katika kiwango cha milisecundo 0.1 hadi 0.5.

  Katika kikundi cha nodi nyingi, hata wakati wa uandikaji na usomaji kati ya mashine tofauti, nodi hujisambazana moja kwa moja kwa kutumia muunganiko mrefu wa binary wa QUIC ulioepukika (ndani ya mtandao wa ndani, uwasilishaji wa moja kwa moja usio na uifunguaji hutumiwa chini ya kawaida pamoja na uthibitishaji wa CRC32C; kwenye mtandao wa umma, uifunguaji na uthibitishaji wa TLS wa pande zote mbili hufunguliwa kulingana na mahitaji), huku safari ya kwenda-kurudi ndani ya mtandao wa eneo ikiwa kwa kawaida takriban milisecundo 0.5 hadi 2.

  Kwa makadirio ya jumla, ikilinganishwa na usanifu unaounganisha uhifadhi wa vitu wa wingu nje, AnyDB hupunguza kwa kawaida kuchelewa mara 10 hadi 50 katika njia mbili kuu za usawazishaji na uwekaji wa logi za masharti kwenye diski pamoja na kutafuta asili ya maombi ya data baridi (kutoka milisecundo kadhaa hadi chini ya milisecundo moja au milisecundo 1 hadi 2), huku ikiwaondoa kabisa gharama za maitikio kwa kila ombi la uhifadhi wa vitu wa nje.

  Katika majaribio halisi ya kipimo cha YCSB kwa vitufe 8, kuchelewa katikati kwa maombi ya SQL ya kutafuta rekodi moja kutoka mwanzo hadi mwisho ni takriban milisecundo 0.13, huku kuchelewa katikati chini ya mzigo mseto wa uandikaji na usomaji ni takriban milisecundo 0.86; mwitikio wa jumla unakaribia kiwango cha hifadhidata ya ndani.

#### Kachio mseto cha viwango viwili na usomaji baridi kulingana na mahitaji

- Kachio mseto cha viwango viwili kinachounganisha kumbukumbu na diski ya ndani (tazama [foyer](https://github.com/foyer-rs/foyer)):

  Ili kuwa na gharama ndogo na uwezo usio na kikomo wa uhifadhi wa vitu, pamoja na kuchelewa kwa chini kama hifadhidata ya ndani, injini inatekeleza kachio mseto cha viwango viwili kisichohitaji kuweka kufuli kwa kila kiini, kwa kurejelea [foyer](https://github.com/foyer-rs/foyer).

  Kiwango cha kwanza hutumia kachio ya `S3-FIFO` iliyoko kwenye kumbukumbu, huku kiwango cha pili kitumia kachio ya diski ya eneo ya NVMe iliyoandaliwa kwa ndani; kwa kutumia kichujio cha marudio, ni sehemu za data zinazofikiwa tena na tena pekee ndizo zinazoruhusiwa kuingia kwenye diski, ili kuepuka kuchakaa kwa kachio ya data inayotumiwa sana kutokana na ukaguzi wa mara moja wa meza kubwa.

  Maombi ya wakati mmoja ya kutafuta asili ya sehemu ileile ya data pia hujumuishwa na kutoa maonyesho ya mara kiotomatiki, ili kuzuia kushindwa kwa kachio kunaposababishwa na kupotea kwa data inayotumiwa sana.

- Usomaji baridi wa undani kulingana na mahitaji:

  Wakati ombi la data baridi halipati data kwenye kachio, hakuna haja ya kupakua faili nzima ya data.

  Maombi ya kutafuta rekodi moja hupata data kwa usahihi kwa kutumia sehemu ya kawaida ya data ya 16 KB (inayoweza kurekebishwa kutoka 4 KB hadi 64 KB) kwa mpaka sahihi; wakati wa kusoma kwa mara ya kwanza mwisho wa faili baridi, fahirisi na vichujio huvurudishwa pamoja kwa sehemu moja ya 64 KB.

  Uchunguzi wa masafa unachanganya kiotomatiki vipande vilivyoko kando kuwa usomaji mfululizo wa hadi 1 MB, huku ukisawazisha ucheleweshaji wa uzinduzi baridi na upitishaji wa mpangilio.

#### Hesabu isiyo na hali na uhakikisho wa uhifadhi endelevu

- Tabaka la hesabu halina hali ya kudumu; linaweza kupanuliwa au kupunguzwa wakati wowote, na kusimama hakibaki mzigo:

  Lango la SQL, linalohusika na kuunganisha na kutekeleza hoja, halina hali ya kudumu kabisa; halihifadhi data yoyote ya kudumu kwenye eneo, na nodi zinaweza kuongezwa au kupunguzwa wakati wowote kulingana na mkondo.

  Nodi za hesabu za ufunguo-thamani zinazoshikilia usomaji na uandikaji wa vipande pia hazitegemei diski ya ndani kuhifadhi data rasmi: vibofu vya uandikaji vya kumbukumbu na vibofu vya viwango viwili ni tabaka za kuocheza tu zinazoweza kuondolewa wakati wowote; nodi hushikilia vipande kupitia huduma ya haki ya kipekee yenye makubaliano ya muda.

  Nodi yoyote ya hesabu ikikatwa umeme ghafla, ikauawa au ikiondolewa mtandaoni, hakuna haja ya kuokoa kwa mkono wala kunakili diski ya ndani.

  Baada ya makubaliano ya muda ya nodi ya zamani kumalizika (kwa sifa sekunde 15, lakini yanaweza kusanidiwa kulingana na hitaji) au nodi hiyo kujitolea kuacha kazi, nodi nyingine kwenye kundi huchukua huduma ya vipande kiotomatiki: kwanza huongeza namba ya zama kiatomatiki katika tabaka la uhifadhi wa vitu ili kuweka kizuizi na kukataa moja kwa moja uandikaji wowote uliocheleweshwa unaoweza kubaki kutoka nodi ya zamani, hivyo kuzuia mgawanyiko wa akili; kisha husoma orodha ya hali ya sasa kutoka katika uhifadhi wa vitu na kucheza upya rekodi zisizozidi kuandikwa kwenye diski, na hivyo kurejesha huduma haraka.

- Uhakikisho wa uhifadhi endelevu (hakuna upotevu wa maamuzi yaliyothibitishwa):

  Maamuzi yote ya hifadhidata ya uhusiano—iwe ni ndani ya kipande kimoja au yanayovuka vipande—lazima yafuate njia ya kuthibitisha kwa pamoja kwa wakati mmoja: rekodi za awali za maamuzi mengi yanayotekelezwa kwa wakati mmoja hupangwa pamoja, na huduma haisubiri hadi zimeandikwa kwenye uhifadhi wa vitu na kupokea uthibitisho kabla haijarudisha mteja ujio wa ufanisi wa uamuzi.

  Katika kundi lenye nodi nyingi, rekodi hupitisha kupitia kuimarishwa kwenye mashine nyingi katika tabaka la chini; mradi tu mteja apokee ujio wa ufanisi wa `COMMIT`, data iliyothibitishwa haitapotea kamwe hata ikiwa nodi ya hesabu itakatwa umeme kwenye milisekonde ifuatayo (upotevu sifuri wa data), huku maamuzi yasiyothibitishwa yakirudishwa kiotomatiki baada ya kurejesha huduma baada ya hitilafu.

  Mfumo wa msingi wa ufunguo-thamani pia unatoa hali ya hiari ya kuandika data kwa kundi kwa njia isiyo ya wakati halisi, ili matumizi ya aina ya vibofu yanayoweza kuvumilia upotevu wa data katika nafasi fupi sana na yanayotafuta upitishaji wa juu kabisa yaweze kuichagulia kulingana na mahitaji; lakini maamuzi ya kawaida ya SQL huhakikisha kwa ukali kuandikwa kwa wakati halisi kwa sifa.

#### Utekelezaji wa maamuzi yaliyogawanywa

- Utoaji wa wakati usio na kituo na picha za toleo nyingi:

  AnyDB haitegemei seva huru ya kati ya kutoa wakati, hivyo kuepoka kuziba kwa sehemu moja ya kati na safari za ziada za kutafuta saa kati ya nodi.

  Kila nodi hutumia saa mseto ya kimantiki (HLC) kuzalisha saa za toleo zinazoongezeka kiotomatiki kote kwenye mfumo; data yote huhifadhiwa katika toleo nyingi kwa kuunganisha ufunguo na saa, na maombi ya usomaji husoma moja kwa moja toleo la picha linalolingana, bila usomaji na uandikaji kuzuia kila mwingine.

- Vibofu vya uandikaji vya ndani na sehemu nyepesi za uhifadhi:

  Mabadiliko yanayofanywa wakati wa utekelezaji wa uamuzi huchangiliwa kwanza katika tabaka la juu la ndani, bila kuchafua uhifadhi wa chini kabla ya kuthibitishwa.

  `SAVEPOINT` za ndani na kurudisha sehemu hurejesha tu ufunguo uliobadilishwa na uamuzi huo mdogo; gharama huendana na kiasi cha mabadiliko ya uamuzi huo mdogo, hivyo inafaa kwa mantiki tata ya biashara na ushughulikiaji wa hitilafu.

- Njia ya haraka isiyo na uratibu ndani ya kipande kimoja:

  Maamuzi mengi zaidi ya hifadhidata moja au kipande kimoja hayahitaji kuanzisha utaratibu tata wa kuthibitisha kwa hatua mbili.

  Wakati wa kuthibitisha, ikiwa mabadiliko yote yako ndani ya kipande kimoja, mfumo huhakikisha mgongano wa uandikaji na masharti ya awali kwa mpangilio ndani ya kipande hicho, kisha huandika kwenye rekodi kupitia kuthibitisha kwa pamoja kwa wakati mmoja ili yote yawe rasmi kiatomatiki; hakuna rekodi za ziada za hali ya uamuzi wala gharama ya uratibu kati ya nodi.

- Kuthibitisha kwa hatua mbili kulingana na mahitaji yanayovuka vipande:

  Uamuzi unapobadilisha vipande vingi kwa wakati mmoja, hutolewa kiotomatiki hadi kuthibitisha kwa hatua mbili ambapo ufunguo mkuu hutumiwa kama sehemu pekee ya kuthibitisha kiatomatiki:

  Hatua ya kwanza (maandalizi): kwa wakati mmoja huandikwa kwenye vipande vyote vinavyohusika funguo za nia zilizohifadhiwa (zinazoonyesha nafasi ya ufunguo mkuu na muda wake wa kuthibitiwa) pamoja na rekodi zinazosubiri, na zote huandikwa kwenye diski kwa wakati mmoja; ikiwa kipande chochote kinagundua mgongano, kinaacha mara moja na kufuta funguo za nia.

  Hatua ya pili (kuthibitisha kiatomatiki kwa ufunguo mkuu): huandikwa hali ya uamuzi uliokamilika na saa ya uamuzi kwenye kipande kilipo ufunguo mkuu, na kuthibitishwa kwa kuandikwa kwenye diski kwa wakati mmoja. Mara tu hatua hii inapofanikiwa, uamuzi wote uliogawanywa huwa rasmi kiatomatiki; hata ikiwa nodi ya uratibu inaporomoka wakati huo, maombi yanayosoma baadaye na kugundua funguo za nia zilizobaki yatatafuta kiotomatiki hali ya ufunguo mkuu, yakasukuma mbele kuthibitishwa au kufuta funguo zilizopita muda.

  Hatua ya tatu (kuanza kutumika kwenye vipande vya pamoja): kwa wakati mmoja, funguo za nia kwenye vipande vingine vinavyohusika hubadilishwa kuwa toleo rasmi la data, na rekodi za funguo hufutwa.

- Kiwango kamili cha upatikanaji na funguo za mistari za hofu:

  Inaunga mkono asili viwango vya PostgreSQL vya `READ COMMITTED` (kwa sifa, kila kauli husoma picha ya hali iliyokamilishwa ya hivi karibuni), `REPEATABLE READ` (upatikanaji wa picha ya hali ya kiwango cha uamuzi), na `SERIALIZABLE` iliyogawanywa (huhakikisha mkusanyiko wa usomaji na zama za masharti wakati wa kuthibitisha ili kuzuia upotovu wa uandikaji).

  Pia inaunga mkono `SELECT ... FOR UPDATE` na `FOR SHARE` kwa ajili ya funguo za mistari za hofu; masasisho ya mistari yenye ushindani mkubwa hupangwa moja kwa moja katika foleni ili kupata funguo, hivyo kuepoka kurudia kwa kutegemea bahati bila faida.

#### Hifadhidata na meza zisizo na kikomo

Katika PostgreSQL ya kawaida, kila hifadhidata au meza inayoundwa huhitaji kuunda direktori mpya kwenye mfumo wa faili, faili kadhaa za kimwili, na kunakili direktori za mfumo, hivyo kutumia MB kadhaa za diski pamoja na kumbukumbu ya kudumu na vifungu vya faili vingi; kuunda maelfu au makumi ya maelfu yake kunaweza kuzidisha nodi.

Katika AnyDB, kila shirika, hifadhidata na meza ni kiambatisho kidogo chenye namba tu ndani ya nafasi moja ya ufunguo uliopangwa; data yote ya mistari, fahirisi na direktori za mfumo huhifadhiwa kwa utambulisho wa pamoja wa ufunguo-thamani.

Kuunda hifadhidata na meza hakunaundaji faili za kimwili, hakugawii mchakato huru wala hazina ya kumbukumbu iliyowekwa: kuunda shirika au hifadhidata tupu huongeza takribani KB 1 tu ya metadeta kwenye diski; kuunda meza tupu huongeza metadeta ya muundo wa meza ya baadhi ya baite tu.

Metadeta na vizuizi vya data vya wakati wa uendeshaji huwekwa kwenye kumbukumbu kulingana na mahitaji na kuondolewa kiotomatiki vinapokuwa visivyo na matumizi. Hata ikiwa kwenye kundi kuna mamilioni ya hifadhidata na meza zilizoundwa na viumbe mahiri lakini zimekuwa zikilala kwa muda mrefu, gharama ya kumbukumbu huwa karibu sifuri wakati hakuna maombi; maombi yanapokuja, huduma hujibu mara moja, na wakati biashara inapopanda ghafla, mfumo uleule wa vipande wa chini hupanua kwenye mwelekeo wa mlalo kiotomatiki.

#### Mpango wa siku zijazo

Baadaye, uendelezaji wa uungaji mkono wa protokoli za Valkey, MariaDB na Oracle utafanywa kwenye msingi uleule.

Hii si tu kuweka hifadhidata nyingi ndani ya mchakato mmoja, bali inatokana na usanifu wa msingi uliotenganishwa:

- Kutenganisha protokoli na utekelezaji wa uhifadhi:

  Uhifadhi wa vitu, ufunguo-thamani wa maamuzi yaliyogawanywa, fahirisi, utafutaji wa maandishi yote, pamoja na mipango ya maombi ya SQL na viatekelezaji vya jumla, vyote vimejitenga na protokoli mahususi za hifadhidata.

  Kuunganisha protokoli mpya ya hifadhidata kunahitaji tu kutekeleza protokoli ya mtandao na kurekebisha lugha ya sintaksisi inayolingana, huku ukitumia moja kwa moja kiini kilichothibitishwa cha uhifadhi na utekelezaji.

- Utegemezi wa pamoja wa watumiaji wengi na kutenganisha nafasi ya ufunguo:

  Kusikiliza mtandao, kutenganisha mashirika, kuthibitisha idhini na kupima matumizi kwa wakati halisi vimefanywa kama vifungu vya jumla kulingana na aina ya mfumo tangu mwanzo; protokoli tofauti huhifadhi data katika viambatisho tofauti vya nafasi ya ufunguo bila kuingiliana.

  Baadaye, wakati protokoli nyingi za hifadhidata zitakapowekwa kwenye matumizi, bado itahitajika tu kudumia kundi moja la uhifadhi na mfumo mmoja wa uendeshaji na matengenezo, badala ya kuweka na kuiga hifadhidata kila moja kando.

### Tabaka la uendeshaji wa vitendaji visivyo na seva

Inaunganisha injini ya chanzo huru ya Cloudflare [workerd](https://github.com/cloudflare/workerd) kama tabaka la uendeshaji wa vitendaji visivyo na seva, ikiwezesha kuendesha moja kwa moja msimbo wa JavaScript na WebAssembly, ili viumbe mahiri na wasanidi programu waweze kuweka mantiki yao ya biashara karibu na data.

- Muunganisho wa moja kwa moja na hifadhidata, uhifadhi wa vitu na barua pepe ndani ya mchakato mmoja:

  Vitendaji hufanya kazi ndani ya mfumo uleule wa huduma wa AnyDB, na kupitia viungo vilivyojengewa ndani vinaweza kufikia moja kwa moja hifadhidata ya shirika hilo (ya kusoma tu au ya kusoma na kuandika), mabaki ya uhifadhi wa vitu na uwezo wa kutuma barua pepe.

  Sasi za biashara hazihitaji tena kuunganisha mifuatano ya uunganishaji wa nje na funguo nyingi za vifaa vya upande wa tatu, wala kushughulikia ucheleweshaji wa ziada wa kupitia milango ya mtandao wa nje.

  Pia inatoa usimamizi wa funguo za usimbaji, maombi ya kawaida ya `fetch` na udhibiti wa sera za mtandao wa kutoka.

- Utoaji kiatomatiki na kuzinduliwa kwa matukio kupitia maamuzi:

  Pakiti za msimbo hutolewa na kubadilishwa kiatomatiki kupitia orodha ya toleo, na wakati wa kuweka kwenye matumizi mipangilio ya majukumu ya wakati inayohusiana huendelezwa kiotomatiki.

  Inaunganisha utaratibu wa kuzindua matukio kutoka kwenye sanduku la kutuma la maamuzi ya hifadhidata: wakati wa kuandika data kwenye hifadhidata, tukio la kuzindua linaweza kuandikwa ndani ya uamuzi uleule, kuhakikisha kuwa kuthibitishwa kwa data na kuzinduliwa kwa kitendaji vinapatana kikamilifu; ikiwa uwasilishaji unashindwa, jaribio linafanywa tena kwa mbinu ya kurudiarudia kwa kiwango cha kipeo.

- Kutenganisha watumiaji wengi na mipaka ya rasilimali:

  Hufanya kazi ndani ya sanduku la uenyekevu la V8, hudhibiti idadi ya mifano inayotekelezwa kwa wakati mmoja kwa kila kiini, na kuweka mipaka kwenye kumbukumbu ya kila mfano (kijiwe 64 MB) na muda wa juu wa utekelezaji wa kila mara (kijiwe 30 sekunde), ili kuzuia skripti zisizokuwa sawa kulevya nodi.

### Tabaka la majukumu ya kupangwa

Tabaka la usimamizi uliojumuishwa linalojengwa juu ya msingi wa thamani-funguo uliosambazwa; injini moja hushughulikia mara moja majukumu ya mara kwa mara ya hifadhidata na kuamsha majukumu yasiyo na seva kwa ratiba, bila haja ya kuweka mfumo wa nje wa upangaji kando.

- Inaendana na `pg_cron` na upangaji kati ya huduma:

  Ndani ya hifadhidata, inaendana asili na `pg_cron` 1.6; majukumu ya mara kwa mara na ya wakati mmoja yanaweza kusimamiwa kwa kutumia SQL sanifu, na historia ya utekelezaji inaweza kuangaliwa.

  Injini ileile ya upangaji inaweza pia kuamsha moja kwa moja majukumu yasiyo na seva au mtiririko wa matukio kulingana na ratiba, ikifaa kwa kusafisha data mara kwa mara, kukusanya ripoti kwa wakati na kuamsha wakala kwa ratiba.

- Kuzuia utekelezaji tena uliosambazwa na kujitengeneza baada ya hitilafu:

  Hali ya upangaji huhifadhiwa kwenye vipande vya thamani-funguo uliosambazwa, huku utekelezaji ukichukuliwa kwa kutumia vizuizi vya zama vya vipande na mikataba ya majukumu (kijiwe 30 sekunde).

  Kila jukumu ambalo muda wake umepita huchukuliwa mara moja tu na nodi halali ya mkuu wakati huohuo; ikiwa nodi inayotekeleza inashindwa katikati, baada ya mkataba kufikia mwisho nodi nyingine huchukua mara moja, hivyo hakuna jukumu linalopitwa wala kutekelezwa mara mbili.

- Kuamshwa kwa msingi wa matukio na udhibiti wa utekelezaji sambamba:

  Mzunguko wa upangaji hupumzika na kuamsha kwa usahihi kulingana na muda mfupi zaidi unaofuata; jukumu jipya linapoliwa au vipande vinapobadilishwa, mfumo hujibu mara moja, hivyo kuepuka matumizi ya CPU kutokana na utafutaji mara kwa mara bila haja. Wakati huohuo, huweka kikomo kwa idadi ya juu ya utekelezaji sambamba kwenye mashine moja ili kuzuia kuamshwa kwa wingi kulevya huduma za chini.

### Barua pepe, vyeti na utatuzi wa majina ya kikoa

Imelenga hali ya "kuanzisha tovuti kamili kwa sentensi moja"; inaweza kuwekwa kama inahitajika ili kukamilisha miundo ya msingi ya mtandao na mawasiliano inayotumiwa sana kwenye sehemu ya nyuma ya tovuti, huku ikishiriki mfumo uleule wa uhifadhi na mifumo ya idara ya watumiaji kadhaa:

- Huduma ya barua pepe: uwezo wa kupokea na kutuma barua pepe unaweza kuwekwa kama inahitajika, na unaweza kuunganishwa na majukumu yasiyo na seva ili kushughulikia barua pepe.
- Maombi ya kiotomatiki ya vyeti: vyeti vya TLS vya majina ya vikoa vinathibitishwa, kuhifadhiwa na kugawanywa kutoka mahali moja, hivyo kurahisisha usimamizi wa HTTPS kwa majina mengi ya vikoa.
- Utatuzi wa majina ya vikoa wa mamlaka: huduma ya ndani ya utatuzi wa majina ya vikoa ya UDP/TCP inawezesha kuweka tovuti kwenye huduma moja pamoja na hifadhidata na hifadhi ya vitu.

### Tabaka la usimamizi wa watumiaji kadhaa

Mfumo uliojumuishwa wa watumiaji kadhaa unafikia kila itifaki, na kuwezesha mashirika mengi kushiriki kundi moja kwa usalama.

- Uatili mwepesi:

  Angalizo la data na idara hufanywa kwa mujibu wa shirika na hifadhidata; mashirika yasiyo na shughuli karibu hayatumii thread wala kumbukumbu ya kudumu.

- Muda wa kutazama na mipaka:

  Inaunga mkono mipaka ya muda wa kutazama ya viwango vinne—shirika, hifadhidata, nafasi na mazungumzo—na kuweka mipaka ya pamoja ya rasilimali kwa PostgreSQL na S3.

- Upimaji wa wakati halisi:

  Matumizi ya uhesabu, uwasilishaji, usomaji na uhifadhi yanahesabiwa kwa mfululizo kwa kila shirika, ili kurahisisha kuunganisha moja kwa moja na mifumo ya utoaji wa bili na kugawanya gharama.

### Jinsi tabaka zote zinavyounganishwa

Ugawaji katika tabaka haumaanishi kuwa mikoa mingi inahitaji kutumia ujumbe mbele na nyuma. AnyDB huunganisha uwezo wote kuwa mfumo mmoja kwa kutumia mifumo miwili.

- Muunganisho wa moja kwa moja ndani ya mchakato na ubadilishaji usiojulikana kati ya nodi:

  Wakati wa kuweka kwenye mashine moja, tabaka zote hujitumia moja kwa moja ndani ya mchakato mmoja, bila gharama ya kuandaa data kwa mtandao.

  Baada ya kugawanywa kwenye mashine kadhaa, kiwango kilekile cha kuingia hubadilika kiotomatiki kuwa maitikio ya mtandao ya QUIC kati ya nodi (mtandao wa ndani kijiwe hauingii ufungashaji + CRC32C kupunguza gharama, huku mtandao wa nje ukitumia ufungashaji na uthibitishaji wa TLS wa pande zote mbili), bila kubadilisha mantiki ya tabaka la juu.

- Kuchuja kulingana na mahitaji na upangaji wa majukumu kwa mtindo wa orodha:

  Huduma ya seva inaweza kuchuja moduli kulingana na mahitaji wakati wa uundaji; wakati wa uendeshaji, ni kutosha kuweka faili husika za `.nt` kwenye orodha ya usanidi ili kuamua jukumu la mashine hiyo.

  Imejhi ileile inaweza kuanzisha nodi moja yenye uwezo kamili, au kugawanywa kuwa nodi za uhifadhi pekee, nodi za ushahidi wa makubaliano, nodi za ulinganishaji wa nyuma au vigezo vya itifaki visivyo na hali.

## Faida za usanifu

### Mikoa midogo yenye msongamano mkubwa na matumizi ya chini kabisa wakati wa utulivu

- Uzito wa chini kabisa kwa kila kiini:

  Mfumo wa msingi unategemea mazingira ya uendeshaji ya thread moja kwa kila kiini yaliyotengenezwa ndani ya kampuni [hio](https://atomgit.com/anydb/hio); kumbukumbu ya kudumu kwa kila kiini ni chini ya 64 KB, na upangaji ndani ya kiini haitumii kufuli.

  Katika ulinganisho uliofanywa kwenye mashine halisi 11 za majukwaa mbalimbali na mazingira 103 ya kipimo, kasi iliongezeka kwa wastani ×1.4 ikilinganishwa na mazingira ya kawaida ya uendeshaji wa asynchronous ya Rust.

- Muunganisho mingi isiyo na shughuli karibu haiteumi kumbukumbu:

  Kwenye Linux, vipimo vya kweli vya muunganisho 20,000 wa TCP usio na shughuli viliteumia kumbukumbu ya heap ya 311.2 KiB tu, yaani, byte 15 kwa kila muunganisho (tazama [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Mazungumzo yaliyobaki yakiwa yasiyo na shughuli kwa muda mrefu hujikanda na kupumzika kiotomatiki, huku kumbukumbu halisi isiyo na matumizi ikirudishwa kwa mfumo wa uendeshaji.

- Mikoa midogo isiyo na shughuli haina mchakato wowote wa kudumu:

  Mashirika na hifadhidata hupangiliwa angalizo kwa urahisi ndani ya nafasi moja ya thamani-funguo; hifadhidata zisizo na shughuli hazipewi mchakato binafsi wala bwawa la kumbukumbu la kudumu, hivyo mashine moja inaweza kuendesha hifadhidata nyingi zilizopumzika.

### Kupunguza gharama za uhifadhi kwa kiasi kikubwa

- Ukolezi wa kurekebisha makosa pamoja na ukandamizaji usiojulikana:

  Ukolezi wa kurekebisha makosa hupunguza kwanza nafasi ya diski kwa 50% hadi zaidi ya 58% ikilinganishwa na nakala tatu za kawaida; baada ya kuongeza ukandamizaji wa tabaka mbili wa `mzstd` na LZ4, matumizi halisi ya diski kwa data yenye muundo na data za maandishi yanaweza kushuka hadi sehemu moja ya minne hadi sehemu moja ya nane ya nakala tatu za kawaida zisizokandamizwa.

- Kuongoa bili za hifadhi ya vitu ya nje:

  Data huhifadhiwa moja kwa moja kwenye diski za ndani, hivyo kuondoa ada za ombi na ada za utiririshaji wa data nje zinazotokana na kununua hifadhi ya vitu ya wingu kutoka nje.

### Kuvuka kikomo cha hifadhidata moja na kupanua kwa urahisi kwa upande wa mlalo

- Aziwa kwa urahisi, bila kuhamisha hifadhidata wakati wa kuongezeka kwa data:

  Tofauti na suluhisho zinazotegemea hifadhidata moja na zinazokwama kwenye 10 GB pamoja na uandikaji wa sehemu moja, msingi wa AnyDB unategemea kwa asili uhifadhi uliosambazwa katika vipande.

  Mikoa midogo inayoundwa kwa urahisi hupanuka kiotomatiki katika vipande na nodi mbalimbali wakati wa kuongezeka kwa mkondo, bila kuhitaji kuzima huduma ili kugawanya au kuhamisha kati ya mazingira.

- Kutenganisha ulinganishaji wa nyuma na uwezo wa kuuliza wakati wa uendeshaji:

  Ulinganishaji na ukusanyaji wa data zinazotumia diski sana unaweza kuhamishwa kwenye mashine nyingine za bei nafuu ili ziendeshe kazi hizo, na hivyo kudumisha ucheleweshaji thabiti wa maombi hata wakati wa utekelezaji sambamba wa juu.

### Msingi mmoja unashughulikia teksi nzima, huku ukipunguza gharama za uendeshaji

- Kwisha na kuunganisha huduma nyingi za nje:

  Imejhi moja hushughulikia kwa pamoja hifadhidata (ikiwemo utafutaji wa vekta na utafutaji kamili wa maandishi), hifadhi ya vitu ya S3, pamoja na utatuzi wa majina ya vikoa, maombi ya kiotomatiki ya vyeti, barua pepe, majukumu ya kupangwa na mazingira ya uendeshaji ya majukumu yasiyo na seva, yote yakiwashwa kama inahitajika.

  Hakuna tena haja ya kusanidi tena tena vitambulisho kati ya huduma nyingi za wingu; idara moja inaweza kusimamia idhini, mipaka na uondoaji kwa mabadiliko moja.

- Ulinzi wa asili na upimaji kulingana na matumizi:

  Mipaka ya muda wa kutazama ya viwango vinne, mipaka ya rasilimali na upimaji wa matumizi wa wakati halisi yanafikia kila itifaki; yanaweza kuzuia majukumu yasiyodhibatika na pia kurahisisha utoaji wa bili kulingana na matumizi halisi.

## Mwongozo wa uendeshaji kwenye mashine moja

Imejhi rasmi inapatikana kwenye [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), ikiwa na misimbo miwili ya Linux AMD64 na ARM64, na imeundwa kutumia `distroless` isiyo na mamlaka.

Imejhi hiyo huwa na seva `anydbd`, mteja `anydb` na usanidi wa kijiwe wa nodi moja; inapozinduliwa, hifadhi ya vitu, PostgreSQL, kigezo cha S3 na vigezo vya usimamizi na ufuatiliaji huwekwa kazi.

### Kuanzisha kwa amri moja

Pakua imeji na uanzishe mfumo wa nodi moja wenye volim ya kudumu; badilisha neno la siri kuwa la wewe:

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Nafasi za ndani zinazofunguliwa kijiwe ni hivi:

- `127.0.0.1:5432`: Nafasi ya kuingia ya itifaki ya PostgreSQL; jina la mtumiaji na jina la hifadhidata kijiwe ni `anydb`.
- `127.0.0.1:9000`: Nafasi ya kuingia ya hifadhi ya vitu ya S3; uthibitishaji wa saini ya SigV4 huwekwa kazi kijiwe.
- `127.0.0.1:9187`: Nafasi ya usimamizi wa uendeshaji, inayotoa `/livez` kwa ukaguzi wa uhai, `/healthz` kwa ukaguzi wa uwezo na `/metrics` kwa viashiria vya ufuatiliaji.

Ikiwa unataka kuunganisha data moja kwa moja na orodha ya mashine mwenyeji, inapendekezwa kutuma `--user` yenye thamani sawa na ya mtumiaji wa sasa ili kuepuka tatizo la kukosa ruhusa za kuandika ndani ya kontena isiyo na mamlaka (ambayo kijiwe ina UID `65532`):

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Kukagua hali afya ya nodi

Thibitisha nodi iko tayari na uangalie matokeo ya vipimo:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Unaweza pia kuendesha moja kwa moja amri ya uchunguzi iliyojengwa ndani ya taswira ili kupima safu ya protokoli ya PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Unganisha na hifadhidata na kuthibitisha uhifadhi endelevu

Taswira ina mteja `anydb` uliojengwa ndani; hata ikiwa mwenyeji hauna `psql` iliyosakinishwa, bado unaweza kuunda meza na kufanya uchunguzi moja kwa moja:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Ikiwa kifaa chako kina `psql` au kiendeshi chochote cha PostgreSQL cha lugha yoyote, ungana moja kwa moja kwa kutumia mbinu ya kawaida:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Rejesha kontena na uthibitishe kuwa data imehifadhiwa katika hifadhi ya vipande vya vitu ya tabaka la chini:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Jaribu usimamizi wa mashirika mengi na lango la S3

Tumia mteja aliyewekwa ndani kuunda shirika na kuangalia orodha ya mashirika:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Angalia bandari ya lango la S3 kwenye nodi hiyo hiyo. Ufikiaji usiojulikana wa njia ya mizizi utarudisha `403 AccessDenied` kwa mujibu wa kanuni za S3, jambo linaloonyesha kuwa mnyororo wa uthibitishaji umeanza kufanya kazi:

```sh
curl -i http://127.0.0.1:9000/
```

Baada ya kutoa ufunguo wa ufikiaji kwa shirika, unaweza kuelekeza kiungo cha SDK yoyote inayolingana na S3 au zana ya mstari wa amri kwenye `http://127.0.0.1:9000` ili kuandika na kusoma vitu ndani ya mfano huo huo.

### Tumia Compose kupanga mazingira ya maendeleo ya ndani

Kwa maendeleo ya muda mrefu ya ndani, inapendekezwa kutumia `compose.yaml` kusimamia maneno ya siri, volimu za data na uchunguzi wa afya:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Zindua na subiri uchunguzi wa afya upite:

```sh
docker compose up -d --wait
docker compose ps
```

Ikiwa unahitaji programu-jalizi ya wavuti isiyo na maneno ya siri (kama pgAdmin 4 na DbGate) au mazingira ya kulinganisha ya PostgreSQL asili kupitia uundaji wa hatua moja, unaweza kutumia moja kwa moja ghala huru la [uwekaji wa kontena](https://github.com/anydb-run/docker) (taswira ya ndani ya China: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Mwongozo wa uwekaji wa kundi

Kutoka kwa mfumo wa nodi moja kwenda kundi, hakuna haja ya kubadilisha taswira wala kuanzisha vipengele vya nje vya uratibu.

Unahitaji tu kuandaa direktori ya usanifu ya [NestedText](https://nestedtext.org/) kwa kila mwenyeji na kuifungamana kwenye `/etc/anydb` ili kuanzisha kundi la upatikanaji juu la nodi tatu, au kuilifanya zaidi kuwa usanifu unaotenganisha uhifadhi na uchakataji.

### Mpangilio wa bandari na mtandao

Mbali na bandari za nje (`5432`, `9000` na `9187`), mawasiliano ya QUIC kati ya nodi yatautumia bandari tatu mfululizo za UDP kuanzia `peer_listen` (kwa kawaida `9200` hadi `9202`).

Kabla ya uwekaji, fungua bandari hizi za UDP kwenye jengo la moto la mtandao wa ndani wa kundi.

### Hali ya kwanza: kundi la upatikanaji juu lenye ulinganifu la nodi tatu

Tuchukulie kuwa mienyeji mitatu ya ndani ni `10.0.0.1` (nodi 1), `10.0.0.2` (nodi 2) na `10.0.0.3` (nodi 3). Pamoja, huunda mfumo wa makubaliano ya mashahidi wenye nakala tatu na hifadhi ya vitu ya msimbo wa kurekebisha makosa ya `2+1`, hali inayostahimili kushindwa kwa nodi moja bila kupoteza data wala kukatika kwa huduma.

Kwenye nodi 1, unda direktori ya usanifu `./conf` na uandike faili hizi nne:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Kwenye nodi 2 na nodi 3, tumia direktori hiyo hiyo, lakini badilisha `node_id` na `peer_listen` katika `node.nt` kuwa `2` / `10.0.0.2:9200` na `3` / `10.0.0.3:9200`, mtawalia.

Wenyeji watatu hufungamana kila mmoja na direktori yake ya ndani ya usanifu na data, kisha huzindua kontena kwa kutumia hali ya mtandao ya mwenyeji:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Baada ya nodi zote tatu kuzinduliwa, thibitisha hali yao ya kuwa tayari na wanachama wa makubaliano ya mashahidi:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Wakati huu, data yoyote inayoandikwa kwenye bandari ya `5432` au `9000` ya nodi yoyote itapitishwa kupitia urekebishaji wa vipande na tabaka la vitu ili kukamilisha uhifadhi endelevu kati ya nodi kiotomatiki; upande wa biashara unaweza kuunganisha balancer ya kawaida ya tabaka la 4 mbele ili kutoa kiingilio kimoja kwa nje.

### Hali ya pili: kugawanya kundi kwa majukumu ili kutenganisha uhifadhi na uchakataji

Ukubeba wa biashara unapozidi kuongezeka, unaweza kutenganisha na kuweka hifadhi yenye hali na viingilio vya uchakataji visivyo na hali kando, kisha kupanua na kupunguza kila tabaka kivyake.

- Lango huru la protokoli lisilo na hali (kwa mfano nodi 4 `10.0.0.4`):

  Katika `node.nt`, zima uhifadhi wa ndani na makubaliano, uhifadhi tu orodha ya urekebishaji inayoelekea kwenye kundi la nyuma, na weka `pg.nt` au `s3.nt` pekee katika direktori ya usanifu.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Nodi huru ya ukamilishaji usio wa wakati halisi:

  Unda usanifu wa `compact.nt` kwenye kifaa cha bei nafuu, kisha uendeshe `anydbd --roles compact` au mchakato huru wa usimamizi `anydb-compactd`.

  Hamisha muunganishaji wa LSM na ukusanyaji wa takataka kutoka kwenye nodi zinazoshughulikia uchunguzi wa mtandaoni.

- Kuimarisha TLS ya pande zote kati ya vituo vya data:

  Wakati nodi zinapowasiliana kupitia mtandao wa umma, lazima ziweke `peer_ca_cert`, `peer_cert` na `peer_key` kamili katika sehemu ya `tls` ya `node.nt` ili kuwezesha uthibitishaji wa pande zote na usimbaji wa QUIC kati ya nodi.

- Uandikaji moja kwa moja wa NVMe isiyo na mfumo kwenye Linux:

  Nodi za hifadhi za uzalishaji zinaweza kutangaza njia za vifaa vya bloku zisizo na mfumo katika `nvme_li` ya `obj.nt`.

  Wakati wa kuanzisha kwa mara ya kwanza diski isiyo na mfumo iliyotupu, lazima uthibitishe utambulisho wa kifaa kwa kutumia `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` ili kuepuka kuandika kwenye diski ya mfumo kwa makosa.

### Uchunguzi wa haraka wa vipengele vya usanifu

Maelezo ya viambajengo vinavyotumiwa sana katika `node.nt`:

- `node_id`: namba ya nodi isiyoweza kutokea mara mbili ndani ya kundi.
- `worker_core_cnt`: idadi ya viini vya kazi; mfumo utahusisha kila kiini cha kazi na mzunguko wake wa matukio, huku ukihifadhi pia viini vya ziada vya miundo ya msingi ili kushughulikia ukusanyaji wa nyuma na mitiririko ya mabadiliko.
- `pin_cpu_li`: orodha hiari ya viini vya CPU vya kufungamana (kama `1,2,3,4`), inayotumiwa kutenganisha viini katika mazingira ya uzalishaji.
- `keyspace_prefix`: kiambishi cha kimantiki cha awali cha nafasi ya ufunguo kinachoshirikiwa na injini zote.
- `data_dir`: njia ya ndani ya kuhifadhi vipande vya vitu na metadeta za direktori.
- `admin_listen`: anwani ya kusikiliza ya uchunguzi wa afya, vipimo vya ufuatiliaji na vizio vya usimamizi.
- `peer_listen`: anwani ya kusikiliza ya njia ya ndani ya QUIC kati ya nodi.
- `consensus`: kitambulisho cha kundi `cluster_id`, wanachama wa makubaliano `consensus_peer_li`, anwani za mbegu `seed_li`, orodha ya mashahidi `witness_li` na idadi ya awali ya vipande `shard_count`.
- `tls`: usanifu wa usalama wa usafirishaji kwa wateja na kati ya nodi, ukiwemo `mode` (`disabled`, `allow`, `require`), `cert`, `key`, pamoja na `peer_ca_cert`, `peer_cert` na `peer_key` kwa uthibitishaji wa pande zote kati ya nodi.
- Faili hiari za majukumu: `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` na `mail.nt` zinaweza kuongezwa au kuondolewa kulingana na hitaji ndani ya direktori hiyo hiyo.

## Jenga kutoka kwenye msimbo chanzo

Ikiwa unahitaji kupunguza ukubwa wa faili ya utekelezaji kwa kuzingatia majukumu au kushiriki katika maendeleo ya kiini, unaweza kuanzisha na kuzalisha kutoka kwenye direktori kuu ya ghala:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Mfano wa kujenga kando kwa kuzingatia majukumu:

```sh
# Jenga tu msingi wa hifadhi (vitu, ufunguo-thekisi, makubaliano na ukamilishaji)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Jenga tu lango la PostgreSQL na S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Ukaguzi wa eneo la kazi la ghala moja, kuendesha majaribio kwa moduli, na maelezo ya ujenzi nje ya mtandao, tazama [Ujenzi na Majaribio ya Ghala Moja](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Maghala Yanayohusiana na Masomo ya Ziada

- [Imej Rasmi ya Docker Hub](https://hub.docker.com/r/anydb/anydb): Imej iliyojengwa mapema kwa hifadhi mbili za ujenzi, Linux AMD64 na ARM64.
- [Umpangaji wa Kontena na Mazingira ya Maendeleo ya Kubonyeza Mara Moja](https://github.com/anydb-run/docker): Umpangaji wa maendeleo kwa kompyuta moja na hifadhi mbili za data, mazingira ya kulinganisha ya PostgreSQL asili na dhibitiwa ya wavuti.
- [Seti ya Majaribio ya Uendanao](https://atomgit.com/anydb/compat): Uthibitisho wa uendanao wa mwisho hadi mwisho unaolenga madhayivu halisi na programu za chanzo huria.
- [Eneo la Kazi la Tathmini ya Utendaji](https://atomgit.com/anydb/bench): Majaribio ya kigezo ya YCSB, TPC-H na mzigo mseto wa uhifadhi wa vitu.
