# anydb_usage

Se escriben de forma masiva en TiKV los cambios de tiempo de CPU y almacenamiento de distintas organizaciones. Las solicitudes de primer plano solo entregan el incremento a la cola local. Los servicios PostgreSQL y Valkey utilizan `UsageReceiver::into_metered` para registrar únicamente los detalles de facturación y el progreso de envío. Los indicadores de diagnóstico, como el rol de inicio de sesión, el tráfico de red y el número de operaciones de lectura y escritura, se conservan en la vista de memoria del lado de administración.

## Resumen de CPU por usuario

Se acumulan los nanosegundos reales de CPU de los subhilos por organización, motor, instancia de base de datos, hora UTC y número de usuario de base de datos. Varios conectores, roles y nodos que usan el mismo número de usuario se combinan. Organizaciones, motores o instancias de base de datos distintas con el mismo número son independientes. Las solicitudes sin un número de usuario asociado se listan por separado. Las solicitudes del sistema y las bases de datos de administración dedicadas no se cobran.

`TiKvUsageStore::cpu_usage` lee el intervalo de horas completo de una base de datos según `UsagePeriod`, incluido el inicio y excluido el final. Una lectura paginada por rango de claves obtiene los nanosegundos acumulados de todos los usuarios; en el valor de retorno, `None` indica uso no atribuido. El total de la base de datos es la suma de todos los detalles, sin almacenamiento ni cobro adicional a nivel de base de datos completa. La conversión de unidades se realiza solo en la salida: dos sentencias de 500 nanosegundos cada una suman 1 microsegundo.

`cpu_usage`, `storage_usage` y `database_usage` son interfaces de verificación de bajo nivel que utilizan el intervalo proporcionado por el llamador. La emisión de facturas usa `confirmed_usage` y verifica simultáneamente el progreso persistente.

## Conciliación de base de datos completa

`TiKvUsageStore::database_usage` lee la CPU y la capacidad desde la misma instantánea de TiKV. La CPU solo lee el intervalo especificado. La capacidad lee el historial de cambios de la base de datos paginado por propietario y hora, y usa el cambio neto anterior al inicio del período para restablecer el saldo. Entre páginas solo se conserva el estado de cálculo del propietario actual y las lecturas de usuario ya agregadas.

Por ejemplo, si el mes pasado se escribieron 24 bytes y el primer día del mes actual no hubo operaciones, durante todo el día persiste una ocupación de 24 bytes·día. Al leer en segundo plano se calcula este período a posteriori, sin necesidad de registrar una entrada por hora para bases de datos inactivas. El historial de cambios también se usa para restablecer el saldo de inicio de período y debe conservarse íntegramente hasta que se introduzcan registros de transferencia.

El valor de retorno distingue `Share` por número de usuario. La CPU corresponde al ejecutor y la capacidad al propietario. Las partidas sin atribución se listan por separado. La lectura del uso no se escribe en TiKV; cuanto más historial de cambios, más lecturas se requieren para el recálculo.

## Actualización

- `UsageCollector::flush_in` devuelve el tiempo hasta el próximo envío. Cuando un extremo de escritura registrado está inactivo, solo espera la próxima hora en punto UTC y no inicia un temporizador independiente por organización. Todas las organizaciones del mismo colector comparten un mismo límite de tiempo.
- Los detalles y el progreso de escritura de PostgreSQL se ubican en `<prefix>_pg` y los de Valkey en `<prefix>_valkey`. Los cambios de cada espacio de claves destino se ordenan por clave y se envían por bloques. Al reintentar un lote enviado se omiten los bloques ya completados. El intervalo de reintento es el menor entre el ciclo configurado y 5 segundos, sin necesidad de esperar nuevas solicitudes.
- En un despliegue mixto, PostgreSQL y Valkey cada uno agregan el uso de todos los núcleos de trabajo. Ambos comparten la vista del lado de administración y registran de forma independiente el progreso de envío. La vista de administración es solo de observación y no puede cargarse nuevamente en la contabilidad.

Cuando la cola está llena, PostgreSQL reintenta antes de la próxima medición. Si el reintento sigue con la cola llena, se rechazan nuevas sentencias para evitar que un llamador embebido espere dentro de la misma tarea a que se libere espacio. Al cambiar de identidad o de base de datos, Valkey conserva la atribución anterior y espera a que haya espacio en la cola antes de entregar. El tiempo de espera no se cuenta como CPU. Si falla la persistencia y los detalles de CPU pendientes de escritura alcanzan el umbral, el colector detiene la extracción de datos nuevos de la cola y reenvía el lote original. Al detenerse PostgreSQL, `finish_input` extrae los datos restantes de la cola y se envía el último lote. El reintento de lotes solo puede procesar registros aún recuperables; no puede recuperar datos en memoria que no se enviaron antes de una salida anormal del proceso.

## Solo se escribe el uso de almacenamiento que cambió

Cada proceso acumula de forma independiente los cambios locales de capacidad. La CPU se envía por lotes cada minuto de forma predeterminada. Cuando el cambio neto de almacenamiento alcanza 128 MB, se envía en el límite de minuto. Los demás cambios esperan a la próxima hora en punto UTC. Las bases de datos sin cambios no generan registros. Una salida normal, una actualización explícita o presión de capacidad pueden adelantar el envío.

## Desduplicación de varios nodos

Solo se desduplican los reintentos del mismo lote. Dos nodos que consumen 5 ms cada uno suman 10 ms, aunque el valor sea idéntico. Dos nodos que añaden 80 MB cada uno se quedan en su máquina y se envían a la hora en punto; no se lanza una consulta entre nodos para determinar si se supera 128 MB.

Dos nodos que añaden 128 MB cada uno suman un incremento total de 256 MB. TiKV lee en el mismo lote de transacción el progreso de envío y las filas cambiadas, y luego escribe de forma atómica tras la fusión. Un reintento por tiempo de espera reutiliza el número de lote original. Los bloques ya enviados se omiten y los bloques en conflicto se vuelven a leer. Cada extremo de escritura debe tener un número de nodo independiente; un mismo cambio de negocio se entrega a un solo extremo de escritura.

- La estimación local usa el cambio neto reportado por la sesión y se asigna a la hora de recopilación. PostgreSQL provisiona los datos de fila; la eliminación de índices carece del tamaño completo del valor original. La sobrescritura de cadenas en Valkey calcula la diferencia neta según la longitud anterior leída por la transacción de escritura; en una configuración por lotes de la misma clave solo cuenta el último valor. La capacidad de atribución desconocida se lista por separado. Los cambios ya compensados antes del reporte de la sesión no pueden restituirse.
- Cuando se puede obtener cada cambio, se usa `StorageBatch::record` pasando el propietario, la hora de envío y el número de bytes antes y después del cambio. Se llama a `advance` según el minuto confirmado por la fuente y luego se llama a `flush` del colector. Para un mismo lote de cambios solo se elige una fuente.
- `TiKvUsageStore::storage_usage` devuelve la capacidad de fin de período y los milisegundos por byte acumulados a partir de la capacidad de inicio y del intervalo de horas completo confirmado. La consulta omite los períodos inactivos y calcula directamente con el saldo y el intervalo. Si se añaden 100 MB y se vacía a media hora, y ambos cambios han sido reportados, se computan 50 MB·hora.

## Verificar si todo ha sido reportado

Cada nodo de cada motor reutiliza una línea de progreso de envío. Al iniciar el servicio se llama a `register_writer` para registrar en TiKV la marca de tiempo del proceso actual. Los núcleos de trabajo aceptan solicitudes de negocio una vez completado el registro. El número de lote se incrementa de forma independiente por espacio de claves destino; al reproducir no depende del orden de procesamiento de otros motores. Durante una publicación por lotes, cada extremo de escritura activo simultáneamente necesita un número de nodo independiente.

En cada hora en punto, `flush_metered` primero procesa los datos en cola y solo actualiza el progreso tras el envío de todos los bloques. Incluso si el nodo no tiene uso, solo se actualiza esa línea. El colector confirma según el incremento entregado. La CPU enviada después del cierre se asigna a una hora aún no cerrada; la estimación de capacidad se registra en el momento de la recopilación. No es posible restituir cambios aún no entregados o ya compensados.

`source_progress` devuelve el número de nodo y el estado. La hora es el valor límite no incluido en el intervalo confirmado.

- `Starting` indica que el número de nodo está registrado y se está verificando la hora de confirmación de cada nodo del motor. En ese momento no se puede escribir uso. Si la verificación falla, puede reintentarse con el mismo número de nodo; no se genera un hueco de la nada.
- `Active` indica que se permite la escritura. Tras la desconexión del nodo, el progreso se detiene en la última posición confirmada.
- `Closed` indica que se ha completado el envío del cierre. Si aún hay extremos de escritura activos, no es necesario esperar a los nodos ya cerrados. Cuando todos estén cerrados, se leerá como máximo el último punto redondo confirmado.
- `Gap` indica una toma de control anómala, un cierre incompleto o la pérdida del registro de capacidad. Posteriormente se puede continuar con la recopilación; reiniciar no elimina automáticamente la brecha.
- `Unknown` indica que hay escrituras no registradas. Si no existe ningún registro o hay fuentes desconocidas, se deniega la confirmación.

`confirmed_usage` lee el uso de todos los nodos y de una única base de datos de ese motor dentro de la misma instantánea de TiKV. El tiempo de confirmación se toma como el valor mínimo entre los nodos activos y los que no han informado. Los nodos en proceso de registro solo pueden limitar este tiempo; no pueden demostrar por sí solos que el uso sea cero. Una brecha en un nodo impide que todas las organizaciones del mismo motor publiquen los períodos posteriores. Durante la investigación, compruebe primero el número del nodo, la hora y los detalles originales; conserve el progreso del envío y suspenda la liquidación de los períodos afectados. La reparación de la brecha y la nueva confirmación aún no están conectadas.

En esta ocasión se ha modificado el formato binario del progreso del envío. La depuración conjunta del prototipo utiliza un espacio de claves de prueba vacío. La lectura del formato antiguo generará un error; no es posible eliminar directamente las líneas de progreso y volver a ejecutar los lotes anteriores.

Los datos en memoria no enviados, la recopilación repetida del mismo evento por varios nodos y la reejecución con un número de lote distinto tras un reinicio deben ser calibrados por el sistema upstream. Los datos estimados no se incluyen directamente en la liquidación.

## Ejemplo de lectura

`examples/read_cpu.rs` muestra cómo un backend fiable lee un intervalo ya confirmado. El ejemplo solo lee el espacio de claves existente y no crea recursos. Los usuarios downstream deben consultar a través de la interfaz de facturación de solo lectura autorizada, sin distribuir credenciales de TiKV.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

La salida enumera primero el progreso de los nodos cuyo nombre comienza por `source`; a continuación, cada fila muestra, en orden, el número de usuario de la base de datos y los nanosegundos de CPU. El número de usuario cero indica que no está asignado. Los números de hora se cuentan desde la época Unix; en el ejemplo, el tiempo de confirmación debe sustituirse por la fecha límite real en que la fuente informó de todos los datos.
