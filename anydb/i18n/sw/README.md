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

  Kukabilikia hifadhidata ndogo nyingi isiyo na kikomo, zinazoundwa wakati wowala na kushuka muda mrefu, rasilimali za kifaa zinapoganda, na mtu anajiamini amri mbele ya bahari.

- Uchanganifu wa uendeshaji na matunzo ni wa juu:

  Kadiri gharama za uendelezaji zinavyopungua, "kutengeneza tovuti kwa sentensi moja" kimekuwa jambo la kawaida.

  Kuwazidia viumbe mahiri mazingira na kuweka fungu za siri kunakuwa gharama mpya ya uendeshaji.

  Hifadhidata, hifadhidata ya vitu, majina ya kikoa, vyeti, barua pepe, majukumu ya muda, na nyingine nyingi zaidi.

  Huduma nyingi zinafanya kazi zenyewe mwenyewe, na gharama za matengenezo ni kubwa.

- Uwezo wa kupanukiwa ni mdogo:

  Suluhisho kama [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) limejengwa kwa kutumia SQLite na hifadhidata ya vitu. Ingawa linaanza kwa urahisi, ukomo wa ukubwa wa hifadhidata moja ni GB 10 pekee, na uandikaji pia unakabiliwa na kikomo cha mfululuo wa sehemu moja.

  Mara tu trafiki ya programu iliyoundwa kwa urahisi inapopanda ghafla na data inazidi, hifadhidata hupanda haraka kwenye ukomo wa muundo wa ukubwa na kasi ya mchakato.

Enzi mpya inahitaji muundo mpya.

AnyDB imetengenezwa kwa maana haya; imejengwa kutoka sifuri kwenye Rust, ikibuni msingi kamili wa tekinolojia unaoshikilia hifadhidata isiyo na kikomo kwa era ya akili bandia.

AnyDB = hifadhidata ya vitu + hifadhidata + mazingira ya utekelezaji ya vitendaji visivyo na seva + majukumu ya muda + seva ya barua pepe + maombi ya vyeti ya kiotomatiki + utambuzi wa majina ya kikoa + …

## Faida za usanifu

### Hifadhidata na Mijariti Isiyo na Kikomo

Hifadhidata za jadi kila unapounda hifadhidata au jafti mpya, inahitaji kuunda kifuu na faili za kimwili nyingi kwenye mfumo wa faili, kukusanya kifuu cha mfumo, na kuchukua nafasi ya MB kadhaa kwenye diski pamoja na kumbukumbu na vidakuzi vya faili vinavyoongezeka; ukifika maelfu, inaweza kuvunja nodi.

Kwenye AnyDB, kila kitengo, hifadhidata na jafti ni kumbukumbu ndogo ya namba kwenye nafasi ya vifungo yenyengo; haitengenezi faili za kimwili, na haiamini mchakato wa pekee au kiini cha kumbukumbu cha kudumu.

Kuunda kitengo kipya tupu au hifadhidata tupu, kinaongeza takribani KB 1 tu ya metadata kwenye diski; kuunda jafti tupu, kinaongeza baibu chache tu za metadata.

Data na metadata hukuzwa kama inavyohitajika, na kutorishwa otomatiki wakati wa kusitisha: hata kama kwenye kikundi kiko hifadhidata na mijariti nyingi za mia milioni ya mawakala walioounda na kulala muda mrefu, bila maombi kumbukumbu inayotumika ni karibu sifuri, na maombi yanapotoka, majibu yanatoka mara moja.

### Msingi mmoja unashughulikia teksi nzima, huku ukipunguza gharama za uendeshaji

Picha moja ya pamoja inabeba uwezo wote unaohitajika kwa upande wa nyuma wa tovuti kamili, inawezeshwa kama inavyohitajika:

- Hifadhidata ya uhusiano ya usambazaji (inayolingana na PostgreSQL, ikiwa na utafutaji wa vekta na maandishi yote kwa ndani)
- Uandikaji na usomaji wa thamani za funguo za Valkey, skripti za Lua na nakala za usomaji pekee (huwashwa kadiri inavyohitajika)
- Hifadhidata ya vitu inayolingana na S3
- Mfumo wa michakato ya kazi bila seva
- Kazi za kipindi za usambazaji
- Seva ya barua pepe
- Ombi la cheti la kufanya kazi kwa kiumare
- Ufumbuzi wa jina la tovuti la mamlaka

Hakuna tena haja ya kusanidi tena tena vitambulisho kati ya huduma nyingi za wingu; idara moja inaweza kusimamia idhini, mipaka na uondoaji kwa mabadiliko moja.

Kujumuisha mfumo wa michakato ya kazi bila seva, injini ya hifadhidata na hifadhidata ya vitu kwenye mchakato mmoja, inaweza pia kuondoa kwa moja gharama za mawasiliano kati ya huduma, na kuleta ongezeko kubwa la uwezo:

- Kupunguza gharama za mtandao wenye nguzo nyingi na kizuani:

  Katika muundo wa wingu wa jadi, michakato ya kazi ikichunguza hifadhidata inahitaji kupita mtandao, mgongano wa TLS na kizuani cha mkusanyiko wa mawasiliano (ndani ya chumba moja kwa kawaida ni ms 1 hadi 5, kati ya kuta au kupitia kizuani cha HTTP mara nyingi huenda hadi ms 10 hadi 30); michakato au hifadhidata ikikosa au kuandika kwenye hifadhidata ya vitu vya wingu pia inahitaji kupitia HTTPS, uthibitisho wa saina na kutuma kwa kizuani (mara moja ms 10 hadi 50, mwisho mrefu mara nyingi huenda hadi ms 50 hadi 150).

  Maombi moja ya biashara inayojumuisha machunguzo machache ya hifadhidata na ukosa/kuandika wa faili mara moja au mbili, mtandao kati ya huduma pekee unaweza kulisha ms chache hadi zaidi ya 100.

- Mawasiliano ya moja kwa moja ndani ya mchakato, kasi ya kumalizio hadi kumalizio inayoongezeka kwa mkali:

  AnyDB inajumuisha mfumo wa michakato ya kazi wa ndani ya `workerd`, injini ya hifadhidata na hifadhidata ya vitu kwenye mchakato mmoja, ikishiriki mzunguko mmoja wa matukio ya `hio`; michakato ya kazi ikisambaa hifadhidata ya nodi hii, hifadhidata ya vitu na kizuani cha matukio hutumia moja kwa moja njia ya ndani ya mchakato, HTTP sifuri, mgongano wa nyongeza wa usimbikizaji sifuri, kutuma kwa nje kwa kizuani sifuri.

  Ndani ya nodi hii, machunguzo ya hifadhidata mara moja na ukosa/kuandika wa vitu vimeshuka hadi ngazi ya ms 0.1 hadi 0.5 (kati ya nodi za kikundi kupitia QUIC ya ndani pia ni ms 0.5 hadi 2 tu).

  Kulinganisha na muundo wa huduma nyingi za jadi zinazojumuishwa, uchelewushaji wa mawasiliano ya hifadhi na machunguzo ya hifadhidata mara moja unaweza kupunguzwa mara 10 hadi 50; kwa ajili ya kifuani cha kawaida na kazi za mawakali zenyo machunguzo mfululuzi ya hifadhidata, ukosa/kuandika wa faili na kuzuia callback ndani ya maombi ya kila mara, kasi ya kujibu kumalizio hadi kumalizio kwa kawaida huongezeka mara 5 hadi 20, na uchelewushaji mrefu wa mkali zaidi pia hupunguzwa kwa mkali.

### Kupunguza gharama za uhifadhi kwa kiasi kikubwa

- Hifadhidata ya vitu: Kode za ukusanya na ukandamizaji wa wazi wa ngazi

  Kulinganisha na nakala tatu za jadi zinazochukua nafasi 3x ya diski, kode za ukusanya zinahitaji tu 1.5x (kikundi dogo `2+1`, `4+2`) hata 1.25x (kikundi kikubwa `8+2`, `16+4`); kwa njia ya ziada pekee, nafasi inayopunguzwa ni 50% hadi zaidi ya 58%.

  Kuongeza ukandamizaji wa wazi wa ngazi wa `mzstd` na LZ4 zilizotekelezwa kwa Rust safi, kwa vitu vya rekodi, JSON na maandishi kwa kawaida bado vinaweza kupunguza 50% hadi 75% (vitu vilivyopunguzwa vya sauti, video na picha huitwa kwa kisheria, na kompyuta haitumii kwa ushindi).

- Hifadhidata ya uhusiano: Kupunguza gharama kwa mkali ukilinganisha na nakala tatu za PostgreSQL za jadi

  PostgreSQL ya jadi yenye uendeshaji wa juu kwa kawaida hutumiwa kwenye muundo wa kiti kimoja na vifupi viwili vinavyounda nakala tatu, data ya mijariti, chati na rekodi zote zinapaswa hifadhiwa kwa nakala tatu.

  Pamoja na hilo, PostgreSQL kwa msingi hushawishi tu ukandamizaji wa thamani moja (TOAST, inayotumia `pglz` au `lz4`) kwa saua zilizopita KB 2; katika mijariti ya biashara ya kawaida, mistari midogo nyingi, maandishi mafupi na kurasa za chati kwa msingi hazikandamiziwi.

  AnyDB hufanya ukandamizaji wa ngazi kwa kundi la data kwa ujumla kwa mijariti na chati (ngazi ya joto hutumia LZ4, ngazi ya baridi na joto hafifu hutumia `mzstd` yenye uwiano wa ukandamizaji mkubwa zaidi na inayokidhi kamusi ya pamoja), kisha inahakikisha kwenye diski kwa njia ya kode za ukusanya (1.5x au 1.25x), na katika mandhari pia inahitaji kugusanya mara moja tu.

  Kufanana kwa uwiano wa ukandamizaji na faida za kode za ukusanya: hata kama biashara inaunganiwa na maandishi makubwa (PostgreSQL ilishawisha TOAST ukandamizaji), jumla ya nafasi ya diski kwa kawaida ni kiasi cha tatu hadi kiasi cha tano la nakala tatu za jadi; kama biashara inaunganiwa na mistari midogo ya kawaida na chati nyingi, nafasi ya diski hata inaweza kushuka hadi kiasi cha tano hadi kiasi kumi.

### Kuvuka kikomo cha hifadhidata moja na kupanua kwa urahisi kwa upande wa mlalo

- Aziwa kwa urahisi, bila kuhamisha hifadhidata wakati wa kuongezeka kwa data:

  AnyDB chini chimegawa mwelekeo unaojengwa kulingana na hifadhidata ya usambazaji wa vipande.

  Mikoa midogo inayoundwa kwa urahisi hupanuka kiotomatiki katika vipande na nodi mbalimbali wakati wa kuongezeka kwa mkondo, bila kuhitaji kuzima huduma ili kugawanya au kuhamisha kati ya mazingira.

- Tabaka la hesabu lisilo na hali:

  Data yote la kudumu limejaa katika tabaka la hifadhidata ya vitu; nodi za hesabu kwa mahali pa karibu zinaacha tu kumbukumbu ya kukuza ambayo inaweza kubadilishwa wakati wowala.

  Nodi za hesabu zinaweza ongelezwa au punguzwa wakati wowala kulingana na msongamano; hata ukileta kwa ajili ya ushindi, hakuna haja ya kufuta diski ya mahali pa karibu, baada ya mkataba kukwisha (sekunde 15 kwa msingi, inaweza kupanga kama inavyohitajika) nodi nyingine zikachukua kazi kwa kiumare, miamala iliyoandikishwa haina upotevu wowote.

- Inakidhi ongezeko la kasi:

  Nodi za hifadhi na poole za hifadhi zote zinakidhi usambazaji wa mtandaoni bila kukatisha, bila haja ya kuzima na kuhamisha hifadhid

  Kwa mfano, katika hatua za awali tumetumia mashine 3 kuunda poole ya hifadhi ya `2+1`; baada ya kuongeza mashine mpya kadiri data inavyokua, tunaweza kuunganisha poole mpya kwa uwiano wa `8+2` unaohifadhi nafasi zaidi, kisha kuongeza uzani wa poole hiyo ili data mpya iendekezeke kwenye poole hiyo kiotomatiki.

  Unapohitaji kuondoa mashine za zamani, punguza uzani wa poole ya zamani hadi 0; mfumo wa nyuma utapunguza kasi kiotomatiki na kuhamisha data ya zamani kwenye poole mpya ili kutoa nafasi kwa usomaji na uandishi wa mtandaoni, na baada ya data yote kuondolewa, poole ya zamani inaweza kuondolewa salama.

- Kutenganisha ulinganishaji wa nyuma na uwezo wa kuuliza wakati wa uendeshaji:

  Uunganishaji wa data na ukusanyaji wa takataka unaotumia diski sana unaweza kuwekwa kwenye mashine nyingine za bei nafuu na kufanywa kwa njia isiyo ya wakati halisi, bila kuteka uwezo wa kompyuta au upana wa bendi wa diski wa maswali ya mtandaoni, hivyo kuhakikisha uthabiti wa ucheleweshaji hata chini ya mawasiliano mengi.

### Mfumo wa msingi uliotengenezwa wenyewe na kulala kwa viungo

- Mfumo wa msingi uliotengenezwa wenyewe wa kazi zisizo za wakati halisi na maktaba ya mtandao:

  Ufundu wa msingi unategemea [hio](https://atomgit.com/anydb/hio) tuliyotengeneza wenyewe, unaojumuisha kikamilifu upangaji usio wa wakati halisi, I/O ya faili, pamoja na mifumo ya mtandao ya TCP, UDP, TLS, HTTP na QUIC; kwenye Linux, kwa msingi hutumia `io_uring` na kulingana kiotomatiki na `epoll`.

  Unatumia usanifu wa utiifu mmoja kwa kila kiini, huku nyuzi za kazi zikihusishwa moja kwa moja na viini vya CPU; kila kiini hupata mzunguko wake wa matukio na kiini chake cha kumbukumbu, hivyo kuondoa ushindani wa funguo kati ya viini na kubadilisha muktadha kwenye njia zenye kasi zaidi.

  Katika ulinganisho uliofanywa kwenye mashine halisi 11 za majukwaa mbalimbali na mazingira 103 ya kipimo, kasi iliongezeka kwa wastani ×1.4 ikilinganishwa na mazingira ya kawaida ya uendeshaji wa asynchronous ya Rust.

- Muunganisho mingi isiyo na shughuli karibu haiteumi kumbukumbu:

  Kwenye Linux, vipimo vya kweli vya viungo 20,000 vya TCP vilivyokuwa visitumikaji vilichukua tu 311.2 KiB za kumbukumbu ya heap, yaani, takribani byte 15 kwa kila kiungo.

  Kiungo kikishakuwa kisichotumika, mfumo huachia kumbukumbu yake ya kusoma na kuandika pamoja na muktadha wake wa utekelezaji, huku kikiacha tu kiashiria kidogo sana cha kusikiliza bandari, bila tena kutumia kumbukumbu bure.

  Viungo visivyotumika kwa muda mrefu hupangwa pamoja katika makundi ya hali za mazungumzo; kumbukumbu ya kimwili iliyobaki hutungwa mara kwa mara na kurudishwa kwa mfumo uendeshaji.

  Mara tu mteja anapotuma ombi jipya, mfumo huamsha na kurejesha hali ya awali mara moja, bila biashara kujua kilichotokea.

## Uzoefu wa haraka

Tumia Docker na amri moja kuamsha toleo la nodi moja lenye volim ya kudumu (badilisha maneno ya siri kwa nenosiri lako):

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

Kwa maelezo zaidi kuhusu maendeleo ya ndani, ukaguzi wa afya na upangaji wa Compose, tazama [Mazingira ya Maendeleo](./deploy/dev.md); kwa usakinishaji wa faili za binary kwenye mashine za mtandaoni na kikundi cha uendeshaji wa juu, tazama [Kikundi cha Mtandaoni](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` inatumika tu kuweka nywaka ya chaguo-msingi ya PostgreSQL; ikiwa unahitaji kuanzisha kwa pamoja siri za kuingia kwenye hifadhi ya vitu ya S3, angalia [Kuanzisha na Usimamizi wa Uhakika](./deploy/init.md).

## Njia za Hati

- [Muhtasari wa Muundo](./arch/overview.md): umelekezi ya tabaka za stack nzima, utawala wa mwenyeji wengi na mifumo ya kuunganisha katika mchakato mmoja kwa kila tabaka.
- [Tabaka la Hifadhi ya Vitu](./arch/storage.md): unufiki na protokoli ya S3, mifumo ya kusahihisha mlio, ukandamizaji wa tabaka, upandishaji wa kasi, usambazaji wa makubaliano na kuandika moja kwa moja kwenye diski tupu.
- [Tabaka la Bebedia ya Uhusiano](./arch/db.md): unufiki na PostgreSQL, injini ya kichwa-changa kwa hifadhi yenye kubuni kama vitu, kumbukumbu ya ngazi mbili, hesabu bila hali na matukio ya usambazaji.
- [Runtime ya Funkseni na Huduma za Upanuzi](./arch/runtime.md): runtime ya funkseni ya kuingia ndani ya `workerd`, kazi za muda wa usambazaji, barua pepe, vishahada na uchambuzi wa majina ya domain.
- [Mazingira ya Uhandisi](./deploy/dev.md): uanzishaji wa haraka wa nodi moja ya Docker, uhakiki wa uendeshaji endelevu, usimamizi wa viungo viwili na mipangilio ya Compose.
- [Kikundi cha Mtandaoni](./deploy/cluster.md): chaguo la kubuni Linux na uwekaji wa systemd, upatikanaji wa nodi tatu na kikundi cha kutenganisha hifadhi na hesabu.
- [Kuanzisha na Usimamizi wa Uhakika](./deploy/init.md): nywaka ya kompyuta moja, uanzishaji wa injini zote (PostgreSQL na siri za S3) na urejeshaji wa msimamizi mkuu.
- [Mgawanyo wa majukumu na tokeni za upande wa udhibiti](./deploy/control.md): mgawanyo kati ya hifadhidata na violesura vya HTTP, uidhinishaji wa majukumu asilia na muundo wa tokeni moja kwa wote.
- [Kufungua PostgreSQL na Vihakiki](./pg/provision.md): usimamizi wa viungo na bebedia nyingi, idhini ya wadhifa na vipanuzi vilivyowekwa ndani.
- [Kuanzisha na kuidhinisha Valkey](./valkey/provision.md), ikiwemo [kuunganisha na kusoma/kuandika](./valkey/usage.md), [kutekeleza skripti za Lua](./valkey/lua.md), [nakala za usomaji pekee](./valkey/replica.md) na [kuchunguza matumizi](./valkey/metering.md).
- [Kufungua na Kuweka Hifadhi ya Vitu](./storage/provision.md): mtoho wa hifadhi, siri za kuingia, muunganisho wa mteja na upanuzi wa mtandaoni.
- [Kufungua na Kuweka Runtime ya Funkseni](./fn/provision.md): utangazaji wa funkseni, wito wa kisababishaji na kuunganisha ndani ya mchakato.
- [Mwongozo wa Faili za Mipangilio](./deploy/config.md): maelezo kamili ya faili ya `node.nt` na faili za `.nt` za kila wadhifa wa chaguo pamoja na vigezo vya mazingira.
- [Uchambuzi wa Domain](./dns/provision.md): mkoa na rekodi za siri, rekodi za kuchanganya za barua pepe.
- [Uotomatiki wa Vishahada](./cert/provision.md): utoaji na uwezekaji wa ACME, kupakia upya kwa kasi na usafirishaji kwa mipeto nyingi.
- [Huduma ya Barua Pepe](./mail/provision.md): kufungua domain ya barua pepe, DKIM, usafirishaji wa njia na akaunti za kutuma barua pepe.

## Jenga kutoka kwenye msimbo chanzo

Ikiwa unahitaji kupunguza ukubwa wa faili la binary kwa wadhifu au kushiriki katika maendeleo ya kernel, unaweza kukopya kituo cha hewai `anydb` kufanyia kubuni (weka Rust toolchain na [Bun](https://bun.sh) kabla):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Kuchukua toleo la imara la workerd ya kienyi (inayohitajika kushughulikia kipeo cha eneo la programu)
./sync.js

# Kubuni seva (anydbd) na zana ya mstari wa amri (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Kubuni la chaguo-msingi linajumuisha PostgreSQL, S3, hifadhi ya vitu, kichwa-changa cha usambazaji, makubaliano, kazi za muda, uchambuzi wa domain na uwezo wa barua pepe, bila haja ya kubuni Bazel. Ikiwa unataka kujumuisha runtime ya funkseni bila seva (`workerd`) pamoja, boresha Bazel na kufungua sifa ya `worker_workerd`.

Mfano wa kujenga kando kwa kuzingatia majukumu:

```sh
# Jenga tu msingi wa hifadhi (vitu, ufunguo-thekisi, makubaliano na ukamilishaji)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Jenga tu lango la PostgreSQL na S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Ikiwa unataka kushiriki katika maendeleo na kuendesha seti ya majaribio, tegea `./init.sh` kubuni skripti za pamoja za uhandisi kishaendesha `./test.sh`; kabla ya kubuni, unaweza kutumia `./sync.js --dry-run` kufanya ukaguzi wa msingi wa saru ya eneo la programu. Maelezo zaidi ya uhakiki wa eneo la programu, majaribio kwa moduli na kubuni nje ya mtandao, angalia [Kubuni na Kujaribu Kiti Mmoja](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Maghala Yanayohusiana na Masomo ya Ziada

- [Imej Rasmi ya Docker Hub](https://hub.docker.com/r/anydb/anydb): Imej iliyojengwa mapema kwa hifadhi mbili za ujenzi, Linux AMD64 na ARM64.
- [Umpangaji wa Kontena na Mazingira ya Maendeleo ya Kubonyeza Mara Moja](https://github.com/anydb-run/docker): Umpangaji wa maendeleo kwa kompyuta moja na hifadhi mbili za data, mazingira ya kulinganisha ya PostgreSQL asili na dhibitiwa ya wavuti.
- [Seti ya Majaribio ya Uendanao](https://atomgit.com/anydb/compat): Uthibitisho wa uendanao wa mwisho hadi mwisho unaolenga madhayivu halisi na programu za chanzo huria.
- [Eneo la Kazi la Tathmini ya Utendaji](https://atomgit.com/anydb/bench): Majaribio ya kigezo ya YCSB, TPC-H na mzigo mseto wa uhifadhi wa vitu.
