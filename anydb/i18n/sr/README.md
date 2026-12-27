<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Кликните да испробате AnyDB, дистрибуирану вишепротоколну базу података" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB је вишепротоколна база података написана у потпуности у Rust-у, изграђена на уједињеном интерфејсу за складиштење кључ-вредност, једнојезгарном заједничком рунтајму без брава и локалном складишном механизму високе густине.

Он обједињује више протокола на јединственом складишном механизму, уз подршку за вишенастанност и мерење употребе, чиме се отклања потреба за одржавањем засебних инстанци за различите механизме. Подржава непречено повећање обима и привремено обустављање милиона неактивних веза.

Поред рада као самостална примарна база података, AnyDB се може директно монтирати и као реплика постојеће примарне базе PostgreSQL (PG) или Valkey (Redis) ради ванлокалне резервне копије, растерећења за аналитичке упите само за читање и инкременталне миграције. Одговарајуће могућности за MariaDB и Oracle и даље су предвиђене планом развоја.

## Подршка протокола

PostgreSQL и Valkey су подразумевано омогућени на серверу и могу се по потреби уклонити помоћу Cargo ознака функција. MariaDB и Oracle нису део подразумеваног скупа функција и морају се експлицитно омогућити. Сваки протокол ослушкује на сопственом порту и издваја свој одређени опсег података префиксима простора кључева, што једној инстанци омогућава да без међусобног ометања пружа више радних простора.

- PostgreSQL (`pg`, подразумевано омогућен, подразумевани порт `5432`): протокол PostgreSQL 19 и двосмерна логичка репликација заснована на `pgoutput`.
- Valkey (`valkey`, подразумевано омогућен, подразумевани порт `6379`): протокол Valkey 9.2 (подразумевано RESP2, надграђен на RESP3 помоћу `HELLO 3`), Lua 5.1/функције (подразумевано RESP2, RESP3 омогућен помоћу `setresp(3)`) и репликација `PSYNC2`/AOF.
- MariaDB (`mariadb`, подразумевано онемогућен, у плану, подразумевани порт `3306`): протокол MariaDB 13.2 и двосмерна репликација Binlog.
- Oracle (`oracle`, подразумевано онемогућен, у плану, подразумевани порт `1521`): семантика заснована на [IvorySQL](https://github.com/IvorySQL/IvorySQL), протокол TNS и токови логичких промена.

Крај-до-крај регресиони тестови који покривају компатибилност са основним токовима рада апликација отвореног кода и алата за управљање; погледајте [compat](https://atomgit.com/anydb/compat) за детаље.

## Репликација и резервна копија на удаљеној локацији

Прихватањем изворних репликационих токова сваког протокола, AnyDB може да синхронизује податке као реплика без измене постојећих примарних база података или кода апликације:

- Резервна копија за опоравак од катастрофа између податачних центара: Претплатите се на промене на узводним примарним базама података у различитим податачним центрима и трајно их чувајте у унификованој хранилици кључ–вредност.
- Издвајање оптерећења за читање-само и извештавање: Обрађујте пословне упите само за читање, извоз статистике и преузимање резервних копија како бисте смањили оптерећење изворне примарне базе.
- Спречавање двосмерних циклуса и фазна замена: Користите идентификаторе порекла трансакција за спречавање репликационих циклуса, уз подршку за поређење двоструког уписа и пробне замене током миграције.

## Мултитенантност и управљање

- Изолација организација и база података: Подржава организационе идентификаторе типа `u64` и идентификаторе база података типа `u64`. Неактивна организација троши приближно 1 KB метаподатака и не додељује посебне нити ни арене.
- Распоређивање веза и дехидратација стања: Везивање за појединачно језгро и мрежне петље догађаја без брава реализоване су преко [hio](https://crates.io/crates/hio). Стање неактивних веза може се дехидратовати и суспендовати како би основни ниво меморије остао у разумним границама.
- Управљање временом чекања на четири нивоа: Најмања вредност различита од нуле међу нивоима организације, базе података, корисника и сесије служи као горња граница времена чекања, намећући јединствено ограничење спорим упитима и дуготрајним трансакцијама.
- Мерење употребе и расподела трошкова: Употреба за читање/упис, рачунање и складиштење прати се у реалном времену по организацији, бази података и кориснику, што олакшава системе наплате за више организација.

## Ултравелики контејнери и сегментација кинеских речи

- Складиштење контејнера на скали од стотина милиона: Контејнери Hash, Set, ZSet, List, Stream и Bitmap у Valkey-ју (Redis) разлажу се на верзионисане поткључеве и чувају у хранилишту кључ–вредност. Велики контејнери бришу се променом верзије у комбинацији са асинхроним чишћењем у позадини, док се буђења блокираних редова покрећу токовима промена и међујезгарним обавештењима.
- Сегментација кинеских речи и пунотекстовна претрага: И SQL пунотекстовна претрага и Valkey Search користе [mcut](https://crates.io/crates/mcut) за сегментацију кинеских речи и [lexf](https://crates.io/crates/lexf) за лематизацију ради изградње обрнутих индекса.

## План развоја: MariaDB и Oracle

Обим испоруке за кориснике у овој фази обухвата PostgreSQL, Valkey и заједничку инфраструктуру. Протоколи, дијалекти, системски прикази, репликација и компатибилни тестни пакети за MariaDB и Oracle остају у кодној бази и регресионим тестним праговима, али нису укључени у подразумевану дистрибуцију:

- Подразумеване Cargo функције за `app/srv` и `app/embed` обухватају само `pg`, `valkey`, `builtin_all` и `pg_abi`; за изградњу MariaDB-а или Oracle-а потребно је експлицитно омогућити функцију `mariadb` или `oracle`.
- Конфигурације за контејнере и локални развој подразумевано постављају `mariadb.enabled` и `oracle.enabled` на `false`; посвећени интеграциони профили могу их поново омогућити.
- Повезане картице задатака налазе се у `issue/next/`, груписане по категоријама попут компатибилних тестних пакета, администрације, репликације, апликација из екосистема и перформанси. На тренутној главној грани нису им додељене паралелне развојне линије.
- `./test.sh` и `./sh/clippy.sh` и даље користе `--all-features`, па постојећи тестови за оба покретача остају као регресиони тестни прагови, а не као тренутни критеријуми прихватања.

Да би се поново омогућили, прво морају бити завршени P0/P1 елементи задатака за PostgreSQL, Valkey и заједничку инфраструктуру, мора бити обезбеђен бар један репродуцибилан пут прихватања у стварној апликацији и мора бити потврђено да се неће поново надмевати за заједничке извршиваче или протоколске путеве.

## Структура модула

- `core/`: Протоколно независни примитивни типови, аритметичко кодирање, серијализација кортежа, инфраструктура за претрагу текста и векторизована евалуација израза.
- `net/`: Заједнички мрежни примитиви и склапање слушалица преко протокола.
- `kv/`: Уједињени интерфејс за складиштење (`spi`), компактни формати, локални LSM покретач, MVCC трансакције, рутовање према шардовима, RPC и асинхрона компресија.
- `engine/`: Метаподаци каталога, AutoID, индекси, трансакционо складиштење, DDL уживо, партиционисање, претрага текста, директоријум организације, мерење употребе и хватање промена података.
- `sql/`: SQL дијалекти, посредна репрезентација, оптимизација планова, извршилац, виртуелна машина и окидачи.
- `db/pg/`: PostgreSQL протокол, парсирање, везивање, мрежни приступ, покретач, системски прикази и логичка репликација.
- `db/valkey/`: Valkey протокол, складиштење, сервер, репликација, редови, Lua, JSON и претрага.
- `db/mariadb/`, `db/oracle/`: Протоколи и имплементације MariaDB и Oracle који су на развојној мапи.
- `plugin/`: Уграђени додаци и адаптери компатибилни са PG C ABI-јем.
- `app/`: Уграђено време извршавања, сервисни демонови, интерфејси за управљање и алатке за командну линију.
- Testni stubovi i pomoćna razvojna runtime okruženja.
- Ključni test slučajevi za procenu kompatibilnosti i end-to-end verifikaciju.

## Brzi početak sa kontejnerima

Klonirajte samostalni [AnyDB repozitorijum za deplojovanje kontejnera](https://github.com/anydb-run/docker) kako biste jednom komandom podigli lokalno razvojno okruženje sa jednim čvorom ili ugrađenom konzolom:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalna usluga sa jednim čvorom (podaci se čuvaju u ./data/anydb)
./up.js

# Ili pokrenite lokalno razvojno okruženje jednim klikom, koje uključuje konzole pgAdmin 4, phpMyAdmin i DbGate bez unošenja lozinke
./dev.js
```

Za mreže u kontinentalnoj Kini možete umesto toga koristiti AtomGit adresu `https://atomgit.com/anydb/docker.git`; za više informacija o opcijama konfiguracije i parametrima pogledajte [docker](https://atomgit.com/anydb/docker).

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

Pokrenite `./test.sh` u glavnom direktorijumu repozitorijuma da biste omogućili sve funkcije, izvršili redovne testove i saželi neuspehe. Tokom razvoja koristite `-p` za odabir paketa i `--test` za odabir grupa testova, čime se izbegava kompajliranje nepovezanih testova. Na kraj možete dodati deo naziva test slučaja.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Test slučajevi Valkeyja za dozvole, komande, mrežu, pipeline i skladištenje nalaze se u direktorijumima `access`, `command`, `network`, `pipeline` i `storage`. Nove test slučajeve postavite u odgovarajući direktorijum i registrujte modul u `main.rs`. Testovi kojima je potreban nezavisan globalni alokator moraju se kompajlirati zasebno.

Interfejs za upravljanje ima sopstveni radni prostor; pokrenite `./app/admin/test.sh` da biste proverili lokalne dozvole i čitanje/upisivanje podataka o korišćenju. Dodavanje `--all` takođe proverava stvarno kreiranje baze podataka, računske grupe i tokove merenja, ali prvo morate da izgradite `anydbd`.

### Konfiguracija

Конфигурационе датотеке користе формат [NestedText](https://nestedtext.org/) и парсира их [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: Prefiks prostora ključeva zajednički za sve mehanizme.
- `node_id`: Globalno jedinstveni identifikator čvora.
- `auto_create_keyspace`: Da li se prostor ključeva automatski kreira ako ne postoji.
- `worker_core_cnt`: Broj radnih jezgara. Sistem automatski dodeljuje dodatno infrastrukturno jezgro za CDC i GC.
- `admin_listen`: Adresa za preslušavanje interfejsa za upravljanje i metrike praćenja.
- `default_org_timeout`: Podrazumevani vremenski limit za novoosnovane organizacije, u milisekundama (`0` znači neograničeno).
- `tls_mode`: Režim bezbednosti transporta; podržani su `disabled`, `allow` i `require`, pri čemu poslednja dva zahtevaju da budu podeseni i `tls_cert` i `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Nezavisne konfiguracione sekcije za svaki mehanizam; `enabled` kontroliše da li je listener omogućen, a `plain_listen` podesava adresu za nešifrovanu komunikaciju.
- `valkey.inline_value_max_byte`: Maksimalna veličina za ugradnju vrednosti direktno; vrednosti koje premašuju ovaj limit prate putanju za deljenje na delove.

## Prekompilirana izdanja i izgradnje za više platformi

Kada se pošalje oznaka `pg-v*`, radni tok istovremeno gradi pakete izdanja za šest ciljeva na Linux, macOS i Windows (MSVC) sistemima, unutar Linux kontejnera (`anydb.pg-<os>-<arch>.tar.zst` i `SHA256SUMS.txt`), i objavljuje ih na GitHub Releases.

Lokalna probna izgradnja, provera i proces objavljivanja jednim klikom:

```bash
# Krstno kompajliranje i provera svih ciljeva lokalno pomoću Dockera (podrazumevano koristi ogledalo iz ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Pregled ili izvršavanje objavljivanja jednim klikom (ažuriranje VERSION, commit, tag i slanje na GitHub putem SSH-a)
./dist.js --dry-run
./dist.js
```

Za slojevite promenljive okruženja (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), zakazana ažuriranja slika i dokumentaciju skripti radnog toka, pogledajte [Objavljivanje za više platformi i kontinuirana integracija](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Za rezultate testiranja opterećenja i poređenja performansi, pogledajte [bench](https://atomgit.com/anydb/bench).
