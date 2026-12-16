# AnyDB

AnyDB is een gedistribueerde, multi-protocol database volledig geschreven in Rust. Gebouwd op de [TiKV](https://github.com/tikv/tikv) key-value store en lock-free per-kernel scheduling, levert het momenteel PostgreSQL (PG) en Valkey (Redis) als hoofdlijn, terwijl de gedeelde org-, catalogus-, transactie-, index- en garbage-collection-basis continu wordt versterkt. MariaDB (MySQL) en Oracle (IvorySQL) behouden hun implementaties en tests, maar zijn standaard uitgeschakeld en verplaatst naar de roadmap.

Het consolideert meerdere protocolen op een enkele gedistribueerde opslag-, multi-tenancy- en metingsbasis, waardoor het handhaven van aparte clusters voor verschillende engines niet langer nodig is. Het ondersteunt daarnaast soepele horizontale schaling tot op de schaal van tientallen miljoenen en kan miljoenen inactieve verbindingen hosten.

Naast het draaien als standalone primaire database, kan AnyDB direct worden gekoppeld als replica van een bestaande PostgreSQL (PG) of Valkey (Redis) primaire database voor offsite back-up, offloading van alleen-lezen analytics en incrementele migratie. Dezelfde mogelijkheden voor MariaDB en Oracle staan nog op de roadmap.

## Protocolondersteuning

PostgreSQL en Valkey zijn standaard ingeschakeld op de server en kunnen selectief worden ingekort met behulp van Cargo feature flags. MariaDB en Oracle maken geen deel uit van de standaard feature set en vereisen een expliciete opt-in. Elk protocol luistert op een aparte poort en isoleert zijn eigen Keyspace met behulp van een configureerbare prefix, zodat een enkele TiKV-cluster meerdere AnyDB-instanties kan hosten zonder onderling conflict.

| Protocol | Standaard poort | Feature flag | Standaard status | Compatibiliteits- en replicatiebereik |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Ingeschakeld | PostgreSQL 19 protocol en bidirectionele logische replicatie via `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Ingeschakeld | Valkey 9.2 protocol (RESP2 standaard, met RESP3-upgrade via `HELLO 3`), Lua 5.1/Function (RESP2 standaard, met RESP3 ingeschakeld via `setresp(3)`), en `PSYNC2`/AOF-replicatie |
| MariaDB(MySQL) | `3306` | `mariadb` | Uitgeschakeld, roadmap | MariaDB 11.8 protocol en bidirectionele Binlog-replicatie |
| Oracle(IvorySQL) | `1521` | `oracle` | Uitgeschakeld, roadmap | Semantiek gebaseerd op [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS protocol en logische change streams |

End-to-end regressietests die de kernwerkstroom-compatibiliteit met open-source toepassingen en administratietools dekken, zijn beschikbaar in [compat](https://atomgit.com/anydb/compat).

## Replicas en offsite back-up

Door de native replicatiestroom van elk protocol te verwerken, kan AnyDB gegevens synchroniseren als replica zonder de bestaande primaire databases of applicatiecode te wijzigen:

- Offsite rampenherstelback-up: abonneer op wijzigingen vanuit een upstream primair over datacenters en bewaar deze centraal in dezelfde TiKV-cluster.
- Read-only en rapportage-offloading: verwerk read-only zakelijke queries, statistische exporten en back-up-opvragingen om de belasting van de bronprimair te verminderen.
- Bidirectionale lusvoorkoming en gefaseerde cutover: gebruik transactieherkomstidentificatoren om replicatielussen te voorkomen, met ondersteuning voor dual-write-vergelijkingen en cutover-oefeningen tijdens migratie.

## Multi-tenancy en governance

- Organisatie- en database-isolatie: ondersteunt `u64`-organisatieidentificatoren en `u64`-databaseidentificatoren. Een inactieve organisatie verbruikt slechts ongeveer 1 KB metadata en heeft geen toegewezen threads of lege Regions.
- Verbindingsschedulering en dehydratatie: implementeert per-core pinning en lock-free netwerk-eventloops met behulp van [hio](https://crates.io/crates/hio). De staat van inactieve verbindingen kan worden gedehydrateerd en geparkeerd om de ondergrens van het geheugengebruik onder controle te houden.
- Viertraps timeout-governance: de kleinste niet-nul waarde over de niveaus organisatie, database, gebruiker en sessie wordt gebruikt als timeoutlimiet, waardoor uniforme beperkingen worden gesteld aan langzame queries en langlopende transacties.
- Verbruiksmeting en kostentoewijzing: biedt real-time statistieken over leest- en schrijfoperaties, compute- en opslagverbruik per organisatie, database en gebruiker, waardoor het eenvoudig is om een multi-organisatie factureringssysteem te bouwen.

## Containers op enorme schaal en Chinese woordsplitsing

- Opslag voor honderden miljoenen containers: Hash-, Set-, ZSet-, List-, Stream- en Bitmap-containers in Valkey (Redis) worden opgesplitst in versiebeheerde subkeys en opgeslagen in TiKV. Grote containers worden verwijderd door versieschakeling gecombineerd met asynchrone achtergrondopruiming, terwijl wake-ups voor blokkerende wachtrijen worden aangedreven door wijzigingsstromen en intercore-meldingen.
- Chinese woordsplitsing en full-text search: zowel SQL full-text search als Valkey Search maken gebruik van [mcut](https://crates.io/crates/mcut) voor Chinese woordsplitsing en [lexf](https://crates.io/crates/lexf) voor normalisatie van woordvormen om geinverteerde indexen op te bouwen.

## Roadmap: MariaDB en Oracle

De voor gebruikers zichtbare leveringsomvang voor deze fase omvat PostgreSQL, Valkey en de gedeelde basis. De MariaDB- en Oracle-protocollen, dialecten, systeemweergaven, replicatie- en compatibiliteitssuites blijven in de repository en de regressiepoort, maar maken geen deel uit van de standaarddistributie:

- De standaard-Cargo-features van `app/srv` en `app/embed` bevatten alleen `pg`, `valkey`, `builtin_all` en `pg_abi`; voor het bouwen van MariaDB of Oracle is een expliciet `mariadb`- of `oracle`-feature vereist.
- Container- en lokale ontwikkelingsconfiguraties stellen `mariadb.enabled` en `oracle.enabled` standaard in op `false`; specifieke integratieconfiguraties kunnen ze weer inschakelen.
- De taakkaarten hiervoor staan onder `issue/next/`, gegroepeerd per compatibiliteitssuite, beheer, replicatie, ecosysteemtoepassingen en prestaties. De huidige hoofdlijn plant geen gelijktijdige werkstromen hiervoor in.
- `./test.sh` en `./sh/clippy.sh` blijven `--all-features` gebruiken, waardoor bestaande tests voor beide engines een regressiepoort blijven in plaats van een huidig acceptatiedoel.

Om ze opnieuw in te schakelen, moet eerst de P0/P1-achterstallige taken van PostgreSQL, Valkey en de gedeelde basis zijn afgehandeld, moet er ten minste één reproduceerbaar acceptatiepad voor een echte applicatie worden geleverd, en moet worden bevestigd dat ze de gedeelde executor- of protocolpaden niet opnieuw overnemen.

## Modulestructuur

| Directory | Verantwoordelijkheden |
| --- | --- |
| `core/` | Protocol-agnostieke types, rekenkundige codering, tupelserialisatie en gevektoreerde expressie-evaluatie |
| `codec/` | Binaire codering en codegeneratietools |
| `kv/` | TiKV gRPC-transportlaag, flow control, Keyspace-handling en transactiecoördinatie |
| `engine/` | Catalogusmetadata, AutoID, indexen, transactionele opslag, online DDL, partitieverdeling en full-text search |
| `pg/` | PostgreSQL-wireprotocol, netwerk-ingress, SPI, logische replicatie en server |
| `sql/` | SQL-parsing, optimizer, generatie van uitvoeringsplannen, systeemweergaven, procedurele talen en triggers |
| `plugin/` | Ingebouwde extensieplugins en compatibiliteitsadapters voor de PG C ABI |
| `app/` | Ingebouwde runtime, servicedaemon en opdrachtregeltools |
| `tests/` | Kerncompatibiliteitsevaluaties en end-to-end-validatietestgevallen |

## Snel aan de slag met containers

Kloon het zelfstandige [AnyDB-containerimplementatie repository](https://github.com/anydb-run/docker) om met één klik een demonstratiecluster of een lokale ontwikkelomgeving met een ingebouwde console op te zetten:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimaal kerncluster (gegevenspersistentie gemount op ./data/pd en ./data/tikv)
./up.js

# Of start de lokale ontwikkelomgeving met één klik, inclusief pgAdmin 4 zonder wachtwoord en de phpMyAdmin-console
./dev.js
```

Voor netwerken op het vasteland van China kunt u in plaats daarvan de AtomGit-URL `https://atomgit.com/anydb/docker.git` gebruiken; zie [docker](https://atomgit.com/anydb/docker) voor meer informatie over configuratieopties en parameters.

## Bouwen en uitvoeren

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Configuratiebestanden gebruiken het [NestedText](https://nestedtext.org/)-formaat en worden geparseerd door [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Naam van de Keyspace voor API v2.
- `auto_create_keyspace`: Geeft aan of de Keyspace automatisch via PD wordt aangemaakt als deze ontbreekt.
- `worker_core_cnt`: Aantal worker-cores. Er wordt automatisch één extra infrastructuur-core toegewezen voor CDC en GC.
- `plain_listen`: Luisteradres voor diensten zonder versleuteling.
- `admin_listen`: Luisteradres voor de beheerinterface en monitoringmetrieken.
- `default_org_timeout`: Standaard-timeoutsjabloon voor nieuw aangemaakte organisaties, in milliseconden (`0` betekent geen limiet).
- `tls_mode`: Modus voor transportbeveiliging; ondersteunt `disabled`, `allow` en `require`.
- `tikv.pd_endpoint_li`: Door komma's gescheiden lijst met adressen van PD-nodes.

Zie [bench](https://atomgit.com/anydb/bench) voor prestatie-stresstests en vergelijkende resultaten.
