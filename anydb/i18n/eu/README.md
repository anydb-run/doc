# AnyDB

AnyDB Rust osoan idatzitako datu-base banatu eta protokolo anitzekoa da. [TiKV](https://github.com/tikv/tikv) gako-balio biltegian eta nukleo bakoitzeko programazio blokeorik gabean oinarrituta, gaur egun PostgreSQL (PG) eta Valkey (Redis) ditu oinarri nagusitzat, eta partekatutako erakundearen, katalogoaren, transakzioen, indizeen eta zabor-bilketa-sistemaren oinarriak etengabe sendotzen ditu. MariaDB (MySQL) eta Oracle (IvorySQL) beren inplementazioak eta probak mantentzen dituzte, baina lehenetsiz desgaituta daude eta etorkizuneko plana dute.

Protokolo anitzak biltegiratze banatu, multi-errental eta neurtze-oinarri bakar batean biltzen ditu, motor desberdinetarako kluster bereiziak mantendu beharrik gabe. Halaber, hamar milioi inguruko eskalera arteko eskalada horizontal leuna onartzen du, eta milioika konexio inaktibo gorde ditzake.

Datu-base primario independente gisa funtzionatzeaz gain, AnyDB zuzenean lotu daiteke dagoeneko existitzen den PostgreSQL (PG) edo Valkey (Redis) datu-base primario baten erreplika gisa, kanpoko babeskopiak egiteko, irakurketa soiliko analisia-erregaiak arintzeko eta migrazio inkrementalak egiteko. MariaDB eta Oraclerako gaitasun berdinak etorkizuneko planean jarraitzen du.

## Protokoloen euskarria

PostgreSQL eta Valkey lehenetsiz aktibatuta daude zerbitzarian, eta Cargo-ren ezaugarri-banderekin hautatu eta murriztu daitezke. MariaDB eta Oracle ez dira lehenetsizko ezaugarri-multzoaren parte, eta argi eta garbi aktibatu behar dira. Protokolo bakoitzak portu berean entzuten du eta bere Keyspace bereizten du aurrefixu konfiguragarri baten bidez; horri esker, TiKV kluster bakar batek AnyDB instancia anitz eduki ditzake elkarri eragin gabe.

| Protokoloa | Portu lehenetsia | Ezaugarri-bandera | Lehenetsizko egoera | Bateragarritasunaren eta erreplikazioaren eskualdea |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Aktibatuta | PostgreSQL 19 protokoloa eta `pgoutput` bidezko erreplikazio logiko bi noranzkukoa |
| Valkey(Redis) | `6379` | `valkey` | Aktibatuta | Valkey 9.2 protokoloa (lehenetsiz RESP2, eta `HELLO 3` bidez RESP3-ra eguneratzeko aukera), Lua 5.1/Function (lehenetsiz RESP2, eta `setresp(3)` bidez RESP3 aktibatzeko aukera), eta `PSYNC2`/AOF erreplikazioa |
| MariaDB(MySQL) | `3306` | `mariadb` | Desgaituta, etorkizuneko plana | MariaDB 11.8 protokoloa eta Binlog bidezko erreplikazio bi noranzkukoa |
| Oracle(IvorySQL) | `1521` | `oracle` | Desgaituta, etorkizuneko plana | [IvorySQL](https://github.com/IvorySQL/IvorySQL) oinarritutako semantika, TNS protokoloa eta aldaketa-fluxu logikoak |

Iturri irekiko aplikazio eta kudeaketa-tresnen arteko lan-fluxu nagusien bateragarritasuna estaltzen duten muturra-muturreko proba erregresiboak [compat](https://atomgit.com/anydb/compat) kodean daude.

## Erreplikak eta kanpoko babeskopiak

Protokolo bakoitzaren erreplikazio-fluxu natiboa xurgatuz, AnyDBk datuak erreplika gisa sinkroniza ditzake, dagoeneko dauden datu-base primarioak edo aplikazio-kodeak aldatu gabe:

- Urrutiko hondamendietarako berreskurapen-babeskopia: harpidetu datu-zentroen arteko goi-mailako datu-base primario baten aldaketetara, eta gorde zentralizaturik TiKV klustere berean.
- Irakurketa-soilik eta txostenetarako zama-desbideratzea: kudeatu irakurketa-soileko negozio-kontsultak, estatistika-esportazioak eta babeskopien deskargak, iturburu-primarioaren gaineko zama murrizteko.
- Norabide bikoizko begizta-prebentzioa eta fasekatutako trantsizioa: erabili transakzioen jatorri-identifikatzaileak erreplikazio-begiztak prebenitzeko, eta onartu idazketa bikoitzeko konparazioak eta trantsizioko entrenamenduak migrazioan.

## Multi-arentziratzea eta gobernua

- Erakunde- eta datu-base-bereizketa: `u64` erakunde-identifikatzaileak eta `u64` datu-base-identifikatzaileak onartzen ditu. Erakunde inaktibo batek 1 KB inguruko metadatan baino ez du kontsumitzen, eta ez zaio hari esklusiborik edo eskualde hutsik esleitzen.
- Konexioen programazioa eta dehidratazioa: nukleo bakoitzeko lotzea eta blokeorik gabeko sareko gertaera-birak ezartzen ditu [hio](https://crates.io/crates/hio) erabiliz. Konexio inaktiboen egoera dehidrata eta aparkatu daiteke, memoria-maila kontrolpean mantentzeko.
- Laurotako denbora-mugaren gobernua: erakunde-, datu-base-, erabiltzaile- eta saio-mailen arteko balio ez-nulu txikiena erabiltzen da denbora-muga gisa, kontsulta motel eta transakzio luzeetarako muga uniformea ezarriz.
- Erabilera-neurgintza eta kostuen esleipena: errealitateko estatistikak eskaintzen ditu irakurketen eta idazketen, konputazioaren eta biltegiratzearen erabilerari buruz, erakunde, datu-base eta erabiltzaile bakoitzaren arabera; horrela, erraz eraiki daiteke erakunde anitzeko fakturazio-sistema bat.

## Eskala handiko ontziak eta txinerazko hitz-segmentazioa

- Ehun milioiaka ontziren biltegiratzea: Valkey (Redis)-ko Hash, Set, ZSet, List, Stream eta Bitmap ontziak bertsio-dun azpi-klabeetan banatzen dira eta TiKVn gordetzen dira. Ontzi handiak bertsioak aldatuz ezabatzen dira, atzealdeko garbiketa asinkronoarekin batera; ilara blokeatuetarako esnatzeak aldaketa-fluxuek eta nukleo arteko jakinarazpenek bultzatzen dituzte.
- Txinerazko hitz-segmentazioa eta testu osoaren bilaketa: SQLko testu osoaren bilaketak eta Valkey Searchek [mcut](https://crates.io/crates/mcut) erabiltzen dute txinerazko hitz-segmentaziorako, eta [lexf](https://crates.io/crates/lexf) hitz-formen normalizaziorako, indize alderantzikatuak eraikitzeko.

## Bide-orria: MariaDB eta Oracle

Fase honetako entregaren barruti ikusgarria erabiltzailearentzat PostgreSQL, Valkey eta oinarri partekatua dira. MariaDBren eta Oracleren protokolo-, dialekto-, sistema-ikuspegi-, erreplikazio- eta bateragarritasun-sortak biltegian eta regresio-atean mantentzen dira, baina ez dira banaketa lehenetsiaren parte:

- `app/srv` eta `app/embed` aplikazioen Cargo ezaugarri lehenetsiek `pg`, `valkey`, `builtin_all` eta `pg_abi` bakarrik barne hartzen dituzte; MariaDB edo Oracle konpilatzeko, `mariadb` edo `oracle` ezaugarria argi adierazi behar da.
- Ontzien eta tokiko garapeneko konfigurazioek `mariadb.enabled` eta `oracle.enabled` balioak `false` gisa ezartzen dituzte lehenetsita; integrazio-konfigurazio espezifikoek berriz aktiba ditzakete.
- Haien zeregin-txartelak `issue/next/` azpian daude, bateragarritasun-sortaren, administrazioaren, erreplikazioaren, ekosistemako aplikazioen eta errendimenduaren arabera sailkatuta. Gaur egungo adar nagusiak ez ditu haietarako lerro paraleloak bideratzen.
- `./test.sh` eta `./sh/clippy.sh` scriptek `--all-features` erabiltzen jarraitzen dute; beraz, bi motorretarako proba existenteak regresio-atea izaten jarraitzen dute, egungo onarpen-helburu izan beharrean.

Haiek berriz aktibatzeko, PostgreSQL, Valkey eta oinarri partekatuaren P0/P1 atzerapenak garbitu behar dira, benetako aplikazio batean errepikagarria den onarpen-bide bat gutxienez eskaini behar da, eta egiaztatu behar da berriz ez dutela exekutore partekatuaren edo protokoloaren bideak bereganatzen.

## Moduluen egitura

| Direktorioa | Erantzukizunak |
| --- | --- |
| `core/` | Protokoloarekiko independenteak diren motak, kodetze aritmetikoa, tuplen serializazioa eta adierazpenen ebaluazio bektoriala |
| `codec/` | Kodetze binarioa eta kode-sorkuntzako tresnak |
| `kv/` | TiKVren gRPC garraio-geruza, fluxu-kontrola, Keyspace kudeatzaileak eta transakzioen koordinazioa |
| `engine/` | Katalogoko metadatuak, AutoID, indexak, biltegiratze transakzionala, DDL linealea, partizionamendua eta testu osoaren bilaketa |
| `pg/` | PostgreSQLren harizko protokoloa, sare-sarrera, SPI, erreplikazio logikoa eta zerbitzaria |
| `sql/` | SQL analisia, optimizatzailea, exekuzio-planen sorkuntza, sistema-ikuspegiak, lengoaia prozeduralak eta pizgarriak |
| `plugin/` | Barneko hedapen-pluginak eta PGren C ABIarekin bateragarritasun-egokitzapenak |
| `app/` | Sarritako exekuzio-ingurunea, zerbitzari-demonioa eta komando-lerroko tresnak |
| `tests/` | Bateragarritasun-ebaluazio nagusiak eta muturretik muturrera baliozkotzeko proba-kasuak |

## Hasiera azkarra ontziekin

Klonatu [AnyDBren ontzi-deiegintzako biltegi autonomoa](https://github.com/anydb-run/docker) demo-klaster bat edo tokiko garapen-ingurune bat, barneko kontsolarekin, klik bakar batean abiarazteko:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Klusterraren nukleo minimoa (datuen iraunkortasuna ./data/pd eta ./data/tikv muntatuta)
./up.js

# Edo abiarazi klik bakarreko garapen-ingurune lokala, pasahitzik gabeako pgAdmin 4 eta phpMyAdmin kontsolekin
./dev.js
```

Txinako Herri Errepublikako sareetarako, AtomGit-eko `https://atomgit.com/anydb/docker.git` URLa erabil daiteke ordez; ikusi [docker](https://atomgit.com/anydb/docker) konfigurazio-aukeren eta parametroen inguruko informazio gehiagorako.

## Eraikuntza eta exekuzioa

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfigurazio-fitxek [NestedText](https://nestedtext.org/) formatua erabiltzen dute, eta [serde_nt](https://crates.io/crates/serde_nt) bidez analizatzen dira:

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

- `keyspace`: API v2-ko Keyspace izena.
- `auto_create_keyspace`: falta bada, PD bidez automatikoki sortu behar den ala ez.
- `worker_core_cnt`: langile-nukleo kopurua. Nukleo bat gehiago esleitzen da automatikoki CDCrako eta GCrako.
- `plain_listen`: testu arrunteko zerbitzuetarako entzute-helbidea.
- `admin_listen`: administrazio-interfazerako eta monitorizazio-metriketarako entzute-helbidea.
- `default_org_timeout`: sortu berri diren erakundeentzako denbora-muga lehenetsia, milisegundotan (`0` esan nahi du ez dagoela mugarik).
- `tls_mode`: garraio-segurtasunaren modua; `disabled`, `allow` eta `require` moduak onartzen ditu.
- `tikv.pd_endpoint_li`: konkak bereizita dauden PD nodoen helbide-zerrenda.

Ikusi [bench](https://atomgit.com/anydb/bench) errendimenduaren estres-probetarako eta emaitza konparatiborako.
