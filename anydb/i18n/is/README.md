<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/is/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/is/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/is/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/is/mobile.24.svg" width="100%" alt="Smelltu til að prófa AnyDB, dreifðan gagnagrunn með mörgum samskiptamótum" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB er dreifður gagnagrunnur sem styður mörg próttöl og er framrekin í heild sinni í Rust. Hann byggir á [TiKV](https://github.com/tikv/tikv) lykil

Hann sameinar mörg próttöl á sameiginlegum grunn af dreifðri gagnageymslu, fleirtygla og notkunarmælingum án þess að þurfa að viðhalda sjálfstæða klústra fyrir hvern engin. Studd er slétta lárétt þensla upp í túsundtals milljóna stærðargráðu, og kerfið þolir milljónir lausra tenginga.

Auk þess að keyra sem sjálfstæður aðalgagnagrunnur, má hlengja AnyDB beint sem afrit núverandi PostgreSQL (PG) eða Valkey (Redis) aðalgagnagrungi fyrir fjarlægri varnarbergingu, skráðlaus greiningarútpöntun og þreppvísi í flutningi. Sömu getur fyrir MariaDB og Oracle eru enn á vinnulistanum.

## Prótóllastuðningur

PostgreSQL og Valkey eru virk sjálfgefin á þjónustunni og má þrepa eftir þörf með Cargo eiginleikamerkum. MariaDB og Oracle eru ekki hluti af sjálfgefinu eiginleikasetti og þurfa að vera virkað þýðilega. Hvert próttól hlýður á eigin portu og aðskilur síð lykilrými með stillanlegum fyrirförlum, þannig að einn TiKV klústrur getur tekið á mörgum AnyDB einingum án þess að þær skekkjast hvor á hinni.

| Próttól | Sjálfgefin port | Eiginleikamerki | Sjálfgefin staða | Samhæfni og dauðfærslusvið |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Virkt | PostgreSQL 19 próttól og tvöþætt eðlisleg dauðfærsla byggð á `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Virkt | Valkey 9.2 próttól (sjálfgefið RESP2, uppgræðsla að RESP3 með `HELLO 3`), Lua 5.1/fall (sjálfgefið RESP2, RESP3 virkað með `setresp(3)`) og `PSYNC2`/AOF dauðfærsla |
| MariaDB(MySQL) | `3306` | `mariadb` | Óvirk, vinnulisti | MariaDB 13.2 próttól og tvöþætt Binlog dauðfærsla |
| Oracle(IvorySQL) | `1521` | `oracle` | Óvirk, vinnulisti | Merkingafræði [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS próttól og eðlisleg breytingarstraumur |

Heildarendar reglutest sem þekja samhæfni við kjarnaviðgerðarflæði opins forritunar og stjórnverkfæra, sjá [compat](https://atomgit.com/anydb/compat).

## Afrit og fjarlæg varnarberging

Með því að taka í móti eiginlegum dauðfærsl straumum úr hverju próttól, getur AnyDB samstillt gögn sem afrit án þess að breyta núverandi aðalgagnagrungi eða forritakóða:

- Fjarlæg varnarberging: Skráning á breytingum á yfirspjórs aðalgagnagrungi yfir fleiri gagnamiðstöðvar og miðstöðvar varanleg geymsla í sama TiKV klústri.
- Skráðlaus og frágreiningarþjóna: Þjóna skráðlausum viðskiptauppræsingum, tölfræðileiðslum og varnarbergingarþrifum til að minka álag á upphaf aðalgagnagrungi.
- Tvöþætt hringforðun og þreppskipting: Notast við skjalavottorð á atvinnuskrám til að koma í veg fyrir dauðfærsluhringi, styður tvöfaldan skráningarsamsvörun og flutningsæfingar á meðan flutningi stendur.

## Margleigjendur og stjórnun

- Aðskilnað stofnans og gagnagrungi: Styður `u64` stofnanmerki og `u64` gagnagrunnsmerki. Laus stofnan eyðir einungis um það 1 KB frumgagna og fær ekki úthlutað sérþráð eða tóma Region.
- Tengingarstjórn og ástandsuppsöfnun: Með [hio](https://crates.io/crates/hio) er framkvæmt kjarnabinding og lausklausla nettarkerfa atburðarslóð. Ástand lausra tenginga má uppsafna og legga niður til að halda minnisgrunninum innan viðeigandi marka.
- Fjórstig tímafrekja: Lágmarkið núlltalað gildi frá stofna-, gagnagrunns-, notenda- og samningstegi er tekið sem hámarkstími fyrir tímafrekju, og sameiginleg takmarkun er sett á hægri útkönnun og lengri atvinnuskrá.
- Notkunarmæling og kostaskipting: Rauntíma greining á les-, skráning-, reiknings- og geymslunotkun samkvæmt stofni, gagnagrungi og notanda, sem auðveldar uppbyggingu fjölstofna greiðslukerfis.

## Yfirþróað innihaldsrými og kínversk orðskurðun

- Innihaldsrými í túsundtals milljóna stærðargráðu: Hash, Set, ZSet, List, Stream og Bitmap innihaldsrými í Valkey (Redis) eru sundurskilin í útgáfunúmeraðar undirlykla og geymd í TiKV. Stórir innihaldsrými eru eyttir með útgáfuskiptingu í sameiningu við eðlislega bakgrunnsrif, og vaki á haldköðlum er stýrt af breytingarstraumum og milli-kjarna tilkynningum.
- Kínversk orðskurðun og heildarleitar: SQL heildarleitar og Valkey Search nota báðir [mcut](https://crates.io/crates/mcut) til kínverskrar orðskurðar og [lexf](https://crates.io/crates/lexf) til grunnsorðanlagningar til að mynda aðkallunarvistun.

## Vinnulistur: MariaDB og Oracle

Notendaþjóna skilgreining þessa þreps umfengur PostgreSQL, Valkey og sameiginlegan grunnhluta. Próttöl, málfræði, kerfisvísir, dauðfærsla og samhæfniskerfi fyrir MariaDB og Oracle eru enn í kóðabásnum og reglutest gátum, en eru ekki innifalin í sjálfgefini útgáfu:

- Sjálfgefin Cargo eiginleikar fyrir `app/srv` og `app/embed` innihalda einungis `pg`, `valkey`, `builtin_all` og `pg_abi`; bygging á MariaDB eða Oracle krefst þess að `mariadb` eða `oracle` eiginleikur sé virkaður þýðilega.
- Innangirða og staðbundið þróunar stillingar skýra `mariadb.enabled` og `oracle.enabled` sem `false` sjálfgefið; sérhæfð samsetningar stillingar geta endur virkt þær.
- Tengdar verkefnaspillur eru í `issue/next/` efni, flokkaðar samkvæmt samhæfniskerfi, stjórn, dauðfærslu, vistkerfisforritum og afköstum. Núverandi helgarleið hefur ekki úthlutað samhliðandi þróunarleiðum fyrir þær.
- `./test.sh` og `./sh/clippy.sh` nota enn `--all-features`, þannig að núverandi test fyrir báða engin eru enn reglutest gát frekar en núverandi inntökmarkmið.

Til endur virkja þær, þarf fyrst að klára P0/P1 óklöruð verkefni fyrir PostgreSQL, Valkey og sameiginlega grunnhluta, veita að minnsta kosti eina endur framboðanlegt raunverulegt forrit inntakslað, og staðfesta að þær munu ekki aftur taka á sameiginlegum framkvæmdar eða próttóll leiðum.

## Einingaruppbygging

| Skrá | Ábyrgð |
| --- | --- |
| `core/` | Próttól óháðar tegundir, ramma kóðun og afkóðun, talningarkóðun, töflu röðun, heildarleitar undirstöður og vöktuð formúlutútfærsla |
| `net/` | Sameiginlegir nettarkerfa upphæfðir og hlustendur saman setning yfir mörg próttöl |
| `kv/` | TiKV gRPC flutningslag, samhöndlari, straumsjórn, Keyspace hendi og atvinnuskrá samstilling |
| `engine/` | Katalog frumgögn, AutoID, vistar, atvinnuskrá geymsla, línuleg DDL, þreppun, heildarleitar, stofnakatalog, notkunarmæling og breytingaruppgreiðsla |
| `sql/` | SQL-dialektir, milliframsetning, áætlunareikningar, keyrslueining, sýndarvél og hvatar |
| `db/pg/` | PostgreSQL-samskiptareglur, greining, binding, netaðgangur, vélvæði, kerfissýnir og rökfræðileg afritun |
| `db/valkey/` | Valkey-samskiptareglur, geymsla, þjónn, afritun, röð, Lua, JSON og leit |
| `db/mariadb/`, `db/oracle/` | MariaDB- og Oracle-samningar og -útfærslur í stórskipun |
| `plugin/` | Inbyggt viðbótamóðul og PG C ABI samhæfður aðlægni |
| `app/` | Inbyggt keyruneist, þjónustudeamon, stjórnunarviðmót og skipanalínutól |
| `dev/` | Prófskaut og keyruneist til þróunarstoðar |
| `tests/` | Miðju samhæfisgagnmat og endaeinda staðfestingarprófun |

## Hraðupphaf með einingum

Klóna sjálfstæða [AnyDB einingaútgáfugeisla](https://github.com/anydb-run/docker) til að setja upp sýnisstígla eða staðbundna þróunarumhverfi með inbyggu stjórnborði með einum smelli:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Lágmarkstígla miðju (varanleg gagnaflækja í ./data/pd og ./data/tikv)
./up.js

# Eða setja upp staðbundna þróunarumhverfi með einum smelli, með atkóðulausu pgAdmin 4 og phpMyAdmin stjórnborði
./dev.js
```

Fyrir netkerfi á fastkínlandi má nota AtomGit slóðina `https://atomgit.com/anydb/docker.git` í staðinn; frekari upplýsingar um stillingatriði og stakar, skoðaðu [docker](https://atomgit.com/anydb/docker).

## Smíði og keyrsla

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Keyra prófunir

Keyra `./test.sh` í rótarskráreyðunni til að virkja alla eiginleika, keyra eðlilegar prófunir og samankaupa ógörunaratriði. Í þróun má nota `-p` til að velja pakka og `--test` til að velja prufuhópa og þannig forðast að koma óvörum prófunum. Má bæta prufanafnasnit í lok.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey atkvæmni-, skipun-, net-, streymis- og geymslutilfelli eru í `access`, `command`, `network`, `pipeline` og `storage` skráreyðum. Ný tilfelli skuldi færa í samsvarandi skráreyðir og skráð modúl í `main.rs`. Prófunir sem krefjast sjálfstæðs heildarbirta skulu koma sérstaklega.

Stjórnunarviðmótið hefur sjálfstæðan vinnusvæði; keyra `./app/admin/test.sh` til að kanna staðbundnar atkvæmnir og notkunarskráningu. Bæta við `--all` til að staðfesta raunverulega opnun, reiknihópa og mæliflæði samtímis; þarf fyrst að byggja `anydbd`.

### Stilling

Stillingskráin notar [NestedText](https://nestedtext.org/) snið og er túlkuð með [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: API v2 lykilrúmsforgreining sem enginar vélar deila.
- `node_id`: Heildar einkvæmt reiknibitarauðkenning.
- `auto_create_keyspace`: Hvort PD eigi að búa sjálfkrafa lykilrúm ef það vantar.
- `worker_core_cnt`: Fjöldi vinnukerna. Kerfið birtil sjálfkrafa viðbótar grunnkerfiskjarna fyrir CDC og GC.
- `admin_listen`: Hlustunarslóð fyrir stjórnunarviðmót og vaktartölur.
- `default_org_timeout`: Sjálfgefin tímaprokastilling fyrir nýstofnaðar stofnanir, í millisekúndum (`0` þýðir takmarkalaust).
- `tls_mode`: Gagnaflutningsöryggisháttur; styður `disabled`, `allow` og `require`, og síðarneiddir tvö þurfa bæði `tls_cert` og `tls_key` stillt samtímis.
- `pg`, `mariadb`, `oracle`, `valkey`: Sjálfstæðir stillingargreinar fyrir hverja véla; `enabled` stýrir hlustunarskipti, `plain_listen` setur skýrtexta hlustunarslóð.
- `valkey.inline_value_max_byte`: Hámarksværi fyrir innfellda geymslu; ofan á er flutt í stykka ferli.
- `tikv.pd_endpoint_li`: Koma-á milli skildur listi yfir PD bitaslóðir.

## Forsamþjöppuð útgáfa og þverkerfisbygging

Í hvert sinn sem merkið `pg-v*` er pushað, byggir vinnustreyminn samtímis í Linux-lógu útgáfupökk fyrir sex markkerfi (Linux, macOS og Windows (MSVC)) (`anydb.pg-<os>-<arch>.tar.zst` og `SHA256SUMS.txt`) og birtir þá á GitHub Releases.

Ferli fyrir staðbundna prófunarbyggingu, staðfestingu og útgáfu með einum smelli:

```bash
# Staðbundin þverþýðing með Docker og staðfesting allra markkerfa (sjálfgefið: ímyndavistir frá ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Forskoðun eða framkvæmd útgáfu með einum smelli (uppfærir VERSION, sendir inn, merkir og pushar á GitHub með SSH)
./dist.js --dry-run
./dist.js
```

Fyrir upplýsingar um lagskiptar umhverfisbreytur (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), reglulega uppfærslu ímynda og vinnustreymaskriftir, sjá [Þverkerfisútgáfa og stöðug samþætting](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Um frammistöðuskynprófunir og samanburðarniðurstöður, skoðaðu [bench](https://atomgit.com/anydb/bench).
