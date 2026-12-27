<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ku/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ku/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ku/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ku/mobile.24.svg" width="100%" alt="Klîk bikin da ku AnyDB database-a belavkirî ya pir-protokolê biceribînin" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB database-yeke pir-protokol e ku bi tevahî bi Rust hatiye nivîsandin, li ser bingeha rûbera yekgirtî ya hilanîna key-value, runtime-a bê-locked ya behsazî ya yek-ker û motor-a hilanîna nêzîkî ya tîrbûna bilind hatiye avakirin.

Ew gelek protokolan li ser bingeha yekgirtî ya motor-a hilanînê, pir-est û pîvandina bikaranînê yekeye, bêyî hewcedariya parastina mînan cuda ji bo motorên cuda. Ew piştgiriya firehbûna birêûbirê û hilgirtina milyonên girêdanên vala dike.

Ji bilî ku wekî danezanîna daneyan a sereke ya serbixwe kar bike, AnyDB dikare rasterast wekî nûsara danezanîna daneyan a sereke ya PostgreSQL (PG) an Valkey (Redis) were zêdekirin — ji bo nûsara derve, barê analîza tenê-xwendinê û veguherandina zêdekirî. Tiştên wekhev ji bo MariaDB û Oracle hîn jî li ser nexşeya rê ne.

## Piştgiriya protokolan

PostgreSQL û Valkey bi destpêkê li aliyê serverê ve hatine çalakkirin û bi flagên taybetmendiyê yên Cargo ve dikarin li gorî hewcedariyê bên kêmkirin. MariaDB û Oracle di kom-a taybetmendiyên bi-destpêkê de nînin, û divê bi awayekî zelal bên vekirin. Her protokol li ser port-a xweyî digihîşîne û bi pîşangoşa key-space ve beşa daneyên xwe yên taybet veqetîne, da ku mînaka yek çend cihên kar hildigire bêyî têkçûna yek ji din.

- PostgreSQL (`pg`, bi-destpêkê çalak, port-a bi-destpêkê `5432`): Protokol-a PostgreSQL 19 û nûnekarîya lojîkî ya du-alî ya bingehdayî `pgoutput`.
- Valkey (`valkey`, bi-destpêkê çalak, port-a bi-destpêkê `6379`): Protokol-a Valkey 9.2 (bi-destpêkê RESP2, bi `HELLO 3` ve hîjbûn bo RESP3), fonksiyonên Lua 5.1 (bi-destpêkê RESP2, bi `setresp(3)` ve RESP3 çalak) û nûnekarîya `PSYNC2`/AOF.
- MariaDB (`mariadb`, bi-destpêkê neçalak, rêçerx, port-a bi-destpêkê `3306`): Protokol-a MariaDB 13.2 û nûnekarîya du-alî ya Binlog.
- Oracle (`oracle`, bi-destpêkê neçalak, rêçerx, port-a bi-destpêkê `1521`): Semantîkên bingehdayî [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol-a TNS û rêya guherînên lojîkî.

Testên vegerandina dawî-kêrî yên hevkariya bi karanînên bingehîn ên bernameyên vekirî û amûlên birêvebirinê, bave û [compat](https://atomgit.com/anydb/compat).

## Nûsara û Nûsara Derve

Bi rêya birêvebirina rêça kopiyê bingehîn a her protokolê, AnyDB dikare daneyan wekî nûsarê hîn bike, bêyî guherandina danezanîna daneyan a sereke ya niha an koda bernameyan:

- Berhevkirina ewlekariya cih-dûr: Şîrkirina guherînên server-a sereke ya li navbera navendên dane û hilanîna wan di hilanîna yekgirtî ya key-value de.
- Dabeşkirina barê tenê-xwendinê û raporan: karê pirsên karyarî yên tenê-xwendinê, derxistina îstatîstîk û nûsara kişandinê, da ku barê serekeya çêkerê kêm bibe.
- Pêşvebirina çerxgirtina du-alî û veguherandina qat-bi-qat: bi karanîna nîşana çavkaniya bernameya guherandinê ji bo pêşvebirina çerxgirtina kopiyê, piştgiriya du-navnîşankirina berhevokî û ceribandina veguherandinê di dema veguherandinê de.

## Pir-xwedî û rêveberî

- Veqetandina rêxistîn û database: Piştgiriya nîşandera rêxistinê ya `u64` û nîşandera database ya `u64`. Rêxistina vala tenê nêzîkî 1 KB metadata-yan dixwe û nexşeyê xeta taybet an qada vala nadin.
- Rêveberiya girêdanê û wergirtina rewşê: bi [hio](https://crates.io/crates/hio) ve girêdayîna her-kerne û çervana bûyerên torê ya bê-qulîk. Rewşa girêdanên bêkar dikare were wergirtin û hilweşandin, da ku bingeha bîrânînê di nav sînorên guncaw de hatibike.
- Rêveberiya sînora demê ya çar-qatî: nîşana ne-zero ya herî biçûk ji astên teşkilat, danezanîna daneyan, bikarhner û seysiyonê wekî sînora jor a demê-kurtkirînê tê girtin, da ku sînorkirina yekcarî li ser pirsên hêdî û bernameyên dirêj were sepandin.
- Pîvana bikaranînê û parvekirina xerçeyê: li ser astên teşkilat, danezanîna daneyan û bikarhner, xwendin-navnîşankirin, hesabkirin û xerckirina hilanînê bi demê rast tên pîvandin, da ku sîstema birêvebirina xerçeyê ya pir-teşkilatî were avakirin.

## Konteynerên Mîlyonî û Parvekirina Pêşeka Çînî

- Hilanîna konteynerên sed-hezarîyonî: Konteynerên Hash, Set, ZSet, List, Stream û Bitmap di Valkey (Redis) de di keyên bin-cureyên bi-aster de tên parçekirin û di hilanîna key-value de tên danîn. Konteynerên mezin bi guherîna asterê bi kombînasyona paqijkirina paşverû ya asîngav tên jêbirin, û vekirina rêzika birîndar ji alî rêya guherînê û agahdariya navbera keran ve tê xwestin.
- Parvekirina pêşeka Çînî û lêgerîna tevahî: lêgerîna tevahî ya SQL û Valkey Search her du jî [mcut](https://crates.io/crates/mcut) ji bo parvekirina pêşeka Çînî û [lexf](https://crates.io/crates/lexf) ji bo normalkirina şêweyên peyvê ji bo avakirina îndeksa paşpor bikar tînin.

## Nexşeya Rê: MariaDB û Oracle

Mezinahiya dabêrkirina niha ya bikarhneran PostgreSQL, Valkey û beşên bingehîn ên hevbeş dihewîne. Protokol, cihewlîş, nîqaşên pergalî, kopî û koma hevkariya MariaDB û Oracle hîn jî li ser koda bingehîn û perestgeha testên vegerandinê ne, lê li ser edîsyona bingehîn de nînin:

- Taybetmendiyên bingehîn ên Cargo yên `app/srv` û `app/embed` tenê `pg`, `valkey`, `builtin_all` û `pg_abi` dihewînin; çêkirina MariaDB an Oracle hewce dike ku taybetmendiyên `mariadb` an `oracle` bi awayekî diyaker werin destpêkirin.
- Mîhengên konteyner û pêşkeva xal bingehîn `mariadb.enabled` û `oracle.enabled` wekî `false` dihewînin; mîhengên hevkariya taybet dikarin wan bersive bikin.
- Kartên karê têkildar li kataloga `issue/next/` de ne, bi koma hevkariyê, birêvebirin, kopî, bernameyên ekosîstemê û lezgînhî hatine koma. Niha rêça serêk ji bo wan kanala pêşkeva paralel nê dabeşkirine.
- `./test.sh` û `./sh/clippy.sh` hîn jî `--all-features` bikar tînin, ji ber vê yekê testên niha yên ji bo her du motoran hîn jî wekî perestgeha vegerandinê ne, ne wekî armancê qebûlkirina niha.

Ger hûn bixwazin wan bersive bikin, pêşî divê karmeyên paşpor ên P0/P1 yên PostgreSQL, Valkey û beşên bingehîn ên hevbeş werin temamkirin, her wekî rêça qebûlkirina bernameyekê ya rast bi awayê dubarekirinê were peyda kirin, û bawermendî were kirin ku ew dîsa rêça serwerê hevbeş an protokola rêçê nê digirin.

## Struktura modûlê

- `core/`: Cureyên bingehîn ên bê-protokol, kodkirina arîtmêtîk, serîzeka tûpal, bingehên texsta temam û nirxandina îfadeyên vektoralîze.
- `net/`: Prensîbên torê yên hevpar navbera protokolan û avakirina guhêzgehan.
- `kv/`: Rûbera hilanînê ya yekgirtî (`spi`), format-a tîr, motor-a LSM ya nêzîkî, tevûnên MVCC, rêvekirina parçeyan, RPC û pêçandina asîngav.
- `engine/`: Metadata-yên karan, AutoID, îndeks, hilanîna tevûnan, DDL-a li ser xetê, parçebûn, lêkolîna bi texsta temam, pîvan rêxistin, pîvandina bikaranînê û girtina guherîn.
- `sql/`: Lekanên SQL, nûnereya navîn, baştrinkirina planê, kerêx, maşîna vîrtûel û perwerdeh.
- `db/pg/`: Protokol, parçandin, girêdan, têketina torê, motor, dîronên sîstem û nûnekarîya lojîkî ya PostgreSQL.
- `db/valkey/`: Protokol, hilanîn, server, nûnekarî, rêzik, Lua, JSON û lêkolîn a Valkey.
- `db/mariadb/`, `db/oracle/`: Protokol û bernameyên MariaDB û Oracle di rêçerxê de.
- `plugin/`: Pluginên bingehîn ên nêzîk û adapter-a bi-berdest a PG C ABI.
- `app/`: Runtime-a nêzîkî, daemon-a karûbaşê, rûbera rêvebirinê û amûrên lîsteya emirê.
- `dev/`: Ciwî û runtime-a alîkarî ya pêşveçûnê ji bo testan.
- `tests/`: Dêyên testan ji bo nirxandina bi-girêdayîna bingehîn û testên veqetandina dawî-dawî.

## Destpêka bilez bi konteyneran

Kopîkirina [qewra danîna konteynerên AnyDB-a serbixwe](https://github.com/anydb-run/docker), ku dikare hawîrdema pêşveçûnê ya yek-girêdanî an bi konsoleya nêzîkî ve bi tenê klîkekê ve dest pê bike:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Xزمîna yek-girêdanî ya herî biçûk (hilanîna daneyan li ./data/anydb tê qulînkirin)
./up.js

# An bi hawîrdema pêşveçûnê ya nêzîkî ya bi-destpêkê ve dest pê bike, ev hawîrdem tê de bi-bê-paswora pgAdmin 4, phpMyAdmin û konsoleya DbGate hene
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
```

- `keyspace_prefix`: Pîşangoşa key-space ya hevpar a her motorê.
- `node_id`: Hejmar-a gerdûnî ya yekta ya nodeyê.
- `auto_create_keyspace`: Heke key-space nebe, çima otomatîk bên çêkirin.
- `worker_core_cnt`: Hejmara navokên xebatê. Pergal bixweber navokeke din a altyapî ji bo CDC û GC veqetîne.
- `admin_listen`: Adresa guhdarîkirinê ya rûyê rêveberiyê û nîşaneyên çavdêriyê.
- `default_org_timeout`: Şablona dema bendê ya standard ji bo rêxistinên nû, yekeya wê mîlîçirqe ye (`0` bêdawî ye).
- `tls_mode`: Modê ewlehiya veguhastinê; `disabled`, `allow` û `require` piştgirî dike, du modên dawî her du `tls_cert` û `tls_key` hewce dikin.
- `pg`, `mariadb`, `oracle`, `valkey`: Beşên mîhengê yên serbixwe ji bo her motorê, `enabled` rewşa guhdarîkirinê kontrol dike, `plain_listen` jî adresa guhdarîkirina plain text mîheng dike.
- `valkey.inline_value_max_byte`: Sînorê herî zêde yê hilanîna nirxê bi awayê inline; piştî derbasbûna vê sînorê, nirx diçe rêça parçeyan.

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
