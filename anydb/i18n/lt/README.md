<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lt/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lt/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lt/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lt/mobile.24.svg" width="100%" alt="Spustelėkite, kad išbandytumėte AnyDB daugiaprotokolinę paskirstytą duomenų bazę" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB yra visiškai Rust kalba parašyta pasidalinta daugiaprotoholinė duomenų bazė. Ji remiasi [TiKV](https://github.com/tikv/tikv) raktų

Ji integruoja kelis protokolus į vientisą pasidalinto saugojimo, daugiabučio ir vartojimo apskaitos pagrindą, nereikėjant prižiūrėti atskirus klasterius skirtingiems varikliams. Palaiko sklandų horizontalų mastelį, išplečiamą iki dešimčių milijonų mato, ir geba išlaikyti milijonus laisvų jungčių.

Be to, kad veiktų kaip nepriklausoma pagrindinė duomenų bazė, AnyDB galima tiesiogiai prijungti kaip esamos PostgreSQL (PG) arba Valkey (Redis) pagrindinės duomenų bazės kopiją, skirtą nuotolinei atsarginei kopijai, skaitymo analizės perkėlimui ir inkrementinei migracijai. Panašios MariaDB ir Oracle galimybės vis dar yra kelių plane.

## Protokolų palaikymas

PostgreSQL ir Valkey pagal nutylėjimą įgalinti serverio pusėje, o pagal poreikį galima supaprastinti per Cargo bruožų ženkliukus. MariaDB ir Oracle nepriklauso numatytajam bruožų rinkiniui, todėl jas reikia aktyviai įgalinti. Kiekvienas protokolas klauso atskiro prieigos numerio, o konfigūruojamais priešdėliais izoliuojamos jų skirtos raktų erdvės, todėl vienas TiKV klasteris gali apti kelis AnyDB mazgus vienas kito netrukdomas.

| Protokolas | Numatytoji prieiga | Bruožo ženkliukas | Numatytoji būsena | Suderinamumo ir kopijavimo apimtis |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Įgalinta | PostgreSQL 19 protoklas ir `pgoutput` pagrįdas dvikryptis loginis kopijavimas |
| Valkey(Redis) | `6379` | `valkey` | Įgalinta | Valkey 9.2 protoklas (numatyta RESP2, `HELLO 3` perkelia į RESP3), Lua 5.1/funkcijos (numatyta RESP2, `setresp(3)` įgalina RESP3) ir `PSYNC2`/AOF kopijavimas |
| MariaDB(MySQL) | `3306` | `mariadb` | Išjungta, kelių plane | MariaDB 13.2 protoklas ir dvikryptis Binlog kopijavimas |
| Oracle(IvorySQL) | `1521` | `oracle` | Išjungta, kelių plane | [IvorySQL](https://github.com/IvorySQL/IvorySQL) pagrįsta semantika, TNS protokolas ir loginis keitimosi srautas |

Gala į galą regresiniai testai, apimantys atviro kodo programų ir administravimo įrankių pagrindinių darbo eigų suderinamumą, žr. [compat](https://atomgit.com/anydb/compat).

## Kopijos ir nuotolinės atsarginės kopijos

Per kiekvieno protokolo natūralius kopijavimo srautus AnyDB geba sinchronizuoti duomenis kopijos būdu, nepakeičiant esamų pagrindinių duomenų bazių ar programų kodo:

- Nuotolinė nelaimės atvejo atsarginė kopija: prenumeruoti pagrindinių duomenų bazių pokyčius tarp duomenų centrų ir juos centralizuotai išsaugoti tame pačiame TiKV klasterio.
- Skaitymo ir ataskaitų apkrovos perkėlimas: apdoroti skaitymo užklausas, statistikos eksportą ir atsarginių kopijų atsiėmimą, sumažinant pagrindinės duomenų bazės apkrovą.
- Dvikrypsčio cirklo prevencija ir etapus briaunamas perjungimas: naudojant transakčių šaltinio identifikatorius išvengiama kopijavimo ciklų, palaikant dvigubo rašymo palyginimą ir perjungimo simuliaciją migracijos metu.

## Daugiabutystė ir valdymas

- Organizacijų ir duomenų bazių izoliacija: palaikomi `u64` organizacijos identifikatoriai ir `u64` duomenų bazės identifikatoriai. Laisva organizacija suvartoja tik apie 1 KB metaduomenų, nepriskiriant skirsčių gijų ar tuščių Regionų.
- Jungčių planavimas ir būsenos dehidratacija: naudojant [hio](https://crates.io/crates/hio) įgyvendintas šerdies ryšys ir be užrakinimo tinklo įvykių ciklas. Laisvų jungčių būseną galima dehidratuoti ir sustabdyti, kontroliuojant atminties bazinį lygį.
- Keturių lygmenų laikymo baigimo valdymas: minimali nulinė vertė organizacijos, duomenų bazės, vartotojo ir sesijos lygmenyse taikoma kaip laikymo baigimo riba, vienodai ribojant lėtas užklausas ir ilgas transakcijas.
- Vartojimo apskaita ir kaštų paskirstymas: realiuoju laiku skaičiuojami skaitymo-rašymo, skaičiavimo ir saugojimo vartojimai pagal organizaciją, duomenų bazę ir vartotoją, palengvinant daugelio organizacijų apskaitos sistemą.

## Didelio mastelio konteineriai ir kinų kalbos žodžių skaidymas

- Šimtų milijonų mato konteinerių saugojimas: Valkey (Redis) Hash, Set, ZSet, List, Stream ir Bitmap konteineriai skaidomi į su versija pažymėtus pakopinius raktus ir saugomi TiKV. Dideli konteineriai pašalinami versijų perjungimu, derinant su asinchroniniu foniniu valymu, o blokuojančių eilių pažadinimas varomas keitimosi srautais ir branduolio tarpiu pranešimais.
- Kinų kalbos žodžių skaidymas ir pilno teksto paieška: SQL pilno teksto paieška ir Valkey Search naudoja [mcut](https://crates.io/crates/mcut) kinų kalbos žodžių skaidymui, o [lexf](https://crates.io/crates/lexf) – žodžių formų normalizavimui atvirkštiniam indeksui kurti.

## Kelių planas: MariaDB ir Oracle

Šio etapo vartotojams skirta tiekimo apimtis apima PostgreSQL, Valkey ir bendrąsias komponentes. MariaDB ir Oracle protokolai, tarmės, sistemos vaizdai, kopijavimas ir suderinamumo rinkiniai vis dar išsaugoti kodinėje bazėje ir regresinių testų vartuose, bet neįtraukiami numatytosios versijos:

- `app/srv` ir `app/embed` numatyti Cargo bruožai apima tik `pg`, `valkey`, `builtin_all` ir `pg_abi`; norint sukurti MariaDB ar Oracle, reikia aktyviai įgalinti `mariadb` ar `oracle` bruožus.
- Konteinerių ir vietos plėtros konfigūracija pagal nutylėjimą `mariadb.enabled` ir `oracle.enabled` nustato `false`; specialios integracijos konfigūracijos gali jas iš naujo įgalinti.
- Su susijusios užduoties kortelės yra `issue/next/` kataloge, grupuojamos pagal suderinamumo rinkinių, administravimo, kopijavimo, ekosistemos programų ir našumo kategorijas. Dabartinis pagrindinis keliais dar jiems nepriskirtas lygiagretus plėtros kanalas.
- `./test.sh` ir `./sh/clippy.sh` vis dar naudoja `--all-features`, todėl egzistuojantys abiejų variklių testai vis dar veikia kaip regresinių testų vartai, o ne kaip dabartinis priėmimo tikslas.

Jei norite jas iš naujo įgalinti, pirmiausia būtina užbaigti PostgreSQL, Valkey ir bendrųjų komponentų P0/P1 per daug užduočių, pateikti bent vieną pakartojamą realios programos priėmimo kelią ir patikrinti, ar jos vėl neapims bendro įvykdytojo ar protokolo kelio.

## Modulių struktūra

| Katalogas | Paskirtis |
| --- | --- |
| `core/` | Protokolu nepriklausmi tipai, rėjų kodavimas ir dekodavimas, aritmetinis kodavimas, tuplių serializavimas, pilno teksto bazinė struktūra ir vektorinių reikšmių išraiškų vertinimas |
| `net/` | Tarprotekoliai bendri tinklo pirmininkai ir klausytojų surinkimas |
| `kv/` | TiKV gRPC perdavimo sluoksnis, koprocessoriai, srauto valdymas, Keyspace rankenėlės ir transakcijų koordinavimas |
| `engine/` | Katalogo metaduomenys, AutoID, indeksai, transakcijų saugykla, online DDL, skilniavimas, pilno teksto paieška, organizacijų katalogas, vartojimo apskaita ir keitimų užfiksavimas |
| `sql/` | SQL dialektai, tarpinis atstovavimas, planų optimizavimas, vykdytojas, virtualioji mašina ir trigeriai |
| `db/pg/` | PostgreSQL protokolas, analizė, susiejimas, prieiga tinklu, variklis, sistemos vaizdai ir loginė replikacija |
| `db/valkey/` | Valkey protokolas, saugykla, serveris, replikacija, eilutės, Lua, JSON ir paieška |
| `db/mariadb/`、`db/oracle/` | MariaDB ir Oracle protokolai bei jų įgyvendinimai pagal plėtros planą |
| `plugin/` | Įskiepyti plėtiniai ir su PG C ABI suderinami adapteriai |
| `app/` | Įterptinė vykdomoji aplinka, paslaugos demonas, valdymo sąsaja ir komandinės eilutės įrankiai |
| `dev/` | Testiniai pakaitalai ir plėtrai skirta pagalbinė vykdomoji aplinka |
| `tests/` | Pagrindinio suderinamumo vertinimo ir galas į galą patvirtinimo testavimo atvejai |

## Greita pradžia naudojant konteinerius

Nukopijuokite atskirą [AnyDB konteinerio diegimo saugyklą](https://github.com/anydb-run/docker), kad vienu komandu paleistumėte demonstracinį klasterį arba vietinę plėtros aplinką su integruota valdymo konsole:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalus pagrindinis klasteris (duomenys išsaugomi prisegtuose kataloguose ./data/pd ir ./data/tikv)
./up.js

# Arba paleiskite vienu komandu vietinę plėtros aplinką, kurioje yra pgAdmin 4 ir phpMyAdmin konsolės be slaptažodžio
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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: visų variklių bendras API v2 raktų erdvės priešdėlis.
- `node_id`: globaliai unikalus skaičiavimo mazgo numeris.
- `auto_create_keyspace`: nurodo, ar raktų erdvė, kurios nėra, bus automatiškai sukurta per PD.
- `worker_core_cnt`: darbinių branduolių skaičius. Sistema automatiškai išskirs dar vieną infrastruktūros branduolį CDC ir GC.
- `admin_listen`: administravimo sąsajos ir stebėjimo rodiklių klausymosi adresas.
- `default_org_timeout`: naujai sukurtos organizacijos numatyto laukimo pabaigos šablono reikšmė, matuojama milisekundėmis (`0` – be apribojimo).
- `tls_mode`: perdavimo saugumo režimas; palaikomi `disabled`, `allow` ir `require`, o pastaruosius du reikia konfigūruoti kartu su `tls_cert` ir `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: kiekvieno variklio nepriklausomos konfigūracijos sekcijos; `enabled` valdo klausymosi perjungimą, o `plain_listen` nustato nešifruoto klausymosi adresą.
- `valkey.inline_value_max_byte`: didžiausias vertės dydis įterptame saugojime; viršijus jį, vertė perkeliama į fragmentuotąjį kelią.
- `tikv.pd_endpoint_li`: kableliais atskirtas PD mazgų adresų sąrašas.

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
