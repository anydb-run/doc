# AnyDB

AnyDB on hajutatud mitu protokkolit toetav andmebaas, mis on kirjutatud täielikult keelele Rust. [TiKV](https://github.com/tikv/tikv) võtmeväärtuse salvestuse ja lukuvaba tuumakaupa ajastuse alusel rajatuna tarbib see praegu peameks PostgreSQLi (PG) ja Valkeyt (Redis), tugevdades pidevalt jagatud organisatsiooni, kataloogi, transaktsiooni, indeksi ja prügikoristuse alust. MariaDB (MySQL) ja Oracle (IvorySQL) säilitavad oma rakendused ja testid, kuid on vaikimisi keelustatud ning toodud teedekaardile.

See koondab mitu protokkolit ühe hajutatu salvestuse, mitüüringu ja arvestamise alusele, eemaldades vajaduse hoida eraldi klasterdusi erinevate mootorite jaoks. See toetab ka sujuvat horisontaalset skalatsemist k

Lisaks sellele, et AnyDB töötab iseseisva peamise andmebaasina, saab selle ühendada otse replikatsioonina olemasoleva PostgreSQLi (PG) või Valkey (Redis) peamise andmebaasiga – kohapealt varundamiseks, ainultlugemise analüütika mahutamiseks ja inkrementaalseks migratsiooniks. Samad võimalused MariaDB ja Oracle puhul jäävad endiselt teekortile.

## Protokollide tugi

PostgreSQL ja Valkey on serveris vaikimisi lubatud ning neid saab selektiivselt kitsendada Cargo tunnussiltide abil. MariaDB ja Oracle ei kuulu vaikimisi tunnuste hõlmi ja nõudevad selget aktiivset lubamist. Iga protokoll kuuleb eraldi pordil ja isoleerib oma Keyspace'i konfigureeritava eesliidiga, võimaldades ühel TiKV klasteral majutada mitut AnyDB instantsi segamata.

| Protokoll | Vaikimisi port | Tunnuslipp | Vaikimisi olek | Ühilduvuse ja replikatsiooni ulatus |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Lubatud | PostgreSQL 19 protokoll ja kahesuunaline loogiline replikatsioon `pgoutput`i kaudu |
| Valkey(Redis) | `6379` | `valkey` | Lubatud | Valkey 9.2 protokoll (vaikimisi RESP2, RESP3 uuendus `HELLO 3` kaudu), Lua 5.1/Function (vaikimisi RESP2, RESP3 lubatud `setresp(3)`i kaudu) ning `PSYNC2`/AOF replikatsioon |
| MariaDB(MySQL) | `3306` | `mariadb` | Keelatud, teekort | MariaDB 11.8 protokoll ja kahesuunaline Binlog replikatsioon |
| Oracle(IvorySQL) | `1521` | `oracle` | Keelatud, teekort | Semantika, mis põhineb [IvorySQL](https://github.com/IvorySQL/IvorySQL)il, TNS protokollil ja loogilistel muudatuste voogudel |

Lõpuni läbivad regressioonitestid, mis hõlmavad põhilise töövoogu ühilduvust avatud allikakoodiga rakendustega ja haldustööriistadega, on kättesaadavad kausta [compat](https://atomgit.com/anydb/compat).

## Replikad ja kohapealt varundamine

Immutades iga protokolli kohalikku replikatsioonivoogu suudab AnyDB sünkroonida andmeid replikana, muutmata olemasolevaid põhiandmebaase ega rakenduskoodi:

- Kaugasukohtade hädaolukorra taastamise varundamine: tellige ülemise taseme põhiandmebaasi muudatusi üle andmekeskuste ja salvestage need tsentraalselt samas TiKV-klasteris.
- Loe-ainult päringute ja aruandluse koormuse maandamine: käsitsege loe-ainult äripäringuid, statistilisi ekspordeid ja varunduste tõstmist, et vähendada allika põhiandmebaasi koormust.
- Kahepoolse silmuse ennetamine ja faasiline üleminek: kasutage transaktsioonide päritolutunnistajaid replikatsioonisilmuste ennetamiseks, toetades kahekordse kirjutamise võrdlusi ja ülemineku treeninguid migratsiooni ajal.

## Mitmeüürluse ja juhtimine

- Organisatsiooni ja andmebaasi isoleerimine: toetab `u64` organisatsioonitunnistajaid ja `u64` andmebaasitunnistajaid. Mitteaktiivne organisatsioon tarbib vaid umbes 1 KB metaandmeid ja sellele ei eraldata pühendatud lõike ega tühje piirkondi.
- Ühenduste planeerimine ja kuivatamine: rakendab tuuma sidumist ja lukustamata võrgusündmuste tsükleid, kasutades [hio](https://crates.io/crates/hio). Mitteaktiivsete ühenduste olekut saab kuivatada ja parkida, et hoida mälu miinimumtaseme kontrolli all.
- Nelja taseme ajapiirangu hallamine: kõige väiksem nullist erinev väärtus organisatsiooni, andmebaasi, kasutaja ja seansi tasemete seast määratakse ajapiiranguks, pakkudes ühtseid piiranguid aeglastele päringutele ja pikaks ajaks kestvatele transaktsioonidele.
- Kasutusarvestus ja kulude jaotamine: pakub reaalajas statistikat lugemiste ja kirjutuste, arvutus- ning salvestusruumi kasutamise kohta organisatsiooni, andmebaasi ja kasutaja tasemel, hõlbustades mitmeorganisatsioonilise arveldussüsteemi loomist.

## Suurmashtaabiga konteinerid ja hiina keele sõnade segmenteerimine

- Sajade miljonide konteinerite salvestamine: Hash, Set, ZSet, List, Stream ja Bitmap konteinerid Valkeys (Redis) jagatakse versioonitud alavõtmeks ja salvestatakse TiKV-s. Suuri konteinereid kustutatakse versioonide vahetamise ja asünkroonse taustapuhastuse abil, samal ajal kui blokeerivate järjekordade ärkajad juhitakse muudatusvoogude ja tuumadevaheliste teadete kaudu.
- Hiina keele sõnade segmenteerimine ja täistekstotsing: nii SQL-i täistekstotsing kui ka Valkey Search kasutavad [mcut](https://crates.io/crates/mcut) hiina keele sõnade segmenteerimiseks ja [lexf](https://crates.io/crates/lexf) sõnavormide normaliseerimiseks pöördindeksite loomiseks.

## Arengukava: MariaDB ja Oracle

Kasutajale nähtav tarnimisulatus selles etapis hõlmab PostgreSQLi, Valkeyt ja ühist aluskihti. MariaDB ja Oracle protokoli-, dialekti-, süsteemivaate-, replikatsiooni- ning ühilduvuskomplektid jäävad hoidlasse ja regressiooniväravasse, kuid ei kuulu vaiketalitusse:

- `app/srv` ja `app/embed` vaikimisi Cargo talitused hõlmavad ainult `pg`, `valkey`, `builtin_all` ja `pg_abi`; MariaDB või Oracle'i koostamiseks on vaja selgesõnaliselt lisada `mariadb` või `oracle` talitus.
- Konteineri- ja kohaliku arenduse konfiguratsioonides on `mariadb.enabled` ja `oracle.enabled` vaikimisi väärtusega `false`; spetsiaalsed integreerimiskonfiguratsioonid saavad need uuesti sisse lülitada.
- Nende ülesannetega kaardid asuvad kataloogis `issue/next/` ja on rühmitatud ühilduvuskomplekti, halduse, replikatsiooni, ökosüsteemirakenduste ning jõudluse järgi. Praegune põhiliin ei korralda nende jaoks paralleelseid töövooge.
- `./test.sh` ja `./sh/clippy.sh` kasutavad endiselt `--all-features`, mistõttu jäävad mõlema mootori olemasolevad testid regressiooniväravaks, mitte praeguseks aktsepteerimise sihtmärgiks.

Nende uuesti lubamiseks tuleb tühjendada PostgreSQLi, Valkey ja ühise aluskihi P0/P1 järjekord, pakkuda vähemalt ühte reprodutseeritavat reaalse rakenduse aktsepteerimisteed ning kinnitada, et nad ei hõivata enam ühiseid täitmis- ega protokolliteid.

## Moodulite struktuur

| Kataloog | Vastutusalad |
| --- | --- |
| `core/` | Protokollist sõltumatud tüübid, aritmeetiline kodeerimine, tuplite serialiseerimine ja vektoriseeritud väljendite hindamine |
| `codec/` | Binaarne kodeerimine ja koodi genereerimise tööriistad |
| `kv/` | TiKV gRPC transpordikiht, voolukontroll, Keyspace käsitlejad ja transaktsioonide koordineerimine |
| `engine/` | Kataloogi metaandmed, AutoID, indeksid, transaktsiooniline salvestus, online DDL, partitsioneerimine ja täistekstiline otsing |
| `pg/` | PostgreSQLi traadiprotokoll, võrgusisend, SPI, loogiline replikatsioon ja server |
| `sql/` | SQL-i parsimine, optimeerija, täitmiskava genereerimine, süsteemivaated, protseduurilised keeled ja käivitajad |
| `plugin/` | Sisseehitatud laienduspluginad ja PG C ABI ühilduvusadapterid |
| `app/` | Sisseehitatud käituskeskkond, teenusesaemon ja käsureatööriistad |
| `tests/` | Põhiühilduvuse hindamised ja lõpust lõpuni kehtivuse kontrolli testjuhtumid |

## Kiiralgus konteineritega

Kloonige eraldiseisev [AnyDB konteinerite juurutamise hoidla](https://github.com/anydb-run/docker), et ühe klõpsuga käivitada demoklaster või kohalik arenduskeskkond sisseehitatud konsooliga:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimaalne põhiklaster (andmete püsisalvestus on ühendatud kataloogidesse ./data/pd ja ./data/tikv)
./up.js

# Või käivitage ühe klõpsuga kohalik arenduskeskkond paroolita pgAdmin 4 ja phpMyAdmini konsooliga
./dev.js
```

Hiina mandriosa võrkude puhul saate selle asemel kasutada AtomGit-i URL-i `https://atomgit.com/anydb/docker.git`; seadistusvõimaluste ja parameetrite kohta leiate lisateavet jaotisest [docker](https://atomgit.com/anydb/docker).

## Kompileerimine ja käivitamine

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfiguratsioonifailid kasutavad [NestedTexti](https://nestedtext.org/) vormingut ja neid parsitakse [serde_nt](https://crates.io/crates/serde_nt) abil:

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

- `keyspace`: API v2 Keyspace'i nimi.
- `auto_create_keyspace`: kas puuduv Keyspace tuleks automaatselt luua PD kaudu.
- `worker_core_cnt`: töötlemistuumade arv. CDC ja GC jaoks eraldatakse automaatselt üks täiendav infrastruktuurituum.
- `plain_listen`: krüpteerimata teenuste kuulamisaadress.
- `admin_listen`: haldusliidese ja jälgimismeetrika kuulamisaadress.
- `default_org_timeout`: uute organisatsioonide vaikeaegumise mall millisekundites (`0` tähendab piirangu puudumist).
- `tls_mode`: transpordi turvarežiim; toetab väärtusi `disabled`, `allow` ja `require`.
- `tikv.pd_endpoint_li`: komaga eraldatud PD-sõlmede aadresside loend.

Jõudluse koormustestide ja võrdlevate tulemuste kohta vaadake [bench](https://atomgit.com/anydb/bench).
