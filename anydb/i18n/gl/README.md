<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gl/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gl/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gl/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/gl/mobile.24.svg" width="100%" alt="Preme para probar a base de datos distribuída AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

Na era da intelixencia artificial, os principais usuarios das bases de datos están a pasar dos seres humanos aos axentes.

Un diálogo, unha tarefa, unha xeración de aplicación: as bases de datos críñanse en calquera momento e lugar, en crecemento constante.

Este novo modelo de bases de datos illimitadas rompe directamente coas arquitecturas tradicionais de bases de datos:

- Un volume inxestionable de micro-bases de datos:

  As bases de datos tradicionais asignan procesos, memoria compartida e piscinas de conexións por instancia; aínda en ocioso consumen grandes cantidades de memoria.

  Ante unha cantidade ilimitada de microrrepositorios que se poden crear en calquera momento e permanecer inactivos durante longos períodos, o hardware queda desbordado e impotente.

- Complexidade elevada de operacións e mantemento:

  Co abaratar constante dos custos de desenvolvemento, «facer un sitio web cunha frase» vira en algo habitual.

  Configurar entornos e chaves para os axentes convértese nun novo custo de mantemento.

  Bases de datos, almacenamento de obxectos, dominios, certificados, correo e tarefas programadas, e moito máis.

  Varios servizos funcionan por separado, cun custo elevado de mantemento.

- Escalabilidade limitada:

  O tipo de solución representado por [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) baséase en SQLite e en almacenamento de obxectos; aínda que arranca lixeiro, a capacidade máxima dunha base de datos individual é de só 10 GB e as escrituras están limitadas á serialización dun punto único.

  Cando calquera aplicación creada ao chispe experimenta unha explosión de tráfico ou un crecemento súbito de datos, choca rápido coas limitacións arquitectónicas de capacidade e capacidade de proceso.

Un novo tempo require unha nova arquitectura.

AnyDB naceu para isto: construído desde cero con Rust, é unha base completa de pila deseñada especificamente para a era da intelixencia artificial e capaz de admitir bases de datos ilimitadas.

AnyDB = almacenamento de obxectos + base de datos + tempo de execución de funcións sen servidor + tarefas programadas + servidor de correo + solicitude automática de certificados + resolución de dominios + …

## Vantaxes da arquitectura

### Admisión de bases de datos e táboas ilimitadas

Nas bases de datos tradicionais, crear unha base de datos ou unha táboa implica xerar un novo directorio e varios ficheiros físicos no sistema de ficheiros, ademais de copiar directorios do sistema, o que ocupa varios MB de disco, unha cantidade considerable de memoria e numerosos descritores de ficheiros. Ao chegar ás decenas de miles, estes recursos acaban por colapsar o nodo.

En AnyDB, cada organización, base de datos e táboa non son máis ca prefixos lixeiros numerados dentro dun espazo de claves unificado; non se crean ficheiros físicos nin se asignan procesos independentes nin conxuntos de memoria fixos.

Crear unha organización ou unha base de datos baleiras só engade arredor de 1 KB de metadatos ao disco; crear unha táboa baleira só engade uns centos de bytes de metadatos.

Os datos e os metadatos cárganse segundo sexan necesarios e elimínanse automaticamente cando están ociosos: mesmo cun clúster con millóns de bases de datos e táboas creadas por axentes intelixentes e permanecentes inactivas durante longos períodos, o consumo de memoria é practicamente nulo sen solicitudes e a resposta é inmediata cando hai solicitudes.

### Unha única base abrangue toda a pila e reduce os custos operativos

Unha imaxe que incorpora os compoñentos completos do backend dun sitio web, activables segundo as necesidades:

- Base de datos relacional distribuída (compatible con PostgreSQL, con busca vectorial e busca de texto completo integradas)
- Lectura/escrita de clave-valor en Valkey, scripts Lua e réplicas de só lectura
- Almacenamento de obxectos compatible con S3
- Entorno de execución de funcións sen servidor
- Tarefas programadas distribuídas
- Servidor de correo electrónico
- Solicitude automática de certificados
- Resolución DNS autoritativa

Xestión unificada, arredor dunha única organización, dos permisos, límites e recollida de todos os servizos.

Integrar o entorno de execución de funcións sen servidor, o motor da base de datos e o almacenamento de obxectos no mesmo proceso tamén permite eliminar directamente os custos de comunicación entre servizos, o que supón unha mellora considerable do rendemento:

- Elimina os custos das múltiples saltos de rede e das pasarelas:

  Nas arquitecturas tradicionais en nube, unha función que consulta unha base de datos debe atravesar a rede, realizar un acordo TLS e pasar por un proxy de conxunto de conexións (normalmente entre 1 e 5 ms no mesmo centro de datos, e entre 10 e 30 ms entre rexións ou cando pasa por unha pasarela HTTP); as lecturas e escrituras dunha función ou dunha base de datos no almacenamento de obxectos da nube tamén deben pasar por HTTPS, autenticación mediante sinaturas e reenvío pola pasarela (entre 10 e 50 ms por operación, con valores atípicos que adoitan chegar aos 50-150 ms).

  Se unha única solicitude de negocio inclúe só unhas cantas consultas á base de datos e unha ou dúas lecturas ou escrituras de ficheiros, as idas e voltas pola rede entre servizos poden consumir entre decenas e centos de milisegundos.

- Conexión directa dentro do proceso, que reduce drasticamente a latencia:

  AnyDB integra no mesmo proceso o entorno de execución de funcións `workerd` incorporado, o motor da base de datos e o almacenamento de obxectos, e fai que compartan o mesmo bucle de eventos `hio`. Así, cando unha función accede á base de datos, ao almacenamento de obxectos ou aos activadores de eventos do seu propio nodo, utilízase directamente un canal interno do proceso, sen HTTP, sen acordos de cifrado adicionais nin reenvío por pasarelas externas.

  Nun mesmo nodo, unha consulta á base de datos ou unha lectura/escritura de obxectos redúcese a entre 0,1 e 0,5 ms; mesmo cando se comunica entre nodos do clúster mediante conexións directas QUIC internas, só leva entre 0,5 e 2 ms.

  En comparación coa arquitectura tradicional de varios servizos ensamblados, a latencia dunha única comunicación de almacenamento e consulta pódese reducir entre 10 e 50 veces; para as interfaces habituais e tarefas de axentes intelixentes que, nunha soa solicitude, consultan a base de datos sucesivamente, leen e escriben ficheiros e activan devolucións de chamada, a velocidade global de resposta adoita mellorar entre 5 e 20 veces, e a latencia de cola longa en concorrencia alta tamén se reduce notablemente.

### Redución significativa dos custos de almacenamento

- Almacenamento de obxectos: códigos de borrado máis compresión transparente por niveis

  En comparación coas tres réplicas tradicionais, que ocupan 3 veces o espazo en disco, os códigos de borrado só requiren 1,5 veces (en clústeres pequenos, `2+1` ou `4+2`) ou mesmo 1,25 veces (en clústeres grandes, `8+2` ou `16+4`). Só con este método de redundancia xa se aforra entre o 50 % e máis do 58 % do espazo.

  Se ademais se aplica a compresión transparente por niveis `mzstd` e LZ4, implementada integramente en Rust, normalmente se pode aforrar entre o 50 % e o 75 % adicionais en obxectos de rexistro, JSON e texto (os ficheiros de audio e vídeo, así como as imaxes xa comprimidos, omítense automaticamente para non malgastar recursos de cálculo).

- Base de datos relacional: redución significativa dos custos fronte ás tres réplicas tradicionais de PostgreSQL

  As instalacións tradicionais de PostgreSQL de alta dispoñibilidade adoitan empregar unha réplica primaria e dúas secundarias, é dicir, tres réplicas, e tanto os datos das táboas como os índices e os rexistros almacénanse por triplicado.

  Ademais, PostgreSQL só activa por defecto a compresión de valores individuais (TOAST, mediante `pglz` ou `lz4`) para campos grandes de máis de 2 KB; nas táboas habituais de negocio, as numerosas filas pequenas, os textos curtos e as páxinas de índices practicamente non se comprimen.

  AnyDB comprime por niveis as táboas e os índices como bloques completos (LZ4 para a capa quente e `mzstd`, cunha maior taxa de compresión e compatibilidade con dicionarios compartidos, para as capas morna e fría) e almacénanos no disco segundo un código de borrado (1,5 ou 1,25 veces o tamaño orixinal); ademais, o proceso en segundo plano só necesita realizar unha única fusión.

  Grazas á combinación da taxa de compresión e dos códigos de borrado, mesmo cando o negocio se centra en textos grandes (para os que PostgreSQL xa activou a compresión TOAST), o espazo total ocupado no disco adoita ser só entre un terzo e unha quinta parte do que requiren as tres réplicas tradicionais. Se predominan as filas pequenas habituais e os índices múltiples, o espazo ocupado pode reducirse mesmo a entre unha quinta e unha décima parte.

### Superación dos límites dunha única base de datos e escalado horizontal sen interrupcións

- Inicio extremadamente lixeiro, sen migracións ante crecementos masivos:

  AnyDB está deseñado de maneira innata sobre un almacenamento distribuído fragmentado.

  As microbases de datos creadas sobre a marcha escálanse automaticamente entre fragmentos e nodos cando o tráfico aumenta bruscamente, en liña e sen parada.

- Capa de cálculo sen estado:

  Todos os datos persistentes quedan asentados na capa de almacenamento de obxectos, mentres que os nodos de cálculo só conservan localmente cachés de aceleración que poden descartarse en calquera momento.

  Os nodos de computación poden aumentarse ou diminuírse en calquera momento segundo o tráfico. Cando un nodo deixa de funcionar, unha vez expirado o alugueiro (15 segundos por defecto, configurable), os demais nodos asumen automaticamente o control, sen perder ningunha transacción xa confirmada.

- Admisión de ampliación en quente:

  Os nodos de almacenamento e os conxuntos de almacenamento admiten ampliación en liña; durante o proceso, as lectura e escritura continúan con normalidade e os datos antigos permáncen no seu lugar.

  Por exemplo, se na fase inicial se creou un conxunto de almacenamento `2+1` con 3 máquinas, ao engadir novas máquinas conforme medran os datos pódese montar directamente un novo conxunto cunha proporción máis eficiente, como `8+2`, e aumentar a súa ponderación para que os novos datos se redirixan automaticamente a el.

  Cando sexa preciso desactivar un conxunto antigo, redúcese a súa ponderación a 0 para que entre no estado `Draining` e deixe de aceptar novas escrituras; os datos existentes seguirán podendo lerse mentres estean vivos en polo menos `K` fragmentos. A migración automática de datos entre conxuntos aínda non está integrada no lado do servidor.

- Desacoplamento da consolidación en segundo plano e das consultas en liña:

  A fusión de datos e a recollida de lixo, que consumen moito disco, poden executar de forma asíncrona en máquinas independentes e de baixo custo, sen competir polos recursos de cálculo nin polo ancho de banda do disco das consultas en liña, o que garante unha latencia estable baixo alta concorrencia.

### Entorno de execución propio e hibernación de conexións

- Entorno de execución asíncrono e biblioteca de rede propios:

  A capa inferior baséase no entorno de execución propio [hio](https://atomgit.com/anydb/hio), que abrangue por completo a planificación asíncrona, a E/S de ficheiros e as pilas de rede TCP, UDP, TLS, HTTP e QUIC. En Linux, activa por defecto `io_uring` e é compatible automaticamente con `epoll`.

  Emprega unha arquitectura dunha soa folla por núcleo, na que cada folla de traballo está vinculada a un núcleo de CPU específico. Cada núcleo dispón do seu propio bucle de eventos e do seu propio conxunto de memoria, o que elimina a contención por bloqueos entre núcleos e os cambios de contexto nas rutas críticas.

  Nunha comparación realizada en 11 máquinas reais multiplataforma e 103 escenarios de referencia, ofrece unha aceleración media de ×1,4 fronte aos principais tempos de execución asíncronos de Rust.

- Un gran número de conexións inactivas case non consome memoria:

  Nas probas realizadas en Linux, 20.000 conexións TCP ociosas ocuparon só 311,2 KiB de memoria heap, o que equivale a 15 bytes por conexión.

  Cando a conexión permanece inactiva, o sistema libera a memoria caché de lectura/escritura e o contexto de execución, conservando só unha marca mínima para continuar escoitando a porta.

  Se unha conexión permanece inactiva durante moito tempo, o estado da sesión empaquétase de forma centralizada; a memoria física liberada organízase periodicamente e devólvese ao sistema operativo.

  En canto o cliente envía unha nova solicitude, o sistema reactiva a conexión e restaura o estado ao instante, sen que a aplicación note nada.

## Proba rápida

Inicia cunha soa orde de Docker unha instancia dun só nodo con volumes persistentes (substitúe a palabra clave pola túa contrasinal):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:6379:6379 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

O uso dos portos locais mapeados é o seguinte:

- `127.0.0.1:5432`: punto de entrada do protocolo PostgreSQL, compatible con `psql` e cos controladores estándar; por defecto, tanto o usuario como a base de datos son `anydb`.
- `127.0.0.1:6379`: punto de entrada do protocolo Valkey (compatible con clientes de Redis), autenticado mediante o número de recursos do inquilino e un token.
- `127.0.0.1:9000`: pasarela HTTP de almacenamento de obxectos compatible con S3, que activa por defecto a verificación de sinaturas SigV4.
- `127.0.0.1:9187`: punto de entrada para a xestión e supervisión; ofrece as sondas `/livez` e `/healthz`, as métricas `/metrics` e as interfaces de xestión.

Para obter máis información sobre o desenvolvemento local, as comprobacións de estado e a orquestración con Compose, consulta [Entorno de desenvolvemento](./deploy/dev.md); para a instalación de binarios en máquinas sen sistema operativo en produción e a creación de clústeres de alta dispoñibilidade, consulta [Clúster en liña](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` só se emprega para establecer a contrasinal predeterminada de PostgreSQL; as claves de acceso a S3 deben obterse mediante [Inicialización e xestión de credenciais](./deploy/init.md), e os recursos e tokens de Valkey deben activarse en PostgreSQL segundo [Activación e autorización de Valkey](./valkey/provision.md).

## Navegación da documentación

- [Visión xeral da arquitectura](./arch/overview.md): posicionamento por capas de toda a pila, goberno multitenante e mecanismos de integración intercapas no mesmo proceso.
- [Capa de almacenamento de obxectos](./arch/storage.md): compatibilidade co protocolo S3, código de borrado, compresión por niveis, ampliación en quente, enrutamento por consenso e escritura directa en disco bruto.
- [Capa de base de datos relacional](./arch/db.md): compatibilidade con PostgreSQL, motor de clave-valor para almacenamento orientado a obxectos, caché de dous niveis, computación sen estado e transaccións distribuídas.
- [Tempo de execución de funcións e servizos de extensión](./arch/runtime.md): tempo de execución de funcións `workerd` integrado, tarefas programadas distribuídas, correo electrónico, certificados e resolución de nomes de dominio.
- [Contorno de desenvolvemento](./deploy/dev.md): arranque rápido nun único nodo con Docker, verificación da persistencia, xestión de múltiples organizacións e orquestración con Compose.
- [Clúster en produción](./deploy/cluster.md): paquete de instalación binario para Linux e implementación con systemd, alta dispoñibilidade con tres nodos e clúster con separación de almacenamento e computación.
- [Inicialización e xestión de credenciais](./deploy/init.md): contrasinal para un único nodo, inicialización de todos os motores (PostgreSQL e claves de S3) e recuperación do administrador raíz.
- [División de funcións e tokens da capa de control](./deploy/control.md): división de funcións entre a base de datos e a interface HTTP, autorización nativa por roles e modelo unificado de tokens.
- [Activación e permisos de PostgreSQL](./pg/provision.md): xestión de múltiples organizacións e bases de datos, autorización de roles e extensións integradas.
- [Provisión e autorización de Valkey](./valkey/provision.md), incluíndo [conexión e lectura/escritura](./valkey/usage.md), [execución de scripts Lua](./valkey/lua.md), [réplicas de só lectura](./valkey/replica.md) e [consulta de uso](./valkey/metering.md).
- [Activación e implementación do almacenamento de obxectos](./storage/provision.md): conxuntos de almacenamento, claves de acceso, conexión de clientes, ampliación en liña e [Recuperación ante fallos](./storage/recovery.md).
- [Activación e implementación do tempo de execución de funcións](./fn/provision.md): publicación de funcións, invocación mediante activadores e vinculación dentro do proceso.
- [Referencia dos ficheiros de configuración](./deploy/config.md): explicación completa de `node.nt`, dos ficheiros `.nt` dos distintos roles opcionais e das variables de contorno.
- [Resolución de nomes de dominio](./dns/provision.md): zonas e rexistros autoritativos, así como xeración dinámica de rexistros de correo electrónico.
- [Automatización de certificados](./cert/provision.md): emisión e renovación automáticas mediante ACME, carga en quente e distribución a múltiples extremos.
- [Servizo de correo electrónico](./mail/provision.md): activación de dominios de correo, DKIM, reenvío de rutas e contas de envío.

## Compilación desde o código fonte

Se precisa reducir o tamaño do binario por rol ou participar no desenvolvemento do núcleo, pode clonar directamente o repositorio de código aberto `anydb` para compilalo (instale previamente a cadea de ferramentas de Rust e [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Obtener unha versión anclada de workerd independente (necesaria para resolver as dependencias do espazo de traballo da aplicación)
./sync.js

# Compilar o lado do servidor (anydbd) e a ferramenta de liña de comandos (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

A compilación predeterminada inclúe PostgreSQL, Valkey, S3, almacenamento de obxectos, clave-valor distribuído, consenso, tarefas programadas, resolución de dominios e capacidade de correo, e só depende da cadea de ferramentas de Rust. Se se desexa incluir tamén o tempo de execución de funcións sen servidor (`workerd`), instálase Bazel e actívase a funcionalidade `worker_workerd`.

Exemplos de compilación independente por combinación de rols:

```sh
# Compilar só a base de almacenamento (obxectos, chave-valor, consenso e compactación)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Compilar só o gateway PostgreSQL e S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Se desexa participar no desenvolvemento e executar a suite de probas, execute `./init.sh` para instalar os scripts compartidos de desenvolvemento e, a continuación, `./test.sh`; antes da compilación tamén pode comprobar previamente o directorio do espazo de traballo con `./sync.js --dry-run`. Para obter máis información sobre a validación do espazo de traballo, as probas por módulos e as compilacións sen conexión, consulte [Compilación e probas nun único repositorio](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repositorios relacionados e lecturas complementarias

- [Imaxe oficial de Docker Hub](https://hub.docker.com/r/anydb/anydb): imaxes preconstruídas para as dúas arquitecturas Linux AMD64 e ARM64.
- [Orquestración de contedores e entorno de desenvolvemento dun só clic](https://github.com/anydb-run/docker): orquestración de desenvolvemento para unha soa máquina e para dous repositorios, entorno de referencia con PostgreSQL nativo e consola web.
- [Conxunto de probas de compatibilidade](https://atomgit.com/anydb/compat): validación da compatibilidade con controladores reais e aplicacións de código aberto.
- [Espazo de traballo para avaliación de rendemento](https://atomgit.com/anydb/bench): probas de referencia con YCSB, TPC-H e cargas de traballo mixtas de almacenamento de obxectos.
