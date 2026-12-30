# anydb_partition

Haen rhannu datgolygiadol ar gyfer anydb.

Mae `RANGE`, `LIST`, `HASH` a rhannu is-rannau mewn sawl haen yn rhannu catel rhannu cyffredin. Mae gan bob rhannyn ei `phys_table_id` ei hun; mae `DROP PARTITION` yn dinistrio un cyfandir ffisegol yn unig, gyda'r amser yn annibynnol ar nifer y naid hanesyddol.

Nid yw prinhio rhannu yn dibynnu ar `TypePartitionTableScan` TiKV heb ei wneud eto: mae'r cynllunydd yn prinhio yn ôl rhagfarnau yn gyntaf, yna'n ehangu'r rhannu a gyrraeddodd yn `Append` cydweithredol rhannog. Mae llwyth rhoset yn chwilio dwyran ar ffiniau cyddestafol, mae llwyth rhestr yn chwilio tŵpl normalised unwaith, a llwyth hash yn chwilio modulo unwaith.

Mae `UPDATE` rhwng rhannu yn gwahardd cymeradwyo un cam pan fo ffynhonnell a tharged ffisegol yn wahanol; mae'n dod fel transectiyn Percolator unigol. Gweld `anydb_ddl` ar gyfer adnewyddu golwg deunyddol a chynnal gynyddol CDC.

## Defnydd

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
  // Pan fo un rhannyn yn cael ei gyrraedd, ni chaiff ond un sganio; pan fo dagaer o rannu yn cael eu cyrraedd, mae'r fenestr yn parhau i fod o fewn y ganslym.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Rhyngwyneb

### Catel rhannu

- `SchemeCfg`, `PartitionScheme::new`: datgolygu allwedd rhannu, strategaeth a hunaniaeth tabl gwreiddiol; ar lunio, dilysuo lled ffiniau, math a gorgyffwrdd.
- `PartitionMeta`: enw rhannyn, rhif tabl logicol, rhif tabl ffisegol, gorchymyn `TierPolicy` dewisol a chyflwr cylchred oes.
- `PartitionDirectory::route`: llwytho i rhannyn dail trwy allwedd rhannu pob haen, ar gyfer `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: prinhio yn ôl `PartPred`, yn dychwelyd rhestr o ddail wedi'u trefnu yn ôl drefn rhoset; mae rhannu `Detached` yn cael eu caalu'n awtomatig.
- `PartitionDirectory::attach`, `create_default`: cyn ychwanegu rhannyn newydd, sganio naid presennol y rhannyn `DEFAULT`; gwrthod pan fo ffin newydd neu rhannyn esplosit yn cael eu cyrraedd.
- `PartitionDirectory::set_tier_policy`: gorchymyn strategaeth lefel tabl ar gyfer rhannyn; mae rhannu `Hash` yn gwrthod haenu awtomatig seiliedig ar rhoset.
- `begin_detach`, `poll_detach`, `drop_partition`: datgysylltau dau gam; yn gyntaf, gwrthod ysgrifennu newydd ac aros hyd nes bod transectiyn hynafol pob tabl dail ffisegol o dan y rhannyn a'i dan-gopa wedi gwagio, yna dinistrio'r tablau ffisegol hynny; gellir ail-gallio ar fethiant.
- `PartitionDirectory::publication_identity`: pan fo `publish_via_partition_root` yn wir, mae rhif tabl logicol yn cymryd tabl gwreiddiol; mae rhif tabl ffisegol bob amser yn pwyntio at rhannyn dail.

### Fanog a stopi cynnar trefnedig

- `FanoutBudget`: fenestr addasu ar gyfer `kv/flow`; mae `max_in_flight` yn pennu uchafswm cydweithrediad ar gyfer fenestr unigol.
- `AppendPlan::execute`: cymeradwyo sganio yn ôl fenestr, mae'r gwesteiwr yn gweithredu'n gydweithredol o fewn y fenestr, mae nifer y fenestriau'n cynyddu'n llinol gyda nifer y rhannu, gan gadw nifer y sganio ar y daith yn rhannog.
- `AppendPlan::execute_stream`: yn rhoi bob tudalen i'r galwgyrch ar ôl ei chwblhau, heb gadw naid rhannu hanesyddol; pan fo'r atgynghor yn dychwelyd `ControlFlow::Break`, stopio ar unwaith, peidio â sganio rhannu pellach, a gwirio ganslym datgynhyn ar ddechrau pob cyfnod fenestr.
- `OrderedAppendPlan`: pan fo `ORDER BY` yn dechrau gyda allwedd rhannu rhoset lawn heb ragfarnau haenw sy'n aros, sganio yn drefn rhannu a stopio cynnar; mae rhannyn ddiofyn, strategaeth nid-rhoset neu drefniant heb gyfateb yn dychwelyd yn awtomatig at `Append` arferol. Tudalen fer heb ei chael ei defnyddio'n llawn yn cael ei ystyried yn torri cysswllt y gwesteiwr.

### Symud naid rhwng rhannu

- `MovePlan`: llwybr ffynhonnell/targed, allweddion rhannu ddwy haen, naid hen ac naid newydd a'u eitemau rhestr, terfyn unigolrwydd sydd angen ailgwiriad.
- `move_row`: cloi'r naid hen a dilysuo ei gwerthoedd yn union â'r naid hen yn y cynllun, dileu'r naid hen a'i rhestr, dilysuo ffiniau targed a therfyn unigolrwydd, mewnforio'r naid newydd a'i rhestr, gweithredu `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` a `RETURNING` yn drefn PostgreSQL; mae digwyddiad `BEFORE UPDATE` yn cario gwerthoedd OLD a NEW ar yr un pryd. Wrth i werthoedd cloi fod yn anghydnaws, dychwelyd `40001`, gan atal symud naid a dnewidwyd yn gydweithredol.
- Pan fo ffynhonnell a tharged ffisegol yn wahanol, mae `MoveTxnReq::forbid_one_pc` bob amser yn wir; os yw'r cefndroell yn dychwelyd cymeradwyo un cam, adrodd gwall.
- `MoveHost`: rol gwesteiwr `!Send` ar gyfer cloi, darllen/ysgrifennu naid a rhestrau, profi unigolrwydd, a gweithgyfferyddion o fewn transectiyn.
