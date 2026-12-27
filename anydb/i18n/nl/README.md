<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klik om de AnyDB multi-protocol gedistribueerde database te proberen" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB is een multi-protocol database die volledig in Rust is geschreven, gebaseerd op een uniforme sleutel-waarde-opslaginterface, een enkele-core gedeelde lock-free runtime en een lokale opslagmotor met hoge dichtheid.

Het integreert meerdere protocollen op een uniforme opslagmotor, multi-tenancy en een gebruiksmeteringsbasis, waardoor het niet nodig is om afzonderlijke instanties voor verschillende motoren te onderhouden. Het ondersteunt soepele schaling en de suspensie van miljoenen inactieve verbindingen.

Naast het draaien als een zelfstandige primaire database kan AnyDB ook direct als replica van een bestaande PostgreSQL (PG) of Valkey (Redis) primaire database worden gemonteerd voor off-site back-up, lees-only analyse-ontlasting en incrementele migratie. Gelijkwaardige mogelijkheden voor MariaDB en Oracle staan nog op de roadmap.

## Protocolondersteuning

PostgreSQL en Valkey zijn standaard ingeschakeld op de server en kunnen op aanvraag worden uitgeschakeld via Cargo-featurevlaggen. MariaDB en Oracle maken geen deel uit van de standaardfeatureset en moeten expliciet worden ingeschakeld. Elk protocol luistert op zijn eigen poort en isoleert zijn eigen databereik via keyspace-voorvoegsels, waardoor een enkele instantie meerdere werkruimtes kan hosten zonder interferentie.

- PostgreSQL (`pg`, standaard ingeschakeld, standaardpoort `5432`): PostgreSQL 19-protocol en tweerichtingslogische replicatie gebaseerd op `pgoutput`.
- Valkey (`valkey`, standaard ingeschakeld, standaardpoort `6379`): Valkey 9.2-protocol (standaard RESP2, geüpgraded naar RESP3 via `HELLO 3`), Lua 5.1/functies (standaard RESP2, RESP3 ingeschakeld via `setresp(3)`), en `PSYNC2`/AOF-replicatie.
- MariaDB (`mariadb`, standaard uitgeschakeld, roadmap, standaardpoort `3306`): MariaDB 13.2-protocol en tweerichtings-Binlog-replicatie.
- Oracle (`oracle`, standaard uitgeschakeld, roadmap, standaardpoort `1521`): [IvorySQL](https://github.com/IvorySQL/IvorySQL)-gebaseerde semantiek, TNS-protocol en logische veranderingstromen.

End-to-end regressietests die de compatibiliteit met kernworkflows van open-sourceapplicaties en beheertools dekken; zie [compat](https://atomgit.com/anydb/compat) voor details.

## Replicatie & offsite back-up

Door de native replicatiestromen van elk protocol in te lezen, kan AnyDB gegevens synchroniseren als replica zonder bestaande primaire databases of applicatiecode aan te passen:

- Disaster recovery-back-up over datacenters heen: Abonneer u op wijzigingen in upstream primaire databases in andere datacenters en sla deze op in de uniforme key-value store.
- Offload voor read-only- en rapportageverkeer: Verwerk read-only zakelijke queries, statistikexports en back-uppulls om de belasting van de bronprimair te verminderen.
- Voorkomen van bidirectionele lussen en gefaseerde overgang: Gebruik herkomstidentificatoren van transacties om replicatielussen te voorkomen, met ondersteuning voor dual-write-vergelijking en overgangsoefeningen tijdens migratie.

## Multi-tenancy en governance

- Isolatie van organisaties en databases: Ondersteunt `u64`-organisatie-identificatoren en `u64`-database-identificatoren. Een inactieve organisatie verbruikt ongeveer 1 KB aan metadata en reserveert geen aparte threads of arena's.
- Verbindingsscheduling en statusdehydratie: Per-core-binding en lock-free netwerkeventloops zijn geïmplementeerd via [hio](https://crates.io/crates/hio). De status van inactieve verbindingen kan worden gedehydrateerd en opgeschort om de geheugenbasis binnen redelijke grenzen te houden.
- Timeoutbeheer op vier niveaus: De kleinste niet-nulwaarde op het niveau van organisatie, database, gebruiker en sessie fungeert als timeoutplafond, waardoor een uniforme beperking wordt opgelegd aan trage queries en langlopende transacties.
- Gebruiksmeting en kostenallocatie: Gebruik voor lezen/schrijven, rekenkracht en opslag wordt in realtime bijgehouden per organisatie, database en gebruiker, wat facturatiesystemen voor meerdere organisaties vergemakkelijkt.

## Ultra-grote containers & Chinese woordsegmentatie

- Containeropslag op de schaal van honderden miljoenen: Hash-, Set-, ZSet-, List-, Stream- en Bitmap-containers in Valkey (Redis) worden opgesplitst in sub-sleutels met versienummer en opgeslagen in de key-value store. Grote containers worden verwijderd via versiewisseling in combinatie met asynchrone achtergrondopruiming, terwijl het ontwaken van blokkerende wachtrijen wordt aangestuurd door changestreams en meldingen tussen cores.
- Chinese woordsegmentatie en full-text search: Zowel SQL full-text search als Valkey Search gebruiken [mcut](https://crates.io/crates/mcut) voor Chinese woordsegmentatie en [lexf](https://crates.io/crates/lexf) voor lemmatisering om geïnverteerde indexen op te bouwen.

## Roadmap: MariaDB & Oracle

De voor gebruikers zichtbare leveringsomvang voor deze fase omvat PostgreSQL, Valkey en gedeelde infrastructuur. De protocollen, dialecten, systeemweergaven, replicatie en compatibiliteitssuites voor MariaDB en Oracle blijven in de codebase en regressietestpoorten aanwezig, maar zijn niet opgenomen in de standaarddistributie:

- De standaard Cargo-features voor `app/srv` en `app/embed` omvatten alleen `pg`, `valkey`, `builtin_all` en `pg_abi`; voor het bouwen van MariaDB of Oracle moet de feature `mariadb` of `oracle` expliciet worden ingeschakeld.
- Container- en lokale ontwikkelingsconfiguraties stellen `mariadb.enabled` en `oracle.enabled` standaard in op `false`; speciale integratieprofielen kunnen deze weer inschakelen.
- Gerelateerde taakkaarten bevinden zich onder `issue/next/`, gegroepeerd per categorie zoals compatibiliteitssuites, beheer, replicatie, ecosysteemtoepassingen en prestaties. Er zijn geen parallelle ontwikkelingssporen aan toegewezen in de huidige hoofdlijn.
- `./test.sh` en `./sh/clippy.sh` gebruiken nog steeds `--all-features`, dus bestaande tests voor beide engines blijven fungeren als regressietestpoorten in plaats van als huidige acceptatiecriteria.

Om ze weer in te schakelen, moeten eerst de P0/P1-backlogitems voor PostgreSQL, Valkey en gedeelde infrastructuur worden voltooid, moet er ten minste één reproduceerbaar acceptatiepad voor een echte toepassing worden geleverd, en moet worden bevestigd dat ze niet opnieuw zullen concurreren om gedeelde executors of protocolpaden.

## Modulestructuur

- `core/`: Protocol-agnostieke primitieve typen, rekenkundige codering, tuple-serialisatie, full-text-infrastructuur en gevectoriseerde evaluatie van expressies.
- `net/`: Gedeelde netwerkprimitieven en het samenstellen van listeners over protocollen heen.
- `kv/`: Uniforme opslaginterface (`spi`), compacte formaten, lokale LSM-engine, MVCC-transacties, shard-routing, RPC en asynchrone compressie.
- `engine/`: Catalogusmetadata, AutoID, indexen, transactionele opslag, online DDL, partitieverdeling, full-text search, organisatie-directory, verbruiksmeting en change data capture.
- `sql/`: SQL-dialecten, intermediaire representatie, planoptimalisatie, executor, virtuele machine en triggers.
- `db/pg/`: PostgreSQL-protocol, parsing, binding, netwerktoegang, engine, systeemweergaven en logische replicatie.
- `db/valkey/`: Valkey-protocol, opslag, server, replicatie, wachtrijen, Lua, JSON en search.
- `db/mariadb/`, `db/oracle/`: MariaDB- en Oracle-protocollen en -implementaties op de roadmap.
- `plugin/`: Ingebouwde extensieplugins en PG C ABI-compatibele adapters.
- `app/`: Ingebedde runtime, servicedaemons, beheerinterfaces en opdrachtregeltools.
- `dev/`: Teststubs en ontwikkelingshulpruntimes.
- `tests/`: Testgevallen voor kerncompatibiliteitsevaluatie en end-to-end-verificatie.

## Snel aan de slag met containers

Kloon de zelfstandige [AnyDB container-implementatierepository](https://github.com/anydb-run/docker) om met één commando een lokale single-node- of ingebouwde console-ontwikkelomgeving op te zetten:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimale single-node-service (gegevens worden opgeslagen in ./data/anydb)
./up.js

# Of start een lokale ontwikkelomgeving met één klik, inclusief de wachtwoordvrije consoles pgAdmin 4, phpMyAdmin en DbGate
./dev.js
```

Voor netwerken op het vasteland van China kunt u in plaats daarvan het AtomGit-adres `https://atomgit.com/anydb/docker.git` gebruiken; voor meer informatie over configuratieopties en parameters, zie [docker](https://atomgit.com/anydb/docker).

## Bouwen en uitvoeren

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Tests uitvoeren

Voer `./test.sh` uit in de root van de repository om alle functies in te schakelen, reguliere tests uit te voeren en mislukkingen samen te vatten. Gebruik tijdens ontwikkeling `-p` om pakketten te selecteren en `--test` om testgroepen te selecteren, zodat er geen ongerelateerde tests worden gecompileerd. U kunt aan het einde een fragment van een testgevalnaam toevoegen.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

De testgevallen van Valkey voor permissies, commando's, netwerk, pipeline en opslag bevinden zich respectievelijk in `access`, `command`, `network`, `pipeline` en `storage`. Plaats nieuwe testgevallen in de bijbehorende map en registreer de module in `main.rs`. Tests die een onafhankelijke globale allocator vereisen, moeten afzonderlijk worden gecompileerd.

De beheerinterface heeft een eigen werkruimte; voer `./app/admin/test.sh` uit om lokale permissies en lees-/schrijfgebruik te verifiëren. Door `--all` toe te voegen, worden ook daadwerkelijke databasecreatie, computegroepen en meetworkflows geverifieerd, maar u moet eerst `anydbd` bouwen.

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

- `keyspace_prefix`: Keyspace-voorvoegsel dat door alle engines wordt gedeeld.
- `node_id`: Uniek globaal node-identificatienummer.
- `auto_create_keyspace`: Geeft aan of de keyspace automatisch wordt aangemaakt wanneer deze niet bestaat.
- `worker_core_cnt`: Het aantal worker-cores. Het systeem reserveert automatisch een extra infrastructuur-core voor CDC en GC.
- `admin_listen`: Het luisteradres voor de beheerinterface en monitoringmetrieken.
- `default_org_timeout`: De standaardtime-outsjabloon voor nieuw aangemaakte organisaties, in milliseconden (`0` betekent onbeperkt).
- `tls_mode`: De transportbeveiligingsmodus; ondersteunt `disabled`, `allow` en `require`, waarbij de laatste twee vereisen dat zowel `tls_cert` als `tls_key` zijn geconfigureerd.
- Onafhankelijke configuratiegedeelten voor elke engine; `enabled` bepaalt of de listener is ingeschakeld, en `plain_listen` configureert het adres voor onversleuteld luisteren.
- `valkey.inline_value_max_byte`: De maximale grootte voor het inline opnemen van waarden; waarden die deze limiet overschrijden, worden naar het chunked-pad verplaatst.

## Vooraf gecompileerde releases en cross-platform builds

Wanneer een `pg-v*`-tag wordt gepusht, bouwt de workflow gelijktijdig releasepakketten voor zes targets op Linux, macOS en Windows (MSVC) in een Linux-container (`anydb.pg-<os>-<arch>.tar.zst` en `SHA256SUMS.txt`) en publiceert deze op GitHub Releases.

Lokale dry-run build, verificatie en een-klik-releaseproces:

```bash
# Cross-compile en verifieer alle targets lokaal met Docker (gebruikt standaard de ci/env/local.env-mirrorbron)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Bekijk of voer een een-klik-release uit (werk VERSION bij, commit, tag en push naar GitHub via SSH)
./dist.js --dry-run
./dist.js
```

Voor gelaagde omgevingsvariabelen (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), geplande image-updates en documentatie van de workflowscripts, zie [Cross-Platform Release and Continuous Integration](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Voor resultaten van prestatie-stresstests en vergelijkingen, zie [bench](https://atomgit.com/anydb/bench).
