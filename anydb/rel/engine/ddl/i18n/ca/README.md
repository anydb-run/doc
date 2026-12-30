# anydb_ddl

Capa de DDL en línia i de renovació de vistes materialitzades d'anydb.

`DdlJob` es distribueix per diverses fraccions de `SYS_DDL_JOB` segons `hash64(org_id)`; les operacions `CREATE`, `ALTER` i `DROP` de cada organització utilitzen la seva pròpia clau, sense pany global ni files calentes.

`TRUNCATE` i `DROP TABLE` només intercanvien el número de taula física o l'àmbit, eliminen la descripció de la taula i insereixen els antics intervals de files i tots els intervals d'índex a la cua de GC, tot dins d'una transacció de catàleg. La destrucció d'intervalls la gestiona el `GcCoordinator` de cada Keyspace: només s'invoca `unsafe_destroy_range` quan tant el punt segur de GC de l'API v2 de PD com el punt segur del servei han superat `drop_ts`, de manera que el temps de tràmit del pla de davant no depèn de la mida de la taula.

`CREATE INDEX` avança per quatre etapes: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; a partir de `WriteOnly` les noves escriptures mantenen l'índex, durant `WriteReorg` es reomplen les files existents amb transaccions acotades, i només `Public` és visible per a l'optimitzador; el progrés de cada etapa s'escriu a `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <constant>` només actualitza `ColumnMeta::default_val` i incrementa `table_version`; el costat de lectura omple la columna amb el valor per defecte, sense escaneig. Els valors per defecte volàtils com `random()` o seqüències es reomplen per lots acotats.

`ALTER TABLE` només reescriu la descripció del catàleg i el mapeig OID; queda prohibit canviar el número de taula física o l'àmbit; per canviar la identitat física cal fer servir `TRUNCATE`.

Les taules Mode A amb Region compartit fan servir `StaleRead(target_ts)` amb escriptura de diferències de transaccions, sense congelar el Region; només les taules físiques exclusives, amb autorització d'administrador i `target_ts >= gc_safe_point`, invoquen el flashback a nivell de Region.

Les vistes materialitzades admeten renovació completa amb intercanvi atòmic de taules, així com renovació concurrent basada en unió externa per clau única. La renovació concurrent llegeix per pàgines segons la clau única els punts de snapshot de cada costat, compromet la diferència mínima amb transaccions acotades, sense carregar cap snapshot sencer a memòria. El manteniment incremental per CDC només admet consultes algebraicament mantenibles, i utilitza el lloguer d'escriptor únic de `SYS_IVM_LEASE` per delimitar la renovació en múltiples nodes.

Totes les escriptures al catàleg es comprometen en la mateixa transacció que el seu `commit_ts`; els canvis estructurals i el DML observats pel CDC s'ordenen estrictament per ordre de compromís.

## Ús

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // El DDL de la mateixa organització és serial; les altres fraccions no es veuen afectades.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interfície

### Cua de fraccions

- `DdlQueue::new`, `shard_of`: dispersa per fracció fixa segons la organització.
- `DdlQueue::submit`, `next`, `pending`, `complete`: escriu, llegeix i elimina tasques dins de la fracció.
- `DdlQueue::try_lease`: lloga una sola fracció; fraccions diferents poden estar llogades simultàniament.

### Reconstrucció i recollida de taules

- `DdlExecutor::truncate_table`: el Mode B assigna un nou número de taula física, el Mode A avança l'àmbit, i retorna la tasca de GC corresponent als antics intervals.
- `DdlExecutor::drop_table`: elimina la descripció de la taula i el mapeig OID, i registra tots els intervals.
- `DdlExecutor::alter_table`: incrementa la versió de la taula i reescriu atòmicament la descripció i el mapeig OID; els canvis d'identitat física se'n rebutgen.
- `DdlExecutor::create_index`: crea índex en línia, retorna la descripció final, el nombre de files reomplertes, el `job_id` i la fracció; en cas de fallada, marca la tasca com a `Failed`, de manera que les etapes ja compromeses es poden reprendre.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` i `TRUNCATE` posen a zero el comptador de bytes lògics de la taula afectada en el compromís; el costat de facturació no ha d'esperar la concordança de derivació.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: elimina intervals només quan el punt segur ha superat `drop_ts`.
- `GcQueue::acquire_lease`: adquireix o renova el lloguer mitjançant comparació i escriptura d'una línia del catàleg; en concorrència, només un nucli reix, i els lloguers caducats es delimiten amb un `lease_epoch` més alt.
- `prefix_next`, `table_range`: límit superior d'interval sense desbordament; quan arriba a `i64::MAX`, finalitza amb `b'u'`.

### Columnes i recuperació

- `DdlExecutor::add_column`: els valors per defecte constants s'escriuen directament al catàleg; els valors per defecte volàtils retornen un `BackfillJob`.
- `DdlExecutor::run_backfill`: divideix les tasques d'escaneig segons la memòria cau local de Region i reescriu les files existents per lots; les peticions porten `not_fill_cache` i l'origen `internal_ddl`, en cas de conflicte d'escriptura es redueix el lot i es reintenta, entre bucles es cedeix cooperativament l'agenda, i el conjunt està acotat per `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: escaneig amb `StaleRead` i escriptura de diferències; les files i tots els índexs secundaris es restableixen en la mateixa transacció, sense congelar el Region.
- `DdlExecutor::flashback_isolated`: valida l'autorització d'administrador i el punt segur abans d'invocar `RegionFlashbackHook`.
- `load_table`: llegeix la descripció de taula més recent segons la clau d'objecte del catàleg.

### Vistes materialitzades i manteniment incremental

- `MatView`: identificador de la vista, nom, taula física visible, generació de renovació monòtona, si està omplerta i llista d'índexs únics candidats; `MatView::new` crea una vista omplerta, `MatView::new_without_data` n'crea una sense omplir.
- `UniqueIndex`, `UniqueIndexSpec`: descripció de l'índex únic necessari per a la renovació concurrent; només es poden utilitzar per al correspondre de diferències els índexs únics de columna senzilla vàlids, no parcials, no diferits ni basats en expressions.
- `validate_concurrent`: rebutja la renovació concurrent de vistes no omplertes o sense un índex únic adequat, i retorna `55000`.
- `refresh_full`: intercanvia atòmicament `phys_table_id`, entrega l'interval de la taula antiga a `DestroyHost` per a recollida diferida i avança la generació de renovació.
- `refresh_concurrently`: llegeix les instantànies nova i antiga per pàgines segons la clau única i envia les diferències mínimes mitjançant una transacció acotada; `begin_refresh` reserva primer la tanca d'actualització de la vista, i una segona actualització concurrent rep directament `RefreshEpochChanged`; si falla a mitjan camí, s'allibera la tanca i se marca la vista perquè necessiti una recàrrega completa, evitant que la taula visible quedi en un estat semiaactualitzat i sense marcar.
- `MatViewHost`: rol d'amfitrió de la substitució de taula, la marca de temps de lectura compartida, l'escaneig d'instantànies per pàgines, l'aplicació de diferències en una sola transacció i la reserva i alliberament de la tanca d'actualització en cas de fallida; l'aplicació de diferències ha de validar obligatòriament `expected_phys_table_id` i `expected_refresh_epoch`.
- `ViewShape`, `action_for`: determinen si una consulta es pot mantenir de manera incremental; el filtratge i la projecció d'una sola taula, les juntes internes acotades de claus primàries i forànies, i `COUNT`/`SUM`/`AVG` generen un `Delta`; en la resta de casos, es retrocedeix a una actualització completa.
- `ivm_lease_key`: el lloguer de manteniment incremental es troba a `SYS_IVM_LEASE`, i la clau està composta per l'organització, la base de dades i la vista.
- `acquire`, `renew`, `mark_applied`, `release`: mantenen el lloguer mitjançant comparació i escriptura; `acquire` rebutja el sentinel·la de propietari nul (retorna `22023`), el lloguer caducat és assumit per una epoch superior, i l'escriptor antic queda tanquejat a la següent escriptura.
