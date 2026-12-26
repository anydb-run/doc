<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gl/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gl/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gl/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gl/mobile.24.svg" width="100%" alt="Preme para probar AnyDB, base de datos distribuída multiprotocolo" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB é unha base de datos distribuída multiprotocolo escrita integramente en Rust. Está baseada en [TiKV](https://github.com/tikv/tikv) clave

Integra múltiples protocolos sobre unha base unificada de almacenamento distribuído, multitenencia e medición do consumo, sen necesidade de manter clústeres independentes para cada motor. Admite unha expansión horizontal continua, pode escalar ata decenas de millóns de elementos e soportar millóns de conexións inactivas.

Ademais de funcionar como base de datos principal independente, AnyDB tamén pode montarse directamente como réplica dunha base de datos principal existente de PostgreSQL (PG) ou Valkey (Redis), para realizar copias de seguridade en localizacións remotas, descargar cargas de análise de só lectura e realizar migracións incrementais. As capacidades equivalentes para MariaDB e Oracle seguen incluídas na folla de ruta.

## Compatibilidade de protocolos

PostgreSQL e Valkey están activados por defecto no servidor e poden eliminarse sob demanda mediante bandeiras de características de Cargo. MariaDB e Oracle non forman parte do conxunto de características predeterminado e deben activarse explicitamente. Cada protocolo escoita nun porto independente e illa o seu propio espazo de claves mediante un prefixo configurable, o que permite que un único clúster de TiKV aloxe varias instancias de AnyDB sen interferencias mutuas.

| Protocolo | Porto predeterminado | Bandeira de característica | Estado predeterminado | Compatibilidade e alcance da replicación |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Activado | Protocolo de PostgreSQL 19 e replicación lóxica bidireccional baseada en `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Activado | Protocolo de Valkey 9.2 (RESP2 por defecto, actualizable a RESP3 mediante `HELLO 3`), Lua 5.1/funcións (RESP2 por defecto, RESP3 activable mediante `setresp(3)`) e replicación `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Desactivado, na folla de ruta | Protocolo de MariaDB 13.2 e replicación binaria bidireccional |
| Oracle(IvorySQL) | `1521` | `oracle` | Desactivado, na folla de ruta | Semántica baseada en [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocolo TNS e fluxo de cambios lóxicos |

As probas de regresión completas que garanten a compatibilidade cos fluxos de traballo principais das aplicacións de código aberto e das ferramentas de xestión están descritas en [compat](https://atomgit.com/anydb/compat).

## Réplicas e copias de seguridade en localizacións remotas

Mediante a ingestión dos fluxos de replicación nativos de cada protocolo, AnyDB pode sincronizar datos como réplica sen modificar a base de datos principal existente nin o código da aplicación:

- Copias de seguridade para recuperación ante desastres en localizacións remotas: subscríbese aos cambios da base de datos principal upstream situada noutro centro de datos e persiste os cambios de maneira centralizada no mesmo clúster de TiKV.
- Desvío de cargas de só lectura e informes: procesa consultas de negocio de só lectura, exportacións estatísticas e extraccións de copias de seguridade para reducir a carga sobre a base de datos principal orixinal.
- Prevención de bucles bidirecionais e transicións por fases: utiliza identificadores de orixe das transaccións para evitar bucles de replicación e permite comparar escrituras simultáneas e realizar ensaios de transición durante a migración.

## Multiinquilino e gobernanza

- Aillamento de organizacións e bases de datos: admite identificadores de organización e de base de datos de `u64`. As organizacións inactivas só consomen arredor de 1 KB de metadatos e non reciben fíos dedicados nin Regiones baleiras.
- Programación de conexións e deshidratación do estado: mediante [hio](https://crates.io/crates/hio), permite asociar fíos a cada núcleo e empregar un bucle de eventos de rede sen bloqueos. O estado das conexións inactivas pode deshidratarse e suspenderse para manter a pegada de memoria nun nivel razoable.
- Xestión de tempos de espera de catro niveis: toma o valor non nulo máis pequeno entre os niveis de organización, base de datos, usuario e sesión como límite máximo do tempo de espera, aplicando unha restrición uniforme ás consultas lentas e ás transaccións prolongadas.
- Medición do consumo e reparto de custos: calcula en tempo real o consumo de lectura, escritura, computación e almacenamento por organización, base de datos e usuario, facilitando a creación de sistemas de facturación multiorganización.

## Contedores a enorme escala e segmentación de termos en chinés

- Almacenamento de centos de millóns de contedores: os contedores Hash, Set, ZSet, List, Stream e Bitmap de Valkey (Redis) divídense en subclaves con versións e almacénanse en TiKV. Os contedores grandes elimínanse mediante cambios de versión combinados cunha limpeza asíncrona en segundo plano, mentres que a activación das colas de bloqueo se impulsa mediante fluxos de cambios e notificacións entre núcleos.
- Segmentación de termos en chinés e busca de texto completo: tanto a busca de texto completo en SQL como Valkey Search empregan [mcut](https://crates.io/crates/mcut) para segmentar termos en chinés e [lexf](https://crates.io/crates/lexf) para normalizar as formas das palabras e construír índices invertidos.

## Folla de ruta: MariaDB e Oracle

Nesta fase, a entrega orientada ao usuario inclúe PostgreSQL, Valkey e os compoñentes básicos compartidos. Os protocolos, dialectos, vistas do sistema, capacidades de replicación e conxuntos de compatibilidade de MariaDB e Oracle continúan presentes no repositorio e nas probas de regresión, pero non se inclúen nas versións predeterminadas:

- As características predeterminadas de Cargo para `app/srv` e `app/embed` só inclúen `pg`, `valkey`, `builtin_all` e `pg_abi`; para compilar MariaDB ou Oracle é necesario activar explicitamente as características `mariadb` ou `oracle`.
- A configuración predeterminada para contedores e desenvolvemento local establece `mariadb.enabled` e `oracle.enabled` en `false`; as configuracións de integración específicas poden reactivalas.
- As tarxetas de tarefas relacionadas atópanse no directorio `issue/next/`, agrupadas por categorías como conxuntos de compatibilidade, xestión, replicación, aplicacións do ecosistema e rendemento. A liña principal actual aínda non lles asignou canles de desenvolvemento paralelas.
- `./test.sh` e `./sh/clippy.sh` seguen empregando `--all-features`, polo que as probas existentes para ambos os motores continúan funcionando como controis de regresión, non como obxectivos de aceptación actuais.

Para reactivalas, primeiro cómpre completar as tarefas pendentes P0/P1 de PostgreSQL, Valkey e os compoñentes básicos compartidos, proporcionar polo menos un camiño de aceptación reproducible baseado nunha aplicación real e confirmar que non volverán ocupar executores compartidos nin rutas de protocolo.

## Estrutura de módulos

| Directorio | Responsabilidade |
| --- | --- |
| `core/` | Tipos independentes do protocolo, codificación e decodificación de fotogramas, codificación aritmética, serialización de tuplas, estruturas básicas de busca de texto completo e avaliación vectorizada de expresións |
| `net/` | Primitivas de rede compartidas entre protocolos e montaxe de escoitadores |
| `kv/` | Capa de transporte gRPC de TiKV, coprocesadores, control de tráfico, manillares de Keyspace e coordinación de transaccións |
| `engine/` | Metadatos de directorio, AutoID, índices, almacenamento de transaccións, DDL en liña, particións, busca de texto completo, directorios de organización, medición do consumo e captura de cambios |
| `sql/` | dialectos SQL, representación intermedia, optimización de plans, executores, máquina virtual e disparadores |
| `db/pg/` | protocolo de PostgreSQL, análise, vinculación, acceso de rede, motor, vistas do sistema e replicación lóxica |
| `db/valkey/` | protocolo de Valkey, almacenamento, servidor, replicación, colas, Lua, JSON e busca |
| `db/mariadb/`, `db/oracle/` | protocolos e implementacións de MariaDB e Oracle incluídos na folla de ruta |
| `plugin/` | complementos de extensión integrados e adaptadores compatibles coa ABI C de PG |
| `app/` | tempo de execución integrado, procesos de servizo, interfaces de xestión e ferramentas de liña de comandos |
| `dev/` | dobres de proba e tempo de execución auxiliar de desenvolvemento |
| `tests/` | casos de proba para avaliar a compatibilidade do núcleo e para a validación de extremo a extremo |

## Comezo rápido con contedores

Clona o repositorio independente [de despregamento con contedores de AnyDB](https://github.com/anydb-run/docker) para iniciar cun só comando un clúster de demostración ou un contorno de desenvolvemento local cunha consola integrada:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clúster mínimo do núcleo (os datos persistentes máxzanse en ./data/pd e ./data/tikv)
./up.js

# Ou inicia o contorno de desenvolvemento local dun só comando, que inclúe as consolas de pgAdmin 4 e phpMyAdmin sen contrasinal
./dev.js
```

Para as redes da China continental, pódese empregar como alternativa o enderezo de AtomGit `https://atomgit.com/anydb/docker.git`; para obter máis información sobre as opcións de configuración e os parámetros, consulta [docker](https://atomgit.com/anydb/docker).

## Compilación e execución

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Executar as probas

Executa `./test.sh` no directorio raíz do repositorio para activar todas as funcións, executar as probas habituais e resumir os elementos que fallan. Durante o desenvolvemento, usa `-p` para seleccionar paquetes e `--test` para seleccionar grupos de probas, evitando así compilar probas non relacionadas. Ao final pódese engadir un fragmento co nome do caso de proba.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Os casos de proba de permisos, comandos, rede, canalizacións e almacenamento de Valkey están en `access`, `command`, `network`, `pipeline` e `storage`, respectivamente. Engade os casos novos ao directorio correspondente e rexistra o módulo en `main.rs`. As probas que precisen un asignador global independente deben compilarse por separado.

As interfaces de xestión teñen un espazo de traballo independente; executa `./app/admin/test.sh` para comprobar os permisos locais e a lectura e escritura do uso. Engade `--all` para validar tamén a apertura real de bases de datos, os grupos de computación e o fluxo de medición; antes é necesario compilar `anydbd`.

### Configuración

Os ficheiros de configuración empregan o formato [NestedText](https://nestedtext.org/) e analízanse con [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace_prefix`: prefixo do espazo de claves da API v2 compartido por todos os motores.
- `node_id`: número identificador único a nivel global do nodo de computación.
- `auto_create_keyspace`: indica se se crea automaticamente a través de PD o espazo de claves cando non existe.
- `worker_core_cnt`: número de núcleos de traballo. O sistema asigna automaticamente un núcleo adicional de infraestrutura para CDC e GC.
- `admin_listen`: enderezo de escoita da interface de xestión e das métricas de monitorización.
- `default_org_timeout`: modelo de tempo de espera predeterminado para as organizacións de nova creación, en milisegundos (`0` significa sen límite).
- `tls_mode`: modo de seguridade da transmisión; admite `disabled`, `allow` e `require`, e estes dous últimos requiren configurar simultaneamente `tls_cert` e `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: seccións de configuración independentes de cada motor; `enabled` controla a activación da escoita e `plain_listen` configura o enderezo de escoita en texto claro.
- `valkey.inline_value_max_byte`: límite máximo para gardar valores de forma inline; se se supera, pásase á ruta de fragmentación en bloques.
- `tikv.pd_endpoint_li`: lista separada por comas dos enderezos dos nodos PD.

## Precompilación para publicación e construción multiplataforma

Cada vez que se envía unha etiqueta `pg-v*`, o fluxo de traballo constrúe en paralelo, nun contedor Linux, os paquetes de publicación para seis destinos en Linux, macOS e Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` e `SHA256SUMS.txt`), e publícao en GitHub Releases.

Fluxo local de previsualización da construción, validación e publicación cun só comando:

```bash
# Compilación cruzada local con Docker e validación de todos os destinos (por defecto, úsase a fonte de imaxes de ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Previsualizar ou executar a publicación cun só comando (actualizar VERSION, realizar o commit, crear a etiqueta e enviar a GitHub mediante SSH)
./dist.js --dry-run
./dist.js
```

Para as variables de contorno por niveis (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), a actualización programada das imaxes e a documentación dos scripts do fluxo de traballo, consulte [Publicación multiplataforma e integración continua](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Para obter información sobre as probas de carga de rendemento e os resultados comparativos, consulta [bench](https://atomgit.com/anydb/bench).
