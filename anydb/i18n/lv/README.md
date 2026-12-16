# AnyDB

AnyDB ir izplatīta, vairāku protokolu datubāze, kas pilnībā rakstīta Rustā. Tā ir izveidota uz [TiKV](https://github.com/tikv/tikv) atslēgu un vērtību glabātavas un bez bloķēšanas kodola līmeņa plānošanas; pašlaik tā piedāvā PostgreSQL (PG) un Valkey (Redis) kā galveno līniju, vienlaikus pastāvīgi stiprinot kopīgo organizācijas, kataloga, darījumu, indeksu un atkritumu savākšanas pamatu. MariaDB (MySQL) un Oracle (IvorySQL) saglabā savas implementācijas un testus, taču pēc noklusējuma ir izslēgti un pārcelti uz attīstības ceļkarti.

Tā apvieno vairākus protokolus vienotā izplatītās glabātavas, daudznomnieku un mērīšanas pamatā, novēršot nepieciešamību uzturēt atsevišķus klasterus dažādiem dzinējiem. Tā arī atbalsta gludu horizontālo mērogošanos līdz desmitiem miljonu apmēram un spēj uzņemt miljoniem gaidīšanas režīma savienojumu.

Papildus tam, ka AnyDB darbojas kā patstāvīga primārā datubāze, to var tieši pievienot kā esošas PostgreSQL (PG) vai Valkey (Redis) primārās datubāzes repliku attālās vietnes dublēšanai, tikai lasāmo analītikas slodzes pārvietošanai un pakāpeniskai migrācijai. Tās pašas iespējas MariaDB un Oracle gadījumā joprojām ir iekļautas attīstības ceļkartē.

## Protokolu atbalsts

PostgreSQL un Valkey serverī pēc noklusējuma ir aktivizēti un var tikt izvēles veidā samazināti, izmantojot Cargo funkciju karogus. MariaDB un Oracle nav iekļauti noklusējuma funkciju kopā un prasa skaidru aktīvu reģistrāciju. Katrs protoklos dzird atsevišķā ostā un izolē savu atslēgu telpu, izmantojot konfigurējamu prefiksu, ļaujot vienam TiKV klasterim uzņemt vairākus AnyDB eksemplārus bez savstarpējiem traucējumiem.

| Protokols | Noklusējuma osta | Funkciju karogs | Noklusējuma stāvoklis | Savietojamības un replikācijas apjoms |
| --- | --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | Aktivizēts | PostgreSQL 19 protokols un divvirzienu loģiskā replikācija caur `pgoutput` |
| Valkey (Redis) | `6379` | `valkey` | Aktivizēts | Valkey 9.2 protokols (RESP2 pēc noklusējuma, ar RESP3 atjauninājumu caur `HELLO 3`), Lua 5.1/Funkcijas (RESP2 pēc noklusējuma, ar RESP3 aktivizāciju caur `setresp(3)`), un `PSYNC2`/AOF replikācija |
| MariaDB (MySQL) | `3306` | `mariadb` | Izslēgts, ceļkartē | MariaDB 11.8 protokols un divvirzienu Binlog replikācija |
| Oracle (IvorySQL) | `1521` | `oracle` | Izslēgts, ceļkartē | Semantika, kas balstīta uz [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS protokols un loģiskās izmaiņu straumes |

Beigu-beigu regresijas testi, kas aptver pamatdarbplūsmas savietojamību ar atvērtā koda lietojumprogrammām un administrēšanas rīkiem, ir pieejami [compat](https://atomgit.com/anydb/compat).

## Replikas un attālās vietnes dublēšana

Uzņemot katra protokola vietējo replikācijas straumi, AnyDB var sinhronizēt datus kā repliku, nemainot esošās primārās datubāzes vai lietojumprogrammu kodu:

- Ārpusvietas katastrofu atjaunošanas dublējumkopija: abonējiet izmaiņas no augšstreama primārās datubāzes starp datu centriem un centralizēti saglabājiet tās tajā pašā TiKV klasterī.
- Lasāmdarba un pārskatu noslodzes novirzīšana: apstrādājiet tikai lasāmus biznesa vaicājumus, statistikas eksportus un dublējumkopiju izvilkumus, lai samazinātu slodzi avota primārajai datubāzei.
- Abpusēju cilpu novēršana un pakāpeniska pārslēgšana: izmantojiet darījumu izcelsmes identifikatorus, lai novērstu replikācijas cilpas, nodrošinot dubultās pierakstīšanas salīdzinājumus un pārslēgšanas izmēģinājumus migrācijas laikā.

## Daudzīrniecība un pārvaldība

- Organizāciju un datubāžu izolācija: atbalsta `u64` organizāciju identifikatorus un `u64` datubāžu identifikatorus. Neaktīva organizācija patērē tikai aptuveni 1 KB metadatu, un tai netiek piešķirti atsevišķi pavedieni vai tukšas Regions.
- Savienojumu plānošana un dehidratācija: implementē piesaisti katram kodolam un bloķēšanas neizmantojošus tīkla notikumu ciklus, izmantojot [hio](https://crates.io/crates/hio). Neaktīvu savienojumu stāvokli var dehidratēt un apturēt, lai uzturētu minimālo atmiņas patēriņu kontrolē.
- Četru līmeņu laika limitu pārvaldība: par laika limitu tiek izmantota mazākā no nulles atšķirīgā vērtība organizācijas, datubāzes, lietotāja un sesijas līmenī, nodrošinot vienotus ierobežojumus lēniem vaicājumiem un ilgstošiem darījumiem.
- Lietojuma uzskaita un izmaksu sadale: nodrošina reāllaika statistiku par lasīšanas un rakstīšanas darbībām, skaitļošanas un krātuves izmantojumu pēc organizācijas, datubāzes un lietotāja, atvieglojot daudzorganizāciju rēķināšanas sistēmas izveidi.

## Milzīga mēroga konteineri un ķīniešu vārdu segmentācija

- Krātuve simtiem miljonu konteineru: Valkey (Redis) konteineri Hash, Set, ZSet, List, Stream un Bitmap tiek sadalīti versijotās atslēgās un glabāti TiKV. Lielie konteineri tiek dzēsti, izmantojot versiju pārslēgšanu kopā ar asinhronu fona tīrīšanu, savukārt bloķējošo rindu modināšanu veicina izmaiņu straumes un paziņojumi starp kodoliem.
- Ķīniešu vārdu segmentācija un pilnteksta meklēšana: gan SQL pilnteksta meklēšana, gan Valkey Search ķīniešu vārdu segmentācijai izmanto [mcut](https://crates.io/crates/mcut), bet vārdu formu normalizēšanai — [lexf](https://crates.io/crates/lexf), lai izveidotu invertētos indeksus.

## Plāns: MariaDB un Oracle

Šajā posmā lietotājiem redzamais piegādes apjoms ietver PostgreSQL, Valkey un kopīgo pamatu. MariaDB un Oracle protokolu, dialektu, sistēmu skatņu, replikācijas un saderības komplekti paliek repozitorijā un regresijas slieksnī, taču tie nav standarta izplatījuma daļa:

- `app/srv` un `app/embed` noklusējuma Cargo funkcijām ir tikai `pg`, `valkey`, `builtin_all` un `pg_abi`; MariaDB vai Oracle būvēšanai ir nepieciešama skaidri norādīta `mariadb` vai `oracle` funkcija.
- Konteineru un lokālās attīstības konfigurācijās `mariadb.enabled` un `oracle.enabled` noklusējuma vērtība ir `false`; atsevišķas integrācijas konfigurācijas var tās atkārtoti iespējot.
- To uzdevumu kartes atrodas mapē `issue/next/`, grupētas pēc saderības komplekta, administrēšanas, replikācijas, ekosistēmas lietojumprogrammu un veiktspējas. Pašreizējā galvenā zaru līnija tiem nesadaļā paralēlas izpildes jostas.
- `./test.sh` un `./sh/clippy.sh` joprojām izmanto `--all-features`, tāpēc esošie abu dzinēju testi paliek bezregresijas slieksnis, nevis pašreizējais pieņemšanas mērķis.

To atkārtota iespējošana prasa iztukšot PostgreSQL, Valkey un kopīgā pamata P0/P1 atlikušo uzdevumu sarakstu, nodrošināt vismaz vienu atkārtojamu reālas lietojumprogrammas pieņemšanas ceļu un apstiprināt, ka tie atkal neaizņem kopīgos izpildītāja vai protokola ceļus.

## Moduļu struktūra

| Direktorijs | Atbildības joma |
| --- | --- |
| `core/` | Protokolu neatkarīgi tipi, aritmētiskā kodēšana, tupļu serializācija un vektorizētā izteiksmju izvērtēšana |
| `codec/` | Binārās kodēšanas un koda ģenerēšanas rīki |
| `kv/` | TiKV gRPC transporta slānis, plūsmas kontrole, Keyspace rokturi un darījumu koordinēšana |
| `engine/` | Kataloga metadati, AutoID, indeksi, darījumu glabātuve, tiešsaistes DDL, particionēšana un pilnteksta meklēšana |
| `pg/` | PostgreSQL tīkla protokols, tīkla ieplūde, SPI, loģiskā replikācija un serveris |
| `sql/` | SQL sintakses analīze, optimizators, izpildes plāna ģenerēšana, sistēmas skati, procedūru valodas un trigeri |
| `plugin/` | Iebūvēti paplašinājumu spraudņi un PG C ABI saderības adapteri |
| `app/` | Iebūvētais izpildes laiks, pakalpojuma demons un komandrindas rīki |
| `tests/` | Pamata saderības novērtējumi un galu-galā validācijas testu gadījumi |

## Ātrs sākums ar konteineriem

Klonējiet patstāvīgo [AnyDB konteineru izvietošanas repozitoriju](https://github.com/anydb-run/docker), lai ar vienu klikšķi palaidātu demonstrācijas klasteri vai lokālu attīstības vidi ar iebūvētu konsoli:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimālais pamatklasteris (datu noturības dati piestiprināti ./data/pd un ./data/tikv ceļos)
./up.js

# Vai arī palaidiet viena klikšķa lokālo izstrādes vidi ar bezparoles pgAdmin 4 un phpMyAdmin konsoli
./dev.js
```

Tīkliem Ķīnas kontinentālajā daļā var izmantot AtomGit URL `https://atomgit.com/anydb/docker.git` tā vietā; vairāk informācijas par konfigurācijas opcijām un parametriem skatiet [docker](https://atomgit.com/anydb/docker).

## Kompilēšana un palaišana

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfigurācijas faili izmanto [NestedText](https://nestedtext.org/) formātu, un tos parsē [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace`: API v2 Keyspace nosaukums.
- `auto_create_keyspace`: vai automātiski izveidot Keyspace caur PD, ja tā nav pieejama.
- `worker_core_cnt`: darbinieka kodolu skaits. Viena papildu infrastruktūras kodols tiek automātiski piešķirts CDC un GC.
- `plain_listen`: klausīšanās adrese nešifrētiem pakalpojumiem.
- `admin_listen`: klausīšanās adrese administrēšanas saskarnei un uzraudzības metriem.
- `default_org_timeout`: noklusējuma laika limitēšanas veidne jaunizveidotām organizācijām, milisekundēs (`0` nozīmē bez ierobežojuma).
- `tls_mode`: transporta drošības režīms; atbalsta `disabled`, `allow` un `require`.
- `tikv.pd_endpoint_li`: ar komatiem atdalītu PD mezglu adresu saraksts.

Skatiet [bench](https://atomgit.com/anydb/bench), lai iegūtu veiktspējas slodzes testus un salīdzinošus rezultātus.
