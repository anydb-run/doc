<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klikoni për të provuar bazën e të dhënave të shpërndarë me protokolle të shumta AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB është një bazë të dhënash me protokolle të shumta, e shkruar plotësisht në Rust, e ndërtuar mbi një ndërfaqe të unifikuar ruajtjeje çelës-vlerë, një runtime me një bërthamë, pa kyçje të përbashkëta dhe një motor lokal ruajtjeje me dendësi të lartë.

Ajo integron protokolle të shumta mbi një motor të unifikuar ruajtjeje, mbështet multitenancën dhe matjen e përdorimit, duke eliminuar nevojën për të mirëmbajtur instanca të veçanta për motore të ndryshme. Mbështet shkallëzim të rrjedhshëm dhe pezullimin e dehidratimit të miliona lidhjeve të papërdorura.

Përveç funksionimit si bazë primare autonome, AnyDB mund të instalohet edhe drejtpërdrejt si replikë e një baze primare ekzistuese PostgreSQL (PG) ose Valkey (Redis), për kopje rezervë jashtë vendndodhjes, shkarkim të analizave vetëm për lexim dhe migrim incremental. Funksionalitete të ngjashme për MariaDB dhe Oracle janë ende në planin e zhvillimit.

## Mbështetja e Protokolleve

PostgreSQL dhe Valkey janë të aktivizuara në server si parazgjedhje dhe mund të çaktivizohen sipas kërkesës përmes flamujve të veçorive të Cargo. MariaDB dhe Oracle nuk bëjnë pjesë në grupin parazgjedhor të veçorive dhe duhet të aktivizohen shprehimisht. Çdo protokoll dëgjon në portin e vet dhe izolon intervalin e tij të dedikuar të të dhënave përmes parashtesave të hapësirës së çelësave, duke lejuar që një instancë e vetme të mbajë shumë hapësira pune pa ndërhyrje ndërmjet tyre.

- PostgreSQL (`pg`, e aktivizuar si parazgjedhje, porti parazgjedhor `5432`): protokoll PostgreSQL 19 dhe replikim logjik dydrejtimësh bazuar në `pgoutput`.
- Valkey (`valkey`, e aktivizuar si parazgjedhje, porti parazgjedhor `6379`): protokoll Valkey 9.2 (RESP2 si parazgjedhje, i përditësuar në RESP3 përmes `HELLO 3`), Lua 5.1/funksione (RESP2 si parazgjedhje, RESP3 i aktivizuar përmes `setresp(3)`) dhe replikim `PSYNC2`/AOF.
- MariaDB (`mariadb`, e çaktivizuar si parazgjedhje, në planin e zhvillimit, porti parazgjedhor `3306`): protokoll MariaDB 13.2 dhe replikim Binlog dydrejtimësh.
- Oracle (`oracle`, e çaktivizuar si parazgjedhje, në planin e zhvillimit, porti parazgjedhor `1521`): semantike e bazuar në [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokoll TNS dhe rrjedha logjike ndryshimesh.

Testime regresive nga skaji në skaj që mbulojnë përputhshmërinë me rrjedhat kryesore të punës të aplikacioneve me burim të hapur dhe mjeteve të menaxhimit; shihni [compat](https://atomgit.com/anydb/compat) për hollësi.

## Replicimi & Backup jashtë vendndodhjes

Duke përpunuar rrjedhat vendase të replicimit të çdo protokolli, AnyDB mund të sinkronizojë të dhënat si një replikë pa ndryshuar bazat ekzistuese të të dhënave kryesore apo kodin e aplikacionit:

- Backup për rikuperim nga katastrofat ndërqendra të të dhënave: Abonohuni ndaj ndryshimeve në bazat kryesore të të dhënave burimore nëpër qendra të ndryshme të të dhënave dhe ruajini ato në magazinën e unifikuar çelës-vlerë.
- Zbrazje e ngarkesës për lexim të vetëm dhe raportim: Përballojë kërkesat e biznesit që kërkojnë vetëm lexim, eksportet e statistikave dhe tërheqjet e backup-it për të zvogëluar ngarkesën mbi burimin kryesor.
- Parandalimi i cikleve dypalëshe dhe kalimi në faza: Përdorni identifikuesit e origjinës së transaksioneve për të parandaluar cikle replicimi, duke mbështetur krahasimin e shkrimeve dypalëshe dhe provat e kalimit gjatë migrimit.

## Multi-Tenancy dhe Qeverisje

- Veçimi i organizatave dhe i bazave të të dhënave: Mbështet identifikuesit e organizatave `u64` dhe identifikuesit e bazave të të dhënave `u64`. Një organizatë e padive konsumon afërsisht 1 KB metadatash dhe nuk alokon telas apo arenat e dedikuara.
- Programimi i lidhjeve dhe dehidratimi i gjendjes: Lidhjet me bërthamë dhe qarqet e ngjarjeve të rrjetit pa kyçje janë implementuar përmes [hio](https://crates.io/crates/hio). Gjendja e lidhjeve të padive mund të dehidratohet dhe të pezullohet për ta mbajtur bazën e përdorimit të memories brenda kufijve të arsyeshëm.
- Menaxhim i kohës së pritjes në katër nivele: Vlera më e vogël jozero mes niveleve të organizatës, bazës së të dhënave, përdoruesit dhe seancës shërben si kufi i kohës së pritjes, duke vendosur një kufizim të njëjtë për kërkesat e ngadalta dhe transaksionet me kohëzgjatje të gjatë.
- Matja e përdorimit dhe ndarja e kostove: Përdorimi për lexim/shkrim, llogaritje dhe ruajtje monitorohet në kohë reale për çdo organizatë, bazë të dhënash dhe përdorues, duke lehtësuar sistemet e faturimit për shumë organizata.

## Kontejnerë ultra të mëdhenj & ndarja e fjalëve në kinezisht

- Ruajtje kontejnerësh në shkallën e qindra milionëve: Kontejnerët Hash, Set, ZSet, List, Stream dhe Bitmap në Valkey (Redis) zbërthehen në nën-çelësa me versione dhe ruhen në magazinën çelës-vlerë. Kontejnerët e mëdhenj fshihen përmes ndërprerjes së versioneve së bashku me pastrimin asinkron në sfond, ndërsa zgjimet e radhëve bllokuese nxitohen nga rrjedhat e ndryshimeve dhe njoftimet ndërbërthamore.
- Ndarja e fjalëve në kinezisht dhe kërkimi i plotë i tekstit: Si kërkimi i plotë i tekstit në SQL, ashtu edhe Valkey Search përdorin [mcut](https://crates.io/crates/mcut) për ndarjen e fjalëve në kinezisht dhe [lexf](https://crates.io/crates/lexf) për lemmatizimin, për të ndërtuar indekse të përmbysura.

## Harta rrugore: MariaDB & Oracle

Fusha e dorëzimit për përdoruesit në këtë fazë përfshin PostgreSQL, Valkey dhe infrastrukturën e përbashkët. Protokollat, dialektet, pamjet e sistemit, replikimi dhe grupet e përputhshmërisë për MariaDB dhe Oracle mbeten në bazën e kodit dhe në portat e testeve të regresionit, por nuk përfshihen në shpërndarjen parazgjedhore:

- Veçoritë parazgjedhore të Cargo për `app/srv` dhe `app/embed` përfshijnë vetëm `pg`, `valkey`, `builtin_all` dhe `pg_abi`; ndërtimi i MariaDB ose Oracle kërkon aktivizimin e qartë të veçorisë `mariadb` ose `oracle`.
- Konfigurimet e zhvillimit në kontejnerë dhe lokale i caktojnë parazgjedhurisht `mariadb.enabled` dhe `oracle.enabled` vlerën `false`; profilet e dedikuara të integrimit mund t’i riaktivizojnë ato.
- Kartat përkatëse të detyrave ndodhen nën `issue/next/`, të grupuara sipas kategorive si grupet e përputhshmërisë, administrimi, replikimi, aplikacionet e ekosistemit dhe performanca. Asnjë pistë paralele zhvillimi nuk u është caktuar atyre në linjën kryesore aktuale.
- `./test.sh` dhe `./sh/clippy.sh` ende përdorin `--all-features`, ndaj testet ekzistuese për të dy motorët mbeten si porta të testeve të regresionit, jo si kritere aktuale pranimi.

Për t’i riaktivizuar ato, së pari duhet të përfundohen elementet e backlog-ut P0/P1 për PostgreSQL, Valkey dhe infrastrukturën e përbashkët, duhet të sigurohet të paktën një rrugë pranimi e riprodhueshme me aplikacion real dhe duhet të konfirmohet se ato nuk do të konkurrojnë përsëri për ekzekutorët e përbashkët ose shtigjet e protokollit të përbashkëta.

## Struktura e moduleve

- `core/`: Llojet primitive të pavarura nga protokolli, kodimi aritmetik, serializimi i tupleve, infrastruktura e kërkimit të plotë dhe vlerësimi i shprehjeve në mënyrë vektoriale.
- `net/`: Primitivat e përbashkëta të rrjetit dhe montimi i dëgjuesve për protokolle të ndryshme.
- `kv/`: Ndërfaqja e unifikuar e ruajtjes (`spi`), formatet kompakte, motori lokal LSM, transaksionet MVCC, rrugëtimi i shard-eve, RPC dhe kompresimi asinkron.
- `engine/`: Metadatat e katalogut, AutoID, indeksat, ruajtja transaksionale, DDL-ja online, ndarja, kërkimi i plotë, drejtoria e organizatave, matja e përdorimit dhe kapja e ndryshimeve të të dhënave.
- `sql/`: Dialektet SQL, përfaqësimi i ndërmjetëm, optimizimi i planeve, ekzekutori, makina virtuale dhe nxitësit.
- `db/pg/`: Protokolli PostgreSQL, analizimi, lidhja, qasja në rrjet, motori, pamjet e sistemit dhe replikimi logjik.
- `db/valkey/`: Protokolli Valkey, ruajtja, serveri, replikimi, radhët, Lua, JSON dhe kërkimi.
- `db/mariadb/`, `db/oracle/`: Protokolli dhe zbatimet e MariaDB dhe Oracle janë në hartën rrugore.
- `plugin/`: Shtojcat e integruara të zgjerimit dhe adapterët e përputhshëm me PG C ABI.
- `app/`: Runtime-i i integruar, demonët e shërbimit, ndërfaqet e menaxhimit dhe mjetet e linjës së komandave.
- Stubra testimi dhe mjediset ndihmëse të zhvillimit.
- Rastet e testimi për vlerësimin bazë të përputhshmërisë dhe verifikimin fundorefund.

## Fillim i shpejtë me kontejnerë

Klononi [depozitën e pavarur të vendosjes së kontejnerit AnyDB](https://github.com/anydb-run/docker) për të ngritur me një komandë një mjedis lokal zhvillimi me një nyje ose me konsolë të integruar:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Shërbim minimal me një nyje (të dhënat ruhen në ./data/anydb)
./up.js

# Ose ngritni me një klikim një mjedis lokal zhvillimi që përfshin konsolat pgAdmin 4, phpMyAdmin dhe DbGate pa fjalëkalim
./dev.js
```

Për rrjetet në Kinën kontinentale, mund të përdorni adresën AtomGit `https://atomgit.com/anydb/docker.git` në vend; për më shumë informacion mbi opsionet dhe parametrat e konfigurimit, shihni [docker](https://atomgit.com/anydb/docker).

## Ndërtimi dhe ekzekutimi

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Ekzekutoni testimet

Ekzekutoni `./test.sh` në rrënjën e depozitës për të aktivizuar të gjitha veçoritë, për të ekzekutuar testimet e zakonshme dhe për të përmbledhur dështimet. Gjatë zhvillimit, përdorni `-p` për të zgjedhur paketat dhe `--test` për të zgjedhur grupet e testeve, duke shmangur kompilimin e testeve të panëfishta. Mund të shtoni në fund një fragment të emrit të një rasti testi.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Rastet e testimit të Valkey për lejet, komandat, rrjetin, pipeline-in dhe ruajtjen ndodhen përkatësisht në `access`, `command`, `network`, `pipeline` dhe `storage`. Vendosni rastet e reja të testimi në direktorin përkatës dhe regjistrojeni modulin në `main.rs`. Testet që kërkojnë një alokues global të pavarur duhet të kompilohen veçmas.

Ndërfaqja e menaxhimit ka hapësirën e vet të punës; ekzekutoni `./app/admin/test.sh` për të verifikuar lejet lokale dhe përdorimin e leximit/shkrimit. Shtimi i `--all` verifikon gjithashtu krijimin real të bazës së të dhënave, grupet e përllogaritjes dhe rrjedhat e matjes, por fillimisht duhet të ndërtoni `anydbd`.

### Konfigurim

Skedat e konfigurimit përdorin formatin [NestedText](https://nestedtext.org/) dhe analizohen nga [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: Parafiksi i hapësirës së çelësve i përbashkët për të gjitha motorët.
- `node_id`: Identifikuesi unik global i nyjes.
- `auto_create_keyspace`: Nëse hapësira e çelësve duhet të krijohet automatikisht nëse nuk ekziston.
- `worker_core_cnt`: Numri i bërthamave të punëtorëve. Sistemi alokon automatikisht një bërthamë shtesë infrastrukturore për CDC-në dhe GC-në.
- `admin_listen`: Adresa e dëgjimit për ndërfaqen e menaxhimit dhe metrikat e monitorimit.
- `default_org_timeout`: Shablloni parazgjedhës i kohëzgjatjes për organizatat e reja, në milisekonda (`0` do të thotë e pakufizuar).
- `tls_mode`: Mënyra e sigurisë së transportit; mbështet `disabled`, `allow` dhe `require`, dhe dy të fundit kërkojnë konfigurimin e të dyja `tls_cert` dhe `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Seksione të pavarura konfigurimi për secilin motor; `enabled` përcakton nëse dëgjuesi është i aktivizuar, ndërsa `plain_listen` konfiguron adresën e dëgjimit në tekst të thjeshtë.
- `valkey.inline_value_max_byte`: Madhësia maksimale për përfshirjen e drejtpërdrejtë të vlerave; vlerat që e tejkalojnë këtë kufizim kalojnë në rrugën me copa.

## Publikime të parakompiluar dhe ndërtime për platforma të ndryshme

Sa herë që ngarkohet një etiketë `pg-v*`, rrjedha e punës ndërton njëkohësisht paketime publikimi për gjashtë objektivë në Linux, macOS dhe Windows (MSVC) brenda një kontejneri Linux (`anydb.pg-<os>-<arch>.tar.zst` dhe `SHA256SUMS.txt`) dhe i publikon ato në GitHub Releases.

Procesi lokal i ndërtimeve provë, verifikimit dhe publikimit me një klikim:

```bash
# Kompiloni kryqëzor dhe verifikoni lokalisht të gjithë objektivët me Docker (në mënyrë parazgjedhëse përdor burimin pasqyrues `ci/env/local.env`)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Parapamje ose ekzekutim i publikimit me një klikim (përditëson VERSION, komiton, etiketon dhe ngarkon në GitHub përmes SSH)
./dist.js --dry-run
./dist.js
```

Për ndryshueset mjedisore shtresore (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), përditësimet e planifikuara të imazheve dhe dokumentacionin e skriptëve të rrjedhës së punës, shihni [Publikimi për platforma të ndryshme dhe integrimi i vazhdueshëm](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Për rezultatet e testeve të stresit dhe krahasimeve të performancës, shihni [bench](https://atomgit.com/anydb/bench).
