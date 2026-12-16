# AnyDB

AnyDB is 'n verspreide, multi-protokol-databasis wat volledig in Rust geskryf is. Gebou op die [TiKV](https://github.com/tikv/tikv)-sleutel-waarde-bergingsstelsel en sluitvrye kerngebaseerde beplanning, lewer dit tans PostgreSQL (PG) en Valkey (Redis) as die hooflyn, terwyl dit voortdurend die gedeelde organisasie-, katalogus-, transaksie-, indeks- en afvalversamelingstelsel verstewig. MariaDB (MySQL) en Oracle (IvorySQL) behou hul implementerings en toetse, maar is verstek afgeskakel en na die roeteplan verskuif.

Dit konsolideer verskeie protokolle op 'n enkele verspreide bergings-, multi-tenancy- en metingsfundament, wat die behoefte wegneem om afsonderlike klusters vir verskillende enjins te onderhou. Dit ondersteun ook gladde horisontale skaalvergroting tot die tientalle-miljoene-skaal en kan miljoene inaktiewe verbindings huisves.

Benewens die werking as 'n selfstandige primêre databasis, kan AnyDB direk as 'n replika van 'n bestaande PostgreSQL (PG)- of Valkey (Redis)-primêre databasis aangesluit word vir afgeleë rugsteun, slegs-lees analitiese ontlasting en inkrementele migrasie. Dieselfde vermoëns vir MariaDB en Oracle bly op die roeteplan.

## Protokolondersteuning

PostgreSQL en Valkey is verstek op die bediener ingeskakel en kan selektief met Cargo-funksievlags afgeskaal word. MariaDB en Oracle vorm nie deel van die verstekfunksieset nie en vereis 'n uitdruklike opt-in. Elke protokol luister op 'n afsonderlike poort en isoleer sy eie Keyspace met behulp van 'n konfigureerbare voorvoegsel, wat dit moontlik maak vir 'n enkele TiKV-kluster om verskeie AnyDB-instanties sonder inmenging te huisves.

| Protokol | Verstekpoort | Funksievlag | Verstektoestand | Versoenbaarheids- en replikasieomvang |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Ingeskakel | PostgreSQL 19-protokol en tweerigting logiese replikasie via `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Ingeskakel | Valkey 9.2-protokol (RESP2 verstek, met RESP3-opgradering via `HELLO 3`), Lua 5.1/Funksie (RESP2 verstek, met RESP3 ingeskakel via `setresp(3)`), en `PSYNC2`/AOF-replikasie |
| MariaDB(MySQL) | `3306` | `mariadb` | Afgeskakel, roeteplan | MariaDB 11.8-protokol en tweerigting Binlog-replikasie |
| Oracle(IvorySQL) | `1521` | `oracle` | Afgeskakel, roeteplan | Semantiek gebaseer op [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-protokol en logiese veranderingsstrome |

End-to-end-regressietoetse wat kernwerkstroomversoenbaarheid met oopbron-toepassings en administrasietools dek, is beskikbaar in [compat](https://atomgit.com/anydb/compat).

## Replika's en afgeleë rugsteun

Deur die inheemse replikasienstroom van elke protokol te verwerk, kan AnyDB data as 'n replika sinchroniseer sonder om bestaande primêre databasisse of toepassingkode te wysig:

- Afstandse rampherstel-backup: skryf aan veranderinge vanaf 'n stroomop primêre oor dataentrums en bewaar hulle sentraal in dieselfde TiKV-kluster.
- Slegs-leesaanvrae en verslaggewing-offload: hanteer slegs-leesaanvrae, statistiese uitvoere en back-uptrekkings om belasting op die bron-primêre te verminder.
- Bidireksionele lusvoorkoming en gefaseerde oorskakeling: gebruik transaksieherkomsidentifiers om replikasie-lusse te verhoed, met ondersteuning vir dubbel-skrifvergelykings en oorskakeltoetse tydens migrasie.

## Multi-tenant en Bestuur

- Organisasie- en databasisisolering: ondersteun `u64` organisasie-identifiers en `u64` databasis-identifiers. 'n Onaktiewe organisasie gebruik slegs ongeveer 1 KB metadata en word nie toegewyde draade of leë Regions toegewys nie.
- Verbindingskeduleer en dehidrasie: implementeer per-kern vastpining en sonder-slot netwerk-gebeurtenislusse met gebruik van [hio](https://crates.io/crates/hio). Onaktiewe verbindingsstatus kan gedehidreer en geparkeer word om die geheuevloer onder beheer te hou.
- Vier-vlak tydstreksbestuur: die kleinste nie-nul waarde oor die organisasie-, databasis-, gebruiker- en sessievlakke word as die tydstrekgrens gebruik, wat uniforme beperkings op stadige opvrae en langeduurde transaksies verskaf.
- Gebrauksmeting en kostetoewysing: verskaf reëltydstatistieke oor lees- en skryfaksies, berekening en stoorgebruik per organisasie, databasis en gebruiker, wat dit maklik maak om 'n multi-organisasie faktureringstelsel op te bou.

## Massiewe-skaal Houers en Chineese Woordsegmentasie

- Opbewaring van honderde miljoene houers: Hash, Set, ZSet, List, Stream en Bitmap-houers in Valkey (Redis) word opgesplits in versiebeelde subkernels en in TiKV gestoor. Groot houers word verwyder deur versiewisseling gekombineer met asinhron agtergrondskoonmaak, terwyl wekkings vir blokkerende waglynies gedryf word deur veranderingstrome en inter-kernkennisgewings.
- Chineese woordsegmentasie en volle-teksoorde: SQL-volle-teksoorde en Valkey Search gebruik beide [mcut](https://crates.io/crates/mcut) vir Chineese woordsegmentasie en [lexf](https://crates.io/crates/lexf) vir woordvormnormalisasie om omgekeerde inndes te bou.

## Rolpad: MariaDB en Oracle

Die gebruikerssigbare leweringsomvang vir hierdie fase is PostgreSQL, Valkey en die gedeelde grondslag. Die MariaDB- en Oracle-protokol-, dialek-, stelselbeskouing-, replikasie- en versoenbaarheidspakke bly in die argief en die regressiepoort, maar hulle vorm nie deel van die verstekverspreiding nie:

- Die verstek-Cargo-funksies van `app/srv` en `app/embed` bevat slegs `pg`, `valkey`, `builtin_all` en `pg_abi`; om MariaDB of Oracle te bou, is 'n eksplisiete `mariadb`- of `oracle`-funksie nodig.
- Container- en plaaslike ontwikkelingskonfigurasies stel `mariadb.enabled` en `oracle.enabled` verstek op `false`; toegewyde integrasiekonfigurasies kan hulle weer in skakel.
- Hul taakkaarte is onder `issue/next/` geleë, gegroepeer volgens versoenbaarheidspak, administrasie, replikasie, ekosisteemtoepassings en prestasie. Die huidige hooflyn stuur nie gelyktydige spore vir hulle af nie.
- `./test.sh` en `./sh/clippy.sh` gebruik steeds `--all-features`, sodat bestaande toetse vir albei enjins 'n geen-regressiepoort bly eerder as 'n huidige aanvaardingsteiken.

Om hulle weer in te skakel, moet die P0/P1-agterstand van PostgreSQL, Valkey en die gedeelde grondslag afgehandel word, ten minste een reproduceerbare aanvaaringsroete vir 'n werklike toepassing verskaf word, en bevestig word dat hulle nie weer die gedeelde uitvoerder- of protokolroetes oorneem nie.

## Modulêre struktuur

| Gids | Verantwoordelikhede |
| --- | --- |
| `core/` | Protokol-onafhanklike tipes, rekenkundige kodeerding, tuple-serialisering en geventoriseerde uitdrukkingsbeoordeling |
| `codec/` | Binêre kodeer- en kodegenereringstools |
| `kv/` | TiKV gRPC-transportlaag, vloerbeheer, Keyspace-handvatsels en transaksiekoördinasie |
| `engine/` | Katalogusmeta-data, AutoID, indekse, transaksionele berging, aanlyn DDL, partisionering en voltekssoektog |
| `pg/` | PostgreSQL-draadprotokol, netwerktoegang, SPI, logiese replikasie en bediener |
| `sql/` | SQL-ontleding, optimeerder, uitvoeringsplan-generering, stelselbeskouings, prosedurele tale en snellers |
| `plugin/` | Ingeboude uitbreidingsplugins en PG C ABI-versoenlikheidsadapters |
| `app/` | Ingebedde tydraamwerk, diensdemon en opdragreëlinstrumente |
| `tests/` | Kernversoenbaarheidsbeoordelings en eind-tot-eind-velidasteringstoetsgevalle |

## Vinnige begin met containers

Kloon die selfstandige [AnyDB-containerontplooiingsargief](https://github.com/anydb-run/docker) om met een klik 'n demonstrasiekluster of 'n plaaslike ontwikkelingsomgewing met 'n ingeboude konsole op te stel:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimale kernkluster (datavolhouendheid gemonteer by ./data/pd en ./data/tikv)
./up.js

# Of begin die eenklik-ontwikkelingsomgewing plaaslik met wagwoordvrye pgAdmin 4 en phpMyAdmin-konsole
./dev.js
```

Vir netwerke in vastelandse China kan jy die AtomGit-URL `https://atomgit.com/anydb/docker.git` gebruik; sien [docker](https://atomgit.com/anydb/docker) vir meer inligting oor konfigurasie-opsies en parameters.

## Bou en uitvoer

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfigurasiebestande gebruik die [NestedText](https://nestedtext.org/)-formaat en word deur [serde_nt](https://crates.io/crates/serde_nt) ontleed:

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

- `keyspace`: API v2 Keyspace-naam.
- `auto_create_keyspace`: of die Keyspace outomaties deur PD geskep word indien dit ontbreek.
- `worker_core_cnt`: aantal werkerkerns. Nog een infrastruktuurkern word outomaties vir CDC en GC toegewys.
- `plain_listen`: luisteradres vir onversleutelde dienste.
- `admin_listen`: luisteradres vir die administrasie-afdeling en moniteringsmetriek.
- `default_org_timeout`: verstek-oortydinstelling vir nuut geskepte organisasies, in millisekondes (`0` beteken geen limiet nie).
- `tls_mode`: vervoerbeveiligingsmodus; ondersteun `disabled`, `allow` en `require`.
- `tikv.pd_endpoint_li`: komma-geskeide lys van PD-knoopadresse.

Sien [bench](https://atomgit.com/anydb/bench) vir prestasiebelastingtoetse en vergelykende resultate.
