# AnyDB

AnyDB është një bazë e dhënash e shpërndarë, me shumë protokole, e shkruar plotësisht në Rust. E ndërtuar mbi magazinën e vlerave me çelës [TiKV](https://github.com/tikv/tikv) dhe planifikimin pa bllokime për bërthamë, aktualisht ofron PostgreSQL (PG) dhe Valkey (Redis) si linja kryesore, ndërsa vazhdimisht po e forcon themelin e përbashkët të organizimit, katalogut, transaksioneve, indekseve dhe pastrimit të mbetjeve. MariaDB (MySQL) dhe Oracle (IvorySQL) mbajnë implementimet dhe testet e tyre, por janë të çaktivuara parazhurmësisht dhe janë zhvendosur te plani i rrugës.

Ajo bashkon protokole të shumta mbi një themel të vetëm të ruajtjes së shpërndarë, shumë-qirësisë dhe matjeje, duke eliminuar nevojën për të mbajtur klasterë të veçanta për motorë të ndryshëm. Gjithashtu, mbështon shkallëzim horizontal të rrjedhshëm deri në shkallën e dhjetëra milionesh dhe mund të mbajë miliona lidhje në gjendje pritjeje.

Përveç se të punojë si bazë e dhënash kryesore e pavarur, AnyDB mund të bashkohet drejtpërdrejt si kopje e një baze kryesore ekzistuese PostgreSQL (PG) ose Valkey (Redis) për rezervë jashtë-siti, shkarkim të analizave vetëm-për-lexim dhe migrim inkremental. Aftësitë e njëjta për MariaDB dhe Oracle vazhdojnë të jenë në planin e rrugës.

## Mbështetja e Protokolleve

PostgreSQL dhe Valkey janë të aktivizuara në serverin në mënyrë parazhurmuese dhe mund të reduktohen selektivisht duke përdorur shenjat e veçorive të Cargo. MariaDB dhe Oracle nuk përbëjnë pjesë të paketës parazhurmuese të veçorive dhe kërkojnë një përfshirje të qartë. Çdo protokol dëgjohet në një port të veçantë dhe e izolon hapësirën e vetë të çelëseve duke përdorur një paraprak të konfigurueshëm, duke lejuar që një klaster i vetëm TiKV të mbajë disa instanca AnyDB pa ndërhyrje.

| Protokolli | Porta e parazgjedhur | Flamuri i veçorisë | Gjendja e parazgjedhur | Përputhshmëria dhe fushëveprimi i replikimit |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | E aktivizuar | Protokolli PostgreSQL 19 dhe replikim logjik dykahësh përmes `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | E aktivizuar | Protokolli Valkey 9.2 (RESP2 si parazgjedhje, me përmirësim në RESP3 përmes `HELLO 3`), Lua 5.1/Funksion (RESP2 si parazgjedhje, me RESP3 të aktivizuar përmes `setresp(3)`), dhe replikimi `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Çaktivizuar, në plan | Protokolli MariaDB 11.8 dhe replikim Binlog dykahësh |
| Oracle(IvorySQL) | `1521` | `oracle` | Çaktivizuar, në plan | Semantika e bazuar në [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokolli TNS dhe rrjedhat logjike të ndryshimeve |

Testet e regresionit nga fundi në fund që mbulojnë përputhshmërinë e rrjedhës bazë të punës me aplikacione me burim të hapur dhe mjete administrimi janë të disponueshme në [compat](https://atomgit.com/anydb/compat).

## Replika dhe kopje rezervë jashtë lokacionit

Duke përtypur rrjedhën vendase të replikimit të çdo protokoli, AnyDB mund të sinkronizojë të dhënat si replikë pa ndryshuar bazat ekzistuese të të dhënave primare as kodin e aplikacionit:

- Rezervë për rikuperim nga katastrofat jashtë vendndodhjes: abonohuni ndaj ndryshimeve nga një primar lart në qendrat e të dhënave dhe ruajini ato qendërisht në të njëjtin klaster TiKV.
- Zbrazje e leximeve të vetëm dhe e raportimit: trajtoni pyetjet e vetëm-lexim të biznesit, eksportet statistikore dhe tërheqjet e rezervave për të zvogëluar ngarkesën mbi primarin burim.
- Parandalimi i cikleve dypalëshe dhe kalimi fazor: përdorni identifikuesit e origjinës së transaksioneve për të parandaluar cikle replikimi, me mbështetje për krahasime të shkrimeve të dyfishta dhe ushtrime kalimi gjatë migrimit.

## Multi-Tenancy dhe Qeverisje

- Veçimi i organizatës dhe i bazës së të dhënave: mbështet identifikuesit `u64` të organizatës dhe identifikuesit `u64` të bazës së të dhënave. Një organizatë e padive konsumon vetëm rreth 1 KB metadatash dhe nuk i caktohen fije të dedikuara as Rajone bosh.
- Programimi i lidhjeve dhe dehidratimi: zbaton fiksimin sipas bërthamës dhe qarqe të ngjarjeve të rrjetit pa kyçje duke përdorur [hio](https://crates.io/crates/hio). Gjendja e lidhjeve të padive mund të dehijatohet dhe të parkohet për të mbajtur nën kontroll nivelin minimal të memorisë.
- Qeverisje e kohëzgjatjes me katër nivele: vlera më e vogël jo-zero mes niveleve të organizatës, bazës së të dhënave, përdoruesit dhe seancës përdoret si kufi kohëzgjatjeje, duke ofruar kufizime të njëtrajtshme për pyetjet e ngadalta dhe transaksionet me zgjatje të gjatë.
- Matja e përdorimit dhe ndarja e kostove: ofron statistika në kohë reale për leximet dhe shkrimet, llogaritjen dhe përdorimin e ruajtjes sipas organizatës, bazës së të dhënave dhe përdoruesit, duke e bërë të lehtë ndërtimin e një sistemi faturimi për shumë organizata.

## Kontejnerë në shkallë masive dhe ndarja e fjalëve kineze

- Ruajtja për qindra miliona kontejnerë: kontejnerët Hash, Set, ZSet, List, Stream dhe Bitmap në Valkey (Redis) ndahen në nën-çelësa me versione dhe ruhen në TiKV. Kontejnerët e mëdhenj fshihen përmes ndërrimit të versioneve të kombinuar me pastrim asinkron në sfond, ndërsa zgjimet për radhët bllokuese nxitohen nga rrjedhat e ndryshimeve dhe njoftimet ndërbërthamore.
- Ndarja e fjalëve kineze dhe kërkimi i plotë i tekstit: si kërkimi i plotë i tekstit në SQL, ashtu edhe Valkey Search përdorin [mcut](https://crates.io/crates/mcut) për ndarjen e fjalëve kineze dhe [lexf](https://crates.io/crates/lexf) për normalizimin e formave të fjalëve për të ndërtuar indekse të kundërta.

## Harta rrugore: MariaDB dhe Oracle

Ambiti i dorëzimit i dukshëm për përdoruesit në këtë fazë është PostgreSQL, Valkey dhe baza e përbashkët. Suite-t e protokollit, dialektit, pamjeve të sistemit, replikimit dhe përputhshmërisë për MariaDB dhe Oracle mbeten në repozitor dhe në portën e regresionit, por nuk janë pjesë e shpërndarjes parazgjedhore:

- Veçoritë parazgjedhore të Cargo për `app/srv` dhe `app/embed` përmbajnë vetëm `pg`, `valkey`, `builtin_all` dhe `pg_abi`; ndërtimi i MariaDB ose Oracle kërkon veçorinë e qartë `mariadb` ose `oracle`.
- Konfigurimet e kontejnerit dhe të zhvillimit lokal i vendosin `mariadb.enabled` dhe `oracle.enabled` si `false` parazgjedhje; konfigurimet e përcaktuara të integrimit mund t'i aktivizojnë sërish.
- Kartat e detyrave të tyre ndodhen nën `issue/next/`, të grupuara sipas suite-s së përputhshmërisë, administrimit, replikimit, aplikacioneve të ekosistemit dhe performancës. Vija kryesore aktuale nuk dërgon rrugë paralele për to.
- `./test.sh` dhe `./sh/clippy.sh` vazhdojnë të përdorin `--all-features`, prandaj testimet ekzistuese për të dy motorët mbeten një portë kundër regresionit dhe jo një objektiv pranimi aktual.

Riaktivizimi i tyre kërkon zbarkimin e listës së pritur P0/P1 të PostgreSQL, Valkey dhe bazës së përbashkët, sigurimin e të paktën një rrugë pranimi të riprodhueshme për aplikacione reale dhe konfirmimin se ato nuk marrin përsipër sërish rrugët e përbashkëta të ekzekutuesit ose të protokollit.

## Struktura e moduleve

| Direktori | Përgjegjësitë |
| --- | --- |
| `core/` | Lloje të pavarura nga protokoll, kodim aritmetik, serializim i tuple-ve dhe vlerësim i vektorizuar i shprehjeve |
| `codec/` | Mjete për kodim binar dhe gjenerim kodi |
| `kv/` | Shtresa e transportit gRPC e TiKV, kontrolli i rrjedhës, trajtimet e Keyspace dhe koordinimi i transaksioneve |
| `engine/` | Metadëhen e katalogut, AutoID, indekse, ruajtje transaksionale, DDL në linjë, ndarje dhe kërkim i plotë tekstual |
| `pg/` | Protokollin e rrjetit të PostgreSQL, hyrjen në rrjet, SPI, replikimin logjik dhe serverin |
| `sql/` | Analiza e SQL, optimizuesi, gjenerimi i planeve të ekzekutimit, pamjet e sistemit, gjuhët procedurale dhe nxitësit |
| `plugin/` | Pluginet e zgjerimeve të integruara dhe përshtatësit e përputhshmërisë me PG C ABI |
| `app/` | Rrethi i integruar, demoni i shërbimit dhe mjetet e linjës së komandave |
| `tests/` | Vlerësime të përputhshmërisë së bazës dhe raste testimi të vlefshme nga skaji në skaj |

## Fillimi i shpejtë me kontejnerë

Klononi repozitorin e pavarur [të deploy-imit të kontejnerëve AnyDB](https://github.com/anydb-run/docker) për të ngritur me një klikim një klaster demonstrues ose një mjedis lokal zhvillimi me konsolë të integruar:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Klaster minimal bazik (përbajtshmëria e të dhënave e montuar në ./data/pd dhe ./data/tikv)
./up.js

# Ose niseni mjedisin lokal të zhvillimit me një klikim, me pgAdmin 4 pa fjalëkalim dhe konsolën phpMyAdmin
./dev.js
```

Për rrjetet në Kinën kontinentale, mund të përdorni URL-në e AtomGit `https://atomgit.com/anydb/docker.git` në vend; shihni [docker](https://atomgit.com/anydb/docker) për më shumë informacion mbi opsionet dhe parametrat e konfigurimit.

## Ndërtimi dhe ekzekutimi

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Skedat e konfigurimit përdorin formatin [NestedText](https://nestedtext.org/) dhe analizohen nga [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace`: Emri i Keyspace-ut për API-në v2.
- `auto_create_keyspace`: a nëse Keyspace-i duhet të krijohet automatikisht përmes PD-së nëse mungon.
- `worker_core_cnt`: Numri i bërthamave të punëtorëve. Një bërthamë shtesë infrastrukturore alokohet automatikisht për CDC-në dhe GC-në.
- `plain_listen`: Adresa e dëgjimit për shërbimet në tekst të thjeshtë.
- `admin_listen`: Adresa e dëgjimit për ndërfaqen e administrimit dhe metrikat e monitorimit.
- `default_org_timeout`: Shablloni parazgjedhur i kohëzgjatjes për organizatat e reja, në milisekonda (`0` do të thotë pa kufizim).
- `tls_mode`: Mënyra e sigurisë së transportit; mbështet `disabled`, `allow` dhe `require`.
- `tikv.pd_endpoint_li`: Listë e ndarë me presje e adresave të nyjeve PD.

Shihni [bench](https://atomgit.com/anydb/bench) për testet e stresit të performancës dhe rezultatet krahasuese.
