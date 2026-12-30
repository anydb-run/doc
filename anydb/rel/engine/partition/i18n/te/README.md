# anydb_partition

anydb యొక్క ప్రకటిత విభాగం స్థరం.

`RANGE`, `LIST`, `HASH` మరియు బహు-స్థర అనుభాగాలు ఒకే విభాగం కిరీడును పంచుకుంటాయి. ప్రతి విభాగానికి స్వతంత్ర `phys_table_id` ఉంటుంది; `DROP PARTITION` ఒకే భౌతిక పరిధిని నాశనం చేస్తుంది, సమయ ఖర్చు గత అడుగుల సంఖ్యపై ఆధారపడదు.

విభాగం కట్ TiKV లో ఇంకా అమలు చేయని `TypePartitionTableScan` మీద ఆధారపడదు: ప్రణాలికపరు ముందుగా ప్రతీక్యం ప్రకారం కట్ చేసి, తర్వాత గమించిన విభాగాలను పరిమిత సమాంతరతతో `Append` గా విస్తరిస్తుంది. పరిధి మార్గం సంబంధిత సరిహద్దులపై ద్విభాజన శోధన, జాబితా మార్గం ఒక ప్రామాణీకరించిన టుపిల్ శోధన, హాష్ మార్గం ఒక మోడ్యులో శోధన.

విభాగాల మధ్య `UPDATE` మూల, లక్ష్య భౌతిక టేబుల్లు వేరొకటై ఉన్నప్పుడు ఏక-దశ సమర్పణ నిషిద్ధం, ఒకే Percolator లావాదేవీ ద్వారా అమలు చేయబడుతుంది. పదార్థీకరించిన వీక్ష పునర్నిర్మాణం మరియు CDC వృద్ధి నిర్వహణ `anydb_ddl` చూడండి.

## ఉపయోగం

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
  // ఒక విభాగం గమించినప్పుడు ఒకే స్కాన్ పంపబడుతుంది; వేలాది విభాగాలు గమించినప్పుడు కూడా కిటికీ బడ్జెట్ పరిధిని అధిగమించదు.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## ఇంటర్‌ఫేస్

### విభాగం కిరీడు

- `SchemeCfg`, `PartitionScheme::new`: విభాగం కీ, యోగికం మరియు మూల టేబుల్ గుర్తింపును ప్రకటిస్తుంది; నిర్మాణ సమయంలో సరిహద్వు వెడల్పు, రకం మరియు అవలోకనాలను యాచిక్రీకరిస్తుంది.
- `PartitionMeta`: విభాగం పేరు, లోగిక్ టేబుల్ నంబర్, భౌతిక టేబుల్ నంబర్, యావ్‌షం `TierPolicy` అతివ్యవహారం మరియు జీవితకాలం స్థితి.
- `PartitionDirectory::route`: ప్రతి స్థరం విభాగం కీ ప్రకారం పత్ర విభాగం వద్దకు మార్గనిర్దేశం చేస్తుంది, `INSERT`/`UPDATE` కు వాడుకలో.
- `PartitionDirectory::prune`: `PartPred` ప్రకారం కట్ చేసి, పరిధి క్రమంలో అమర్చిన పత్ర జాబితాను తిరిగి ఇస్తుంది; `Detached` విభాగాలు స్వయంచాలకంగా తొలగించబడతాయి.
- `PartitionDirectory::attach`, `create_default`: కొత్త విభాగం జోడించే ముందు `DEFAULT` విభాగంలోని అడుగులను స్కాన్ చేయడం; కొత్త సరిహద్దు లేదా స్పష్టమైన విభాగం గమించినప్పుడు నిరాకరిస్తుంది.
- `PartitionDirectory::set_tier_policy`: విభాగం ప్రకారం టేబుల్ స్థాయి యోగికును అతివ్యవహరిస్తుంది; `Hash` విభాగాలు పరిధి ఆధారిత స్వయంచాలక టియరింగ్ ని నిరాకరిస్తాయి.
- `begin_detach`, `poll_detach`, `drop_partition`: ద్వి-దశ వేరు చేయడం; ముందు కొత్త రిట్స్ ని నిరాకరించి ఆ విభాగం మరియు దాని అనుభాగ వృక్షంలోని ప్రతి పత్ర భౌతిక టేబుల్ యొక్క పాత లావాదేవీలు ఖాళీ అయ్యే వరకు నిరాపిస్తాయి, తర్వాత ఆ భౌతిక టేబుల్లను నాశనం చేస్తాయి; విఫలమైతే మళ్ళీ రూపించవచ్చు.
- `PartitionDirectory::publication_identity`: `publish_via_partition_root` నిజం అయినప్పుడు లోగిక్ టేబుల్ నంబర్ మూల టేబుల్ ను తీసుకుంటుంది, భౌతిక టేబుల్ నంబర్ ఎల్లప్పుడూ పత్ర విభాగం వైపు చూపుతుంది.

### ఫ్యాన్-అవుట్ మరియు క్రమబద్ధమైన ప్రారంభ నిలిపివేత

- `FanoutBudget`: `kv/flow` యొక్క సరికల్పక కిటికీని అంధ్రితం చేస్తుంది, `max_in_flight` ఏక-కిటికీ సమాంతరత పరిమితిని నిర్ణయిస్తుంది.
- `AppendPlan::execute`: కిటికీల ప్రకారం స్కాన్ సమర్పణలు చేస్తుంది, హాస్ట్ కిటికీ అంతర్గతంగా సమాంతరంగా అమలు చేస్తుంది, కిటికీల సంఖ్య విభాగం సంఖ్యతో రేఖీయంగా పెరుగుతుంది, అదే సమయంలో దారిలో ఉన్న స్కాన్ల సంఖ్య పరిమితిలో ఉంటుంది.
- `AppendPlan::execute_stream`: ప్రతి పేజీ పూర్తయిన వెంటనే అనువాదకుడికి అందిస్తుంది, పురాతన విభాగం అడుగులను నిలుపుకోదు; క్రియలక్ `ControlFlow::Break` తిరిగి ఇచ్చినప్పుడు వెంటనే ఆగి, వచ్చే విభాగాలను స్కాన్ చేయదు, ప్రతి కిటికీ ప్రారంభంలో వాక్య బడ్జెట్ ని యాచిక్రీకరిస్తుంది.
- `OrderedAppendPlan`: `ORDER BY` పూర్తి పరిధి విభాగం కీతో ప్రారంభమై మిగిలి ఉన్న ఫిల్టర్ ప్రతీక్యం లేనప్పుడు, విభాగం క్రమంలో స్కాన్ చేసి ముందుగా ఆగుతుంది; డిఫాల్ట్ విభాగం, అపరిధి యోగికం లేదా అసమస్థీతమైన క్రమం అసాధారణ `Append` కు స్వయంచాలకంగా తిరిగి వస్తుంది. చిన్న పేజీల యొక్క అపరిపూర్ణత హాస్ట్ ఉల్లంఘనగా పరిగణించబడుతుంది.

### విభాగాల మధ్య అడుగు కదలిక

- `MovePlan`: మూల/లక్ష్య మార్గం, రెండు స్థరాల విభాగం కీలు, పాత మరియు కొత్త అడుగులు మరియు వాటి ఇండెక్స్ ఇంట్ల, మళ్ళీ పరిశీలించాల్సిన ఏకైక నిబంధనలు.
- `move_row`: పాత అడుగును లాక్ చేసి దాని విలువ ప్రణాళికలోని పాత అడుగుతో సరిపోతుందని యాచిక్రీకరిస్తుంది, పాత అడుగు మరియు ఇండెక్స్ ని తొలగిస్తుంది, లక్ష్య సరిహద్దులు మరియు ఏకైక నిబంధనలను యాచిక్రీకరిస్తుంది, కొత్త అడుగు మరియు ఇండెక్స్ ని జోడిస్తుంది, PostgreSQL క్రమంలో `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` మరియు `RETURNING` ట్రిగర్లను ప్రేరేపిస్తుంది; `BEFORE UPDATE` సంఘటన OLD మరియు NEW విలువలను ఒకే సారి పొందిస్తుంది. లాక్ విలువల సరిపోలడం లేనప్పుడు `40001` తిరిగి ఇస్తుంది, సమాంతరంగా మార్చిన అడుగులను కదలించకుండా ఉంటుంది.
- మూల, లక్ష్య భౌతిక టేబుల్లు వేరొకటై ఉన్నప్పుడు `MoveTxnReq::forbid_one_pc` ఎల్లప్పుడూ నిజం; రెండు-దశ నియంత్రికం ఏక-దశ సమర్పణను తిరిగి ఇచ్చినప్పుడు లోపం వస్తుంది.
- `MoveHost`: లావాదేవీలో లాక్, అడుగులు మరియు ఇండెక్స్ రిడ్-రాइट, ఏకైకత శోధన, ట్రిగర్ల `!Send` హాస్ట్ పాత్ర.
