<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ku/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ku/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ku/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ku/mobile.24.svg" width="100%" alt="کلیک بکە بۆ تاقیکردنەوەی AnyDB، پانتۆری داتای دابەشکراوی چەندەم پڕۆتۆکۆل" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB danezanîna daneyan a belavkirî ye ku bi temamî bi Rust hatî nivîsîn û protokolên pir-lîsteyî hêl dike. Li ser yekeyên [TiKV](https://github.com/tikv/tikv)

Ew protokolên pir-lîsteyî li ser bingeha yekgirtî ya hilanîna daneyan a belavkirî, pir-mistareyî û pîvana bikaranînê hêl dike, bêyî ku clusterên serbixwe ji bo her motorê hewce be. Ew dirêjkirina asayî ya aliyê asayî hêl dike, heya dîjî mîlyonan yekeyan digihêje, û mîlyonan girêdanên bêkar hilgirtinê hêl dike.

Ji bilî ku wekî danezanîna daneyan a sereke ya serbixwe kar bike, AnyDB dikare rasterast wekî nûsara danezanîna daneyan a sereke ya PostgreSQL (PG) an Valkey (Redis) were zêdekirin — ji bo nûsara derve, barê analîza tenê-xwendinê û veguherandina zêdekirî. Tiştên wekhev ji bo MariaDB û Oracle hîn jî li ser nexşeya rê ne.

## Piştgiriya protokolan

PostgreSQL û Valkey li aliyê serverê bi bingehîn destpêkirî ne û bi flagên taybetmendiyên Cargo bi awayê hewcekirî tên kurtkirin. MariaDB û Oracle di nav kombûna taybetmendiyên bingehîn de nînin û divê bi awayekî diyaker werin destpêkirin. Her protokol portek serbixwe dihewîne û bi pêşgirîya veastbarînavî key-spaceya xweyî veqetîne, da ku clusterê TiKV yek carhevî hejmarên AnyDB-ê hilgire bêyî şer.

| Protokol | Porta Bingehîn | Flagê Taybetmendiyê | Rewşa Bingehîn | Hevkariya û Mîqêsa Kopiyê |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Destpêkirî | Protokolê PostgreSQL 19 û kopîya mantîkî ya du-alî ya li ser `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Destpêkirî | Protokolê Valkey 9.2 (bingehîn RESP2, bi `HELLO 3` digihîje RESP3), Lua 5.1/fonksiyon (bingehîn RESP2, bi `setresp(3)` RESP3 destpêkê ve) û kopîya `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Girtî, nexşeya rê | Protokolê MariaDB 13.2 û kopîya Binlog ya du-alî |
| Oracle(IvorySQL) | `1521` | `oracle` | Girtî, nexşeya rê | Wateya, protokolê TNS û rêça guherînên mantîkî ya li ser [IvorySQL](https://github.com/IvorySQL/IvorySQL) |

Testên vegerandina dawî-kêrî yên hevkariya bi karanînên bingehîn ên bernameyên vekirî û amûlên birêvebirinê, bave û [compat](https://atomgit.com/anydb/compat).

## Nûsara û Nûsara Derve

Bi rêya birêvebirina rêça kopiyê bingehîn a her protokolê, AnyDB dikare daneyan wekî nûsarê hîn bike, bêyî guherandina danezanîna daneyan a sereke ya niha an koda bernameyan:

- Nûsara derve ya ewlehiyê: aboneya guherînên serekeya jor a di navbera navendên daneyan de û hevbirîna wan li clusterê TiKV yek.
- Dabeşkirina barê tenê-xwendinê û raporan: karê pirsên karyarî yên tenê-xwendinê, derxistina îstatîstîk û nûsara kişandinê, da ku barê serekeya çêkerê kêm bibe.
- Pêşvebirina çerxgirtina du-alî û veguherandina qat-bi-qat: bi karanîna nîşana çavkaniya bernameya guherandinê ji bo pêşvebirina çerxgirtina kopiyê, piştgiriya du-navnîşankirina berhevokî û ceribandina veguherandinê di dema veguherandinê de.

## Pir-xwedî û rêveberî

- Veqetîna teşkilatî û danezanîna daneyan: piştgiriya nîşana teşkilatê ya `u64` û nîşana danezanîna daneyan ya `u64`. Teşkilata bêkar nîvê ~1 KB metadata dixwe, û threadê bingehîn an valahiya Region nayê dabeşkirin.
- Rêveberiya girêdanê û wergirtina rewşê: bi [hio](https://crates.io/crates/hio) ve girêdayîna her-kerne û çervana bûyerên torê ya bê-qulîk. Rewşa girêdanên bêkar dikare were wergirtin û hilweşandin, da ku bingeha bîrânînê di nav sînorên guncaw de hatibike.
- Rêveberiya sînora demê ya çar-qatî: nîşana ne-zero ya herî biçûk ji astên teşkilat, danezanîna daneyan, bikarhner û seysiyonê wekî sînora jor a demê-kurtkirînê tê girtin, da ku sînorkirina yekcarî li ser pirsên hêdî û bernameyên dirêj were sepandin.
- Pîvana bikaranînê û parvekirina xerçeyê: li ser astên teşkilat, danezanîna daneyan û bikarhner, xwendin-navnîşankirin, hesabkirin û xerckirina hilanînê bi demê rast tên pîvandin, da ku sîstema birêvebirina xerçeyê ya pir-teşkilatî were avakirin.

## Konteynerên Mîlyonî û Parvekirina Pêşeka Çînî

- Hilanîna mîlyonan konteyneran: Hash, Set, ZSet, List, Stream û Bitmap di Valkey (Redis) de parçeyên bi vjersyonê dibin û di TiKV de tên hilanîn. Konteynerên mezin bi gihandina vjersyonê û paqijkirina paşpor a asînkron tên jêbirin, û vekirina rêça rûniştî bi rêça guherînê û agahdariya navbera-kerne tê birêvebirin.
- Parvekirina pêşeka Çînî û lêgerîna tevahî: lêgerîna tevahî ya SQL û Valkey Search her du jî [mcut](https://crates.io/crates/mcut) ji bo parvekirina pêşeka Çînî û [lexf](https://crates.io/crates/lexf) ji bo normalkirina şêweyên peyvê ji bo avakirina îndeksa paşpor bikar tînin.

## Nexşeya Rê: MariaDB û Oracle

Mezinahiya dabêrkirina niha ya bikarhneran PostgreSQL, Valkey û beşên bingehîn ên hevbeş dihewîne. Protokol, cihewlîş, nîqaşên pergalî, kopî û koma hevkariya MariaDB û Oracle hîn jî li ser koda bingehîn û perestgeha testên vegerandinê ne, lê li ser edîsyona bingehîn de nînin:

- Taybetmendiyên bingehîn ên Cargo yên `app/srv` û `app/embed` tenê `pg`, `valkey`, `builtin_all` û `pg_abi` dihewînin; çêkirina MariaDB an Oracle hewce dike ku taybetmendiyên `mariadb` an `oracle` bi awayekî diyaker werin destpêkirin.
- Mîhengên konteyner û pêşkeva xal bingehîn `mariadb.enabled` û `oracle.enabled` wekî `false` dihewînin; mîhengên hevkariya taybet dikarin wan bersive bikin.
- Kartên karê têkildar li kataloga `issue/next/` de ne, bi koma hevkariyê, birêvebirin, kopî, bernameyên ekosîstemê û lezgînhî hatine koma. Niha rêça serêk ji bo wan kanala pêşkeva paralel nê dabeşkirine.
- `./test.sh` û `./sh/clippy.sh` hîn jî `--all-features` bikar tînin, ji ber vê yekê testên niha yên ji bo her du motoran hîn jî wekî perestgeha vegerandinê ne, ne wekî armancê qebûlkirina niha.

Ger hûn bixwazin wan bersive bikin, pêşî divê karmeyên paşpor ên P0/P1 yên PostgreSQL, Valkey û beşên bingehîn ên hevbeş werin temamkirin, her wekî rêça qebûlkirina bernameyekê ya rast bi awayê dubarekirinê were peyda kirin, û bawermendî were kirin ku ew dîsa rêça serwerê hevbeş an protokola rêçê nê digirin.

## Struktura modûlê

| Peldank | Erk |
| --- | --- |
| `core/` | Taybetmendiyên bê-protokol, berhemkirina çarçoveyê, kodkirina hejmarî, seriyekirina tupel, bingehê lêgerîna tevahî û nirxandina îfadeya vektorî |
| `net/` | Prensîbên torê yên hevbeş ên navbera-protokol û rûniştîna gihên |
| `kv/` | Çerxa veguhestina gRPC ya TiKV, hêz-kar, rêveberiya herikînê, destê Key-space û hevpeyivîna bernameyê |
| `engine/` | Metadataya katalogê, AutoID, îndeks, hilanîna bernameyê, DDL online, parvekirin, lêgerîna tevahî, kataloga teşkilatî, pîvana bikaranînê û grêbana guherînê |
| `sql/` | Dialektên SQL, nûnendeya navîn, baştirkirina planan, cîbicîker, makîneya virtual û trigger |
| `db/pg/` | Protokola PostgreSQL, şîrovekirin, girêdan, têketina torê, motor, dîtinên pergalê û kopîkirina lojîkî |
| `db/valkey/` | Protokola Valkey, depokirin, server, kopîkirin, saf, Lua, JSON û lêgerîn |
| `db/mariadb/`、`db/oracle/` | Protokol û pêkanînên MariaDB û Oracle li nexşeya rê de |
| `plugin/` | Pêvekên berfirehkirinê yên hundirîn û adaptirên lihevhatî bi PG C ABI re |
| `app/` | Demjimêra built-in, daemonên xizmetê, navrûyên rêveberiyê û amûrên xeta fermanê |
| `dev/` | Cîgêzên ceribandinê û demjimêra alîkar a pêşxistinê |
| `tests/` | Nirxandina lihevhatina bingehîn û rewşên ceribandinê yên piştrastkirinê ji destpêkê heta dawiyê |

## Destpêka bilez bi konteyneran

Depoya serbixwe ya [Deployemendina Konteynera AnyDB](https://github.com/anydb-run/docker) klone bikin; bi yek klikê dikarin komeka nîşandanê an jî hawîrdora pêşxistina herêmî ya bi konsola hundirîn ve dest pê bikin:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Komeke bingehîn a herî kêm (daneyên domdar bi ./data/pd û ./data/tikv re tên girêdan)
./up.js

# An jî bi hawîrdora pêşxistina herêmî ya bi yek klikê dest pê bikin; ev hawîrdor konsolên pgAdmin 4 û phpMyAdmin ên bê şîfreyê dihewîne
./dev.js
```

Ji bo torên li herêma Çîna Navendî, hûn dikarin navnîşana AtomGit `https://atomgit.com/anydb/docker.git` bi kar bînin; ji bo agahiyên zêdetir derbarê vebijarkên sazkirinê û parametreyan de, li [docker](https://atomgit.com/anydb/docker) binêrin.

## Avakirin û Xebitandin

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Ceribandinan bimeşînin

Di koka depoyê de `./test.sh` bimeşînin da ku hemû taybetmendî bên çalakkirin, ceribandinên asayî bên pêkanîn û encamên têkçûyî bên berhevkirin. Di dema pêşxistinê de bi `-p` pakêtan û bi `--test` komên ceribandinê hilbijêrin, da ku kompîlasyona ceribandinên ne-têkildar were astengkirin. Di dawiyê de dikare parçeyek navê rewşa ceribandinê were zêdekirin.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Rewşên ceribandinê yên destûr, ferman, tor, pipeline û depokirinê yên Valkey bi rêzê di bin `access`、`command`、`network`、`pipeline` û `storage` de ne. Rewşên nû têxin peldanka têkildar

Rûyê rêveberiyê xwedî qadeke xebatê ya serbixwe ye. `./app/admin/test.sh` bimeşînin da ku desthilatdariya herêmî û xwendin-nivîsandina bikaranînê kontrol bikin. Bi zêdekirina `--all` dikarin di heman demê de vekirina rastîn a bingeha daneyan, komên hesabkirinê û pêvajoya pîvandinê jî piştrast bikin; pêşî divê `anydbd` were avakirin.

### Mîheng

Fayla mîhengê formata [NestedText](https://nestedtext.org/) bi kar tîne û ji aliyê [serde_nt](https://crates.io/crates/serde_nt) ve tê şîrovekirin:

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

- `keyspace_prefix`: Pêşgirêkeke hevpar a qada mifteyan a API v2 ji bo hemû motoran.
- `node_id`: Hejmara yekta ya tevahî ya têkiliya hesabkirinê.
- `auto_create_keyspace`: Heke qada mifteyan tune be, gelo bi PD-ê bixweber tê afirandî.
- `worker_core_cnt`: Hejmara navokên xebatê. Pergal bixweber navokeke din a altyapî ji bo CDC û GC veqetîne.
- `admin_listen`: Adresa guhdarîkirinê ya rûyê rêveberiyê û nîşaneyên çavdêriyê.
- `default_org_timeout`: Şablona dema bendê ya standard ji bo rêxistinên nû, yekeya wê mîlîçirqe ye (`0` bêdawî ye).
- `tls_mode`: Modê ewlehiya veguhastinê; `disabled`, `allow` û `require` piştgirî dike, du modên dawî her du `tls_cert` û `tls_key` hewce dikin.
- `pg`, `mariadb`, `oracle`, `valkey`: Beşên mîhengê yên serbixwe ji bo her motorê, `enabled` rewşa guhdarîkirinê kontrol dike, `plain_listen` jî adresa guhdarîkirina plain text mîheng dike.
- `valkey.inline_value_max_byte`: Sînorê herî zêde yê hilanîna nirxê bi awayê inline; piştî derbasbûna vê sînorê, nirx diçe rêça parçeyan.
- `tikv.pd_endpoint_li`: Lîsteya bi koma veqetandî ya adresên têkiliyên PD-ê.

## Pêş-berekirina weşanê û avakirina ser çend platforman

Her car ku etîketa `pg-v*` tê şandin, workflow di konteynerên Linuxê de pakêtên weşanê yên şeş armancan (Linux, macOS û Windows (MSVC)) bi paralel ava dike (`anydb.pg-<os>-<arch>.tar.zst` û `SHA256SUMS.txt`) û li GitHub Releases belav dike.

Pêvajoya nîşandana herêmî ya avakirinê, piştrastkirinê û weşandina bi yek-klikê:

```bash
# Li herêmî bi Dockerê derxistina çend-platformî bike û hemû armancan piştrast bike (bi awayê bingehîn çavkaniya vinyayê ya ci/env/local.env bikar bîne)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Pêşdîtin an jî weşandina bi yek-klikê pêk bîne (VERSION nû bike, komîte bike, etîketê zêde bike û bi SSH li GitHubê bişîne)
./dist.js --dry-run
./dist.js
```

Ji bo hûrguliyên guherbarên hawîrdorê yên qatî (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), nûkirina vinyayan a bi demkî û ravekirina skriptên workflow, binêre [Weşandina ser çend platforman û entegrekirina domdar](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Ji bo encamên ceribandinên zexta performansê û berawirdkirinan, binêre [bench](https://atomgit.com/anydb/bench).
