<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ca/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ca/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ca/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/ca/mobile.24.svg" width="100%" alt="Feu clic per provar AnyDB, una base de dades distribuïda multiprotocol" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB és una base de dades multiprotocol escrita íntegrament en Rust, construïda sobre una interfície unificada d'emmagatzematge clau-valor, un temps d'execució mononucleu compartit i sense bloquejos, i un motor d'emmagatzematge local d'alta densitat.

Integra diversos protocols sobre un motor d'emmagatzematge unificat, un model multiquilí i una base per al mesurament del consum, de manera que no cal mantenir instàncies independents per a cada motor. Admet una escalabilitat fluida i la suspensió i deshidratació de milions de connexions inactives.

A més de funcionar com a base de dades principal independent, AnyDB també es pot muntar directament com a rèplica d'una base de dades principal PostgreSQL (PG) o Valkey (Redis) existent, per a còpies de seguretat en ubicacions remotes, alliberament d'anàlisi en només lectura i migracions incrementals. Les capacitats equivalents per a MariaDB i Oracle encara figuren a la rota.

## Suport de protocols

PostgreSQL i Valkey estan activats per defecte al servidor i es poden retallar a demanda mitjançant banderes de funcions de Cargo. MariaDB i Oracle no formen part del conjunt de funcions predeterminat i s'han d'activar explícitament. Cada protocol escolta en un port independent i aïlla el seu propi interval de dades mitjançant un prefix d'espai de claus, cosa que permet que una mateixa instància allotgi diversos espais de treball sense interferències mútues.

- PostgreSQL (`pg`, actiu per defecte, port predeterminat `5432`): protocol PostgreSQL 19 i replicació lògica bidireccional basada en `pgoutput`.
- Valkey (`valkey`, actiu per defecte, port predeterminat `6379`): protocol Valkey 9.2 (RESP2 per defecte, actualitzable a RESP3 mitjançant `HELLO 3`), Lua 5.1/funcions (RESP2 per defecte, amb RESP3 activat mitjançant `setresp(3)`) i replicació `PSYNC2`/AOF.
- MariaDB (`mariadb`, desactivat per defecte, previst en el full de ruta, port predeterminat `3306`): protocol MariaDB 13.2 i replicació Binlog bidireccional.
- Oracle (`oracle`, desactivat per defecte, previst en el full de ruta, port predeterminat `1521`): semàntica basada en [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocol TNS i flux de canvis lògics.

Proves de regressió de punta a punta que cobreixen la compatibilitat dels fluxs de treball clau amb aplicacions i eines de gestió de codi obert; vegeu [compat](https://atomgit.com/anydb/compat) per a més informació.

## Rèpliques i còpies de seguretat en ubicacions remotes

Mitjançant la ingesta dels fluxos de replicació natius de cada protocol, AnyDB pot sincronitzar dades en mode rèplica sense necessitat de modificar la base de dades principal ni el codi d'aplicació existents:

- Còpia de seguretat i recuperació geogràfica davant desastres: subscripció als canvis d'una base de dades mestra upstream situada en un altre centre de dades i persistència d'aquests canvis en un emmagatzematge clau-valor unificat.
- Alliberament de càrrega en només lectura i informes: processa consultes de negoci en només lectura, exportacions d'estadístiques i recuperacions de còpies de seguretat, per alliberar la càrrega de la base principal d'origen.
- Prevenció de bucles bidireccionals i canvis de fase: utilitza identificadors d'origen de transaccions per prevenir bucles de replicació, i admet la comparació d'escriptura dual i els assaigs de canvi durant les migracions.

## Multinquilí i governança

- Aïllament d'organitzacions i bases de dades: admet identificadors d'organització `u64` i identificadors de base de dades `u64`. Les organitzacions inactives només consumeixen aproximadament 1 KB de metadades i no reben fils d'execució ni espais reservats.
- Planificació de connexions i deshidratació d'estat: mitjançant [hio](https://crates.io/crates/hio), implementa lligament per nucli i bucles d'esdeveniments de xarxa sense bloqueig. L'estat de connexions inactives es pot deshidratar i posar en suspens, per mantenir la línia de base de memòria en un rang raonable.
- Govern de temps d'espera en quatre nivells: s'aplica com a límit el valor no nul·l més petit entre els nivells d'organització, base de dades, usuari i sessió, imposant una restricció unificada sobre consultes lentes i transaccions llargues.
- Mesurament de consum i repartiment de costos: recull en temps real les xifres de lectura/escriptura, càlcul i emmagatzematge per organització, base de dades i usuari, per facilitar la construcció de sistemes de facturació multiorganització.

## Conteners d'escala massiva i segmentació de text xinès

- Emmagatzematge de centenars de milions de contenidors: els contenidors Hash, Set, ZSet, List, Stream i Bitmap de Valkey (Redis) es divideixen en subclaus amb versió i s'emmagatzemen en l'emmagatzematge clau-valor. Els contenidors grans s'esborren mitjançant canvis de versió combinats amb una neteja asíncrona en segon pla, mentre que el desbloqueig de cues de bloqueig es gestiona mitjançant fluxos de canvis i notificacions entre nuclis.
- Segmentació de text xinès i cerca de text complet: la cerca de text complet SQL i Valkey Search utilitzen [mcut](https://crates.io/crates/mcut) per a la segmentació del xinès, i [lexf](https://crates.io/crates/lexf) per a la normalització de formes de paraula en la construcció de l'índex invers.

## Rota: MariaDB i Oracle

L'abast de lliurament per a l'usuari en aquesta fase inclou PostgreSQL, Valkey i els components de base compartits. Els protocols, dialectes, vistes de sistema, replicació i conjunts de compatibilitat de MariaDB i Oracle romanen conservats al repositori de codi i a les portes de prova de regressió, però no s'inclouen a l'edició per defecte:

- Les característiques de Cargo per defecte de `app/srv` i `app/embed` només inclouen `pg`, `valkey`, `builtin_all` i `pg_abi`; per compilar MariaDB o Oracle cal activar explícitament la característica `mariadb` o `oracle`.
- Les configuracions de contenidor i de desenvolupament local estableixen `mariadb.enabled` i `oracle.enabled` a `false` per defecte; les configuracions d'integració específiques poden reactivar-les.
- Les targetes de tasques relacionades es troben al directori `issue/next/`, agrupades per categories com conjunts de compatibilitat, gestió, replicació, aplicacions d'ecosistema i rendiment. La línia principal actual no ha assignat encara canals de desenvolupament en paral·lel per a elles.
- `./test.sh` i `./sh/clippy.sh` encara utilitzen `--all-features`, de manera que les proves existents per als dos motors segueixen actuant com a portes de prova de regressió i no com a objectius d'acceptació actuals.

Per reactivar-les, cal primer completar les tasques pendents de P0/P1 de PostgreSQL, Valkey i els components de base compartits, aportar almenys un camí d'acceptació reprodible amb una aplicació real, i verificar que no tornin a ocupar l'executor compartit ni les vies de protocol.

## Estructura de mòduls

- `core/`: tipus bàsics independents del protocol, codificació aritmètica, serialització de tuples, estructures bàsiques de text complet i avaluació vectoritzada d'expressions.
- `net/`: primitives de xarxa compartides entre protocols i configuració d'escoltes.
- `kv/`: interfície d'emmagatzematge unificada (`spi`), format compacte, motor LSM local, transaccions MVCC, encaminament per fragments, RPC i compressió asíncrona.
- `engine/`: metadades de directori, AutoID, índexs, emmagatzematge de transaccions, DDL en línia, particions, cerca de text complet, directori d'organitzacions, mesurament del consum i captura de canvis.
- `sql/`: dialectes SQL, representació intermèdia, optimització de plans, executor, màquina virtual i desencadenadors.
- `db/pg/`: protocol PostgreSQL, anàlisi sintàctica, vinculació, accés de xarxa, motor, vistes del sistema i replicació lògica.
- `db/valkey/`: protocol Valkey, emmagatzematge, servidor, replicació, cues, Lua, JSON i cerca.
- `db/mariadb/`, `db/oracle/`: protocols i implementacions de MariaDB i Oracle previstos en el full de ruta.
- `plugin/`: complements integrats i adaptadors compatibles amb l'ABI de C de PG.
- `app/`: temps d'execució integrat, dimonis de servei, interfície d'administració i eines de línia d'ordres.
- `dev/`: substituts de prova i temps d'execució d'assistència al desenvolupament.
- `tests/`: casos de prova per avaluar la compatibilitat del nucli i validar el funcionament de cap a cap.

## Inici ràpid amb contenidors

Feu un clon del repositori independent [d'implementació de contenidors d'AnyDB](https://github.com/anydb-run/docker) per iniciar amb un sol clic un entorn de desenvolupament local d'un únic node o amb una consola integrada:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Servei mínim d'un únic node (les dades persistents es muntaran a ./data/anydb)
./up.js

# O inicieu l'entorn de desenvolupament local d'un sol clic, que inclou les consoles pgAdmin 4, phpMyAdmin i DbGate sense contrasenya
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
```

- `keyspace_prefix`: prefix d'espai de claus compartit per tots els motors.
- `node_id`: identificador globalment únic del node.
- `auto_create_keyspace`: determina si s'ha de crear automàticament l'espai de claus si no existeix.
- `worker_core_cnt`: nombre de nuclis de treball. El sistema assigna automàticament un nucli addicional per a infraestructura, destinat a CDC i GC.
- `admin_listen`: adreça d’escolta de la interfície d’administració i de les mètriques de supervisió.
- `default_org_timeout`: plantilla de temps d’espera predeterminada per a les organitzacions de nova creació, en mil·lisegons (`0` indica sense límit).
- `tls_mode`: mode de seguretat del transport; admet `disabled`, `allow` i `require`; els dos darrers requereixen configurar alhora `tls_cert` i `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: seccions de configuració independents per a cada motor; `enabled` controla l’activació de l’escolta i `plain_listen` configura l’adreça d’escolta en text pla.
- `valkey.inline_value_max_byte`: límit màxim d’emmagatzematge en línia dels valors; si se supera, es passa a la ruta de fragmentació.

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
