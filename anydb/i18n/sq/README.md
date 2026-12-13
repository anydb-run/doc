# AnyDB

AnyDB është bazë të dhënash distributive me shumë protokolle, e shkruar plotësisht në Rust, e ndërtuar mbi ruajtjen e çelës-mesazh [TiKV](https://github.com/tikv/tikv) dhe planifikimin pa bllokim për çdo bërës; është natyrisht e përputhshme me katër protokollët: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) dhe Valkey(Redis).

Bashkon shumë protokolle në një platformë të përbashkët ruajtjeje distributive, shumë-klienti dhe matjeje, duke shmangur mbajtjen e veçme të klasterëve për çdo motor; gjithashtu mbështet zgjerim horizontal të butë nën shumëmijëra shkallë dhe menaxhim të lidhjeve bosh në nivelin e shumëqind-mijëra.

Përveç se funksionon si bazë kryesore e pavarur, AnyDB mund të montohet drejtpërdrejt si bazë ndjekëse për bazat ekzistuese kryesore PostgreSQL(PG), MariaDB(MySQL), Oracle, Valkey(Redis), për backup në vende të ndryshme, ndarje vetëm-për-lexim të analizave dhe migrim progresiv.

## Mbështetja e protokollëve

Shërbyesi aktivizon parazem të gjitha protokollët, të cilët mund të priten sipas nevojës përmes çelëseve veçori Cargo; çdo protokol i dëgjon një port të pavarur dhe i ndan Keyspace-in e vetëm sipas parafiksit të konfigurueshëm, prandaj një klaster i vetëm TiKV mund të mbajë disa instance AnyDB pa ndërhyrje midis tyre.

| Protokolli | Porti parazem | Çelësi veçori | Gjetësia dhe gjetësia e kopjimit |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Protokoli PostgreSQL 19 dhe kopjim i dydrejtës logjik `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Protokoli MariaDB 11.8 dhe kopjim i dydrejtës Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Semantika sipas [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokoli TNS dhe rrjedha logjike e ndryshimeve |
| Valkey(Redis) | `6379` | `valkey` | Protokoli Valkey 9.2 (parazem RESP2, mbështet `HELLO 3` për të kaluar në RESP3), Lua 5.1/Function (parazem RESP2, mbështet `setresp(3)` për të aktivizuar RESP3) dhe kopjim `PSYNC2`/AOF |

Testet e regressit fund-në-fund për gjetësinë e procesit kryesor, aplikacionet me burim të hapur dhe mjetet e anës së administrimit gjenden në [compat](https://atomgit.com/anydb/compat).

## Baza ndjekëse dhe backup në vende të ndryshme

Duke u mbështetur në rrjedhat natyrale të kopjimit të çdo protokollit, AnyDB mund të sinkronizojë të dhënat si bazë ndjekëse pa ndryshuar bazat kryesore ekzistuese të biznesit e kodin e aplikacioneve:

- Backup me tolerim të dështimit në vende të ndryshme: abonim i ndryshimeve të bazës kryesore të lartë përmes dhomave të ndryshme makinash, persistim i qendrueshëm në të njëjtën klaster TiKV.
- Ndarje vetëm-për-lexim dhe raporte: pranon kërkesat vetëm-për-lexim të biznesit, eksportin e statistikave dhe tërheqjen e backup-ave, duke ulur presionin mbi bazën kryesore origjinale.
- Mbrojtje bidireksionale nga cikli i kopjimit dhe kalim me shkallë: identifikimi i burimit të transaksioneve shmang kopimin ciklik; mbështet krahasimin e shkrirjes dyfish gjatë migrimit dhe ushtrimin e kalimit.

## Shumë-klienti dhe qeverisje

- Izolimi i klientëve dhe bazave të dhënave: mbështet identifikues klienti me nivelin `u64` dhe identifikues bazës me nivelin `u64`; klienti bosh zënë vetëm rreth 1 KB metadega, pa alokime të thread-ve të pavarur ose Region-e bosh.
- Orkestri i lidhjeve dhe dehidratim: bazuar në [hio](https://crates.io/crates/hio), implementon lidhjen për çdo bërës dhe buçikën e ngjarjeve rrjete pa bllokim; gjendja e lidhjeve bosh mund të dehidratojë dhe të parkohet për të kontrolluar nivelin minimal të memorisë.
- Qeverisje e kohekëmbimit me katër nivele: merret vlera më e vogël jo-zero nga katër shtresat (klient, bazë, përdorues, sesion) si kufi i kohekëmbimit, duke kontrolluar uniformisht kërkesat e ngadalta dhe transaksionet e gjata.
- Ndarja e fakturimit sipas përdorimit: statistika në kohë reale e leximit/shkrirjes, llogaritjes dhe ruajtjes sipas klientit, bazës dhe përdoruesit, për të lehtësuar ndërtimin e sistemit të fakturimit shumë-klient.

## Kontenat masive dhe ndarja e fjalëve në kinezisht

- Rruajtje e kontenave në nivelin e qindmijëra: Hash, Set, ZSet, List, Stream, Bitmap nën Valkey(Redis) ndahen sipas nën-çelëseve me versione dhe ruhen në TiKV; fshirja e kontenave të mëdhenj kryhet përmes ndërrimit të versionit me pastrim të asinkron në sfond; radhat bllokuese zgjohen përmes rrjedhave të ndryshimeve dhe njoftimeve mes bërësve.
- Ndarja e fjalëve në kinezisht dhe kërkesa tekste të plota: Kërkesa e tekstit të plotë SQL dhe kërkesa Valkey ndajnë [mcut](https://crates.io/crates/mcut) për ndarje fjalësh kineze dhe [lexf](https://crates.io/crates/lexf) për bashkim forma fjalësh, për ndërtimin e indekseve të anasjellta.

## Struktura e moduleve

| Katalogu | Përgjegjësia |
| --- | --- |
| `core/` | Tipet e pavarura nga protokolli, kodimi aritmetik, serializimi i tupleve dhe vlerësimi i shprehjeve me vektorë |
| `codec/` | Kodimi binar dhe mjetet e gjenerimit të kodit |
| `kv/` | Shtresa e transferimit gRPC e TiKV, kontrolli i rrjedhës, dora e Keyspace dhe koordinimi i transaksioneve |
| `engine/` | Metadega e katalogut, AutoID, indekset, ruajtja e transaksioneve, DDL online, particionet dhe kërkesa tekste të plota |
| `pg/` | Protokoli i vijës PostgreSQL, hyrja rrjet, SPI, kopjim logjik dhe shërbyesi |
| `sql/` | Analiza SQL, optimizuesi, gjenerimi i planeve ekzekutimi, pamjet e sistemit, gjuha e procedurave dhe shtypësit |
| `plugin/` | Pluginet e zgjerimit të brendshëm dhe adaptimi i përputhshmërisë me PG C ABI |
| `app/` | Koha e punimit e brendshme, procesi ruajtës i shërbimit dhe mjetet e komandave |
| `tests/` | Vlerësimi i gjetësisë kryesore dhe rastet e verifikimit fund-në-fund |

## Nisje e shpejtë e kontejnerit

Klononi [depozitën e pavarur për deploy-in e kontejnerit AnyDB](https://github.com/anydb-run/docker) për të provuar me një klikim një klaster demonstrues ose një mjedis zhvillimi lokal me konsolë të integruar:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Klasteri minimal demonstrues (të dhënat ruhen në ./data/pd dhe ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Ose niseni mjedisin e zhvillimit lokal me një klikim, me konsolën pgAdmin pa fjalëkalim
cd dev && ./up.js
```

Në rrjetet brenda vendit mund të përdorni adresën e AtomGit `https://atomgit.com/anydb/docker.git`; për më shumë konfigurime dhe shpjegime të parametrave, shihni [docker](https://atomgit.com/anydb/docker).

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

Skedari i konfigurimit përdor formatin [NestedText](https://nestedtext.org/) (analizohet nga [serde_nt](https://crates.io/crates/serde_nt)):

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

- `keyspace`: Emri i Keyspace-it të API v2.
- `auto_create_keyspace`: A duhet PD të krijojë automatikisht Keyspace-in kur mungon.
- `worker_core_cnt`: Numri i bërësve të punës; shtesësisht alokohen automatikisht 1 bërës i infrastrukturës për CDC dhe GC.
- `plain_listen`: Adresa e dëgjimit të shërbimit me tekst të thjeshtë.
- `admin_listen`: Adresa e dëgjimit për anën e administrimit dhe treguesit e monitorimit.
- `default_tenant_timeout`: Shablloni parazem i kohekëmbimit për klientët e rinj (milisekonda, `0` nënkupton pa kufizim).
- `tls_mode`: Mode i sigurisë së transferimit, mbështet `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: Lista e adresave të node-eve PD, të ndara me presje.

Rezultatet e testimit të ngarkesës së performancës dhe krahasimet shihen në [bench](https://atomgit.com/anydb/bench).
