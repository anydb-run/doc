<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lt/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lt/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lt/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lt/mobile.24.svg" width="100%" alt="Spustelėkite ir išbandykite AnyDB daugiaprotokolinę pasiskirstytą duomenų bazę" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB yra daugiaprotokolinė duomenų bazė, visiškai parašyta Rust kalba, pagrįsta vientisa raktų–reikšmių saugyklos sąsaja, bendrąją vieno branduolio be rakinimo vykdymo aplinka ir vietiniu tankaus saugojimo varikliu.

Ji integruoja kelis protokolas į vientisą saugojimo variklį, daugiatenantinę ir naudojimo matavimo bazę, todėl nereikia prižiūrėti atskirų instancijų skirtingiems varikliams. Palaiko sklandų plėtimąsi ir milijonų laisvų ryšių išvalymą ir pakabimą.

Be to, kad veiktų kaip nepriklausoma pagrindinė duomenų bazė, AnyDB galima tiesiogiai prijungti kaip esamos PostgreSQL (PG) arba Valkey (Redis) pagrindinės duomenų bazės kopiją, skirtą nuotolinei atsarginei kopijai, skaitymo analizės perkėlimui ir inkrementinei migracijai. Panašios MariaDB ir Oracle galimybės vis dar yra kelių plane.

## Protokolų palaikymas

PostgreSQL ir Valkey pagal numatymą įgalinti serverio pusėje; juos galima išpjauti per Cargo funkcijų ženkles. MariaDB ir Oracle nepriklauso numatytajam funkcijų rinkiniui – juos reikia įgalinti atskirai. Kiekvienas protokolas laukia nepriklausome porte, o raktų erdvės priešpriečiais izoliuoja jam priskirtą duomenų intervalą, todėl viena instancija gali priimti kelis darbotinklius be tarpusavio poveikio.

- PostgreSQL (`pg`, numatytoji būsena: įgalinta, numatytasis portas `5432`): PostgreSQL 19 protoklas ir dvikrypčio logiškos replikacijos, pagrįstos `pgoutput`.
- Valkey (`valkey`, numatytoji būsena: įgalinta, numatytasis portas `6379`): Valkey 9.2 protoklas (numatyta RESP2, atnaujinama į RESP3 per `HELLO 3`), Lua 5.1 / funkcijos (numatyta RESP2, RESP3 įgyvendinama per `setresp(3)`) bei `PSYNC2` / AOF replikacija.
- MariaDB (`mariadb`, numatytoji būsena: išjungta, planuose, numatytasis portas `3306`): MariaDB 13.2 protoklas ir dvikryptė Binlog replikacija.
- Oracle (`oracle`, numatytoji būsena: išjungta, planuose, numatytasis portas `1521`): [IvorySQL](https://github.com/IvorySQL/IvorySQL) pagrindu grindžiamas semantika, TNS protoklas ir loginiai pokyčių srautai.

Gala į galą regresiniai testai, apimantys atviro kodo programų ir administravimo įrankių pagrindinių darbo eigų suderinamumą, žr. [compat](https://atomgit.com/anydb/compat).

## Kopijos ir nuotolinės atsarginės kopijos

Per kiekvieno protokolo natūralius kopijavimo srautus AnyDB geba sinchronizuoti duomenis kopijos būdu, nepakeičiant esamų pagrindinių duomenų bazių ar programų kodo:

- Geografinė atsarginė kopija katastrofų atveju: prenumeruojami aukštesnio lygio pirminės duomenų bazės pokyčiai per kelis duomenų centrus ir įrašomi į vientisą raktų–reikšmių saugyklą.
- Skaitymo ir ataskaitų apkrovos perkėlimas: apdoroti skaitymo užklausas, statistikos eksportą ir atsarginių kopijų atsiėmimą, sumažinant pagrindinės duomenų bazės apkrovą.
- Dvikrypsčio cirklo prevencija ir etapus briaunamas perjungimas: naudojant transakčių šaltinio identifikatorius išvengiama kopijavimo ciklų, palaikant dvigubo rašymo palyginimą ir perjungimo simuliaciją migracijos metu.

## Daugiabutystė ir valdymas

- Organizacijų ir duomenų bazių izoliacija: palaikomi `u64` organizacijos identifikatoriai ir `u64` duomenų bazės identifikatoriai. Neveikianti organizacija suvartoja tik apie 1 KB metaduomenų, jai nepriskiriamos išskirtinės gijos ar erdvės.
- Jungčių planavimas ir būsenos dehidratacija: naudojant [hio](https://crates.io/crates/hio) įgyvendintas šerdies ryšys ir be užrakinimo tinklo įvykių ciklas. Laisvų jungčių būseną galima dehidratuoti ir sustabdyti, kontroliuojant atminties bazinį lygį.
- Keturių lygmenų laikymo baigimo valdymas: minimali nulinė vertė organizacijos, duomenų bazės, vartotojo ir sesijos lygmenyse taikoma kaip laikymo baigimo riba, vienodai ribojant lėtas užklausas ir ilgas transakcijas.
- Vartojimo apskaita ir kaštų paskirstymas: realiuoju laiku skaičiuojami skaitymo-rašymo, skaičiavimo ir saugojimo vartojimai pagal organizaciją, duomenų bazę ir vartotoją, palengvinant daugelio organizacijų apskaitos sistemą.

## Didelio mastelio konteineriai ir kinų kalbos žodžių skaidymas

- Šimčių milijonų masto konteinerių saugojimas: „Valkey" („Redis") Hash, Set, ZSet, List, Stream ir Bitmap konteineriai skaidomi į versijuotus po raktus ir įrašomi į raktų–reikšmių saugyklą. Dideliems konteineriams, norint juos pašalinti, naudojamas versijų perjungimas kartu su asinchroniniu fono valymu, o užblokavusių eiliučių pabudinimą valdo pokyčių srautai ir tarpbranduoliniai pranešimai.
- Kinų kalbos žodžių skaidymas ir pilno teksto paieška: SQL pilno teksto paieška ir Valkey Search naudoja [mcut](https://crates.io/crates/mcut) kinų kalbos žodžių skaidymui, o [lexf](https://crates.io/crates/lexf) – žodžių formų normalizavimui atvirkštiniam indeksui kurti.

## Kelių planas: MariaDB ir Oracle

Šio etapo vartotojams skirta tiekimo apimtis apima PostgreSQL, Valkey ir bendrąsias komponentes. MariaDB ir Oracle protokolai, tarmės, sistemos vaizdai, kopijavimas ir suderinamumo rinkiniai vis dar išsaugoti kodinėje bazėje ir regresinių testų vartuose, bet neįtraukiami numatytosios versijos:

- `app/srv` ir `app/embed` numatyti Cargo bruožai apima tik `pg`, `valkey`, `builtin_all` ir `pg_abi`; norint sukurti MariaDB ar Oracle, reikia aktyviai įgalinti `mariadb` ar `oracle` bruožus.
- Konteinerių ir vietos plėtros konfigūracija pagal nutylėjimą `mariadb.enabled` ir `oracle.enabled` nustato `false`; specialios integracijos konfigūracijos gali jas iš naujo įgalinti.
- Su susijusios užduoties kortelės yra `issue/next/` kataloge, grupuojamos pagal suderinamumo rinkinių, administravimo, kopijavimo, ekosistemos programų ir našumo kategorijas. Dabartinis pagrindinis keliais dar jiems nepriskirtas lygiagretus plėtros kanalas.
- `./test.sh` ir `./sh/clippy.sh` vis dar naudoja `--all-features`, todėl egzistuojantys abiejų variklių testai vis dar veikia kaip regresinių testų vartai, o ne kaip dabartinis priėmimo tikslas.

Jei norite jas iš naujo įgalinti, pirmiausia būtina užbaigti PostgreSQL, Valkey ir bendrųjų komponentų P0/P1 per daug užduočių, pateikti bent vieną pakartojamą realios programos priėmimo kelią ir patikrinti, ar jos vėl neapims bendro įvykdytojo ar protokolo kelio.

## Modulių struktūra

- `core/`: protokalu nepriklausomi pagrindiniai tipai, aritmetinis kodavimas, tuplų serializacija, pilno teksto bazinės struktūros ir vektorizuota reiškinių vertinimo funkcija.
- `net/`: tarp protokolų bendri tinklo pirminiai elementai ir laukiklio surinkimas.
- `kv/`: vientisa saugojimo sąsaja (`spi`), kompaktiniai formatai, vietinis LSM variklis, MVCC sandoriai, šonduos maršrutizavimas, RPC ir asinchroninis spaudimas.
- `engine/`: katalogo metaduomenys, AutoID, indeksai, sandorių saugojimas, internetinis DDL, skirstymas, pilno teksto paieška, organizacijų katalogas, naudojimo matavimas ir pokyčių fiksavimas.
- `sql/`: SQL taramos, tarpinis atstovavimas, planų optimizavimas, vykdytojas, virtuali mašina ir trigeriai.
- `db/pg/`: PostgreSQL protoklas, skaidymas, ryšių susiejimas, tinklo prieiga, variklis, sisteminiai vaizdai ir loginė replikacija.
- `db/valkey/`: Valkey protoklas, saugojimas, serveris, replikacija, eilutės, Lua, JSON ir paieška.
- `db/mariadb/`, `db/oracle/`: planuose numatyti MariaDB ir Oracle protokolai bei įgyvendinimai.
- `plugin/`: įterpti išplėtimo pluginai ir su PG C ABI suderinamas adapteris.
- `app/`: įterpta vykdymo aplinka, tarnybos demonas, valdymo sąsaja ir komandinės eilutės įrankiai.
- `dev/`: testo dubliūrai ir pagalbinė plėtote vykdymo aplinka.
- `tests/`: pagrindinio suderinamumo vertinimas ir galūnės–galūnės patikrinimo testų atvejai.

## Greita pradžia naudojant konteinerius

Klonuokite atskirą [AnyDB konteinerių diegimo repositoire](https://github.com/anydb-run/docker) – vienu paspaudimu paleiskite vietinę vieno mazgo ar plėtote aplinką su įterptu konsoliu:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimali vieno mazgo tarnyba (duomenų saugumas prijungiamas į ./data/anydb)
./up.js

# Arba paleidžiama vieno paspaudimo vietinė plėtote aplinka, kurioje yra be slaptažodžio pgAdmin 4, phpMyAdmin ir DbGate konsolės
./dev.js
```

Kinijos žemyninės dalies tinklo naudotojai gali vietoj nurodyto adreso naudoti AtomGit adresą `https://atomgit.com/anydb/docker.git`. Išsamesnės informacijos apie konfigūracijos parinktis ir parametrus rasite [docker](https://atomgit.com/anydb/docker).

## Kompiliavimas ir paleidimas

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Testų paleidimas

Saugyklos šakniniame kataloge paleiskite `./test.sh`, kad būtų įgalintos visos funkcijos, atlikti įprasti testai ir apibendrinti nepavykę testavimo atvejai. Plėtojant naudokite `-p` paketams ir `--test` testavimo grupėms pasirinkti, kad nebūtų kompiliuojami nesusiję testai. Pabaigoje galima pridėti konkretaus testavimo atvejo identifikatoriaus fragmentą.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey prieigos teisių, komandų, tinklo, duomenų srautų ir saugyklos testavimo atvejai yra atitinkamai kataloguose `access`, `command`, `network`, `pipeline` ir `storage`. Naujus testavimo atvejus įterpkite į atitinkamą katalogą ir užregistruokite modulį faile `main.rs`. Testus, kuriems reikia atskiro bendrojo skirstytuvo, kompiliuokite atskirai.

Valdymo sąsaja turi atskirą darbo sritį. Paleiskite `./app/admin/test.sh`, kad patikrintumėte vietines prieigos teises ir duomenų apie naudojimą skaitymą bei rašymą. Pridėjus `--all`, taip pat bus patikrinti tikrojo duomenų bazės atidarymo, skaičiavimo grupių ir apskaitos procesai; prieš tai reikia sukurti `anydbd`.

### Konfigūracija

Konfigūracijos failas yra [NestedText](https://nestedtext.org/) formato ir skaitomas naudojant [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: visoms variklius bendras raktų erdvės priešpriečis.
- `node_id`: visiškai unikalus mazgo numeris.
- `auto_create_keyspace`: ar automatiškai sukurti, kai raktų erdvė neegzistuoja.
- `worker_core_cnt`: darbinių branduolių skaičius. Sistema automatiškai išskirs dar vieną infrastruktūros branduolį CDC ir GC.
- `admin_listen`: administravimo sąsajos ir stebėjimo rodiklių klausymosi adresas.
- `default_org_timeout`: naujai sukurtos organizacijos numatyto laukimo pabaigos šablono reikšmė, matuojama milisekundėmis (`0` – be apribojimo).
- `tls_mode`: perdavimo saugumo režimas; palaikomi `disabled`, `allow` ir `require`, o pastaruosius du reikia konfigūruoti kartu su `tls_cert` ir `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: kiekvieno variklio nepriklausomos konfigūracijos sekcijos; `enabled` valdo klausymosi perjungimą, o `plain_listen` nustato nešifruoto klausymosi adresą.
- `valkey.inline_value_max_byte`: didžiausias vertės dydis įterptame saugojime; viršijus jį, vertė perkeliama į fragmentuotąjį kelią.

## Išankstinis leidimas ir platformų tarpinis kūrimas

Kaskart nurašius `pg-v*` žymą, darbo srautas Linux konteineryje lygiagrečiai sukuria Linux, macOS ir Windows (MSVC) šešių tikslų leidimo paketus (`anydb.pg-<os>-<arch>.tar.zst` ir `SHA256SUMS.txt`) ir paskelbia juos GitHub Releases.

Vietinio bandymo, patikros ir vieno mygtuko leidimo procesas:

```bash
# Vietinis Docker tarpinis kompiliavimas ir visų tikslų patikra (numatytasis vaizdo šaltinis – ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Peržiūra arba vieno mygtuko leidimo vykdymas (atnaujinti VERSION, įkelti pakeitimus, pridėti žymą ir per SSH nusiųsti į GitHub)
./dist.js --dry-run
./dist.js
```

Sluoksniški aplinkos kintamieji (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), periodiniai vaizdo atnaujinimai ir darbo srauto scenarijų aprašymas žr. [Platformų tarpinis leidimas ir nuolatinė integracija](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Dėl našumo apkrovos testavimo ir palyginimo rezultatų žr. [bench](https://atomgit.com/anydb/bench).
