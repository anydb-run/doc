# anydb_store

Emmagazinament de files i enrutament de transaccions d'anydb.

Les dades de fila s'codifiquen segons TiKV Row Format v2 amb una suma de control CRC32; a `values` hi ha la càrrega v2 sense etiquetes (els enters en little-endian amb amplitud mínima, els reals amb codificació comparable de 8 bytes, el text i els vectors com a bytes en brut), alineat amb `write_v2_as_datum` de TiKV, i els bytes de control es calculen segons l'especificació d'`encode_for_checksum` amb `i64_le`, `u64_le`, `u32_le(len) || raw`. La suma de control es recalcula directament sobre el fragment de la càrrega en brut, i la projecció de columnes parcials no descodifica ni copia columnes no sol·licitades. En la lectura, es projecta segons la màscara de columnes; les columnes absents prenen automàticament `ColumnMeta::default_val`, de manera que `ADD COLUMN DEFAULT <constant>` no requereix reescriure les files existents.

Cada clau de lectura/escriptura de les taules compartides de Mode A porta `_scope_id`, i l'interval d'exploració queda delimitat a `[0x04 || scope, 0x04 || (scope + 1))`, de manera que entre organitzacions no hi ha lectures creuades.

La capa de transaccions gestiona de forma unificada tres formes: pessimista, optimista i en pipeline: els bloquejos puntuals de clau única utilitzen `WakeUpModeForceLock` i els bloquejos per lot de diverses claus utilitzen `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` es mapegen com a bloqueig compartit de TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` es mapegen com a bloqueig exclusiu, tots dos admeten `NOWAIT` i `SKIP LOCKED`.

`READ COMMITTED` activa `RcCheckTs` per defecte: els conflictes es reintenten de forma acotada dins de `TimeoutBudget`; l'exploració paginada reinicia tota l'exploració en refrescar el timestamp, per evitar que una mateixa instrucció vegi captures diferents entre pàgines.

`SAVEPOINT` desa a la capa de superposició local, per profunditat, les escriptures, les `NOTIFY` i la intensitat de bloqueig de cada clau; el restabliment d'una subtransacció només allibera els bloquejos de fila afegits en aquesta capa; quan aquesta capa escala un bloqueig compartit extern a exclusiu, el restabliment el degrada de nou a compartit, sense alterar el bloqueig extern. Els bloquejos pendent d'alliberament es dedueixen mitjançant un conjunt hash, i el cost del restabliment és proporcional al nombre de bloquejos d'aquesta capa.

`SERIALIZABLE` valida mitjançant `Mutation::Lock` de les claus de lectura puntual i la fila de versió `SYS_SSI_EPOCH` a nivell de taula, i en el moment de la commet rebutja les escriptures esbiaixades concurrents tornant `40001`. Tant els bloquejos del conjunt de lectura com la preescriptura de la fila d'època porten `DoConstraintCheck`, per evitar que TiKV 9 ometi la comprovació de conflictes de versió. En cridar directament `SqlTxn::scan*`, s'inscriu l'època per prefix d'interval: les claus primàries sense signe o amb manill comú no es distingeixen en bytes de l'abast de Mode A, per tant s'inscriuen simultàniament dos èpoques, una sense abast i una amb abast candidat, per evitar que una exploració de Mode B omiti lectures fantasma a nivell de taula. L'època d'una mateixa taula o abast només es llegeix una vegada.

## Ús

El següent exemple activa el tret `mock` i controla directament un clúster simulat dins del procés:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Les escriptures es mantenen a la capa de superposició local i només entren a TiKV en el moment de la commet.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interfície

### Emmagazinament de files

- `TableStore::new`: lliga la descripció de la taula i les columnes de clau primària, i valida el número de taula física i l'abast de Mode A.
- `TableStore::row_key`, `row_range`: clau de fila i interval amb abast.
- `TableStore::get`, `batch_get`, `scan`: lectura per màscara de columnes, omplint les columnes absents amb el valor per defecte del catàleg; `batch_get` consulta primer la capa de superposició de la transacció i agrupa les restes de claus en una única lectura per lot de captura, per al retrocés a taula de `BatchPointGet` i `IndexLookUp`.
- `TableStore::scan_index`: exploració d'índex secundari; sota `SERIALIZABLE` s'inscriu simultàniament la versió del predicat a nivell de taula. L'interval de claus converteix els extrems `Included` / `Excluded` en fronteres d'exploració semiobertes.
- `TableStore::put_row`, `insert`, `update`, `delete`: escriptura i manteniment d'índex secundari; `put_row` no manté l'índex; quan `tier_policy` rebutja l'escriptura, es retorna `Error::ReadOnlyTier` (`25006`). `insert` adosa `Assertion::NotExist` a la clau de fila primària i a les claus d'índex únic no degradades a `NULL`, i la inserció duplicada és rebutjada per la preescriptura. L'eliminació i l'actualització reutilitzen la longitud de fila en brut ja llegida; l'eliminació només descodifica les columnes necessàries per a la clau i el predicat; l'eliminació d'índex cobert només construeix la clau amb `IndexSpec::key_of`, de manera que les columnes `INCLUDE` no cal que entrin a la projecció d'eliminació.
- `TableStore::prepare_backfill`: genera una especificació d'índex reutilitzable per a la creació en línia, per al reemplenament DDL fila a fila.
- `encode_row`, `decode_row`: codificació i descodificació Row v2; càrrega sense etiquetes, `decode_row` recalcula el CRC32 sobre la càrrega en brut segons l'especificació de TiKV.

### Transaccions

- `SqlTxn::begin_mock`, `begin_tikv`: crea una transacció; `SqlTxnCfg` especifica el nivell d'aïllament, el mode de concurrència, `txn_source` i el pressupost de temps d'espera. `begin_mock` només es compila amb el tret `mock` habilitat; la construcció de producció per defecte no incorpora un clúster simulat dins del procés.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: la lectura puntual consulta primer la capa de superposició i després la captura de TiKV; `batch_get` només envia a una lectura per lot de captura les claus que no coincideixen amb la capa de superposició; l'exploració llegeix per pàgines i fusiona les escriptures locals, les eliminacions locals no fan que el resultat sigui inferior a `limit`; l'exploració per interval després d'una escriptura en pipeline retorna no admès.
- `SqlTxn::lock_key_li`, `get_for_update`: bloqueig segons `LockStrength` i `LockWait`; `NoWait` retorna `55P03` i `SkipLocked` omé les claus en conflicte.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: búfer d'escriptures i notificacions de subtransaccions; la profunditat bàsica no registra el diari de desfer de les capes de superposició superiors, `RELEASE` i `ROLLBACK TO` extreuen directament el registre de la subtransacció i l'integren a la capa pare, sense fer còpies per a cada clau.
- `SqlTxn::flush_chunk`: només s'activa l'escriptura en canonada quan no hi ha bloquejos pessimistes ni punts de conservació; després de l'escriptura, es rebutja `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: abans de la confirmació s'executa la validació SSI; el rebobinat allibera immediatament tots els bloquejos. El TiKV real utilitza el conjunt de lectures puntuals `RcCheckTs` sobre `start_ts` per detectar en un sol cop els compromisos concurrents, sense demanar marques de temps addicionals a PD; l'emulador consulta la taula de versions local.
- `SqlTxn::attach_schema_validator`: connecta la prova de lloguer local del node; si el lloguer és vàlid i la versió coincideix, el compromís omet la lectura del catàleg; si ha caducat o la versió no coincideix, es retorna a la comprovació autoritzada de la tanca del catàleg.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: registren `UsageDelta` (bytes de files, bytes d'índex, nombre de files escrites) segons la profunditat del punt de conservació; `RELEASE` els fusiona, `ROLLBACK TO` els descarta, i només es pleguen a `TxnOutcome.usage` en `COMMIT`.

### Estat i errors

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; després d'un error només es permet el rebobinat, codi d'error `25P02`.
- `Error::sqlstate`: `40001` fallada de serialització, `55P03` bloqueig no disponible, `57014` temps d'execució de l'enunciat exhaurit, `25P04` temps d'execució de la transacció exhaurit, `25P03` temps d'inactivitat dins la transacció exhaurit, `25006` jerarquia de només lectura, `0A000` no admissible; els errors de catàleg i d'índex empaquetats mantenen el seu propi SQLSTATE i coincideixen amb `to_pg_diag().sqlstate`.
