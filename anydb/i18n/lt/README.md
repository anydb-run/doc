# AnyDB

AnyDB – grynuoju Rustu parašyta paskirstytoji kelių protokolų duomenų bazė, kurią sukurti padėjo [TiKV](https://github.com/tikv/tikv) raktų–reikšmių saugykla ir kiekvieno branduolio nelockinis tvarkymas. Ji natyviai suderinama su keturiais protokolais: PostgreSQL (PG), MariaDB (MySQL), Oracle (IvorySQL) ir Valkey (Redis).

Ji sujungia kelis protokolus į vieną paskirstytąją saugyklą, daugiabučių ir apskaitos bazę, todėl nereikia atskirai prižiūrėti klasterių skirtingiems varikliams. Kartu palaikomas sklandus horizontalus mastelis iki dešimčių milijonų objektų ir milijonų neaktyvių ryšių priegloba.

Be veikimo kaip savarankiška pagrindinė duomenų bazė, AnyDB taip pat gali būti prijungta kaip esamų PostgreSQL (PG), MariaDB (MySQL), Oracle ar Valkey (Redis) pagrindinių duomenų bazių pakaitinė kopija – nuotikinei atsarginei kopijai, tik skaitymo analizės apkrovos atskyrimui ir laipsniškam migravimui.

## Protokolų palaikymas

Serveris pagal numatytuosius nustatymus įjungia visus protokolus, kuriuos galima pasirinktinai apkarpyti naudojant Cargo funkcijų jungiklius. Kiekvienas protokolas klausosi atskiro uosto, o jų Keyspace izoliuojami pagal konfigūruojamą priešdėlę, todėl vienas TiKV klasteris gali prieglobti kelias viena kitai netrukdančias AnyDB instancijas.

| Protokolas | Numatytasis uostas | Funkcijos jungiklis | Suderinamumas ir kopijavimo apimtis |
| --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | PostgreSQL 19 protokolas ir dvikryptė loginė kopija per `pgoutput` |
| MariaDB (MySQL) | `3306` | `mariadb` | MariaDB 11.8 protokolas ir dvikryptė Binlog kopija |
| Oracle (IvorySQL) | `1521` | `oracle` | Remiamasi [IvorySQL](https://github.com/IvorySQL/IvorySQL) semantika, TNS protokolu ir loginių pakeitimų srautu |
| Valkey (Redis) | `6379` | `valkey` | Valkey 9.2 protokolas (numatytasis – RESP2, palaikomas `HELLO 3` atnaujinimas iki RESP3), Lua 5.1/Function (numatytasis – RESP2, palaikomas `setresp(3)` RESP3 įjungimui) ir `PSYNC2`/AOF kopija |

Pagrindinio veikimo suderinamumo bei atvirojo kodo programų ir valdymo įrankių galinių galų regresiniai testai yra kataloge [compat](https://atomgit.com/anydb/compat).

## Pakaitinės kopijos ir nuotikinė atsarginė kopija

Pasitelkiant kiekvieno protokolo natyvius kopijavimo srautus, AnyDB gali sinchronizuoti duomenis kaip pakaitinė kopija, nepakeitus esamų verslo pagrindinių duomenų bazių ir programų kodo:

- Nuotokinė avarinio atkūrimo atsarginė kopija: prenumeruojami viršutinės pagrindinės duomenų bazės pakeitimai kitame duomenų centre ir centralizuotai išsaugomi tame pačiame TiKV klasteryje.
- Tik skaitymo ir ataskaitų apkrovos atskyrimas: priimamos verslo tik skaitymo užklausos, statistikos eksportas ir atsarginių kopijų gavimas, taip sumažinant šaltinio pagrindinės duomenų bazės apkrovą.
- Dvikryptė kilpų apsauga ir laipsniškas perjungimas: naudojant transakcijų šaltinio žymenus išvengiama kilpinės kopijos, o migravimo metu palaikomas dvigubo rašymo palyginimas ir perjungimo manevrai.

## Daugiabutystė ir valdymas

- Daugiabučio ir duomenų bazės izoliacija: palaikomi `u64` lygio daugiabučių ir `u64` lygio duomenų bazių identifikatoriai; neaktyvus daugiabutis užima tik apie 1 KB metaduomenų, jam neskiriama atskira gija ar tuščias Region.
- Ryšių tvarkymas ir išsaugojimas: naudojant [hio](https://crates.io/crates/hio) įgyvendinamas kiekvieno branduolio pririšimas ir nelockinis tinklo įvykių ciklas, o neaktyvių ryšių būsena gali būti išsaugota diske, kad būtų kontroliuojamas minimalus atminties naudojimas.
- Keturio lygio laukimo laiko valdymas: pagal daugiabutį, duomenų bazę, naudotoją ir sesiją imama mažiausia nulinė reikšmė kaip didžiausias laukimo laikas, vienodai ribojant lėtas užklausas ir ilgąsias transakcijas.
- Naudojimo apskaita: realiuoju laiku skaičiuojamas skaitymo, rašymo, skaičiavimo ir saugojimo naudojimas pagal daugiabutį, duomenų bazę ir naudotoją, todėl lengva sukurti daugiabučių apmokestinimo sistemą.

## Didžiulės talpyklos ir kinų kalbos žodžių skaidymas

- Šimto milijonų talpyklų saugojimas: Valkey (Redis) Hash, Set, ZSet, List, Stream ir Bitmap objektai pagal versijinius subraktus skaidomi ir saugomi TiKV. Didelių talpyklų šalinimas atliekamas perjungiant versijas ir vėliau asinchroniškai valant fone, o užblokuotos eilutės pažadinamos per pakeitimų srautus ir branduolių tarpusavio pranešimus.
- Kinų kalbos žodžių skaidymas ir visatekstė paieška: SQL visatekstė paieška ir Valkey paieška bendrai naudoja [mcut](https://crates.io/crates/mcut) kinų kalbos žodžių skaidymą bei [lexf](https://crates.io/crates/lexf) žodžių formų sujungimą, kad sukurtų atvirkštinį indeksą.

## Modulių struktūra

| Katalogas | Paskirtis |
| --- | --- |
| `core/` | Su protokolu nesusiję tipai, aritmetinis kodavimas, tupelių serializavimas ir vektorizuotų išraiškų vertinimas |
| `codec/` | Dvejetainis kodavimas ir kodo generavimo įrankiai |
| `kv/` | TiKV gRPC perdavimo sluoksnis, srauto valdymas, Keyspace rankenos ir transakcijų koordinavimas |
| `engine/` | Katalogo metaduomenys, AutoID, indeksai, transakcijų saugojimas, internetinis DDL, skaidymas ir visatekstė paieška |
| `pg/` | PostgreSQL laidinio protokolas, tinklo prieiga, SPI, loginė kopija ir serveris |
| `sql/` | SQL analizė, optimizatorius, vykdymo planų generavimas, sistemos vaizdai, procedūrinė kalba ir trigeriai |
| `plugin/` | Įdiegti papildymai ir PG C ABI suderinamumo adapteris |
| `app/` | Įterptinė vykdomoji aplinka, paslaugų demonai ir komandų eilutės įrankiai |
| `tests/` | Pagrindinio suderinamumo vertinimai ir galinių galų patikros testai |

## Greitas konteinerio paleidimas

Nukopijuokite nepriklausomą [„AnyDB" konteinerio diegimo saugyklą](https://github.com/anydb-run/docker) ir vienu spustelėjimu išbandykite demonstracinį klasterį arba vietinę kūrimo aplinką su integruota konsole:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimalus demonstracinis klasteris (duomenys išsaugomi aplankuose ./data/pd ir ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# arba vienu spustelėjimu paleiskite vietinę kūrimo aplinką su „pgAdmin" konsole, kuriai nereikia slaptažodžio
cd dev && ./up.js
```

Vietiniame tinkle galite naudoti „AtomGit" adresą `https://atomgit.com/anydb/docker.git`; daugiau informacijos apie konfigūraciją ir parametrus rasite [docker](https://atomgit.com/anydb/docker).

## Kompiliavimas ir paleidimas

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfigūracijos failai naudoja [NestedText](https://nestedtext.org/) formatą (analizuoja [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 Keyspace pavadinimas.
- `auto_create_keyspace`: nurodo, ar trūkstamą Keyspace automatiškai sukurti per PD.
- `worker_core_cnt`: darbiniai branduoliai; papildomai automatiškai priskiriamas 1 infrastruktūros branduolis CDC ir GC funkcijoms.
- `plain_listen`: nešifruoto serverio klausymosi adresas.
- `admin_listen`: valdymo ir stebėsenos rodiklių klausymosi adresas.
- `default_tenant_timeout`: naujai kuriamo daugiabučio numatytasis laukimo laiko šablonas milisekundėmis (`0` reiškia, kad apribojimo nėra).
- `tls_mode`: perdavimo saugumo režimas; palaikomi `disabled`, `allow` ir `require`.
- `tikv.pd_endpoint_li`: kableliais atskirtas PD mazgų adresų sąrašas.

Našumo apkrovos bandymų ir palyginimų rezultatai pateikti kataloge [bench](https://atomgit.com/anydb/bench).
