<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/eu/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/eu/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/eu/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/eu/mobile.24.svg" width="100%" alt="Klikatu eta probatu AnyDB, protokolo anitzeko datu-base banatua" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB osorik Rust-en idatzitako protokolo anitzeko datu-basea da, giltz-balio-biltegiratze interfaze bateratuaren, nukle bakarreko partekatutako blokeorik gabeko exekuzio-ingurunearen eta lokal trinkotasun-ehundutako biltegiratze-errenaren oinarrian eraikitakoa.

Protokolo anitzak biltegiratze-erre bateratuaren, anitz-enplegatasunaren eta erabilera-neurtzearen oinarrian integratzen ditu, motor desberdinetarako ez baitira independentzia mantentzeko. Hedapen leunak eta milioika konekta libren deshidratazio eta geldiaraztea bultzatzen du.

Datuabari nagusi independentea gisa funtzionatzeaz gain, AnyDB PostgreSQL (PG) edo Valkey (Redis) datuabari nagusi existenteen kopia zuzen gisa kargatu daiteke, urruneko babeskopia, irakurketa soileko analisia deskargatzea eta inkrementala migrazioa helburuaz. MariaDB eta Oracle-ren gaitasun baliokideak bide-irudian daude oraindik.

## Protokolo-euskarria

PostgreSQL eta Valkey serbidorean lehenetsia aktibatuta daude, eta Cargo ezaugarri-izenabidez beharrezkoetan laburtzen dira. MariaDB eta Oracle ez dira ezaugarri-multzo lehenetsian, espresuki aktibatu behar dira. Protokolo bakoitzak portu independentean entzuten du, eta giltz-espazio aurraren bidez bere datu-tarte espezifikoa isolatzen du, instantzia berean lan-eremu anitz agintzeko ahalmenak izateko interferentzarik gabe.

- PostgreSQL (`pg`, lehenetsia aktiboa, portu lehenetsia `5432`): PostgreSQL 19 protokoloa eta `pgoutput`-n oinarritutako bikoizketa logiko biderekokoa.
- Valkey (`valkey`, lehenetsia aktiboa, portu lehenetsia `6379`): Valkey 9.2 protokoloa (RESP2 lehenetsia, `HELLO 3` bidez RESP3-ra igotzen da), Lua 5.1/funtzioak (RESP2 lehenetsia, `setresp(3)` bidez RESP3 aktibatzen da) eta `PSYNC2`/AOF bikoizketa.
- MariaDB (`mariadb`, lehenetsia desaktiboa, bide-irudia, portu lehenetsia `3306`): MariaDB 13.2 protokoloa eta Binlog bikoizketa biderekokoa.
- Oracle (`oracle`, lehenetsia desaktiboa, bide-irudia, portu lehenetsia `1521`): [IvorySQL](https://github.com/IvorySQL/IvorySQL)-n oinarritutako semantika, TNS protokoloa eta aldaketen logika-korrika.

Iturri irekiko aplikazioen eta kudeaketa tresnen lan-urrats nagusiekin konpatibiltasuna estaltzen duten muturretik-muturra erregrako probak; xehetasunez, [compat](https://atomgit.com/anydb/compat)-en.

## Kopia eta urruneko babeskopia

Protokolo bakoitzaren erreplikazio-lurre natiboak kontsumituz, AnyDB-k datuak kopiatzen gisa sinkronizatu ditzake, datuabari nagusi existenteak edo aplikazio-kodea aldatu gabe:

- Lurralde urruneko kaltetxanoen salbuespen-biltegiratzea: datu-zentroen arteko goiko nagusiko aldaketak harpidetu, eta giltz-balio-biltegiratze bateratuan iraunkartu.
- Irakurketa soil eta txosten kargatzearen banaketa: irakurketa soileko eragintza-eskaerak, estatistika-esportazioa eta babeskopia-ekarpenak kudeatzen ditu, jatorrizko datuabari nagusiko karga araintzeko.
- Bidelarren zirkuitu prebentzioa eta fasekatutako ebaketa: transakzio-jatorri identifikadoreak erreplikazio-zirkuituak saihesteko, migrazio aldian idazketa bikoizten konparaketa eta ebaketa-probak babesten du.

## Anitz-sutengea eta gobernantza

- Erakundeen eta datu-baseen isolamendua: `u64` erakunde-identifikatzaileak eta `u64` datu-base-identifikatzaileak onartzen ditu. Erakunde libreak inguru 1 KB metadatu soilik kontsumitzen dituzte, eta ez dute trene espezifikorik edo espazio hutsik esleitzen.
- Konektioen eskaladorea eta egoera-segatzea: [hio](https://crates.io/crates/hio) bidez nukleo-bakarrik lotuta eta segale gabeko saregari gertakari-zikloa lortzen du. Konektio inaktiboen egoera segatu eta geldiarazi daitezke, memoria oinarrizkoa maila arrazoitzeko murrizteko.
- Maila lauko denbora-muga kudeaketa: antolamendu, datuabari, erabiltzaile eta saio mailen artean txiki den balio ez-nolako bala denbora-muga gisa erabiltzen du, eskaera motelak eta transakzio luzeak murrizte bateratu batekin.
- Erabilera-neurtzea eta kostu-repartzea: antolamendu, datuabari eta erabiltzailearen arabera denbora errealean irakurketa/idazketa, kalkulu eta gordetzerako erabilerak zenbatzen ditu, antolamendu anitzeko ordainketa-sistemak eraikitzeko.

## Eskala oso handiko konteinerrak eta txinatar hizkuntzako hitz-bat-bat

- Ehun milioikako edukiontzi-biltegiratzea: Valkey (Redis)-ko Hash, Set, ZSet, List, Stream eta Bitmap edukiontzia bertsio-dun azpigailtzetan zatitu eta giltz-balio-biltegiratzean gordetzen dira. Edukiontz handiak bertsio-aldaketaren eta atzeko sinkrono garbiketak bidez ezabatzen dira, eta blokeo ilararen ezagutarazi aldaketa-korriak eta nukle-arteko jakinarazpenek bultzatzen dute.
- Txinatar hizkuntzako hitz-bat-bat eta testu osoen bilatzailea: SQL testu osoen bilatzailea eta Valkey Search biek [mcut](https://crates.io/crates/mcut) erabiltzen dute txinatar hizkuntzako hitz-bat-batrako, eta [lexf](https://crates.io/crates/lexf) erabiltzen dute morfoa normalizaziorako inbertitu indizeak eraikitzeko.

## Bide-irudia: MariaDB eta Oracle

Fase honetan erabiltzaileetarako entregatutako eskualdea PostgreSQL, Valkey eta partekatutako oinarrizko osagaiak barne hartzen ditu. MariaDB eta Oracle-ren protokoloak, dialektak, sistemaren ikuspegiak, erreplikazioa eta konpatibiltasun-multzoak kode-ordainkian eta erregrako probako atean daude oraindik, baina lehenetsitako argitaldian ez dira barne hartzen:

- `app/srv` eta `app/embed`-ren lehenetsitako Cargo ezaugarriek `pg`, `valkey`, `builtin_all` eta `pg_abi` besterik ez dute; MariaDB edo Oracle eraikitzeko, `mariadb` edo `oracle` ezaugarriak esplizituki gaitu behar dira.
- Kontainer eta garapen lokalaren konfigurazioak lehenetsita `mariadb.enabled` eta `oracle.enabled` `false`-ra ezartzen ditu; integrazio zehatzeko konfigurazioak berriz gaitu ditzakete.
- Lan-txartel erlazionatuak `issue/next/` direktorioan daude, konpatibiltasun-multzoa, kudeaketa, erreplikazioa, ekosisteman aplikazioak eta errendimendua maila bezalako taleretan taldatuta. Orain duen lerro nagusiek oraindik ez diete garapen paralelo bide bat eskaintzen.
- `./test.sh` eta `./sh/clippy.sh` oraindik `--all-features` erabiltzen dute; beraz, bi motorretarako proba existenteak erregrako probako atea izaten jarraitzen dute, ez orain duen hartzeko helburu gisa.

Berriz gaitzeko, PostgreSQL, Valkey eta partekatutako oinarrizko osagaien P0/P1 geldialdiko lanak lehenengo amaitu behar dira, erabiltzeko aplikazio erreal bat helburu bide reproduziblea eskaintzea, eta ziurtatu ez dutela berriz partekatutako exekutorea edo protokolo-bideak hartzen.

## Moduluen egitura

- `core/`: protokolo-mendekotasunik gabeko oinarrizko motak, zenbatzaile-kodeatzea, metak serializazioa, testu-osoko oinarrizko egitura eta adierazpen bektorialen balioratzea.
- `net/`: protokoloen artean partekatutako sare-jatorrizkoak eta entzule egituraketak.
- `kv/`: biltegiratze interfaze bateratua (`spi`), formatu trinkoa, lokal LSM motorra, MVCC transakzioak, zatiketa-bidea, RPC eta sinkrono konprimaketa.
- `engine/`: katalogu metadatuak, AutoID, aurkikuntzak, transakzio-biltegiratzea, linea DDL, partizioak, testu-osoko bilketa, erakunde-kataloia, erabilera-neurtzea eta aldaketen atxipena.
- `sql/`: SQL dialektoak, ordezko adierazpena, plan-optimizazioa, exekutorea, makina irudikaria eta aktibatzaileak.
- `db/pg/`: PostgreSQL protokoloa, analisia, lotura, sare-eskualdea, motorra, sistemako ikuspegiak eta bikoizketa logikoa.
- `db/valkey/`: Valkey protokoloa, biltegiratzea, zerbitzaria, bikoizketa, ilarrak, Lua, JSON eta bilketa.
- `db/mariadb/`, `db/oracle/`: bide-irudian MariaDB eta Oracle protokoloak eta inplementazioak.
- `plugin/`: barnean sartutako hedapen pluginak eta PG C ABI konpatibile bideratzailea。
- `app/`: leihotu exekuzio-ingurunea, zerbitzu harrapatu prozesuak, kudeaketa interfazea eta komando-lerro tresnak。
- `dev/`: proba-ordezkariak eta garapen laguntza exekuzio-ingurunea。
- `tests/`: nukleo konpatibiltasun ebaluazioa eta muturretik muturrerako egiaztapen proba-erabilgarriak。

## Abiarazpen azkarra konteinerrak erabiliz

Klonatu [AnyDB edukiontzi-inprimatze biltegia](https://github.com/anydb-run/docker) independentea, eta klik batean abiarazi lokal nodo bakarrekoa edo barneko kontsola duen garapen-ingurunea:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Guren berritu nodo bakarreko zerbitzua (datu iraunkorrak ./data/anydb-ri muntatuta)
./up.js

# edo klik bateko lokal garapen-ingurunearekin abiarazi, pasahitza ez duen pgAdmin 4, phpMyAdmin eta DbGate kontsola duena
./dev.js
```

Txinako Herri Errepublikako sareetarako, erabil daiteke AtomGit helbide hau ordezko gisa: `https://atomgit.com/anydb/docker.git`. Konfigurazio-aukerei eta parametroei buruzko informazio gehiago lortzeko, ikus [docker](https://atomgit.com/anydb/docker).

## Eraikuntza eta exekuzioa

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Probatzean

Exekutu `./test.sh` biltegiko erro-direktorioan funtzionalitate guztiak aktibatzeko, ohiko probak egiteko eta huts egindako elementuak laburbiltzeko. Garapenean, erabili `-p` paketeak aukeratzeko eta `--test` proba-taldeak aukeratzeko, loturik gabeko probak konpilatu gabe uzteko. Amaieran, proba-kasu baten fragmentua ere gehitu daiteke.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkeyren baimen-, komando-, sare-, pipeline- eta biltegiratze-proba-kasuak `access`, `command`, `network`, `pipeline` eta `storage` direktorioetan daude, hurrenez hurren. Gehitu proba

Kudeaketa-interfazeak bere lan-espazioa du; exekutatu `./app/admin/test.sh` tokiko baimenak eta erabilera-irakurketa-idazketa egiaztatzeko. Gehitu `--all` aukera datu-base benetakoak, kalkulu-taldeak eta neurtze-prozesuak aldi berean egiaztatzeko; lehenik `anydbd` eraiki behar da.

### Konfigurazioa

Konfigurazio-fitxategiak [NestedText](https://nestedtext.org/) formatua erabiltzen du, eta [serde_nt](https://crates.io/crates/serde_nt) liburuak analizatzen du:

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

- `keyspace_prefix`: motor guztien artean partekatutako giltz-espazio aurratua。
- `node_id`: global bakandako nodo-zenbakia。
- `auto_create_keyspace`: giltz-espazioa ez bada existitzen, automatikoki sortu。
- `worker_core_cnt`: lan-nukleoen kopurua. Sistemak automatikoki esleitzen du nuklio osagarri bat, CDC eta GC prozesuetarako infraestruktura-nukio gisa.
- `admin_listen`: kudeaketa-interfazearen eta monitorizazio-metrikentzako entzun-helbidea.
- `default_org_timeout`: erakundebide berriarentzako denbora-muga lehenetsia, milisegundotan (`0` balioak mugarik ez duela adierazten du).
- `tls_mode`: transferentziaren segurtasun-modua; `disabled`, `allow` eta `require` balioak onartzen ditu, eta azken bien kasuan `tls_cert` eta `tls_key` biak konfiguratu behar dira.
- `pg`, `mariadb`, `oracle`, `valkey`: motor bakoitzaren konfigurazio-sektore independenteak; `enabled` parametroak entzun-zerbitzua pizten edo itzaltzen du, eta `plain_listen` parametroak testu arrunteko entzun-helbidea konfiguratzen du.
- `valkey.inline_value_max_byte`: balioak barruan gordetzeko tamana-maximoa; muga hori gaindituz gero, bloke-etorbideera pasatzen dira.

## Aurretik konpilatutako publikazioa eta plataforma arteko eraikitzea

`pg-v*` etiketa biko behin bultzatzen denean, lan-fluxuak Linux kontenaile batean Linux, macOS eta Windows (MSVC) sei helbururako publikazio-paketeak (`anydb.pg-<os>-<arch>.tar.zst` eta `SHA256SUMS.txt`) paraleloki eraikitzen ditu, eta GitHub Releases-en argitaratzen ditu.

Lokalko eraikuntza, balioztapen eta klik bateko publikazio-prozesuaren prebista:

```bash
# Lokalki Docker-ekin konpilazio gurutzatua eta helburu guztien balioztapena (lehenetsita ci/env/local.env irudi-iturria erabiltzen du)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Klik bateko publikazioa aurreikusi edo exekutatu (VERSION eguneratu, commit egin, etiketa jarri eta SSH bidez GitHub-era bultzatu)
./dist.js --dry-run
./dist.js
```

Ingurumen-aldagai mailakatuak (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), irudi-eguneratze periodikoak eta lan-fluxuaren scripten azalpenak ikus ditzakezue [Plataforma arteko publikazioa eta integrazio jarraituan](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Errendimenduaren estres-probetan eta konparaketa-emaitzen berri izateko, ikus [bench](https://atomgit.com/anydb/bench).
