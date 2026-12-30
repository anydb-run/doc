# anydb_usage

Andika kwa mkusanyiko muda wa CPU na mabadiliko ya hifadhi ya shirika tofauti kwenye TiKV. Ombi za mbele hutuma tu mabadiliko kwa kurupurumu la kiume. Huduma za PostgreSQL na Valkey zinatumia `UsageReceiver::into_metered`, zikilia tu maelezo ya kupata na maendeleo ya kutuma. Vipimo vya utambuzi kama mamlaka ya kuingia, mtiririko wa mtandao na idadi ya kusoma na kuandika hujaa kwenye mandhari ya kumbukumbu ya upandaji.

## Muhtasari wa CPU kwa mtumiaji

Jumlisha nanosekondi halisi za CPU za mthari kwa shirika, injini, kipeo cha hifadhi, saa ya UTC na namba ya mtumiaji wa hifadhi. Ukiwa na muunganisho, mamlaka na nyundo nyingi zinazotumia namba ya mtumiaji ileile, ziunganishe. Shirika tofauti, injini tofauti au kipeo cha hifadhi tofauti zenye namba ileile zinabaki huru. Ombi isiyoshikilia namba ya mtumiaji inajaa kwa kipekee. Ombi za mfumo na hifadhi maalum ya upandaji hazikupati.

`TiKvUsageStore::cpu_usage` inasoma kipindi kamili cha saa cha hifadhi kulingana na `UsagePeriod`, ikijumuisha nusu ya mwanzo na kutojumuisha nusu ya mwisho. Kusoma kwa kurasa za kiwango cha fungu kwa mara moja hupata jumla ya nanosekondi za watumiaji wote, ambapo `None` kwenye thamani ya kurejeshwa inamaanisha matumizi yasiyopewa. Jumla ya hifadhi nzima ni jumla ya maelezo yote, hakuna hifadhi zaidi au kupata la hifadhi nzima. Kubadilisha vimo huundwa wakati wa matokeo tu; sentensi mbili zenye nanosekondi 500 zikamilishwa ni mikrosekondi 1.

`cpu_usage`, `storage_usage` na `database_usage` ni viozi vya kuthibisha vya msingi, vinavyotumia kipindi kilichotolewa na mtawili. Kupata unatumia `confirmed_usage`, na kuthibisha maendeleo ya kudumu wakati huo huo.

## Kulinganisha hifadhi nzima

`TiKvUsageStore::database_usage` inatumia picha moja ya TiKV kusoma CPU na uwezo. CPU husoma kipindi kilichobainishwa tu. Uwezo unasoma historia ya mabadiliko ya hifadhi hiyo kwa mwenyeji na saa, ukitumia mabadiliko halisi ya kabla ya mwanzo kurejesha kushuka. Kuruka kurasa hushika tu hali ya hesabu ya mwenyeji wa sasa na makadirio ya watumiaji yaliyohesabiwa.

Kwa mfano, mwezi uliotangulia andika baiti 24, siku ya kwanza ya mwezi huu hakiwa na utendaji wowote, bado kuna ukusanyaji wa baiti·siku 24 kwa siku nzima. Kusoma cha nyuma huongeza kipindi hiki, hakuhitaji kuandika kumbukumbu kwa saa kwa kila hifadhi iliyosimama. Mabadiliko ya kihistoria yanatumia pia kurejesha kushuka la mwanzo, na lazima ihifadhiwe kikamilifu kabla ya kuingiza kumbukumbu za kupita.

Thamani ya kurejeshwa inatenganisha `Share` kwa namba ya mtumiaji. CPU hupewa mteule, uwezo hupewa mwenyeji. Vyeti visivyoingizwa vinajaa kwa kipekee. Matumizi ya kusoma hayiiandikwi kwenye TiKV; mabadiliko ya kihistori mengi zaidi, kusoma kinachohitajika kwa kuhesabu upya ni nyingi zaidi.

## Ukarabati

- `UsageCollector::flush_in` inarejesha muda hadi tukio la kutuma linalofuata. Ukiwa mwelekeo wa kuandika uliosajiliwa imeshuka, inasubiri tu saa kamili ya UTC inayofuata, na haianzishii saa kwa shirika kila moja. Shirika zote za mkusanyaji huyo hushirika wakati mmoja wa kumaliza.
- Maelezo na maendeleo ya kuandika ya PostgreSQL yako kwenye `<prefix>_pg`, ya Valkey yako kwenye `<prefix>_valkey`. Mabadiliko ya kila nafasi ya fungu inayolengwa huandikishwa kwa utaratibu wa fungu na kufupishwa kwa vipande. Tukio la kujaribu upya huondoa vipande tayarishwa. Muda wa kujaribu upya hutumia thamani ndogo kati ya mzunguko uliopangwa na sekunde 5, hakuhitaji kusubiri ombi mpya.
- Chini ya mwelekeo mchanganyiki, PostgreSQL na Valkey kila moja inakusanya matumizi ya viungo vyote vya kazi. Zote mbili hushirika mandhari ya upandaji, na kumbukumbu ya maendeleo ya kutuma ni huru. Mandhari ya upandaji hutumika kwa utambuzi tu, haiwezi kupitishwa upya kwenye kumbukumbu.

Ukiwa kurupurumu limejaa, PostgreSQL hujaribu upya kabla ya kupima kifuatacho. Ukibaki jambo kwa kurudia, sentensi mpya huzebekwa, kwa kuzuia mtawili wa ndani asubiri kurupurumu lifunguliwe kwenye kazi ileile. Valkey inapotuka utambulisho au hifadhi, inashika uwekezaji wa zamani, ikisubiri nafasi kurupurumu kabla ya kutoa. Muda wa kusubiri hauhesabiwi kwenye CPU. Ukiwa usimbaji umevunjika na maelezo ya CPU yaliyosubiri kufikia kiwango, mkusanyaji hushuka kuchukua data mpya kutoka kurupurumu, akifupisha upya kwa kipande cha awali. Ukiwa PostgreSQL inasimama, kupitia `finish_input` inachukua data iliyobaki kurupurumu, kisha ifupishe kipande cha mwisho. Kurudia kipande kinaweza kukusanya tu kumbukumbu bado zinaweza kurejeshwa, siwezi kurejesha data ya kumbukumbu isiyofupishwa kabla ya mchakato kuondoka kwa ghafla.

## Kuandika tu matumizi ya hifadhi yaliyobadilika

Kila mchakato unakusanya mabadiliko ya uwezo wa ndani kwa kipekee. CPU kwa sasa hufupishwa kwa mkusanyiko kwa dakika. Ukito halisi wa hifadhi unafikia MB 128, unafupishwa ukingoni wa dakika. Mabadiliko mengine yanasubiri saa kamili ya UTC inayofuata. Hifadhi isiyo na mabadiliko haizalishi kumbukumbu. Kuondoka kwa kawaida, ukarabati wa wazi na msukumo wa uwezo vinaweza kufupisha mapema.

## Kutoirudia kati ya nyundo nyingi

Kuondoa upitilifu kunakubalika kwa kurudia la kipande kimoja tu. Nyundo mbili zinazotumia ms 5 kila moja, ingawa namba ni sawa, jumla ni ms 10. Nyundo mbili zinazoongeza MB 80 kila moja, zikawa kwenye kiume chake kinachokupa saa kamili kufupisha, kisichojibu swali la kutambua kwa nyundo nyingi kama zimezidi MB 128.

Nyundo mbili zinazoongeza MB 128 kila moja, jumla inapaswa kuongeza MB 256. TiKV kwenye tukio moja linasoma maendeleo ya kutuma na mistari ya mabadiliko kwa mkusanyiko, ikichanganya baadae kuandika kwa atomiki. Kurudia kwa muda kuisha hutumia namba ya kipande cha awali. Vipande vilivyofupishwa huondolewa, vilivyogongana viweishe kusomwa upya. Kila mwelekeo wa kuandika unahitaji namba ya nyundo huru, na mabadiliko moja ya biashira yanatolewa kwa mwelekeo mmoja wa kuandika.

- Takwimu ya ndani hutumia mabadiliko halisi yaliyotolewa na mazungumzo, kukiweka kwenye saa kwa muda wa kukusanya. PostgreSQL kwa sasa huhesabu data ya mistari, kufuta index hakuna ukubwa kamili wa thamani ya awali. Valkey kufunua mstari huhesabu tofauti halisi kwa urefu wa zamani uliokumbukwa na tukio la kuandika, kuweka fungu nyingi zina jina kimoja huhesabu tu thamani ya mwisho. Uwezo usioundwa unajaa kwa kipekee. Mabadiliko yaliyofifia kabla ya kutoa wa mazungumzo hayawezi kurejeshwa.
- Ukifungua mabadiliko kila moja, tumia `StorageBatch::record` kuingiza mwenyeji, wakati wa kutuma na idadi ya baiti kabla na baada ya mabadiliko. Dakika uliyothibitisha kwa chanzo, tumia `advance`, kisha tumia `flush` ya mkusanyaji. Kipande kimoja cha mabadiliko kinachagua chanzo kimoja tu.
- `TiKvUsageStore::storage_usage` inarejesha uwezo wa mwisho wa kipindi na jumla ya baiti·milisekondi kulingana na uwezo wa mwanzo na kipindi cha saa kamili kilichothibitishwa. Utafutia unareka kipindi cha kutulia, ukikokotoa moja kwa moja kulingana na kushuka na nafasi. Kukuza MB 100 kisha kufuta baada ya nusu saa, ikiwa mabadiliko mawili yote yaliyotolewa, hesabu ni MB·saa 50.

## Kutambua kama kila kitoa kumaliza

Kila nyundo ya kila injini inarudia mstari mmoja wa maendeleo ya kutuma. Wakati huduma anashuka, anaita `register_writer`, akisajili alama ya muda ya mchakoto huu kwenye TiKV. Kiungo cha kazi kinachukua ombi za biashira baada ya usajili kukamilika. Namba ya kipenda huongezeka kwa nafasi ya fungu inayolengwa tofauti, na kurudia haijalilani mwendelezo wa utengenezaji wa injini nyingine. Wakati wa uwasilishaji wa mzunguko, kila mwelekeo wa kuandika unaoendeshwa kwa pamoja unahitaji namba ya nyundo huru.

Kila saa kamili, `flush_metered` hufuata kwanza data iliyoung'oa kurupurumu, ikisasisha maendeleo baada ya vipande vyote kufupishwa. Hata kama nyundo hiyo haina matumizi, inasasisha mstari huo tu. Mkusanyaji unathibitisha kwa mabadiliko yaliyosafirishwa. CPU inayotolewa baada ya kufunga kumbukumbu huingizwa kwenye saa isiyofungwa bado, takwimu ya uwezo huhesabiwa kwa wakati wa kukusanya. Mabadiliko yasiyotolewa bado au yaliyofifia hayawezi kurejeshwa.

`source_progress` inarejesha namba ya nyundo na hali. Saa ni thamani ya mwisho isiyofungwa kwenye kipindi kilichothibitishwa.

- `Starting` inamaanisha namba ya nyundo imesajiliwa, na inathibitisha wakati wa uthibitisho wa nyundo zote za injini hiyo. Wakati huu haiwezi kuandika matumizi. Ukiwa uthibitisho umeshindwa, inaweza kujaribu upya kwa namba ya nyundo ileile, na hapataki kutokana na ugoria.
- `Active` inamaanisha kuandika kimvutika. Baada ya nyundo kutoroka, maendeleo yasimama kwenye nafasi ya uthibitisho wa mwisho.
- `Closed` inaonyesha utumisho wa kuzima uliokamilika. Ikiwa bado kuna chanzo cha kuandika, usubiri nodi zilizozimwa. Zote zimesimwa, unaweza kusoma hadi alama ya saa ya mwisho iliyothibitishwa.
- `Gap` inaonyesha ukabidhi usio wa kawaida, kuzima lisilopoea, au kutowezewa rekodi ya uwezo. Usomaji unaweza kuendelea; kuanzisha upya haitaondoa pungufu kiotomatiki.
- `Unknown` inaonyesha uwepo wa kuandika yasiyorejisterwa. Ikiwa hakuna rekodi yoyote ya urejisho au chanzo kinalotajwa, uthibitisho huuakishiwa.

`confirmed_usage` inasoma matumizi ya nodi zote

Mabadiliko haya yamegeuza muundo wa binary wa maendeleo ya wasilisho. Majaribio ya kuunganisha mfano hutumia nafasi tupu ya ufunguo wa majaribio. Kusoma muundo wa zamani kitatoa hitilafu; huwezi kufuta mistari ya maendeleo na kurejeleza mizunguko ya zamani moja kwa moja.

Data ya kumbukumbu isijamilishwe, vuguvugu vingi vikikusanya tukio lilemo lilemo mara kwa mara, na kurejeleza kwa namba tofauti ya mzunguko baada ya kuanzisha upya—vyote vinahitaji usawazishaji wa upande wa juu. Data ya makadirio haikokangaliwi moja kwa moja.

## Mfano wa kusoma

`examples/read_cpu.rs` inaonyesha jinsi sehemu ya nyuma inayotegemeka inavyosoma kipindi kilichothibitishwa. Mfano huu unasoma tu nafasi za ufunguo zilizopo, haziundii rasilimali. Watumiaji wa upande wa chini wanapaswa kutafuta kupitia kiolesura cha bili cha kusoma tu kilicho idhiniwa, na hawapaswi kugusa vidhibiti vya utambulisho vya TiKV.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Matokeo huanza kwa kuorodhesha maendeleo ya vuguvugu vinavyoanza kwa `source`, kisha kila mstari unaonyesha kwa mpangilio nambari ya mtumiaji wa hifadhidata na nanisekonde za CPU. Nambari ya mtumiaji sifuri inamaanisha kuwa haijawekwa chini ya mtumiaji yeyote. Nambari za saa zinaanza kutoka enzi ya Unix; wakati wa uthibitishaji katika mfano unahitaji kubadilishwa kuwa wakati wa mwisho ambao chanzo kimeshakamilisha kuripoti.
