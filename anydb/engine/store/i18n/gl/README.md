# anydb_store

O almacenamento en liñas e o roteo de transaccións de anydb.

As liñas de datos codifícanse no TiKV Row Format v2 e inclúen unha verificación CRC32; `values` contén a carga v2 sen etiquetas (enteiros en ancho mínimo little-endian, coma flutuantes en codificación comparable de 8 bytes, texto e vectores en bytes crudos), en concordancia con TiKV `write_v2_as_datum`; os bytes de verificación calcúlanse segundo a norma `i64_le`, `u64_le`, `u32_le(len) || raw` de `encode_for_checksum`. A verificación recálcase directamente sobre o corte da carga cruda; unha proxección parcial de columnas non descodifica nin copia columnas non solicitadas. Na lectura, a proxección faise mediante unha máscara de columnas; as columnas ausentes adoptan automaticamente `ColumnMeta::default_val`, polo que `ADD COLUMN DEFAULT <constante>` non require reescribir as liñas existentes.

En táboas compartidas de Mode A, cada clave de lectura e escritura leva un `_scope_id`; os intervalos de exploración restrínxense a `[0x04 || scope, 0x04 || (scope + 1))`, de modo que non hai lecturas cruzadas entre organizacións.

A capa de transaccións controla de forma unificada tres modalidades — pesimista, optimista e liña de fluxo —: un peche de punto dunha clave emprega `WakeUpModeForceLock` e un peche por lotes de múltiples claves emprega `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` mapeanse a peches compartidos en TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` mapeanse a peches exclusivos; todos admiten `NOWAIT` e `SKIP LOCKED`.

`READ COMMITTED` activa por omisión `RcCheckTs`: os conflitos reintentan de forma acoutada dentro de `TimeoutBudget`; a exploración por páxinas reabre a exploración completa ao actualizar a marca de tempo, evitando que a mesma orde vea distintos instantes entre páxinas.

`SAVEPOINT` conserva no nivel superposto local, segundo a profundidade, as escritas, `NOTIFY` e a intensidade de peche de cada clave; o retorno dunha subtransacción só libera os peches de liña novos deste nivel; cando este nivel promove un peche compartido externo a exclusivo, o retorno revólveo a peche compartido e os peches externos non se modifican. Os peches pendentes de soltase deduplican cun conxunto hash e o custo do retorno é proporcional ao número de peches deste nivel.

`SERIALIZABLE` rexeita o sesgo de escrita concorrente no momento do envío mediante a validación do peche `Mutation::Lock` nas claves de lectura por punto e das liñas de versión `SYS_SSI_EPOCH` a nivel de táboa, devolvendo `40001`. Tanto o peche do conxunto de lectura como a escrita previa da liña de época levan `DoConstraintCheck`, evitando que TiKV 9 omita a comprobación de conflitos de versión. Ao chamar directamente a `SqlTxn::scan*`, regístrase a época segundo o prefixo do intervalo: as claves primarias sen signo ou cun manexo común e os ámbitos de Mode A non son distinguibles a nivel de bytes, polo que se rexistran simultaneamente dúas épocas — sen ámbito e o ámbito candidato — para evitar que unha exploración de Mode B deixe de detectar lecturas fantasma a nivel de táboa. A época dunha mesma táboa ou ámbito só se le unha vez.

## Uso

Os seguintes exemplos activan a característica `mock` e conducen directamente o clúster simulado dentro do proceso:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // As escritas permanecen no nivel superposto local; só entran en TiKV no momento do envío.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interface

### Almacenamento de liñas

- `TableStore::new`: vincula a descrición da táboa e as columnas da clave primaria; valida o número físico da táboa e o ámbito de Mode A.
- `TableStore::row_key` e `row_range`: clave de liña e intervalo cun ámbito.
- `TableStore::get`, `batch_get`, `scan`: lectura por máscara de columnas; as columnas ausentes completanse co valor predeterminado do catálogo; `batch_get` consulta primeiro o nivel superposto de transaccións e as restantes claves agréganse nunha lectura por lote de instantánea para o retroceso á táboa de `BatchPointGet` e `IndexLookUp`.
- `TableStore::scan_index`: exploración de índices secundarios; baixo `SERIALIZABLE` regístrase simultaneamente a versión do predicado a nivel de táboa. O intervalo de claves converte os extremos `Included` / `Excluded` en límites medioabertos de exploración.
- `TableStore::put_row`, `insert`, `update`, `delete`: escritura e mantemento de índices secundarios; `put_row` non mantén índices; cando `tier_policy` rexeita a escritura devólvese `Error::ReadOnlyTier` (`25006`). `insert` adxunta `Assertion::NotExist` á clave de liña principal e ás claves de índice único non degradadas `NULL`; a inserción duplicada réxase pola escrita previa. A borrado e actualización reutilizan a lonxitude cruda da liña xa lida; a borrado só descodifica a clave e as columnas necesarias para o predicado; a borrado de índice cuberto usa só `IndexSpec::key_of` para construir a clave, polo que as columnas `INCLUDE` non precisan entrar na proxección de borrado.
- `TableStore::prepare_backfill`: xera unha especificación de índice reutilizable para a creación de índices en liña, para que o llenado retroactivo DDL a pida liña a liña.
- `encode_row`, `decode_row`: codificación e descodificación Row v2; a carga sen etiquetas; `decode_row` recálcula o CRC32 da carga cruda segundo a norma de TiKV.

### Transaccións

- `SqlTxn::begin_mock`, `begin_tikv`: crean unha transacción; `SqlTxnCfg` especifica o nivel de illamento, o modo de concorrencia, `txn_source` e o orzamento de tempo de espera. `begin_mock` só se compila cando se activa a característica `mock`; a compilación para produción non inclúe por omisión o clúster simulado dentro do proceso.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: a lectura por punto consulta primeiro o nivel superposto e despois a instantánea de TiKV; `batch_get` só envía as claves que non acertaron no nivel superposto nunha lectura por lotes de instantánea; a exploración por páxinas le e mestura as escrituras locais; as borracións locais non fan que o resultado sexa menor que `limit`; a exploración por rango despois dunha escrición da liña de fluxo devólvese non soportada.
- `SqlTxn::lock_key_li`, `get_for_update`: pechan segundo `LockStrength` e `LockWait`; `NoWait` devolve `55P03` e `SkipLocked` omite as claves en conflito.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: escritas e búfer de notificacións de subtransaccións; a profundidade base non rexistra un log de revocación do nivel superposto; `RELEASE` e `ROLLBACK TO` extraen directamente as entradas do log de subtransaccións e incorpóranas ao nivel pai, sen clonar cada clave.
- `SqlTxn::flush_chunk`: só actícase a escritura en liña cando non hai bloqueos pesimistas nin puntos de gardado; despois da escritura, rexeítase `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: execútase a verificación SSI antes da confirmación; a reversión libera inmediatamente todos os bloqueos. O TiKV real usa un conxunto de lectura puntual `RcCheckTs` sobre o `start_ts` para detectar de contado as confirmacións concurrentes, sen solicitar un carimbo temporal adicional a PD; o emulador consulta a táboa de versións local.
- `SqlTxn::attach_schema_validator`: conéctase a proba de alugueiro local do nodo; se o alugueiro é válido e a versión coincide, a confirmación omite a lectura do catálogo; se caducou ou a versión non coincide, recórrese á comprobación autorizada da barreira do catálogo.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: rexístrase `UsageDelta` (bytes de filas, bytes de índice, filas escritas) segundo a profundidade do punto de gardado; `RELEASE` combínanos, `ROLLBACK TO` descártanos, e só se plegan en `TxnOutcome.usage` de `COMMIT`.

### Estado e erros

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; despois dun fallo só se permite a reversión, co código de erro `25P02`.
- `Error::sqlstate`: `40001` fallo de serialización, `55P03` bloqueo non dispoñible, `57014` esgotamento do tempo da instrución, `25P04` esgotamento do tempo da transacción, `25P03` esgotamento do tempo de inactividade dentro da transacción, `25006` estratificación de so lectura, `0A000` non compatible; os erros de catálogo e índice envoltos conservan o seu propio SQLSTATE, e coinciden con `to_pg_diag().sqlstate`.
