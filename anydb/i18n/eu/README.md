<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/eu/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/eu/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/eu/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/eu/mobile.24.svg" width="100%" alt="Egin klik AnyDB datu-base banatua probatzeko (protokolo anitzekoa)" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB Rust-en guztiz idatzita dagoen banatutako hainbat protokoldako datuabaria da. [TiKV](https://github.com/tikv/tikv) tekla

Protokolo anitzak banatutako gordetzaera, anitza-dun erabilerari eta erabilera-neurtzeari buruzko oinarri bateratu batean integratzen ditu, motor ezberdinei talde independentea mantendu beharrik gabe. Hedapen horizontala leunarekin onartzen du, hamarrengo milioi mailarako eskalatura iristeko, eta milioika konektio inaktibo jasaten ditu.

Datuabari nagusi independentea gisa funtzionatzeaz gain, AnyDB PostgreSQL (PG) edo Valkey (Redis) datuabari nagusi existenteen kopia zuzen gisa kargatu daiteke, urruneko babeskopia, irakurketa soileko analisia deskargatzea eta inkrementala migrazioa helburuaz. MariaDB eta Oracle-ren gaitasun baliokideak bide-irudian daude oraindik.

## Protokolo-euskarria

PostgreSQL eta Valkey serbidorean lehenetsita gaituta daude, Cargo ezaugarri-banderen bidez beharrezkoa denean moztuta. MariaDB eta Oracle lehenetsitako ezaugarri-multzoa ez dira, eta esplizituki gaitu behar dira. Protokolo bakoitzak portu independentea entzuten du, eta konfiguragarriko aurrizki bidez bere tekla-espazioa bereizten du, TiKV talde bakarrak AnyDB instantzia anitzak elkar erasotzen gabe hartzeko.

| Protokoloa | Lehenetsitako portua | Ezaugarri-bandera | Lehenetsitako egoera | Konpatibiltasuna eta erreplikazio-eremua |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Gaituta | PostgreSQL 19 protokoloa eta `pgoutput`-n oinarritutako bidelarren logiko erreplikazioa |
| Valkey(Redis) | `6379` | `valkey` | Gaituta | Valkey 9.2 protokoloa (lehenetsita RESP2, `HELLO 3` bidez RESP3-ra igoa), Lua 5.1/funtzioak (lehenetsita RESP2, `setresp(3)` bidez RESP3 gaitua) eta `PSYNC2`/AOF erreplikazioa |
| MariaDB(MySQL) | `3306` | `mariadb` | Desgaituta, bide-irudia | MariaDB 13.2 protokoloa eta bidelarren Binlog erreplikazioa |
| Oracle(IvorySQL) | `1521` | `oracle` | Desgaituta, bide-irudia | [IvorySQL](https://github.com/IvorySQL/IvorySQL)-n oinarritutako semantika, TNS protokoloa eta logiko aldaketa-erroa |

Iturri irekiko aplikazioen eta kudeaketa tresnen lan-urrats nagusiekin konpatibiltasuna estaltzen duten muturretik-muturra erregrako probak; xehetasunez, [compat](https://atomgit.com/anydb/compat)-en.

## Kopia eta urruneko babeskopia

Protokolo bakoitzaren erreplikazio-lurre natiboak kontsumituz, AnyDB-k datuak kopiatzen gisa sinkronizatu ditzake, datuabari nagusi existenteak edo aplikazio-kodea aldatu gabe:

- Urruneko kalamitate-babes babeskopia: datuzentroen arteko goiko mailako datuabari nagusiko aldaketak har ditzake, eta TiKV talde berean modu iraunkorrean gordetzen ditu.
- Irakurketa soil eta txosten kargatzearen banaketa: irakurketa soileko eragintza-eskaerak, estatistika-esportazioa eta babeskopia-ekarpenak kudeatzen ditu, jatorrizko datuabari nagusiko karga araintzeko.
- Bidelarren zirkuitu prebentzioa eta fasekatutako ebaketa: transakzio-jatorri identifikadoreak erreplikazio-zirkuituak saihesteko, migrazio aldian idazketa bikoizten konparaketa eta ebaketa-probak babesten du.

## Anitz-sutengea eta gobernantza

- Antolamendu eta datuabari bereizketa: `u64` antolamendu-identifikatzaileak eta `u64` datuabari-identifikatzaileak onartzen ditu. Antolamendu inaktibo bakoitzak 1 KB metadata inguru besterik ez du kontsumitzen, ez du hilaba zehatzik edo Region hutsik banatzen.
- Konektioen eskaladorea eta egoera-segatzea: [hio](https://crates.io/crates/hio) bidez nukleo-bakarrik lotuta eta segale gabeko saregari gertakari-zikloa lortzen du. Konektio inaktiboen egoera segatu eta geldiarazi daitezke, memoria oinarrizkoa maila arrazoitzeko murrizteko.
- Maila lauko denbora-muga kudeaketa: antolamendu, datuabari, erabiltzaile eta saio mailen artean txiki den balio ez-nolako bala denbora-muga gisa erabiltzen du, eskaera motelak eta transakzio luzeak murrizte bateratu batekin.
- Erabilera-neurtzea eta kostu-repartzea: antolamendu, datuabari eta erabiltzailearen arabera denbora errealean irakurketa/idazketa, kalkulu eta gordetzerako erabilerak zenbatzen ditu, antolamendu anitzeko ordainketa-sistemak eraikitzeko.

## Eskala oso handiko konteinerrak eta txinatar hizkuntzako hitz-bat-bat

- Ehun milioika mailako kontainer gordetzea: Valkey (Redis) barneko Hash, Set, ZSet, List, Stream eta Bitmap konteinerrak bertsioa duten azpitekletzat zatitu eta TiKV-n gordetzen dira. Kontainer handiak bertsio-truke eta asinkrono atzealdeko garbiketa konbinatuta ezabatzen dira, eta blokeo ilara piztea aldaketa-erroa eta nukleo arteko jakinarazpenek eragiten dute.
- Txinatar hizkuntzako hitz-bat-bat eta testu osoen bilatzailea: SQL testu osoen bilatzailea eta Valkey Search biek [mcut](https://crates.io/crates/mcut) erabiltzen dute txinatar hizkuntzako hitz-bat-batrako, eta [lexf](https://crates.io/crates/lexf) erabiltzen dute morfoa normalizaziorako inbertitu indizeak eraikitzeko.

## Bide-irudia: MariaDB eta Oracle

Fase honetan erabiltzaileetarako entregatutako eskualdea PostgreSQL, Valkey eta partekatutako oinarrizko osagaiak barne hartzen ditu. MariaDB eta Oracle-ren protokoloak, dialektak, sistemaren ikuspegiak, erreplikazioa eta konpatibiltasun-multzoak kode-ordainkian eta erregrako probako atean daude oraindik, baina lehenetsitako argitaldian ez dira barne hartzen:

- `app/srv` eta `app/embed`-ren lehenetsitako Cargo ezaugarriek `pg`, `valkey`, `builtin_all` eta `pg_abi` besterik ez dute; MariaDB edo Oracle eraikitzeko, `mariadb` edo `oracle` ezaugarriak esplizituki gaitu behar dira.
- Kontainer eta garapen lokalaren konfigurazioak lehenetsita `mariadb.enabled` eta `oracle.enabled` `false`-ra ezartzen ditu; integrazio zehatzeko konfigurazioak berriz gaitu ditzakete.
- Lan-txartel erlazionatuak `issue/next/` direktorioan daude, konpatibiltasun-multzoa, kudeaketa, erreplikazioa, ekosisteman aplikazioak eta errendimendua maila bezalako taleretan taldatuta. Orain duen lerro nagusiek oraindik ez diete garapen paralelo bide bat eskaintzen.
- `./test.sh` eta `./sh/clippy.sh` oraindik `--all-features` erabiltzen dute; beraz, bi motorretarako proba existenteak erregrako probako atea izaten jarraitzen dute, ez orain duen hartzeko helburu gisa.

Berriz gaitzeko, PostgreSQL, Valkey eta partekatutako oinarrizko osagaien P0/P1 geldialdiko lanak lehenengo amaitu behar dira, erabiltzeko aplikazio erreal bat helburu bide reproduziblea eskaintzea, eta ziurtatu ez dutela berriz partekatutako exekutorea edo protokolo-bideak hartzen.

## Moduluen egitura

| Direktorioa | Zeregina |
| --- | --- |
| `core/` | Protokoloarekin zerikusia ez duten motak, marko kodeztaketa, aritmetika kodeztaketa, tupleen seriarizazioa, testu osoen oinarrizko egiturak eta adierazpen bektoreak baloratzea |
| `net/` | Protokoloen artean partekatutako sare-primitiboak eta entzuleen muntaketa |
| `kv/` | TiKV gRPC transferentzia-maila, lankide-prozesadoreak, fluxu-kudeaketa, Keyspace euskarriak eta transakzio koordinazioa |
| `engine/` | Direktorio metadatuak, AutoID, indizeak, transakzio-gordetzailea, online DDL, partizioak, testu osoen bilatzailea, antolamendu-katalogoa, erabilera-neurtzea eta aldaketa-hartzailea |
| `sql/` | SQL dialektak, adierazpen bitartekoa, plangintzaren optimizazioa, exekutzailea, makina birtuala eta triggerrak |
| `db/pg/` | PostgreSQL protokoloa, analisila, loturak, sareko sarbidea, motorra, sistemako ikuspegiak eta erreplikazio logikoa |
| `db/valkey/` | Valkey protokoloa, biltegiratzea, zerbitzaria, erreplikazioa, ilarak, Lua, JSON eta bilaketa |
| `db/mariadb/`、`db/oracle/` | Bideorrian dauden MariaDB eta Oracle protokoloak eta haien inplementazioak |
| `plugin/` | Barneko hedapen-pluginak eta PG C ABI-rekin bateragarriak diren egokitzailak |
| `app/` | Sarbideko exekuzio-denborako ingurunea, zerbitzuetako demonioak, kudeaketa-interfazea eta komando-lerroko tresnak |
| `dev/` | Proba-ordezkariak eta garapenerako exekuzio-denborako laguntzaileak |
| `tests/` | Funtsezko bateragarritasun-ebaluazioak eta muturretik muturrerako baliozkotze-proben kasuak |

## Abiarazpen azkarra konteinerrak erabiliz

Klonatu [AnyDB konteinerrak bideratzeko biltegi independentea](https://github.com/anydb-run/docker), eta abiarazi egingo duzu, klik bakar batez, erakusteko klusterra edo barneko kontrol-panela duen tokiko garapen-ingurunea:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Funtsezko kluster minimoa (datuak ./data/pd eta ./data/tikv direktorioetan iraunkortasunez gordetzen)
./up.js

# Edo abiarazi klik bakar batez tokiko garapen-ingurunea, zeinak ez duen pasahiderik behar duen pgAdmin 4 eta phpMyAdmin kontrol-panelak barne hartzen baititu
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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: motor guztiek partekatutako API v2-ko giltza-espazioaren prefijoa.
- `node_id`: kalkulu-nodoaren zenbaki global eta bakarra.
- `auto_create_keyspace`: giltza-espazioa ez badago, automatikoki sortu behar den ala ez PD bidez.
- `worker_core_cnt`: lan-nukleoen kopurua. Sistemak automatikoki esleitzen du nuklio osagarri bat, CDC eta GC prozesuetarako infraestruktura-nukio gisa.
- `admin_listen`: kudeaketa-interfazearen eta monitorizazio-metrikentzako entzun-helbidea.
- `default_org_timeout`: erakundebide berriarentzako denbora-muga lehenetsia, milisegundotan (`0` balioak mugarik ez duela adierazten du).
- `tls_mode`: transferentziaren segurtasun-modua; `disabled`, `allow` eta `require` balioak onartzen ditu, eta azken bien kasuan `tls_cert` eta `tls_key` biak konfiguratu behar dira.
- `pg`, `mariadb`, `oracle`, `valkey`: motor bakoitzaren konfigurazio-sektore independenteak; `enabled` parametroak entzun-zerbitzua pizten edo itzaltzen du, eta `plain_listen` parametroak testu arrunteko entzun-helbidea konfiguratzen du.
- `valkey.inline_value_max_byte`: balioak barruan gordetzeko tamana-maximoa; muga hori gaindituz gero, bloke-etorbideera pasatzen dira.
- `tikv.pd_endpoint_li`: PD nodoen helbiden zerrenda, komaz bereizita.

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
