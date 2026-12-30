# anydb_fts

As tres capacidades secundarias de anydb: busca de texto completo, seguridade a nivel de fila e notificacións de eventos do clúster.

Os tres subsistemas son independentes entre si e están deseñados segundo o principio de propiedade dun único núcleo: as sesións, a caché de plans e os identificadores de almacenamento non se comparten entre fíos; entre núcleos só se transmiten mensaxes mediante `hio_mesh`.

## Busca de texto completo

`TsVector` garda os tokens ordenados segundo a orde lexicográfica, así como as súas posicións e pesos; `TsQuery` admite `&`, `|`, `!` e frases posicionais con `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

A configuración en inglés descarta as palabras de parada, pero o contador de posicións continúa normalmente; por iso, a distancia entre palabras separadas por palabras de parada nunha frase coincide coa de PostgreSQL. A tokenización só converte a minúsculas os caracteres ASCII; os caracteres multibyte consérvanse tal cal.

O índice invertido non almacena unha lista de publicacións enteira nunha única clave. Todas as filas comparten o prefixo `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` permite que motores non SQL empreguen o prefixo lóxico `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || fragmento u48`: fragmento comprimido, cun valor de tipo `roaring::RoaringBitmap`; cada fragmento contén como máximo `2^16` desplazamentos de documentos.
- `\x02 || doc_id`: fila compacta que relaciona un documento cun identificador; `\x03 || tipo || identificador`: relación entre un identificador e o número do documento.
- `\x04 || token || \x01 || doc_id`: incremento de `+1` / `-1` para escrituras en liña.
- `\x06 || doc_id`: `tsvector` completo, que só se le cando se realizan comprobacións precisas de frases ou de ordenación.
- `\x07 || doc_id`: fila de estatísticas BM25, que codifica a lonxitude do documento e a frecuencia de cada token; así, a ordenación non precisa volver ler o vector completo.

Os números de documento son asignados pola secuencia `GinDoc` de `anydb_autoid`; as reinicializacións, supresións e compresións nunca os retroceden.

A avaliación booleana primeiro compila a consulta nun programa posfixo e despois execútao iterativamente, sen crear un future empaquetado para cada nodo. `Not` escanea as filas dos documentos mediante un complemento en fluxo, sen materializar previamente todos os documentos; os termos negativos de `And` sústranse directamente dos resultados do termo anterior. A negación de frases e a negación ponderada aínda requiren comprobacións precisas segundo a posición ou o peso, polo que se conservan todos os candidatos e redúcense mediante a verificación de retorno á táboa. Esta verificación le os vectores e identificadores por páxinas segundo `SCAN_PAGE`, de modo que as consultas amplas non manteñan todos os vectores residentes ao mesmo tempo.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

En produción, `TiKvGinStore` vincula `GinStore` ao `SqlTxn` actual; cada método de lectura ou escritura comprueba e aplica primeiro o `TimeoutBudget` do chamador, e se o orzamento de tempo esgota antes de enviar as solicitudes por lotes, devolve `Error::Timeout`. O resto da implementación de `GinStore` pode empregarse para integracións incrustadas e probas.

## Seguridade a nivel de fila

`RlsPolicy` corresponde a unha fila de `pg_policy`. `RlsPlanner::compile` compila unha `RlsRequest` en `using`, `check`, unha barreira de seguridade e unha clave para a caché de plans.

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

A combinación das regras segue a mesma lóxica que PostgreSQL: as políticas `PERMISSIVE` aplícanse primeiro mediante `OR`, as `RESTRICTIVE` mediante `AND`, e os dous grupos combínanse con `AND`. Se non hai ningunha política aplicable de tipo permisivo, o acceso rexeítase por defecto. Un `role_li` baleiro na política indica `PUBLIC`.

`WITH CHECK` abrangue `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` e `COPY FROM`. Se unha instrución de actualización non inclúe `WITH CHECK`, recorre a `USING`. Unha comprobación fallida devolve `Error::RlsViolation`, con SQLSTATE `42501`; o informe de erro indica a primeira política que contribuíu realmente á expresión `WITH CHECK`, non as que só participaron en `USING` ou se empregaron unicamente para `SELECT`.

A barreira `LEAKPROOF` divide o predicado da política en dúas partes:

- `barrier.pushdown` só contén expresións leakproof, polo que se pode empuxar con seguridade ata o almacenamento ou o índice;
- `barrier.local` contén o resto das expresións e debe avaliarse por riba da barreira.

As condicións non leakproof proporcionadas polo usuario nunca se executan antes dos predicados da política; en `1 / (secret - 10)` non se poden ver as filas ocultadas pola política. `AND` divídese termo a termo; se calquera rama dun `OR` non é leakproof, todo o `OR` permanece no ámbito local.


A clave da caché de plans `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` inclúe o rol válido tras resolver o contexto de seguridade da vista, así como o ámbito do modo A incorporado de forma fixa ao predicado. As vistas `SECURITY DEFINER` emparellan as políticas co rol propietario e transportan explicitamente, mediante `SecurityMode::definer`, os indicadores `bypass_rls`/`is_owner` do propietario; por iso, nin sequera os chamadores con `BYPASSRLS` ou coa identidade do propietario da táboa poden elevar os privilexios desa función. `SECURITY INVOKER` emprega os propios indicadores do chamador.

`INSERT ... ON CONFLICT DO UPDATE` e `MERGE` poden executar varias ramas dentro dunha única instrución. `RlsPlan::branch_check_li` e `branch_using_li` conservan predicados independentes para cada acción; `enforce_branch` e `visible_branch` só compróban as ramas realmente executadas, mentres que `enforce` conserva o `AND` conservador de todas as ramas.

`FilterPlan::barrier` indica se, tras combinar os predicados da política coas condicións do usuario, aínda se precisa unha barreira; mesmo se todos os predicados da política son leakproof, este indicador segue sendo verdadeiro se algunha condición do usuario non o é.

## Notificacións do clúster

`NotifyBuffer` garda temporalmente os `NOTIFY` dentro dunha transacción:

- límite de 8000 bytes para a carga útil e de 63 bytes para o nome do canal;
- eliminación de duplicados de `(canal, carga útil)` dentro da mesma transacción;
- `SAVEPOINT` rexistra a profundidade; `RELEASE` fusiona as notificacións das capas internas coa capa pai, mentres que `ROLLBACK TO` só descarta as capas internas;
- Só cando a parte chamadora executa `COMMIT`, `commit_buffer` escribe a notificación de supervivencia no `MutationOverlay` da mesma transacción.

A chave de `SYS_NOTIFY_LOG` é:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Todos os escaneos e o GC comezan polo prefixo `(org_id, database_id)` e non son visibles entre organizacións. Os intervalos temporais divídense en segmentos de 60 segundos segundo os milisegundos físicos do TSO; o GC só elimina intervalos completos e non toca o actual.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

Ao construírse, `NotifyHub` recibe o `now_tso` de inicio e comeza a subscrición desde esa marca temporal, sen reproducir histórico anterior. Cada chamada a `poll` volve escanear desde ese nivel e elimina duplicados segundo a chave persistente: as chaves ordénanse por `start_ts`, pero as transaccións son visibles segundo a orde de confirmación; se se empregase a orde das chaves como nivel, as transaccións longas confirmadas máis tarde quedarían omitidas permanentemente. O conxunto de desduplicación é o custo desta corrección; `advance_since_ts` avanza o nivel ata o límite de confirmación seguro para o GC e elimina todas as chaves por debaixo del, mantendo así acoutado o tamaño do conxunto en subscricións prolongadas.

`poll` insire o fotograma `'A'` na cola da sesión de destino e, a través do `CoreWakeGate` de `WakeMatrix`, esperta o Worker Core correspondente; os núcleos en execución non xeran chamadas ao sistema, e só o bordo de entrada ao repouso provoca realmente o espertar. `drain_core_frame_li` entrega todos os fotogramas pendentes dun núcleo ao Infra Core, que os envía mediante a mesh; finalmente, `SessionNotifyQueue` queda en mans do propio Worker Core, que a libera chamando a `ready_for_query`.

Os fotogramas de cada sesión só se emiten no bordo de `ReadyForQuery('I')`. Nos bordos `T` ou `E` continúan en caché, polo que as notificacións non se intercalan no medio de varias liñas de `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Restriccións de uso

- Un índice e un conxunto de subscricións de canais pertencen a un único núcleo; os escritores non comparten memoria e a entrega entre núcleos faise mediante `hio_mesh`.
- As posicións de documento represéntanse con `u16`, o que permite indicar 16383 posicións de tokens nun único documento.
- A tokenización só normaliza as maiúsculas e minúsculas ASCII; o tokenizador non realiza stemming e a configuración `english` só filtra as palabras vacías.
- Os operandos das frases posicionais deben ser tokens ou cadeas de frases; as subexpresións booleanas que participan en `<->` non poden proporcionar intervalos de posición.
- `NotifyHub` subscríbese segundo o nivel a escala do Hub e garante que non se perdan transaccións confirmadas tarde mediante a desduplicación por chave; o rexistro persistente non constitúe pola súa propia banda unha cola de orde de confirmación.
- `drain_core_frame_li` é o punto de entrega entre núcleos: os fotogramas saen do mapeo do Hub e, a través da mesh, chegan ao Worker que posúe a sesión.
- O GC opera por intervalos temporais completos e non limpa por adiantado o intervalo actual.

## Probas

`engine/fts/tests/` abrangue:

- Intersección de termos frecuentes entre particións e fusión mediante compresión. As probas comezan a asignar identificadores de documento antes dos límites entre particións e verifican a fusión automática, o baleirado manual dos incrementais e a consistencia dos conxuntos de coincidencias antes e despois da fusión;
- Expresión `<->` e distancia `<N>`, lapidas e reconstrución;
- Combinación RLS laxa/estricta, rexeitamento por defecto, `42501` de `WITH CHECK`, verificación de ramas de ON CONFLICT/`MERGE`, barreira `LEAKPROOF`, ámbito do modo A e clave de caché do plan;
- Deduplicación de notificacións, reversión de `SAVEPOINT`, rexistro de compromiso/reversión, illamento de organizacións e bases de datos, non reprodución do historial de inicio, transaccións de compromiso tardío, entrego de fotogramas entre núcleos, activación de núcleos en repouso, límites de fotograma de `ReadyForQuery('I')`.
