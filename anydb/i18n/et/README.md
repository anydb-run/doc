# AnyDB

AnyDB on puhtalt Rustis kirjutatud hajutatud mitmeprotokolliline andmebaas, mis põhineb [TiKV](https://github.com/tikv/tikv) võtme-väärtuse andmestikul ja iga tuuma lukuvabal ajakava planeerimisel ning toetab kohapealselt nelja protokolli: PostgreSQL (PG), MariaDB (MySQL), Oracle (IvorySQL) ja Valkey (Redis).

See koondab mitu protokolli ühisele hajutatud andmestiku, mitme rentniku ja mõõtmise alusele, vältides erinevate mootorite jaoks klasterite eraldi haldamist; toetab samal ajal sujuvat horisontaalset laiendamist kuni kümne miljoni skaalani ning miljoni tühja ühenduse haldamist.

Lisaks iseseisva põhidaabaasina töötamisele saab AnyDB-d otse kinnitada olemasoleva PostgreSQL (PG), MariaDB (MySQL), Oracle'i või Valkey (Redis) põhidaabaasi teisendajana, et teostada kaugpaigutuse varundamist, ainult lugemiseks mõeldud analüüsi hajutamist ja järkjärgulist migreerimist.

## Protokolli toetus

Server aktiveerib vaikimisi kõik protokolli, kuid neid saab vajaduse järgi kärpida Cargo omaduste lülitite abil; iga protokolli kuulamine toimub eraldi pordil ja nende Keyspace'id isoleeritakse konfigureeritava eesliite järgi, mistõttu üks TiKV klaster suudab hoida mitut teineteisest sõltumatut AnyDB instantsi.

| Protokolli | Vaikimisi port | Omaduse lüliti | Ühilduvuse ja kopeerimise ulatus |
| --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | PostgreSQL 19 protokolli ja `pgoutput` kahepoolne loogiline kopeerimine |
| MariaDB (MySQL) | `3306` | `mariadb` | MariaDB 11.8 protokolli ja Binlog kahepoolne kopeerimine |
| Oracle (IvorySQL) | `1521` | `oracle` | Viide [IvorySQL](https://github.com/IvorySQL/IvorySQL) semantikale, TNS-protokolli ja loogilisele muudatuste voole |
| Valkey (Redis) | `6379` | `valkey` | Valkey 9.2 protokolli (vaikimisi RESP2, toetab `HELLO 3` abil RESP3-le üleminekut), Lua 5.1/Function (vaikimisi RESP2, toetab `setresp(3)` abil RESP3 aktiveerimist) ning `PSYNC2`/AOF kopeerimine |

Põhiprotsessi ühilduvuse ning avatud lähtekoodiga rakenduste ja haldustööriistade lõpust-lõpuni regressioonitestid asuvad [compat](https://atomgit.com/anydb/compat).

## Teisendajad ja kaugpaigutuse varundamine

Kasutades iga protokolli kohalikku kopeerimisvoolu, saab AnyDB ilma olemasoleva äri põhidaabaasi ja rakenduskoodi muutmata sünkroniseerida andmeid teisendajana:

- Kaugpaigutuse hädaolukorra varundamine: tellida ülemise põhidaabaasi muudatusi üle andmekeskuste ja salvestada need keskendatult ühte TiKV klasterisse.
- Ainult lugemiseks mõeldud päringute ja aruannete hajutamine: võtta üle äri ainult lugemiseks mõeldud päringud, statistika väljavedud ja varunduse allalaadimine, vähendades allika põhidaabaasi koormust.
- Kahepoolne tagasiringi vältimine ja halli skaalaga vahetamine: vältida tagasiringi kopeerimist transaktsiooni allika märgistamise abil ning toetada migreerimise ajal topeltkirjutamise võrdlemist ja vahetamise proove.

## Mitu rentnikku ja juhtimine

- Rentnike ja andmebaaside isoleerimine: toetab `u64` tasemel rentnikke ja `u64` tasemel andmebaasi identitaate; tühjad rentnikud hõivavad vaid umbes 1 KB metaandmeid, eraldi voogu ega tühja Region'i ei alaldatakse.
- Ühenduste ajakava planeerimine ja kuivatamine: rakendades [hio](https://crates.io/crates/hio) alusel iga tuuma sidumist ja lukuvaba võrgusündmuste tsüklit, saab tühjade ühenduste oleku kuivatada ja seisma jätta, et kontrollida mälu minimaalasja.
- Nelja taseme ajapiirangu juhtimine: rentniku, andmebaasi, kasutaja ja seansi neljal tasemel võetakse väikseim nullist erinev väärtus ajapiirangu ülemiseks piiriks, et ühtselt piirata aeglaseid päringuid ja pikki transaktsioone.
- Kasutusarvestus: statistiseerida reaalajas rentniku, andmebaasi ja kasutaja tasemel lugemist, kirjutamist, arvutust ja salvestuskasutust, et hõlbustada mitme rentniku tasemel tasustamissüsteemi loomist.

## Suur hulk konteinereid ja hiina sõnade segmenteerimine

- Saja miljoni tasemel konteinereite salvestamine: Valkey (Redis) all olevad Hash, Set, ZSet, List, Stream ja Bitmap jagunevad versioonipõhiste alusvõtmete järgi ja salvestatakse TiKV-s; suurte konteinereite kustutamine toimub versiooni vahetamise ja taustal toimuva asünkroonse koristamise abil, blokeerimisjärjekorda äratatakse muudatuste voolu ja tuumadevahelise teavituse abil.
- Hiina sõnade segmenteerimine ja täistekstotsing: SQL-i täistekstotsing ja Valkey otsing kasutavad ühiselt [mcut](https://crates.io/crates/mcut) hiina sõnade segmenteerimist ning [lexf](https://crates.io/crates/lexf) sõnavormide ühendamist pöördindeksi loomiseks.

## Moodulite struktuur

| Kataloog | Ülesanne |
| --- | --- |
| `core/` | Protokollist sõltumatud tüübid, aritmeetiline kodeerimine, tuplite serialiseerimine ja vektoriseeritud avaldiste hindamine |
| `codec/` | Binaarne kodeerimine ja koodi genereerimise tööriistad |
| `kv/` | TiKV gRPC transpordikiht, voolukontroll, Keyspace'i käepidemed ja transaktsioonide koordineerimine |
| `engine/` | Kataloogi metaandmed, AutoID, indeksid, transaktsioonide salvestus, online DDL, partitsioonid ja täistekstotsing |
| `pg/` | PostgreSQL jooneprotokoll, võrguühendus, SPI, loogiline kopeerimine ja server |
| `sql/` | SQL-i analüüs, optimeerija, täitmiskava genereerimine, süsteemivaated, protseduurikeeled ja käivitajad |
| `plugin/` | Sisemised laienduspluginad ja PG C ABI ühilduvuse kohandamine |
| `app/` | Sisestatud käituskeskkond, teeninduse taustaprotsessid ja käsureatööriistad |
| `tests/` | Põhise ühilduvuse hindamine ja lõpust-lõpuni kontrolli testjuhud |

## Konteineri kiire käivitamine

Kloneerige iseseisev [AnyDB konteinerite juurutusrepositoorium](https://github.com/anydb-run/docker), et ühe klõpsuga proovida demoklastrit või kohalikku arenduskeskkonda sisseehitatud konsooliga:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimaalne demoklastr (andmete püsiv mount asukohtades ./data/pd ja ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Või käivitage kohalik üheklõpsuline arenduskeskkond koos paroolivaba pgAdmin konsooliga
cd dev && ./up.js
```

Hiina siseriiklikes võrgus võite kasutada AtomGit aadressi `https://atomgit.com/anydb/docker.git`; täiendava konfiguratsiooni ja parameetrite selgituste kohta vt [docker](https://atomgit.com/anydb/docker).

## Koostamine ja käivitamine

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfiguratsioonifailid kasutavad [NestedText](https://nestedtext.org/) vormingut (mida analüüsib [serde_nt](https://crates.io/crates/serde_nt)):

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

- `keyspace`: API v2 Keyspace'i nimi.
- `auto_create_keyspace`: kas Keyspace'i puudumisel luuakse see PD kaudu automaatselt.
- `worker_core_cnt`: töötuumade arv; lisaks eraldatakse automaatselt 1 infrastruktuurituuma CDC ja GC jaoks.
- `plain_listen`: krüptimata teenuse kuulamisadress.
- `admin_listen`: haldusliidese ja jälgimismeetrike kuulamisadress.
- `default_tenant_timeout`: uute rentnike vaikimisi ajapiirangu mall (millisekundites, `0` tähendab piiranguteta).
- `tls_mode`: ülekande turvarežiim, toetab `disabled`, `allow` ja `require`.
- `tikv.pd_endpoint_li`: komaga eraldatud PD sõlmede aadresside loend.

Tootlikkuse koormustestide ja võrdlustulemuste leiate [bench](https://atomgit.com/anydb/bench).
