<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ca/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ca/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ca/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ca/mobile.24.svg" width="100%" alt="Fesiona per provar AnyDB, una base de dades distribuïda multiprotocol" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB és una base de dades distribuïda multiprotocol·lo escrita íntegrament en Rust. Es basa en les claus de [TiKV](https://github.com/tikv/tikv)

Integra múltiples protocols sobre una base unificada d'emmagatzematge distribuït, multilocatari i mesuració de consum, sense necessitat de mantenir clústers independents per a cada motor. Admet l'escalat horitzontal suau, amb capacitat per assolir una escala de desenes de milions, i suporta milions de connexions inactives.

A més de funcionar com a base de dades principal independent, AnyDB també es pot muntar directament com a rèplica d'una base de dades principal PostgreSQL (PG) o Valkey (Redis) existent, per a còpies de seguretat en ubicacions remotes, alliberament d'anàlisi en només lectura i migracions incrementals. Les capacitats equivalents per a MariaDB i Oracle encara figuren a la rota.

## Suport de protocols

PostgreSQL i Valkey estan activats per defecte al costat del servidor i es poden retallar segons les necessitats mitjançant banderes de característiques de Cargo. MariaDB i Oracle no formen part del conjunt de característiques per defecte i s'han d'activar explícitament. Cada protocol escolta a un port independent i aïlla el seu espai de claus exclusiu mitjançant prefius configurables, de manera que un únic clúster TiKV pot allotjar diverses instàncies d'AnyDB sense interferències.

| Protocol | Port per defecte | Bandera de característica | Estat per defecte | Abast de compatibilitat i replicació |
| --- | --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | Activat | Protocol de PostgreSQL 19 i replicació lògica bidireccional basada en `pgoutput` |
| Valkey (Redis) | `6379` | `valkey` | Activat | Protocol de Valkey 9.2 (RESP2 per defecte, amb actualització a RESP3 mitjançant `HELLO 3`), Lua 5.1/funcions (RESP2 per defecte, RESP3 activat mitjançant `setresp(3)`) i replicació `PSYNC2`/AOF |
| MariaDB (MySQL) | `3306` | `mariadb` | Desactivat, a la rota | Protocol de MariaDB 13.2 i replicació bidireccional de Binlog |
| Oracle (IvorySQL) | `1521` | `oracle` | Desactivat, a la rota | Semàntica basada en [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocol TNS i flux de canvis lògics |

Proves de regressió de punta a punta que cobreixen la compatibilitat dels fluxs de treball clau amb aplicacions i eines de gestió de codi obert; vegeu [compat](https://atomgit.com/anydb/compat) per a més informació.

## Rèpliques i còpies de seguretat en ubicacions remotes

Mitjançant la ingesta dels fluxos de replicació natius de cada protocol, AnyDB pot sincronitzar dades en mode rèplica sense necessitat de modificar la base de dades principal ni el codi d'aplicació existents:

- Còpia de seguretat de recuperació davant catàstrofes en ubicacions remotes: subscriu els canvis de la base principal amunt entre centres de dades i els persisteix de manera centralitzada al mateix clúster TiKV.
- Alliberament de càrrega en només lectura i informes: processa consultes de negoci en només lectura, exportacions d'estadístiques i recuperacions de còpies de seguretat, per alliberar la càrrega de la base principal d'origen.
- Prevenció de bucles bidireccionals i canvis de fase: utilitza identificadors d'origen de transaccions per prevenir bucles de replicació, i admet la comparació d'escriptura dual i els assaigs de canvi durant les migracions.

## Multinquilí i governança

- Aïllament d'organitzacions i bases de dades: admet identificadors d'organització `u64` i identificadors de base de dades `u64`. Una organització inactiva només consumeix aproximadament 1 KB de metadades, sense assignar cap fil dedicat ni cap Regió buida.
- Planificació de connexions i deshidratació d'estat: mitjançant [hio](https://crates.io/crates/hio), implementa lligament per nucli i bucles d'esdeveniments de xarxa sense bloqueig. L'estat de connexions inactives es pot deshidratar i posar en suspens, per mantenir la línia de base de memòria en un rang raonable.
- Govern de temps d'espera en quatre nivells: s'aplica com a límit el valor no nul·l més petit entre els nivells d'organització, base de dades, usuari i sessió, imposant una restricció unificada sobre consultes lentes i transaccions llargues.
- Mesurament de consum i repartiment de costos: recull en temps real les xifres de lectura/escriptura, càlcul i emmagatzematge per organització, base de dades i usuari, per facilitar la construcció de sistemes de facturació multiorganització.

## Conteners d'escala massiva i segmentació de text xinès

- Emmagatzament de conteners a escala de centenars de milions: els conteners Hash, Set, ZSet, List, Stream i Bitmap de Valkey (Redis) es divideixen en subclaus amb versió i s'emmagatzemen a TiKV. Les eliminacions de grans conteners s'efectuen mitjançant commutació de versions combinada amb neteja asíncrona en segon pla, mentre que el despertament de cues bloquejants el determinen els fluxos de canvis i les notificacions entre nuclis.
- Segmentació de text xinès i cerca de text complet: la cerca de text complet SQL i Valkey Search utilitzen [mcut](https://crates.io/crates/mcut) per a la segmentació del xinès, i [lexf](https://crates.io/crates/lexf) per a la normalització de formes de paraula en la construcció de l'índex invers.

## Rota: MariaDB i Oracle

L'abast de lliurament per a l'usuari en aquesta fase inclou PostgreSQL, Valkey i els components de base compartits. Els protocols, dialectes, vistes de sistema, replicació i conjunts de compatibilitat de MariaDB i Oracle romanen conservats al repositori de codi i a les portes de prova de regressió, però no s'inclouen a l'edició per defecte:

- Les característiques de Cargo per defecte de `app/srv` i `app/embed` només inclouen `pg`, `valkey`, `builtin_all` i `pg_abi`; per compilar MariaDB o Oracle cal activar explícitament la característica `mariadb` o `oracle`.
- Les configuracions de contenidor i de desenvolupament local estableixen `mariadb.enabled` i `oracle.enabled` a `false` per defecte; les configuracions d'integració específiques poden reactivar-les.
- Les targetes de tasques relacionades es troben al directori `issue/next/`, agrupades per categories com conjunts de compatibilitat, gestió, replicació, aplicacions d'ecosistema i rendiment. La línia principal actual no ha assignat encara canals de desenvolupament en paral·lel per a elles.
- `./test.sh` i `./sh/clippy.sh` encara utilitzen `--all-features`, de manera que les proves existents per als dos motors segueixen actuant com a portes de prova de regressió i no com a objectius d'acceptació actuals.

Per reactivar-les, cal primer completar les tasques pendents de P0/P1 de PostgreSQL, Valkey i els components de base compartits, aportar almenys un camí d'acceptació reprodible amb una aplicació real, i verificar que no tornin a ocupar l'executor compartit ni les vies de protocol.

## Estructura de mòduls

| Directori | Responsabilitat |
| --- | --- |
| `core/` | Tipus independents del protocol, codificació i decodificació de trams, codificació aritmètica, serialització de tuples, estructura de base de text complet i avaluació d'expressions vectoritzades |
| `net/` | Primitives de xarxa compartides entre protocols i muntatge de listeners |
| `kv/` | Capa de transport gRPC de TiKV, coprocessadors, control de flux, manages de KeySpace i coordinació de transaccions |
| `engine/` | Metadades de directori, AutoID, índexs, emmagatzament transaccional, DDL en línia, particionament, cerca de text complet, directoris d'organització, mesurament de consum i captura de canvis |
| `sql/` | Dialectes SQL, representació intermèdia, optimització de plans, executor, màquina virtual i desencadenadors |
| `db/pg/` | Protocol de PostgreSQL, anàlisi sintàctica, vinculació, accés de xarxa, motor, vistes del sistema i replicació lògica |
| `db/valkey/` | Protocol de Valkey, emmagatzematge, servidor, replicació, cues, Lua, JSON i cerca |
| `db/mariadb/`, `db/oracle/` | Protocols i implementacions de MariaDB i Oracle previstos al full de ruta |
| `plugin/` | Connectors d’extensió integrats i adaptadors compatibles amb l’ABI de PG C |
| `app/` | Entorn d’execució integrat, dimonis de servei, interfície d’administració i eines de línia d’ordres |
| `dev/` | Simulacions de prova i entorn d’execució auxiliar per al desenvolupament |
| `tests/` | Casos de prova de validació de la compatibilitat del nucli i de cap a cap |

## Inici ràpid amb contenidors

Cloneu el repositori independent [AnyDB Container Deployment](https://github.com/anydb-run/docker) per iniciar amb un sol clic un clúster de demostració o un entorn de desenvolupament local amb consola integrada:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clúster mínim del nucli (dades persistents muntades a ./data/pd i ./data/tikv)
./up.js

# O inicieu l’entorn de desenvolupament local d’un sol clic, que inclou les consoles pgAdmin 4 i phpMyAdmin sense contrasenya
./dev.js
```

Per a xarxes de la Xina continental, podeu utilitzar en substitut l’adreça d’AtomGit `https://atomgit.com/anydb/docker.git`; per a més informació sobre les opcions de configuració i els paràmetres, consulteu [docker](https://atomgit.com/anydb/docker).

## Construcció i execució

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Executar les proves

Executeu `./test.sh` al directori arrel del repositori per activar totes les funcions, executar les proves habituals i resumir els errors. Durant el desenvolupament, feu servir `-p` per seleccionar paquets i `--test` per seleccionar grups de proves, per evitar compilar proves no relacionades. Al final hi podeu afegir un fragment amb el nom del cas de prova.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Els casos de prova de permisos, ordres, xarxa, canonades i emmagatzematge de Valkey es troben respectivament a `access`, `command`, `network`, `pipeline` i `storage`. Afegiu els casos nous al directori corresponent i registreu el mòdul a `main.rs`. Les proves que necessiten un allocador global independent s’han de compilar per separat.

La interfície d’administració té un espai de treball independent. Executeu `./app/admin/test.sh` per comprovar els permisos locals i la lectura i escriptura de consums. Afegiu `--all` per verificar alhora la creació real de bases de dades, els grups de càlcul i els processos de mesurament; abans cal compilar `anydbd`.

### Configuració

Els fitxers de configuració utilitzen el format [NestedText](https://nestedtext.org/) i es parsegen amb [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: prefix de l’espai de claus de l’API v2 compartit per tots els motors.
- `node_id`: identificador globalment únic del node de càlcul.
- `auto_create_keyspace`: si l’espai de claus no existeix, si es crea automàticament mitjançant PD.
- `worker_core_cnt`: nombre de nuclis de treball. El sistema assigna automàticament un nucli addicional per a infraestructura, destinat a CDC i GC.
- `admin_listen`: adreça d’escolta de la interfície d’administració i de les mètriques de supervisió.
- `default_org_timeout`: plantilla de temps d’espera predeterminada per a les organitzacions de nova creació, en mil·lisegons (`0` indica sense límit).
- `tls_mode`: mode de seguretat del transport; admet `disabled`, `allow` i `require`; els dos darrers requereixen configurar alhora `tls_cert` i `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: seccions de configuració independents per a cada motor; `enabled` controla l’activació de l’escolta i `plain_listen` configura l’adreça d’escolta en text pla.
- `valkey.inline_value_max_byte`: límit màxim d’emmagatzematge en línia dels valors; si se supera, es passa a la ruta de fragmentació.
- `tikv.pd_endpoint_li`: llista separada per comes d’adreces dels nodes de PD.

## Alliberament precompilat i construcció multip plataforma

Cada cop que s'envia l'etiqueta `pg-v*`, el flux de treball construeix en paral·lel, dins d'un contenidor Linux, els sis paquets d'alliberament per a Linux, macOS i Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` i `SHA256SUMS.txt`) i els publica a GitHub Releases.

Procés de construcció de prova local, validació i publicació en un sol clic:

```bash
# Compilació creuada local amb Docker i validació de tots els objectius (per defecte, utilitza la font d'imatges de ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Previsualitza o executa la publicació en un sol clic (actualitza VERSION, commit, etiqueta i envia a GitHub via SSH)
./dist.js --dry-run
./dist.js
```

Les variables d'entorn per capes (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), les actualitzacions periòdiques d'imatges i la documentació dels guions del flux de treball es poden consultar a [Alliberament multip plataforma i integració contínua](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Per a les proves de càrrega de rendiment i els resultats comparatius, consulteu [bench](https://atomgit.com/anydb/bench).
