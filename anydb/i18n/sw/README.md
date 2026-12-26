<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sw/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sw/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sw/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sw/mobile.24.svg" width="100%" alt="Bofya ujaribie AnyDB datastore ya usambazaji ya protokoli nyingi" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB ni hifadhidata ya protokoli nyingi ya usambazaji inayoundwa kikamilifu kwa Rust. Inaungwa mkono na vitufe vya [TiKV](https://github.com/tikv/tikv)

Inaunganisha protokoli nyingi juu ya msingi wa hifadhi ya usambazaji, wanahitaji wengi, na kipimo cha matumizi ambacho ni moja, bila haja ya kudhibiti mikundi tofauti kwa injini tofauti. Inaruhusu upanuzi wa pembeni usiosharubu, unaweza kupanuka hadi kiwango cha milioni mia, na inaweza kubeba miunganisho milioni tatanu ya bure.

Si tu kama hifadhidata ya msingi huru, AnyDB pia inaweza kuwa kopya ya moja kwa moja ya hifadhidata za msingi zilizopo za PostgreSQL (PG) au Valkey (Redis), kwa ajili ya nakala za umbali, kutolea kazi za uchambuzi wa kusoma pekee, na uhamisho waongezeo. Uwezo sawa kwa MariaDB na Oracle bado unapatikana kwenye ramani ya mkoa.

## Ulingani na Mikataba

PostgreSQL na Valkey kwa chetu zimezaliwa upande wa mtoa huduma, na zinaweza kupunguzwa kulingana na mahitaji kupitia alama za sifa za Cargo. MariaDB na Oracle si sehemu ya mkusanyiko wa sifa za chetu, hivyo lazima ziwekwe wazi. Kila protokoli husikiliza kiingizo cha peke yake, na kutenganya eneo lake la vitufe kwa ahabu inayoweza kubadilishwa, ikiwa kiungo kimoja cha TiKV kaweza kustahimili mifano mingi ya AnyDB bila kukubalana.

| Protokoli | Kiingizo cha chetu | Alama ya sifa | Hali ya chetu | Mfumo na uenezi wa nakala |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Imewashwa | Protokoli ya PostgreSQL 19 na nakala ya kimantiki ya pande mbili isiyoshtomikia `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Imewashwa | Protokoli ya Valkey 9.2 (chetu RESP2, inapandishwa hadi RESP3 kupitia `HELLO 3`), Lua 5.1/vifungu (chetu RESP2, RESP3 inawashwa kupitia `setresp(3)`) na nakala ya `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Imezimwa, ramani ya mkoa | Protokoli ya MariaDB 13.2 na nakala ya Binlog ya pande mbili |
| Oracle(IvorySQL) | `1521` | `oracle` | Imezimwa, ramani ya mkoa | Maana inayotokana na [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokoli ya TNS na mtiririko wa mabadiliko ya kimantiki |

Jaribio la urejeaji kutoka mwanzo hadi mwisho linalogusa ushirikiano wa mizunguko mkuu ya kazi za programu za chanzo na zana za utendaji, tazama [compat](https://atomgit.com/anydb/compat) kwa maelezo.

## Kopya na Nakala za Kwingineko

Kupitia kunyamua mtiririko wa asili wa nakala wa kila protokoli, AnyDB inaweza usawa wa data kwa njia ya kopya, bila haja ya kubadilisha hifadhidata za msingi zilizopo au msimbo wa programu:

- Nakala za kwingineko za hifadhi ya majanga: kujiandikisha katika mabadiliko ya hifadhidata ya msingi ya hapo juu ya vituo tafti, na kudumuisha kwa pamoja kwenye kiungo kimoja cha TiKV.
- Kugawanya mzigo wa kusoma pekee na ripoti: kukabiliana na tafiti za biashara za kusoma pekee, kutoa nje takwimu, na kuvuta nakala, ili kupunguza mzigo wa hifadhidata ya msingi.
- Kuzuia mzunguko wa pande mbili na ukataji wa awamu: kutumia vitambulisho vya chanzo cha matokeo kuzuia mzunguko wa nakala, na kutoa huduma ya kulinganisha uandikaji wa pande mbili na mazoezi ya ukataji wakati wa uhamisho.

## Watumiaji Wengi na Usimamizi

- Utengano wa mashirika na hifadhidata: inashikilia vitambulisho vya mashirika vya `u64` na vitambulisho vya hifadhidata vya `u64`. Shirika linalopumzika linapotea takriban 1 KB ya metadata tu, halitoani nyanda maalum au Eneo tupu.
- Usadikizi wa miunganisho na ukoweka hali: kupitia [hio](https://crates.io/crates/hio) inapatikana kuunganisha kila kiungo na mzunguko wa matukio ya mtandao isiyo na kizizi. Hali ya miunganisho inayopumzika inaweza kuondolewa na kusimamishwa, ili kudhibiti misingi ya hifadhi katika mipaka ya kina.
- Utawala wa wakati wa kutikwa wa viwango viane: kuchukua thamani ndogo zaidi isiyokuwa sifuri kati ya viwango vya shirika, hifadhidata, mtumiaji na mwendelezo kama kipeo cha wakati wa kutikwa, kikubali kazi polepole na matokeo marefu kwa vigezo vya umoja.
- Kupima matumizi na kugawanya gharama: kuhesabu kwa wakati halisi matumizi ya kuandika, kusoma, kukokotoa na hifadhi kulingana na shirika, hifadhidata na mtumiaji, ili kurahisisha kujenga mfumo wa malipo wa mashirika mengi.

## Chombo cha Kiwango cha Juu sana na Kuchonga Maneno ya Kichina

- Uhifadhi wa vichombo cha kiwango cha milioni mia: Chombo vya Hash, Set, ZSet, List, Stream na Bitmap katika Valkey (Redis) vinafunguliwa vifurifu na vitufe vya chini vya toleo na kufanyika kwenye TiKV. Vichombo vikubwa vinafutwa kwa kubadilisha toleo pamoja na usafi wa nyuma usio wa wakati, wakati kufungua machoni kwa vilio vya kukataana vinaendeshwa na mtiririko wa mabadiliko na arifa za kati ya viungo.
- Kuchonga maneno ya Kichina na utafutaji wa maandishi yote: Kutafuta maandishi yote ya SQL na Valkey Search zote hutumia [mcut](https://crates.io/crates/mcut) kuchonga maneno ya Kichina, na [lexf](https://crates.io/crates/lexf) kuufadhisha muundo wa maneno ili kujenga indeks iliyopangwa urahisishaji.

## Ramani ya Mkoa: MariaDB na Oracle

Uwazi wa kutolewa kwa watumiaji katika awamu hii unajumuisha PostgreSQL, Valkey, na vipengele vya msingi vinavyorutishwa. Protokoli, lafadhuli, mtazamo wa mifumo, nakala na vitocha vya ushirikiano vya MariaDB na Oracle bado vinatengwa kwenye hifadhidata ya msimbo na mlango wa jaribio la urejeaji, lakini havitajumuishwa kwenye toleo la chetu:

- Sifa za Cargo za chetu za `app/srv` na `app/embed` zinajumuisha tu `pg`, `valkey`, `builtin_all` na `pg_abi`; kujenga MariaDB au Oracle inahitaji kuwasha wazi sifa ya `mariadb` au `oracle`.
- Mwongozo wa chombo na utengenezaji wa ndani kwa chetu huweka `mariadb.enabled` na `oracle.enabled` kuwa `false`; mwongozo maalum wa muunganiko unaweza kuwasha upya.
- Kadi za kazi zinazohusiana zipo chini ya `issue/next/`, zikiugwa kulingana na viumbe kama vitochi vya ushirikiano, usimamizi, nakala, programu za mzunguko wa uhai na uwezo. Mstari mkuu wa sasa bado haujatoa njia za maendeleo zisizo pamoja kwa ajili yao.
- `./test.sh` na `./sh/clippy.sh` bado hutumia `--all-features`, hivyo vifuni vilivyopo vya injini mbili bado vinafanya kazi kama mlango wa jaribio la urejeaji, sio lengo la ukubaliano la sasa.

Ili kuwasha upya, ni lazima kumaliza kwanza kazi zilizobaki za P0/P1 za PostgreSQL, Valkey na vipengele vya msingi vinavyorutishwa, kutoa njia moja angalau inayorudi kwa ajili ya kukubali programu halisi, na kuthibitisha kwamba hazitachukua tena mwekelezi wa msingi au njia ya protokoli.

## Muundo wa Moduli

| Direktori | Jukumu |
| --- | --- |
| `core/` | Aina zisizotegemea protokoli, kunakili na kufafanua fremu, mkusanyo wa hesabu, mzunguko wa mitambo, msingi wa maandishi yote na kukadiria ishara za vekta |
| `net/` | Asili za mtandao zinazorutishwa kati ya protokoli na ujenzi wa wasikilizaji |
| `kv/` | Tabaka la usafirishaji gRPC la TiKV, msaidi wa kiungo, udhibiti wa mtiririko, mkono wa Keyspace na muundo wa matokeo |
| `engine/` | Metadata ya orodha, AutoID, indeksi, hifadhi ya matokeo, DDL ya mtanda, mgawanyiko, utafutaji wa maandishi yote, orodha ya mashirika, kupima matumizi na kukamata mabadiliko |
| `sql/` | dialekti za SQL, uwakilishi wa kati, uboreshaji wa mipango, mtendaji, mashine bandia na viamsha |
| `db/pg/` | itifaki ya PostgreSQL, uchanganuzi, uunganishaji, ufikiaji wa mtandao, injini, maoni ya mfumo na nakili ya kimantiki |
| `db/valkey/` | itifaki ya Valkey, uhifadhi, seva, nakili, foleni, Lua, JSON na utafutaji |
| `db/mariadb/`、`db/oracle/` | itifaki na utekelezaji wa MariaDB na Oracle katika ramani ya maendeleo |
| `plugin/` | vifungu vya ziada vilivyowekwa ndani na virekebisho vinavyolingana na PG C ABI |
| `app/` | mazingira ya uendeshaji yaliyofungwa ndani, dhahabu za huduma, vifaa vya usimamizi na zana za mstari wa amri |
| `dev/` | vichukuzi vya majaribio na mazingira ya uendeshaji ya kusaidia maendeleo |
| `tests/` | majaribio ya tathmini ya uendeshaji pamoja na uthibitishaji wa mwisho hadi mwisho |

## Kuanza haraka kwa kutumia kontena

Chukua nakala ya [hifadhi ya uwekaji wa kontena ya AnyDB](https://github.com/anydb-run/docker) iliyojitenga, kisha uanze kwa kubofya mara moja kundi la maonyesho au mazingira ya maendeleo ya ndani yenye dhibitiwa jema lililojengwa ndani:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Kundi dogo zaidi la kiini (data hudumu kwa kuunganishwa kwenye ./data/pd na ./data/tikv)
./up.js

# Au uanze mazingira ya maendeleo ya ndani ya kubofya mara moja, ambayo yanajumuisha dhibitiwa jema za pgAdmin 4 na phpMyAdmin zisizohitaji nenosiri
./dev.js
```

Kwa mtandao wa China Bara, unaweza kutumia anwani ya AtomGit `https://atomgit.com/anydb/docker.git` badala yake; kwa taarifa zaidi kuhusu chaguo na vigezo vya usanidi, tazama [docker](https://atomgit.com/anydb/docker).

## Ujenzi na Uendeshaji

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Kuendesha majaribio

Endesha `./test.sh` kwenye fahirisi kuu ya hifadhi ili kuwezesha vipengele vyote, kufanya majaribio ya kawaida na kukusanya orodha ya yaliyoshindwa. Wakati wa maendeleo, tumia `-p` kuchagua kifurushi na `--test` kuchagua kundi la majaribio ili kuepuka kutafsiri majaribio yasiyo na uhusiano. Mwishoni unaweza kuongeza sehemu ya jina la kesi ya jaribio.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Majaribio ya idhini, amri, mtandao, mfululizo na uhifadhi ya Valkey yako chini ya `access`, `command`, `network`, `pipeline` na `storage` mtawalia. Weka majaribio mapya kwenye fahirisi husika na usajili moduli kwenye `main.rs`. Majaribio yanayohitaji mgawaji huru wa jumla yanapaswa kutafsiriwa kando.

Vifaa vya usimamizi vina eneo lao la kazi linalojitegemea; endesha `./app/admin/test.sh` ili kukagua idhini za ndani na uwezo wa kusoma na kuandika matumizi. Kuongeza `--all` kunaweza pia kuthibitisha ufunguzi halisi wa hifadhi, vikundi vya ukokotoaji na mchakato wa upimaji; kwanza unahitaji kujenga `anydbd`.

### Usanidi

Faili za usanidi hutumia muundo wa [NestedText](https://nestedtext.org/), na hutafsiriwa na [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: kiambishi cha awali cha nafasi ya ufunguo cha API v2 kinachoshirikiwa na injini zote.
- `node_id`: namba ya kipekee ya kimataifa ya nodi ya ukokotoaji.
- `auto_create_keyspace`: ikiwa nafasi ya ufunguo haipo, iwekezwe kiotomatiki kupitia PD.
- `worker_core_cnt`: idadi ya viini vya kazi. Mfumo utagawia kiotomatiki kiini kimoja cha ziada cha miundo ya msingi kwa ajili ya CDC na GC.
- `admin_listen`: anwani ya kusikiliza ya kiolesura cha usimamizi na vipimo vya ufuatiliaji.
- `default_org_timeout`: kiolezo cha awali cha muda wa kusubiri kwa shirika lililoanzishwa jipya, kwa vipimo vya milisecundo (`0` humaanisha hakuna kikomo).
- `tls_mode`: hali ya usalama wa usafirishaji; inasaidia `disabled`, `allow` na `require`, huku hali mbili za mwisho zikihitaji usanidi wa `tls_cert` na `tls_key` kwa pamoja.
- `pg`, `mariadb`, `oracle`, `valkey`: sehemu za usanidi zinazojitegemea za kila injini; `enabled` hudhibiti kuwasha au kuzima kusikiliza, na `plain_listen` husanidi anwani ya kusikiliza ya maandishi ya kawaida.
- `valkey.inline_value_max_byte`: kikomo cha juu cha kuhifadhi thamani ndani ya mstari; thamani zilizozidi hihifadhiwa kwenye njia ya vipande.
- `tikv.pd_endpoint_li`: orodha ya anwani za nodi za PD zilizotenganishwa kwa koma.

## Utoaji wa Vipaketi Vilivyotengenezwa Awali na Ujenzi wa Mifumo Tofauti

Kila mara lebo ya `pg-v*` inaposhawishwa, mfumo wa kazi utajenga kwa pamoja vipaketi vya utangazisho vya lengo sita (Linux, macOS na Windows (MSVC)) kwenye kizuizi cha Linux, na kuzitoa kwenye GitHub Releases (`anydb.pg-<os>-<arch>.tar.zst` na `SHA256SUMS.txt`).

Jaribio la ujenzi, uthibitisho na mchakato wa utangazisho kwa kitufe kimoja:

```bash
# Ujenzi wa kuruka mifumo kwa Docker na uthibitisho wa lengo zote (kwa chaguo-msingi inatumia chanzo cha picha cha ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Muoni au utekelezaji wa utangazisho kwa kitufe kimoja (kusasaisha VERSION, kushawisha, kuleba na kushawisha kwa GitHub kupitia SSH)
./dist.js --dry-run
./dist.js
```

Vigezo vya mazingira vya tabaka (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), kusasaisha picha kwa muda uliopangwa na maelezo ya matisi ya mfumo wa kazi yanapatikana katika [Utoaji wa Mifumo Tofauti na Muunganiko Endelevu](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Kwa taarifa kuhusu majaribio ya msongo wa utendaji na matokeo ya ulinganisho, tazama [bench](https://atomgit.com/anydb/bench).
