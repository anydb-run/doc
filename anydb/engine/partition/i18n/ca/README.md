# anydb_partition

Capa declarativa de particionament d'anydb.

`RANGE`, `LIST`, `HASH` i les subparticions multinivell comparteixen un únic directori de particions. Cada partició té un `phys_table_id` independent; `DROP PARTITION` només cal destruir un interval físic, i el temps d'execució no depèn del nombre històric de files.

El retall de particions no depèn de `TypePartitionTableScan`, que encara no està implementat a TiKV: el planificador primer retalla segons els predicats i després expandeix les particions afectades en un `Append` de concurrència acotada. El ruteig per interval és una cerca binària sobre límits continus; el ruteig per llista és una cerca d'una tupla normalitzada; i el ruteig per hash és una cerca per mòdul.

En un `UPDATE` entre particions, quan les taules físiques d'origen i destí són diferents, es prohibeix el commit en una fase i es recorre uniformement a una transacció Percolator. Per a l'actualització de vistes materialitzades i el manteniment incremental de CDC, vegeu `anydb_ddl`.

## Ús

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // Quan s'afecta una sola partició, només s'envia una única exploració; fins i tot quan s'afecten desenes de milers de particions, la finestra no supera el pressupost.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfície

### Directori de particions

- `SchemeCfg`, `PartitionScheme::new`: declaren la clau de partició, l'estratègia i la identitat de la taula arrel; durant la construcció es comproven l'amplada dels límits, el tipus i les superposicions.
- `PartitionMeta`: nom de la partició, número de taula lògica, número de taula física, cobertura opcional de `TierPolicy` i estat del cicle de vida.
- `PartitionDirectory::route`: rutes cap a les particions fulla segons la clau de partició de cada nivell, per a ús en `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: retalla segons `PartPred` i retorna una llista de fulles ordenada per interval; les particions `Detached` s'exclouen automàticament.
- `PartitionDirectory::attach`, `create_default`: abans d'afegir una partició nova, explora les files existents de la partició `DEFAULT` i rebutja l'operació si es detecta un límit nou o una partició explícita.
- `PartitionDirectory::set_tier_policy`: sobreescriu l'estratègia a nivell de taula per partició; les particions `Hash` rebutgen el particionament automàtic basat en intervals.
- `begin_detach`, `poll_detach`, `drop_partition`: eliminació en dues fases; primer es rebutgen les noves escriptures i s'espera que finalitzin les transaccions antigues d'aquella partició i de cada taula física fulla del seu subarbre; després es destrueixen aquestes taules físiques. En cas d'error, es poden tornar a cridar.
- `PartitionDirectory::publication_identity`: quan `publish_via_partition_root` és veritable, el número de taula lògica pren el de la taula arrel; el número de taula física sempre apunta a la partició fulla.

### Desplegament i aturada anticipada ordenada

- `FanoutBudget`: envolta la finestra adaptativa de `kv/flow`; `max_in_flight` determina el límit màxim de concurrència per finestra.
- `AppendPlan::execute`: envia les exploracions per finestres; el host les executa en paral·lel dins de cada finestra. El nombre de finestres creix linealment amb el nombre de particions, mentre que el nombre d'exploracions simultànies es manté acotat.
- `AppendPlan::execute_stream`: cada vegada que es completa una pàgina, l'entrega al cridador perquè la consumi, sense conservar files de particions anteriors; si el callback retorna `ControlFlow::Break`, s'atura immediatament, sense explorar les particions següents, i es comprova el pressupost de l'instrucció al començament de cada finestra.
- `OrderedAppendPlan`: quan `ORDER BY` comença amb la clau completa de partició per interval i no hi ha predicats de filtratge residuals, explora les particions en ordre i s'atura abans d'hora; per defecte, les particions predeterminades, les estratègies que no siguin per interval o les ordenacions no alineades tornen automàticament a un `Append` ordinari. Si no s'esgota la pàgina curta, es considera un incompliment del host.

### Mouiment de files entre particions

- `MovePlan`: rutes d'origen i destí, claus de partició de dos nivells, files antigues i noves amb els seus ítems d'índex, i restriccions d'unicitat que cal tornar a comprovar.
- `move_row`: bloqueja la fila antiga i comprova que els seus valors coincideixin amb els de la fila antiga del pla; elimina la fila antiga i els seus índexs, comprova els límits de destí i les restriccions d'unicitat, i insereix la fila nova i els seus índexs. Seguint l'ordre de PostgreSQL, activa `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` i `RETURNING`; l'esdeveniment `BEFORE UPDATE` inclou tant els valors OLD com els NEW. Si els valors bloquejats no coincideixen, retorna `40001` per evitar moure files que ja han estat modificades concurrentment.
- Quan les taules físiques d'origen i destí són diferents, `MoveTxnReq::forbid_one_pc` és sempre veritable; el backend continua retornant un error en cas de commit en una fase.
- `MoveHost`: el host `!Send` que gestiona els bloquejos dins de la transacció, la lectura i l'escriptura de files i índexs, la detecció d'unicitat i els desencadenadors.
