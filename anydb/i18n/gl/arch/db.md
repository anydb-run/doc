# Capa de base de datos relacional

Por riba da capa de almacenamento de obxectos, constrúese unha base de datos relacional distribuída compatible de maneira nativa con PostgreSQL, que combina un funcionamento lixeiro nunha única máquina coa capacidade de escalar horizontalmente.

## Compatibilidade con PostgreSQL

- Compatibilidade nativa con protocolos e ecosistema:

  Compatibilidade directa co protocolo de liña de PostgreSQL, o que permite conectarse sen problemas mediante `psql` e os controladores xa existentes para cada linguaxe, sen necesidade de modificar o código de negocio.

  Admite transaccións completas, optimización de consultas, modificacións en liña de tabeiras e replicación lóxica; ademais de funcionar como base de datos principal independente, tamén pode subscribirse a fluxos de replicación lóxica de PostgreSQL existentes para realizar copias de seguridade, derivar consultas de soa lectura ou efectuar migracións sen interrupcións.

- Engadidos integrados listos para usar:

  Reescribimos en Rust os seguintes engadidos de PostgreSQL de uso habitual e incorporámoos directamente no motor, sen necesidade de instalar bibliotecas dinámicas externas; abonda con executar `CREATE EXTENSION` para activalos:

  - [pgvector](https://github.com/pgvector/pgvector): almacenamento de vectores e recuperación por semellanza, destinado á memoria dos axentes intelixentes e á busca semántica.
  - [pg_cron](https://github.com/citusdata/pg_cron): compatibilidade con tarefas programadas integradas na base de datos mediante o modo `cron`, executando SQL periodicamente con sintaxe Cron estándar.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): coincidencia aproximada de textos e recuperación por semellanza baseadas en trígramas.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): funcións habituais de cifrado e descifrado, como hash, cifrado e resumos criptográficos.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): xeración de UUID globais únicos en varios formatos estándar.
  - [citext](https://www.postgresql.org/docs/current/citext.html): tipo de cadea que ignora as maiúsculas e minúsculas, empregado habitualmente para enderezos de correo electrónico e nomes de usuario.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): eliminación de acentos de caracteres multilingües para facilitar unha busca unificada.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): cálculo da distancia de edición entre cadeas e do seu grao de semellanza fonética.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): almacenamento de conxuntos lixeiros de pares clave-valor nunha única columna.

  Ademais, o motor admite de maneira nativa a busca de texto completo en chinés e en varias linguas, e tamén ofrece unha capa de compatibilidade para extensións nativas en C, coa que se poden cargar externamente engadidos de PostgreSQL segundo as necesidades.

## Motor clave-valor construído sobre almacenamento de obxectos

- Motor distribuído orientado ao almacenamento de obxectos (véxase [SlateDB](https://github.com/slatedb/slatedb)):

  As bases de datos tradicionais escriben directamente as tabeiras e os índices nun conxunto de ficheiros locais, polo que están limitadas pola capacidade dunha única máquina e polo número de descritores de ficheiros.

  AnyDB, inspirándose na proposta de [SlateDB](https://github.com/slatedb/slatedb), constrúe directamente o motor LSM distribuído sobre a capa de almacenamento de obxectos: as escrituras rediríxense primeiro ao rexistro de pregravación e, tras persistiren en disco, convértense en ficheiros de datos ordenados inmutables e listas de versións, que se almacenan integramente na capa de almacenamento de obxectos.

  En comparación coas bases de datos distribuídas tradicionais con tres réplicas —que almacenan tres copias dos datos e fusionan cada unha delas por separado—, o feito de residir directamente na capa de almacenamento de obxectos permite aproveitar de maneira natural as vantaxes da codificación de borrado e da compresión transparente, reducindo o espazo en disco en máis da metade e eliminando o desperdicio adicional de escrituras e recursos computacionais causado polas fusiones redundantes entre réplicas.

  A fusión de ficheiros de datos e a recollida de lixo en segundo plano só se executan unha vez; ademais, poden delegarse ao proceso independente `anydb-compactd`, implantado en máquinas económicas, para que se completen de maneira asíncrona sen competir pola CPU nin polo ancho de banda do disco coas consultas en liña.

- Integración do almacenamento de obxectos e do motor da base de datos para eliminar os custos das chamadas remotas:

  Nas solucións habituais do mercado que combinan unha base de datos cun almacenamento de obxectos en nube, cada escritura dun rexistro ou recuperación de datos fríos debe realizar unha chamada HTTPS ao servizo S3 externo. O proceso inclúe a resolución DNS, o acordo de cifrado, a autenticación mediante sinaturas e o reenvío pola pasarela; unha única solicitude adoita tardar entre 10 e 50 milisegundos, mentres que os casos máis prolongados poden alcanzar entre 50 e 150 milisegundos ou máis. As escrituras de alta frecuencia tamén xeran custos considerables polas chamadas á API.

  AnyDB integra o almacenamento de obxectos e o motor da base de datos nun único sistema, eliminando por completo a ruta da pasarela externa de S3:

  Nunha única máquina ou nun nodo que combine almacenamento e computación, o motor da base de datos chama directamente á capa de almacenamento de obxectos dentro do mesmo proceso, sen custos de serialización de rede e utilizando directamente as operacións de lectura e escritura NVMe locais; cada ida e volta adoita durar entre 0,1 e 0,5 milisegundos.

  Nun clúster de varios nodos, mesmo cando as lecturas e escrituras se realizan entre máquinas diferentes, os nodos comunicanse directamente mediante conexións binarias persistentes e lixeiras QUIC (na rede interna utilízase por defecto unha transmisión directa sen cifrado, complementada con verificación CRC32C; ao atravesar Internet, actívase segundo sexa necesario a autenticación mediante cifrado TLS bidireccional). Nunha rede local, cada ida e volta adoita tardar entre 0,5 e 2 milisegundos.

  Segundo as estimacións globais, fronte a unha arquitectura que utiliza un almacenamento de obxectos en nube externo, AnyDB pode reducir entre 10 e 50 veces a latencia nas dúas rutas principais —a sincronización e persistencia dos rexistros de transaccións e a recuperación de datos fríos para consultas—, pasando de decenas de milisegundos a menos dun milisegundo ou a entre 1 e 2 milisegundos; ao mesmo tempo, elimina por completo os custos por solicitude do almacenamento de obxectos externo.

  Nas probas de referencia YCSB realizadas nunha máquina de 8 núcleos, a latencia mediana das consultas puntuais SQL de extremo a extremo foi duns 0,13 milisegundos, mentres que a mediana baixo cargas mixtas de lectura e escritura foi duns 0,86 milisegundos; a resposta xeral achégase ao nivel dunha base de datos local.

## Caché híbrido de dous niveis e lectura en frío sob demanda

- Caché híbrido de dous niveis con memoria e disco local (véxase [foyer](https://github.com/foyer-rs/foyer)):

  Para combinar o baixo custo e a capacidade ilimitada do almacenamento de obxectos coa baixa latencia propia dunha base de datos local, o motor implementa, inspirándose en [foyer](https://github.com/foyer-rs/foyer), un caché híbrido de dous niveis sen bloqueos por núcleo.

  O primeiro nivel utiliza o caché `S3-FIFO` na memoria, mentres que o segundo emprega un caché local en discos NVMe por zonas. Un filtro de frecuencia permite almacenar no disco unicamente os bloques de datos de acceso repetido, evitando que os escaneos ocasionais de tabeiras grandes esgoten o caché quente.

  As solicitudes concurrentes para recuperar o mesmo bloque de datos tamén se fusionan e deduplican automaticamente, impedindo que a invalidación de datos populares provoque un colapso do caché.

- Lectura en frío granular e sob demanda:

  Cando unha consulta en frío non atopa os datos no caché, non é necesario descargar o ficheiro de datos completo.

  As consultas puntuais descargan con precisión o bloque de datos predeterminado de 16 KB (axustable entre 4 KB e 64 KB). Cando se le por primeira vez a parte final dun ficheiro en frío, recuperanse de maneira combinada o índice e os filtros nunha única operación de 64 KB.

  Os escaneos por rango fusionan automaticamente os bloques adxacentes en operacións de lectura continuas de ata 1 MB, equilibrando a latencia da inicialización en frío co rendemento secuencial.

## Computación sen estado e garantías de persistencia

- A capa de computación é sen estado, polo que se pode ampliar ou reducir en calquera momento sen carga adicional ante caídas:

  A pasarela SQL, encargada de xestionar as conexións e executar as consultas, é totalmente sen estado e non almacena localmente ningún dato persistente, polo que se poden engadir ou eliminar nós en función do tráfico.

  Os nós de computación de clave-valor que asumen as lecturas e escrituras de particións tampouco dependen do disco local para gardar datos de autoridade: os búferes de escritura en memoria e as cachés de dous niveis son unicamente capas de aceleración que se poden descartar en calquera momento; os nós acceden ás particións mediante un dereito exclusivo con alugueiro.

  Se algún nó de computación perde alimentación inesperadamente, se o deteñen ou se o retiran directamente, non é necesario intervir manualmente nin copiar o disco local.

  Unha vez que expira o alugueiro do nó antigo (15 segundos por defecto, con configuración opcional) ou que este o entrega tras apagarse voluntariamente, os demais nós do clúster asumen automaticamente a partición: primeiro incrementan atómicamente o número de era na capa de almacenamento de obxectos para establecer unha barreira e rexeitar as escrituras atrasadas que poidan quedar do nó antigo, evitando así unha división do cerebro; despois leen a lista máis recente do almacenamento de obxectos e reproducen os rexistros aínda non gravados no disco, o que permite restablecer rapidamente o servizo.

- Garantías de persistencia (zero perdas de transaccións xa confirmadas):

  Todas as confirmacións de transaccións da base de datos relacional —tanto as dunha soa partición como as que abranguen varias— obrigan a seguir a ruta de confirmación en grupo sincrónica: os rexistros de escritura previa de varias transaccións concurrentes agrúpanse e non se responde ao cliente con confirmación de éxito ata que se completa a gravación persistente no almacenamento de obxectos e se recibe a correspondente confirmación.

  En clústeres con varios nós, os rexistros grávanse de forma redundante en varios equipos mediante a capa subxacente; mentres o cliente reciba unha confirmación de éxito de `COMMIT`, os datos xa confirmados non se perderán en ningún caso, mesmo se o nó de computación perde alimentación ao milisegundo seguinte (zero perdas de datos); as transaccións non confirmadas revórtanse automaticamente tras a recuperación ante fallos.

  A capa subxacente de clave-valor tamén ofrece un modo opcional de gravación en lote asíncrona, para que os escollan segundo as necesidades os escenarios de caché que poidan tolerar perdas de datos durante intervalos moi curtos e busquen un rendemento máximo; pola contra, as transaccións SQL estándar garanten por defecto unha gravación sincrónica estrita.

## Implementación de transaccións distribuídas

- Sincronización sen servidor central e instantáneas multiversión:

  AnyDB non depende dun servidor central independente para a sincronización temporal, o que evita o cuello de botella dun punto único central e os desprazamentos adicionais necesarios para obter a marca temporal entre nós.

  Cada nó xera marcas temporais de versión globalmente crecentes mediante un reloxo lóxico híbrido (HLC); todos os datos gardanse en múltiples versións mediante a clave e a marca temporal, e as solicitudes de lectura acceden directamente á instantánea correspondente, sen que as lecturas e as escrituras se bloqueen mutuamente.

- Búfer local de escrituras e puntos de gardado lixeiros:

  As modificacións realizadas durante a execución dunha transacción almacénanse primeiro nunha capa de cobertura local, sen contaminar o almacenamento subxacente ata a confirmación.

  Os `SAVEPOINT` anidados e as revogacións locais só desfán as claves modificadas pola propia subtransacción; o custo é proporcional aos cambios efectuados pola subtransacción, o que resulta axeitado para lóxicas de negocio complexas e xestión de excepcións.

- Ruta rápida sen coordinación para particións individuais:

  A maioría das transaccións que afectan a unha soa base de datos ou partición non precisan iniciar unha complexa confirmación en dúas fases.

  Se todas as modificacións dunha transacción pertencen á mesma partición durante a confirmación, o motor comprueba en serie os conflitos de escritura e as condicións previas dentro desa partición; mediante unha única gravación sincrónica en grupo no rexistro, a transacción faise efectiva de forma atómica, sen rexistros adicionais do estado da transacción nin custos de coordinación entre nós.

- Confirmación en dúas fases opcional para múltiples particións:

  Cando unha transacción modifica simultaneamente varias particións, ascende automaticamente a unha confirmación en dúas fases que utiliza a clave primaria como único punto de confirmación atómica:

  Primeira fase (preparación): escríbense de forma concurrente en todas as particións participantes bloqueos de intención persistentes —que rexistran a posición da clave primaria e o seu tempo de expiración— e rexistros pendentes, e grávanse de forma sincrónica no disco; se calquera partición detecta un conflito, interrompe inmediatamente a operación e elimina os bloqueos de intención.

  Segunda fase (confirmación atómica da clave primaria): escríbese o estado confirmado e a marca temporal da confirmación na partición que contén a clave primaria, e grávanse de forma sincrónica no disco. Unha vez completada con éxito esta etapa, toda a transacción distribuída considérase efectiva de forma atómica; mesmo se o nó de coordinación falla nese momento, as solicitudes posteriores que atopen bloqueos de intención residuais consultarán automaticamente o estado da clave primaria para avanzar coa confirmación ou eliminar os bloqueos caducados.

  Terceira fase (efectivación nas particións secundarias): convértense de forma concurrente os bloqueos de intención das demais particións participantes en versións de datos oficiais e elimínanse os rexistros de bloqueo.

- Nivel de illamento completo e bloqueos pesimistas de filas:

  Ofrece compatibilidade nativa cos niveis estándar de PostgreSQL `READ COMMITTED` (por defecto; cada instrución le a instantánea máis recente de datos xa confirmados), `REPEATABLE READ` (illamento mediante instantáneas a nivel de transacción) e `SERIALIZABLE` distribuído (comproba o conxunto lido e a era dos predicados durante a confirmación para evitar desviacións nas escrituras).

  Tamén admite bloqueos pesimistas de filas mediante `SELECT ... FOR UPDATE` e `FOR SHARE`; as actualizacións de filas populares con alta contención encadéanse directamente para obter o bloqueo, evitando ciclos inútiles de reintento optimista.

## Bases de datos e táboas ilimitadas

En PostgreSQL nativo, cada vez que se crea unha base de datos ou unha táboa cómpre crear un novo directorio no sistema de ficheiros, varios ficheiros físicos e copiar os directorios do sistema, o que ocupa varios MB de disco, unha cantidade considerable de memoria residente e descritores de ficheiros; ao chegar a decenas de miles, estes recursos poden colapsar o nó.

En AnyDB, cada organización, base de datos e táboa non é máis ca un prefixo lixeiro numerado dentro dun espazo de claves unificado e ordenado; todos os datos das filas, os índices e os directorios do sistema almacénanse mediante unha codificación uniforme de clave-valor.

A creación de bases de datos e táboas non xera ficheiros físicos nin asigna procesos independentes ou conxuntos de memoria fixos: crear unha organización ou unha base de datos baleiras só engade arredor de 1 KB de metadatos ao disco; crear unha táboa baleira só engade uns centos de bytes de metadatos da estrutura da táboa.

Os metadatos e os bloques de datos cárgananse segundo as necesidades durante a execución e elimínanse automaticamente cando quedan ociosos. Mesmo se no clúster hai millóns de bases de datos e táboas creadas por axentes intelixentes que permanecen inactivas durante moito tempo, o consumo de memoria é practicamente nulo cando non hai solicitudes; cando aparecen, a resposta é inmediata, e ante un crecemento repentino da carga o mesmo mecanismo subxacente de particións amplía automaticamente o sistema horizontalmente.

## Como comparten PostgreSQL e Valkey as capacidades subxacentes

PostgreSQL e Valkey empregan protocolos de cliente diferentes, pero comparten o directorio de inquilinos, o almacenamento de transaccións e o mecanismo de resumo do consumo. Os datos de ambos illanse mediante prefixos de clave, polo que as aplicacións non necesitan implantar instancias separadas de Valkey para cada inquilino.

O administrador activa os recursos en PostgreSQL chamando a `anydb.valkey_enable()` e consulta os permisos e a configuración de réplica mediante táboas do sistema de só lectura. A aplicación le e escribe claves-valor a través da porta de Valkey, e os comandos dos scripts reutilizan a mesma transacción.

Os protocolos de MariaDB e Oracle aínda están en fase de planificación.

## Pasos seguintes

- [Tempo de execución de funcións e servizos de extensión](./runtime.md): coñeza as funcións sen servidor no mesmo proceso, as tarefas programadas e a infraestrutura de backend para sitios web.
- [Activación e permisos de PostgreSQL](../pg/provision.md): cree organizacións, bases de datos e roles, e habilite as extensións integradas.
- [Conexión e uso diario](../pg/usage.md): use `psql`, controladores de linguaxes, busca vectorial, tarefas programadas e consultas de facturación.
- [Activación e autorización de Valkey](../valkey/provision.md)
- [Clúster en produción](../deploy/cluster.md): implante un clúster de alta dispoñibilidade con tres nós ou un clúster con computación e almacenamento separados.
