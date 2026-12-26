<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sr/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sr/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sr/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sr/mobile.24.svg" width="100%" alt="Кликните да испробате AnyDB вишепротоколску дистрибуирану базу података" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB је дистрибуирани мулти-протоколни податак потпуно написан у Rust-у. Заснован је на [TiKV](https://github.com/tikv/tikv) кључу

Он уједињује више протокола на заједничкој основи дистрибуираног складиштења, мулти-тенант система и мерења коришћења, без потребе за одржавањем независних кластера за појединачне движке. Подупире плаво хоризонтално скалирање, прорастање до десетине милиона јединица и примање милиона веза у мировању.

Осим рада као самосталан примарни податак, AnyDB се може директно монтирати као реплика постојећег примарног PostgreSQL (PG) или Valkey (Redis) податка, за резервну копију на удаљеном сајту, отварање само за читање и инкременталну миграцију. Еквивалентне способности за MariaDB и Oracle још увек су на мапи.

## Подршка протокола

PostgreSQL и Valkey подразумевано су омогућени на серверској страни и могу се по потреби изрезати кроз Cargo заставице функција. MariaDB и Oracle нису део подразумеваног сета функција и захтевају експлицитно укључивање. Сваки протокол слуша на независном порту и изолује свој кључни простор кроз конфигурисан префикс, омогућавајући једном TiKV кластеру да домаћини више AnyDB инстанци без међусобног мешања.

| Протокол | Подразумевани порт | Заставица функције | Подразумевано стање | Обим компатибилности и репликације |
| --- | --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | Омогућено | PostgreSQL 19 протокол и двосмерна логичка репликација заснована на `pgoutput` |
| Valkey (Redis) | `6379` | `valkey` | Омогућено | Valkey 9.2 протокол (подразумевано RESP2, унапређење на RESP3 кроз `HELLO 3`), Lua 5.1/функције (подразумевано RESP2, RESP3 омогућено кроз `setresp(3)`) и репликација `PSYNC2`/AOF |
| MariaDB (MySQL) | `3306` | `mariadb` | Искључено, мапа | MariaDB 13.2 протокол и двосмерна Binlog репликација |
| Oracle (IvorySQL) | `1521` | `oracle` | Искључено, мапа | Семантика заснована на [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS протокол и логички ток промена |

Край-до-краја регресивни тест компатибилности са централним радним токовима отвореног софтвера и апликација за управљање; детаљи у [compat](https://atomgit.com/anydb/compat).

## Реплике и резервне копије на удаљеном сајту

Узимајући нативне токове репликације сваког протокола, AnyDB може синхронизовати податке као реплика, без измене постојећег примарног податка или апликацијског кода:

- Резервна копија за катастрофални опоравак на удаљеном сајту: претплатите се на промене примарне базе изнад података и централно их перзистентно чувајте у истом TiKV кластеру.
- Расчлањивање оптерећења само за читање и извештаја: обрада пословних упита само за читање, извоз статистике и повлачење резервних копија, смањењем оптерећења изворне примарне базе.
- Предупређење двосмерних петљи и фазни прекид: коришћење изворних идентификатора трансакција за спречавање петљи репликације, са подршком за двоструко писње и поређење те вежбе прекида током миграције.

## Мултитенантност и управљање

- Изолација организације и базе података: подржава `u64` идентификатор организације и `u64` идентификатор базе података. Неактивне организације потрошавају око 1 KB метадата, без доделе посвећеног нита или празног Региона.
- Распоређивање веза и дехидрација стања: уз помоћ [hio](https://crates.io/crates/hio) реализована је веза по јездру и безбравковани мрежни догађајски циклус. Стање неактивних веза може бити дехидрирано и суспендовано да би се меморијска линија одржала у разумним оквирима.
- Четворостепену управљање истеклом временом: наимања не-нула вредност на нивоима организације, базе података, корисника и сесије пружа се као горња граница истекла времена, примењујући јединствено ограничење на споре упите и дуге трансакције.
- Мерење коришћења и дистрибуција трошкова: статистика читања, писања, прорачуна и складиштења у реалном времену по организацији, бази података и кориснику, за изградњу мулти-организацијског фактуричког система.

## Супер-велики контејнери и кинеска сегментација речи

- Чување контејнера од стотина милиона јединица: Hash, Set, ZSet, List, Stream и Bitmap контејнери у Valkey (Redis) бију се раздељени на верзијске поткључеве и чувају у TiKV. Велики контејнери бришу се преко прекидања верзије у комбинацији са асинхроним позадинским чишћењем, док буђење блокирајућих редова покреће ток промена и међујездрно обавештење.
- Кинеска сегментација речи и претрага целог текста: SQL претрага целог текста и Valkey Search оба користе [mcut](https://crates.io/crates/mcut) за сегментацију кинеског текста и [lexf](https://crates.io/crates/lexf) за лематизацију ради изградње инвертованог индекса.

## Мапа: MariaDB и Oracle

Обим испоруке крајњем кориснику ове фазе обухвата PostgreSQL, Valkey и заједничке основне компоненте. Протоколи, дијалекти, системски погледи, репликација и компатибилност суит за MariaDB и Oracle и даље су задржани у кодној бази и регресивним тестним претворама, али нису укључени у подразумевану издању:

- Подразумеване Cargo заставице функција `app/srv` и `app/embed` обухватају само `pg`, `valkey`, `builtin_all` и `pg_abi`; изградња за MariaDB или Oracle захтева експлицитно укључивање `mariadb` или `oracle` заставице.
- Контејнерска и локална развојна подешавања подразумевано постављају `mariadb.enabled` и `oracle.enabled` на `false`; посвећене интеграционе конфигурације могу их поново омогућити.
- Повезане картотеке задатака налазе се у `issue/next/` директоријуму, груписане по категоријама: компатибилност, управљање, репликација, екосистем апликација и перформансе. Тренутна главна линија им још није доделила паралелне развојне токове.
- `./test.sh` и `./sh/clippy.sh` и даље користе `--all-features`, тако да постојећи тестови за оба движка и даље служе као регресивни тестни претвори, а не као тренутни циљ прихватања.

Да би се поново омогућили, прво је неопходно завршити P0/P1 заостале задатке за PostgreSQL, Valkey и заједничке основне компоненте, обезбедити бар једну репродукцијуму апликацијску прихватајућу пуж и потврдити да они више неће заузимајити заједнички извршиоца или протоколски пут.

## Структура модула

| Директоријум | Одговорност |
| --- | --- |
| `core/` | Протокол-независни типови, кодирање-декодирање фремова, аритметичко кодирање, серијализација коретки, основна структура целог текста и векторизовано израчунавање израза |
| `net/` | Мрежне примитиве заједничке за протоколе и слагање слушалаца |
| `kv/` | TiKV gRPC транспортни слој, копроцесори, контрола протока, ручке Keyspace и координација трансакција |
| `engine/` | Метаподаци каталога, AutoID, индекси, трансакцијско складиште, онлајн DDL, партиционисање, претрага целог текста, каталог организација, мерење коришћења и хватање промена |
| `sql/` | SQL dijalekti, međureprezentacija, optimizacija planova, izvršavač, virtuelna mašina i okidači |
| `db/pg/` | PostgreSQL protokol, parsiranje, vezivanje, mrežni pristup, mehanizam, sistemski prikazi i logička replikacija |
| `db/valkey/` | Valkey protokol, skladištenje, server, replikacija, redovi, Lua, JSON i pretraga |
| `db/mariadb/`、`db/oracle/` | MariaDB i Oracle protokoli i implementacije iz razvojnog puta |
| `plugin/` | Ugrađena proširenja i adapteri kompatibilni sa PG C ABI-jem |
| `app/` | Ugrađeno vreme izvršavanja, servisni demoni, upravljački interfejsi i alati za komandnu liniju |
| `dev/` | Testni zamenski objekti i razvojne pomoćne sredine za izvršavanje |
| `tests/` | Testni slučajevi za procenu osnovne kompatibilnosti i provere od kraja do kraja |

## Brzi početak pomoću kontejnera

Klonirajte zasebno [AnyDB repozitorijum za raspoređivanje u kontejnerima](https://github.com/anydb-run/docker) da biste jednim klikom pokrenuli demonstracioni klaster ili lokalnu razvojnu sredinu sa ugrađenom konzolom:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalni osnovni klaster (podaci se trajno čuvaju u ./data/pd i ./data/tikv)
./up.js

# Ili pokrenite lokalnu razvojnu sredinu jednim klikom, koja uključuje pgAdmin 4 i phpMyAdmin konzole bez lozinke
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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: prefiks prostora ključeva za API v2 koji koriste svi mehanizmi.
- `node_id`: globalno jedinstveni broj računarskog čvora.
- `auto_create_keyspace`: da li PD automatski kreira prostor ključeva ako ne postoji.
- `worker_core_cnt`: broj radnih jezgara. Sistem će automatski dodatno dodeliti jedno infrastrukturno jezgro za CDC i GC.
- `admin_listen`: adresa za praćenje upravljačkog interfejsa i metrika nadzora.
- `default_org_timeout`: podrazumevani predložak vremenskog ograničenja za novokreirane organizacije, u milisekundama (`0` označava neograničeno vreme).
- `tls_mode`: režim bezbednosti prenosa; podržani su `disabled`, `allow` i `require`, pri čemu poslednja dva zahtevaju istovremenu konfiguraciju `tls_cert` i `tls_key`.
- `pg`、`mariadb`、`oracle`、`valkey`: zasebni odeljci konfiguracije za svaki mehanizam; `enabled` kontroliše uključivanje praćenja, a `plain_listen` konfiguriše adresu za praćenje nešifrovanog saobraćaja.
- `valkey.inline_value_max_byte`: maksimalna veličina vrednosti za inline čuvanje; vrednosti veće od ovog limita prebacuju se u putanju sa deljenjem na blokove.
- `tikv.pd_endpoint_li`: lista adresa PD čvorova, razdvojenih zarezima.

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
