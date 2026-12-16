# AnyDB

AnyDB yra paskirstyta, daugiaprotokolinė duomenų bazė, visiškai parašyta Rust kalba. Kuriama remiantis [TiKV](https://github.com/tikv/tikv) raktų ir reikšmių saugykla bei be užraktų veikiančiu kiekvieno branduolio planavimu, ji šiuo metu pagrindinėje linijoje siūlo PostgreSQL (PG) ir Valkey (Redis), tuo pačiu nuolat stiprindama bendrą organizacijos, katalogo, transakcijų, indeksų ir šiukšlių surinkimo pagrindą. MariaDB (MySQL) ir Oracle (IvorySQL) išlaiko savo implementacijas bei testus, tačiau pagal nutylėjimą yra išjungti ir perkelti į kelio žemėlapį.

Ji sujungia kelis protokolus į vieną paskirstytos saugyklos, daugiabūvio aptarnavimo ir matavimo pagrindą, panaikindama poreikį palaikyti atskirus klasterius skirtingiems varikliams. Ji taip pat palaiko sklandų horizontalų mastelio didinimą iki dešimčių milijonų apimties ir gali priimti milijonus neaktyvių ryšių.

Be veikimo kaip savarankiška pagrindinė duomenų bazė, AnyDB gali būti tiesiogiai prijungta kaip esamos pagrindinės PostgreSQL (PG) arba Valkey (Redis) duomenų bazės replika nuotakinei atsarginei kopijai, skaitymo tik analizės naštos perkėlimui ir padidintai migracijai. Tos pačios MariaDB ir Oracle galimybės tebėra kelio žemėlapyje.

## Protokolų palaikymas

PostgreSQL ir Valkey serveryje pagal nutylėjimą yra įjungti ir gali būti pasirinktinai sumažinti naudojant Cargo funkcijų žymas. MariaDB ir Oracle nėra numatytosios funkcijų rinkinio dalis ir reikalauja aiškaus pasirinkimo. Kiekvienas protoklas klausosi atskirame uoste ir izoliuoja savo raktų erdvę naudojant konfigūruojamą prefiksą, leidžiantis vienam TiKV klasteriui priimti kelias AnyDB instancijas be tarpusavio trukdžių.

| Protoklas | Numatytasis uostas | Funkcijų žyma | Numatytoji būsena | Suderinamumas ir replikacijos apimtis |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Įjungta | PostgreSQL 19 protoklas ir dvikryptė loginė replikacija per `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Įjungta | Valkey 9.2 protoklas (numatytasis RESP2, RESP3 įmanoma pakelti per `HELLO 3`), Lua 5.1/Funkcijos (numatytasis RESP2, RESP3 įjungta per `setresp(3)`), taip pat `PSYNC2`/AOF replikacija |
| MariaDB(MySQL) | `3306` | `mariadb` | Išjungta, kelio žemėlapis | MariaDB 11.8 protoklas ir dvikryptė Binlog replikacija |
| Oracle(IvorySQL) | `1521` | `oracle` | Išjungta, kelio žemėlapis | Semantika grindžiama [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS protokolu ir loginiais pokyčių srautais |

Visuminiai regresiniai testai, apimantys pagrindinio darbo srauto suderinamumą su atvirojo kodo programomis ir administravimo įrankiais, prieinami [compat](https://atomgit.com/anydb/compat).

## Replikos ir nuotakinė atsarginė kopija

Įsisavinant kiekvieno protokolo natūralų replikacijos srautą, AnyDB gali sinchronizuoti duomenis kaip replika, nemodifikuodama esamų pirminių duomenų bazių ar programinės įrangos kodo:

- Atokioje vietoje vykdoma avarinio atkūrimo atsarginė kopija: prenumeruokite pokyčius iš pirminės duomenų bazės kitame duomenų centre ir centralizuotai juos išsaugokite tame pačiame TiKV klasteryje.
- Tik skaitymo ir ataskaitų našumo atidavimas: apdorokite tik skaitymo verslo užklausas, statistinės informacijos eksportus ir atsarginių kopijų siuntimą, kad sumažintumėte pirminės duomenų bazės apkrovą.
- Abipusės kilpos prevencija ir etapinis perjungimas: naudokite transakcijų kilmės identifikatorius replikacijos kilpų prevencijai, taip pat palaikykite dvigubo rašymo palyginimus ir perjungimo bandymus migracijos metu.

## Daugiabūvis aptarnavimas ir valdymas

- Organizacijų ir duomenų bazių izoliacija: palaiko `u64` organizacijų identifikatorius ir `u64` duomenų bazių identifikatorius. Neaktyvi organizacija sunaudoja tik apie 1 KB metaduomenų, jai neskiriami atskiri gijos ar tuščios sritys.
- Sujungimų planavimas ir dehidratacija: įgyvendina kiekvieno branduolio fiksavimą ir be užraktų veikiančius tinklo įvykių ciklus, naudodama [hio](https://crates.io/crates/hio). Neaktyvių jungčių būseną galima dehidratuoti ir laikinai sustabdyti, kad būtų išlaikytas mažas atminties lygis.
- Keturių lygių laiko limitų valdymas: mažiausia nulinė reikšmė organizacijos, duomenų bazės, naudotojo ir sesijos lygiais naudojama kaip laiko limito riba, užtikrinant vienodas lėtų užklausų ir ilgai vykstančių transakcijų apribojimus.
- Naudojimo apskaita ir sąnaudų paskirstymas: pateikia realaus laiko statistiką apie skaitymus ir rašymus, skaičiavimo bei saugojimo naudojimą pagal organizaciją, duomenų bazę ir naudotoją, todėl lengva sukurti kelių organizacijų apskaitos sistemą.

## Milžiniško masto konteineriai ir kiniškų žodžių skaidymas

- Šimtų milijonų konteinerių saugojimas: Valkey (Redis) Hash, Set, ZSet, List, Stream ir Bitmap konteineriai suskaidomi į versijinius subraktus ir saugomi TiKV. Dideli konteineriai šalinami keičiant versijas kartu su asinchroniniu foniniu valymu, o blokuojančių eilių pažadinimus inicijuoja pokyčių srautai ir tarpbranduoliniai pranešimai.
- Kiniškų žodžių skaidymas ir visateisė paieška: tiek SQL visateisė paieška, tiek Valkey Search naudoja [mcut](https://crates.io/crates/mcut) kiniškų žodžių skaidymui ir [lexf](https://crates.io/crates/lexf) žodžių formų normalizavimui, kad sukurtų atvirkštinius indeksus.

## Plėtros planas: MariaDB ir Oracle

Šio etapo vartotojams matomas pristatymo apimties ratas apima PostgreSQL, Valkey ir bendrąją bazę. MariaDB ir Oracle protokolų, kalbų, sistemos vaizdų, replikacijos bei suderinamumo komplektai lieka saugykloje ir regresijos kontrolės taške, tačiau jie nėra standartinės distribucijos dalis:

- Standartinės `app/srv` ir `app/embed` Cargo funkcijos apima tik `pg`, `valkey`, `builtin_all` ir `pg_abi`; norint sukurti MariaDB ar Oracle, reikia aiškiai nurodyti `mariadb` arba `oracle` funkciją.
- Konteinerių ir vietinės kūrimo konfigūracijose `mariadb.enabled` ir `oracle.enabled` pagal numatymą yra `false`; specializuotos integracijos konfigūracijos jas gali vėl įjungti.
- Jų užduočių kortelės yra kataloge `issue/next/`, sugrupuotos pagal suderinamumo komplektus, administravimą, replikaciją, ekosistemos programas ir našumą. Dabartinė pagrindinė šaka jiems neskiria lygiagrečių eilių.
- `./test.sh` ir `./sh/clippy.sh` toliau naudoja `--all-features`, todėl esami abiejų variklių testai išlieka regresijos kontrolės tašku, o ne dabartiniu priėmimo tikslu.

Norint juos vėl įjungti, reikia išvalyti PostgreSQL, Valkey ir bendrosios bazės P0/P1 užduočių eilę, pateikti bent vieną atkuriamą realios programos priėmimo kelią ir patvirtinti, kad jie vėl neužims bendrų vykdytojų ar protokolų kelių.

## Modulių struktūra

| Katalogas | Atsakomybės |
| --- | --- |
| `core/` | Protokolo atžvilgiu universalūs tipai, aritmetinis kodavimas, tuplių serializavimas ir vektorizuotas išraiškų vertinimas |
| `codec/` | Dvinario kodavimo ir kodo generavimo įrankiai |
| `kv/` | TiKV gRPC transporto sluoksnis, srauto valdymas, raktų erdvių tvarkikliai ir transakcijų koordinavimas |
| `engine/` | Katalogo metaduomenys, AutoID, indeksai, transakcinė saugykla, internetinis DDL, skaidymas ir visatekstinė paieška |
| `pg/` | PostgreSQL laidų protokolas, tinklo įėjimas, SPI, loginė replikacija ir serveris |
| `sql/` | SQL sintaksės analizė, optimizatorius, vykdymo plano generavimas, sistemos vaizdai, procedūrinės kalbos ir trigeriai |
| `plugin/` | Įterpti plėtiniai ir PG C ABI suderinamumo adapteriai |
| `app/` | Įterptasis vykdomasis laikas, paslaugų demonas ir komandų eilutės įrankiai |
| `tests/` | Pagrindiniai suderinamumo vertinimai ir galinių taškų validavimo testų atvejai |

## Greita pradžia naudojant konteinerius

Nukopijuokite atskirą [AnyDB konteinerių diegimo saugyklą](https://github.com/anydb-run/docker), kad vienu spustelėjimu paleistumėte demonstracinį klasterį arba vietinę kūrimo aplinką su integruota konsole:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalus pagrindinis klasteris (duomenų išsaugojimas sumontuotas ./data/pd ir ./data/tikv)
./up.js

# Arba paleiskite vieno paspaudimo vietinę kūrimo aplinką su beparole pgAdmin 4 ir phpMyAdmin konsole
./dev.js
```

Jei naudojate tinklus žemyninėje Kinijoje, vietoj to galite naudoti „AtomGit" URL `https://atomgit.com/anydb/docker.git`; daugiau informacijos apie konfigūracijos parinktis ir parametrus rasite čia: [docker](https://atomgit.com/anydb/docker).

## Kūrimas ir paleidimas

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfigūracijos failai naudoja [NestedText](https://nestedtext.org/) formatą ir juos analizuoja [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 raktų erdvės pavadinimas.
- `auto_create_keyspace`: nurodo, ar automatiškai sukurti raktų erdvę per PD, jei jos nėra.
- `worker_core_cnt`: darbuotojų branduolių skaičius. Vienas papildomas infrastruktūros branduolis automatiškai skiriamas CDC ir GC.
- `plain_listen`: nešifruotų paslaugų klausymosi adresas.
- `admin_listen`: administravimo sąsajos ir stebėsenos rodiklių klausymosi adresas.
- `default_org_timeout`: numatytasis laukimo termino šablonas naujai sukurtoms organizacijoms, milisekundėmis (`0` reiškia, kad apribojimas netaikomas).
- `tls_mode`: transporto saugumo režimas; palaiko `disabled`, `allow` ir `require`.
- `tikv.pd_endpoint_li`: kableliais atskirtas PD mazgų adresų sąrašas.

Našumo apkrovos testus ir palyginamąsius rezultatus žr. [bench](https://atomgit.com/anydb/bench).
