# Capa de base de datos relacional

Sobre a capa de almacenamento de obxectos, constrúese unha base de datos relacional distribuída compatible de forma nativa con PostgreSQL, que combina a lixeireza dun único nodo coa capacidade de escalar horizontalmente.

## Compatibilidade con PostgreSQL

- Compatibilidade nativa con protocolos e ecosistema:

  Compatibilidade directa co protocolo de liña de PostgreSQL; permítense conexións sen fricción mediante `psql` e os controladores existentes de cada linguaxe, sen necesidade de modificar o código de negocio.

  Admite transaccións completas, optimización de consultas, modificación en liña de tabeiras e replicación lóxica; ademais de funcionar como base de datos principal independente, tamén pode subscribirse a fluxos de replicación lóxica de PostgreSQL existentes para copias de seguridade, distribución de consultas de só lectura ou migracións sen interrupción.

- Engadidos integrados listos para usar:

  Reescribimos en Rust os seguintes engadidos de PostgreSQL de uso habitual e incorporámosos directamente no motor, sen necesidade de instalar bibliotecas dinámicas externas; basta con executar `CREATE EXTENSION` para activalos:

  - [pgvector](https://github.com/pgvector/pgvector): almacenamento de vectores e recuperación por semellanza, destinado á memoria dos axentes intelixentes e á busca semántica.
  - [pg_cron](https://github.com/citusdata/pg_cron): tarefas programadas integradas na base de datos que executan SQL periodicamente mediante a sintaxe estándar de Cron.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): correspondencia aproximada de texto e recuperación por semellanza baseadas en trígramas.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): funcións habituais de cifrado e descifrado, como resumos criptográficos, cifrado e resumos de contrasinal.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): xeración de UUID globais en varios formatos estándar.
  - [citext](https://www.postgresql.org/docs/current/citext.html): tipo de cadea de caracteres que ignora maiúsculas e minúsculas, empregado habitualmente para enderezos de correo electrónico e nomes de usuario.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): eliminación dos acentos diacríticos de caracteres multilingües para facilitar unha busca unificada.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): cálculo da distancia de edición entre cadeas de caracteres e da súa aproximación fonética.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): almacenamento de conxuntos lixeiros de pares clave-valor nunha única columna.

  Ademais, o motor admite de forma nativa a busca de texto completo en chinés e en varias linguas, e tamén ofrece unha capa de compatibilidade nativa para extensións en C que permite cargar engadidos externos de PostgreSQL segundo as necesidades.

## Motor clave-valor construído sobre almacenamento de obxectos

- Motor distribuído orientado ao almacenamento de obxectos (véxase [SlateDB](https://github.com/slatedb/slatedb)):

  As bases de datos tradicionais escriben directamente as tabeiras e os índices nun conxunto de ficheiros locais, polo que están limitadas pola capacidade dun único nodo e polo número de descritores de ficheiro.

  AnyDB, inspirándose na proposta de [SlateDB](https://github.com/slatedb/slatedb), constrúe directamente un motor LSM distribuído sobre a capa de almacenamento de obxectos: as escrituras rediríxense primeiro ao rexistro de preescritura e, unha vez persistidos os datos en disco, xéranse ficheiros de datos ordenados inmutables e listas de versións, que se almacenan integramente na capa de almacenamento de obxectos.

  En comparación coas bases de datos distribuídas tradicionais con tres réplicas —que almacenan tres copias dos datos e cada unha realiza a súa propia fusión—, o feito de operar directamente sobre a capa de almacenamento de obxectos permite aproveitar de maneira natural as vantaxes da codificación de borrado de erros e da compresión transparente, reducindo o espazo en disco en máis da metade e eliminando o desperdicio adicional de escrituras e recursos computacionais provocado pola fusión múltiple de réplicas.

  A fusión de ficheiros de datos e a recuperación de espazo en segundo plano só deben executarse unha vez; ademais, poden delegarse ao proceso independente `anydb-compactd`, implantado en máquinas económicas, para que se completen de forma asíncrona sen ocupar a CPU nin o ancho de banda do disco das consultas en liña.

- Integración do almacenamento de obxectos e do motor da base de datos para eliminar os custos das chamadas remotas:

  Nas solucións habituais do mercado que combinan unha base de datos cun almacenamento de obxectos en nube, cada escritura de rexistro en disco ou recuperación de datos fríos debe realizar unha chamada HTTPS ao servizo S3 externo. O percorrido inclúe a resolución DNS, o acordo de man cifrado, a autenticación por sinatura e o reenvío pola pasarela; unha soa solicitude adoita tardar entre 10 e 50 milisegundos, mentres que os casos máis prolongados poden alcanzar entre 50 e 150 milisegundos ou máis. As escrituras de alta frecuencia tamén xeran custos considerables polas chamadas á API.

  AnyDB integra o almacenamento de obxectos e o motor da base de datos nun único sistema, eliminando por completo a dependencia da pasarela externa de S3:

  Nun único nodo ou nun nodo que combine almacenamento e computación, o motor da base de datos chama directamente á capa de almacenamento de obxectos dentro do mesmo proceso, sen custos de serialización de rede e utilizando as operacións de lectura e escritura NVMe locais; unha ida e volta adoita durar entre 0,1 e 0,5 milisegundos.

  Nun clúster de varios nodos, mesmo cando as lecturas e escrituras se realizan entre máquinas diferentes, os nodos comunicanse mediante conexións binarias persistentes e lixeiras de QUIC (na rede interna transmítese directamente sen cifrado, complementado con verificación CRC32C; ao cruzar a Internet, actívase segundo sexa necesario a autenticación e o cifrado TLS bidireccional). Nunha rede local, unha ida e volta adoita durar entre 0,5 e 2 milisegundos.

  Segundo as estimacións globais, fronte a unha arquitectura que conecta externamente un almacenamento de obxectos en nube, AnyDB reduce habitualmente entre 10 e 50 veces a latencia nos dous trazados principais —a sincronización e persistencia dos rexistros de transaccións e a recuperación de datos fríos para consultas—, pasando de decenas de milisegundos a menos dun milisegundo ou a entre 1 e 2 milisegundos; ao mesmo tempo, elimina por completo os custos por solicitude do almacenamento de obxectos externo.

  Nas probas de referencia YCSB realizadas cunha máquina de 8 núcleos, a latencia mediana das consultas puntuais SQL de extremo a extremo foi duns 0,13 milisegundos, mentres que a mediana baixo cargas mixtas de lectura e escritura foi duns 0,86 milisegundos; a resposta xeral achégase ao nivel dunha base de datos local.

## Caché híbrido de dous niveis e lectura en frío sob demanda

- Caché híbrido de dous niveis con memoria e disco local (véxase [foyer](https://github.com/foyer-rs/foyer)):

  Para combinar o baixo custo e a capacidade ilimitada do almacenamento de obxectos coa baixa latencia dunha base de datos local, o motor implementa, inspirándose en [foyer](https://github.com/foyer-rs/foyer), un caché híbrido de dous niveis sen bloqueos por núcleo.

  O primeiro nivel emprega un caché `S3-FIFO` en memoria, mentres que o segundo utiliza un caché local nunha unidade NVMe por zonas. Un filtro de frecuencia permite almacenar no disco unicamente os bloques de datos de acceso repetido, evitando que os escaneos ocasionais de tabeiras grandes saturen o caché quente.

  As solicitudes concurrentes para recuperar o mesmo bloque de datos tamén se fusionan e desduplican automaticamente, impedindo que a invalidación de datos populares provoque un colapso do caché.

- Lectura en frío granular e sob demanda:

  Cando unha consulta en frío non atopa os datos no caché, non é necesario descargar o ficheiro de datos completo.

  As consultas puntuais descargan con precisión o bloque de datos predeterminado de 16 KB (axustable entre 4 KB e 64 KB); ao ler por primeira vez o final dun ficheiro frío, recuperan nun só bloque de 64 KB, de forma combinada, o índice e os filtros.

  Os escaneos por rango fusionan automaticamente os bloques adxacentes en lecturas continuas de ata 1 MB, equilibrando a latencia da inicialización en frío co rendemento secuencial.

## Computación sen estado e garantías de persistencia

- Capa de cómputo sen estado, escalable en calquera momento, sen carga ante caída:

  A pasarela SQL encargada das conexións e da execución de consultas é completamente sen estado, non almacena ningún dato persistente a nivel local e pódense engadir ou retirar nodos en calquera momento segundo o tráfico.

  Os nodos de cómputo chave-valor que traballan as lecturas e escrituras de fragmentos tampouco dependen do disco local para gardar datos autoritativos: o buffer de escritura en memoria e a caché de dous niveis son simplemente capas de aceleración que se poden descartar en calquera momento; o nodo atende os fragmentos só mediante dereitos exclusivos con leza.

  Cando calquera nodo de cómputo perde a alimentación de forma imprevista, é finalizado ou é posto fóra de liña directamente, non se require intervención manual nin copia do disco local.

  Despois de que a leza do nodo antigo expire (por defeito 15 segundos, configurable segundo a necesidade) ou tras unha parada activa con transición, os demais nodos do conxunto asumen automaticamente o fragmento: primeiro incrementan atomicamente o número de era na capa de almacenamento de obxectos para establecer unha valla, rexeitando directamente as escrituras retardadas que puidesen quedar do nodo antigo e evitando o fallo de cerebro dividido; despois leen a lista máis recente do almacenamento de obxectos e reproducen os rexistros non vertidos ao disco, recuperando rapidamente o servizo.

- Garantía de persistencia (perda cero de transaccións comprometidas):

  Todos os compromisos de transacción na base de datos relacional —sean dun único fragmento ou entre varios— pasan obrigatoriamente pola vía de compromiso grupal síncrono: os rexistros de preescritura de varias transaccións en concorrencia agrúpanse en lotes e é necesario agardar a que a escritura persistente chegue ao almacenamento de obxectos e se receba a confirmación antes de devolver ao cliente o éxito do compromiso.

  Nun conxunto de varios nodos, os rexistros pasan por unha persistencia redundante en varias máquinas a nivel inferior; sempre que o cliente receba un `COMMIT` correcto, aínda que o nodo de cómputo perca a alimentación un milisegundo despois, os datos comprometidos nunca se perden (perda cero de datos) e as transaccións non comprometidas rétroceden automaticamente tras a recuperación do fallo.

  O motor clave-valor a nivel inferior tamén conserva un modo opcional de vertido asíncrono por lotes, para escenarios de caché que toleran pequenas xanelas de perda de datos e buscan un throughput extremo, elegíbel segundo a necesidade, mentres que as transaccións SQL estándar garanten por defecto o vertido síncrono estrito.

## Implementación de transaccións distribuídas

- Sen sincronización central de reloxo e con instantáneas multiversión:

  AnyDB non depende dun servidor central de sincronización de reloxo independente, o que evita o enguro de punto único central e as idas e voltas adicionais para obter a marca de tempo entre nodos.

  Cada nodo usa un reloxo lóxico híbrido (HLC) para xerar marcas de tempo de versión globalmente monótonas e crecentes; todos os datos guárdanse en varias versións por chave e marca de tempo, as peticións de lectura leen directamente a versión de instantánea correspondente, sen que lecturas e escrituras se bloqueen entre si.

- Buffer local de escritura e puntos de garda lixeiros:

  As modificacións durante a execución da transacción guárdanse antes nunha capa de sobreposición local, sen ensuciar o almacenamento inferior antes do compromiso.

  Un `SAVEPOINT` anidado e un rétroceso local só desfan as chaves modificadas polo propio subproceso, cun custo proporcional ao volume de modificacións do subproceso, axeitado para lóxica de negocio complexa e xestión de excepcións.

- Vía rápida sen coordinación para un único fragmento:

  A gran maioría das transaccións dun único banco ou dun único fragmento non precisan activar un complicado compromiso en dúas fases.

  No compromiso, se todas as modificacións caen nun mesmo fragmento, o motor fai directamente a validación serial de conflitos de escritura e precondicións dentro do fragmento, e unha única escritura de compromiso grupal síncrono ao rexistro xera efecto atómico, sen rexistros adicionais de estado de transacción nin sobrecarga de coordinación entre nodos.

- Compromiso en dúas fases entre fragmentos segundo a necesidade:

  Cando unha transacción modifica varios fragmentos simultaneamente, escálase automaticamente a un compromiso en dúas fases cuxo punto de compromiso atómico único é a chave primaria:

  Primeira fase (preparación): escríbense en concorrencia en todos os fragmentos participantes candados de intención persistentes (que rexistran a posición da chave primaria e a hora de caducidade) e rexistros pendentes, cun vertido síncrono; se calquera fragmento detecta un conflito, abortase inmediatamente e limpánselle os candados de intención.

  Segunda fase (compromiso atómico da chave primaria): escríbese no fragmento onde reside a chave primaria o estado de comprometido e a marca de tempo de compromiso, cun vertido síncrono. En canto a esta etapa teña éxito, a transacción distribuída enteira declárase efectiva de forma atómica; aínda que o nodo coordinador colapse nese momento, as peticións posteriores que lean candados de intención residuais consultarán automaticamente o estado da chave primaria, avanzando o compromiso ou limpando os candados caducados.

  Tercera fase (dende a activación da partición): convértese de forma concurrente o candado de intención das outras particións implicadas en versións formais de datos e límpanse os rexistros de candado.

- Niveis de illamento completos e candados pesimistas de liña:

  Adoita de forma nativa o estándar de PostgreSQL `READ COMMITTED` (predeterminado, cada instrución le a última instantánea xa cometida), `REPEATABLE READ` (illamento de instantánea a nivel de transacción) e `SERIALIZABLE` distribuído (verifica o conxunto de lectura e as eras de predicados no momento do compromiso, evitando o sesgo de escritura).

  Adoita tamén os candados pesimistas de liña `SELECT ... FOR UPDATE` e `FOR SHARE`; as actualizacións de liñas quentes con alta contención coláanse directamente para obter o candado, evitando a xira en baleiro de reintentos optimistas.

## Base de datos infinitas e táboas infinitas

No PostgreSQL nativo, cada vez que se crea unha base de datos ou unha táboa, é necesario crear novos directorios no sistema de ficheiros, múltiples ficheiros físicos e copiar o directorio de sistema, ocupando varios MB de disco e unha cantidade considerable de memoria residente e descritores de ficheiros; ao chegar a decenas de miles, os nodos colapsan.

En AnyDB, cada organización, base de datos e táboa non é máis que un prefixo numérico lixeiro nun espazo de chaves ordenado unificado; todos os datos de liñas, índices e directorios de sistema guárdanse con codificación de chave-valor unificada.

A creación de bases de datos e táboas non xera ficheiros físicos, non asina procesos independentes nin pochas de memoria fixas: ao crear unha organización ou base de datos baleira nova, só se engaden uns 1 KB de metadatos no disco; ao crear unha táboa baleira nova, só se engaden uns centos de bytes de metadatos de estrutura da táboa.

Os metadatos e os bloques de datos en tempo de execución cárganse sob demanda e elimínanse automaticamente ao estar inactivos. Aínda que no conxunto haxa millóns de bases de datos e táboas creadas por axentes que levan tempo en inactividade, a sobrecarga de memoria sen peticións é case nula; ao haber peticións, a resposta é inmediata; cando o volume de traballo disparase, o mesmo mecanismo subxacente de partición escala automaticamente en horizontal.

## Planificación a longo prazo

Posteriormente estenderase o apoio dos protocolos Valkey, MariaDB e Oracle sobre a mesma plataforma base.

Non se trata simplemente de meter varias bases de datos no mesmo proceso, senón que xorde do deseño desacoplado a nivel subxacente:

- Desacoplamento do protocolo e da execución de almacenamento:

  O almacenamento de obxectos, o chave-valor transaccional distribuído, os índices, a busca a texto completo e o planificador e executor xerais de consultas SQL están todos desacoplados dos protocolos de fío específicos da base de datos.

  Para integrar un novo protocolo de base de datos, só é necesario implementar a adaptación do protocolo de rede e do dialecto de sintaxe correspondentes, reutilizando directamente o núcleo de almacenamento e execución validado.

- Illamento unificado de multiinquilino e de espazo de chaves:

  A escucha de rede, o illamento de organización, a validación de permisos e a medición de uso en tempo real abstractáronse polo tipo de motor dende o comezo do deseño; os distintos protocolos gardan datos baixo prefixos de espazo de chaves independentes, sen interferir uns nos outros.

  Cando no futuro se activen varios protocolos de base de datos, seguirase a necesitar só a mesma plataforma de conxunto de almacenamento e de xestión operacional, sen necesidade de implantar e facer copia de seguridade por separado para cada base de datos.

## Próximos pasos

- [Tempo de execución de funcións e servizos de extensión](./runtime.md): coñecer as funcións sen servidor no mesmo proceso, as tarefas programadas e a infraestrutura backend do sitio web.
- [Provisionamento e permisos de PostgreSQL](../pg/provision.md): crear organizacións, bases de datos, roles e activar extensións integradas.
- [Conexión e uso diario](../pg/usage.md): uso de `psql`, condutores de idioma, busca vectorial, tarefas programadas e consultas de facturación.
- [Conxunto en liña](../deploy/cluster.md): implantar un conxunto de tres nodos de alta dispoñibilidade ou de separación de almacenamento e cómputo.
