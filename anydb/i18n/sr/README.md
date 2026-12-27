<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sr/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sr/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sr/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sr/mobile.24.svg" width="100%" alt="Кликните да испробате AnyDB, вишепротоколску дистрибуирану базу података" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB је вишепротоколска база података у потпуности написана на Rustу, изграђена на основу унификованог кључ-вредност сучеља за чување, безбравног дељеног рантајм оквира на једном ядру и локалног високогустинског чуварског инжења.

Он интегрише више протокола на јединствени чуварски инжењер, мултитенантност и мерење потрошње, без потребе за одржавањем засебних инстанци за различите инжења. Подржава глатко скалирање и дехидратацију са суспензијом више милиона неактивних веза.

Осим рада као самосталан примарни податак, AnyDB се може директно монтирати као реплика постојећег примарног PostgreSQL (PG) или Valkey (Redis) податка, за резервну копију на удаљеном сајту, отварање само за читање и инкременталну миграцију. Еквивалентне способности за MariaDB и Oracle још увек су на мапи.

## Подршка протокола

PostgreSQL и Valkey подразумевано су омогућени на серверској страни и могу се прилагодити преко Cargo ознака карактеристика према потреби. MariaDB и Oracle нису део подразумеваног сета карактеристика и захтевају експлицитно укључивање. Сваки протокол слуша засебан порт и изолује своје подрачје кључног простора префиксом, што омогућава истој инстанци да домаћини више радних простора један без утицаја на друге.

- PostgreSQL (`pg`, подразумевано омогућено, подразумевани порт `5432`): PostgreSQL 19 протокол и двосмерна логичка репликација заснована на `pgoutput`.
- Valkey (`valkey`, подразумевано омогућено, подразумевани порт `6379`): Valkey 9.2 протокол (подразумевано RESP2, надоградња до RESP3 преко `HELLO 3`), Lua 5.1/функције (подразумевано RESP2, RESP3 се укључује преко `setresp(3)`) и `PSYNC2`/AOF репликација.
- MariaDB (`mariadb`, подразумевано искључено, на путној мапи, подразумевани порт `3306`): MariaDB 13.2 протокол и двосмерна Binlog репликација.
- Oracle (`oracle`, подразумевано искључено, на путној мапи, подразумевани порт `1521`): семантика заснована на [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS протокол и логички ток промена.

Край-до-краја регресивни тест компатибилности са централним радним токовима отвореног софтвера и апликација за управљање; детаљи у [compat](https://atomgit.com/anydb/compat).

## Реплике и резервне копије на удаљеном сајту

Узимајући нативне токове репликације сваког протокола, AnyDB може синхронизовати податке као реплика, без измене постојећег примарног податка или апликацијског кода:

- Гео-дистрибуирани катастрофални репродукови: претплатите се на промене узводне главне базе у другом податечном центру и перзистирајте их у унификовано кључ-вредност чување.
- Расчлањивање оптерећења само за читање и извештаја: обрада пословних упита само за читање, извоз статистике и повлачење резервних копија, смањењем оптерећења изворне примарне базе.
- Предупређење двосмерних петљи и фазни прекид: коришћење изворних идентификатора трансакција за спречавање петљи репликације, са подршком за двоструко писње и поређење те вежбе прекида током миграције.

## Мултитенантност и управљање

- Изолација организације и базе података: подржане су `u64` организационе ознаке и `u64` ознаке база података. Неактивна организација користи само око 1 KB метподатака, без доделе посвећене нити или празних области.
- Распоређивање веза и дехидрација стања: уз помоћ [hio](https://crates.io/crates/hio) реализована је веза по јездру и безбравковани мрежни догађајски циклус. Стање неактивних веза може бити дехидрирано и суспендовано да би се меморијска линија одржала у разумним оквирима.
- Четворостепену управљање истеклом временом: наимања не-нула вредност на нивоима организације, базе података, корисника и сесије пружа се као горња граница истекла времена, примењујући јединствено ограничење на споре упите и дуге трансакције.
- Мерење коришћења и дистрибуција трошкова: статистика читања, писања, прорачуна и складиштења у реалном времену по организацији, бази података и кориснику, за изградњу мулти-организацијског фактуричког система.

## Супер-велики контејнери и кинеска сегментација речи

- Складиштење контејнера од стотина милиона: Hash, Set, ZSet, List, Stream и Bitmap контејнери у Valkey (Redis) се распакују у верзијске подкључеве и смештају у кључ-вредност складиште. Велики контејнери се бришу прекомкнутом верзијама уз асинхрону позадинску чишћење, а буђење блокирајућих редова покрета је променливим током и међујарним обавештавањем.
- Кинеска сегментација речи и претрага целог текста: SQL претрага целог текста и Valkey Search оба користе [mcut](https://crates.io/crates/mcut) за сегментацију кинеског текста и [lexf](https://crates.io/crates/lexf) за лематизацију ради изградње инвертованог индекса.

## Мапа: MariaDB и Oracle

Обим испоруке крајњем кориснику ове фазе обухвата PostgreSQL, Valkey и заједничке основне компоненте. Протоколи, дијалекти, системски погледи, репликација и компатибилност суит за MariaDB и Oracle и даље су задржани у кодној бази и регресивним тестним претворама, али нису укључени у подразумевану издању:

- Подразумеване Cargo заставице функција `app/srv` и `app/embed` обухватају само `pg`, `valkey`, `builtin_all` и `pg_abi`; изградња за MariaDB или Oracle захтева експлицитно укључивање `mariadb` или `oracle` заставице.
- Контејнерска и локална развојна подешавања подразумевано постављају `mariadb.enabled` и `oracle.enabled` на `false`; посвећене интеграционе конфигурације могу их поново омогућити.
- Повезане картотеке задатака налазе се у `issue/next/` директоријуму, груписане по категоријама: компатибилност, управљање, репликација, екосистем апликација и перформансе. Тренутна главна линија им још није доделила паралелне развојне токове.
- `./test.sh` и `./sh/clippy.sh` и даље користе `--all-features`, тако да постојећи тестови за оба движка и даље служе као регресивни тестни претвори, а не као тренутни циљ прихватања.

Да би се поново омогућили, прво је неопходно завршити P0/P1 заостале задатке за PostgreSQL, Valkey и заједничке основне компоненте, обезбедити бар једну репродукцијуму апликацијску прихватајућу пуж и потврдити да они више неће заузимајити заједнички извршиоца или протоколски пут.

## Структура модула

- `core/`: протоколно-независне основне врсте, аритметичко кодирање, серијализација tuple-ова, основна структура за пун текст и векторизовано израчунавање израза.
- `net/`: мрежне примитиве за коришћење преко протокола и састављање слушалаца.
- `kv/`: унификовано сучеље за чување (`spi`), компактни формати, локални LSM инжењер, MVCC транзакције, рутирање по шрабовима, RPC и асинхрно компримовање.
- `engine/`: метподаци директоријума, AutoID, индекси, транзакционално чување, онлајн DDL, партиционисање, претрага пун текста, организациони директоријум, мерење потрошње и хватање промена.
- `sql/`: SQL дијалекти, интерна репрезентација, оптимизација плана, извршитељ, виртуелна машина и тригери.
- `db/pg/`: PostgreSQL протокол, парсирање, биндовање, мрежни приступ, инжењер, системски погледи и логичка репликација.
- `db/valkey/`: Valkey протокол, чување, сервер, репликација, редови, Lua, JSON и претрага.
- `db/mariadb/`, `db/oracle/`: MariaDB и Oracle протоколи и имплементације на путној мапи.
- `plugin/`: уграђена проширења и PG C ABI компатибилни адаптери.
- `app/`: уграђени рантајм, сервисни демон, административно сучеље и алатке командне линије.
- `dev/`: тестни загранице и развојни помоћни рантајм.
- `tests/`: језгра компатибилност евалуација и ендо-ту-енд верификациони тестни случајеви.

## Brzi početak pomoću kontejnera

Клонирајте засебно [AnyDB репозиторијум за контејнерски развој](https://github.com/anydb-run/docker) и једним кликом покрените локално једночворишко или развојно окружење са уграђеном конзолом:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Минимални једночворишки сервис (перзистентни подаци монтирани у ./data/anydb)
./up.js

# Или покрените једноклик локално развојно окружење, које укључује pgAdmin 4, phpMyAdmin и DbGate конзоле без лозинке
./dev.js
```

Za mreže u kontinentalnoj Kini možete umesto toga koristiti AtomGit adresu `https://atomgit.com/anydb/docker.git`; za dodatne informacije o opcijama konfiguracije i parametrima pogledajte [docker](https://atomgit.com/anydb/docker).

## Изградња и покретање

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Pokretanje testova

U glavnom direktorijumu repozitorijuma pokrenite `./test.sh` da biste omogućili sve funkcije, izvršili standardne testove i saželi neuspele stavke. Tokom razvoja koristite `-p` za izbor paketa i `--test` za izbor grupa testova kako biste izbegli kompajliranje nepovezanih testova. Na kraju možete dodati deo naziva testnog slučaja.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Testni slučajevi za Valkeyjeva ovlašćenja, komande, mrežu, tokove i skladištenje nalaze se u direktorijumima `access`, `command`, `network`, `pipeline` i `storage`. Nove testne slučajeve stavite u odgovarajući direktorijum i registrujte modul u `main.rs`. Testovi kojima je potreban zaseban globalni alokator kompajliraju se odvojeno.

Upravljački interfejs ima zaseban radni prostor; pokrenite `./app/admin/test.sh` da biste proverili lokalna ovlašćenja i čitanje/isanje podataka o potrošnji. Dodajte `--all` da biste istovremeno proverili stvarno otvaranje baze, grupe računanja i tokove obračuna; prethodno je potrebno izgraditi `anydbd`.

### Konfiguracija

Datoteke konfiguracije koriste format [NestedText](https://nestedtext.org/) i parsira ih [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: префикс кључног простора који деле сви инжења.
- `node_id`: глобално јединствени број чвора.
- `auto_create_keyspace`: да ли се кључни простор аутоматски креира ако не постоји.
- `worker_core_cnt`: broj radnih jezgara. Sistem će automatski dodatno dodeliti jedno infrastrukturno jezgro za CDC i GC.
- `admin_listen`: adresa za praćenje upravljačkog interfejsa i metrika nadzora.
- `default_org_timeout`: podrazumevani predložak vremenskog ograničenja za novokreirane organizacije, u milisekundama (`0` označava neograničeno vreme).
- `tls_mode`: režim bezbednosti prenosa; podržani su `disabled`, `allow` i `require`, pri čemu poslednja dva zahtevaju istovremenu konfiguraciju `tls_cert` i `tls_key`.
- `pg`、`mariadb`、`oracle`、`valkey`: zasebni odeljci konfiguracije za svaki mehanizam; `enabled` kontroliše uključivanje praćenja, a `plain_listen` konfiguriše adresu za praćenje nešifrovanog saobraćaja.
- `valkey.inline_value_max_byte`: maksimalna veličina vrednosti za inline čuvanje; vrednosti veće od ovog limita prebacuju se u putanju sa deljenjem na blokove.

## Предукомпилирано издавање и крос-платформено грађење

Сваки пут када се потисне ознака `pg-v*`, ток радње паралелно гради у Linux контејнеру шест издавачких пакета за циљеве Linux, macOS и Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` и `SHA256SUMS.txt`) и објављује их на GitHub Releases.

Локална проба грађења, провере и једнокорачног издавања:

```bash
# Локално крсно компилирање у Dockerу и провера свих циљева (подразумевано користи извор имиджа ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Преглед или извршавање једнокорачног издавања (ажурирање VERSION, commit, означење и потискивање на GitHub преко SSH)
./dist.js --dry-run
./dist.js
```

За слојевите променљиве окружења (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), периодично ажурирање имиджа и опис скрипти тока радње, видети [Крос-платформено издавање и континуирана интеграција](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Za rezultate testova opterećenja i poređenja pogledajte [bench](https://atomgit.com/anydb/bench).
