# AnyDB

AnyDB is een volledig in Rust geschreven gedistribueerd multiprotocol-database, gebouwd op de [TiKV](https://github.com/tikv/tikv) sleutel-waardeopslag en per-core vergrendelvrije scheduling, met native compatibiliteit voor de vier protocollen PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) en Valkey(Redis).

Het convergeert meerdere protocollen op één gedistribueerd opslag-, multitenant- en meteringsplatform, zodat er geen afzonderlijke clusters hoeven te worden onderhouden voor verschillende engines; tevens ondersteunt het soepel horizontaal schalen op een schaal van minder dan tien miljoen en het hosten van een miljoenschaal aan idle verbindingen.

Naast het onafhankelijk als hoofd-database draaien, kan AnyDB ook direct worden aangesloten als replica van bestaande PostgreSQL(PG), MariaDB(MySQL), Oracle of Valkey(Redis) hoofd-databases, voor off-site back-up, read-only analyse-afleiding en geleidelijke migratie.

## Protocolondersteuning

De server schakelt standaard alle protocollen in, die via Cargo feature switches naar wens kunnen worden afgezet; elk protocol luistert op een eigen poort en isoleert zijn eigen Keyspace via een configureerbare voorvoegsel, waardoor één TiKV-cluster meerdere niet-interfererende AnyDB-stanten kan hosten.

| Protocol | Standaardpoort | Feature switch | Compatibiliteit en reproductiebereik |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 protocol met `pgoutput` bidirectionale logische reproductie |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 protocol met Binlog bidirectionale reproductie |
| Oracle(IvorySQL) | `1521` | `oracle` | Referentie aan [IvorySQL](https://github.com/IvorySQL/IvorySQL) semantiek, TNS protocol en logische wijzigingsstroom |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 protocol (standaard RESP2, ondersteunt `HELLO 3` voor upgrade naar RESP3), Lua 5.1/Function (standaard RESP2, ondersteunt `setresp(3)` om RESP3 in te schakelen) en `PSYNC2`/AOF-reproductie |

Einde-voor-einde regressietests voor hoofdvloei-compatibiliteit, open source applicaties en beheertools bevinden zich in [compat](https://atomgit.com/anydb/compat).

## Replica's en off-site back-up

Via de native reproductiestromen van de diverse protocollen kan AnyDB data synchroniseren als replica zonder de bestaande bedrijfs-hoofd-database of applicatiecode te wijzigen:

- Off-site rampenherstel: abonneer op wijzigingen van de upstream hoofd-database in een ander datacenter en persisteer centraal naar dezelfde TiKV-cluster.
- Read-only en rapportafleiding: behandelt read-only bedrijfsquery's, statistiekinduiker en back-up ophalen, en verlicht de belasting van de bron-hoofd-database.
- Bidirectionale lusvoorkoming en geleidelijke overgang: voorkomt reproductielopen via transactie-bron-identificatie; ondersteunt gedubbelde schrijver-vergelijking en overgangsdrillingen tijdens migratie.

## Multitenancy en governance

- Tenant- en database-isolatie: ondersteunt `u64`-niveaus tenanten- en `u64`-niveaus database-identificatoren; idle tenanten verbruiken slechts ~1 KB metadata, zonder aparte threads of lege Regions.
- Verbindingsplanning en dehydratie: per-core binding en vergrendelvrije netwerk-eventloops gebaseerd op [hio](https://crates.io/crates/hio); de staat van idle verbindingen kan gedehydrateerd en geparkeerd worden om de geheugenvloer onder controle te houden.
- Vierlaagse timeout-governance: per tenant, database, gebruiker en sessie wordt de kleinste niet-nulwaarde als timeoutbeperking aangehouden, die langzame query's en lange transacties uniform begrenst.
- Gebruikstoezegging: real-time statistieken van lezing, schrijving, berekening en opslag per tenant, per database en per gebruiker, die het opbouwen van een multitenant-verrekeningsstelsel vergemakkelijkt.

## Massale containers en Chinees woordsegmentatie

- Containeropslag op honderdmiljoenen-schaal: Hash, Set, ZSet, List, Stream en Bitmap in Valkey(Redis) worden opgesplitst per versie-subkeys en in TiKV opgeslagen; het verwijderen van grote containers wordt via versieschakeling in combinatie met achtergrond-async opruiming voltooid; blokkerende wachtrijen worden aangezet via wijzigingsstromen en inter-core meldingen.
- Chinees woordsegmentatie en full-text search: SQL full-text search en Valkey search delen [mcut](https://crates.io/crates/mcut) voor Chinees woordsegmentatie en [lexf](https://crates.io/crates/lexf) voor woordvormnormalisatie om omgekeerde indexen te bouwen.

## Modulestructuur

| Map | Verantwoordelijkheid |
| --- | --- |
| `core/` | Protocol-onafhankelijke types, arithmetische codering, tuple-serialisatie en vectorisatie expressie-evaluatie |
| `codec/` | Binaire codering en codegeneratietools |
| `kv/` | TiKV gRPC transportlaag, stroombeheersing, Keyspace-handelen en transactie-coördinatie |
| `engine/` | Map-metadata, AutoID, indexen, transactieopslag, online DDL, partities en full-text search |
| `pg/` | PostgreSQL wire protocol, netwerktoegang, SPI, logische reproductie en server |
| `sql/` | SQL parsing, optimalisatie, uitvoeringsplanaanmaak, systeemweergaven, procedurele taal en triggers |
| `plugin/` | Ingebouwde extensieplugins en PG C ABI-compatibele adapter |
| `app/` | Ingebouwde runtime, service daemon en commandoregeltools |
| `tests/` | Kerncompatibiliteitstevenementen en einde-voor-einde validatiegevalen |

## Snelle containerstart

Kloon de aparte [AnyDB container-deployrepositorie](https://github.com/anydb-run/docker) om met één klik een demo-cluster of een lokale ontwikkelomgeving met ingebouwde console te proberen:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimaal demo-cluster (gegevens persistent gemount in ./data/pd en ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Of start de lokale one-click ontwikkelomgeving met een pgAdmin-console zonder wachtwoord
cd dev && ./up.js
```

Voor netwerken in China kun je in plaats daarvan het AtomGit-adres `https://atomgit.com/anydb/docker.git` gebruiken; voor meer configuratie- en parameterinformatie zie [docker](https://atomgit.com/anydb/docker).

## Compileren en uitvoeren

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Het configuratiestandje gebruikt het [NestedText](https://nestedtext.org/) formaat (geparst door [serde_nt](https://crates.io/crates/serde_nt)):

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

- `keyspace`: naam van de API v2 Keyspace.
- `auto_create_keyspace`: of de Keyspace automatisch via PD wordt aangemaakt wanneer deze ontbreekt.
- `worker_core_cnt`: aantal werkkernen; er wordt automatisch 1 infrastructuurkern toegekend voor CDC en GC.
- `plain_listen`: luisteradres voor de onversleutelde service.
- `admin_listen`: luisteradres voor beheer- en monitoringindicatoren.
- `default_tenant_timeout`: standaard timeoutsjabloon voor nieuwe tenanten (milliseconden, `0` betekent geen beperking).
- `tls_mode`: transportsbeveiligingsmodus, ondersteunt `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: komma-gescheiden lijst van PD-knoopadressen.

Prestatiedruktesten en vergelijkingsresultaten staan in [bench](https://atomgit.com/anydb/bench).
