<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/et/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/et/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/et/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/et/mobile.24.svg" width="100%" alt="Klõpsi, et proovida AnyDB mitmeprotokolidega jaotatud andmebaasi" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB on täielikult Rusti keeles kirjutatud hajutatud mitme protokolliga andmebaas. See põhineb [TiKV](https://github.com/tikv/tikv) võtme

See integreerib mitu protokelli ühtse hajutatud salvestuse, mitme tenandi ja kasutuse arvestamise alusarhitektuuri, ilma et erinevate mootorite jaoks oleks vajalik hoida eraldi klastrit. Toetab sujuvat horisontaalset laiendamist kümnete miljoni skaalani ning suudab kanda miljonit ooteseisundis olevat ühendust.

Lisaks tegutsemisele sõltumatu põhiandmebaasinina suudab AnyDB kinnitada ka olemasoleva PostgreSQL (PG) või Valkey (Redis) põhiandmebaasi replikatsioonina, kaugvarunduse, lugemisreponeeringu ja inkrementaalse migratsiooni eesmärgil. MariaDB ja Oracle samaväärsed võimalused on endiselt teekaaardil.

## Protokolli toetus

PostgreSQL ja Valkey on serveris vaikimisi lubatud ning neid on võimalik vajaduse järgi kärpida Cargo omaduslipude kaudu. MariaDB ja Oracle ei kuulu vaikimisi omadustekogusse ning need tuleb ekspliitselt lubada. Iga protokoll kuulab iseseisval poordil ning eraldab oma võtmeruumi konfigureeritava eesliiduga, mis võimaldab ühel TiKV klastril pidada mitut AnyDB eksemplarit üksteisele segamata.

| Protokoll | Vaikimisi port | Omaduslipp | Vaikimisi olek | Ühilduvus ja replikatsiooni ulatus |
| --- | --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | Lubatud | PostgreSQL 19 protokoll ning `pgoutput`-põhine kahesuunaline loogiline replikatsioon |
| Valkey (Redis) | `6379` | `valkey` | Lubatud | Valkey 9.2 protokoll (vaikimisi RESP2, `HELLO 3` kaudu uuendatav RESP3-iks), Lua 5.1/funktsioonid (vaikimisi RESP2, RESP3 lubatav `setresp(3)` kaudu) ning `PSYNC2`/AOF replikatsioon |
| MariaDB (MySQL) | `3306` | `mariadb` | Keelatud, teekaart | MariaDB 13.2 protokoll ning kahesuunaline Binlog replikatsioon |
| Oracle (IvorySQL) | `1521` | `oracle` | Keelatud, teekaart | [IvorySQL](https://github.com/IvorySQL/IvorySQL) semantika, TNS protokoll ja loogiline muutuste voog |

Läbi-lõiku regressioonitestid, mis kaitsevad avatud lähtekoodiga rakenduste ja haldustööriistade põhitöövoogude ühilduvust; vaata lisaks [compat](https://atomgit.com/anydb/compat).

## Replikatsioon ja kaugvarundus

Seedides iga protokoli loodupärase replikatsiooni voogu suudab AnyDB sünkroniseerida andmeid replikatsioonina, ilma et oleks vaja muuta olemasolevat põhiandmebaasi või rakenduskoodi:

- Kaugkatastroftaastumise varundus: tellib andmekeskuste vahelise ülesvoolu põhiandmebaasi muudatused ning salvestab need keskselt samasse TiKV klistri.
- Lugemis- ja aruandelaadistuse jaotamine: töötleb lugemisreponeeringu päringuid, statistika ekspordi ja varunduse allaalaadimisi, leevendades lähtepõhiandmebaasi koormust.
- Kahesuunalise ringluse ennetamine ja etappide kaupa ülemineku simulatsioon: kasutab tehingute päritolu identifikaatoreid, et vältida replikatsiooni ringlusi ning toetab migratsiooni ajal topeltkirjutamise võrdlemist ja ülemineku harjutusi.

## Mitu rentnikku ja juhtimine

- Organisatsiooni ja andmebaasi eraldamine: toetab `u64` organisatsiooni identifikaatorit ja `u64` andmebaasi identifikaatorit. Ooteseisundis olev organisatsioon tarbib vaid umbes 1 KB metaandmeid ega eralda spetsiaalset lõnga ega tühja Regiooni.
- Ühenduste ajastamine ja seisundi kuivatamine: kasutades [hio](https://crates.io/crates/hio) on võimalik iga tuumale fikseerimine ja lukuvaba võrgusündmuslõik. Ooteseisundis olevate ühenduste seisundit on võimalik kuivatada ja peatatuna hoida, et hoida mälualust taset mõistlikus piirides.
- Neljatasemeliste aegumiste haldamine: võetakse organisatsiooni, andmebaasi, kasutaja ja sessiooni tasemel väikseim mittenulliväärtus aegumise piirina ning kehtestatakse aeglaste päringute ja pikkade tehingute suhtes ühtne piirang.
- Kasutuse arvestamine ja kulude jaotamine: lugemis-, kirjutus-, arvutus- ja salvestusmahtude reaalajas koostamine organisatsiooni, andmebaasi ja kasutaja tasemel, mis hõlbustab mitme organisatsiooni arveitmissüsteemi ehitamist.

## Üleilma suurte konteinerite ja hiina keele sõnahakkamine

- Sajamiljoni skaala konteinerite salvestus: Valkey (Redis) Hash, Set, ZSet, List, Stream ja Bitmap konteinerid jagatakse versioonidega alamvõtmeteks ning salvestatakse TiKV-sse. Suuri konteinerite kustutatakse versioonide lülituse ja asünkroonse taustapurgeerimise kaudu, samas blokeerivate jutude ärakasutamine juhitakse muutuste voogu ja tuumadevahelisi teavitusi.
- Hiina keele sõnahakkamine ja täisteksti otsing: SQL täisteksti otsing ja Valkey Search kasutavad mõlemad hiina keele sõnahakkamiseks [mcut](https://crates.io/crates/mcut) ning [lexf](https://crates.io/crates/lexf) sõnavormi normaliseerimist pöördindeksi ehitamiseks.

## Teekaart: MariaDB ja Oracle

Käesoleva etapi kasutaja jaoks tarne ulatus hõlmab PostgreSQLit, Valkeyt ning jagatud aluskomponente. MariaDB ja Oracle protokolllid, dialekdid, süsteemvaated, replikatsioon ja ühilduvuskomplektid jäävad koodibaasi ja regressioonitestide väravate hulka, kuid neid ei sisalda vaikimisi andmine:

- `app/srv` ja `app/embed` vaikimisi Cargo omadused sisaldavad ainult `pg`-t, `valkey`-t, `builtin_all`-i ja `pg_abi`-t; MariaDB või Oracle koostamiseks tuleb ekspliitselt lubada `mariadb` või `oracle` omadus.
- Konteiineri ja kohaliku arenduse seadistused määravad `mariadb.enabled` ja `oracle.enabled` vaikimisi väärtuseks `false`; spetsiaalsed integreerimisseadistused saavad neid uuesti lubada.
- Asjakohased ülesandekaardid asuvad kataloogis `issue/next/`, grupeeritult ühilduvuskomplektide, halduse, replikatsiooni, ökosüsteemi rakenduste ja jõudluse kategooriates. Praegune peaarenguliin neile paralleelseid arenduskanaleid veel ei ole määranud.
- `./test.sh` ja `./sh/clippy.sh` kasutavad endiselt lippu `--all-features`, seega mõlema mootori jaoks olemasolevad testid toimivad jätkuvalt regressioonitestide väravana, mitte praegustena vastuvõtu eesmärkideks.

Nende uuesti lubamiseks tuleb esmalt lõpetada PostgreSQLi, Valkey ja jagatud aluskomponentide P0/P1 kohustused, pakkuda vähemalt ühte reprodutseeritavat reaalralli rakenduse vastuvõttu ning kinnitada, et need ei hõivaks taas jagatud teostajat ega protokollitee.

## Moodulite struktuur

| Kataloog | Ülesanne |
| --- | --- |
| `core/` | Protokollist sõltumatud tüübid, raamide kodeerimine/dkodeerimine, aritmeetiline kodeerimine, tupelite seerialiseerimine, täisteksti baasstruktuurid ja vektoriseeritud avaldiste väärtustamine |
| `net/` | Mitme protokolliga jagatud võrguprimitiivid ja kuulaja koostamine |
| `kv/` | TiKV gRPC edastamiskiht, kaasprotsessorid, voogukontroll, Keyspace käsiteldav ja tehingute koordineerimine |
| `engine/` | Kataloogi metaandmed, AutoID, indekss, tehingute salvestus, võrgus DDL, partitsioneerimine, täisteksti otsing, organisatsiooni kataloog, kasutuse arvestamine ja muutuste püüdmine |
| `sql/` | SQL dialekdid, vaheesitus, plaani optimeerimine, teostaja, virtuaalmasin ja triggerid |
| `db/pg/` | PostgreSQL protokoll, parsimine, sidumine, võrguühendus, mootor, süsteemivaated ja loogiline replikatsioon |
| `db/valkey/` | Valkey protokoll, salvestus, server, replikatsioon, järjed, Lua, JSON ja otsing |
| `db/mariadb/`, `db/oracle/` | MariaDB ja Oracle protokollid ning rakendused teedikaardil |
| `plugin/` | Sisseehitatud laienduspluginad ja PG C ABI ühilduv adapter |
| `app/` | Sisseehitatud ajam, teenuse daemonid, haldusliides ja käsurea tööriistad |
| `dev/` | Testide asendurid ja arendusabi ajam |
| `tests/` | Põhilise ühilduvuse hindamine ja otsast otsani testimise juhud |

## Kontaineritega kiirstart

Kloneerige eraldiseisvaid [AnyDB kontaineri paigaldusrepo](https://github.com/anydb-run/docker) ja käivitage ühe klõpsuga demoklaaster või kohalik arenduskeskkond sisseehitatud konsooliga:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimaalne tuumklaaster (andmete püsiv kinnitamine kaustadesse ./data/pd ja ./data/tikv)
./up.js

# Või käivitage ühe klõpsuga kohalik arenduskeskkond, mis sisaldab paroolita pgAdmin 4 ja phpMyAdmin konsoole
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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: kõigi mootorite ühine API v2 võimetiruumi eesliide.
- `node_id`: globaalselt ainulaadne arvutuslõime number.
- `auto_create_keyspace`: kas looda võimetiruum automaatselt PD kaudu, kui see puudub.
- `worker_core_cnt`: töötajate tuumade arv. Süsteem määrab automaatselt ühe täiendava infrastruktuuri tuuma, mis on ette nähtud CDC ja GC jaoks.
- `admin_listen`: haldusliidese ja seiremeetrikute kuulaadress.
- `default_org_timeout`: uute organisatsioonide vaikimisi ajaegelduse šabloon, millisekundites (`0` tähendab piiramatus).
- `tls_mode`: edastuse turva režiim; toetatakse `disabled`, `allow` ja `require`, viimased kaks vajavad korraga määrata `tls_cert` ja `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: iga mootori sõltumatu konfiguratsioonilõik; `enabled` juhib kuula lülitit, `plain_listen` määrab tavalise teksti kuulaadressi.
- `valkey.inline_value_max_byte`: väärtuse sisaluse salvestamise ülemine piir, mille ületamisel lülitub osakute teele.
- `tikv.pd_endpoint_li`: PD lõime aadresside koomaga eraldatud loetelu.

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
