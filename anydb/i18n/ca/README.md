# AnyDB

AnyDB és una base de dades distribuïda i multiprotocol escrita íntegrament en Rust. Basada en l'emmagatzematge clau-valor [TiKV](https://github.com/tikv/tikv) i en la planificació per nucli sense bloqueig, actualment ofereix PostgreSQL (PG) i Valkey (Redis) com a línies principals, mentre reforça contínuament la base compartida d'organització, catàleg, transaccions, índexs i recollida d'escombraries. MariaDB (MySQL) i Oracle (IvorySQL) conserven les seves implementacions i proves, però estan desactivades per defecte i s'han traslladat al full de ruta.

Consolida múltiples protocols sobre una única base d'emmagatzematge distribuït, multitenància i mesura d'ús, eliminant la necessitat de mantenir clústers separats per a motors diferents. També permet un escalat horitzontal fluid fins a escales de desenes de milions i pot allotjar milions de connexions inactives.

A més d'executar-se com a base de dades primària autònoma, AnyDB es pot connectar directament com a rèplica d'una base de dades primària PostgreSQL (PG) o Valkey (Redis) existent per a còpies de seguretat remotes, descarregament d'anàlisis de només lectura i migració incremental. Les mateixes capacitats per a MariaDB i Oracle continuen al full de ruta.

## Suport de protocols

PostgreSQL i Valkey estan activats per defecte al servidor i es poden reduir selectivament mitjançant banderes de funció de Cargo. MariaDB i Oracle no formen part del conjunt de funcions predeterminat i requereixen una activació explícita. Cada protocol escolta en un port diferent i aïlla el seu propi espai de claus mitjançant un prefix configurable, cosa que permet que un únic clúster TiKV allotgi diverses instàncies d'AnyDB sense interferències.

| Protocol | Port predeterminat | Bandera de funció | Estat predeterminat | Abast de compatibilitat i replicació |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Actiu | Protocol PostgreSQL 19 i replicació lògica bidireccional mitjançant `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Actiu | Protocol Valkey 9.2 (RESP2 per defecte, amb actualització a RESP3 mitjançant `HELLO 3`), Lua 5.1/Function (RESP2 per defecte, amb RESP3 activat mitjançant `setresp(3)`) i replicació `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Desactivat, full de ruta | Protocol MariaDB 11.8 i replicació Bidireccional Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Desactivat, full de ruta | Semàntica basada en [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocol TNS i fluxos de canvis lògics |

Hi ha proves de regressió de cap a cap que cobreixen la compatibilitat dels fluxos de treball principals amb aplicacions de codi obert i eines d'administració a [compat](https://atomgit.com/anydb/compat).

## Rèpliques i còpies de seguretat remotes

Mitjançant la ingestió del flux de replicació natiu de cada protocol, AnyDB pot sincronitzar dades com a rèplica sense modificar les bases de dades primàries existents ni el codi de l'aplicació:

- Còpia de seguretat externa per a la recuperació davant desastres: subscriviu-vos als canvis d'una base de dades primària d'origen situada en un altre centre de dades i deseu-los de forma centralitzada al mateix clúster de TiKV.
- Descàrrega de consultes de només lectura i de generació d'informes: gestioneu consultes empresarials de només lectura, exportacions estadístiques i extraccions de còpies de seguretat per reduir la càrrega de la base de dades primària d'origen.
- Prevenció de bucles bidireccionals i transició per fases: utilitzeu identificadors d'origen de les transaccions per evitar bucles de replicació, amb compatibilitat amb comparacions de doble escriptura i simulacres de transició durant la migració.

## Multitenància i governança

- Aïllament d'organitzacions i bases de dades: admet identificadors d'organització `u64` i identificadors de base de dades `u64`. Una organització inactiva només consumeix aproximadament 1 KB de metadades i no se li assignen fils dedicats ni regions buides.
- Planificació de connexions i deshidratació: implementa la fixació per nucli i bucles d'esdeveniments de xarxa sense bloquejos mitjançant [hio](https://crates.io/crates/hio). L'estat de les connexions inactives es pot deshidratar i deixar en espera per mantenir sota control el consum mínim de memòria.
- Governança del temps d'espera a quatre nivells: el valor no nul més petit entre els nivells d'organització, base de dades, usuari i sessió s'utilitza com a límit del temps d'espera, i aplica restriccions uniformes a les consultes lentes i les transaccions de llarga durada.
- Mesura de l'ús i imputació de costos: proporciona estadístiques en temps real sobre lectures i escriptures i sobre l'ús de recursos de computació i emmagatzematge per organització, base de dades i usuari, cosa que facilita la creació d'un sistema de facturació per a múltiples organitzacions.

## Contenidors a escala massiva i segmentació de paraules en xinès

- Emmagatzematge de centenars de milions de contenidors: els contenidors Hash, Set, ZSet, List, Stream i Bitmap de Valkey (Redis) es divideixen en subclaus versionades i s'emmagatzemen a TiKV. Els contenidors grans s'eliminen mitjançant el canvi de versió combinat amb una neteja asíncrona en segon pla, mentre que la reactivació de les cues blocants es controla mitjançant fluxos de canvis i notificacions entre nuclis.
- Segmentació de paraules en xinès i cerca de text complet: tant la cerca de text complet d'SQL com Valkey Search utilitzen [mcut](https://crates.io/crates/mcut) per a la segmentació de paraules en xinès i [lexf](https://crates.io/crates/lexf) per normalitzar-ne les formes, a fi de construir índexs invertits.

## Full de ruta: MariaDB i Oracle

L'àmbit de lliurament visible per als usuaris en aquesta fase inclou PostgreSQL, Valkey i la base compartida. Els paquets de protocol, dialecte, vistes del sistema, replicació i compatibilitat de MariaDB i Oracle romanen al repositori i al control de regressió, però no formen part de la distribució predeterminada:

- Les funcions predeterminades de Cargo d'`app/srv` i `app/embed` només contenen `pg`, `valkey`, `builtin_all` i `pg_abi`; per compilar MariaDB o Oracle cal activar explícitament la funció `mariadb` o `oracle`.
- Les configuracions de desenvolupament en contenidors i locals estableixen per defecte `mariadb.enabled` i `oracle.enabled` en `false`; les configuracions dedicades d'integració poden tornar-les a activar.
- Les seves fitxes de tasques es troben a `issue/next/`, agrupades per paquet de compatibilitat, administració, replicació, aplicacions de l'ecosistema i rendiment. La línia principal actual no assigna vies concurrents per a aquestes tasques.
- `./test.sh` i `./sh/clippy.sh` continuen utilitzant `--all-features`, de manera que les proves existents per a ambdós motors continuen sent un control de no regressió, i no pas un objectiu d'acceptació actual.

Per tornar-les a activar cal liquidar l'endarreriment P0/P1 de PostgreSQL, Valkey i la base compartida, proporcionar almenys un camí d'acceptació reproduïble basat en una aplicació real i confirmar que no tornin a ocupar els camins compartits de l'executor o del protocol.

## Estructura dels mòduls

| Directori | Responsabilitats |
| --- | --- |
| `core/` | Tipus independents del protocol, codificació aritmètica, serialització de tuples i avaluació vectoritzada d'expressions |
| `codec/` | Eines de codificació binària i generació de codi |
| `kv/` | Capa de transport gRPC de TiKV, control de flux, gestors de Keyspace i coordinació de transaccions |
| `engine/` | Metadades del catàleg, AutoID, índexs, emmagatzematge transaccional, DDL en línia, particionament i cerca de text complet |
| `pg/` | Protocol de cable de PostgreSQL, entrada de xarxa, SPI, replicació lògica i servidor |
| `sql/` | Anàlisi sintàctica SQL, optimitzador, generació de plans d'execució, vistes del sistema, llenguatges procedimentals i desencadenants |
| `plugin/` | Plugins d'extensió integrats i adaptadors de compatibilitat amb l'ABI C de PG |
| `app/` | Entorn d'execució integrat, dimoni de servei i eines de línia d'ordres |
| `tests/` | Avaluacions de compatibilitat bàsiques i casos de prova de validació de cap a cap |

## Inici ràpid amb contenidors

Clona el repositori independent [d'implantació de contenidors d'AnyDB](https://github.com/anydb-run/docker) per posar en marxa un clúster de demostració o un entorn de desenvolupament local amb una consola integrada amb un sol clic:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clúster central mínim (persistència de dades muntada a ./data/pd i ./data/tikv)
./up.js

# O bé inicieu l'entorn de desenvolupament local amb un sol clic, amb pgAdmin 4 sense contrasenya i la consola de phpMyAdmin
./dev.js
```

Per a xarxes de la Xina continental, podeu utilitzar l'URL d'AtomGit `https://atomgit.com/anydb/docker.git` en lloc d'aquesta; consulteu [docker](https://atomgit.com/anydb/docker) per obtenir més informació sobre les opcions i els paràmetres de configuració.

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

Els fitxers de configuració utilitzen el format [NestedText](https://nestedtext.org/) i són analitzats per [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace`: nom del Keyspace de l'API v2.
- `auto_create_keyspace`: indica si s'ha de crear automàticament el Keyspace mitjançant PD si no existeix.
- `worker_core_cnt`: nombre de nuclis de treball. S'assigna automàticament un nucli d'infraestructura addicional per a CDC i GC.
- `plain_listen`: adreça d'escolta per als serveis en text pla.
- `admin_listen`: adreça d'escolta per a la interfície d'administració i les mètriques de monitoratge.
- `default_org_timeout`: plantilla de temps d'espera predeterminada per a les organitzacions acabades de crear, en mil·lisegons (`0` significa que no hi ha límit).
- `tls_mode`: mode de seguretat del transport; admet `disabled`, `allow` i `require`.
- `tikv.pd_endpoint_li`: llista d'adreces dels nodes de PD separades per comes.

Consulteu [bench](https://atomgit.com/anydb/bench) per veure proves d'esforç de rendiment i resultats comparatius.
