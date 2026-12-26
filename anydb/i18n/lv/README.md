<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lv/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lv/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lv/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lv/mobile.24.svg" width="100%" alt="Pamēģiniet AnyDB – daudzprotokolu izplatītu datu bāzi" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB ir izplatīta daudzu protokolu datubāze, kas pilnībā rakstīta Rust valodā. Tā balstās uz [TiKV](https://github.com/tikv/tikv) atslēgu

Tā apvieno vairākus protokolus vienotā izplatītā glabāšanas, vairāku klientu un patēriņa uzskaites pamatā, tādēļ nav nepieciešams uzturēt atsevišķus klasterus dažādiem dzinējiem. Tā atbalsta plakanu horizontālo mērogošanu līdz desmitiem miljonu objektu un spēj apkalpot miljoniem neaktivizētu savienojumu.

Papildus darbībai kā neatkarīga galvenā datubāze AnyDB var tieši pieslēgt kā esošas PostgreSQL (PG) vai Valkey (Redis) galvenās datubāzes repliku, lai nodrošinātu dublējumus citā atrašanās vietā, izmantotu tikai lasāmu analīzi un veiktu inkrementālu migrāciju. MariaDB un Oracle līdzvērtīgas iespējas joprojām ir iekļautas izstrādes plānā.

## Protokolu atbalsts

PostgreSQL un Valkey pēc noklusējuma ir iespējoti servera pusē, un tos var pēc vajadzības izņemt, izmantojot Cargo funkciju karodziņus. MariaDB un Oracle neietilpst noklusējuma funkciju kopā un jāieslēdz tieši. Katrs protokols klausās atsevišķā ostā un ar konfigurējamu prefiksu izolē savu atslēgu telpu, ļaujot vienam TiKV klasterim mitināt vairākus AnyDB eksemplārus, kas neietekmē cits citu.

| Protokols | Noklusējuma osta | Funkcijas karodziņš | Noklusējuma stāvoklis | Saderība un replikācijas diapazons |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Iespējots | PostgreSQL 19 protokols un divvirzienu loģiskā replikācija, pamatojoties uz `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Iespējots | Valkey 9.2 protokols (noklusējuma RESP2, paaugstināms līdz RESP3 ar `HELLO 3`), Lua 5.1/funkcijas (noklusējuma RESP2, RESP3 iespējams ar `setresp(3)`) un `PSYNC2`/AOF replikācija |
| MariaDB(MySQL) | `3306` | `mariadb` | Atspējots, izstrādes plānā | MariaDB 13.2 protokols un divvirzienu Binlog replikācija |
| Oracle(IvorySQL) | `1521` | `oracle` | Atspējots, izstrādes plānā | Semantika, pamatojoties uz [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS protokols un loģisko izmaiņu plūsma |

Kompleksi regresijas testi, kas nodrošina saderību ar galvenajiem darba plūsmiem atklātā pirmkoda lietojumos un pārvaldības rīkos, skatīt [compat](https://atomgit.com/anydb/compat).

## Replikas un dublējumglabāšana citā atrašanās vietā

Izmantojot katra protokola natīvo replikācijas plūsmu, AnyDB var sinhronizēt datus kā repliku, nemodificējot esošo galveno datubāzi vai lietojumprogrammas kodu:

- Dublējumglabāšana katastrofu atjaunošanai citā atrašanās vietā: abonējiet uz galvenās datubāzes izmaiņām starp datu centriem un centralizēti saglabājiet tās vienā TiKV klasterī.
- Tikai lasāmu un atskaišu slodzes novirzīšana: apstrādājiet tikai lasāmus biznesa vaicājumus, statistikas eksportus un dublējumglabāšanas datu iegūšanu, lai samazinātu avota galvenās datubāzes slodzi.
- Divvirzienu cilpu novēršana un posmveida pāreja: izmantojiet darījumu avota identifikatorus, lai novērstu replikācijas cilpas, un migrācijas laikā atbalstiet divvirzienu rakstīšanas salīdzināšanu un pārejas izmēģinājumus.

## Daudznomnieku vide un pārvaldība

- Organizāciju un datubāžu izolācija: tiek atbalstīti `u64` organizācijas identifikatori un `u64` datubāzes identifikatori. Neaktivizēta organizācija patērē tikai aptuveni 1 KB metadatu un tai netiek piešķirti atsevišķi pavedieni vai tukšas reģiona vienības.
- Savienojumu plānošana un stāvokļa dehidratācija: izmantojot [hio](https://crates.io/crates/hio), tiek nodrošināta katra kodola piesaiste un bloķēšanas nevajadzīgs tīkla notikumu cilpas darbs. Neaktivizētu savienojumu stāvokli var dehidratēt un apturēt, lai uzturētu atmiņas pamatlīmeni saprātīgā diapazonā.
- Četru līmeņu laika limitu pārvaldība: par laika limita augšējo robežu tiek izmantota mazākā nenulles vērtība organizācijas, datubāzes, lietotāja un sesijas līmenī, tādējādi vienoti ierobežojot lēnus vaicājumus un ilgstošus darījumus.
- Patēriņa uzskaita un izmaksu sadale: reāllaikā tiek uzskaitīts organizācijas, datubāzes un lietotāja lasījumu, rakstīšanas, skaitļošanas un glabāšanas patēriņš, atvieglojot vairāku organizāciju maksājumu sistēmas izveidi.

## Īpaši lieli konteineri un ķīniešu teksta vārdu sadalīšana

- Simtiem miljonu konteineru glabāšana: Valkey (Redis) konteineri — Hash, Set, ZSet, List, Stream un Bitmap — tiek sadalīti versijotos apakšatslēgās un saglabāti TiKV. Lielu konteineru dzēšana tiek veikta, izmantojot versiju pārslēgšanu un asinhronu fona tīrīšanu, savukārt bloķēšanas rindu atmodināšanu nodrošina izmaiņu plūsma un paziņojumi starp kodoliem.
- Ķīniešu teksta vārdu sadalīšana un pilnteksta meklēšana: gan SQL pilnteksta meklēšana, gan Valkey Search izmanto [mcut](https://crates.io/crates/mcut) ķīniešu teksta vārdu sadalīšanai un [lexf](https://crates.io/crates/lexf) vārdu formas normalizēšanai, lai izveidotu apgrieztos indeksus.

## Izstrādes plāns: MariaDB un Oracle

Šajā posmā lietotājiem pieejamajā izdevumā ietilpst PostgreSQL, Valkey un kopīgie pamatkomponenti. MariaDB un Oracle protokoli, dialekti, sistēmas skati, replikācija un saderības komplekti joprojām atrodas koda repozitorijā un regresijas testu pārbaudes slieksnī, taču netiks iekļauti noklusējuma izdevumā:

- `app/srv` un `app/embed` noklusējuma Cargo funkcijas ietver tikai `pg`, `valkey`, `builtin_all` un `pg_abi`; MariaDB vai Oracle kompilēšanai nepieciešams tieši iespējot `mariadb` vai `oracle` funkciju.
- Konteineru un vietējās izstrādes konfigurācijās `mariadb.enabled` un `oracle.enabled` pēc noklusējuma ir iestatītas uz `false`; tās var atkārtoti iespējot, izmantojot īpašas integrācijas konfigurācijas.
- Attiecīgie uzdevumu kartīši atrodas direktorijā `issue/next/` un ir grupēti pēc saderības komplektiem, pārvaldības, replikācijas, ekosistēmas lietojumiem un veiktspējas. Pašlaik galvenajai attīstības zarojumam tiem nav piešķirts paralēls izstrādes kanāls.
- `./test.sh` un `./sh/clippy.sh` joprojām izmanto `--all-features`, tādēļ esošie testi abiem dzinējiem joprojām kalpo kā regresijas testu pārbaudes slieksnis, nevis kā pašreizējie pieņemšanas mērķi.

Lai tās atkārtoti iespējotu, vispirms jāpabeidz PostgreSQL, Valkey un kopīgo pamatkomponentu P0/P1 uzdevumu atlikums, jānodrošina vismaz viens reproducējams reālas lietojumprogrammas pieņemšanas ceļš un jāpārliecinās, ka tās atkal neaizņems kopīgos izpildītājus vai protokola ceļus.

## Moduļu struktūra

| Direktorijs | Atbildība |
| --- | --- |
| `core/` | Ar protokolu neatkarīgi tipi, kadru kodēšana un dekodēšana, aritmētiskā kodēšana, kārpiņu serializācija, pilnteksta pamatstruktūras un vektorizētu izteiksmju izvērtēšana |
| `net/` | Starpprotokolu kopīgi tīkla primitīvi un klausītāju komplektācija |
| `kv/` | TiKV gRPC transporta slānis, koprocesori, slodzes kontrole, Keyspace rokturi un darījumu koordinācija |
| `engine/` | Katalogu metadati, AutoID, indeksi, darījumu glabāšana, tiešsaistes DDL, sadaļas, pilnteksta meklēšana, organizāciju katalogi, patēriņa uzskaita un izmaiņu uztveršana |
| `sql/` | SQL dialekti, starpformāts, plāna optimizācija, izpildītājs, virtuālā mašīna un trigeri |
| `db/pg/` | PostgreSQL protokols, parsēšana, piesaiste, tīkla piekļuve, dzinējs, sistēmas skati un loģiskā replikācija |
| `db/valkey/` | Valkey protokols, glabātuve, serveris, replikācija, rinda, Lua, JSON un meklēšana |
| `db/mariadb/`、`db/oracle/` | MariaDB un Oracle protokoli un to realizācijas izstrādes plānā |
| `plugin/` | Iebūvētie paplašinājuma spraudņi un ar PG C ABI saderīgie adapteri |
| `app/` | Iegultā izpildvide, pakalpojumu demoni, pārvaldības saskarne un komandrindas rīki |
| `dev/` | Testu aizstājēji un izstrādes palīglīdzekļu izpildvide |
| `tests/` | Kodola savietojamības novērtējuma un gala līdz gala validācijas testu gadījumi |

## Ātra sākšana, izmantojot konteinerus

Klonsējiet neatkarīgo [AnyDB konteineru nodošanas repozitoriju](https://github.com/anydb-run/docker), lai ar vienu komandu palaistu demonstrācijas klasteri vai lokālo izstrādes vidi ar iebūvētu vadības paneli:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimālais kodola klasteris (dati tiek pastāvīgi saglabāti mapēs ./data/pd un ./data/tikv)
./up.js

# Vai arī palaidiet lokālo izstrādes vidi ar vienu komandu, kurā ietilpst pgAdmin 4 un phpMyAdmin paneļi bez paroles
./dev.js
```

Tīkliem Ķīnas kontinentālajā daļā vietā var izmantot AtomGit adresi `https://atomgit.com/anydb/docker.git`; plašāku informāciju par konfigurācijas opcijām un parametriem skatiet [docker](https://atomgit.com/anydb/docker).

## Būvēšana un palaišana

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Testu palaišana

Repozitorija saknes direktorijā palaidiet `./test.sh`, lai aktivizētu visas funkcijas, izpildītu standarta testus un apkopotu neveiksmīgos rezultātus. Izstrādes laikā ar `-p` norādiet pakotni un ar `--test` — testu grupu, lai izvairītos no nesaistītu testu kompilēšanas. Beigās var pievienot konkrēta testu gadījuma fragmentu.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey tiesību, komandu, tīkla, datplūsmas un glabātuves testu gadījumi atrodas attiecīgi mapēs `access`, `command`, `network`, `pipeline` un `storage`. Jaunos testu gadījumus ievietojiet atbilstošajā mapē un reģistrējiet moduli failā `main.rs`. Testiem, kuriem nepieciešams neatkarīgs globālais atvēlētājs, jābūt kompilētiem atsevišķi.

Pārvaldības saskarnei ir atsevišķa darba vide; palaidiet `./app/admin/test.sh`, lai pārbaudītu lokālās tiesības un lasīšanas/ierakstīšanas apjomu. Pievienojot `--all`, var vienlaikus validēt reālas datubāzes atvēršanu, skaitļošanas grupas un uzskaites procesus; vispirms jāuzbūvē `anydbd`.

### Konfigurācija

Konfigurācijas faili izmanto [NestedText](https://nestedtext.org/) formātu, un tos parsē [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: visiem dzinējiem kopīgais API v2 atslēgu telpas prefikss.
- `node_id`: globāli unikāls skaitļošanas mezgla identifikators.
- `auto_create_keyspace`: vai PD automātiski izveidot atslēgu telpu, ja tā nepastāv.
- `worker_core_cnt`: darba kodolu skaits. Sistēma automātiski piešķirs vēl vienu infrastruktūras kodolu CDC un GC vajadzībām.
- `admin_listen`: pārvaldības saskarnes un monitoringu rādītāju klausīšanās adrese.
- `default_org_timeout`: jaunai izveidotai organizācijai noklusējuma pārtraukuma laika veidne milisekundēs (`0` nozīmē bez ierobežojuma).
- `tls_mode`: pārraides drošības režīms; atbalstīti režīmi `disabled`, `allow` un `require`. Pēdējiem diviem nepieciešams vienlaikus konfigurēt `tls_cert` un `tls_key`.
- `pg`、`mariadb`、`oracle`、`valkey`: katra dzinēja atsevišķā konfigurācijas sadaļa; `enabled` kontrolē klausīšanās aktivizēšanu, bet `plain_listen` norāda nešifrētas klausīšanās adresi.
- `valkey.inline_value_max_byte`: maksimālais vērtības apjoms, ko var glabāt tieši; pārsniedzot šo robežu, vērtība tiek pārcelta uz fragmentētu glabāšanu.
- `tikv.pd_endpoint_li`: ar komatiem atdalītu PD mezglu adresu saraksts.

## Iepriekš kompilēta izlaidīšana un daudzplatformu būvēšana

Ikreiz, kad tiek publicēta `pg-v*` atzīme, darbplūsma vienlaikus Linux konteinerī izveido izlaidības pakotnes sešiem mērķiem — Linux, macOS un Windows (MSVC) — (`anydb.pg-<os>-<arch>.tar.zst` un `SHA256SUMS.txt`) un publicē tās GitHub Releases.

Lokālais iepriekšējās būvēšanas, validācijas un viena klikšķa izlaidīšanas process:

```bash
# Lokālā Docker krusteniskā kompilācija un visu mērķu validācija (pēc noklusējuma tiek izmantots ci/env/local.env attēla avots)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Pārskatīšana vai viena klikšķa izlaidīšanas izpilde (atjaunināt VERSION, izdarīt commit, pievienot atzīmi un ar SSH publicēt GitHub)
./dist.js --dry-run
./dist.js
```

Par slāņotajām apkārtējās vides mainīgajām (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), regulārajām attēlu atjaunināšanām un darbplūsmas skriptu aprakstu skatiet [Daudzplatformu izlaidīšana un nepārtrauktā integrācija](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Informāciju par veiktspējas slodzes testiem un salīdzinājuma rezultātiem skatiet [bench](https://atomgit.com/anydb/bench).
