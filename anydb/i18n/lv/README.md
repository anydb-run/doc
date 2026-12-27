<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lv/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lv/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lv/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/lv/mobile.24.svg" width="100%" alt="Noklikšķiniet, lai izmēģinātu AnyDB — daudzprotokolu izkliedēto datubāzi" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB ir pilnībā Rustā rakstīta daudzprotokolu datubāze, kas būvēta, izmantojot vienotu atslēgu un vērtību glabāšanas saskarni, viena kodola kopīgo bezslēģa darbības laiku un lokālu augstas blīvuma glabāšanas dzinēju.

Tā apvieno vairākus protokolus, izmantojot vienotu glabāšanas dzinēju, vairāku nomīšu arhitektūru un resursu izmantošanas uzskaiti, tādēļ nav nepieciešams uzturēt atsevišķus eksemplārus dažādiem dzinējiem. Tā atbalsta plūstošu mērogošanu un vairāku miljonu neaktīvo savienojumu dehidrāciju un apturēšanu.

Papildus darbībai kā neatkarīga galvenā datubāze AnyDB var tieši pieslēgt kā esošas PostgreSQL (PG) vai Valkey (Redis) galvenās datubāzes repliku, lai nodrošinātu dublējumus citā atrašanās vietā, izmantotu tikai lasāmu analīzi un veiktu inkrementālu migrāciju. MariaDB un Oracle līdzvērtīgas iespējas joprojām ir iekļautas izstrādes plānā.

## Protokolu atbalsts

PostgreSQL un Valkey pēc noklusējuma ir iespējoti servera pusē, un tos var pēc vajadzības izslēgt, izmantojot Cargo funkciju karodziņus. MariaDB un Oracle neietilpst noklusējuma funkciju kopā un ir jāieslēdz eksplicīti. Katrs protokols klausās atsevišķā ostā un izolē savus datus, izmantojot atslēgu telpas prefiksu, tādēļ vienā eksemplārā var tikt mitināti vairāki darba apgabali, kas neietekmē cits citu.

- PostgreSQL (`pg`, pēc noklusējuma iespējots, noklusējuma osta `5432`): PostgreSQL 19 protokols un divvirzienu loģiskā replikācija, pamatojoties uz `pgoutput`.
- Valkey (`valkey`, pēc noklusējuma iespējots, noklusējuma osta `6379`): Valkey 9.2 protokols (pēc noklusējuma RESP2, ko var paaugstināt līdz RESP3, izmantojot `HELLO 3`), Lua 5.1/funkcijas (pēc noklusējuma RESP2, ko var iespējot, izmantojot `setresp(3)`) un `PSYNC2`/AOF replikācija.
- MariaDB (`mariadb`, pēc noklusējuma atspējots, iekļauts attīstības plānā, noklusējuma osta `3306`): MariaDB 13.2 protokols un divvirzienu Binlog replikācija.
- Oracle (`oracle`, pēc noklusējuma atspējots, iekļauts attīstības plānā, noklusējuma osta `1521`): semantika, kas balstīta uz [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS protokols un loģisko izmaiņu straume.

Kompleksi regresijas testi, kas nodrošina saderību ar galvenajiem darba plūsmiem atklātā pirmkoda lietojumos un pārvaldības rīkos, skatīt [compat](https://atomgit.com/anydb/compat).

## Replikas un dublējumglabāšana citā atrašanās vietā

Izmantojot katra protokola natīvo replikācijas plūsmu, AnyDB var sinhronizēt datus kā repliku, nemodificējot esošo galveno datubāzi vai lietojumprogrammas kodu:

- Attālā katastrofu atkopšanas dublēšana: abonē augšplūsmas galvenās datubāzes izmaiņas starp datu centriem un saglabā tās vienotā atslēgu un vērtību glabāšanā.
- Tikai lasāmu un atskaišu slodzes novirzīšana: apstrādājiet tikai lasāmus biznesa vaicājumus, statistikas eksportus un dublējumglabāšanas datu iegūšanu, lai samazinātu avota galvenās datubāzes slodzi.
- Divvirzienu cilpu novēršana un posmveida pāreja: izmantojiet darījumu avota identifikatorus, lai novērstu replikācijas cilpas, un migrācijas laikā atbalstiet divvirzienu rakstīšanas salīdzināšanu un pārejas izmēģinājumus.

## Daudznomnieku vide un pārvaldība

- Organizāciju un datubāžu izolācija: tiek atbalstīti `u64` organizācijas identifikatori un `u64` datubāzes identifikatori. Neaktīva organizācija patērē tikai aptuveni 1 KB metadatu un tai netiek piešķirti atsevišķi pavedieni vai tukšie apgabali.
- Savienojumu plānošana un stāvokļa dehidratācija: izmantojot [hio](https://crates.io/crates/hio), tiek nodrošināta katra kodola piesaiste un bloķēšanas nevajadzīgs tīkla notikumu cilpas darbs. Neaktivizētu savienojumu stāvokli var dehidratēt un apturēt, lai uzturētu atmiņas pamatlīmeni saprātīgā diapazonā.
- Četru līmeņu laika limitu pārvaldība: par laika limita augšējo robežu tiek izmantota mazākā nenulles vērtība organizācijas, datubāzes, lietotāja un sesijas līmenī, tādējādi vienoti ierobežojot lēnus vaicājumus un ilgstošus darījumus.
- Patēriņa uzskaita un izmaksu sadale: reāllaikā tiek uzskaitīts organizācijas, datubāzes un lietotāja lasījumu, rakstīšanas, skaitļošanas un glabāšanas patēriņš, atvieglojot vairāku organizāciju maksājumu sistēmas izveidi.

## Īpaši lieli konteineri un ķīniešu teksta vārdu sadalīšana

- Simtu miljonu līmeņa konteineru glabāšana: Valkey (Redis) konteineri — Hash, Set, ZSet, List, Stream un Bitmap — tiek sadalīti apakšatslēgās ar versijām un glabāti atslēgu un vērtību glabāšanā. Lielie konteineri tiek dzēsti, izmantojot versiju pārslēgšanu kopā ar asinhrono fona tīrīšanu, savukārt bloķējošo rindu atmodināšanu nodrošina izmaiņu straumes un paziņojumi starp kodoliem.
- Ķīniešu teksta vārdu sadalīšana un pilnteksta meklēšana: gan SQL pilnteksta meklēšana, gan Valkey Search izmanto [mcut](https://crates.io/crates/mcut) ķīniešu teksta vārdu sadalīšanai un [lexf](https://crates.io/crates/lexf) vārdu formas normalizēšanai, lai izveidotu apgrieztos indeksus.

## Izstrādes plāns: MariaDB un Oracle

Šajā posmā lietotājiem pieejamajā izdevumā ietilpst PostgreSQL, Valkey un kopīgie pamatkomponenti. MariaDB un Oracle protokoli, dialekti, sistēmas skati, replikācija un saderības komplekti joprojām atrodas koda repozitorijā un regresijas testu pārbaudes slieksnī, taču netiks iekļauti noklusējuma izdevumā:

- `app/srv` un `app/embed` noklusējuma Cargo funkcijas ietver tikai `pg`, `valkey`, `builtin_all` un `pg_abi`; MariaDB vai Oracle kompilēšanai nepieciešams tieši iespējot `mariadb` vai `oracle` funkciju.
- Konteineru un vietējās izstrādes konfigurācijās `mariadb.enabled` un `oracle.enabled` pēc noklusējuma ir iestatītas uz `false`; tās var atkārtoti iespējot, izmantojot īpašas integrācijas konfigurācijas.
- Attiecīgie uzdevumu kartīši atrodas direktorijā `issue/next/` un ir grupēti pēc saderības komplektiem, pārvaldības, replikācijas, ekosistēmas lietojumiem un veiktspējas. Pašlaik galvenajai attīstības zarojumam tiem nav piešķirts paralēls izstrādes kanāls.
- `./test.sh` un `./sh/clippy.sh` joprojām izmanto `--all-features`, tādēļ esošie testi abiem dzinējiem joprojām kalpo kā regresijas testu pārbaudes slieksnis, nevis kā pašreizējie pieņemšanas mērķi.

Lai tās atkārtoti iespējotu, vispirms jāpabeidz PostgreSQL, Valkey un kopīgo pamatkomponentu P0/P1 uzdevumu atlikums, jānodrošina vismaz viens reproducējams reālas lietojumprogrammas pieņemšanas ceļš un jāpārliecinās, ka tās atkal neaizņems kopīgos izpildītājus vai protokola ceļus.

## Moduļu struktūra

- `core/`: ar protokolu neatkarīgi pamattipi, aritmētiskā kodēšana, kārbiņu serializācija, pilnteksta meklēšanas pamatstruktūras un vektorizētu izteiksmju izvērtēšana.
- `net/`: starpprotokolu kopīgie tīkla primitīvi un klausītāju konfigurācija.
- `kv/`: vienota glabāšanas saskarne (`spi`), kompakts formāts, lokāls LSM dzinējs, MVCC darījumi, fragmentu maršrutēšana, RPC un asinhrona kompresija.
- `engine/`: direktoriju metadati, AutoID, indeksi, darījumu glabāšana, tiešsaistes DDL, partīcijas, pilnteksta meklēšana, organizāciju direktoriji, resursu izmantošanas uzskaites un izmaiņu fiksēšana.
- `sql/`: SQL dialekti, starpformāts, plāna optimizācija, izpildītājs, virtuālā mašīna un trigeri.
- `db/pg/`: PostgreSQL protokols, sintakses analīze, piesaiste, tīkla piekļuve, dzinējs, sistēmas skati un loģiskā replikācija.
- `db/valkey/`: Valkey protokols, glabāšana, serveris, replikācija, rindas, Lua, JSON un meklēšana.
- `db/mariadb/`, `db/oracle/`: attīstības plānā iekļautie MariaDB un Oracle protokoli un to realizācijas.
- `plugin/`: iebūvēti paplašinājumu spraudņi un ar PG C ABI saderīgi adapteri.
- `app/`: iegultais darbības laiks, servera demoni, pārvaldības saskarne un komandrindas rīki.
- `dev/`: testa aizstājēji un izstrādes palīgrīki darbības laikā.
- `tests/`: kodola saderības novērtējuma un gala līdz gala validācijas testu gadījumi.

## Ātra sākšana, izmantojot konteinerus

Klonsējiet neatkarīgo [AnyDB konteineru izvietošanas repozitoriju](https://github.com/anydb-run/docker), lai ar vienu komandu palaistu lokālu viena mezgla vai iebūvētas vadības konsoles izstrādes vidi:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimāls viena mezgla pakalpojums (datus pastāvīgi glabā mapē ./data/anydb)
./up.js

# Vai arī palaidiet viena klikšķa lokālo izstrādes vidi, kurā ietilpst pgAdmin 4, phpMyAdmin un DbGate konsoles bez paroles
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
```

- `keyspace_prefix`: visiem dzinējiem kopīgs atslēgu telpas prefikss.
- `node_id`: globāli unikāls mezgla numurs.
- `auto_create_keyspace`: vai automātiski izveidot atslēgu telpu, ja tā nepastāv.
- `worker_core_cnt`: darba kodolu skaits. Sistēma automātiski piešķirs vēl vienu infrastruktūras kodolu CDC un GC vajadzībām.
- `admin_listen`: pārvaldības saskarnes un monitoringu rādītāju klausīšanās adrese.
- `default_org_timeout`: jaunai izveidotai organizācijai noklusējuma pārtraukuma laika veidne milisekundēs (`0` nozīmē bez ierobežojuma).
- `tls_mode`: pārraides drošības režīms; atbalstīti režīmi `disabled`, `allow` un `require`. Pēdējiem diviem nepieciešams vienlaikus konfigurēt `tls_cert` un `tls_key`.
- `pg`、`mariadb`、`oracle`、`valkey`: katra dzinēja atsevišķā konfigurācijas sadaļa; `enabled` kontrolē klausīšanās aktivizēšanu, bet `plain_listen` norāda nešifrētas klausīšanās adresi.
- `valkey.inline_value_max_byte`: maksimālais vērtības apjoms, ko var glabāt tieši; pārsniedzot šo robežu, vērtība tiek pārcelta uz fragmentētu glabāšanu.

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
