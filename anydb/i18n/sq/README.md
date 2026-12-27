<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sq/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sq/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sq/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sq/mobile.24.svg" width="100%" alt="Klikoni për të provuar AnyDB bazën e të dhënave distribu me shumë protokolle" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB është një bazë e të dhënave me shumë protokolle, e shkruar plotësisht në Rust, e ndërtuar mbi një ndërfase të unifikuar të ruajtjes me çelës-vlerë, një kohë ekzekutimi pa bllokim me ndarje të vetës dhe një motor ruajtjeje lokal me densitet të lartë.

Ajo integron disa protokolle mbi një bazë të përbashkët të motorit të ruajtjes, me shumë qira dhe matje përdorimi, pa nevojë për të mirëmbajtur instanca të pavarësa për çdo motor. Mbështet zgjerim të rrjedhshëm dhe suspendim të miliona lidhjeve inaktive.

Përveç funksionimit si bazë e dhënash kryesore e pavarur, AnyDB mund të lidhet drejtpërdrejt si kopje e bazave kryesore ekzistuese PostgreSQL (PG) ose Valkey (Redis), për backup në distancë, shkarkim të analizave vetëm-lexuese dhe migrim incremental. Funksionalitete të ngjashme për MariaDB dhe Oracle janë ende në hartën rrugore.

## Mbështetja e protokollëve

PostgreSQL dhe Valkey janë aktive në server në mënyrë të parazeshtur, mund të priten sipas nevojës përmes shenjavje të veçorive Cargo. MariaDB dhe Oracle nuk përbëjnë pjesë e grupit të veçorive të parazeshtura, duhet të aktivizohen eksplicitisht. Çdo protokoll dëgjon në një port të pavarur dhe i izolon intervalin e tij të të dhënave përmes prefiksit të hapësirës së çelësve, duke lejuar që e njëjta instancë të strehojë shumë hapësira pune pa ndërhyre me njëra-tjetrën.

- PostgreSQL (`pg`, aktiv në mënyrë të parazeshtur, port parazeshtur `5432`): protokoli i PostgreSQL 19 dhe riprodhim logjik dydrejtues bazuar në `pgoutput`.
- Valkey (`valkey`, aktiv në mënyrë të parazeshtur, port parazeshtur `6379`): protokoli Valkey 9.2 (RESP2 në mënyrë të parazeshtur, ngritje në RESP3 përmes `HELLO 3`), Lua 5.1/funksione (RESP2 në mënyrë të parazeshtur, aktivizim i RESP3 përmes `setresp(3)`) dhe riprodhim `PSYNC2`/AOF.
- MariaDB (`mariadb`, i çaktivizuar në mënyrë të parazeshtur, në hartë rrugore, port parazeshtur `3306`): protokoli MariaDB 13.2 dhe riprodhim Binlog dydrejtues.
- Oracle (`oracle`, i çaktivizuar në mënyrë të parazeshtur, në hartë rrugore, port parazeshtur `1521`): semantika bazuar në [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokoli TNS dhe rrjedha e ndryshimeve logjike.

Testet e regresit end-to-end që mbulojnë përputhshmërinë me rrjedhat kryesore të punës të aplikacioneve me burim të hapur dhe mjeteve të menaxhimit, shih [compat](https://atomgit.com/anydb/compat).

## Kopjet dhe backup-i në distancë

Duke marrë rrjedhat origjinale të replikimit të çdo protocolli, AnyDB mund të sinkronizojë të dhënat si kopje, pa ndryshuar bazën kryesore ekzistuese ose kodin e aplikacionit:

- Riprodhim i rezervës së largët: shkrimi ndryshimeve nga baza kryesore lartëshe në qendra të ndryshme të të dhënave, të cilat persistohen në hapësirën e përbashkët të çelës-vlerë.
- Shkarkimi i ngarkesave vetëm-lexuese dhe të raportimit: përpunon pyetjet vetëm-lexuese të biznesit, eksportet statistikore dhe tërheqjet e backup-ëve, duke zvogëluar ngarkesën mbi bazën kryesore burimore.
- Parandalimi i unazave dydrejtimëshe dhe kalimi në faza: përdor identifikuesit e burimit të transaksioneve për të parandaluar unazat e replikimit dhe mbështet krahasimin e shkrimeve të dyfishta gjatë migrimit si dhe provat e kalimit.

## Shumë-klienti dhe qeverisje

- Izolimi i organizatave dhe bazave: mbështet identifikues `u64` organizate dhe identifikues `u64` baze të të dhënave. Një organizatë inaktive konsumon vetëm rreth 1 KB metadata, pa shpallje thashëje të përkushtuara ose hapësira bosh.
- Programimi i lidhjeve dhe tharja e gjendjes: përdor [hio](https://crates.io/crates/hio) për lidhjen me çdo bërthamë dhe një cikël ngjarjesh rrjeti pa kyçje. Gjendja e lidhjeve të papërdorura mund të thahet dhe të pezullohet, për ta mbajtur bazën e përdorimit të memories brenda një intervali të arsyeshëm.
- Menaxhimi i skadencave në katër nivele: merr vlerën më të vogël jozero nga nivelet e organizatës, bazës së dhënave, përdoruesit dhe seancës si kufi i skadencës, duke vendosur kufizime të njëjta për pyetjet e ngadalta dhe transaksionet e gjata.
- Matja e përdorimit dhe shpërndarja e kostove: numëron në kohë reale përdorimin e leximit-shkrimit, llogaritjes dhe ruajtjes sipas organizatës, bazës së dhënave dhe përdoruesit, për të lehtësuar ndërtimin e sistemeve të faturimit me shumë organizata.

## Kontejnerë me shkallë jashtëzakonisht të madhe dhe ndarja e fjalëve në kinezisht

- Ruajtje me qindra milionë kontena: Hash, Set, ZSet, List, Stream dhe Bitmap kontena në Valkey (Redis) ndahen në nënçelës me versione dhe ruhen në hapësirën e çelës-vlerë. Kontena të mëdha fshihen përmes ndërrimi versionesh bashkuar me pastrim asinkron në sfond, ndërsa zgjim i radhëve bllokuese drejtohet nga rrjedha e ndryshimeve dhe njoftime mes thelve.
- Ndarja e fjalëve në kinezisht dhe kërkimi i plotë: si kërkimi i plotë SQL, ashtu edhe Valkey Search përdorin [mcut](https://crates.io/crates/mcut) për ndarjen e fjalëve në kinezisht dhe [lexf](https://crates.io/crates/lexf) për normalizimin e formave të fjalëve, për të ndërtuar indekse të përmbysura.

## Harta rrugore: MariaDB dhe Oracle

Në këtë fazë, dorëzimi për përdoruesit përfshin PostgreSQL, Valkey dhe komponentët bazë të përbashkët. Protokolli, dialekti, pamjet e sistemit, replikimi dhe grupet e testimit të përputhshmërisë për MariaDB dhe Oracle mbeten ende në depozitën e kodit dhe në kontrollet e regresit, por nuk do të përfshihen në versionet parazgjedhure:

- Veçoritë parazgjedhure Cargo të `app/srv` dhe `app/embed` përfshijnë vetëm `pg`, `valkey`, `builtin_all` dhe `pg_abi`; për të ndërtuar MariaDB ose Oracle duhet të aktivizohen shprehimisht veçoritë `mariadb` ose `oracle`.
- Konfigurimet e kontejnerëve dhe të zhvillimit lokal i vendosin parazgjedhurisht `mariadb.enabled` dhe `oracle.enabled` në `false`; konfigurimet e veçanta të integrit mund t'riaktivizojnë ato.
- Kartat përkatëse të detyrave ndodhen në direktorin `issue/next/` dhe janë grupuara sipas kategorive të grupeve të testimit të përputhshmërisë, menaxhimit, replikimit, aplikacioneve të ekosistemit dhe performancës. Rrjedha kryesore aktuale ende nuk u ka caktuar kanale zhvillimi paralele.
- `./test.sh` dhe `./sh/clippy.sh` vazhdojnë të përdorin `--all-features`, prandaj testet ekzistuese për të dy motorët mbeten si kontrolle të regresit, jo si objektiva aktualë pranimi.

Për t'i riaktivizuar ato, së pari duhet të përfundohen detyrat e prapambetura P0/P1 të PostgreSQL, Valkey dhe komponentëve bazë të përbashkët, të ofrohet të paktën një rrugë e riprodhueshme pranimi nga një aplikacion real dhe të konfirmohet se ato nuk do të zënë sërish ekzekutorët e përbashkët ose rrugët e protokollit.

## Struktura e moduleve

- `core/`: tipe bazë të pavarura nga protokoli, kodim aritmetik, serializim tuple, struktura bazë kërkimi me tekst të plotë dhe vlerësim vektorial shprehjesh.
- `net/`: primitive të përbashkëta rrjetë ndërrjetësore dhe montim dëgjuesish.
- `kv/`: ndërfase e unifikuar ruajtjeje (`spi`), forma të ngjeshura, motor lokal LSM, transaksione MVCC, rrugëtim me copëzim, RPC dhe ngjeshje asinkrone.
- `engine/`: metadata katalogu, AutoID, indekse, ruajtje transaksionesh, DDL në rrjedhë, copëzim, kërkim me tekst të plotë, katalog organizatash, matje përdorimi dhe kapje ndryshimesh.
- `sql/`: dialekte SQL, përfaqësim mesëm, optimizim planej, ekzekutues, makine dhe shkëmbues.
- `db/pg/`: protokoli PostgreSQL, analizë, lidhje, akses rrjetë, motor, pamje sistemosme dhe riprodhim logjik.
- `db/valkey/`: protokoli Valkey, ruajtje, server, riprodhim, rradha, Lua, JSON dhe kërkim.
- `db/mariadb/`, `db/oracle/`: protokolle dhe implementime MariaDB dhe Oracle në hartë rrugore.
- `plugin/`: shtesa të integruara dhe adapter i pajtueshëm me PG C ABI.
- `app/`: kohë ekzekutimi i integruar, shërbim mbikimues, ndërfase administrimi dhe mjete komande.
- `dev/`: mbikimues provash dhe kohë ekzekutimi ndihmës për zhvillim.
- `tests/`: raste testesh vlerësimi kompatibiliteti të thellë dhe verifikim fund-në-fund.

## Fillim i shpejtë me kontejnerë

Klononi [rezervuarin e pavarur të vendosjes me kontena AnyDB](https://github.com/anydb-run/docker), për të nisur me një klikim mjedisin e zhvillimit lokal me një nyje ose me panel kontrolli të integruar:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Shërbim minimal me një nyje (të dhënat persistohen të montuara në ./data/anydb)
./up.js

# Ose niset me një klikim mjedisi lokal i zhvillimit, i cili përfshin panele kontrolli pa pasfjalë: pgAdmin 4, phpMyAdmin dhe DbGate
./dev.js
```

Për rrjetin e Kinës Kontinentale, mund të përdorni adresën AtomGit `https://atomgit.com/anydb/docker.git` si zëvendësim; për më shumë informacion mbi opsionet dhe parametrat e konfigurimit, shihni [docker](https://atomgit.com/anydb/docker).

## Ndërtimi dhe ekzekutimi

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Ekzekutimi i testimeve

Në direktorinë rrënjë të depozitës, ekzekutoni `./test.sh` për të aktivizuar të gjitha funksionet, për të kryer testimet e zakonshme dhe për të përmbledhur dështimet. Gjatë zhvillimit, përdorni `-p` për të zgjedhur paketa dhe `--test` për të zgjedhur grupe testimi, duke shmangur kompilimin e testimeve pa lidhje. Në fund mund të shtoni fragmente të emrave të rasteve.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Rastet e lejeve, komandave, rrjetit, pipeline-t dhe ruajtjes së Valkey ndodhen përkatësisht nën `access`, `command`, `network`, `pipeline` dhe `storage`. Vendoseni rastet e reja në direktorinë përkatëse dhe regjistroni modul në `main.rs`. Testet që kërkojnë një alokues global të pavarur kompilohen veçmas.

Ndërfaqja e administrimit ka një hapësirë pune të pavarur; ekzekutoni `./app/admin/test.sh` për të kontrolluar lejet lokale dhe leximin/shkrimin e përdorimit. Duke shtuar `--all`, verifikoni njëkohësisht hapjen reale të bazës së të dhënave, grupet e llogaritjes dhe procesin e matjes; duhet të ndërtohet fillimisht `anydbd`.

### Konfigurimi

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

- `keyspace_prefix`: prefiksi i përbashkët i hapësirës së çelësve për çdo motor.
- `node_id`: numri unik global i nyjes.
- `auto_create_keyspace`: a të krijoj automatikisht hapësirën e çelësve nëse nuk ekziston.
- `worker_core_cnt`: Numri i bërthamave të punës. Sistemi do të alokojë automatikisht një bërthamë shtesë infrastrukturore për CDC dhe GC.
- `admin_listen`: Adresa e dëgjimit për ndërfaqen e administrimit dhe treguesit e monitorimit.
- `default_org_timeout`: Shablloni parazgjedhës i skadencës për organizatat e reja, me njësi milisekonda (`0` do të thotë pa kufizim).
- `tls_mode`: Mënyra e sigurisë së transmetimit; mbështet `disabled`, `allow` dhe `require`. Dy të fundit kërkojnë konfigurimin e njëkohshëm të `tls_cert` dhe `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Seksione të pavarura konfigurimi për secilin motor; `enabled` kontrollon aktivizimin e dëgjimit, ndërsa `plain_listen` konfiguron adresën e dëgjimit në tekst të thjeshtë.
- `valkey.inline_value_max_byte`: Kufiri maksimal për ruajtjen inline të vlerave; vlerat që e tejkalojnë transferohen në rrugën e fragmenteve.

## Lëshimi i parakompiluar dhe ndërtimi ndërplatformë

Çdo herë që shtypni etiketën `pg-v*`, rrjedha e punës ndërtokon konkurentisht brenda një kontenieri Linux paketat e lëshimit për gjashtë synime në Linux, macOS dhe Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` dhe `SHA256SUMS.txt`) dhe i publikon ato në GitHub Releases.

Ndërtimi, verifikimi dhe lëshimi me një klikim për provë lokale:

```bash
# Kompilim kryqazor lokal me Docker dhe verifikim i të gjitha synimeve (parazgjedhje: burimi i imazheve nga ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Parashikim ose ekzekutim i lëshimit me një klikim (përditëson VERSION, dërgon, vë etiketë dhe shton në GitHub përmes SSH)
./dist.js --dry-run
./dist.js
```

Përshkrimi i ndryshoreve të mjedisit në shtresa (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), i përditësimit të rregullt të imazheve dhe i skripteve të rrjedhës së punës shihni [Lëshimi ndërplatformë dhe integrimi i vazhdueshëm](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Për testet e stresit të performancës dhe rezultatet krahasuese, shihni [bench](https://atomgit.com/anydb/bench).
