# AnyDB

AnyDB és una base de dades distribuïda multiprotocol escrita íntegrament en Rust, construïda sobre l’emmagatzematge clau-valor de [TiKV](https://github.com/tikv/tikv) i la programació sense bloqueig per nucli, i compatible nativament amb els quatre protocols PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) i Valkey(Redis).

Concentra diversos protocols en una mateixa base distribuïda d’emmagatzematge, multinquilí i mesurament, i evita mantenir clústers separats per a cada motor; alhora, admet una escalabilitat horitzontal fluida fins a escales de desenes de milions i l’allotjament de milions de connexions inactives.

A més de funcionar com a base de dades principal independent, AnyDB també es pot muntar directament com a rèplica de bases de dades principals existents PostgreSQL(PG), MariaDB(MySQL), Oracle i Valkey(Redis), per a còpies de seguretat geogràficament remotes, desviament de consultes analítiques de només lectura i migracions progressives.

## Suport de protocols

El servidor habilita tots els protocols per defecte; es poden retallar segons calgui mitjançant els commutadors de funcions de Cargo. Cada protocol escolta en un port independent i aïlla el seu Keyspace mitjançant un prefix configurable, de manera que un sol clúster de TiKV pot allotjar diverses instàncies d’AnyDB que no s’interfereixen entre si.

| Protocol | Port per defecte | Commutador de funcions | Abast de compatibilitat i replicació |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Protocol de PostgreSQL 19 i replicació lògica bidireccional amb `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Protocol de MariaDB 11.8 i replicació bidireccional amb Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Semàntica de referència de [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocol TNS i flux de canvis lògics |
| Valkey(Redis) | `6379` | `valkey` | Protocol de Valkey 9.2 (RESP2 per defecte, admet l’actualització a RESP3 amb `HELLO 3`), Lua 5.1/Function (RESP2 per defecte, admet l’activació de RESP3 amb `setresp(3)`) i replicació `PSYNC2`/AOF |

Les proves de regressió de cap a cap per a la compatibilitat del flux principal amb aplicacions de codi obert i eines de gestió es troben a [compat](https://atomgit.com/anydb/compat).

## Rèpliques i còpies de seguretat geogràficament remotes

Gràcies a l’accés als fluxos de replicació natius de cada protocol, AnyDB pot sincronitzar dades com a rèplica sense modificar les bases de dades principals ni el codi de les aplicacions existents:

- Còpies de seguretat per a la recuperació davant desastres geogràfics: subscripció als canvis de la base de dades principal remota entre centres de dades i persistència centralitzada en un sol clúster de TiKV.
- Desviament de consultes de només lectura i informes: atén consultes de només lectura del negoci, exportacions estadístiques i descàrregues de còpies de seguretat, i alleuja la pressió sobre la base de dades principal d’origen.
- Prevenció bidireccional de bucles i commutació gradual: evita la replicació en bucle mitjançant identificadors d’origen de transacció i admet comparacions d’escriptura dual i assajos de commutació durant la migració.

## Multinquilí i governança

- Aïllament d’inquilins i bases de dades: admet identificadors d’inquilí i de base de dades de nivell `u64`; els inquilins inactius només ocupen aproximadament 1 KB de metadades i no se’ls assignen fils independents ni Regions buides.
- Programació de connexions i deshidratació: basat en [hio](https://crates.io/crates/hio), implementa l’assignació per nucli i un bucle d’esdeveniments de xarxa sense bloqueig; l’estat de les connexions inactives es pot deshidratar i aparcar per controlar el llindar mínim de memòria.
- Governança de temps d’espera en quatre nivells: pren el valor mínim no nul dels quatre nivells —inquilí, base de dades, usuari i sessió— com a límit superior de temps d’espera, i restringeix de manera unificada les consultes lentes i les transaccions llargues.
- Repartiment de costos per ús: calcula en temps real l’ús de lectura, escriptura, càlcul i emmagatzematge per inquilí, per base de dades i per usuari, cosa que facilita la construcció d’un sistema de facturació multinquilí.

## Containers massius i segmentació de text xinès

- Emmagatzematge de containers a escala de centenars de milions: els Hash, Set, ZSet, List, Stream i Bitmap de Valkey(Redis) es divideixen en subclaus versionades i s’emmagatzemen a TiKV; l’esborrament de containers grans es completa mitjançant el canvi de versió combinat amb una neteja asíncrona en segon pla, i les cues de bloqueig es desperten gràcies als fluxos de canvis i a les notificacions entre nuclis.
- Segmentació de text xinès i cerca de text complet: la cerca de text complet de SQL i la cerca de Valkey comparteixen [mcut](https://crates.io/crates/mcut) per a la segmentació del xinès i [lexf](https://crates.io/crates/lexf) per a la normalització de formes lèxiques, i construeixen índexs invertits.

## Estructura de mòduls

| Directori | Responsabilitat |
| --- | --- |
| `core/` | Tipus independents del protocol, codificació aritmètica, serialització de tuples i avaluació d’expressions vectoritzades |
| `codec/` | Eines de codificació binària i generació de codi |
| `kv/` | Capa de transport gRPC de TiKV, control de flux, manegadors de Keyspace i coordinació de transaccions |
| `engine/` | Metadades de directori, AutoID, índexs, emmagatzematge de transaccions, DDL en línia, particions i cerca de text complet |
| `pg/` | Protocol de línia de PostgreSQL, accés de xarxa, SPI, replicació lògica i servidor |
| `sql/` | Anàlisi SQL, optimitzador, generació de plans d’execució, vistes del sistema, llenguatges procedimentals i disparadors |
| `plugin/` | Plugins d’extensió integrats i adaptació de compatibilitat amb l’ABI C de PG |
| `app/` | Entorn d’execució integrat, dimonis de servei i eines de línia d’ordres |
| `tests/` | Avaluació de compatibilitat bàsica i casos de verificació de cap a cap |

## Arrencada ràpida del contenidor

Fes un clon del [repositori independent de desplegament de contenidors AnyDB](https://github.com/anydb-run/docker) per provar amb un sol clic el clúster de demostració o l'entorn de desenvolupament local amb consola integrada:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clúster de demostració mínim (dades persistents vinculades a ./data/pd i ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# O inicia l'entorn de desenvolupament local d'un sol clic amb consola pgAdmin sense contrasenya
cd dev && ./up.js
```

Per a xarxes xineses, pots utilitzar l'adreça d'AtomGit `https://atomgit.com/anydb/docker.git`; per a més configuracions i descripcions dels paràmetres, consulta [docker](https://atomgit.com/anydb/docker).

## Construcció i execució

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

El fitxer de configuració utilitza el format [NestedText](https://nestedtext.org/) (analitzat per [serde_nt](https://crates.io/crates/serde_nt)):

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

- `keyspace`: nom del Keyspace de l’API v2.
- `auto_create_keyspace`: si s’ha de crear automàticament el Keyspace mitjançant PD quan no existeix.
- `worker_core_cnt`: nombre de nuclis de treball; a més, s’assigna automàticament 1 nucli d’infraestructura encarregat de CDC i GC.
- `plain_listen`: adreça d’escolta del servei en text clar.
- `admin_listen`: adreça d’escolta de l’administració i de les mètriques de monitoratge.
- `default_tenant_timeout`: plantilla de temps d’espera per defecte per als inquilins nous (mil·lisegons; `0` indica sense límit).
- `tls_mode`: mode de seguretat del transport; admet `disabled`, `allow` i `require`.
- `tikv.pd_endpoint_li`: llista d’adreces de nodes PD separades per comes.

Els resultats de les proves de càrrega i comparació es troben a [bench](https://atomgit.com/anydb/bench).
