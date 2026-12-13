# AnyDB

AnyDB ni hifadhidata iliyosambazwa yenye mikataba kadhaa, iliyoandikwa kwa Rust pekee. Imejengwa kwenye hifadhidata ya ufunguo-na-uthamani ya [TiKV](https://github.com/tikv/tikv) na mpangaji wa kila kiini usio na kufuli, na kwa asili inalingana na mikataba minne ya PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) na Valkey(Redis).

Inaleta mikataba mbalimbali chini ya hifadhidata iliyoumbwa kwa usambazaji, watumiaji wengi na msingi wa upimaji mmoja, na hivyo kuepuka kuhakikisha vikundi tofauti vya injini kila moja; pia inaruhusu upanuzi laini wa mlalo chini ya kiwango cha milioni tisa na uendeshaji wa muunganisho milioni nne ambao haumtumiwi.

Badala ya kufanya kazi kama hifadhidata kuu huru, AnyDB pia inaweza kuwekwa moja kwa moja kama hifadhidata chini ya hifadhidata kuu zilizopo za PostgreSQL(PG), MariaDB(MySQL), Oracle na Valkey(Redis), kwa ajili ya nakala rudufu za mahali pengine, kugawanya uchambuzi wa kusoma tu na uhamishaji hatua kwa hatua.

## Ulingani na Mikataba

Seva kwa chaguo-msingi haiwezesha mikataba yote; inaweza kupunguzwa kulingana na hitaji kwa kutumia viwango vya vipengele vya Cargo; kila mkataba husikiliza bandari yake ya kipekee, na kutenganisha Keyspace yake kwa kutumia kiambishi kinachoweza kusanidiwa, hivyo kikundi kimoja cha TiKV kinaweza kuhudumia mifano mingi ya AnyDB isiyoingiliana.

| Mkataba | Bandari ya chaguo-msingi | Kiwango cha kipengele | Eneo laulingani na nakala |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Mkataba wa PostgreSQL 19 na nakala ya kimantiki ya pande mbili ya `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Mkataba wa MariaDB 11.8 na nakala ya pande mbili ya Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Inarejea semantiki za [IvorySQL](https://github.com/IvorySQL/IvorySQL), mkataba wa TNS na mtiririko wa mabadiliko ya kimantiki |
| Valkey(Redis) | `6379` | `valkey` | Mkataba wa Valkey 9.2 (RESP2 kwa chaguo-msingi, unaoruhusu kupandisha hadi RESP3 kwa `HELLO 3`), Lua 5.1/Function (RESP2 kwa chaguo-msingi, unaoruhusu kuwezesha RESP3 kwa `setresp(3)`) na nakala ya `PSYNC2`/AOF |

Majaribio ya urejeshaji ya mwisho hadi mwisho ya mwingiliano wa mchakato mkuu, programu za chanzo huru na zana za upandaji yako katika [compat](https://atomgit.com/anydb/compat).

## Hifadhidata Chini na Nakala ya Mahali Pengine

Kwa kutumia mikondo ya asili ya nakala ya kila mkataba, AnyDB inaweza kusawazisha data kama hifadhidata chini bila kubadilisha hifadhidata kuu ya biashara iliyopo wala msimbo wa programu:

- Nakala ya uokoaji wa majanga mahali pengine: Inaagiza mabadiliko kutoka hifadhidata kuu ya juu kutoka maeneo tofauti ya chumba na kuandika kwa kudumu kwenye kikundi kimoja cha TiKV.
- Kugawanya kusoma tu na taarifa: Huchukua maombi ya kusoma tu ya biashara, uagizaji wa takwimu na kupakua nakala rudufu, na kupunguza mzigo kwenye hifadhidata kuu ya chanzo.
- Kuzuia mzunguko pande mbili na kubadilisha hatua kwa hatua: Inaepuka nakala ya mzunguko kwa kutumia alama ya chanzo cha shughuli, na inaruhusu kulinganisha uandikaji pande mbili pamoja na mazoezi ya ubadilishaji wakati wa uhamishaji.

## Watumiaji Wengi na Usimamizi

- Kutenganisha watumiaji na hifadhidata: Inaruhusu utambulisho wa watumiaji na hifadhidata wa kiwango cha `u64`; mtumiaji asiyeumtumiwa hutumia takribani KB 1 tu ya metadeta, bila kutengea thread huru au Region tupu.
- Mpangaji wa muunganisho na kupunguza hali: Kwa kutumia [hio](https://crates.io/crates/hio), hufanya uunganishaji wa kila kiini na mzunguko wa matukio ya mtandao usio na kufuli; hali ya muunganisho usiyoumtumika inaweza kushushwa na kushikilishwa ili kudhibiti kiwango cha chini cha kumbukumbu.
- Usimamizi wa muda wa kusubiri wa viwango vinne: Kwa kila kiwango cha mtumiaji, hifadhidata, mtumiaji na kikao, huchukua thamani ndogo zaidi isiyo sifuri kama kikomo cha juu cha muda wa kusubiri, na kudhibiti kwa usawa maombi ya polepole na shughuli ndefu.
- Kugawanya bili za matumizi: Hukokotoa kwa wakati halisi matumizi ya kusoma, kuandika, kukokotoa na hifadhi kwa kila mtumiaji, kila hifadhidata na kila mtumiaji, ili kurahisisha ujenzi wa mfumo wa utoaji bili wa watumiaji wengi.

## Vyombo Vikubwa na Ugawaji wa Maneno ya Kichina

- Hifadhi ya vyombo vya kiwango cha mamia ya milioni: Hash, Set, ZSet, List, Stream na Bitmap chini ya Valkey(Redis) hugawanywa na kuhifadhiwa katika TiKV kwa kutumia ufunguo wa chini wenye toleo; kufuta vyombo vikubwa hufanyika kwa kubadilisha toleo pamoja na kusafisha kwa asinkroni ya nyuma; foleni za kukataa huziwekwa kazi tena kwa kutumia mtiririko wa mabadiliko na taarifa kati ya viini.
- Ugawaji wa maneno ya Kichina na utafutaji wa maudhui yote: Utafutaji wa maudhui yote wa SQL na utafutaji wa Valkey hutumia pamoja [mcut](https://crates.io/crates/mcut) kwa ugawaji wa maneno ya Kichina na [lexf](https://crates.io/crates/lexf) kwa kuunganisha maumbo ya maneno ili kujenga fahirisi ya kinyume.

## Muundo wa Moduli

| Direktori | Jukumu |
| --- | --- |
| `core/` | Aina zisizotegemea mkataba, uwekaji wa aritmetiki, uandishaji wa mfululizo wa tupeli na ukokotoaji wa usemi zilizowekwa kwenye vekta |
| `codec/` | Zana za uwekaji wa binary na uzalishaji wa msimbo |
| `kv/` | Tabaka la usafirishaji la TiKV gRPC, udhibiti wa mtiririko, vidhibiti vya Keyspace na uratibu wa shughuli |
| `engine/` | Metadeta ya direktori, AutoID, fahirisi, hifadhi ya shughuli, DDL mtandaoni, vipande na utafutaji wa maudhui yote |
| `pg/` | Mkataba wa mstari wa PostgreSQL, ufikiaji wa mtandao, SPI, nakala ya kimantiki na seva |
| `sql/` | Uchanganuzi wa SQL, kiboreshaji, uzalishaji wa mpango wa utekelezaji, maono ya mfumo, lugha za mada na vitendaji |
| `plugin/` | Vichujio vya upanuzi vilivyoundwa ndani na urekebishaji wa kulingana na PG C ABI |
| `app/` | Mzunguko wa utendaji uliojengwa ndani, programu ya hadithi ya huduma na zana za mstari wa amri |
| `tests/` | Tathmini za mwingiliano wa msingi na vigezo vya uthibitishaji kutoka mwisho hadi mwisho |

## Zindua kontena haraka

Kopa [hifadhi ya uwekaji wa kontena ya AnyDB](https://github.com/anydb-run/docker) iliyojitenga ili uweze kupata moja kwa moja kundi la majaribio au mazingira ya maendeleo ya ndani yenye kidhibiti cha ndani:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Kundi dogo zaidi la majaribio (data hudumu kwa kuunganishwa kwenye ./data/pd na ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Au zindua mazingira ya maendeleo ya ndani ya kubonyeza mara moja yenye kidhibiti cha pgAdmin kisichohitaji nenosiri
cd dev && ./up.js
```

Kwa mtandao wa ndani wa China, unaweza kubadilisha kuwa anwani ya AtomGit `https://atomgit.com/anydb/docker.git`; kwa maelezo zaidi ya mipangilio na vigezo, tazama [docker](https://atomgit.com/anydb/docker).

## Ujenzi na Uendeshaji

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Faili za usanidi hutumia muundo wa [NestedText](https://nestedtext.org/) (huchanganuliwa na [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Jina la Keyspace la API v2.
- `auto_create_keyspace`: Ikiwa Keyspace inapaswa kuundwa kiotomatiki kupitia PD inapokosekana.
- `worker_core_cnt`: Idadi ya viini vya kazi; pia kiini kimoja cha maendeleo hutengwa kiotomatiki kwa ajili ya CDC na GC.
- `plain_listen`: Anwani ya kushikilia ya huduma isiyo na usimbaji.
- `admin_listen`: Anwani ya kushikilia ya upandaji na vipimo vya ufuatiliaji.
- `default_tenant_timeout`: Kiolezo cha chaguo-msingi cha muda wa kusubiri kwa watumiaji wapya (milisekondi; `0` ina maana hakuna kikomo).
- `tls_mode`: Hali ya usalama wa usafirishaji; inaruhusu `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: Orodha ya anwani za nodi za PD zilizotenganishwa kwa koma.

Matokeo ya majaribio ya shinikizo la utendaji na ulinganishaji yanapatikana katika [bench](https://atomgit.com/anydb/bench).
