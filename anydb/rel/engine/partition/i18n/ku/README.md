# anydb_partition

Qata dabeşkeriya ragihandî ya anydb.

`RANGE`, `LIST`, `HASH` û dabeşên dirêjeyî yên pir-qatî rêbera dabeşanek parve dikin. Her dabeş xwedî `phys_table_id`-ek serbixwe ye; `DROP PARTITION` tenê yek navbera fîzîkî dimirîne, dem xebatê bi hejmara dîrokî ya rêyan ve girêdayî nîne.

Pêtûrkirina dabeşan ser `TypePartitionTableScan` a ku di TiKV de hîn nehatiye çêkirin nayê belavkirin: planer berî her tiştî li gorî predicate-an dabeşan kêm dike, paşê dabeşên ketî wekî `Append`-a hember-parastî ya bi sînor ve dibe. Rêveberiya rêzikê li ser sînorên berdewam lêgerîna duqat e, rêveberiya lîsteyê yek lêgerîna tuple-ya normalizekirî ye, rêveberiya hash-ê yek lêgerîna modûlî ye.

`UPDATE`-a li ser dabeşan dema tabloyên fîzîkî yên çavkanî û armancê cuda bin, pêşxistina yek-qatî qedexeyî ye; hemû di bin yek karnameya Percolator de derbas dibin. Nûvekirina nêzîkên madî û parastina zêdekirî ya CDC li `anydb_ddl` binêrin.

## Bikaranîn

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
  // Dema dabeşek tê dîtin, tenê yek skan tê şandin; dema deh hezar dabeş tên dîtin, pencere hîn jî sînorê budceyê nagire.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Rûname

### Rêbera dabeşan

- `SchemeCfg`, `PartitionScheme::new`: kûltîka dabeşê, pokeyê û naskirina tabloya kokê ragihîne; di avakirinê de stûrbûna sînoran, cure û danûstandinê kontrol dike.
- `PartitionMeta`: navê dabeşê, hejmara tabloya lojîkî, hejmara tabloya fîzîkî, `TierPolicy`-a vêbirî û rewşa jiyanê.
- `PartitionDirectory::route`: li gorî kûltîka dabeşê ya her qatê, dabeşê dixe dabeşa birçî ji bo bikaranîna `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: li gorî `PartPred` dabeşan kêm dike, lîsteya birçiyên li gorî rêza rêzikê vedigerîne; dabeşên `Detached` bi xweber derdikevin.
- `PartitionDirectory::attach`, `create_default`: beriya dabeşek nû zêdekirinê, rêyên heyîn ên dabeşa `DEFAULT` skan dike; dema sînorek nû an dabeşek xwezayî tê dîtin, red dike.
- `PartitionDirectory::set_tier_policy`: li gorî dabeşê pokeyê asta tabloyê vedigire; dabeşên `Hash` qatkirina xweber a li ser bingeha rêzikê red dike.
- `begin_detach`, `poll_detach`, `drop_partition`: derxistina du-qatî; berî her tiştî nivîsandina nû radî kirin û çavdêrî valahîbûna karnameyên kevn ên her tabloya fîzîkî ya birçî ya binberhemê vî dabeşê dike, paşê van tabloyên fîzîkî dimirîne, piştî sekinînê dikare ji nû ve weribe xwestin.
- `PartitionDirectory::publication_identity`: dema `publish_via_partition_root` rast be, hejmara tabloya lojîkî tabloya kokê digire, hejmara tabloya fîzîkî her dem nîşana dabeşa birçî dide.

### Belavbûn û rawestana berê ya rêzkirî

- `FanoutBudget`: pencereya xweser a `kv/flow` dorpêçî dike, `max_in_flight` sînorê hember-parastî ya pencerekê diyar dike.
- `AppendPlan::execute`: skanên bi pencereyî dide xwekirin, xweznivîs di nav pencere de bi hember-parastî dimeşîne, hejmara penceran bi hejmara dabeşan re bi xêzikî mezin dibe, dema ku hejmara skanên li ser diqewime sînorkirî dimîne.
- `AppendPlan::execute_stream`: her caran ku peryek temam bibe jê re dide xerakkariya xwestok, rêyên dabeşên dîrokî nagere; dema ku bixwrbûn `ControlFlow::Break` vedigerîne, ji nişka dikeve, dabeşên paşî hîn skan nake, û di destpêka her xulasa pencere de budceya gotinê kontrol dike.
- `OrderedAppendPlan`: dema `ORDER BY` bi kûltîka dabeşê rêzikê ya tevahî dest pê bike û gotinên filtreyê yên mayî nebin, li gorî rêza dabeşan skan dike û berê dawî tîne; dabeşa bingehîn, pokeyê ne-rêzikê an rêzkirina ne-hevseng bi xweber vedigere `Append`-a asayî. Perek kurt a ne-vedîtiyê wekî hilweşîna xweznivîsê tê hesibandin.

### Gerandina rêyan li ser dabeşan

- `MovePlan`: rêya çavkanî/armanc, du qat kûltîka dabeşê, rêya kevn û rêya nû û gotinên indeksê yên wan, sînorkirina yekane ya ku divê ji nû ve weribe kontrolkirin.
- `move_row`: rêya kevn girtin û kontrolkirin ku nirxê wê bi rêya kevn a di planê de lihevate be, rêya kevn û indeksê jê dike, sînorên armancê û sînorkirina yekane kontrol dike, rêya nû û indeksê dixe, li gorî rêza PostgreSQL `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` û `RETURNING` aktîf dike; bûyerê `BEFORE UPDATE` hem nirxên OLD û NEW dide ber. Dema nirxa girtî lihevnebe `40001` vedigerîne, ji gerandina rêyan ku bi hember-parastî tên guhertin dûr dikeve.
- Dema tabloyên fîzîkî yên çavkanî û armancê cuda bin `MoveTxnReq::forbid_one_pc` her dem rast e; pişta hîn jî dema pêşxistina yek-qatî vedigerîne, xeletî dide.
- `MoveHost`: rolê xweznivîsê `!Send` a girtina di karname de, xwendin/nivîsandina rêyan û indeksan, lêgerîna yekbûnê û trigger-an.
