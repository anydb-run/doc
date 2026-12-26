<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nl/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nl/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nl/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nl/mobile.24.svg" width="100%" alt="Klik om de multi-protocol gedistribueerde database AnyDB te proberen" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB is een volledig in Rust geschreven, gedistribueerde multiprotocoldatabase. Het is gebaseerd op de [TiKV](https://github.com/tikv/tikv) sleutel-

Het bundelt diverse protocollen op een uniform gedistribueerd opslagplatform met multi-tenant-ondersteuning en verbruiksmetering, zodat er geen afzonderlijke clusters per engine meer nodig zijn. Het biedt soepele horizontale schaalbaarheid tot op tientallen-miljoenen-schaal en kan miljoenen inactieve verbindingen verwerken.

Naast gebruik als onafhankelijke primairdatabase kan AnyDB ook direct worden aangesloten als replica van een bestaande PostgreSQL (PG)- of Valkey (Redis)-primairdatabase, voor offsite-backups, afleizen van alleen-lezen-analyses en incrementele migratie. Vergelijkbare functionaliteit voor MariaDB en Oracle staat nog op de roadmap.

## Protocolondersteuning

PostgreSQL en Valkey zijn standaard ingeschakeld op de server en kunnen via Cargo feature-flags naar wens worden aangepast. MariaDB en Oracle behoren niet tot de standaard feature-set en moeten expliciet worden ingeschakeld. Elk protocol luistert op een eigen poort en isoleert zijn dedicated keyspace via een configureerbare prefix, zodat één TiKV-cluster meerdere AnyDB-kan huisvesten zonder dat ze elkaar verstoren.

| Protocol | Standaardpoort | Feature-flag | Standaardstatus | Compatibiliteits- en replicatiebereik |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Ingeschakeld | PostgreSQL 19-protocol en tweerichtingslogische replicatie op basis van `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Ingeschakeld | Valkey 9.2-protocol (standaard RESP2, upgrade naar RESP3 via `HELLO 3`), Lua 5.1/functies (standaard RESP2, RESP3 activeren via `setresp(3)`) en `PSYNC2`/AOF-replicatie |
| MariaDB(MySQL) | `3306` | `mariadb` | Uitgeschakeld, roadmap | MariaDB 13.2-protocol en tweerichtings Binlog-replicatie |
| Oracle(IvorySQL) | `1521` | `oracle` | Uitgeschakeld, roadmap | Semantiek op basis van [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-protocol en logische wijzigingsstroom |

End-to-end-regressietests die de compatibiliteit dekken met de kernwerkprocessen van open source-toepassingen en beheertools; zie [compat](https://atomgit.com/anydb/compat).

## Replicas en offsite-backups

Door de native replicatiestromen van elk protocol in te lezen, kan AnyDB gegevens als replica synchroniseren zonder bestaande primairdatabases of applicatiecode te wijzigen:

- Offsite-disaster-recovery: abonnement op wijzigingen van upstream-primairdatabases in andere datacenters, centraal gepersisteerd in hetzelfde TiKV-cluster.
- Afneming van alleen-lezen- en rapportagebelasting: afhandelen van alleen-lezen transacties, statistische exporten en back-upophaal om de belasting van de bron-primairdatabase te verminderen.
- Tweerichtings loopvoorkoming en gefaseerde cutover: transactieherkomst-ID's voorkomen replicatiecirkels; gedubbelde schrijfvergelijking en cutover-oefeningen tijdens migratie worden ondersteund.

## Multitenancy en governance

- Organisatie- en databaseisolatie: ondersteunt `u64`-organisatie-ID's en `u64`-database-ID's. Inactieve organisaties verbruiken slechts ca. 1 KB metadata en krijgen geen dedicated threads of lege Regions toegewezen.
- Verbindingsscheduling en dehydratie van status: per-core binding en lock-vrije netwerk event-loops via [hio](https://crates.io/crates/hio). De status van inactieve verbindingen kan worden gedehydrateerd en gesuspendeerd om het geheugenbasisprofiel redelijk te houden.
- Vierlaagse timeout-governance: de kleinste niet-nulwaarde op het niveau van organisatie, database, gebruiker en sessie wordt aangehouden als timeout-maximum, waarmee een uniforme beperking wordt opgelegd aan traag queries en langlopende transacties.
- Verbruiksmetering en kostverdeling: real-time meting van lees/schrijf-, berekenings- en opslagverbruik per organisatie, database en gebruiker, ter ondersteuning van een multi-organisatie factureringssysteem.

## Ultra-grote containers en Chinese tekstsegmentatie

- Containeropslag op honderd-miljoenen-schaal: Hash-, Set-, ZSet-, List-, Stream- en Bitmap-containers in Valkey (Redis) worden opgesplitst in versiegetagde subsleutels en in TiKV opgeslagen. Grote containers worden verwijderd via versieomschakeling gecombineerd met asynchrone achtergrond-schoonmaak; het ontwaken van blokkerende wachtrijen wordt aangedreven door wijzigingsstromen en inter-core-notificaties.
- Chinese tekstsegmentatie en full-text search: zowel SQL-full-text search als Valkey Search gebruiken [mcut](https://crates.io/crates/mcut) voor Chinese segmentatie en [lexf](https://crates.io/crates/lexf) voor morfologische normalisatie bij het opbouwen van een omgekeerde index.

## Roadmap: MariaDB en Oracle

Het voor de gebruiker bestemde leveringsbereik van deze fase omvat PostgreSQL, Valkey en de gedeelde basiscomponenten. Protocollen, dialecten, systeemweergaven, replicatie- en compatibiliteitspakketten voor MariaDB en Oracle blijven aanwezig in de codebase en de regressietestgates, maar worden niet opgenomen in de standaardrelease:

- De standaard Cargo-features van `app/srv` en `app/embed` omvatten alleen `pg`, `valkey`, `builtin_all` en `pg_abi`; voor het compileren van MariaDB of Oracle moeten de `mariadb`- of `oracle`-feature expliciet worden ingeschakeld.
- Container- en lokale ontwikkelingsconfiguraties stellen `mariadb.enabled` en `oracle.enabled` standaard op `false`; speciale integratieconfiguraties kunnen ze opnieuw inschakelen.
- De bijbehorende taakkaarten staan in de `issue/next/`-map, gegroepeerd op compatibiliteitspakket, beheer, replicatie, ecosysteemtoepassingen en prestaties. De huidige hoofdlijn heeft er nog geen parallelle ontwikkelsporen voor toegewezen.
- De `./test.sh` en `./sh/clippy.sh` gebruiken nog steeds `--all-features`, waardoor de bestaande tests voor beide engines nog als regressietestgate dienen en niet als actuele acceptatiedoel.

Om ze opnieuw in te schakelen, moeten eerst de P0/P1 backlogs voor PostgreSQL, Valkey en de gedeelde basiscomponenten worden afgerond, moet er minimaal één reproduceerbare acceptatieroute met een echte toepassing worden aangeleverd, en moet worden bevestigd dat ze de gedeelde executor of protocolroutes niet opnieuw gaan bezetten.

## Modulestructuur

| Map | Verantwoordelijkheid |
| --- | --- |
| `core/` | Protocol-onafhankelijke types, frame codering/decodering, arithmetische codering, tuple-serialisatie, full-text-basisstructuren en gevectoriseerde expressie-evaluatie |
| `net/` | Gedeelde netwerkp-rimitives en listener-assemblage over protocollen heen |
| `kv/` | TiKV gRPC-transmissielaag, coprocessors, flow control, Keyspace-handels en transactiecoördinatie |
| `engine/` | Catalogusmetadata, AutoID, indexen, transactieopslag, online DDL, partities, full-text search, organisatiecatalogus, verbruiksmetering en wijzigingsopname |
| `sql/` | SQL-dialecten, tussenrepresentatie, plannoptimalisatie, executor, virtuele machine en triggers |
| `db/pg/` | PostgreSQL-protocol, parsing, binding, netwerkaansluiting, engine, systeemweergaven en logische replicatie |
| `db/valkey/` | Valkey-protocol, opslag, server, replicatie, wachtrijen, Lua, JSON en zoeken |
| `db/mariadb/`、`db/oracle/` | MariaDB- en Oracle-protocol en -implementaties in de roadmap |
| `plugin/` | Ingebouwde extensieplugins en PG C ABI-compatibele adapters |
| `app/` | Ingebedde runtime, service-daemons, beheerinterface en opdrachtregeltools |
| `dev/` | Testdummies en ontwikkelingshulpruntimes |
| `tests/` | Kerncompatibiliteitsevaluaties en end-to-end verificatietestgevallen |

## Snel starten met containers

Kloon de afzonderlijke [AnyDB-containerdeployrepository](https://github.com/anydb-run/docker) om met één commando een demonstratiecluster of een lokale ontwikkelomgeving met ingebouwde console te starten:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimaal kerncluster (gegevens persistent gemount naar ./data/pd en ./data/tikv)
./up.js

# Of start een lokale ontwikkelomgeving met één commando, inclusief pgAdmin 4- en phpMyAdmin-console zonder wachtwoord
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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: het door alle engines gedeelde API v2-keyspace-voorvoegsel.
- `node_id`: een wereldwijd uniek nummer voor het berekknoop.
- `auto_create_keyspace`: of een keyspace automatisch door PD wordt aangemaakt wanneer deze niet bestaat.
- `worker_core_cnt`: het aantal werkcores. Het systeem reserveert automatisch een extra infrastructuurcore voor CDC en GC.
- `admin_listen`: het luisteradres voor de beheerinterface en monitoringmetrieken.
- `default_org_timeout`: de standaardtimeoutsjablon voor nieuw aangemaakte organisaties, in milliseconden (`0` betekent onbeperkt).
- `tls_mode`: transportbeveiligingsmodus; ondersteunt `disabled`, `allow` en `require`; de laatste twee vereisen dat zowel `tls_cert` als `tls_key` worden geconfigureerd.
- `pg`, `mariadb`, `oracle`, `valkey`: afzonderlijke configuratiesecties per engine; `enabled` regelt de luisterschakelaar en `plain_listen` configureert het adres voor onversleuteld luisteren.
- `valkey.inline_value_max_byte`: bovengrens voor het inline opslaan van waarden; daarboven wordt overgeschakeld naar het chunkpad.
- `tikv.pd_endpoint_li`: een door komma's gescheiden lijst met PD-nodeadressen.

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
