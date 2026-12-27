<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gl/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gl/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gl/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gl/mobile.24.svg" width="100%" alt="Preme para probar AnyDB, a base de datos distribuída multiprotocolo" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB é unha base de datos multiprotocolo escrita integramente en Rust, construída sobre unha interface unificada de almacenamento chave-valor, un tempo de execución compartido sen bloqueos a un só núcleo e un motor de almacenamento local de alta densidade.

Integra múltiples protocolos sobre un motor de almacenamento unificado, multiinquilino e con medición de uso, sen necesidade de manter instancias independentes para cada motor. Admite a ampliación suave e a suspensión en modo de deshidratación de millóns de conexións ociosas.

Ademais de funcionar como base de datos principal independente, AnyDB tamén pode montarse directamente como réplica dunha base de datos principal existente de PostgreSQL (PG) ou Valkey (Redis), para realizar copias de seguridade en localizacións remotas, descargar cargas de análise de só lectura e realizar migracións incrementais. As capacidades equivalentes para MariaDB e Oracle seguen incluídas na folla de ruta.

## Compatibilidade de protocolos

PostgreSQL e Valkey están habilitados por defecto no lado do servidor e poden recortarse segundo a necesidade mediante bandeiras de características de Cargo. MariaDB e Oracle non pertencen ao conxunto de características por defecto e deben activarse explícitamente. Cada protocolo escoita nun porto independente e illa o seu intervalo de datos a través de prefijos de espazo de chaves, permitindo que a mesma instancia aloxe varios espazos de traballo sen interferencias entre eles.

- PostgreSQL (`pg`, habilitado por defecto, porto por defecto `5432`): protocolo PostgreSQL 19 e replicación lóxica bidireccional baseada en `pgoutput`.
- Valkey (`valkey`, habilitado por defecto, porto por defecto `6379`): protocolo Valkey 9.2 (RESP2 por defecto, actualizable a RESP3 mediante `HELLO 3`), Lua 5.1/funções (RESP2 por defecto, RESP3 habilitado mediante `setresp(3)`) e replicación `PSYNC2`/AOF.
- MariaDB (`mariadb`, deshabilitado por defecto, contemplado na ruta, porto por defecto `3306`): protocolo MariaDB 13.2 e replicación bidireccional de Binlog.
- Oracle (`oracle`, deshabilitado por defecto, contemplado na ruta, porto por defecto `1521`): semántica baseada en [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocolo TNS e fluxo de cambios lóxicos.

As probas de regresión completas que garanten a compatibilidade cos fluxos de traballo principais das aplicacións de código aberto e das ferramentas de xestión están descritas en [compat](https://atomgit.com/anydb/compat).

## Réplicas e copias de seguridade en localizacións remotas

Mediante a ingestión dos fluxos de replicación nativos de cada protocolo, AnyDB pode sincronizar datos como réplica sen modificar a base de datos principal existente nin o código da aplicación:

- Copia de seguranza de desastre remoto: subscrición a cambios na base de datos principal upstream entre centros de datos e a súa persistencia no almacenamento clave-valor unificado.
- Desvío de cargas de só lectura e informes: procesa consultas de negocio de só lectura, exportacións estatísticas e extraccións de copias de seguridade para reducir a carga sobre a base de datos principal orixinal.
- Prevención de bucles bidirecionais e transicións por fases: utiliza identificadores de orixe das transaccións para evitar bucles de replicación e permite comparar escrituras simultáneas e realizar ensaios de transición durante a migración.

## Multiinquilino e gobernanza

- Illamento de organizacións e bases de datos: admite identificadores de organización `u64` e identificadores de base de datos `u64`. Unha organización ociosa só consume uns 1 KB de metadatos e non se lle asignan fíos dedicados nin zonas baleiras.
- Programación de conexións e deshidratación do estado: mediante [hio](https://crates.io/crates/hio), permite asociar fíos a cada núcleo e empregar un bucle de eventos de rede sen bloqueos. O estado das conexións inactivas pode deshidratarse e suspenderse para manter a pegada de memoria nun nivel razoable.
- Xestión de tempos de espera de catro niveis: toma o valor non nulo máis pequeno entre os niveis de organización, base de datos, usuario e sesión como límite máximo do tempo de espera, aplicando unha restrición uniforme ás consultas lentas e ás transaccións prolongadas.
- Medición do consumo e reparto de custos: calcula en tempo real o consumo de lectura, escritura, computación e almacenamento por organización, base de datos e usuario, facilitando a creación de sistemas de facturación multiorganización.

## Contedores a enorme escala e segmentación de termos en chinés

- Almacenamento de contedores a escala de centos de millóns: os contedores Hash, Set, ZSet, List, Stream e Bitmap de Valkey (Redis) divídense en subchaves con versión que se gardan no almacenamento clave-valor. Os contedores grandes elimínanse mediante conmutación de versión combinada con limpeza asíncrona en segundo plano, mentres que a despertación das colas bloqueantes está dirixida polo fluxo de cambios e as notificacións entre núcleos.
- Segmentación de termos en chinés e busca de texto completo: tanto a busca de texto completo en SQL como Valkey Search empregan [mcut](https://crates.io/crates/mcut) para segmentar termos en chinés e [lexf](https://crates.io/crates/lexf) para normalizar as formas das palabras e construír índices invertidos.

## Folla de ruta: MariaDB e Oracle

Nesta fase, a entrega orientada ao usuario inclúe PostgreSQL, Valkey e os compoñentes básicos compartidos. Os protocolos, dialectos, vistas do sistema, capacidades de replicación e conxuntos de compatibilidade de MariaDB e Oracle continúan presentes no repositorio e nas probas de regresión, pero non se inclúen nas versións predeterminadas:

- As características predeterminadas de Cargo para `app/srv` e `app/embed` só inclúen `pg`, `valkey`, `builtin_all` e `pg_abi`; para compilar MariaDB ou Oracle é necesario activar explicitamente as características `mariadb` ou `oracle`.
- A configuración predeterminada para contedores e desenvolvemento local establece `mariadb.enabled` e `oracle.enabled` en `false`; as configuracións de integración específicas poden reactivalas.
- As tarxetas de tarefas relacionadas atópanse no directorio `issue/next/`, agrupadas por categorías como conxuntos de compatibilidade, xestión, replicación, aplicacións do ecosistema e rendemento. A liña principal actual aínda non lles asignou canles de desenvolvemento paralelas.
- `./test.sh` e `./sh/clippy.sh` seguen empregando `--all-features`, polo que as probas existentes para ambos os motores continúan funcionando como controis de regresión, non como obxectivos de aceptación actuais.

Para reactivalas, primeiro cómpre completar as tarefas pendentes P0/P1 de PostgreSQL, Valkey e os compoñentes básicos compartidos, proporcionar polo menos un camiño de aceptación reproducible baseado nunha aplicación real e confirmar que non volverán ocupar executores compartidos nin rutas de protocolo.

## Estrutura de módulos

- `core/`: tipos básicos independentes do protocolo, codificación aritmética, serialización de túpleas, estruturas base de texto completo e avaliación vectorizada de expresións.
- `net/`: primitivas de rede compartidas entre protocolos e ensamblaxe de escoitadores.
- `kv/`: interface de almacenamento unificada (`spi`), formatos compactos, motor LSM local, transaccións MVCC, enrutamento por fragments, RPC e compresión asíncrona.
- `engine/`: metadatos do directorio, AutoID, índices, almacenamento transaccional, DDL en liña, partición, busca en texto completo, directorio de organizacións, medición de uso e captura de cambios.
- `sql/`: dialectos SQL, representación intermedia, optimización de plans, executor, máquina virtual e disparadores.
- `db/pg/`: protocolo PostgreSQL, análise, enlacemento, acceso de rede, motor, vistas do sistema e replicación lóxica.
- `db/valkey/`: protocolo Valkey, almacenamento, servidor, replicación, colas, Lua, JSON e busca.
- `db/mariadb/`, `db/oracle/`: protocolos e implementacións de MariaDB e Oracle contemplados na ruta.
- `plugin/`: plugins de extensións integradas e adaptador compatible coa ABI de C de PG.
- `app/`: tempo de execución integrado, procesos de servizo de fondo, interfaces de administración e ferramentas de liña de ordes.
- `dev/`: substitutos de proba e tempos de execución auxiliares para o desenvolvemento.
- `tests/`: casos de proba para a avaliación de compatibilidade central e a validación de punta a punta.

## Comezo rápido con contedores

Clona o [repositorio de despliegue en contedores de AnyDB](https://github.com/anydb-run/docker), independente, para iniciar cun botón un nodo local único ou un ambiente de desenvolvemento con consola integrada:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Servizo de un só nodo mínimo (datos persistentes montados en ./data/anydb)
./up.js

# Ou iníciase mediante un entorno de desenvolvemento local de botón único, que inclúe consolas de pgAdmin 4, phpMyAdmin e DbGate sen contrasinal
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
```

- `keyspace_prefix`: prefixo de espazo de chaves compartido por todos os motores.
- `node_id`: identificador de nodo único a nivel global.
- `auto_create_keyspace`: se debe crear o espazo de chaves automaticamente cando non exista.
- `worker_core_cnt`: número de núcleos de traballo. O sistema asigna automaticamente un núcleo adicional de infraestrutura para CDC e GC.
- `admin_listen`: enderezo de escoita da interface de xestión e das métricas de monitorización.
- `default_org_timeout`: modelo de tempo de espera predeterminado para as organizacións de nova creación, en milisegundos (`0` significa sen límite).
- `tls_mode`: modo de seguridade da transmisión; admite `disabled`, `allow` e `require`, e estes dous últimos requiren configurar simultaneamente `tls_cert` e `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: seccións de configuración independentes de cada motor; `enabled` controla a activación da escoita e `plain_listen` configura o enderezo de escoita en texto claro.
- `valkey.inline_value_max_byte`: límite máximo para gardar valores de forma inline; se se supera, pásase á ruta de fragmentación en bloques.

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
