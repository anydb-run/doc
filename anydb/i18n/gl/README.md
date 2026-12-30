<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Preme para probar a base de datos distribuída AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

Na era da intelixencia artificial, os principais usuarios das bases de datos están a pasar dos seres humanos aos axentes.

Un diálogo, unha tarefa, unha xeración de aplicación: as bases de datos críñanse en calquera momento e lugar, en crecemento constante.

Este novo modelo de bases de datos illimitadas rompe directamente coas arquitecturas tradicionais de bases de datos:

- Un volume inxestionable de micro-bases de datos:

  As bases de datos tradicionais asignan procesos, memoria compartida e piscinas de conexións por instancia; aínda en ocioso consumen grandes cantidades de memoria.

  Ante micro-bases de datos illimitadas que se crean ao instante e permanecen en letarxía longo tempo, nin o hardware nin a factura dan pé.

- Complexidade elevada de operacións e mantemento:

  Co abaratar constante dos custos de desenvolvemento, «facer un sitio web cunha frase» vira en algo habitual.

  Configurar entornos e chaves para os axentes convértese nun novo custo de mantemento.

  Bases de datos, almacenamento de obxectos, dominios, certificados, correo e tarefas programadas, e moito máis.

  Varios servizos funcionan por separado, cun custo elevado de mantemento.

- Escalabilidade limitada:

  O tipo de solución representado por [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) baséase en SQLite e en almacenamento de obxectos; aínda que arranca lixeiro, a capacidade máxima dunha base de datos individual é de só 10 GB e as escrituras están limitadas á serialización dun punto único.

  Cando calquera aplicación creada ao chispe experimenta unha explosión de tráfico ou un crecemento súbito de datos, choca rápido coas limitacións arquitectónicas de capacidade e capacidade de proceso.

Un novo tempo require unha nova arquitectura.

AnyDB naceu para iso, construído desde cero con Rust.

## Arquitectura técnica

AnyDB = almacenamento de obxectos + base de datos + tempo de execución de funcións sen servidor + tarefas programadas + servidor de correo + solicitude automática de certificados + resolución de dominios + …

### Capa de almacenamento de obxectos

A capa de almacenamento de obxectos é a base de persistencia de todo o sistema. Emprega un deseño de nodos equivalentes e establece consenso sen depender de servizos externos; almacena datos mediante codificación de borrado e compresión transparente por capas, e admite ampliación en quente e en liña sen cortar o servizo.

#### Compatibilidade co protocolo S3

- Interface estándar listo para usar:

  Compatible nativamente co protocolo S3 cara ao exterior, con auténtica de sinatura, carga en fragmentos, control de versións, cifrado no lado do servidor, políticas de acceso, configuración de CORS e limpeza automática por ciclo de vida.

  Os clientes e ferramentas S3 existentes en calquera linguaxe poden conectarse directamente sen modificacións.

- Optimización unificada para obxectos grandes e pequenos:

  Os obxectos pequenos agrépanse automaticamente antes da escritura para evitar que un volume masivo de ficheiros pequenos desborde o índice; os obxectos grandes usan lectura e escritura en fluxo, sen gardar o ficheiro completo en memoria.

  Os cubos de almacenamento e os metadatos dos obxectos reutilizan a capa de chave-valor distribuída; os bloques de datos reais caen directamente na capa de almacenamento de obxectos.

#### Almacenamento con codificación de borrado

- Configuración flexible segundo a escala do clúster:

  A codificación de borrado divide un conxunto de datos en `K` bloques de datos e calcula `M` bloques de verificación, un total de `K+M` fragmentos distribuídos en distintos nodos ou discos duros.

  Sexa cal bloque danado, sexa de datos ou de verificación, mentres o número de bloques danados á vez non exceda `M`, calquera `K` fragmentos restantes chegan para reconstruír completamente os datos orixinais.

  Por exemplo, `2+1` dá un total de 3 fragmentos; se falla calquera 1, os 2 restantes chegan para recuperar. `4+2` dá 6 fragmentos; mesmo con 2 de calquera tipo danados á vez, a recuperación é completa.

  Nun único nodo, a escritura directa é o valor predeterminado (`1+0`), sen redundancia adicional.

  Cantos máis nodos teña o clúster, máis se reparten os bloques de verificación sobre os bloques de datos, e menor é o custo de almacenamento útil por unidade.

  Un pequeno clúster de 3 nodos pode usar `2+1`, só precisa 1,5 veces o espazo e aforra 50% de discos comparado con tres réplicas; con 6 ou máis discos pode usar `4+2`, aguantando 2 discos en fallo á vez cunha relación similar de 1,5; grandes clústers con 10 ou máis discos poden usar `8+2` ou `16+4`, con só 1,25 veces o espazo, aforrando máis do 58% de discos fronte a tres réplicas.

- Salto de discos lentos e lectura concurrente:

  O sistema monitoriza en tempo real a saúde de cada disco duro e omite automaticamente os discos lentos ou en fallo.

  Na lectura, varios discos se consultan en paralelo; en tan pronto se completan `K` fragmentos, reconstrúese o dato completo sen que un disco lento frena a resposta global.

- Autorreparación en segundo plano e cesión automática:

  En segundo plano, faise unha inspección periódica para reparar fragmentos de datos danados ou perdidos.

  Ao detectar actividade intensa de lectura e escritura en produción, as tarefas de autorreparación reducen automaticamente o seu ritmo para non robar ancho de banda á carga de traballo.

#### Compresión transparente por capas

- Compresión por niveis de actividade (datos quentes e fríos):

  A capa inferior integra `mzstd` (Zstandard) e LZ4, implementados íntegramente en Rust.

  Os datos quentes usan compresión ultrarrápida para manter a latencia baixa; os datos templados e fríos usan `mzstd` con alta taxa de compresión e comparten dicionarios; para datos habituais como rexistros de base de datos, JSON, rexistros e texto, xeralmente aforránsense un 50% a un 75% adicional de espazo.

- Omite automaticamente datos non comprimibles:

  Recoñece automaticamente formatos xa comprimidos como JPEG, PNG, WebP, MP4, GZIP, así como datos cifrados de alta entropía; se non se pode comprimir, gárdao tal cal no disco sen desperdiciar CPU; cando o beneficio da compresión é mínimo, tamén se garda o texto orixinal.

- Redución adicional de custos:

  Combinando codificación de borrado con compresión transparente, fronte a un esquema tradicional de tres réplicas sen compresión, o consumo de disco para texto común e datos estruturados xeralmente redúcese a un cuarto ou un oitavo do orixinal.

#### Ampliación en quente en liña e retiro elegante

- Actualización en liña de novas piscinas (por exemplo, de `2+1` a `8+2`):

  A configuración `K+M` das piscinas de almacenamento existentes queda fixada no disco; a ampliación non require borrar os discos antigos nin recalcular os datos.

  Ao ampliar o clúster desde unha escala reducida, bástaa con engadir novos nodos cunha proporción máis ampla e aforadora de espazo (como `8+2`); o sistema verifica que todos os novos nodos están en liña, que o número de discos coincide e que non hai conflitos de enderezo, e defállese atomicamente, sen cortar o servizo en ningún momento.

  Cada nodo monitoriza en segundo plano os cambios na topoloxía do clúster; ao engadir, eliminar ou cambiar o enderezo dun nodo, as conexións actualízanse en quente automaticamente, sen necesidade de reiniciar o servizo.

- Dirixir novos datos por peso:

  Cada piscina permite axustar o peso de escritura independentemente. Ao activar unha nova piscina, súbese o seu peso e os novos datos fluen automaticamente cara a ela, aforrando espazo, mentres que os datos antigos quedan na súa piscina orixinal e lense con normalidade.

- Esgotamento con limitación de velocidade e retiro seguro de piscinas antigas:

  Para retirar unha antiga piscina `2+1` ou eliminar nodos obsoletos, ponse o peso da piscina antiga a 0 para pasar ao estado de esgotamento.

  En segundo plano, os datos antigos migran cara á nova piscina cun límite de velocidade; adóitanse a continuidade e a comprobación de contido, e o índice transfírese antes de eliminar os datos antigos; se hai escrituras concurrentes, o proceso cédellles o paso automaticamente, e unha vez rematada a migración, pódese retirar a piscina antiga ou liberar os nodos con seguranza.

#### Protocolo de consenso e enrutamento consistente

- Consenso con testemuños QuePaxa:

  Baseado no [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) desenvolvido internamente, xestiona a membresía do clúster, a asignación de fragmentos e o cambio de principal a respaldo, sen depender dun clúster de metadatos independente.

  En condicións normais, unha soa ida e volta de rede é suficiente para confirmar a escritura; ante oscilacións de rede ou fallos de nodos, o sistema convege automaticamente cun cambio, evitando a fisura cerebral (split-brain).

- Enrutamento consistente MementoHash:

  Baseado en [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), mapea uniformemente os fragmentos aos nodos sen necesidade de manter un anel pesado de nodos virtuais.

  Ao engadir ou retirar un nodo, só se migrate esa pequena parte de datos afectada, evitando unha migración global durante a ampliación.

#### Directorio local e escritura directa en disco desubrío en Linux

Para desenvolvemento e despliegues lixeiros, le e escribe directamente dun directorio local, listo para usar desde o inicio.

Os clústeres de produción de Linux poden acceder directamente a discos duros sen particionar, omitindo o sistema de arquivos para reducir sobrecargas adicionais.

### Capa de base de datos relacional

Sobre a capa de almacenamento de obxectos, constrúese unha base de datos relacional distribuída compatible de forma nativa con PostgreSQL, que combina un perfil lixeiro para un único nodo coa capacidade de escalar horizontalmente.

#### Compatibilidade con PostgreSQL

- Compatibilidade nativa con protocolos e ecosistema:

  Compatibilidade directa co protocolo de liña de PostgreSQL; pode conectarse sen problemas mediante `psql` e os controladores xa existentes para diversos linguaxes, sen necesidade de modificar o código de negocio.

  Admite transaccións completas, optimización de consultas, modificacións en liña de táboas e replicación lóxica; ademais de funcionar como base de datos principal independente, tamén pode subscribirse a fluxos de replicación lóxica de PostgreSQL existentes para copias de seguridade, distribución de consultas de só lectura ou migracións sen interrupcións.

- Engadidos integrados listos para usar:

  Reescribimos en Rust os seguintes engadidos de PostgreSQL de uso habitual e incorporámoos directamente ao motor, sen necesidade de instalar bibliotecas dinámicas externas; abonda con executar `CREATE EXTENSION` para activalos:

  - [pgvector](https://github.com/pgvector/pgvector): almacenamento de vectores e recuperación por semellanza, destinado á memoria dos axentes intelixentes e á busca semántica.
  - [pg_cron](https://github.com/citusdata/pg_cron): tarefas programadas integradas na base de datos que executan SQL periodicamente mediante a sintaxe estándar de Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): coincidencia aproximada de textos e recuperación por semellanza baseadas en trigramas.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): funcións habituais de cifrado e descifrado, como hash, cifrado e resumos criptográficos.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): xeración de UUID globais únicos en varios formatos estándar.
  - [citext](https://www.postgresql.org/docs/current/citext.html): tipo de cadea que ignora maiúsculas e minúsculas, empregado habitualmente para enderezos de correo electrónico e nomes de usuario.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): eliminación dos acentos de caracteres multilingües para facilitar unha busca unificada.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): cálculo da distancia de edición entre cadeas e do seu grao de semellanza fonética.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): almacenamento de conxuntos lixeiros de pares chave-valor nunha única columna.

  Ademais, o motor admite de forma nativa a busca de texto completo en chinés e en varios idiomas, e tamén ofrece unha capa de compatibilidade para extensións nativas en C, coa posibilidade de cargar engadidos externos de PostgreSQL segundo as necesidades.

#### Motor clave-valor construído sobre almacenamento de obxectos

- Motor distribuído orientado ao almacenamento de obxectos (véxase [SlateDB](https://github.com/slatedb/slatedb)):

  As bases de datos tradicionais escriben as táboas e os índices directamente nun conxunto de ficheiros locais, polo que están limitadas pola capacidade dun único nodo e polo número de descritores de ficheiros.

  AnyDB baséase na proposta de [SlateDB](https://github.com/slatedb/slatedb) e constrúe directamente un motor LSM distribuído sobre a capa de almacenamento de obxectos: as escrituras redúcense primeiro a un rexistro de preescritura e, tras persistirense en disco, xeran ficheiros de datos ordenados inmutables e listas de versións, que se almacenan integramente na capa de almacenamento de obxectos.

  En comparación coas bases de datos distribuídas tradicionais con tres réplicas —que almacenan tres copias dos datos e cada unha delas fai a fusión de forma independente—, o almacenamento directo na capa de obxectos herda de maneira natural as vantaxes da codificación de borrado de erros e da compresión transparente, reduce o espazo en disco en máis da metade e elimina o desperdicio adicional de escrituras e potencia de cálculo provocado pola fusión redundante de múltiples réplicas.

  A fusión de ficheiros de datos e a recollida de lixo en segundo plano só se executan unha vez; ademais, poden delegarse no proceso independente `anydb-compactd`, implantado en máquinas económicas, para que se complete de forma asíncrona sen ocupar a CPU nin o ancho de banda do disco das consultas en liña.

- Integración do almacenamento de obxectos co motor da base de datos para eliminar a sobrecarga das chamadas remotas:

  As solucións habituais do mercado que combinan unha base de datos cun almacenamento de obxectos en nube deben recorrer a chamadas HTTPS a un servizo S3 externo cada vez que se persiste un rexistro ou se recuperan datos fríos; a resolución de dominio, o acordo de cifrado, a autenticación por sinatura e o reenvío polo gateway fan que unha única solicitude adoite tardar entre 10 e 50 milisegundos, cunha cola longa que xeralmente alcanza 50 a 150 milisegundos ou máis, e as escrituras de alta frecuencia xeran tamén custos considerables polas chamadas á API.

  AnyDB integra o almacenamento de obxectos e o motor da base de datos nun único sistema, eliminando por completo a ruta do gateway externo de S3:

  Nun único nodo ou nun nodo que combine almacenamento e computación, o motor da base de datos chama directamente á capa de almacenamento de obxectos dentro do mesmo proceso, sen sobrecarga de serialización de rede e utilizando directamente as operacións de lectura e escritura NVMe locais; cada ida e volta adoita durar entre 0,1 e 0,5 milisegundos.

  Nun clúster de varios nodos, mesmo cando as lecturas e escrituras se realizan entre máquinas diferentes, os nodos comunicanse mediante conexións binarias persistentes e lixeiras QUIC (na intranet, por defecto, a transmisión directa sen cifrado complementada con verificación CRC32C; ao atravesar a internet pública, actívase opcionalmente a autenticación mediante cifrado TLS bidireccional), polo que unha ida e volta na rede local adoita durar entre 0,5 e 2 milisegundos.

  Segundo unha estimación global, fronte a unha arquitectura que emprega un almacenamento de obxectos en nube externo, AnyDB adoita reducir entre 10 e 50 veces a latencia nos dous trazados principais —persistencia síncrona de rexistros de transaccións e recuperación de datos fríos—, pasando de decenas de milisegundos a menos dun milisegundo ou a entre 1 e 2 milisegundos; ao mesmo tempo, elimina por completo os custos por solicitude do almacenamento de obxectos externo.

  Nas probas de referencia YCSB realizadas nunha máquina de 8 núcleos, a latencia mediana das consultas puntuais SQL de extremo a extremo foi de uns 0,13 milisegundos, mentres que a mediana baixo cargas mixtas de lectura e escritura foi de uns 0,86 milisegundos; a resposta xeral achégase ao nivel dunha base de datos local.

#### Caché híbrido de dous niveis e lectura en frío sob demanda

- Caché híbrido de dous niveis con memoria e disco local (véxase [foyer](https://github.com/foyer-rs/foyer)):

  Para combinar o baixo custo e a capacidade ilimitada do almacenamento de obxectos coa baixa latencia dunha base de datos local, o motor implementa, seguindo a proposta de [foyer](https://github.com/foyer-rs/foyer), un caché híbrido de dous niveis sen bloqueos por núcleo.

  O primeiro nivel emprega un caché `S3-FIFO` en memoria, mentres que o segundo utiliza un caché local baseado nunha partición NVMe; ademais, un filtro de frecuencia permite almacenar en disco unicamente os bloques de datos de acceso repetido, evitando que escaneos ocasionais de táboas grandes esgoten o caché quente.

  As solicitudes concurrentes para recuperar o mesmo bloque de datos tamén se fusionan e eliminan automaticamente, evitando que a invalidación de datos populares provoque un colapso do caché.

- Lectura en frío granular e sob demanda:

  Cando unha consulta en frío non atopa os datos no caché, non é necesario descargar o ficheiro de datos completo.

  As consultas puntuais descargan con precisión o intervalo correspondente a un bloque de datos predeterminado de 16 KB (axustable entre 4 KB e 64 KB); ao ler por primeira vez o final dun ficheiro frío, descárganse de maneira combinada 64 KB para recuperar tanto o índice como o filtro.

  O escaneo de rango fusiona automaticamente os bloques adxacentes en lecturas continuas de ata 1 MB, equilibrando a latencia de arranque en frío e o rendemento de lectura secuencial.

#### Computación sen estado e garantía de persistencia

- A capa de computación é sen estado, polo que se pode ampliar ou reducir en calquera momento sen carga adicional en caso de caídas:

  A pasarela SQL, encargada de establecer conexións e executar consultas, é totalmente sen estado e non almacena localmente ningún dato persistente; poden engadirse ou eliminarse nós en calquera momento en función do tráfico.

  Os nós de computación clave-valor que xestionan as lecturas e escrituras das fragmentacións tampouco dependen do disco local para gardar os datos de autoridade: os búferes de escritura en memoria e as cachés de dous niveis son unicamente capas de aceleración que se poden descartar en calquera momento; os nós só prestan servizo ás fragmentacións mediante dereitos exclusivos con alugueiro.

  Se calquera nó de computación sofre un corte inesperado de enerxía, é eliminado ou se desconecta directamente, non é necesaria intervención manual nin copiar o disco local.

  Cando expira o alugueiro do nó antigo (por defecto, 15 segundos, configurábel segundo as necesidades) ou cando este finaliza activamente a transferencia, os demais nós do clúster asumen automaticamente a fragmentación: primeiro incrementan atomicamente o número de era na capa de almacenamento de obxectos para establecer unha barreira e rexeitar directamente as posibles escrituras atrasadas residuais do nó antigo, evitando así a división do clúster; despois, leen da lista máis recente no almacenamento de obxectos e reproducen os rexistros aínda non gravados no disco, recuperando rapidamente o servizo.

- Garantía de persistencia (zero perdas nas transaccións xa confirmadas):

  Todas as confirmacións de transaccións na base de datos relacional —sean dunha soa fragmentación ou entre varias fragmentacións— deben seguir obrigatoriamente a vía de confirmación grupal sincrónica: os rexistros de escritura previa de varias transaccións concurrentes agrúpanse en lotes e non se responde ao cliente cunha confirmación de éxito ata que se complete a gravación persistente na capa de almacenamento de obxectos e se receba a correspondente confirmación.

  Nun clúster con varios nós, os rexistros grávanse de forma redundante en varias máquinas a través da capa subxacente; mentres o cliente reciba un `COMMIT` exitoso, os datos xa confirmados nunca se perderán (zero perdas de datos), incluso se o nó de computación queda sen enerxía ao milisegundo seguinte, mentres que as transaccións non confirmadas revócanse automaticamente tras a recuperación ante fallos.

  O motor subxacente de clave-valor tamén conserva un modo opcional de gravación por lotes asíncrona, dispoñible para os escenarios de caché que poidan tolerar perdas de datos durante intervalos moi curtos e busquen un rendemento máximo; pola contra, as transaccións SQL estándar garanten por defecto unha gravación sincrónica estrita.

#### Implementación de transaccións distribuídas

- Sen sincronización central e con instantáneas multiversión:

  AnyDB non depende dun servidor central independente de sincronización temporal, o que evita o cuello de botella dun único punto central e os desprazamentos adicionais necesarios para obter marcas temporais entre nós.

  Cada nó xera marcas temporais de versión globalmente monotónicas crecentes mediante un reloxo lóxico híbrido (HLC); todos os datos almacénanse en múltiples versións segundo a clave e a marca temporal, e as solicitudes de lectura acceden directamente á versión de instantánea correspondente, sen que as lecturas e as escrituras se bloqueen mutuamente.

- Búfer local de escrituras e puntos de gardado lixeiros:

  As modificacións efectuadas durante a execución dunha transacción almacénanse primeiro nunha capa de superposición local, sen contaminar o almacenamento subxacente ata a confirmación.

  Os `SAVEPOINT` anidados e as revogacións locais desfán unicamente as modificacións de claves propias deseha subtransacción; o sobrecosto é proporcional ao volume de cambios da subtransacción, polo que resultan axeitados para lóxicas de negocio complexas e xestión de excepcións.

- Vía rápida sen coordinación para unha soa fragmentación:

  A inmensa maioría das transaccións dunha soa base de datos ou dunha soa fragmentación non requiren iniciar un complexo proceso de confirmación en dúas fases.

  Cando todas as modificacións dunha confirmación pertencen á mesma fragmentación, o motor comprueba en serie os conflitos de escritura e as condicións previas dentro desa fragmentación; mediante unha única gravación sincrónica do rexistro de confirmación, o cambio faise efectivo de forma atómica, sen rexistros adicionais do estado da transacción nin sobrecarga de coordinación entre nós.

- Confirmación en dúas fases segundo as necesidades entre fragmentacións:

  Cando unha transacción modifica simultaneamente varias fragmentacións, ascende automaticamente a unha confirmación en dúas fases que utiliza a clave primaria como único punto de confirmación atómica:

  Primeira fase (preparación): escríbense simultaneamente en todas as fragmentacións participantes bloqueos de intención persistentes —que rexistran a posición da clave primaria e o tempo de expiración— e rexistros pendentes, e grávanse de forma sincrónica no disco; se calquera fragmentación detecta un conflito, interrumpe inmediatamente o proceso e elimina os bloqueos de intención.

  Segunda fase (confirmación atómica da clave primaria): escríbese o estado confirmado e a marca temporal da confirmación na fragmentación que contén a clave primaria, e grávanse de forma sincrónica no disco. Unha vez completada con éxito esta etapa, a transacción distribuída completa considérase efectiva de forma atómica; mesmo se o nó de coordinación falla nese momento, as solicitudes posteriores que atopen bloqueos de intención residuais consultarán automaticamente o estado da clave primaria para completar a confirmación ou eliminar os bloqueos caducados.

  Terceira fase (efectivización nas fragmentacións secundarias): convértense simultaneamente os bloqueos de intención das demais fragmentacións participantes en versións de datos definitivas e elimínanse os rexistros de bloqueo.

- Niveis de illamento completos e bloqueos pesimistas de filas:

  Compatibilidade nativa cos niveis estándar de PostgreSQL `READ COMMITTED` (por defecto, cada instrución le a instantánea máis recente de datos xa confirmados), `REPEATABLE READ` (illamento por instantánea a nivel de transacción) e `SERIALIZABLE` distribuído (na confirmación compróbase o conxunto de lecturas e a era dos predicados para evitar desviacións nas escrituras).

  Admítease tamén a sinxeleza pesimista de filas mediante `SELECT ... FOR UPDATE` e `FOR SHARE`; as actualizacións de filas con alta contención encádeanse directamente para obter o bloqueo, evitando ciclos inútiles de reintento optimista.

#### Bases de datos e táboas ilimitadas

N PostgreSQL nativo, crear cada base de datos ou táboa implica xerar un novo directorio no sistema de ficheiros, varios ficheiros físicos e copiar os catálogos do sistema, o que ocupa varios MB de disco, unha cantidade considerable de memoria residente e descritores de ficheiros; ao chegar a decenas de miles, estes recursos acaban sobrecargando o nó.

En AnyDB, cada organización, base de datos e táboa son unicamente prefixos lixeiros numerados dentro dun espazo de claves unificado e ordenado; todos os datos das filas, os índices e os catálogos do sistema almacénanse mediante unha codificación uniforme de clave-valor.

Crear bases de datos e táboas non xera ficheiros físicos, nin asigna procesos independentes nin conxuntos de memoria fixos: crear unha organización ou base de datos baleira só engade arredor de 1 KB de metadatos ao disco; crear unha táboa baleira só engade uns centos de bytes de metadatos da estrutura da táboa.

Os metadatos e os bloques de datos cárgananse segundo as necesidades durante a execución e elimínanse automaticamente cando quedan ociosos. Mesmo se no clúster hai millóns de bases de datos e táboas creadas por axentes intelixentes que permanecen inactivas durante moito tempo, o consumo de memoria é practicamente nulo cando non hai solicitudes e a resposta é inmediata cando as hai; cando a carga de negocio aumenta bruscamente, o mesmo mecanismo subxacente de fragmentación amplía automaticamente a capacidade de forma horizontal.

#### Planificación a longo prazo

Posteriormente, ampliarase a mesma base para dar soporte aos protocolos de Valkey, MariaDB e Oracle.

Isto non consiste simplemente en introducir varias bases de datos no mesmo proceso, senón que se basea nun deseño subxacente desacoplado:

- Desacoplamento entre protocolos e execución do almacenamento:

  O almacenamento de obxectos, a capa de clave-valor para transaccións distribuídas, os índices, a busca de texto completo, así como os plans de consulta SQL xerais e os executores, están todos desacoplados dos protocolos de rede concretos de cada base de datos.

  Para incorporar un novo protocolo de base de datos, só é necesario implementar a adaptación correspondente ao protocolo de rede e ao dialecto sintáctico, reutilizando directamente o núcleo de almacenamento e execución xa validado.

- Illamento unificado multinquilino e do espazo de claves:

  A escucha de rede, o illamento entre organizacións, a verificación de permisos e a medición do consumo en tempo real abstraéronse desde o deseño segundo o tipo de motor; os distintos protocolos almacenan os datos con prefixos independentes do espazo de claves, sen interferir entre si.

  No futuro, ao habilitar varios protocolos de bases de datos, seguirá sendo necesario manter unicamente un único clúster de almacenamento e un único sistema de operacións e mantemento, sen ter que implantar nin realizar copias de seguridade por separado para cada base de datos.

### Capa de tempo de execución de funcións sen servidor

Intégrase o motor de código aberto de Cloudflare [workerd](https://github.com/cloudflare/workerd) como tempo de execución de funcións sen servidor, permitindo executar directamente código JavaScript e WebAssembly e facilitando que os axentes intelixentes e os desenvolventes desplieguen a lóxica de negocio xunto aos datos.

- Conexión directa desde o mesmo proceso á base de datos, ao almacenamento de obxectos e ao correo:

  As funcións execútanse dentro do mesmo ecosistema de servizos de AnyDB e, mediante vinculacións integradas, poden acceder directamente á base de datos da súa organización (en modo de lectura ou lectura-escritura), aos contenedores de almacenamento de obxectos e á capacidade de envío de correo.

  O código de negocio xa non precisa compilar cadeas de conexión externas nin unha chea de claves de interfaces de terceiros, e tamén se elimina a latencia adicional causada polos gateways de redes externas.

  Oférece tamén xestión de claves de cifrado, solicitudes estándar mediante `fetch` e control das políticas de rede de saída.

- Publicación atómica e activación de eventos mediante transaccións:

  Os paquetes de código publícanse e cámbianse de forma atómica mediante listas de versións; durante o despregamento, sincronízanse automaticamente as configuracións asociadas de tarefas programadas.

  Inclúese un mecanismo integrado de activación de eventos baseado nunha caixa de saída de transaccións da base de datos: ao mesmo tempo que o negocio escribe na base de datos, rexístrase o evento a activar dentro da mesma transacción, garantindo unha consistencia estrita entre a confirmación dos datos e a activación da función; se o envío falla, reinténtase automaticamente mediante retroceso exponencial.

- Illamento multinquilino e salvaguardas de recursos:

  Execútase nun arenero illado de V8; controla por núcleo o número de instancias concurrentes e impón límites á memoria por instancia (64 MB por defecto) e ao tempo máximo de execución por chamada (30 segundos por defecto), para evitar que os scripts anómalos colapsen o nodo.

### Capa de tarefas programadas

Capa de axenda unificada construída sobre unha base distribuída de clave-valor; un único motor abarca tanto as tarefas periódicas da base de datos como a activación programada de funcións sen servidor, sen necesidade de implantar por separado un sistema de axenda externo.

- Compatibilidade con `pg_cron` e axenda entre servizos:

  Ofrece compatibilidade nativa con `pg_cron` 1.6 dentro da base de datos; mediante SQL estándar pódense xestionar tarefas periódicas e programadas dunha soa vez, así como consultar o historial de execucións.

  O mesmo motor de axenda tamén pode activar directamente funcións sen servidor ou fluxos de eventos segundo un horario, o que resulta axeitado para a limpeza periódica de datos, a xeración programada de informes e a activación puntual de axentes intelixentes.

- Prevención distribuída de duplicados e autorreparación ante fallos:

  O estado da axenda persiste en fragmentos distribuídos de clave-valor e, combinando vallas de época dos fragmentos con contratos de tarefas (30 segundos por defecto), as execucións son asumidas por un nodo responsable.

  Cada tarefa caducada só pode ser asumida unha vez polo nodo principal lexítimo no mesmo instante; se o nodo de execución cae a medio proceso, o contrato expira e outro nodo asume automaticamente a tarefa, sen omitir execucións nin repetilas.

- Activación orientada a eventos e control de concorrencia:

  O bucle de axenda entra en repouso e reanúdase con precisión segundo a data de caducación máis próxima; responde de inmediato cando se engaden novas tarefas ou cambian os fragmentos, evitando o consumo de CPU causado por sondeos baleiros frecuentes. Ao mesmo tempo, limita a concorrencia máxima por máquina para impedir que as activacións concentradas colapsen os servizos posteriores.

### Correo electrónico, certificados e resolución de dominios

Orientado a escenarios de «publicar un sitio web completo cunha soa orde», actívase baixo demanda para completar a infraestrutura de rede e comunicación habitual no backend dun sitio web, compartindo o mesmo almacenamento e o mesmo sistema de permisos multitenante:

- Servizo de correo electrónico: actívase baixo demanda a recepción e o envío de mensaxes, e permite integrarse con funcións sen servidor para procesar correos.
- Solicitude automatizada de certificados: centraliza a validación, o almacenamento e a distribución de certificados TLS de dominios, simplificando a xestión de HTTPS en múltiples dominios.
- Resolución autoritativa de dominios: inclúe un servizo integrado de resolución autoritativa mediante UDP/TCP que, combinado coa base de datos e o almacenamento de obxectos, permite aloxar sitios web nunha única plataforma.

### Capa de goberno multitenante

Un mecanismo unificado multitenante percorre todos os protocolos, permitindo que numerosas organizacións compartan de maneira segura o mesmo clúster.

- Illamento lixeiro:

  Separa os espazos de datos e os permisos por organización e base de datos; as organizacións inactivas case non consumen fíos nin memoria residentes.

- Límites de tempo e contornas:

  Admite límites de tempo a catro niveis —organización, base de datos, rol e sesión— e aplica de maneira unificada as contornas de recursos de PostgreSQL e S3.

- Medición en tempo real:

  Calcula continuamente o consumo de procesamento, lectura, escritura e almacenamento por organización, facilitando a integración directa coa facturación e a distribución de custos.

### Como se integran as distintas capas

A estratificación non implica múltiples microservizos reenviando solicitudes entre si. AnyDB integra todas as capacidades nun único conxunto mediante dous mecanismos.

- Conexión directa no mesmo proceso e cambio transparente entre nodos:

  Nunha implantación nunha soa máquina, as capas chaman directamente entre si dentro do mesmo proceso, sen sobrecarga de serialización de rede.

  Ao distribuír o sistema en varias máquinas, a mesma interface cambia automaticamente a chamadas de rede QUIC entre nodos (sen cifrado por defecto na rede interna + CRC32C para reducir a sobrecarga; con autenticación mediante TLS bidireccional ao atravesar Internet), mentres a lóxica de nivel superior permanece inalterada.

- Recorte baixo demanda e orquestración de roles mediante un directorio:

  O lado do servidor permite recortar módulos durante a compilación; en tempo de execución, só cómpre colocar o ficheiro `.nt` correspondente no directorio de configuración para determinar o rol local.

  Coa mesma imaxe pódese iniciar un nodo único con todas as capacidades ou dividir o sistema en nodos de almacenamento puro, nodos testemuña de consenso, nodos de consolidación en segundo plano ou pasarelas de protocolo sen estado.

## Vantaxes da arquitectura

### Microbases de datos de alta densidade e baixísimo consumo en repouso

- Ruido de fondo extremadamente baixo por núcleo:

  A capa inferior baséase no tempo de execución monofío por núcleo desenvolvido internamente [hio](https://atomgit.com/anydb/hio); a memoria residente por núcleo é inferior a 64 KB e a axenda interna non utiliza bloqueos.

  Nunha comparación realizada en 11 máquinas reais multiplataforma e 103 escenarios de referencia, ofrece unha aceleración media de ×1,4 fronte aos principais tempos de execución asíncronos de Rust.

- Un gran número de conexións inactivas case non consome memoria:

  En probas reais con Linux, 20.000 conexións TCP inactivas ocuparon só 311,2 KiB de memoria heap, o que equivale a 15 bytes por conexión (véxase [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  As sesións inactivas durante períodos prolongados deshidrátanse e entran automaticamente en repouso, devolvendo a memoria física ociosa ao sistema operativo.

- As microbases de datos inactivas non deixan procesos residentes:

  As organizacións e as bases de datos illanse lixeiramente dentro do mesmo espazo de claves; non se asignan procesos independentes nin conxuntos de memoria fixos ás bases de datos inactivas, polo que unha soa máquina pode albergar un gran número delas en repouso.

### Redución significativa dos custos de almacenamento

- Código de borrado de erros combinado con compresión transparente:

  O código de borrado de erros xa aforra entre un 50 % e máis dun 58 % do espazo en disco fronte ás tres réplicas tradicionais; ao engadir a compresión transparente en capas de `mzstd` e LZ4, o espazo real ocupado por datos estruturados e de texto pode reducirse a entre unha cuarta e unha oitava parte do que requiren as tres réplicas tradicionais sen comprimir.

- Eliminación das facturas de almacenamento de obxectos externo:

  Os datos almacénanse directamente nos discos propios, eliminando as taxas de solicitude e de saída de rede do almacenamento de obxectos en nube adquirido externamente.

### Superación dos límites dunha única base de datos e escalado horizontal sen interrupcións

- Inicio extremadamente lixeiro, sen migracións ante crecementos masivos:

  A diferenza das solucións baseadas nunha única base de datos limitada a 10 GB e cun único punto de escritura, a capa inferior de AnyDB está deseñada de maneira nativa arredor dun almacenamento distribuído por fragmentos.

  As microbases de datos creadas facilmente escálense automaticamente entre fragmentos e nodos cando o tráfico aumenta bruscamente, sen necesidade de interromper o servizo para dividilas nin de migralas entre motores.

- Desacoplamento da consolidación en segundo plano e das consultas en liña:

  A consolidación e a recuperación de datos intensivas en disco poden executarse en máquinas independentes e de baixo custo, garantindo unha latencia estable nas consultas mesmo baixo alta concorrencia.

### Unha única base abrangue toda a pila e reduce os custos operativos

- Adeus á combinación de múltiples servizos externos:

  Unha única imaxe alberga de maneira unificada a base de datos —incluíndo buscas vectoriais e de texto completo—, o almacenamento de obxectos S3 e, activados baixo demanda, a resolución de dominios, a solicitude automatizada de certificados, o correo electrónico, as tarefas programadas e o tempo de execución de funcións sen servidor.

  Xa non é necesario configurar repetidamente claves entre máis dunha ducia de servizos en nube; para cada organización pódense centralizar as autorizacións, os límites e a recuperación cunha soa acción.

- Protección nativa e medición segundo o consumo:

  O control de tempo a catro niveis, as contornas de recursos e a medición do consumo en tempo real abranguen todos os protocolos; así pódense deter as tarefas que saen de control e facilitar a facturación directa segundo o consumo real.

## Titorial de desenvolvemento nunha soa máquina

A imaxe oficial está publicada en [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), con arquitecturas para Linux AMD64 e ARM64, e constrúese a partir de `distroless` sen privilexios.

A imaxe inclúe o lado do servidor `anydbd`, o cliente `anydb` e a configuración predeterminada dun nodo único; ao iniciarse, activa o almacenamento de obxectos, PostgreSQL, a pasarela S3 e as interfaces de xestión e monitorización.

### Inicio cunha soa orde

Descarga a imaxe e inicia unha instancia dun nodo único con volume persistente, substituíndo a contrasinal pola túa:

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Os portos locais expostos por defecto son os seguintes:

- `127.0.0.1:5432`: punto de acceso ao protocolo PostgreSQL; o nome de usuario e o da base de datos predeterminados son `anydb`.
- `127.0.0.1:9000`: punto de acceso ao almacenamento de obxectos S3; a validación de sinaturas SigV4 está activada por defecto.
- `127.0.0.1:9187`: punto de acceso á xestión operativa, que ofrece os endpoints `/livez` para comprobación de actividade, `/healthz` para comprobación de preparación e `/metrics` para métricas de monitorización.

Se desexas montar directamente os datos nun directorio do equipo anfitrión, recoméndase pasar o mesmo `--user` que o usuario actual para evitar problemas de permisos de escritura no contenedor sen privilexios (cuxo UID predeterminado é `65532`):

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Comprobación do estado de saúde do nodo

Confirme que o nodo está listo e vexa a saída de métricas:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Tamén pode executar directamente o comando de diagnóstico incluído na imaxe para comprobar o stack de protocolos de PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Conexión coa base de datos e validación da persistencia

A imaxe inclúe o cliente `anydb` de serie, polo que mesmo sen `psql` instalado no host pode crear táboas e executar consultas directamente:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Se no equipo local hai `psql` ou calquera condutor de PostgreSQL en calquera linguaxe, conéctese directamente da forma estándar:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Reinicie o contedor e confirme que os datos foron persistidos no almacenamento de segmentos de obxectos de capa inferior:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Xestión multiorganización e gateway S3

Crie unha organización co cliente integrado e vexa a lista de organizacións:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Comprobe a porta do gateway S3 no mesmo nodo. Un acceso anónimo á raíz devolve `403 AccessDenied` segundo a especificación S3, o que indica que a cadea de autenticación está activa:

```sh
curl -i http://127.0.0.1:9000/
```

Despois de emitir claves de acceso para a organización, pode apuntar calquera SDK ou ferramenta de liña de comandos compatible con S3 a `http://127.0.0.1:9000` para ler e escribir obxectos no mesmo instancia.

### Uso de Compose para orquestar o entorno de desenvolvemento local

Para desenvolvemento local a longo prazo, recoméndase usar `compose.yaml` para xestionar contrasina, volumes de datos e probas de sanidade:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Inicie e agarde a que as probas de sanidade pasen:

```sh
docker compose up -d --wait
docker compose ps
```

Se precisa unha orquestación dun so comando cun consola web sen contrasina (pgAdmin 4, DbGate, etc.) ou un entorno de referencia de PostgreSQL nativo, pode usar directamente o [repositorio de despregue en contedores](https://github.com/anydb-run/docker) independente (espego nacional: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Tutoriais de despregue de clúster

Para pasar dun nodo individual a un clúster, non é necesario cambiar a imaxe nin introducir compoñentes de coordinación externos.

Só é necesario preparar un directorio de configuración en [NestedText](https://nestedtext.org/) para cada host e montalo en `/etc/anydb` para xerar un clúster de alta dispoñibilidade de tres nodos ou, máis adiante, dividi-lo nunha arquitectura de almacenamento e cálculo separados.

### Planificación de portos e rede

Ademais dos portos externos (`5432`, `9000`, `9187`), a comunicación QUIC entre nodos ocupa tres portos UDP consecutivos a partir de `peer_listen` (por defecto, de `9200` a `9202`).

Antes do despregue, abra estes portos UDP no cortafíos da rede interna do clúster.

### Escenario un: clúster simétrico de alta dispoñibilidade de tres nodos

Supoña que tres hosts da rede interna son respectivamente `10.0.0.1` (nodo 1), `10.0.0.2` (nodo 2) e `10.0.0.3` (nodo 3), que xuntas forman un consenso de testemuña de tres réplicas e un pool de obxectos con codificación de corrección de erros `2+1`, que tolera a caída dun único nodo sen perda de datos nin interrupción do servizo.

Crie o directorio de configuración `./conf` no nodo 1 e escriba os seguintes catro ficheiros:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Nos nodos 2 e 3, use o mesmo directorio; cambie só `node_id` e `peer_listen` en `node.nt` a `2` / `10.0.0.2:9200` e `3` / `10.0.0.3:9200` respectivamente.

En cada un dos tres hosts, monte os directorios locais de configuración e datos e inicie o contedor en modo de rede do host:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Un vez iniciados os tres nodos, verifique o estado de preparación dos nodos e os membros do consenso de testemuña:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Neste punto, os datos escritos na porta `5432` ou `9000` de calquera nodo serán persistidos automaticamente entre nodos a través do enrutamento por fragmentos e a capa de obxectos; no lado de negocio, basta con engadir un equilibrador de carga estándar de capa 4 na front para ofrecer unha entrada unificada.

### Escenario dous: clúster de almacenamento e cálculo separados por rol

Cando o tráfico de negocio siga a crecer, pode separar o almacenamento con estado e a entrada de cálculo sen estado, escalando cada capa de forma independente.

- Gateway de protocolo sen estado independente (por exemplo, nodo 4 `10.0.0.4`):

  En `node.nt`, desactive o almacenamento local e o consenso, manteña só a lista de rutas que apunta ao clúster de backend e no directorio de configuración coloque só `pg.nt` ou `s3.nt`.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Nodo de compactación asíncrona independente:

  Nun equipo de baixo custo, configure `compact.nt` e execute `anydbd --roles compact` ou o demonio independente `anydb-compactd`.

  Saque a fusión LSM e a recollida de basura dos nodos de consulta en liña.

- Reforzo TLS bidireccional entre datacenters:

  Cando os nodos comuniquen a través da rede pública, debe configurar `peer_ca_cert`, `peer_cert` e `peer_key` completos na sección `tls` de `node.nt` para activar a autenticación e cifrado QUIC bidireccional entre nodos.

- Escritura directa en NVMe baleiro en Linux:

  Os nodos de almacenamento en produción poden declarar a ruta dun dispositivo de bloques baleiro en `nvme_li` de `obj.nt`.

  Na primeira inicialización dun disco baleiro, debe confirmar explicitamente a identidade do dispositivo mediante `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` para evitar a escritura accidental no disco de sistema.

### Referencia rápida de configuración

Descrición dos campos máis usados de `node.nt`:

- `node_id`: número de nodo único dentro do clúster.
- `worker_core_cnt`: número de núcleos de traballo; o sistema asocia un bucle de eventos independente a cada núcleo de traballo e reserva núcleos de infraestrutura adicionais para a recollida de fondo e os fluxos de cambios.
- `pin_cpu_li`: lista opcional de núcleos de CPU a fixar (por exemplo, `1,2,3,4`), para illamento entre núcleos en entornos de produción.
- `keyspace_prefix`: prefijo lóxico do espazo de chaves compartido entre os motores.
- `data_dir`: ruta de escritura no disco dos segmentos de obxectos locais e metadatos do directorio.
- `admin_listen`: dirección de escoita para probas de sanidade, métricas de monitorización e interfaces de xestión.
- `peer_listen`: dirección de escoita do canal QUIC interno entre nodos.
- `consensus`: identificador de clúster `cluster_id`, membros do consenso `consensus_peer_li`, enderezos semilla `seed_li`, lista de testemuñas `witness_li` e número inicial de fragmentos `shard_count`.
- `tls`: configuración de seguranza de transmisión entre cliente e nodo, que inclúe `mode` (`disabled`, `allow`, `require`), `cert`, `key` e, para a autenticación bidireccional entre nodos, `peer_ca_cert`, `peer_cert` e `peer_key`.
- Ficheiros de rol opcionais: no mesmo directorio pode engadir ou quitar `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` e `mail.nt` segundo as necesidades.

## Compilación desde o código fonte

Se precisa reducir o tamaño do binario por rol ou participar no desenvolvemento do núcleo, inicie e compile no directorio raiz do repositorio principal:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Exemplos de compilación independente por combinación de rols:

```sh
# Compilar só a base de almacenamento (obxectos, chave-valor, consenso e compactación)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Compilar só o gateway PostgreSQL e S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Validación do espazo de traballo de repositorio único, execución de probas por módulos e instrucións de compilación sen conexión; véxase [Compilación e probas con repositorio único](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repositorios relacionados e lecturas complementarias

- [Imaxe oficial de Docker Hub](https://hub.docker.com/r/anydb/anydb): imaxes preconstruídas para as dúas arquitecturas Linux AMD64 e ARM64.
- [Orquestración de contedores e entorno de desenvolvemento dun só clic](https://github.com/anydb-run/docker): orquestración de desenvolvemento para unha soa máquina e para dous repositorios, entorno de referencia con PostgreSQL nativo e consola web.
- [Conxunto de probas de compatibilidade](https://atomgit.com/anydb/compat): validación de compatibilidade de extremo a extremo con controladores reais e aplicacións de código aberto.
- [Espazo de traballo para avaliación de rendemento](https://atomgit.com/anydb/bench): probas de referencia con YCSB, TPC-H e cargas de traballo mixtas de almacenamento de obxectos.
