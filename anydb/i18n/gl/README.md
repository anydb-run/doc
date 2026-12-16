# AnyDB

AnyDB é unha base de datos distribuída e multiprotocolo escrita integramente en Rust. Baseada no almacén clave-valor [TiKV](https://github.com/tikv/tikv) e na planificación sen bloqueo por núcleo, actualmente ofrece PostgreSQL (PG) e Valkey (Redis) como liñas principais, mentres reforza continuamente a base compartida de organización, catálogo, transaccións, índices e recollida de lixo. MariaDB (MySQL) e Oracle (IvorySQL) conservan as súas implementacións e probas, pero están desactivadas por defecto e trasladadas á folla de ruta.

Consolida múltiples protocolos nunha única base de almacenamento distribuído, multitenencia e medición, eliminando a necesidade de manter conxuntos separados para diferentes motores. Tamén permite unha escalabilidade horizontal continua ata a escala de decenas de millóns e pode aloxar millóns de conexións inactivas.

Ademais de executarse como base de datos principal independente, AnyDB pode conectarse directamente como réplica dunha base de datos principal PostgreSQL (PG) ou Valkey (Redis) existente para realizar copias de seguridade fóra do sitio, descargar analíticas de só lectura e efectuar migracións incrementais. As mesmas capacidades para MariaDB e Oracle continúan na folla de ruta.

## Compatibilidade de protocolos

PostgreSQL e Valkey están activados por defecto no servidor e poden recortarse selectivamente mediante bandeiras de funcións de Cargo. MariaDB e Oracle non forman parte do conxunto de funcións predeterminado e requiren unha activación explícita. Cada protocolo escoita nun porto distinto e illa o seu propio Keyspace mediante un prefixo configurable, o que permite que un único conxunto de TiKV aloxe varias instancias de AnyDB sen interferencias.

| Protocolo | Porto predeterminado | Bandeira de función | Estado predeterminado | Alcance de compatibilidade e replicación |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Activado | Protocolo PostgreSQL 19 e replicación lóxica bidireccional mediante `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Activado | Protocolo Valkey 9.2 (RESP2 por defecto, con actualización a RESP3 mediante `HELLO 3`), Lua 5.1/Function (RESP2 por defecto, con RESP3 activado mediante `setresp(3)`), e replicación `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Desactivado, na folla de ruta | Protocolo MariaDB 11.8 e replicación Binlog bidireccional |
| Oracle(IvorySQL) | `1521` | `oracle` | Desactivado, na folla de ruta | Semántica baseada en [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocolo TNS e fluxos lóxicos de cambios |

Dispoñen probas de regresión de extremo a extremo que cubren a compatibilidade do fluxo de traballo principal con aplicacións de código aberto e ferramentas de administración en [compat](https://atomgit.com/anydb/compat).

## Réplicas e copias de seguridade fóra do sitio

Ao inxerir o fluxo de replicación nativo de cada protocolo, AnyDB pode sincronizar os datos como réplica sen modificar as bases de datos primarias existentes nin o código de aplicación:

- Respaldo de recuperación ante desastres fóra do lugar: suscripción aos cambios dunha primaria de orixe en centros de datos distantes e persistencia centralizada no mesmo clúster de TiKV.
- Alivio de carga para consultas e informes: xestiona consultas de negocio en so lectura, exportacións estatísticas e extraccións de respaldos para reducir a carga sobre a primaria de orixe.
- Prevención de bucles bidireccionais e cambio por fases: úsanse identificadores de orixe de transacción para evitar bucles de replicación, con soporte para comparacións de escrita dual e exercicios de cambio durante a migración.

## Multitenancia e gobernanza

- Aillamento de organizacións e bases de datos: admite identificadores de organización `u64` e identificadores de base de datos `u64`. Unha organización inactiva consome só uns 1 KB de metadatos e non se lle asignan fíos dedicados nin Regions baleiras.
- Programación e deshidratación de conexións: implementa anclaxe por núcleo e bucles de eventos de rede sen bloqueos usando [hio](https://crates.io/crates/hio). O estado das conexións inactivas pode deshidratarse e aparcarse para manter o mínimo de memoria baixo control.
- Gobernanza de tempos de espera en catro niveis: o valor non nulo máis pequeno entre os niveis de organización, base de datos, usuario e sesión úsase como límite de tempo de espera, o que proporciona restricións uniformes sobre consultas lentas e transaccións prolongadas.
- Medición de uso e asignación de custos: proporciona estatísticas en tempo real sobre lecturas, escrituras, cómputo e uso do almacenamento por organización, base de datos e usuario, facilitando a construción dun sistema de facturación multiorganización.

## Contenedores a gran escala e segmentación de palabras en chinés

- Almacenamento de centos de millóns de contenedores: os contenedores Hash, Set, ZSet, List, Stream e Bitmap en Valkey (Redis) divídense en subclaves con versión e almacénanse en TiKV. Os contenedores grandes elimínanse mediante o cambio de versións combinado cunha limpeza asíncrona en segundo plano, mentres que as activacións das colas de bloqueo impúlsanse mediante fluxos de cambios e notificacións entre núcleos.
- Segmentación de palabras en chinés e busca de texto completo: tanto a busca de texto completo en SQL como Valkey Search usan [mcut](https://crates.io/crates/mcut) para a segmentación de palabras en chinés e [lexf](https://crates.io/crates/lexf) para a normalización de formas de palabra co fin de construír índices invertidos.

## Plan de camiño: MariaDB e Oracle

O ámbito de entrega visible para o usuario nesta fase son PostgreSQL, Valkey e a base compartida. Os conxuntos de protocolos, dialectos, vistas do sistema, replicación e compatibilidade de MariaDB e Oracle permanecen no repositorio e na barreira de regresión, pero non forman parte da distribución predeterminada:

- As funcións predeterminadas de Cargo de `app/srv` e `app/embed` inclúen unicamente `pg`, `valkey`, `builtin_all` e `pg_abi`; compilar MariaDB ou Oracle require unha función explícita `mariadb` ou `oracle`.
- As configuracións de contedores e de desenvolvemento local establecen `mariadb.enabled` e `oracle.enabled` en `false` por defecto; as configuracións dedicadas á integración poden volver activalas.
- As súas fichas de tarefa atópanse en `issue/next/`, agrupadas por conxunto de compatibilidade, administración, replicación, aplicacións do ecosistema e rendemento. A liña principal actual non asigna vías concurrentes para elas.
- `./test.sh` e `./sh/clippy.sh` seguen usando `--all-features`, polo que as probas existentes para ambos os motores continúan sendo unha barreira de non regresión, e non un obxectivo de aceptación actual.

Volver activalas require liquidar a pendente P0/P1 de PostgreSQL, Valkey e a base compartida, proporcionar polo menos unha vía reproducible de aceptación con aplicacións reais e confirmar que non volvan ocupar as vías compartidas do executor ou do protocolo.

## Estrutura dos módulos

| Directorio | Responsabilidades |
| --- | --- |
| `core/` | Tipos independentes do protocolo, codificación aritmética, serialización de tuplas e avaliación vectorizada de expresións |
| `codec/` | Codificación binaria e ferramentas de xeración de código |
| `kv/` | Capa de transporte gRPC de TiKV, control de fluxo, manillares de Keyspace e coordinación de transaccións |
| `engine/` | Metadatos do catálogo, AutoID, índices, almacenamento transaccional, DDL en liña, particionamento e busca de texto completo |
| `pg/` | Protocolo de rede PostgreSQL, entrada de rede, SPI, replicación lóxica e servidor |
| `sql/` | Análise sintáctica SQL, optimizador, xeración de plans de execución, vistas do sistema, linguaxes procedurais e activadores |
| `plugin/` | Plugins de extensión integrados e adaptadores de compatibilidade coa ABI C de PG |
| `app/` | Tempo de execución integrado, demonio de servizo e ferramentas de liña de comandos |
| `tests/` | Avaliacións de compatibilidade do núcleo e casos de proba de validación de extremo a extremo |

## Inicio rápido con contedores

Clona o repositorio independente [de implementación de contedores de AnyDB](https://github.com/anydb-run/docker) para poñer en marcha un clúster de demostración ou un entorno de desenvolvemento local cunha consola integrada cun só clic:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Clúster central mínimo (persistencia de datos montada en ./data/pd e ./data/tikv)
./up.js

# Ou inicie o entorno local de desenvolvemento dun só clic con pgAdmin 4 sen contrasinal e consola de phpMyAdmin
./dev.js
```

Para redes da China continental, pode utilizar a URL de AtomGit `https://atomgit.com/anydb/docker.git` en substitución; consulte [docker](https://atomgit.com/anydb/docker) para obter máis información sobre as opcións de configuración e os parámetros.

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

Os ficheiros de configuración empregan o formato [NestedText](https://nestedtext.org/) e son procesados por [serde_nt](https://crates.io/crates/serde_nt):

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

- `keyspace`: nome do Keyspace da API v2.
- `auto_create_keyspace`: indica se se debe crear automaticamente o Keyspace mediante PD se non existe.
- `worker_core_cnt`: número de núcleos de traballo. Asígnase automaticamente un núcleo adicional de infraestrutura para CDC e GC.
- `plain_listen`: dirección de escucha para os servizos en texto plano.
- `admin_listen`: dirección de escucha para a interface de administración e as métricas de monitorización.
- `default_org_timeout`: modelo de tempo de espera predeterminado para as organizacións de nova creación, en milisegundos (`0` significa que non hai límite).
- `tls_mode`: modo de seguridade do transporte; admite `disabled`, `allow` e `require`.
- `tikv.pd_endpoint_li`: lista separada por comas das direccións dos nodos de PD.

Consulte [bench](https://atomgit.com/anydb/bench) para ver as probas de carga de rendemento e os resultados comparativos.
