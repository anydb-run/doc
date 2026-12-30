# anydb_usage

Escrítese en lotes en TiKV o tempo de CPU e os cambios de almacenaxe de distintas organizacións. As solicitudes en primeiro plano só pasan os incrementos á cola local. Os servizos PostgreSQL e Valkey usan `UsageReceiver::into_metered` e só escriben os detalles de facturación e o progreso de envío. As métricas de diagnóstico, como papéis de conexión, tráfico de rede e contaxes de lectura e escritura, máisananse na vista en memoria do lado de administración.

## Resumo de CPU por usuario

Acumúlase os nanosegundos reais de CPU de fío por organización, motor, instancia de base de datos, hora UTC e número de usuario de base de datos. Cando varias conexións, papéis e nodos usan o mesmo número de usuario, agrúpanse. Diferentes organizacións, motores ou instancias de base de datos co mesmo número máisananse independentemente. As solicitudes sen número de usuario asignado van nun apartado separado. As solicitudes de sistema e as bases de datos de administración dedicadas non se cobran.

`TiKvUsageStore::cpu_usage` le o intervalo completo de horas dunha base de datos segundo `UsagePeriod`, incluído o inicio e excluído o final. Nunha lectura por rango de teclas con paginación lense os nanosegundos acumulados de todos os usuarios; no valor devolto, `None` indica uso sen asignar. O total da base de datos tómase como a suma de todos os detalles, sen almacenar nin cobrar unha copia adicional para a base de datos completa. A conversión de unidades faise só á saída; dúas instrucións de 500 nanosegundos cada unha suman 1 microsegundo.

`cpu_usage`, `storage_usage` e `database_usage` son interfaces de conciliación a baixo nivel que usan o intervalo indicado polo chamador. A emisión de facturas emprega `confirmed_usage`, verificando ao mesmo tempo o progreso persistente.

## Conciliación da base de datos completa

`TiKvUsageStore::database_usage` le CPU e capacidade da mesma instantánea de TiKV. A CPU só le o intervalo especificado. A capacidade léese a historia de cambios da base de datos por paginación, seguíndo o titular e a hora; o cambio neto anterior ao inicio do período úsase para restaurar o saldo. Entre páxinas só se conserva o estado de cálculo do titular actual e as lecturas xa agregadas por usuario.

Por exemplo, se o mes anterior escribíronse 24 bytes e o primeiro día deste mes non se fixo ningunha operación, durante todo o día segue a haber unha ocupación de 24 bytes·día. A lectura en fondo complementa o cálculo deste período; non é necesario escribir rexistros hora a hora para bases de datos inactivas. Os cambios históricos úsanse tamén para restaurar o saldo inicial e deben conservarse íntegros ata que se introduzan os rexistros de transito.

O valor devolto distin `Share` polo número de usuario. A CPU adxécase ao executor; a capacidade, ao titular. Os elementos sen asignar van nun apartado separado. A lectura do uso non se escribe en TiKV; canto máis cambios históricos haxa, máis lecturas se necesitan para o recálculo.

## Actualización

- `UsageCollector::flush_in` devolve o tempo ata o próximo envío. Cando un extremo de escritura rexistrado está ocioso, só espera o seguinte punto en hora UTC; non se inicia un temporizador separado para cada organización. Todas as organizacións do mesmo coletor comparten un prazo límite común.
- Os detalles e o progreso de escritura de PostgreSQL están en `<prefix>_pg`; os de Valkey, en `<prefix>_valkey`. Os cambios en cada espazo de teclas de destino ordéñanse por tecla e envíanse en bloques. Ao reintentar un lote xa enviado, omíttense os bloques completados. O intervalo de reintento é o menor entre o período configurado e 5 segundos; non hai que esperar novas solicitudes.
- Nun despliegue misto, PostgreSQL e Valkey cada un resume o uso de todos os núcleos de traballo. Comparten a vista do lado de administración, pero rexistran o progreso de envío independentemente. A vista de administración só é para observación; non pode volverse a imputar.

Cando a cola está chea, PostgreSQL reintenta antes da seguinte medida. Se o reintento segue cheo, rexeitánselle novas instrucións para evitar que un chamador embebido espere dentro da mesma tarefa a que se bale a súa propia cola. Valkey, ao cambiar de identidade ou de base de datos, conserva a asignación anterior e agarda a que haxa espazo na cola antes de entregar. O tempo de espera non se conta na CPU. Cando falla a persistencia e os detalles de CPU pendentes de escribir alcanzan o limiar, o coletor pausa a toma de novos datos da cola e reenvía o lote orixinal. Ao detenerse PostgreSQL, `finish_input` recupera os datos restantes da cola e envíase o último lote. O reintento de lotes só pode procesar rexistros aúnda recuperables; non se poden recuperar datos en memoria non enviados antes dun remate anómalo do proceso.

## Só escribir o uso de almacenaxe que cambiou

Cada proceso acumula independentemente os cambios locais de capacidade. A CPU envíasese en lotes cada minuto por defecto. Cando o cambio neto de almacenaxe alcanza 128 MB, envíase na fronteira do minuto. Os demais cambios agardan o seguinte punto en hora UTC. As bases de datos sen cambios non xeran rexistros. Un remate normal, unha actualización explícita ou a presión de capacidade poden anticipar o envío.

## Desduplicación multinodo

Só se desduplican reintentos do mesmo lote. Dous nodos que consuman cada un 5 milisegundos suman 10 milisegundos, aínda que o valor sexa idéntico. Se cada un aumenta 80 MB, cada cal queda no seu equipo agardando o punto en hora UTC para enviar; non se inicia ningunha consulta entre nodos para determinar se se superan 128 MB.

Se dous nodos aumentan cada un 128 MB, o total debe ser 256 MB. TiKV le nunha mesma transacción en lote o progreso de envío e as liñas modificadas, e escribe de forma atómica despois de mergalos. Un reintento por tempo esgotado reutiliza o número de lote orixinal. Os bloques xa enviados omíttense; os que teñen conflito reléxense. Cada extremo de escritura debe ter un número de nodo independente; un mesmo cambio de negocio só se entrega a un extremo de escritura.

- A estimación local usa o cambio neto reportado pola sesión, asignado á hora segundo o momento da recollida. PostgreSQL conta provisionalmente os datos das liñas; na eliminación de índices fáltase o tamaño completo do valor orixinal. Valkey calcula a diferenza neta segundo a lonxitude anterior que le a transacción de escritura; ao establecer en lote teclas co mesmo nome, só se conta o último valor. A capacidade de asignación descoñecida vai nun apartado separado. Os cambios xa compensados antes do reporte da sesión non se poden restaurar.
- Cando se pode obter cada cambio, úsase `StorageBatch::record` pasando o titular, a hora de envío e os bytes antes e despois do cambio. Chámase a `advance` polo minuto confirmado pola fonte e despois a `flush` do coletor. Para un mesmo conxunto de cambios só se elixe unha fonte.
- `TiKvUsageStore::storage_usage` devolve a capacidade final e os bytes·milisegundos acumulados, baseándose na capacidade inicial e no intervalo de horas completas confirmado. A consulta salta os períodos de inactividade e calcula directamente polo saldo e o intervalo. Se se engaden 100 MB e se balea media hora despois, e ambos os cambios están reportados, cúntanse 50 MB·hora.

## Determinar se está completo o reporte

Cada nodo de cada motor reutiliza unha liña para o progreso de envío. Ao iniciarse o servizo, chámase a `register_writer` para rexistrar en TiKV a marca de tempo do proceso actual. Os núcleos de traballo reciben solicitudes de negocio unha vez completado o rexistro. O número de lote increméntase independentemente por espazo de teclas de destino; ao reproducir non se depende da orde de procesamento doutros motores. Durante unha publicación en ronsel, cada extremo de escritura en execución simultánea precisa un número de nodo independente.

En cada punto en hora UTC, `flush_metered` procesa primeiro os datos xa en cola e só actualiza o progreso cando todos os bloques están enviados. Aínda que o nodo non teña uso, actualízase só esta liña. O coletor confirma segundo os incrementos entregados. A CPU entregada despois de pechar o período imputase a unha hora aúnda non pechada; a estimación de capacidade imputase no momento da recollida. Non se poden restaurar cambios aúnda non entregados ou xa compensados.

`source_progress` devolve o número de nodo e o estado. As horas son o valor límite que non está incluído no intervalo confirmado.

- `Starting` indica que o número de nodo está rexistrado e que se está a verificar a hora de confirmación dos nodos deste motor. Neste momento non se pode escribir uso. Se a verificación falla, pode reintentarse co mesmo número de nodo; non se crea ningunha fenda sen causa.
- `Active` indica que se permite a escritura. Despois dun corte do nodo, o progreso queda no lugar da última confirmación.
- `Closed` indica que se completou a submisión de detención. Mentres haxa escritores, non convén agardar polos nodos pechados. Cando estean todos pechados, lerase como máximo a última hora enteira confirmada.
- `Gap` indica unha toma anómala, unha detención sen esgotar ou a perda dun rexistro de capacidade. Pódese seguir recollendo; un reinicio non elimina automaticamente o laguío.
- `Unknown` indica que hai escrituras sen rexistrar. Se non existe ningún rexistro ou a fonte é descoñecida, rexeítase a confirmación.

`confirmed_usage` lée na mesma instantánea de TiKV todos os nodos dese motor e o uso de cada base de datos individual. A hora de confirmación adótase como o mínimo entre os nodos activos e os que non informaron. Un nodo rexistrado só pode poñerlle un límite a esta hora; non pode probar por si só que o uso é cero. Un laguío dun nodo impide que todas as organizacións do mesmo motor publiquen períodos subsecuentes. Ao diagnosticar, primeiro revíse o número de nodo, a hora e os detalles orixinais; consérvase o progreso de submisión; e súspense a liquidación dos períodos afectados. A reparación dos laguíos e a reconfirmación aínda non están conectadas.

Nesta versión axustouse o formato binario do progreso de submisión. A integración

Datos en memoria sen commitar, a recollida duplicada do mesmo evento por varios nós e a reprodución con novos números de lote tras a reiniciación requiren calibración do fluxo ascendente. Os datos estimados non se liquidan directamente.

## Exemplo de lectura

`examples/read_cpu.rs` illustra unha lectura fiable en segundo plano dun intervalo xa confirmado. O exemplo só le o espazo de chaves existente e non crea recursos. Os usuarios a aval deben consultar a través da interface de facturación de só lectura autorizada, sen distribuír credenciais de TiKV.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

A saída lista primeiro o progreso dos nós que comezan por `source` e, a continuación, cada liña presenta sucesivamente o número de usuario da base de datos e os nanosegundos de CPU. O número de usuario cero indica que non está asignado. Os identificadores de hora comzan desde a era Unix; o tempo de confirmación do exemplo debe substituírse polo prazo de reporte efectivamente completado pola fonte.
