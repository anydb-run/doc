<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sw/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sw/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sw/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sw/mobile.24.svg" width="100%" alt="Bofya ujaribu AnyDB hifadhidata ya protokoli nyingi ya usambazaji" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB ni hifadhidata ya protokoli nyingi iliyoundwa kikamilifu kwa Rust, iliyojengwa kwenye vifaa vya kifaa cha uhifadhi wa key-value, mazingira ya utendaji ya kisura moja, inayogawanywa, isiyo na kufunga, na injini ya uhifadhi ya mahali iliyo tulu.

Inaunganisha protokoli nyingi kwenye msingi wa injini ya uhifadhi mojawe, watumiaji wengi na kupima matumizi, bila haja ya kulinda jiangu tofauti kwa injini tofauti. Inashirikiana ukuzaji sanifu na kupunguza hali na kusimamisha mamilioni ya muunganisho wa mandumo.

Si tu kama hifadhidata ya msingi huru, AnyDB pia inaweza kuwa kopya ya moja kwa moja ya hifadhidata za msingi zilizopo za PostgreSQL (PG) au Valkey (Redis), kwa ajili ya nakala za umbali, kutolea kazi za uchambuzi wa kusoma pekee, na uhamisho waongezeo. Uwezo sawa kwa MariaDB na Oracle bado unapatikana kwenye ramani ya mkoa.

## Ulingani na Mikataba

PostgreSQL na Valkey zimeanzishwa kwa sasa kwenye mstari wa huduma, na zinaweza kufutwa kulingana na haja kupitia alama za sifa za Cargo. MariaDB na Oracle si sehemu ya sifa za msingi, na lazima ziondolwe kwa wazi. Kila protokoli inasikilia port yake mwenyewe, na kutenganisha eneo lake la data kwa mfululizo wa awali wa nafasi ya vifungu, na kuwezesha jiangu moja kuhudumia maeneo mengine mengi bila kuathiri kila moja.

- PostgreSQL (`pg`, imeanzishwa kwa sasa, port ya msingi `5432`): Protokoli ya PostgreSQL 19 na nakasura ya mantiki katika mwelekeo mwingi ikiwa na msingi `pgoutput`.
- Valkey (`valkey`, imeanzishwa kwa sasa, port ya msingi `6379`): Protokoli ya Valkey 9.2 (kwa msingi RESP2, inaweza kuimarishwa hadi RESP3 kupitia `HELLO 3`), Lua 5.1/operesheni (kwa msingi RESP2, inaweza kuanzisha RESP3 kupitia `setresp(3)`), na nakasura ya `PSYNC2`/AOF.
- MariaDB (`mariadb`, imezimwa kwa sasa, mpango wa kazi, port ya msingi `3306`): Protokoli ya MariaDB 13.2 na nakasura ya Binlog katika mwelekeo mwingi.
- Oracle (`oracle`, imezimwa kwa sasa, mpango wa kazi, port ya msingi `1521`): Maana, protokoli ya TNS na mtiririko wa mabadiliko ya mantiki zilizowekwa juu ya [IvorySQL](https://github.com/IvorySQL/IvorySQL).

Jaribio la urejeaji kutoka mwanzo hadi mwisho linalogusa ushirikiano wa mizunguko mkuu ya kazi za programu za chanzo na zana za utendaji, tazama [compat](https://atomgit.com/anydb/compat) kwa maelezo.

## Kopya na Nakala za Kwingineko

Kupitia kunyamua mtiririko wa asili wa nakala wa kila protokoli, AnyDB inaweza usawa wa data kwa njia ya kopya, bila haja ya kubadilisha hifadhidata za msingi zilizopo au msimbo wa programu:

- Hifadhi ya dharura ya kituo cha mbali: Kusajili mabadiliko ya hifadhidata ya mstari mkuu wa juu kati ya vituo tofauti vya data, na kudumisha data kwenye uhifadhi wa key-value wa uwiano.
- Kugawanya mzigo wa kusoma pekee na ripoti: kukabiliana na tafiti za biashara za kusoma pekee, kutoa nje takwimu, na kuvuta nakala, ili kupunguza mzigo wa hifadhidata ya msingi.
- Kuzuia mzunguko wa pande mbili na ukataji wa awamu: kutumia vitambulisho vya chanzo cha matokeo kuzuia mzunguko wa nakala, na kutoa huduma ya kulinganisha uandikaji wa pande mbili na mazoezi ya ukataji wakati wa uhamisho.

## Watumiaji Wengi na Usimamizi

- Utenganisho wa shirika na hifadhidata: Inashirikiana `u64` kiambishi cha shirika na `u64` kiambishi cha hifadhidata. Shirika la mandumo hataumia takriban 1 KB tu ya meta-data, na haiwekwe uzi maalum wala sehemu tupu.
- Usadikizi wa miunganisho na ukoweka hali: kupitia [hio](https://crates.io/crates/hio) inapatikana kuunganisha kila kiungo na mzunguko wa matukio ya mtandao isiyo na kizizi. Hali ya miunganisho inayopumzika inaweza kuondolewa na kusimamishwa, ili kudhibiti misingi ya hifadhi katika mipaka ya kina.
- Utawala wa wakati wa kutikwa wa viwango viane: kuchukua thamani ndogo zaidi isiyokuwa sifuri kati ya viwango vya shirika, hifadhidata, mtumiaji na mwendelezo kama kipeo cha wakati wa kutikwa, kikubali kazi polepole na matokeo marefu kwa vigezo vya umoja.
- Kupima matumizi na kugawanya gharama: kuhesabu kwa wakati halisi matumizi ya kuandika, kusoma, kukokotoa na hifadhi kulingana na shirika, hifadhidata na mtumiaji, ili kurahisisha kujenga mfumo wa malipo wa mashirika mengi.

## Chombo cha Kiwango cha Juu sana na Kuchonga Maneno ya Kichina

- Hali ya mia milioni ya vipande: Vipande vya Hash, Set, ZSet, List, Stream na Bitmap katika Valkey (Redis) vinagawanywa viambishi vya toleo na kuwekwa kwenye uhifadhi wa key-value. Vipande vikubwa vinatolewa kwa kubadilisha toleo pamoja na usafishaji wa kina wa mtindo usio wa mtazamo, na kuamsha mfuruto wenye uvunjio husimuliwa na mtiririko wa mabadiliko na taarifa kati ya visura.
- Kuchonga maneno ya Kichina na utafutaji wa maandishi yote: Kutafuta maandishi yote ya SQL na Valkey Search zote hutumia [mcut](https://crates.io/crates/mcut) kuchonga maneno ya Kichina, na [lexf](https://crates.io/crates/lexf) kuufadhisha muundo wa maneno ili kujenga indeks iliyopangwa urahisishaji.

## Ramani ya Mkoa: MariaDB na Oracle

Uwazi wa kutolewa kwa watumiaji katika awamu hii unajumuisha PostgreSQL, Valkey, na vipengele vya msingi vinavyorutishwa. Protokoli, lafadhuli, mtazamo wa mifumo, nakala na vitocha vya ushirikiano vya MariaDB na Oracle bado vinatengwa kwenye hifadhidata ya msimbo na mlango wa jaribio la urejeaji, lakini havitajumuishwa kwenye toleo la chetu:

- Sifa za Cargo za chetu za `app/srv` na `app/embed` zinajumuisha tu `pg`, `valkey`, `builtin_all` na `pg_abi`; kujenga MariaDB au Oracle inahitaji kuwasha wazi sifa ya `mariadb` au `oracle`.
- Mwongozo wa chombo na utengenezaji wa ndani kwa chetu huweka `mariadb.enabled` na `oracle.enabled` kuwa `false`; mwongozo maalum wa muunganiko unaweza kuwasha upya.
- Kadi za kazi zinazohusiana zipo chini ya `issue/next/`, zikiugwa kulingana na viumbe kama vitochi vya ushirikiano, usimamizi, nakala, programu za mzunguko wa uhai na uwezo. Mstari mkuu wa sasa bado haujatoa njia za maendeleo zisizo pamoja kwa ajili yao.
- `./test.sh` na `./sh/clippy.sh` bado hutumia `--all-features`, hivyo vifuni vilivyopo vya injini mbili bado vinafanya kazi kama mlango wa jaribio la urejeaji, sio lengo la ukubaliano la sasa.

Ili kuwasha upya, ni lazima kumaliza kwanza kazi zilizobaki za P0/P1 za PostgreSQL, Valkey na vipengele vya msingi vinavyorutishwa, kutoa njia moja angalau inayorudi kwa ajili ya kukubali programu halisi, na kuthibitisha kwamba hazitachukua tena mwekelezi wa msingi au njia ya protokoli.

## Muundo wa Moduli

- `core/`: Aina za msingi zisizotegemea protokoli, mkusanyiko wa hesabu, usambazaji wa kipeo, muundo wa msingi wa maandishi kamili na kutathmini operesheni zilizogawanywa.
- `net/`: Kanuni za mtandao za pamoja kati ya protokoli na uundaji wa wasikilizaji.
- `kv/`: Kifaa cha uhifadhi cha uwiano (`spi`), muundo wa tulu, injini ya LSM ya mahali, biashara za MVCC, uongoji wa vito, RPC na mkusanyiko usio wa mtazamo.
- `engine/`: Meta-data ya sanamu, AutoID, sifa, uhifadhi wa biashara, DDL ya mtandaoni, sehemu, utafutaji wa maandishi kamili, sanamu ya shirika, kupima matumizi na kukandaa mabadiliko.
- `sql/`: Lafaza za SQL, muundo wa katikati, usawa wa mpango, mtendaji, kompyuta ya virtuali na mshawishi.
- `db/pg/`: Protokoli ya PostgreSQL, uchambuzi, kufunga, uingizwaji wa mtandao, injini, maono ya mfumo na nakasura ya mantiki.
- `db/valkey/`: Protokoli ya Valkey, uhifadhi, seva, nakasura, mfuruto, Lua, JSON na utafutaji.
- `db/mariadb/`, `db/oracle/`: Protokoli na utendaji wa MariaDB na Oracle katika mpango wa kazi.
- `plugin/`: Vipengele vya kuongeza vilivyowekwa ndani na muunganishaji wa PG C ABI.
- `app/`: Mazingira ya utendaji yaliyosukumiwa, mlinzi wa huduma, vifaa vya usimamizi na zana za amri ya mstari.
- `dev/`: Kitendesho cha majaribio na mazingira ya utendaji ya msaada wa maendeleo.
- `tests/`: Tathmini ya uolingano wa kiini na mifano ya majaribio ya uthibitisho kutoka mwanzoni hadi mwisho.

## Kuanza haraka kwa kutumia kontena

Kunakala hifadhi ya [usambazaji wa kontena ya AnyDB](https://github.com/anydb-run/docker) ya kujitegemea, inaweza kuanzisha mazingira ya maendeleo ya nodi moja ya mahali au ya konsoli ya ndani kwa mkato mmoja:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Huduma ndogo zaidi ya nodi moja (udumu wa data unaunganishwa kwenye ./data/anydb)
./up.js

# Au kuanzisha mazingira ya maendeleo ya mahali kwa mkato mmoja, ambayo inajumuisha konsoli za pgAdmin 4, phpMyAdmin na DbGate ambazo hazitaki neno la siri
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
```

- `keyspace_prefix`: Mfululizo wa awali wa nafasi ya vifungu ambao hutumiwa pamoja na injini zote.
- `node_id`: Namba ya nodi ya pekee katika mfumo mzima.
- `auto_create_keyspace`: Ikiwa nafasi ya vifungu haipo, inaundwa yenyewe au la.
- `worker_core_cnt`: idadi ya viini vya kazi. Mfumo utagawia kiotomatiki kiini kimoja cha ziada cha miundo ya msingi kwa ajili ya CDC na GC.
- `admin_listen`: anwani ya kusikiliza ya kiolesura cha usimamizi na vipimo vya ufuatiliaji.
- `default_org_timeout`: kiolezo cha awali cha muda wa kusubiri kwa shirika lililoanzishwa jipya, kwa vipimo vya milisecundo (`0` humaanisha hakuna kikomo).
- `tls_mode`: hali ya usalama wa usafirishaji; inasaidia `disabled`, `allow` na `require`, huku hali mbili za mwisho zikihitaji usanidi wa `tls_cert` na `tls_key` kwa pamoja.
- `pg`, `mariadb`, `oracle`, `valkey`: sehemu za usanidi zinazojitegemea za kila injini; `enabled` hudhibiti kuwasha au kuzima kusikiliza, na `plain_listen` husanidi anwani ya kusikiliza ya maandishi ya kawaida.
- `valkey.inline_value_max_byte`: kikomo cha juu cha kuhifadhi thamani ndani ya mstari; thamani zilizozidi hihifadhiwa kwenye njia ya vipande.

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
