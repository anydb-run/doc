<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/et/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/et/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/et/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/et/mobile.24.svg" width="100%" alt="Klõpsa, et proovida AnyDB mitme protokolliga jaotatud andmebaasi" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB on täielikult Rustis kirjutatud mitme protokolliga andmebaas, mis põhineb ühtsel võtme-väärtuse salvestusliidesel, ühe tuuma jagatud lukuvabal ajateenusel ja kohalikul suure tihedusega salvestusmootoril.

See integreerib mitu protokkku ühtse salvestusmootori, mitmeüüringu ja kasutuse mõõtmise alusstruktuurile, ilma et oleks vaja eri mootorite jaoks hallata eraldiseisvaid instantsid. See toetab sujuvat skaleerumist ja miljoneid vabaolevate ühenduste dehüdratatsiooniga peatamist.

Lisaks tegutsemisele sõltumatu põhiandmebaasinina suudab AnyDB kinnitada ka olemasoleva PostgreSQL (PG) või Valkey (Redis) põhiandmebaasi replikatsioonina, kaugvarunduse, lugemisreponeeringu ja inkrementaalse migratsiooni eesmärgil. MariaDB ja Oracle samaväärsed võimalused on endiselt teekaaardil.

## Protokolli toetus

PostgreSQL ja Valkey on serveris vaikimisi lubatud ning neid saab vajadusel Cargo omaduslipudel kaudu kärpida. MariaDB ja Oracle ei kuulu vaikimisi omaduste hulka, vaid tuleb need selgelt sisse lülitada. Iga protokoll kuuleb eraldi portaalil ja eraldab oma andmepiirkonna võtmepiirkonna eesliitega, võimaldades samal instantsil olla mitu tööpiirkonda omavahel häiritamata.

- PostgreSQL（`pg`，vaikimisi lubatud, vaikimisi port `5432`）: PostgreSQL 19 protokoll ja `pgoutput`-põhine kahepoolne loogiline replikatsioon.
- Valkey（`valkey`，vaikimisi lubatud, vaikimisi port `6379`）: Valkey 9.2 protokoll (vaikimisi RESP2, `HELLO 3` kaudu uuendatakse RESP3-ks), Lua 5.1/funktsioonid (vaikimisi RESP2, `setresp(3)` abil lubatakse RESP3) ja `PSYNC2`/AOF replikatsioon.
- MariaDB（`mariadb`，vaikimisi lubamata, teerajal, vaikimisi port `3306`）: MariaDB 13.2 protokoll ja kahepoolne Binlog replikatsioon.
- Oracle（`oracle`，vaikimisi lubamata, teerajal, vaikimisi port `1521`）: [IvorySQL](https://github.com/IvorySQL/IvorySQL) -põhised semantika, TNS protokoll ja loogiline muutuste voog.

Läbi-lõiku regressioonitestid, mis kaitsevad avatud lähtekoodiga rakenduste ja haldustööriistade põhitöövoogude ühilduvust; vaata lisaks [compat](https://atomgit.com/anydb/compat).

## Replikatsioon ja kaugvarundus

Seedides iga protokoli loodupärase replikatsiooni voogu suudab AnyDB sünkroniseerida andmeid replikatsioonina, ilma et oleks vaja muuta olemasolevat põhiandmebaasi või rakenduskoodi:

- Kaugkatastroofi tagavara: jälgeb ülemvoolu peame muutused üle andmepäikede ning salvestab need püsivalt ühtse võtme-väärtuse salvestusesse.
- Lugemis- ja aruandelaadistuse jaotamine: töötleb lugemisreponeeringu päringuid, statistika ekspordi ja varunduse allaalaadimisi, leevendades lähtepõhiandmebaasi koormust.
- Kahesuunalise ringluse ennetamine ja etappide kaupa ülemineku simulatsioon: kasutab tehingute päritolu identifikaatoreid, et vältida replikatsiooni ringlusi ning toetab migratsiooni ajal topeltkirjutamise võrdlemist ja ülemineku harjutusi.

## Mitu rentnikku ja juhtimine

- Organisatsioonide ja andmebaaside eraldamine: toetab `u64` organisatsioonitunnust ja `u64` andmebaasitunnust. Vabaolevad organisatsioonid tarbivad vaid umbes 1 kB metaandmeid, ilma et neile eraldataks pühendatud liini või tühja piirkonda.
- Ühenduste ajastamine ja seisundi kuivatamine: kasutades [hio](https://crates.io/crates/hio) on võimalik iga tuumale fikseerimine ja lukuvaba võrgusündmuslõik. Ooteseisundis olevate ühenduste seisundit on võimalik kuivatada ja peatatuna hoida, et hoida mälualust taset mõistlikus piirides.
- Neljatasemeliste aegumiste haldamine: võetakse organisatsiooni, andmebaasi, kasutaja ja sessiooni tasemel väikseim mittenulliväärtus aegumise piirina ning kehtestatakse aeglaste päringute ja pikkade tehingute suhtes ühtne piirang.
- Kasutuse arvestamine ja kulude jaotamine: lugemis-, kirjutus-, arvutus- ja salvestusmahtude reaalajas koostamine organisatsiooni, andmebaasi ja kasutaja tasemel, mis hõlbustab mitme organisatsiooni arveitmissüsteemi ehitamist.

## Üleilma suurte konteinerite ja hiina keele sõnahakkamine

- Sadamiljoneid konteinerite salvestus: Valkey (Redis) Hash, Set, ZSet, List, Stream ja Bitmap konteinerid jagatakse versioonitud alamvõtmeks ja salvestatakse võtme-väärtuse salvestusesse. Suuride konteinerite kustutamine toimub versioonivahetusega koos asünkroonse taustapuhastusega, samal ajal kui blokeerivate järjekordede ärkamine juhitakse muutuste voo ja tuumadevaheliste teavituste kaudu.
- Hiina keele sõnahakkamine ja täisteksti otsing: SQL täisteksti otsing ja Valkey Search kasutavad mõlemad hiina keele sõnahakkamiseks [mcut](https://crates.io/crates/mcut) ning [lexf](https://crates.io/crates/lexf) sõnavormi normaliseerimist pöördindeksi ehitamiseks.

## Teekaart: MariaDB ja Oracle

Käesoleva etapi kasutaja jaoks tarne ulatus hõlmab PostgreSQLit, Valkeyt ning jagatud aluskomponente. MariaDB ja Oracle protokolllid, dialekdid, süsteemvaated, replikatsioon ja ühilduvuskomplektid jäävad koodibaasi ja regressioonitestide väravate hulka, kuid neid ei sisalda vaikimisi andmine:

- `app/srv` ja `app/embed` vaikimisi Cargo omadused sisaldavad ainult `pg`-t, `valkey`-t, `builtin_all`-i ja `pg_abi`-t; MariaDB või Oracle koostamiseks tuleb ekspliitselt lubada `mariadb` või `oracle` omadus.
- Konteiineri ja kohaliku arenduse seadistused määravad `mariadb.enabled` ja `oracle.enabled` vaikimisi väärtuseks `false`; spetsiaalsed integreerimisseadistused saavad neid uuesti lubada.
- Asjakohased ülesandekaardid asuvad kataloogis `issue/next/`, grupeeritult ühilduvuskomplektide, halduse, replikatsiooni, ökosüsteemi rakenduste ja jõudluse kategooriates. Praegune peaarenguliin neile paralleelseid arenduskanaleid veel ei ole määranud.
- `./test.sh` ja `./sh/clippy.sh` kasutavad endiselt lippu `--all-features`, seega mõlema mootori jaoks olemasolevad testid toimivad jätkuvalt regressioonitestide väravana, mitte praegustena vastuvõtu eesmärkideks.

Nende uuesti lubamiseks tuleb esmalt lõpetada PostgreSQLi, Valkey ja jagatud aluskomponentide P0/P1 kohustused, pakkuda vähemalt ühte reprodutseeritavat reaalralli rakenduse vastuvõttu ning kinnitada, et need ei hõivaks taas jagatud teostajat ega protokollitee.

## Moodulite struktuur

- `core/`: protokollisõltumatud põhiliigid, aritmeetiline kodeering, tuppelite serializeerimine, täisteksti alusstruktuur ja vektoreeritud avalduste väärtustamine.
- `net/`: protokollidevaheline ühine võrguprimitiivid ja kuulaja paigutus.
- `kv/`: ühtne salvestusliides (`spi`), karge formaat, kohalik LSM mootor, MVCC transaktsioonid, siluute suunamine, RPC ja asünkroonne kompressioon.
- `engine/`: kaugametaandmed, AutoID, indeksid, transaktsioonide salvestus, reaalaegne DDL, partitsioneerimine, täisteksti otsing, organisatsioonide kataloog, kasutuse mõõtmine ja muutuste tabamine.
- `sql/`: SQL murre, vahes esindus, plaani optimeerimine, teostaja, virtuaalmasin ja trigger'id.
- `db/pg/`: PostgreSQL protokoll, parsimine, sidumine, võrgu ligipääs, mootor, süsteemivaated ja loogiline replikatsioon.
- `db/valkey/`: Valkey protokoll, salvestus, server, replikatsioon, järjed, Lua, JSON ja otsing.
- `db/mariadb/`, `db/oracle/`: teerajal olevad MariaDB ja Oracle protokolid ja implementatsioonid.
- `plugin/`: sisseehitatud laienduspluginad ja PG C ABI ühilduv adapter.
- `app/`: sisseehitatud ajateenus, teenuse deemon, haldusliides ja käsurea tööriistad.
- `dev/`: testidublikaadid ja arendusabi ajateenus.
- `tests/`: tuuma ühilduvuse hindamine ja ots-otsi kontrollkatsejuhud.

## Kontaineritega kiirstart

Kloneeri eraldi [AnyDB konteineri paigaldusrepo](https://github.com/anydb-run/docker), et üheklõpsuga käivitada kohalikku üksik sõlme või sisseehitatud konsooli arenduskeskkonda:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimaalne üksik sõlme teenus (andmepüsivus kinnitatud ./data/anydb)
./up.js

# Või käivita üheklõpsuga kohalikku arenduskeskkonda, mis sisaldab paroolita pgAdmin 4, phpMyAdmin ja DbGate konsoole
./dev.js
```

Hiina mandri piirkonna võrgustike puhul on alternatiiviks AtomGit aadress `https://atomgit.com/anydb/docker.git`; täpsemat teavet konfiguratsioonivõimaluste ja parameetrite kohta leiate siit: [docker](https://atomgit.com/anydb/docker).

## Koostamine ja käivitamine

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Testide käitamine

Käivitage hoiu juurkauses `./test.sh`, et aktiveerida kõik funktsioonid, teha tavalisi teste ja kokku võtta ebaõnnestumised. Arendamise ajal kasutage pakkude valimiseks `-p`, testigrupide valimiseks `--test`, et vältida mitteseotud testide kompileerimist. Lõppu võib lisada juhu nime fragment.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey lubade, komando, võrgu, pipeline ja salvestuse testijuhud asuvad vastavalt kaustades `access`, `command`, `network`, `pipeline` ja `storage`. Uued testijuhud lisage vastavasse kausta ja registreerige moodul `main.rs`-is. Testid, mis vajavad iseseisvat globaalset allocatorit, kompileeritakse eraldi.

Haldusliidesel on omaette töökoht. Käivitage `./app/admin/test.sh`, et kontrollida kohalikke lubasid ja kasutuse lugemist-kirjutamist. Lisades `--all` kinnitate korraga reaalse andmebaasi avamist, arvutusgruppe ja arvestusvoog; eelnevalt tuleb kompileerida `anydbd`.

### Konfiguratsioon

Konfiguratsioonifail kasutab [NestedText](https://nestedtext.org/) vormingut ja seda parsib [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: kõigile mootoritele ühine võtmepiirkonna eesliide.
- `node_id`: globaalselt unikaalne sõlme number.
- `auto_create_keyspace`: kas luua võtmepiirkond automaatselt, kui see ei ole olemas.
- `worker_core_cnt`: töötajate tuumade arv. Süsteem määrab automaatselt ühe täiendava infrastruktuuri tuuma, mis on ette nähtud CDC ja GC jaoks.
- `admin_listen`: haldusliidese ja seiremeetrikute kuulaadress.
- `default_org_timeout`: uute organisatsioonide vaikimisi ajaegelduse šabloon, millisekundites (`0` tähendab piiramatus).
- `tls_mode`: edastuse turva režiim; toetatakse `disabled`, `allow` ja `require`, viimased kaks vajavad korraga määrata `tls_cert` ja `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: iga mootori sõltumatu konfiguratsioonilõik; `enabled` juhib kuula lülitit, `plain_listen` määrab tavalise teksti kuulaadressi.
- `valkey.inline_value_max_byte`: väärtuse sisaluse salvestamise ülemine piir, mille ületamisel lülitub osakute teele.

## Eelkompileeritud väljaminekud ja platsevaheline koostamine

Iga kord, kui sild `pg-v*` pushitakse, koostab töövoog Linux kontis paralleelselt kuue sihtmärgi (Linux, macOS ja Windows (MSVC)) releasepakkide (`anydb.pg-<os>-<arch>.tar.zst` ja `SHA256SUMS.txt`) ning avaldab need GitHub Releases'ile.

Lokaalne kuivajooks, valideerimine ja ühe nupuvajutusega väljamineku töövoog:

```bash
# Lokaalne Docker ristkompilatsioon ja kõigi sihtmärkide valideerimine (vaikimisi kasutatakse ci/env/local.env pildiallikat)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Ühe nupuvajutusega väljamineku eelvaade või käivitamine (VERSIONi uuendamine, commit, sildistamine ja SSH kaudu GitHub'ile push)
./dist.js --dry-run
./dist.js
```

Kihtitud keskkonnamuutujate (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), planeeritud pildiuuenduste ja töövooguskriptide kirjeldus leiate [platsevahelisest väljaminekust ja pidevast integreerimisest](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Jõudluse koormustestimise ja võrdluse tulemuste kohta vt [bench](https://atomgit.com/anydb/bench).
