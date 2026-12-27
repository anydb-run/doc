<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nl/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nl/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nl/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nl/mobile.24.svg" width="100%" alt="Probeer AnyDB, de veelprotocol gedistribueerde database" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB is een volledig in Rust geschreven veelprotocol-database, opgebouwd op een uniforme sleutel-waarde opslaginterface, een single-core lock-free gedeelde runtime en een lokaal high-density opslagengine.

Het integreert meerdere protocolle op een uniforme opslagengine, multi-tenant en verbruiksmeting-basis, zonder dat voor verschillende engines apart onderhouden instanties nodig zijn. Het ondersteunt soepele schaling en het ontkoppelen en in de wacht stellen van miljoenen inactieve verbindingen.

Naast gebruik als onafhankelijke primairdatabase kan AnyDB ook direct worden aangesloten als replica van een bestaande PostgreSQL (PG)- of Valkey (Redis)-primairdatabase, voor offsite-backups, afleizen van alleen-lezen-analyses en incrementele migratie. Vergelijkbare functionaliteit voor MariaDB en Oracle staat nog op de roadmap.

## Protocolondersteuning

PostgreSQL en Valkey zijn standaard ingeschakeld op de server en kunnen op maat worden uitgeschaald via Cargo feature-vlaggen. MariaDB en Oracle maken niet deel uit van de standaard feature-set en moeten expliciet worden ingeschakeld. Elk protocol luistert op een eigen poort en wordt via een key-space-prefix geïsoleerd in een gewijde data-ruimte, zodat een enkele instantie meerdere workspaces kan hosten zonder elkaars ruimte te verstoren.

- PostgreSQL (`pg`, standaard ingeschakeld, standaardpoort `5432`): PostgreSQL 19-protocol en bidirectionele logische replicatie op basis van `pgoutput`.
- Valkey (`valkey`, standaard ingeschakeld, standaardpoort `6379`): Valkey 9.2-protocol (standaard RESP2, upgraden naar RESP3 via `HELLO 3`), Lua 5.1/functies (standaard RESP2, RESP3 inschakelen via `setresp(3)`) en `PSYNC2`/AOF-replicatie.
- MariaDB (`mariadb`, standaard uitgeschakeld, roadmap, standaardpoort `3306`): MariaDB 13.2-protocol en bidirectionele Binlog-replicatie.
- Oracle (`oracle`, standaard uitgeschakeld, roadmap, standaardpoort `1521`): semantiek op basis van [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-protocol en logische wijzigingsstroom.

End-to-end-regressietests die de compatibiliteit dekken met de kernwerkprocessen van open source-toepassingen en beheertools; zie [compat](https://atomgit.com/anydb/compat).

## Replicas en offsite-backups

Door de native replicatiestromen van elk protocol in te lezen, kan AnyDB gegevens als replica synchroniseren zonder bestaande primairdatabases of applicatiecode te wijzigen:

- Gedistribueerde rampenherstelback-ups: abonneer op wijzigingen van een upstream-primaire database in een ander datacentrum en persisteer deze naar de uniforme sleutel-waarde opslag.
- Afneming van alleen-lezen- en rapportagebelasting: afhandelen van alleen-lezen transacties, statistische exporten en back-upophaal om de belasting van de bron-primairdatabase te verminderen.
- Tweerichtings loopvoorkoming en gefaseerde cutover: transactieherkomst-ID's voorkomen replicatiecirkels; gedubbelde schrijfvergelijking en cutover-oefeningen tijdens migratie worden ondersteund.

## Multitenancy en governance

- Organisatie- en database-isolatie: ondersteunt `u64`-organisatie-identifiers en `u64`-database-identifiers. Inactieve organisaties verbruiken slechts zo'n 1 KB metadata en krijgen geen gewijde thread of lege ruimte toegewezen.
- Verbindingsscheduling en dehydratie van status: per-core binding en lock-vrije netwerk event-loops via [hio](https://crates.io/crates/hio). De status van inactieve verbindingen kan worden gedehydrateerd en gesuspendeerd om het geheugenbasisprofiel redelijk te houden.
- Vierlaagse timeout-governance: de kleinste niet-nulwaarde op het niveau van organisatie, database, gebruiker en sessie wordt aangehouden als timeout-maximum, waarmee een uniforme beperking wordt opgelegd aan traag queries en langlopende transacties.
- Verbruiksmetering en kostverdeling: real-time meting van lees/schrijf-, berekenings- en opslagverbruik per organisatie, database en gebruiker, ter ondersteuning van een multi-organisatie factureringssysteem.

## Ultra-grote containers en Chinese tekstsegmentatie

- Opgeslagen containers op schaal van honderden miljoenen: Hash-, Set-, ZSet-, List-, Stream- en Bitmap-containers in Valkey (Redis) worden opgesplitst in versie-gebaseerde subkeys en opgeslagen in de sleutel-waarde opslag. Grootte containers worden verwijderd via versieschakeling gecombineerd met asynchrone achtergrondopruiming, terwijl het wakkermaken van blokkerende wachtrijen wordt aangedreven door de wijzigingsstroom en intercore-meldingen.
- Chinese tekstsegmentatie en full-text search: zowel SQL-full-text search als Valkey Search gebruiken [mcut](https://crates.io/crates/mcut) voor Chinese segmentatie en [lexf](https://crates.io/crates/lexf) voor morfologische normalisatie bij het opbouwen van een omgekeerde index.

## Roadmap: MariaDB en Oracle

Het voor de gebruiker bestemde leveringsbereik van deze fase omvat PostgreSQL, Valkey en de gedeelde basiscomponenten. Protocollen, dialecten, systeemweergaven, replicatie- en compatibiliteitspakketten voor MariaDB en Oracle blijven aanwezig in de codebase en de regressietestgates, maar worden niet opgenomen in de standaardrelease:

- De standaard Cargo-features van `app/srv` en `app/embed` omvatten alleen `pg`, `valkey`, `builtin_all` en `pg_abi`; voor het compileren van MariaDB of Oracle moeten de `mariadb`- of `oracle`-feature expliciet worden ingeschakeld.
- Container- en lokale ontwikkelingsconfiguraties stellen `mariadb.enabled` en `oracle.enabled` standaard op `false`; speciale integratieconfiguraties kunnen ze opnieuw inschakelen.
- De bijbehorende taakkaarten staan in de `issue/next/`-map, gegroepeerd op compatibiliteitspakket, beheer, replicatie, ecosysteemtoepassingen en prestaties. De huidige hoofdlijn heeft er nog geen parallelle ontwikkelsporen voor toegewezen.
- De `./test.sh` en `./sh/clippy.sh` gebruiken nog steeds `--all-features`, waardoor de bestaande tests voor beide engines nog als regressietestgate dienen en niet als actuele acceptatiedoel.

Om ze opnieuw in te schakelen, moeten eerst de P0/P1 backlogs voor PostgreSQL, Valkey en de gedeelde basiscomponenten worden afgerond, moet er minimaal één reproduceerbare acceptatieroute met een echte toepassing worden aangeleverd, en moet worden bevestigd dat ze de gedeelde executor of protocolroutes niet opnieuw gaan bezetten.

## Modulestructuur

- `core/`: protocol-onafhankelijke basistypen, arithmetische codering, tupels-serialisatie, full-text basisstructuren en gevectoriseerde expressie-evaluatie.
- `net/`: netwerkpriemities en listener-assemblage die door alle protocolle worden gedeeld.
- `kv/`: uniforme opslaginterface (`spi`), compacte formaten, lokale LSM-engine, MVCC-transacties, shard-routering, RPC en asynchrone compressie.
- `engine/`: catalogus-metadata, AutoID, indexen, transactieopslag, online DDL, partities, full-text search, organisatiecatalogus, verbruiksmeting en change data capture.
- `sql/`: SQL-dialecten, intermediaire representatie, plannoptimalisatie, executor, virtuele machine en triggers.
- `db/pg/`: PostgreSQL-protocol, parsing, binding, netwerktoegang, engine, systeemweergaven en logische replicatie.
- `db/valkey/`: Valkey-protocol, opslag, server, replicatie, wachtrijen, Lua, JSON en zoekfunctie.
- `db/mariadb/`, `db/oracle/`: MariaDB- en Oracle-protocols en implementaties die op de roadmap staan.
- `plugin/`: ingebouwde extensieplugins en een PG C ABI-compatibele adapter.
- `app/`: ingebouwde runtime, service-daemon, beheerinterface en command-line tools.
- `dev/`: test-stubs en ontwikkelingsondersteunende runtime.
- `tests/`: core-compatibiliteitsbeoordelingen en end-to-end verificatietestgevalle.

## Snel starten met containers

Kloon de aparte [AnyDB-containersrepository](https://github.com/anydb-run/docker) om met één klik een lokale single-node- of ontwikkelomgeving met ingebouwd console te starten:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimaal single-node service (data persistentie gemount naar ./data/anydb)
./up.js

# Of start via de one-click lokale ontwikkelomgeving, die password-vrije pgAdmin 4, phpMyAdmin en DbGate consoles bevat
./dev.js
```

Voor netwerken in het vasteland van China kan als alternatief het AtomGit-adres `https://atomgit.com/anydb/docker.git` worden gebruikt. Zie [docker](https://atomgit.com/anydb/docker) voor meer informatie over configuratieopties en parameters.

## Compileren en uitvoeren

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Tests uitvoeren

Voer in de hoofdmap van de repository `./test.sh` uit om alle functies in te schakelen, de reguliere tests uit te voeren en mislukkingen samen te vatten. Gebruik tijdens ontwikkeling `-p` om pakketten te selecteren en `--test` om testgroepen te selecteren, zodat irrelevante tests niet worden gecompileerd. Aan het eind kan een fragment met testgevalsnamen worden toegevoegd.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

De testgevallen voor Valkey-rechten, commando's, netwerk, pipelines en opslag bevinden zich respectievelijk onder `access`, `command`, `network`, `pipeline` en `storage`. Plaats nieuwe testgevallen in de betreffende map en registreer de module in `main.rs`. Tests die een aparte globale allocator vereisen, moeten afzonderlijk worden gecompileerd.

De beheerinterface heeft een aparte werkruimte. Voer `./app/admin/test.sh` uit om lokale rechten en lees-schrijftoegang tot verbruiksgegevens te controleren. Voeg `--all` toe om gelijktijdig een werkelijk geopende database, berekengroepen en de metingsworkflow te verifiëren; hiervoor moet eerst `anydbd` worden gebouwd.

### Configuratie

Configuratiebestanden gebruiken het [NestedText](https://nestedtext.org/)-formaat en worden geparseerd door [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: het door alle engines gedeelde key-space prefix.
- `node_id`: het globaal unieke nodenummer.
- `auto_create_keyspace`: of er automatisch een key-space wordt aangemaakt wanneer deze niet bestaat.
- `worker_core_cnt`: het aantal werkcores. Het systeem reserveert automatisch een extra infrastructuurcore voor CDC en GC.
- `admin_listen`: het luisteradres voor de beheerinterface en monitoringmetrieken.
- `default_org_timeout`: de standaardtimeoutsjablon voor nieuw aangemaakte organisaties, in milliseconden (`0` betekent onbeperkt).
- `tls_mode`: transportbeveiligingsmodus; ondersteunt `disabled`, `allow` en `require`; de laatste twee vereisen dat zowel `tls_cert` als `tls_key` worden geconfigureerd.
- `pg`, `mariadb`, `oracle`, `valkey`: afzonderlijke configuratiesecties per engine; `enabled` regelt de luisterschakelaar en `plain_listen` configureert het adres voor onversleuteld luisteren.
- `valkey.inline_value_max_byte`: bovengrens voor het inline opslaan van waarden; daarboven wordt overgeschakeld naar het chunkpad.

## Gecompileerde release en cross-platform build

Bij elke push van het `pg-v*`-label bouwt de workflow gelijktijdig in een Linux-container de releasepakketten voor zes doelen op Linux, macOS en Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` en `SHA256SUMS.txt`) en publiceert deze in GitHub Releases.

Lokale proefbouw, verificatie en one-click-releaseproces:

```bash
# Lokale Docker-crosscompileren en verificatie van alle doelen (standaard: image-bron uit ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Voorvertoning of uitvoering van de one-click release (VERSION bijwerken, commit, tag toevoegen en via SSH naar GitHub pushen)
./dist.js --dry-run
./dist.js
```

Gestapelde omgevingsvariabelen (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), geplande image-updates en de uitleg van de workflowscripts staan in [Cross-platform release en continue integratie](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Zie [bench](https://atomgit.com/anydb/bench) voor prestatiedruktests en vergelijkingsresultaten.
