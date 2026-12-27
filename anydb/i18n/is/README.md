<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/is/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/is/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/is/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/is/mobile.24.svg" width="100%" alt="Smelltu til að reyna AnyDB, dreifðan gagnagrunn með fjölviðskiptamálum" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB er fjölviðskiptamála gagnagrunnur, fullkomlega skrifaður á Rust, byggður á samstilltum lykilgilda geymsluskynmóti, eintraða deildum sperrafrjálsu starfskerfi og staðbundnum þéttum geymslumoðuli.

Það felur mörg viðskiptamál í samstilltum geymslumoðul, fjölíbúaleika og notkunarmælingum, án þess að þurfa að viðhalda sjálfstæðum dæmium fyrir mismunandi mótul. Það styður slétta stækkan og lágmarkshöfnun og hengingu fjörmilljóna biðandi tenginga.

Auk þess að keyra sem sjálfstæður aðalgagnagrunnur, má hlengja AnyDB beint sem afrit núverandi PostgreSQL (PG) eða Valkey (Redis) aðalgagnagrungi fyrir fjarlægri varnarbergingu, skráðlaus greiningarútpöntun og þreppvísi í flutningi. Sömu getur fyrir MariaDB og Oracle eru enn á vinnulistanum.

## Prótóllastuðningur

PostgreSQL og Valkey eru sjálfkrafa virkjuð á neteiginum og hægt er að skera úr þeim eftir þörf með eiginleikamerkjum í Cargo. MariaDB og Oracle tilheyra ekki sjálfkræðri eiginleikagrunni og þurfa að vera virkjuð hæglega. Hvert viðskiptamál hlýðir á sjálfstæðum gati og aðskilur sitt eigin gognasvæði með lykilrúmsundanföri, svo sama dæmið getur veitt mörg vinnusvæði án tafa.

- PostgreSQL (`pg`, sjálfkrafa virkjað, sjálfkræð gata `5432`): PostgreSQL 19 viðskiptamál og tvíhættu rökfræðileg uppfærsla byggð á `pgoutput`.
- Valkey (`valkey`, sjálfkrafa virkjað, sjálfkræð gata `6379`): Valkey 9.2 viðskiptamál (sjálfkræð RESP2, uppgrædd í RESP3 með `HELLO 3`), Lua 5.1/fall (sjálfkræð RESP2, RESP3 virkjað með `setresp(3)`) og `PSYNC2`/AOF uppfærsla.
- MariaDB (`mariadb`, sjálfkrafa óvirk, á ferlislista, sjálfkræð gata `3306`): MariaDB 13.2 viðskiptamál og tvíhættu Binlog uppfærsla.
- Oracle (`oracle`, sjálfkrafa óvirk, á ferlislista, sjálfkræð gata `1521`): merkingar, TNS viðskiptamál og rökfræðilegur breytingarstraumur byggð á [IvorySQL](https://github.com/IvorySQL/IvorySQL).

Heildarendar reglutest sem þekja samhæfni við kjarnaviðgerðarflæði opins forritunar og stjórnverkfæra, sjá [compat](https://atomgit.com/anydb/compat).

## Afrit og fjarlæg varnarberging

Með því að taka í móti eiginlegum dauðfærsl straumum úr hverju próttól, getur AnyDB samstillt gögn sem afrit án þess að breyta núverandi aðalgagnagrungi eða forritakóða:

- Tjónuvörn um langan veg: Fylgstu með breytingum frá efstra frumgagnagrunni milli gagnamiðstöðva og geyma þær varanlega í samstilltum lykilgilda geymslu.
- Skráðlaus og frágreiningarþjóna: Þjóna skráðlausum viðskiptauppræsingum, tölfræðileiðslum og varnarbergingarþrifum til að minka álag á upphaf aðalgagnagrungi.
- Tvöþætt hringforðun og þreppskipting: Notast við skjalavottorð á atvinnuskrám til að koma í veg fyrir dauðfærsluhringi, styður tvöfaldan skráningarsamsvörun og flutningsæfingar á meðan flutningi stendur.

## Margleigjendur og stjórnun

- Aðskilningur milli stofnana og gagnagrunna: Styrkur `u64` stofnanmerki og `u64` gagnafrumumerki. Biðstofn eytlar aðeins um 1 KB undanfars og fær ekki sennilegar þráðar né tómsvæði úthlutað.
- Tengingarstjórn og ástandsuppsöfnun: Með [hio](https://crates.io/crates/hio) er framkvæmt kjarnabinding og lausklausla nettarkerfa atburðarslóð. Ástand lausra tenginga má uppsafna og legga niður til að halda minnisgrunninum innan viðeigandi marka.
- Fjórstig tímafrekja: Lágmarkið núlltalað gildi frá stofna-, gagnagrunns-, notenda- og samningstegi er tekið sem hámarkstími fyrir tímafrekju, og sameiginleg takmarkun er sett á hægri útkönnun og lengri atvinnuskrá.
- Notkunarmæling og kostaskipting: Rauntíma greining á les-, skráning-, reiknings- og geymslunotkun samkvæmt stofni, gagnagrungi og notanda, sem auðveldar uppbyggingu fjölstofna greiðslukerfis.

## Yfirþróað innihaldsrými og kínversk orðskurðun

- Grunnupplýsingar á stigi hundruð milljóna: Hash, Set, ZSet, List, Stream og Bitmap einingar í Valkey (Redis) eru sundurliðaðar í útgáfumerktar undirlykla og geymdar í lykilgilda geymslu. Stórar einingar eru eyttar með skiptingum á útgáfum ásamt ósamstæðri bakgrunnsrifningu, en vaki af hindruðum röðum er drifið af breytingarstraumi og boðum milli kjarna.
- Kínversk orðskurðun og heildarleitar: SQL heildarleitar og Valkey Search nota báðir [mcut](https://crates.io/crates/mcut) til kínverskrar orðskurðar og [lexf](https://crates.io/crates/lexf) til grunnsorðanlagningar til að mynda aðkallunarvistun.

## Vinnulistur: MariaDB og Oracle

Notendaþjóna skilgreining þessa þreps umfengur PostgreSQL, Valkey og sameiginlegan grunnhluta. Próttöl, málfræði, kerfisvísir, dauðfærsla og samhæfniskerfi fyrir MariaDB og Oracle eru enn í kóðabásnum og reglutest gátum, en eru ekki innifalin í sjálfgefini útgáfu:

- Sjálfgefin Cargo eiginleikar fyrir `app/srv` og `app/embed` innihalda einungis `pg`, `valkey`, `builtin_all` og `pg_abi`; bygging á MariaDB eða Oracle krefst þess að `mariadb` eða `oracle` eiginleikur sé virkaður þýðilega.
- Innangirða og staðbundið þróunar stillingar skýra `mariadb.enabled` og `oracle.enabled` sem `false` sjálfgefið; sérhæfð samsetningar stillingar geta endur virkt þær.
- Tengdar verkefnaspillur eru í `issue/next/` efni, flokkaðar samkvæmt samhæfniskerfi, stjórn, dauðfærslu, vistkerfisforritum og afköstum. Núverandi helgarleið hefur ekki úthlutað samhliðandi þróunarleiðum fyrir þær.
- `./test.sh` og `./sh/clippy.sh` nota enn `--all-features`, þannig að núverandi test fyrir báða engin eru enn reglutest gát frekar en núverandi inntökmarkmið.

Til endur virkja þær, þarf fyrst að klára P0/P1 óklöruð verkefni fyrir PostgreSQL, Valkey og sameiginlega grunnhluta, veita að minnsta kosti eina endur framboðanlegt raunverulegt forrit inntakslað, og staðfesta að þær munu ekki aftur taka á sameiginlegum framkvæmdar eða próttóll leiðum.

## Einingaruppbygging

- `core/`: Viðskiptamálafrjálsar grunnskrófar, reikningskóðun, röðunarreiðuskrifun, ríkisfrumgerð og veldurritskipta útreikningur.
- `net/`: Deildar netfrumleiti og hljóðnemauppbygging yfir mörg viðskiptamál.
- `kv/`: Samstillt geymsluskynmót (`spi`), þétt gervillan, staðbundinn LSM mótul, MVCC rekistíma, stökkskipting, RPC og ósamstæð þjöppun.
- `engine/`: Raðarundarfar, AutoID, vísanir, rekistíma geymsla, vinnusvæða DDL, deiling, ríkisleit, stofnarlisti, notkunarmælingur og breytingaupptaka.
- `sql/`: SQL áskorður, milligera, áætlanaloft, framkvæmdari, vélrænt kerfi og hvetjar.
- `db/pg/`: PostgreSQL viðskiptamál, greining, tenging, netaðgangur, mótul, kerfisfjölur og rökfræðileg uppfærsla.
- `db/valkey/`: Valkey viðskiptamál, geymsla, þjónustar, uppfærsla, raðar, Lua, JSON og leit.
- `db/mariadb/`, `db/oracle/`: MariaDB og Oracle viðskiptamál og -uppbygging á ferlislista.
- `plugin/`: Innfelldir aðbúnaðarsmoðul og PG C ABI samhæfðari.
- `app/`: Innfelldt starfskerfi, þjónustugröflar, stjórnunarskynmót og skipanalínartól.
- `dev/`: Prófatölur og þróunarstuðningsstarfskerfi.
- `tests/`: Grunnsamhæfismetun og endi-á-endi prófagögn.

## Hraðupphaf með einingum

Afritaðu sjálfstæða [AnyDB einniningargagnagrunn](https://github.com/anydb-run/docker) til að ræsa staðbundið eina nýtinga eða innfellda stjórnborð þróunarumhverfi með einum smell:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Lágmarkstækt einstaklingsþjónusta (gagnaverðmæti skráð í ./data/anydb)
./up.js

# Eða ræstu einnsmells-staðbundið þróunarumhverfi sem inniheldur pgAdmin 4, phpMyAdmin og DbGate stjórnborð án lykilorðs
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
```

- `keyspace_prefix`: Lykilrúmsundanfari sem allir mótul deila.
- `node_id`: Almennilega einstakt nýtinganúmer.
- `auto_create_keyspace`: Hversu lykilrúmið er búið til sjálfkrafa ef það vantar.
- `worker_core_cnt`: Fjöldi vinnukerna. Kerfið birtil sjálfkrafa viðbótar grunnkerfiskjarna fyrir CDC og GC.
- `admin_listen`: Hlustunarslóð fyrir stjórnunarviðmót og vaktartölur.
- `default_org_timeout`: Sjálfgefin tímaprokastilling fyrir nýstofnaðar stofnanir, í millisekúndum (`0` þýðir takmarkalaust).
- `tls_mode`: Gagnaflutningsöryggisháttur; styður `disabled`, `allow` og `require`, og síðarneiddir tvö þurfa bæði `tls_cert` og `tls_key` stillt samtímis.
- `pg`, `mariadb`, `oracle`, `valkey`: Sjálfstæðir stillingargreinar fyrir hverja véla; `enabled` stýrir hlustunarskipti, `plain_listen` setur skýrtexta hlustunarslóð.
- `valkey.inline_value_max_byte`: Hámarksværi fyrir innfellda geymslu; ofan á er flutt í stykka ferli.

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
