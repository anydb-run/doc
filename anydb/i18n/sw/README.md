# AnyDB

AnyDB ni hifadhidata iliyosambazwa na yenye mikondo mingi, iliyoandikwa kwa Rust kabisa. Iliyoanzishwa juu ya hifadhidata ya ufunguo na thamani ya [TiKV](https://github.com/tikv/tikv) na upangaji usiotumia kufuli kwa kila kiini, kwa sasa inatoa PostgreSQL (PG) na Valkey (Redis) kama mikondo yake kuu, huku ikiongeza uimara wa misingi ya pamoja ya taasisi, katalogi, matukio, fahirisi na ukusanyaji wa takataka. MariaDB (MySQL) na Oracle (IvorySQL) bado zina utekelezaji na majaribio yake, lakini zimezimwa kiasili na kuhamishwa kwenye ratiba ya maendeleo.

Inaunganisha mikondo mingi juu ya msingi mmoja wa uhifadhi uliosambazwa, uendeshaji wa wateja wengi, na upimaji, hivyo kuondoa haja ya kutunza vikundi tofauti kwa injini mbalimbali. Pia inasaidia kupanua kwa laini kwa mwelekeo wa ukubwa hadi kiwango cha mamia ya milioni na inaweza kuendesha mamia ya milioni ya muunganisho usiokuwa na shughuli.

Mbali na kufanya kazi kama hifadhidata kuu iliyojitolea, AnyDB inaweza kuunganishwa moja kwa moja kama nakala ya hifadhidata kuu ya PostgreSQL (PG) au Valkey (Redis) iliyopo tayari kwa ajili ya nakala rudufu nje ya tovuti, kupunguza mzigo wa uchanganuzi wa kusoma tu, na uhamishaji hatua kwa hatua. Uwezo huo huo kwa MariaDB na Oracle bado uko kwenye ratiba ya maendeleo.

## Mikondo Inayotumika

PostgreSQL na Valkey zimeamilishwa kiasili kwenye seva na zinaweza kufutwa kwa uchaguzi kwa kutumia bendera za vipengele za Cargo. MariaDB na Oracle si sehemu ya seti ya kawaida ya vipengele na zinahitaji kufanywa kazi kwa wazi. Kila mkondo husikiliza kwenye lango tofauti na kutenganisha Keyspace yake kwa kutumia kiambishi kinachoweza kurekebishwa, hivyo kuruhusu kikundi kimoja cha TiKV kuendesha mifumo mingi ya AnyDB bila kuingiliana.

| Mkondo | Lango la Kawaida | Bendera ya Kipengele | Hali ya Kawaida | Uthaliamano na Upeo wa Ureplikishaji |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Imewashwa | Mkondo wa PostgreSQL 19 na ureplikishaji wa kimantiki wa pande zote kupitia `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Imewashwa | Mkondo wa Valkey 9.2 (RESP2 kiasili, na kupandisha hadi RESP3 kwa `HELLO 3`), Lua 5.1/Kazi (RESP2 kiasili, na RESP3 ikiwashwa kwa `setresp(3)`), na ureplikishaji wa `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Imezimwa, kwenye ratiba | Mkondo wa MariaDB 11.8 na ureplikishaji wa Binlog wa pande zote |
| Oracle(IvorySQL) | `1521` | `oracle` | Imezimwa, kwenye ratiba | Maana zinazotegemea [IvorySQL](https://github.com/IvorySQL/IvorySQL), mkondo wa TNS, na mitiririko ya kimantiki ya mabadiliko |

Majaribio ya urejeshaji kutoka mwanzo hadi mwisho yanayogusa uhalimifu wa mchakato mkuu na programu za chanzo huria pamoja na zana za usimamizi yanapatikana katika [compat](https://atomgit.com/anydb/compat).

## Nakala na Hifadhi Nje ya Tovuti

Kwa kuingiza mtiririko wa asili wa uigaji wa kila itifaki, AnyDB inaweza kulinganisha data kama nakala bila kubadilisha hifadhidata kuu zilizopo wala msimbo wa programu:

- Nakala ya uokoaji wa majanga nje ya tovuti: jiandikishe kwa mabadiliko kutoka kwenye hifadhidata kuu ya juu katika vituo tofauti vya data na kuyahifadhi kwa pamoja ndani ya kundi moja la TiKV.
- Kupunguza mzigo wa usomaji pekee na ripoti: shughulikia ombi za biashara za usomaji pekee, utoaji wa takwimu, na kuvuta nakala za uhifadhi ili kupunguza mzigo kwenye hifadhidata kuu ya chanzo.
- Kuzuia mizunguko ya upande wote na uhamishaji hatua kwa hatua: tumia vitambulisho vya asili ya shughuli ili kuzuia mizunguko ya uigaji, huku ukitumia kulinganisha uandikishaji wa pande mbili na mazoezi ya uhamishaji wakati wa uhamishaji.

## Wakorofi Wengi na Utawala

- Uatili wa mashirika na hifadhidata: inatoa uwezo wa kutumia vitambulisho vya `u64` vya mashirika na vitambulisho vya `u64` vya hifadhidata. Shirika lisilo na shughuli hutumia takribani KB 1 tu ya metadeta, na halipewi nyuzi maalumu wala Maeneo matupu.
- Upangaji wa viungio na kuondoa hali hai: inatekeleza uunganishaji wa kila kiini na mizunguko ya matukio ya mtandao isiyo na kufuli kwa kutumia [hio](https://crates.io/crates/hio). Hali ya viungio visivyo na shughuli inaweza kuondolewa hali hai na kuhifadhiwa ili kudumisha kiwango cha chini cha kumbukumbu ndani ya mipaka.
- Utawala wa muda wa kukata wenye viwango vinne: thamani ndogo zaidi isiyo sifuri kati ya viwango vya shirika, hifadhidata, mtumiaji na kikao ndiyo hutumiwa kuweka kikomo cha muda wa kukata, hivyo kutoa masharti ya muunganiko kwa ombi taratibu na shughuli zinazodumu kwa muda mrefu.
- Upimaji wa matumizi na ugawaji wa gharama: inatoa takwimu za wakati halisi kuhusu usomaji na uandikishaji, matumizi ya uhesabu na uhifadhi kwa kila shirika, hifadhidata na mtumiaji, na hivyo kurahisisha kujenga mfumo wa utoaji wa bili kwa mashirika mengi.

## Vyombo vya Kiwango Kikubwa na Ugawaji wa Maneno ya Kichina

- Uhifadhi wa mamia ya milioni ya vyombo: vyombo vya Hash, Set, ZSet, List, Stream na Bitmap katika Valkey (Redis) hugawanywa kuwa vifunguo vidogo wenye toleo na kuhifadhiwa katika TiKV. Vyombo vikubwa hufutwa kwa kubadilisha toleo pamoja na usafishaji wa nyuma usio wa papo kwa papo, huku kuamshwa kwa folo zinazozuia kukidhiwa na mitiririko ya mabadiliko na taarifa kati ya viini.
- Ugawaji wa maneno ya Kichina na utafutaji wa maandishi yote: utafutaji wa maandishi yote wa SQL na Valkey Search vinatumia [mcut](https://crates.io/crates/mcut) kwa ajili ya kugawanya maneno ya Kichina na [lexf](https://crates.io/crates/lexf) kwa ajili ya kusanisha maumbo ya maneno ili kujenga fahirisi zilizogeuzwa.

## Mkakati wa baadaye: MariaDB na Oracle

Kiwango cha uwasilishaji kinachoonekana kwa mtumiaji katika awamu hii ni PostgreSQL, Valkey, na msingi wa pamoja. Seti za protokoli, lahaja, maoni ya mfumo, uigaji, na utangamano za MariaDB na Oracle zinaendelea kuwa kwenye ghala na lango la urejeshaji, lakini haziko sehemu ya usambazaji wa kawaida:

- Sifa za kawaida za Cargo za `app/srv` na `app/embed` zinajumuisha tu `pg`, `valkey`, `builtin_all`, na `pg_abi`; kujenga MariaDB au Oracle kunahitaji sifa ya wazi ya `mariadb` au `oracle`.
- Maandishi ya uundaji ya kontena na ya maendeleo ya ndani huweka `mariadb.enabled` na `oracle.enabled` kwenye `false` kwa kawaida; maandishi maalumu ya ujumuishaji yanaweza kuyawasha tena.
- Kadi zao za kazi ziko chini ya `issue/next/`, zimekundiwa kulingana na seti ya utangamano, usimamizi, uigaji, programu za ikolojia, na utendaji. Mstari mkuu wa sasa haugawii njia zinazofanya kazi kwa wakati mmoja kwa ajili yao.
- `./test.sh` na `./sh/clippy.sh` bado hutumia `--all-features`, hivyo majaribio yaliyopo ya injini zote mbili bado ni lango la kuzuia urejeshaji badala ya lengo la sasa la ukubali.

Kuwawasha tena kunahitaji kumaliza mabaki ya P0/P1 ya PostgreSQL, Valkey, na msingi wa pamoja, kutoa angalau njia moja inayoweza kurejelezwa ya ukubali wa programu halisi, na kuthibitisha kwamba hayatachukua tena njia za utekelezaji au protokoli za pamoja.

## Muundo wa Moduli

| Direktori | Majukumu |
| --- | --- |
| `core/` | Aina zisizotegemea protokoli, kodingu la hesabu, mfululizo wa tupu, na tathmini ya usemi kwa vekta |
| `codec/` | Kodingu la binari na zana za uzalishaji wa msimbo |
| `kv/` | Tabaka la usafirishaji la TiKV gRPC, udhibiti wa mtiririko, vishikio vya Keyspace, na uratibu wa miamala |
| `engine/` | Metadeta ya katalogi, AutoID, fahirisi, uhifadhi wa kimiamala, DDL ya mtandaoni, ugawaji, na utafutaji wa maandishi yote |
| `pg/` | Protokoli ya waya ya PostgreSQL, kuingia kwa mtandao, SPI, uigaji wa kimantiki, na seva |
| `sql/` | Uchanganuzi wa SQL, uboreshaji, uzalishaji wa mpango wa utekelezaji, maoni ya mfumo, lugha za hatua, na viamuzi |
| `plugin/` | Programu za kuongezeka zilizojengwa ndani na vifaa vya utangamano vya PG C ABI |
| `app/` | Mfumo wa uendeshaji wa ndani, demuni ya huduma, na zana za mstari wa amri |
| `tests/` | Tathmini za utangamano wa msingi na visa vya majaribio ya uthibitishaji kutoka mwanzo hadi mwisho |

## Mwanzo wa Haraka kwa Kutumia Kontena

Chukua nakala ya [ghala la uwekaji wa kontena la AnyDB liloitengwa](https://github.com/anydb-run/docker) ili kuanzisha kundi la majaribio au mazingira ya maendeleo ya ndani yenye kidhibiti kilichojengwa ndani kwa mbofyo mmoja:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Kikundi cha msingi kidogo (uhifadhi wa data umewekwa katika ./data/pd na ./data/tikv)
./up.js

# Au zindua mazingira ya maendeleo ya ndani ya kubonyeza mara moja yenye pgAdmin 4 bila nenosiri na dhibiti ya phpMyAdmin
./dev.js
```

Kwa mitandao iliyomo China Bara, unaweza kutumia URL ya AtomGit `https://atomgit.com/anydb/docker.git` badala yake; tazama [docker](https://atomgit.com/anydb/docker) kwa taarifa zaidi kuhusu chaguo na vigezo vya usanifu.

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

Faili za usanifu hutumia muundo wa [NestedText](https://nestedtext.org/) na huchanganuliwa na [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Jina la Keyspace la API v2.
- `auto_create_keyspace`: ikiwa Keyspace itaundwa kiotomatiki kupitia PD ikiwa haipo.
- `worker_core_cnt`: idadi ya viini vya wafanyakazi. Kiini kimoja ziada cha miundo mengine hubaniwa kiotomatiki kwa ajili ya CDC na GC.
- `plain_listen`: anwani ya kusikiliza ya huduma za maandishi ya kawaida.
- `admin_listen`: anwani ya kusikiliza ya kiolesura cha usimamizi na vipimo vya ufuatiliaji.
- `default_org_timeout`: kiolesura cha muda wa subiri cha kawaida kwa mashirika yaliyoundwa upya, kwa milisekundo (`0` inamaanisha hakuna kikomo).
- `tls_mode`: hali ya usalama wa usafirishaji; inasaidia `disabled`, `allow`, na `require`.
- `tikv.pd_endpoint_li`: orodha ya anwani za nodi za PD zilizotenganishwa kwa koma.

Tazama [bench](https://atomgit.com/anydb/bench) kwa majaribio ya msongo ya utendaji na matokeo ya kulinganisha.
