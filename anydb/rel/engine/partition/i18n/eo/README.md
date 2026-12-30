# anydb_partition

Deklara partiga nivelo de anydb.

`RANGE`, `LIST`, `HASH` kaj multnivelejaj subpartioj komparas unu partigkatalogon. Ĉiu partio havas sendependan `phys_table_id`; `DROP PARTITION` nur malkreas unu fizikan intervalon, kaj la daŭro ne rilatas al la historia vicnombreo.

Partigforprunado ne dependas de `TypePartitionTableScan`, kiu TiKV ankoraŭ ne realigis: la planilo unue forprunas laŭ predikatoj, poste disvolvas la trafitajn partiojn en `Append` kun limigita konkuremo. Intervala direktado estas dudarba serĉo sur kontinuasaj randoj, lista direktado estas unufoja normaligita tupla serĉo, haŝa direktado estas unufoja modula serĉo.

Interpartia `UPDATE` forpermesas unufazan konfirmon kiam la fonta kaj cefa fizikaj tabeloj malsamas, unuigite tra unu Percolator-transakcio. Fraŝado de materialigitaj vidoj kaj inkrementa CDC-manigo vidas `anydb_ddl`.

## Uzado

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
  // Trafante unu partion, nur unu skanado sendatas; trafante dekmilojn da partioj, la fenestro restas ene de la buĝeto.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfaco

### Partigkatalogo

- `SchemeCfg`, `PartitionScheme::new`: deklaru la partigŝlosilon, strategion kaj identon de la radika tabelo; ĉe konstruo kontrolu la randan larĝecon, tipon kaj superkovon.
- `PartitionMeta`: partionomo, logika tabela numero, fizika tabela numero, ebla kovraĵo de `TierPolicy` kaj vivdaŭra stato.
- `PartitionDirectory::route`: direktu al la folia partio laŭ la partigŝlosilo de ĉiu nivelo, por ujo de `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: forprunu laŭ `PartPred`, revenu folian liston aranĝitan laŭ intervala ordo; `Detached` partioj estas aŭtomate ekskluditaj.
- `PartitionDirectory::attach`, `create_default`: antaŭ ol aldoni novan partion, skanu la ekzistantajn vicojn de la `DEFAULT` partio; repu, se ili trafas novan randon aŭ eksplicitan partion.
- `PartitionDirectory::set_tier_policy`: kovru la tabelan nivelstrategion laŭ partio; `Hash` partioj repu aŭtomatan niveladon bazitan sur intervaloj.
- `begin_detach`, `poll_detach`, `drop_partition`: du-faza detra; unue repu novajn skribojn kaj atendu, ke ĉiu folia fizika tabelo sub tiu partio kaj ĝia subarbo eltraŭskonas siajn malnovajn transakciojn, poste malkreu tiujn fizikajn tabelojn; post fiasko eblas re-voĉi.
- `PartitionDirectory::publication_identity`: kiam `publish_via_partition_root` estas vera, la logika tabela numero prenas la radikan tabelon; la fizika tabela numero ĉiam indikas la folian partion.

### Disfandado kaj ordita antaŭtempa ĉeso

- `FanoutBudget`: envolvas la adaptan fenestron de `kv/flow`; `max_in_flight` determinas la supran limon de konkuremo ene de unu fenestro.
- `AppendPlan::execute`: submetu skanadojn laŭ fenestroj; la gastiganto konkure ekzektas ene de la fenestro; la nombro da fenestroj kreskas linie kun la partionombro, samtempe la nombro da samtempe ekantaj skanadoj restas limigita.
- `AppendPlan::execute_stream`: ĉiun fojon kiam paĝo finas, donu ĝin al la vokanto por konsumo; ne tenu historian partiovicaron; kiam la kaŭzrito revenu `ControlFlow::Break`, tuj ĉesu, ne plu skanu la sekvajn partiojn, kaj kontrolu la deklaran buĝeton ĉe la komenco de ĉiu fenestro-roundo.
- `OrderedAppendPlan`: kiam `ORDER BY` komenciĝas per kompleta intervala partigŝlosilo kaj ne restas restanta filtrpredikato, skanu laŭ partia ordo kaj antaŭtempe ĉesu; defaŭlta partio, ne-intervala strategio aŭ ne-kaŭpinta ordado aŭtomate rezignas al ordinara `Append`. Neelprema mallonga paĝo konsideras gastigan malrespekton.

### Interpartia vic-movo

- `MovePlan`: fonta/cea vojoj, du-nivelejaj partigŝlosiloj, malnovaj kaj novaj vicoj kun iliaj indicoj, unikaĵaj limigoj postkontrolindaj.
- `move_row`: ŝlosu la malnovan vicon kaj kontrolu, ke ĝiaj valoroj kongruas kun la planaj malnovaj valoroj; forigu la malnovan vicon kaj indicojn, kontrolu la celfandon kaj unikaĵan limigon, enmetu la novan vicon kaj indicojn, gildigu laŭ la PostgreSQL-ordo `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` kaj `RETURNING`; la `BEFORE UPDATE` ekcelo portas samtempe la OLD kaj NEW valorojn. Se la ŝlosa valoro ne kongruas, revenu `40001`, evitante movi vicon jam konkure modifitan.
- Kiam la fonta kaj cefa fizikaj tabeloj malsamas, `MoveTxnReq::forbid_one_pc` ĉiam estas vera; la malsubulo revenas eraron ĉe unufaza konfirmo.
- `MoveHost`: `!Send` gastiga rolo por ŝlosado ene de transakcio, skribado/legado de vicoj kaj indicoj, unikeca esplorado kaj gildigiloj.
