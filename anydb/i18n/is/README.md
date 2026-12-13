# AnyDB

AnyDB er dreifður margprótóllagrunnur skrifaður í hreinu Rust, byggður á [TiKV](https://github.com/tikv/tikv) lykil-gildisgeymslu og láslausrri áætlun fyrir hvern kjarna, með innbyggðri samkvæmni við fjögur prótókoll: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) og Valkey(Redis).

Hún sameinar mörg prótókoll í eina dreifaða geymslu, margleigjenda- og mælingargrunn, sem forðar því að viðhalda aðskildum klösum fyrir mismunandi aflit; jafnframt styður hún slétt lárétt útvíkkun upp að tugum milljóna eininga og umsjón með milljónum óvirkra tenginga.

Auk þess að keyra sem sjálfstæður aðalgrunnur getur AnyDB einnig verið tengdur beint sem undirgrunnur við núverandi aðalgrunna PostgreSQL(PG), MariaDB(MySQL), Oracle og Valkey(Redis), til staðbundinnar öryggisafritunar, aðskilnaðar lestra fyrir greiningu og stigvaxandi flutnings.

## Prótóllastuðningur

Á þjóninum eru öll prótókoll virk sem sjálfgefið, en hægt er að fækka þeim að þörfum með Cargo-eiginleikaskrúfum; hvert prótókoll hlustar á sérstaka höfn og aðskilur sína Keyspace með stillanlegu forskeyti, þannig að einn TiKV-klasi getur hýst margar AnyDB-útfærslur sem trufla ekki hver aðra.

| Prótóllur | Sjálfgefin höfn | Eiginleikaskrúfa | Samkvæmni og afritunarmörk |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19-prótóllur og tvíhliða rökfræðileg afritun með `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8-prótóllur og tvíhliða afritun með Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Samkvæmt merkingu [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-prótóll og rökfræðilegt breytingastrom |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2-prótóllur (sjálfgefið RESP2, styður `HELLO 3` til uppfærslu í RESP3), Lua 5.1/Function (sjálfgefið RESP2, styður `setresp(3)` til að virkja RESP3) og `PSYNC2`/AOF-afritun |

End-to-end-endurskoðunartilraunir á samkvæmni aðalferlisins við opinn hugbúnað og stjórnunartæki eru í [compat](https://atomgit.com/anydb/compat).

## Undirgrunnar og staðbundin öryggisafritun

Með því að nýta innbyggð afritunastreymi hvers prótóllar getur AnyDB samstillt gögn sem undirgrunnur án þess að breyta núverandi viðskiptaaðalgrunni eða forritunarkóða viðskipta:

- Staðbundin endurheimt og öryggisafritun: Áskrift að breytingum frá aðalgrunni í öðrum miðstöðvum og varanleg geymsla þeirra í sama TiKV-klasa.
- Aðskilnað lestra fyrir lesaðar aðgerðir og skýrslur: Tekur við lesandi fyrirspurnum viðskipta, útflutningi tölfræði og öryggisafritunum, sem dregur úr álagi á upprunalegan aðalgrunn.
- Tvíhliða forðun á endurtekinni afritun og gráskipting: Með auðkenni um umfjöllunarheimild er forðast endurtekin afritun; stuðningur er einnig fyrir tvísölu og samanburði á flutningstíma og prófunum á skiptingu.

## Margleigjendur og stjórnun

- Aðskilnað leigjenda og gagnagrunna: Styður leigjendur á `u64`-stigi og gagnagrunna á `u64`-stigi; óvirkir leigjendur taka aðeins upp um 1 KB af lýsingargögnum og fá hvorki sérstakan þráð né auðan Region.
- Áætlun tenginga og þurrkun: Með [hio](https://crates.io/crates/hio) er keyrð binding við hvern kjarna og láslaus netviðburðarhringrás; óvirkar tengingar geta verið þurrkaðar og geymdar til að halda minnisbotninum niðri.
- Fjögurra stiga tímamörkstjórnun: Minnsta ekki-núllgildið er tekið af fjórum stigum — leigjanda, gagnagrunni, notanda og sessi — sem hámarkstími, sem takmarkar hægar fyrirspurnir og langar umfjöllunir á samræmdan hátt.
- Notkunarskipting: Raunveruleg tölfræði um lestur, skriftu, útreikninga og geymslu eftir leigjanda, gagnagrunni og notanda auðveldar uppbyggingu margleigjenda-afgreiðslukerfis.

## Gríðarstór ílát og kínversk orðaskipting

- Geymsla hundruð milljóna íláta: Hash, Set, ZSet, List, Stream og Bitmap í Valkey(Redis) eru skipt upp í útgáfutengd undirlykla og geymd í TiKV. Eyðing stórra íláta fer fram með útgáfuskiptum og ósamhliða hreinsun í bakgrunni; biðröðir eru vaktar með breytingastromi og tilkynningum milli kjarna.
- Kínversk orðaskipting og heildartextaleit: SQL-heildartextaleit og leit í Valkey nota sameiginlega [mcut](https://crates.io/crates/mcut) til kínverskra orðaskiptinga og [lexf](https://crates.io/crates/lexf) til að sameina orðalög og byggja öfugar vísanir.

## Einingaruppbygging

| Skrá | Ábyrgð |
| --- | --- |
| `core/` | Prótóllum óháðar gerðir, talningarkóðun, röðun tupla og vektoriserað útreikningaframkvæmd |
| `codec/` | Tæki fyrir tvíundarkóðun og kóðaframleiðslu |
| `kv/` | TiKV gRPC-flutningslaga, streymisstýring, Keyspace-handföng og umfjöllunarsamstilling |
| `engine/` | Skráarlýsingargögn, AutoID, vísanir, umfjöllunageymsla, DDL á netinu, skipting og heildartextaleit |
| `pg/` | PostgreSQL-línuprótóllur, netaðgangur, SPI, rökfræðileg afritun og þjónn |
| `sql/` | SQL-greining, hámarkun, gerð framkvæmdaráætlana, kerfissýn, forritunarmál og virkjar |
| `plugin/` | Innbyggðar útvíkkunarviðbætur og samkvæmni við PG C ABI |
| `app/` | Innbyggður keyrslumiljós, þjónustuvörsluþræðir og skipalínutæki |
| `tests/` | Grundvallarsamkvæmnismat og end-to-end-staðfestingartilraunir |

## Fljótleg ræsing ílátanna

Klónaðu sjálfstæða [AnyDB-ílaðaútfærsluforsíðuna](https://github.com/anydb-run/docker) til að reyna sýningarklasi eða staðbundna þróunarumhverfi með innbyggðum stjórnborði með einum smelli:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minnsta sýningarklasi (gögn geymd varanlega í ./data/pd og ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Eða ræstu staðbundið þróunarumhverfi með einum smelli og pgAdmin-stjórnborði án lykilorðs
cd dev && ./up.js
```

Á innlendum neti má í stað þess nota AtomGit-heimilið `https://atomgit.com/anydb/docker.git`; frekari upplýsingar um stillingar og stækir eru í [docker](https://atomgit.com/anydb/docker).

## Smíði og keyrsla

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Stillingarskrá notar [NestedText](https://nestedtext.org/)-form (greint með [serde_nt](https://crates.io/crates/serde_nt)):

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

- `keyspace`: Nafn Keyspace í API v2.
- `auto_create_keyspace`: Hvort búa skuli sjálfkrafa til Keyspace með PD ef hann vantar.
- `worker_core_cnt`: Fjöldi vinnukjarna; auk þess er sjálfkrafa úthlutað einum innviðakjarna fyrir CDC og GC.
- `plain_listen`: Netfang fyrir ódulkóðaðan þjón.
- `admin_listen`: Netfang fyrir stjórnun og eftirlitsmælingar.
- `default_tenant_timeout`: Sjálfgefin tímamörk fyrir nýja leigjendur (míllisekúndur, `0` þýðir engin takmörk).
- `tls_mode`: Öryggisstilling fyrir flutning; styður `disabled`, `allow` og `require`.
- `tikv.pd_endpoint_li`: Sæta-skildur listi yfir netföng PD-trefja.

Niðurstöður afkastamælinga og samanburðar eru í [bench](https://atomgit.com/anydb/bench).
