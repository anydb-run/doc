<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sq/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sq/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sq/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sq/mobile.24.svg" width="100%" alt="Klikoni për të provuar AnyDB bazën e dhënash të shpërndarë me shumë protokolle" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB është një bazë e dhënash e shpërndarë me shumë protokolle, e shkruar plotësisht me Rust. Ajo bazohet në [TiKV](https://github.com/tikv/tikv)

Ajo integron protokolle të ndryshme mbi një bazë të unifikuar të ruajtjes së shpërndarë, me shumë qira dhe matje të përdorimit, pa pasur nevojë të mirëmbahen klasterë të veçuar për motorë të ndryshëm. Mbështet zgjerimin horizontal të rrjedhshëm, mund të shkallëzohet deri në dhjetëra miliona nivelë dhe mund të mbajë miliona lidhje të papërdorura.

Përveç funksionimit si bazë e dhënash kryesore e pavarur, AnyDB mund të lidhet drejtpërdrejt si kopje e bazave kryesore ekzistuese PostgreSQL (PG) ose Valkey (Redis), për backup në distancë, shkarkim të analizave vetëm-lexuese dhe migrim incremental. Funksionalitete të ngjashme për MariaDB dhe Oracle janë ende në hartën rrugore.

## Mbështetja e protokollëve

PostgreSQL dhe Valkey janë të aktivizuara në mënyrë të parazgjedhur në shërbues dhe mund të përshtaten sipas nevojës përmes shenjave të veçorive Cargo. MariaDB dhe Oracle nuk bëjnë pjesë në bashkësinë e parazgjedhur të veçorive dhe duhet të aktivizohen shprehimisht. Çdo protokoll dëgjon në një port të veçantë dhe e izolon hapësirën e tij të çelësave përmes një parashtese të konfigurueshme, duke mundësuar që një klaster i vetëm TiKV të mbajë disa instanca AnyDB pa ndërhyrje ndërsjellëse.

| Protokolli | Porta parazgjedhure | Shenja e veçorisë | Gjendja parazgjedhure | Shkalla e përputhshmërisë dhe e replikimit |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | E aktivizuar | Protokollin PostgreSQL 19 dhe replikimin logjik dydrejtimësh bazuar në `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | E aktivizuar | Protokollin Valkey 9.2 (parazgjedhurisht RESP2, i përditësuar në RESP3 me `HELLO 3`), Lua 5.1/funksionet (parazgjedhurisht RESP2, me RESP3 të aktivizuar përmes `setresp(3)`) dhe replikimin `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | E çaktivizuar, në hartën rrugore | Protokollin MariaDB 13.2 dhe replikimin dydrejtimësh Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | E çaktivizuar, në hartën rrugore | Semantikën bazuar në [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokollin TNS dhe rrjedhën logjike të ndryshimeve |

Testet e regresit end-to-end që mbulojnë përputhshmërinë me rrjedhat kryesore të punës të aplikacioneve me burim të hapur dhe mjeteve të menaxhimit, shih [compat](https://atomgit.com/anydb/compat).

## Kopjet dhe backup-i në distancë

Duke marrë rrjedhat origjinale të replikimit të çdo protocolli, AnyDB mund të sinkronizojë të dhënat si kopje, pa ndryshuar bazën kryesore ekzistuese ose kodin e aplikacionit:

- Backup për rikuperim nga katastrofat në distancë: abonohet ndaj ndryshimeve të bazave kryesore burimore ndërqendra të dhënash dhe i ruajë ato në mënyrë të përqendruar në të njëjtin klaster TiKV.
- Shkarkimi i ngarkesave vetëm-lexuese dhe të raportimit: përpunon pyetjet vetëm-lexuese të biznesit, eksportet statistikore dhe tërheqjet e backup-ëve, duke zvogëluar ngarkesën mbi bazën kryesore burimore.
- Parandalimi i unazave dydrejtimëshe dhe kalimi në faza: përdor identifikuesit e burimit të transaksioneve për të parandaluar unazat e replikimit dhe mbështet krahasimin e shkrimeve të dyfishta gjatë migrimit si dhe provat e kalimit.

## Shumë-klienti dhe qeverisje

- Izolimi i organizatave dhe i bazave të dhënave: mbështet identifikuesit `u64` për organizatat dhe `u64` për bazat e dhënave. Organizatat e papërdorura konsumojnë vetëm rreth 1 KB metadatash dhe nuk u caktohen procesorë të dedikuar apo Region-e bosh.
- Programimi i lidhjeve dhe tharja e gjendjes: përdor [hio](https://crates.io/crates/hio) për lidhjen me çdo bërthamë dhe një cikël ngjarjesh rrjeti pa kyçje. Gjendja e lidhjeve të papërdorura mund të thahet dhe të pezullohet, për ta mbajtur bazën e përdorimit të memories brenda një intervali të arsyeshëm.
- Menaxhimi i skadencave në katër nivele: merr vlerën më të vogël jozero nga nivelet e organizatës, bazës së dhënave, përdoruesit dhe seancës si kufi i skadencës, duke vendosur kufizime të njëjta për pyetjet e ngadalta dhe transaksionet e gjata.
- Matja e përdorimit dhe shpërndarja e kostove: numëron në kohë reale përdorimin e leximit-shkrimit, llogaritjes dhe ruajtjes sipas organizatës, bazës së dhënave dhe përdoruesit, për të lehtësuar ndërtimin e sistemeve të faturimit me shumë organizata.

## Kontejnerë me shkallë jashtëzakonisht të madhe dhe ndarja e fjalëve në kinezisht

- Ruajtja e qindra milionëve kontejnerësh: kontejnerët Hash, Set, ZSet, List, Stream dhe Bitmap të Valkey (Redis) ndahen në nën-çelësa me versione dhe ruhen në TiKV. Kontejnerët e mëdhenj fshihen përmes ndërprerjes së versioneve së bashku me pastrimin asinkron në sfond, ndërsa zgjimi i radhëve bllokuese nxitet nga rrjedhat e ndryshimeve dhe njoftimet ndërbërthamore.
- Ndarja e fjalëve në kinezisht dhe kërkimi i plotë: si kërkimi i plotë SQL, ashtu edhe Valkey Search përdorin [mcut](https://crates.io/crates/mcut) për ndarjen e fjalëve në kinezisht dhe [lexf](https://crates.io/crates/lexf) për normalizimin e formave të fjalëve, për të ndërtuar indekse të përmbysura.

## Harta rrugore: MariaDB dhe Oracle

Në këtë fazë, dorëzimi për përdoruesit përfshin PostgreSQL, Valkey dhe komponentët bazë të përbashkët. Protokolli, dialekti, pamjet e sistemit, replikimi dhe grupet e testimit të përputhshmërisë për MariaDB dhe Oracle mbeten ende në depozitën e kodit dhe në kontrollet e regresit, por nuk do të përfshihen në versionet parazgjedhure:

- Veçoritë parazgjedhure Cargo të `app/srv` dhe `app/embed` përfshijnë vetëm `pg`, `valkey`, `builtin_all` dhe `pg_abi`; për të ndërtuar MariaDB ose Oracle duhet të aktivizohen shprehimisht veçoritë `mariadb` ose `oracle`.
- Konfigurimet e kontejnerëve dhe të zhvillimit lokal i vendosin parazgjedhurisht `mariadb.enabled` dhe `oracle.enabled` në `false`; konfigurimet e veçanta të integrit mund t'riaktivizojnë ato.
- Kartat përkatëse të detyrave ndodhen në direktorin `issue/next/` dhe janë grupuara sipas kategorive të grupeve të testimit të përputhshmërisë, menaxhimit, replikimit, aplikacioneve të ekosistemit dhe performancës. Rrjedha kryesore aktuale ende nuk u ka caktuar kanale zhvillimi paralele.
- `./test.sh` dhe `./sh/clippy.sh` vazhdojnë të përdorin `--all-features`, prandaj testet ekzistuese për të dy motorët mbeten si kontrolle të regresit, jo si objektiva aktualë pranimi.

Për t'i riaktivizuar ato, së pari duhet të përfundohen detyrat e prapambetura P0/P1 të PostgreSQL, Valkey dhe komponentëve bazë të përbashkët, të ofrohet të paktën një rrugë e riprodhueshme pranimi nga një aplikacion real dhe të konfirmohet se ato nuk do të zënë sërish ekzekutorët e përbashkët ose rrugët e protokollit.

## Struktura e moduleve

| Katalogu | Përgjegjësia |
| --- | --- |
| `core/` | Lloje të pavarura nga protokolli, kodim/dekodim kornizash, kodim aritmetik, serializim tuple-ash, struktura bazë të kërkimit të plotë dhe vlerësimi i shprehjeve të vektorizuara |
Primitive rrjeti të përbashkëta ndërmjet protokolleve dhe montimi i dëgjuesve |
Shtresa e transportit gRPC e TiKV, koprocesori, kontrolli i trafikut, dorezat e Keyspace dhe koordinimi i transaksioneve |
Metadatat e katalogut, AutoID, indekset, ruajtja transaksionale, DDL në linjë, ndarjet, kërkimi i plotë i tekstit, katalogët e organizatës, matja e përdorimit dhe kapja e ndryshimeve |
| `sql/` | Dialektet SQL, përfaqësimi i ndërmjetëm, optimizimi i planeve, ekzekutuesi, makina virtuale dhe trigger-at |
| `db/pg/` | Protokollin PostgreSQL, analizimin, lidhjen, qasjen në rrjet, motorin, pamjet e sistemit dhe replikimin logjik |
| `db/valkey/` | Protokollin Valkey, ruajtjen, serverin, replikimin, radhët, Lua-n, JSON-in dhe kërkimin |
| `db/mariadb/`, `db/oracle/` | Protokollin dhe zbatimet e MariaDB-së e Oracle-s në hartën rrugore |
| `plugin/` | Shtojcat e integruara dhe përshtatësit me përputhshmëri PG C ABI |
| `app/` | Runtime i integruar, daemonët e shërbimit, ndërfaqet e administrimit dhe mjetet e linjës së komandave |
| `dev/` | Stubs testimi dhe runtime ndihmës për zhvillim |
| `tests/` | Rastet e testimit për vlerësimin e përputhshmërisë së thelbit dhe verifikimin skaj-me-skaj |

## Fillim i shpejtë me kontejnerë

Klononi [depozitën e pavarur të vendosjes së kontejnerëve AnyDB](https://github.com/anydb-run/docker) për të nisur me një klikim një klaster demonstrues ose një mjedis lokal zhvillimi me konsolë të integruar:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Klasteri minimal i thelbit (të dhënat persistohen duke i bashkangjitur ./data/pd dhe ./data/tikv)
./up.js

# Ose niseni mjedisin lokal të zhvillimit me një klikim, i cili përfshin konsolat pgAdmin 4 dhe phpMyAdmin pa fjalëkalim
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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: Parapëlqyesi i hapësirës së çelësave për API v2, i përbashkët për të gjitha motorët.
- `node_id`: Numri unik global i nyjës së llogaritjes.
- `auto_create_keyspace`: A duhet të krijohet automatikisht hapësira e çelësave nga PD nëse ajo nuk ekziston.
- `worker_core_cnt`: Numri i bërthamave të punës. Sistemi do të alokojë automatikisht një bërthamë shtesë infrastrukturore për CDC dhe GC.
- `admin_listen`: Adresa e dëgjimit për ndërfaqen e administrimit dhe treguesit e monitorimit.
- `default_org_timeout`: Shablloni parazgjedhës i skadencës për organizatat e reja, me njësi milisekonda (`0` do të thotë pa kufizim).
- `tls_mode`: Mënyra e sigurisë së transmetimit; mbështet `disabled`, `allow` dhe `require`. Dy të fundit kërkojnë konfigurimin e njëkohshëm të `tls_cert` dhe `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Seksione të pavarura konfigurimi për secilin motor; `enabled` kontrollon aktivizimin e dëgjimit, ndërsa `plain_listen` konfiguron adresën e dëgjimit në tekst të thjeshtë.
- `valkey.inline_value_max_byte`: Kufiri maksimal për ruajtjen inline të vlerave; vlerat që e tejkalojnë transferohen në rrugën e fragmenteve.
- `tikv.pd_endpoint_li`: Lista e adresave të nyjeve PD, e ndarë me presje.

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
