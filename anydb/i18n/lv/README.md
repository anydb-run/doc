# AnyDB

AnyDB ir tīri Rust valodā rakstīta izplatīta daudzprotokolu datubāze, kas balstīta uz [TiKV](https://github.com/tikv/tikv) atslēgu-vērtību krātuvi un bezbloķēšanas plānošanu katram kodolam, un tā natīvi atbalsta četrus protokolus: PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) un Valkey(Redis).

Tā apvieno vairākus protokolus vienā izplatītas krātuves, daudznomnieku un uzskaites pamatnē, izvairoties no atsevišķu klasteru uzturēšanas dažādiem dzinējiem; vienlaikus tā atbalsta vienmērīgu horizontālo mērogošanu līdz desmit miljonu līmenim un miljonu tukšgaitas savienojumu mitināšanu.

Papildus darbībai kā neatkarīgai primārajai datubāzei AnyDB var arī tieši pievienoties kā esošas PostgreSQL(PG), MariaDB(MySQL), Oracle, Valkey(Redis) primārās datubāzes sekundārā datubāze — attālinātai dublēšanai, tikai lasāmas analīzes sadalei un pakāpeniskai migrācijai.

## Protokolu atbalsts

Serverī pēc noklusējuma ir iespējoti visi protokoli, un tos var pēc vajadzības sašaurināt ar Cargo līdzekļu slēdžiem; katrs protokols klausās atsevišķā portā un pēc konfigurējama prefiksa izolē savu Keyspace, tāpēc viens TiKV klasteris var mitināt vairākus savstarpēji netraucējošus AnyDB eksemplārus.

| Protokols | Noklusējuma ports | Līdzekļa slēdzis | Saderības un replicēšanas tvērums |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 protokols un `pgoutput` divvirzienu loģiskā replicēšana |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 protokols un Binlog divvirzienu replicēšana |
| Oracle(IvorySQL) | `1521` | `oracle` | Atsauce uz [IvorySQL](https://github.com/IvorySQL/IvorySQL) semantiku, TNS protokolu un loģisko izmaiņu plūsmu |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 protokols (pēc noklusējuma RESP2, atbalsta `HELLO 3` uzlabošanu uz RESP3), Lua 5.1/Function (pēc noklusējuma RESP2, atbalsta `setresp(3)` RESP3 iespējošanai) un `PSYNC2`/AOF replicēšana |

Galvenās plūsmas saderības un atvērtā pirmkoda lietojumprogrammu, pārvaldības rīku gala regresijas testi atrodas [compat](https://atomgit.com/anydb/compat).

## Sekundārās datubāzes un attālinātā dublēšana

Izmantojot katra protokola natīvo replicēšanas plūsmu, AnyDB var sinhronizēt datus kā sekundārā datubāze, nemainot esošo biznesa primāro datubāzi un lietojumprogrammas kodu:

- Attālinātā katastrofu atkopšanas dublēšana: starp datu centriem abonē augšupējās primārās datubāzes izmaiņas un centralizēti tās saglabā vienā TiKV klasterī.
- Tikai lasāmo vaicājumu un pārskatu sadale: pārņem biznesa tikai lasāmos vaicājumus, statistikas eksportu un dublējumu lejupielādi, mazinot slodzi uz avota primāro datubāzi.
- Divvirzienu cilpu novēršana un pakāpeniska pārslēgšana: ar transakciju izcelsmes identifikatoru novērš cilpveida replicēšanu, atbalsta dubultās rakstīšanas salīdzināšanu un pārslēgšanas mēģinājumus migrācijas laikā.

## Daudznomnieku vide un pārvaldība

- Nomnieku un datubāžu izolācija: atbalsta `u64` līmeņa nomnieku un `u64` līmeņa datubāžu identifikatorus; tukšgaitas nomnieks aizņem tikai aptuveni 1 KB metadatu, nepiešķirot atsevišķu pavedienu vai tukšu Region.
- Savienojumu plānošana un atūdeņošana: uz [hio](https://crates.io/crates/hio) pamata ir realizēta saistīšana ar katru kodolu un bezbloķēšanas tīkla notikumu cilpa; tukšgaitas savienojumu stāvokli var atūdeņot un novietot, lai kontrolētu atmiņas apakšējo robežu.
- Četru līmeņu taimautu pārvaldība: pēc nomnieka, datubāzes, lietotāja un sesijas četriem līmeņiem tiek ņemta mazākā nulles vērtība kā taimauta augšējā robeža, vienoti ierobežojot lēnus vaicājumus un garas transakcijas.
- Patēriņa atsevišķa uzskaite: reāllaikā pēc nomnieka, datubāzes un lietotāja uzskaita lasīšanas, rakstīšanas, skaitļošanas un krātuves patēriņu, atvieglojot daudznomnieku norēķinu sistēmas izveidi.

## Milzīgs konteineru apjoms un ķīniešu valodas vārdu segmentācija

- Simtiem miljonu konteineru krātuve: Valkey(Redis) Hash, Set, ZSet, List, Stream, Bitmap tiek sadalīti pa versijotām apakšatslēgām un glabāti TiKV; lielu konteineru dzēšana tiek veikta ar versijas pārslēgšanu kopā ar fona asinhrono tīrīšanu, bet bloķējošās rindas tiek modinātas ar izmaiņu plūsmu un starpkodolu paziņojumiem.
- Ķīniešu valodas vārdu segmentācija un pilnteksta meklēšana: SQL pilnteksta meklēšana un Valkey meklēšana kopīgi izmanto [mcut](https://crates.io/crates/mcut) ķīniešu valodas vārdu segmentāciju un [lexf](https://crates.io/crates/lexf) lemmatizāciju, lai veidotu invertēto indeksu.

## Moduļu struktūra

| Direktorijs | Atbildība |
| --- | --- |
| `core/` | No protokola neatkarīgi tipi, aritmētiskā kodēšana, kortežu serializācija un vektorizēta izteiksmju izvērtēšana |
| `codec/` | Binārās kodēšanas un koda ģenerēšanas rīki |
| `kv/` | TiKV gRPC transporta slānis, plūsmas kontrole, Keyspace rokturi un darījumu koordinācija |
| `engine/` | Kataloga metadati, AutoID, indeksi, darījumu krātuve, tiešsaistes DDL, sadalīšana un pilnteksta meklēšana |
| `pg/` | PostgreSQL vadu protokols, tīkla piekļuve, SPI, loģiskā replicēšana un servera puse |
| `sql/` | SQL parsēšana, optimizētājs, izpildes plānu ģenerēšana, sistēmas skati, procesuālā valoda un trigeri |
| `plugin/` | Iebūvēti paplašinājumu spraudņi un PG C ABI saderības adaptācija |
| `app/` | Iegultais izpildlaiks, servisa dēmons un komandrindas rīki |
| `tests/` | Pamatkodola saderības novērtēšanas un no gala līdz galam validācijas testgadījumi |

## Ātra konteinera palaišana

Klonsējiet neatkarīgo [AnyDB konteinera izvietošanas repozitoriju](https://github.com/anydb-run/docker), lai ar vienu klikšķi izmēģinātu demonstrācijas klasteri vai vietējo izstrādes vidi ar iebūvētu konsoli:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimālais demonstrācijas klasteris (dati tiek saglabāti mapēs ./data/pd un ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Vai arī palaidiet vietējo izstrādes vidi ar vienu klikšķi un bezparoles pgAdmin konsoli
cd dev && ./up.js
```

Ķīnas tīklā var izmantot AtomGit adresi `https://atomgit.com/anydb/docker.git`; papildu konfigurācijas un parametru aprakstus skatiet [docker](https://atomgit.com/anydb/docker).

## Būvēšana un palaišana

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfigurācijas fails ir [NestedText](https://nestedtext.org/) formātā (to parsē [serde_nt](https://crates.io/crates/serde_nt)):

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

- `keyspace`: API v2 Keyspace nosaukums.
- `auto_create_keyspace`: vai automātiski izveidot Keyspace, izmantojot PD, ja tas trūkst.
- `worker_core_cnt`: darba kodolu skaits; papildus automātiski piešķir 1 infrastruktūras kodolu, kas atbild par CDC un GC.
- `plain_listen`: vienkāršā teksta pakalpojuma klausīšanās adrese.
- `admin_listen`: administrācijas un monitoringa metriku klausīšanās adrese.
- `default_tenant_timeout`: jauna nomnieka noklusējuma noildzes veidne (milisekundes, `0` nozīmē bez ierobežojuma).
- `tls_mode`: transporta drošības režīms, atbalsta `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: ar komatu atdalīts PD mezglu adrešu saraksts.

Veiktspējas stresa testu un salīdzinājuma rezultāti skatāmi [bench](https://atomgit.com/anydb/bench).
