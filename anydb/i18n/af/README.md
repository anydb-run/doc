# AnyDB

AnyDB is ’n gedistribueerde multi-protokol-database wat volledig in Rust geskryf is, gebou op [TiKV](https://github.com/tikv/tikv)-sleutelwaardeberging en kern-gebaseerde, slotvrye skedulering, en is inheems versoenbaar met vier protokolle: PostgreSQL (PG), MariaDB (MySQL), Oracle (IvorySQL) en Valkey (Redis).

Dit konvergeer verskeie protokolle onder dieselfde gedistribueerde berging-, multi-tenant- en metingsinfrastruktuur, sodat klusters nie afsonderlik vir verskillende enjins onderhou hoef te word nie; dit ondersteun ook gladde horisontale skaalvergroting tot tien miljoen eenhede en die hantering van ’n miljoen ledige verbindings.

Benewens bedryf as ’n onafhanklike primêre databasis kan AnyDB ook direk as ’n sekundêre knoop aan bestaande PostgreSQL (PG), MariaDB (MySQL), Oracle- of Valkey (Redis)-primêre databasisse gekoppel word vir afstandseëling, slegslees-analise-afleiding en geleidelike migrasie.

## Protokolondersteuning

Die bediener skakel al die protokolle verstek in, maar hulle kan volgens behoeftes met Cargo-funksie-aanskakelaars aangepas word; elke protokol luister op ’n afsonderlike poort en isoleer sy eie Keyspace volgens ’n konfigureerbare voorvoegsel, dus kan ’n enkele TiKV-kluster verskeie mekaar nie afleidende AnyDB-voorbeelde huisves nie.

| Protokol | Verstekpoort | Funksie-aanskakelaar | Versoenbaarheids- en replikasiereikwydte |
| --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | PostgreSQL 19-protokol en tweerigting-logiese replikasie met `pgoutput` |
| MariaDB (MySQL) | `3306` | `mariadb` | MariaDB 11.8-protokol en tweerigting-replikasie met Binlog |
| Oracle (IvorySQL) | `1521` | `oracle` | Semantiek volgens [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-protokol en logiese veranderingsstrome |
| Valkey (Redis) | `6379` | `valkey` | Valkey 9.2-protokol (verstek RESP2, met ondersteuning vir `HELLO 3`-opgradering na RESP3), Lua 5.1/Function (verstek RESP2, met ondersteuning vir `setresp(3)` om RESP3 in te skakel) en `PSYNC2`/AOF-replikasie |

End-to-end-terugtoetse vir hoofstroomversoenbaarheid, oopbrontoepassings en bestuurstoele is in [compat](https://atomgit.com/anydb/compat) gehuisves.

## Sekundêre knope en afstandseëling

Deur ingeboude replikasiestrome van elke protokol te benut, kan AnyDB data as ’n sekundêre knoop sinchroniseer sonder om die bestaande sakeprimêre databasis of toepassingskode te verander:

- Afstandseëling vir rampherstel: Inteken op veranderings van die stroomopprimêre databasis oor verskeie datacenters heen en stoor dit sentraal in dieselfde TiKV-kluster.
- Slegslees- en verslagafleiding: Hanseer sake se slegsleesvrae, statistiese uitvoere en seëlingversoeke om die las op die bronprimêre databasis te verlig.
- Tweerigting-slusvermyding en grys-skakeling: Gebruik transaksiebronidentifiseerders om terugslitreplikasie te voorkom en ondersteun dubbele skryfverglaging en skakelingsoefeninge tydens migrasie.

## Multi-tenant en bestuur

- Tenant- en databasis-isonasie: Ondersteun `u64`-vlak-tenantidentifiseerders en `u64`-vlak-databasisidentifiseerders; ledige tenants beslaan slegs ongeveer 1 KB se metadata en kry geen afsonderlike draad of leë Region toegewys nie.
- Verbindingsskedulering en dehidrasie: Implementeer aan elke kern te bind en ’n slotvrye netwerkgebeurtenislus met behulp van [hio](https://crates.io/crates/hio); ledige verbindings kan dehidreer en in standby geplaas word om die geheuevloer te beheer.
- Viervlak-oortydbeheer: Neem die kleinste nie-nulwaarde op tenant-, databasis-, gebruiker- en sessievlak as die oortydlimiet om stadige vrae en lang transaksies eenvormig te beperk.
- Gebruikstoerekening: Monitor lees-, skryf-, berekenings- en bergingsgebruik werkstyd per tenant, databasis en gebruiker om die oprigting van ’n multi-tenant-faktureringstelsel te vergemaklik.

## Skaalbare houers en Chinese woordeontleding

- Berging van honderd miljoen houers: Hash-, Set-, ZSet-, List-, Stream- en Bitmap-houers onder Valkey (Redis) word volgens weergawes in subsleutels verdeel en in TiKV geberg; die verwydering van groot houers word deur weergawe-omskakeling en agtergrondasginkronisering afgehandel, terwyl blokkeringsrye met veranderingsstrome en kennisgewings tussen kernes ontwaak word.
- Chinese woordeontleding en volledigetekssoektogte: SQL-volledtekssoektogte en Valkey-soektogte gebruik albei [mcut](https://crates.io/crates/mcut) vir Chinese woordeontleding en [lexf](https://crates.io/crates/lexf) vir woordvormnormalisering om omgekeerde indekse te bou.

## Modulêre struktuur

| Gids | Verantwoordelikheid |
| --- | --- |
| `core/` | Protokolonafhanklike tipes, rekenkundige kodering, tuple-serialisering en gevektoreerde uitdrukkingsevaluering |
| `codec/` | Binêre kodering en kodegenereringstoele |
| `kv/` | TiKV gRPC-oordraglaag, stroombeheer, Keyspace-handvatsels en transaksiekoördinering |
| `engine/` | Gidsmetadata, AutoID, indekse, transaksieberging, aanlyn DDL, partisionering en volledigetekssoektogte |
| `pg/` | PostgreSQL-lynprotokol, netwerkaangrenser, SPI, logiese replikasie en bediener |
| `sql/` | SQL-ontleding, optimeerder, uitvoeringsplanopwekking, stelselbesigte, prosedurele tale en snellers |
| `plugin/` | Ingeboude uitbreidingskoppelstukke en PG C ABI-versoenbaarheidsaanpassing |
| `app/` | Ingebedde tydraamwerk, diensdemon en opdragreëltone |
| `tests/` | Kernversoenbaarheidstoetse en end-to-end-verifikasiegevalle |

## Vinnige start van die houer

Kloon die onafhanklike [AnyDB-houerverspreidingshulpbron](https://github.com/anydb-run/docker) om met een klik 'n demonstrasiekluster of 'n plaaslike ontwikkelingsomgewing met 'n ingeboude beheerpaneel te ervaar:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimum demonstrasiekluster (data word persistent aangekoppel aan ./data/pd en ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Of begin 'n plaaslike eenklik-ontwikkelingsomgewing met 'n pgAdmin-beheerpaneel sonder wagwoord
cd dev && ./up.js
```

Vir binnelandse netwerke kan die AtomGit-adres `https://atomgit.com/anydb/docker.git` gebruik word; sien [docker](https://atomgit.com/anydb/docker) vir meer konfigurasie- en parameterverduidelikings.

## Bou en uitvoering

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Die konfigurasielêers gebruik die [NestedText](https://nestedtext.org/)-formaat (ontleed deur [serde_nt](https://crates.io/crates/serde_nt)):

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

- `keyspace`: Die API v2 Keyspace-naam.
- `auto_create_keyspace`: Beslis of ’n Keyspace outomaties deur PD geskep moet word wanneer dit ontbreek.
- `worker_core_cnt`: Die aantal werkkernes; nog 1 infrastruktuurkan word outomaties toegewys vir CDC en GC.
- `plain_listen`: Die adres waarop die onversifelde diens luister.
- `admin_listen`: Die adres waarop die bestuurskoppelvlak en moniteringsmetriek luister.
- `default_tenant_timeout`: Die verstekoortydtempleet vir nuutgeskepte tenants (millisekondes; `0` beteken geen beperking nie).
- `tls_mode`: Die oordragveiligheidsmodus; ondersteun `disabled`, `allow` en `require`.
- `tikv.pd_endpoint_li`: ’n Deur komma’s geskeide lys van PD-knoopadresse.

Resultate van prestasiebelastingtoetse en vergelykings is beskikbaar in [bench](https://atomgit.com/anydb/bench).
