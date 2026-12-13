# AnyDB

AnyDB é unha base de datos distribuída multiprotocolo escrita integramente en Rust, construída sobre o almacenamento clave-valor de [TiKV](https://github.com/tikv/tikv) e o axendado sen bloqueos por núcleo, e compatible de maneira nativa cos catro protocolos PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) e Valkey(Redis).

Converxe múltiples protocolos sobre unha mesma base de almacenamento distribuído, multiinquilino e medición, evitando a mantención de clústeres separados para cada motor; ao mesmo tempo, permite unha expansión horizontal suave ata a escala de dez millóns e a xestión de millóns de conexións inactivas.

Ademais de funcionar como base de datos principal independente, AnyDB tamén se pode montar directamente como réplica das bases de datos principais existentes de PostgreSQL(PG), MariaDB(MySQL), Oracle ou Valkey(Redis), para copias de seguridade en localizacións remotas, desvío de análise de so lectura e migración progresiva.

## Compatibilidade de protocolos

O servidor activa por defecto todos os protocolos, que se poden recortar segundo as necesidades mediante interruptores de características de Cargo; cada protocolo escoita nun porto independente e illa o seu propio Keyspace mediante un prefixo configurable, polo que un único clúster de TiKV pode aloxar varias instancias de AnyDB que non interfiran entre si.

| Protocolo | Porto por defecto | Interruptor de característica | Ámbito de compatibilidade e replicación |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Protocolo de PostgreSQL 19 e replicación lóxica bidireccional mediante `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Protocolo de MariaDB 11.8 e replicación bidireccional mediante Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Semántica de referencia de [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocolo TNS e fluxo de cambios lóxicos |
| Valkey(Redis) | `6379` | `valkey` | Protocolo de Valkey 9.2 (RESP2 por defecto, compatible coa actualización a RESP3 mediante `HELLO 3`), Lua 5.1/Function (RESP2 por defecto, compatible coa activación de RESP3 mediante `setresp(3)`) e replicación mediante `PSYNC2`/AOF |

As probas de regresión de extremo a extremo sobre a compatibilidade do fluxo principal, as aplicacións de código aberto e as ferramentas de xestión atópanse en [compat](https://atomgit.com/anydb/compat).

## Réplicas e copias de seguridade en localizacións remotas

Grazas á integración dos fluxos de replicación nativos de cada protocolo, AnyDB pode sincronizar datos como réplica sen modificar a base de datos principal de negocios nin o código das aplicacións existentes:

- Copia de seguridade para recuperación ante desastres en localizacións remotas: subscríbese aos cambios da base de datos principal upstream entre centros de datos e persiste os datos de maneira centralizada nun único clúster de TiKV.
- Desvío de consultas de so lectura e informes: asume as consultas de so lectura dos negocios, as exportacións estatísticas e a extracción de copias de seguridade, reducindo a carga sobre a base de datos principal orixinal.
- Prevención de bucles bidireccional e conmutación gradual: evita a replicación en bucle mediante identificadores da orixe das transaccións e permite comparar escrituras simultáneas e realizar ensaios de conmutación durante a migración.

## Multiinquilino e gobernanza

- Illamento de inquilinos e bases de datos: admite identificadores de inquilino e de base de datos de nivel `u64`; os inquilinos inactivos ocupan só uns 1 KB de metadatos e non reciben fíos nin Regions independentes.
- Axendado de conexións e deshidratación: mediante [hio](https://crates.io/crates/hio), implementa a vinculación por núcleo e un bucle de eventos de rede sen bloqueos; o estado das conexións inactivas pode deshidratarse e deixarse en repouso para controlar o nivel mínimo de memoria.
- Gobernanza de tempos de espera de catro niveis: toma o valor mínimo distinto de cero entre os niveis de inquilino, base de datos, usuario e sesión como límite superior do tempo de espera, aplicando de maneira unificada restricións ás consultas lentas e ás transaccións prolongadas.
- Repartición de custos segundo o uso: calcula en tempo real o consumo de lectura, escritura, computación e almacenamento por inquilino, base de datos e usuario, facilitando a creación dun sistema de facturación multiinquilino.

## Containers masivos e segmentación de texto chinés

- Almacenamento de centos de millóns de containers: en Valkey(Redis), Hash, Set, ZSet, List, Stream e Bitmap divídense en subclaves versionadas e almacénanse en TiKV; a eliminación de containers grandes realízase mediante o cambio de versión e unha limpeza asíncrona en segundo plano, mentres que as colas de bloqueo se activan grazas aos fluxos de cambios e ás notificacións entre núcleos.
- Segmentación de texto chinés e recuperación de texto completo: tanto a recuperación de texto completo mediante SQL como a busca de Valkey empregan [mcut](https://crates.io/crates/mcut) para a segmentación do chinés e [lexf](https://crates.io/crates/lexf) para a normalización léxica co fin de construír índices invertidos.

## Estrutura de módulos

| Directorio | Responsabilidade |
| --- | --- |
| `core/` | Tipos independentes de protocolos, codificación aritmética, serialización de tuplas e avaliación de expresións vectorizadas |
| `codec/` | Codificación binaria e ferramentas de xeración de código |
| `kv/` | Capa de transmisión gRPC de TiKV, control de fluxo, manillares de Keyspace e coordinación de transaccións |
| `engine/` | Metadatos de directorio, AutoID, índices, almacenamento de transaccións, DDL en liña, particións e recuperación de texto completo |
| `pg/` | Protocolo de liña de PostgreSQL, acceso de rede, SPI, replicación lóxica e servidor |
| `sql/` | Análise SQL, optimizador, xeración de plans de execución, vistas do sistema, linguaxes procedurais e disparadores |
| `plugin/` | Complementos integrados e adaptación compatible coa ABI C de PG |
| `app/` | Tempo de execución embebido, demonios de servizo e ferramentas de liña de comandos |
| `tests/` | Avaliación da compatibilidade principal e casos de verificación de extremo a extremo |

## Inicio rápido do contedor

Clona o repositorio independente de [implementación de contedores de AnyDB](https://github.com/anydb-run/docker) para probar cun só clic o clúster de demostración ou o entorno de desenvolvemento local cunha consola integrada:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clúster de demostración mínimo (os datos persistentes mántense en ./data/pd e ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Ou inicia un entorno de desenvolvemento local cun só clic cunha consola pgAdmin sen contrasinal
cd dev && ./up.js
```

Nas redes chinesas podes empregar o enderezo de AtomGit `https://atomgit.com/anydb/docker.git`; para máis configuracións e descricións de parámetros, consulta [docker](https://atomgit.com/anydb/docker).

## Compilación e execución

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

O ficheiro de configuración emprega o formato [NestedText](https://nestedtext.org/) (analizado mediante [serde_nt](https://crates.io/crates/serde_nt)):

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

- `keyspace`: nome do Keyspace da API v2.
- `auto_create_keyspace`: indica se se debe crear automaticamente o Keyspace mediante PD cando non exista.
- `worker_core_cnt`: número de núcleos de traballo; ademais, asigna automaticamente un núcleo de infraestrutura para CDC e GC.
- `plain_listen`: enderezo de escucha do servizo en texto claro.
- `admin_listen`: enderezo de escucha da interface de administración e das métricas de monitorización.
- `default_tenant_timeout`: modelo de tempo de espera predeterminado para os inquilinos novos (milisegundos; `0` significa que non hai límite).
- `tls_mode`: modo de seguridade da transmisión; admite `disabled`, `allow` e `require`.
- `tikv.pd_endpoint_li`: lista de enderezos dos nodos de PD separados por comas.

Os resultados das probas de carga e das comparacións de rendemento atópanse en [bench](https://atomgit.com/anydb/bench).
