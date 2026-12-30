# anydb_fts

Las tres capacidades secundarias de anydb: búsqueda de texto completo, seguridad a nivel de fila y notificaciones de eventos del clúster.

Los tres subsistemas son independientes entre sí y están diseñados con propiedad de un solo núcleo: las sesiones, el caché de planes y los manejadores de almacenamiento no se comparten entre hilos; entre núcleos solo se transmiten mensajes a través de `hio_mesh`.

## Búsqueda de texto completo

`TsVector` almacena los términos ordenados según el diccionario, sus posiciones y pesos; `TsQuery` admite `&`, `|`, `!` y frases posicionales con `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

La configuración en inglés elimina las palabras vacías, pero el recuento de posiciones continúa normalmente; por tanto, la distancia entre términos que atraviesan palabras vacías es coherente con PostgreSQL. La segmentación solo realiza la conversión a minúsculas ASCII; los caracteres multibyte se conservan según sus bytes originales.

El índice invertido no almacena una lista de publicaciones completa dentro de una única clave. Todas las filas comparten el prefijo `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` permite que motores distintos de SQL sustituyan este prefijo por la lógica `v{org}{db}V{ver}`:

- `\x00 || término || \x01 || fragmento u48`: fragmento comprimido cuyo valor es `roaring::RoaringBitmap`; cada fragmento contiene como máximo `2^16` desplazamientos de documentos.
- `\x02 || doc_id`: fila compacta que relaciona un documento con su manejador; `\x03 || tipo || manejador`: relación entre un manejador y el identificador del documento.
- `\x04 || término || \x01 || doc_id`: incremento de `+1` / `-1` registrado durante las escrituras en línea.
- `\x06 || doc_id`: `tsvector` completo, que solo se lee cuando se comprueban frases o se realizan verificaciones de ordenamiento precisas.
- `\x07 || doc_id`: fila de estadísticas BM25, que codifica la longitud del documento y la frecuencia de cada término, de modo que el ordenamiento no requiere volver a leer el vector completo.

Los identificadores de documento son asignados por la secuencia `GinDoc` de `anydb_autoid`; los reinicios, los borrados y la compresión nunca los retroceden.

La evaluación booleana primero compila la consulta en un programa posfijo y luego lo ejecuta de forma iterativa, sin crear un future empaquetado para cada nodo. `Not` escanea las filas de documentos mediante un complemento en flujo, en lugar de materializar primero todos los documentos; los términos negativos de `And` se restan directamente de los resultados del término anterior. La negación de frases y la negación ponderada siguen requiriendo verificaciones precisas según la posición o el peso, por lo que se conservan todos los candidatos y se reducen mediante la verificación por consulta de tabla. Dicha verificación lee vectores y manejadores por páginas según `SCAN_PAGE`; las consultas amplias no mantienen todos los vectores residentes simultáneamente.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

En entornos de producción, `TiKvGinStore` vincula `GinStore` al `SqlTxn` actual; cada método de lectura o escritura comprueba y aplica primero el `TimeoutBudget` del llamador. Si el presupuesto de tiempo se agota antes de enviar las solicitudes por lotes, se devuelve `Error::Timeout`. El resto de la implementación de `GinStore` puede utilizarse para incrustaciones y pruebas.

## Seguridad a nivel de fila

`RlsPolicy` corresponde a una fila de `pg_policy`. `RlsPlanner::compile` compila una `RlsRequest` en `using`, `check`, una barrera de seguridad y una clave para el caché de planes.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Las reglas de combinación siguen la misma lógica que PostgreSQL: las políticas `PERMISSIVE` se combinan primero mediante `OR`, las políticas `RESTRICTIVE` mediante `AND`, y ambos grupos se combinan entre sí mediante `AND`. Si no hay ninguna política permisiva aplicable, el acceso se deniega por defecto. Un `role_li` vacío en una política indica `PUBLIC`.

`WITH CHECK` afecta a `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` y `COPY FROM`. Si una sentencia `UPDATE` no especifica `WITH CHECK`, se vuelve a `USING`. Una verificación fallida devuelve `Error::RlsViolation` con SQLSTATE `42501`; el informe de error indica la primera política que realmente aportó una expresión `WITH CHECK`, no las que solo participaron en `USING` o se emplearon únicamente en `SELECT`.

La barrera `LEAKPROOF` divide el predicado de la política en dos partes:

- `barrier.pushdown` solo contiene expresiones leakproof y puede desplazarse de forma segura hacia el almacenamiento o el índice;
- `barrier.local` contiene el resto de las expresiones y debe evaluarse por encima de la barrera.

Las condiciones no leakproof proporcionadas por el usuario nunca se ejecutan antes que el predicado de la política; en `1 / (secret - 10)` no se pueden ver las filas ocultas por la política. `AND` se descompone término por término; si un solo ramo de `OR` no es leakproof, todo el `OR` permanece en el ámbito local.


La clave del caché de planes `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` incluye el rol válido tras resolver el contexto de seguridad de la vista, así como el ámbito del modo A integrado en el predicado. Las vistas `SECURITY DEFINER` emparejan las políticas según el rol propietario y transportan explícitamente los indicadores `bypass_rls`/`is_owner` del propietario mediante `SecurityMode::definer`; por tanto, ni siquiera un llamador con `BYPASSRLS` o con la identidad del propietario de la tabla puede elevar los privilegios de dicha función. `SECURITY INVOKER` utiliza los propios indicadores del llamador.

Una única sentencia `INSERT ... ON CONFLICT DO UPDATE` o `MERGE` puede seguir varios ramos. `RlsPlan::branch_check_li` y `branch_using_li` conservan predicados independientes para cada acción; `enforce_branch` y `visible_branch` solo verifican los ramos efectivamente ejecutados, mientras que `enforce` conserva el `AND` conservador de todos los ramos.

`FilterPlan::barrier` indica si, tras combinar el predicado de la política con las condiciones del usuario, sigue siendo necesaria una barrera; aunque todas las políticas sean leakproof, esta bandera sigue siendo verdadera si alguna condición del usuario no lo es.

## Notificaciones del clúster

`NotifyBuffer` almacena temporalmente los `NOTIFY` dentro de una transacción:

- límite de 8000 bytes para la carga útil y de 63 bytes para el nombre del canal;
- duplicados eliminados dentro de la misma transacción según `(canal, carga útil)`;
- se registra la profundidad de los `SAVEPOINT`; `RELEASE` fusiona las notificaciones de los niveles internos con el nivel superior, mientras que `ROLLBACK TO` solo descarta las de los niveles internos;
- Solo cuando el llamador ejecuta `COMMIT`, `commit_buffer` escribe la notificación de supervivencia en el `MutationOverlay` de la misma transacción.

La clave de `SYS_NOTIFY_LOG` es:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Todos los escaneos y el GC inician desde el prefijo `(org_id, database_id)` y no son visibles entre organizaciones. Los intervalos temporales se dividen en segmentos de 60 segundos según los milisegundos físicos del TSO; el GC solo elimina los segmentos completos y no toca el segmento actual.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

Al construirse, `NotifyHub` recibe el `now_tso` inicial y comienza a suscribirse desde esa marca de tiempo, sin reproducir historial anterior. Cada llamada a `poll` vuelve a escanear desde ese nivel y elimina duplicados según la clave persistente: las claves se ordenan por `start_ts`, pero las transacciones son visibles en el orden de confirmación. Si se usara el orden de las claves como nivel, las transacciones largas confirmadas más tarde se omitirían permanentemente. El conjunto de desduplicación es el precio de esta corrección; `advance_since_ts` avanza el nivel hasta el umbral de confirmación seguro para el GC y elimina todas las claves por debajo de dicho umbral, manteniendo así acotado el tamaño del conjunto en suscripciones prolongadas.

`poll` coloca el frame `'A'` en la cola de la sesión objetivo y, a través de `CoreWakeGate` de `WakeMatrix`, despierta el Worker Core correspondiente; los núcleos en ejecución no generan llamadas al sistema, y solo el borde de entrada al estado de suspensión provoca un despertar real. `drain_core_frame_li` transfiere todos los frames pendientes de un núcleo al Infra Core, que los envía a través de la mesh; finalmente, `SessionNotifyQueue` es gestionada por el propio Worker Core, que la libera al llamar a `ready_for_query`.

Los frames de cada sesión solo se emiten en el límite de `ReadyForQuery('I')`. En los límites `T` o `E` continúan almacenándose en caché, de modo que las notificaciones no se intercalan en medio de varias `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Restricciones de uso

- Un índice y un conjunto de suscripciones a canales son propiedad de un único núcleo; los escritores no comparten memoria y la entrega entre núcleos se realiza a través de `hio_mesh`.
- Las posiciones de documento usan `u16`, lo que permite representar hasta 16383 posiciones de tokens en un documento.
- La tokenización solo normaliza las mayúsculas y minúsculas ASCII; el tokenizador no realiza lematización y la configuración `english` únicamente filtra palabras vacías.
- Los operandos de una frase posicional deben ser tokens o cadenas de frases; las subexpresiones booleanas que participan en `<->` no pueden proporcionar un intervalo de posición.
- `NotifyHub` se suscribe según el nivel del Hub y garantiza, mediante la desduplicación por clave, que no se pierdan transacciones confirmadas más tarde; el registro persistente en sí no constituye una cola de orden de confirmación.
- `drain_core_frame_li` es el punto de entrega entre núcleos: los frames salen del mapeo del Hub y, a través de la mesh, llegan al Worker que posee la sesión correspondiente.
- El GC opera por intervalos temporales completos y no limpia anticipadamente el intervalo actual.

## Pruebas

`engine/fts/tests/` cubre:

- Intersección de términos frecuentes entre fragmentos y fusión comprimida. La prueba asigna números de documento comenzando desde justo antes de los límites entre fragmentos y verifica la fusión automática, el vaciado incremental manual y la coherencia del conjunto de coincidencias antes y después de la fusión;
- Frases con `<->` y distancia `<N>`, tumbas y reconstrucción;
- Combinaciones laxas/estrictas de RLS, denegación por defecto, `42501` de `WITH CHECK`, validación de ramas de ON CONFLICT/`MERGE`, barrera `LEAKPROOF`, ámbito del modo A y clave de caché del plan;
- Desduplicación de notificaciones, reversión de `SAVEPOINT`, registro de escrituras en confirmación/reversión, aislamiento de organizaciones y bases de datos, ausencia de reproducción del historial inicial, transacciones confirmadas más tarde, entrega de frames entre núcleos, despertar de núcleos en suspensión y límites de frames de `ReadyForQuery('I')`.
