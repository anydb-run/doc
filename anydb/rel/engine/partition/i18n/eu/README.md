# anydb_partition

anydb-ren partizio-geruza deklaratiboa.

`RANGE`, `LIST`, `HASH` eta multzo-partizio geruza guztiek partizio-katalojua partekatu egiten dute. Partizio bakoitzak `phys_table_id` independentea du, eta `DROP PARTITION`-k tarte fisikoa bakarra suntsitu behar du; denbora igaroeko lerro-kopuruarekin ez du zerikasu.

Partizio-moketa TiKV-k oraindik ez inplementatutako `TypePartitionTableScan`-en ez da oinarritzen: planifikatzaileak lehenik predikaturen bidez moztu eta gero partekatu diren partizioak mugatutako paraleliztasuneko `Append` gatzabaldu egiten ditu. Esparrurako bideztatzeak muga jarraituen gaindiko bilaketa bitarra da, zerrendako bideztatzeak taula normalizatu baten bilaketa bakar da, eta isatrako bideztatzeak modulo-bilaketa bakar da.

Partizoen arteko `UPDATE`-k, iturri eta helburuko taula fisikoak ez direbaline, fase bakarreko komisoa debekatzen du; Percolator transakzio bakarraren bidez egiten da. Ikuspegi materializatuen berriztatzea eta CDC mantentze inkrementala `anydb_ddl`-n aurkitzen dira.

## Erabilera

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
  // Partizio bakarrak egokitu egiten bada, eskaneatze bakarra bidaltzen da; hamar milatik gorako partizio egokitu egiten badira, leihoak aurrekontua ez du gainditzen.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfazea

### Partizio-katalogoa

- `SchemeCfg`, `PartitionScheme::new`: partizio-klabea, politika eta erro-taularen identitatea deklaratu egiten dira; eraikitzean muga-zabalera, mota eta gainjartzea egiaztatzen dira.
- `PartitionMeta`: partiziorako izena, taula logikoaren zenbakia, taula fisikoaren zenbakia, `TierPolicy` gainjartzea (aukerakoa) eta bizitoko egoera.
- `PartitionDirectory::route`: geruza bakoitzeko partizio-klabearen bidez hesi-partizioetan bideztatzen da, `INSERT`/`UPDATE` erabiltzeko.
- `PartitionDirectory::prune`: `PartPred`-ren bidez moztu egiten da, esparru-ordenan antolatutako hesi-zerrenda itzultzen du; `Detached` partizioak automatikoki kenduta daude.
- `PartitionDirectory::attach`, `create_default`: partizio berria gehitu aurretik `DEFAULT` partiziorako lerro existenteak eskaneatzen dira; muga berri baterako edo partizio esplizitu baterako egokitu egiten bada, ukatzen da.
- `PartitionDirectory::set_tier_policy`: partizioz politika taulako mailakoa gainjartzen da; `Hash` partizioek esparruari oinarritutako geruakatze automatikoa ukitzen dute.
- `begin_detach`, `poll_detach`, `drop_partition`: bi fazeko kendura; lehenik idazketa berriak ukatu eta partizio horretako eta bere azpierzarrutako taula fisiko hesi bakoitzeko transakzio zaharrek isurtu arte itxaron, gero taula fisiko horiek suntsitu; huts egin badu, berriz deitu daiteke。
- `PartitionDirectory::publication_identity`: `publish_via_partition_root` egia denean, taula logikoaren zenbakia erro-taularena da, eta taula fisikoaren zenbakia beti hesi-partzioko da.

### Sakabanaketa eta ordenatutako goiztiar geldipena

- `FanoutBudget`: `kv/flow`-ko leihoa adaptiboa txertatzen du, `max_in_flight`-k leiho bakar bateko paraleliztasun-muga zehazten du.
- `AppendPlan::execute`: leihoz eskaneaketa bidaltzen da, ostaltzaileak leiho barnean paraleloan exekutatzen du, leiho-kopuruak partizio-kopuruarekin linealki hazten du, eta aldi berean eskaneatzen ari diren kopurua mugatua mantentzen da.
- `AppendPlan::execute_stream`: orrialde bakoitza osatzean deitzaileari ematen zaio kontsumitzeko, partizio-lerro historikorik ez da gordetzen; deitzaileak `ControlFlow::Break` itzultzen duenean berehala gelditu egiten da, ez du partizio jarraituak eskaneatzen, eta ziklo bakoitzaren hasieran esaldi-aurrekontua egiaztatzen du.
- `OrderedAppendPlan`: `ORDER BY` partizio-klabe esparru osoarekin hasten bada eta gerora iragazki-predikaurik ez badago, partizio-ordenan eskaneatzen da aurretik amaituz; partizio lehenetsia, esparru-politika ez denik edo ordenamendu alineatu gabea bada, normal `Append`-ra buelta egiten da. Orri laburra kontsumitu gabe geratzen bada, ostaltzailearen hauskadura bezala hartzen da.

### Lerroa mugitu partizoen artean

- `MovePlan`: iturri/helbide-bidea, bi geruzetako partizio-klabeak, lerro zaharra eta berdea beren indize-elementuekin, eta berriro egiaztatu beharreko murrizketa bakana.
- `move_row`: lerro zaharra blokeatu eta planerako lerro zaharrekin balioak bat egiten duen egiaztatzen du, lerro zaharra eta indizea ezabatzen du, helburuko muga eta murrizketa bakana egiaztatzen du, lerro berria eta indizea txertatzen du, PostgreSQL ordenari jarraituz `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` eta `RETURNING` gertaerak abiarazten ditu; `BEFORE UPDATE` gertaerak OLD eta NEW balioak elkarrekin dakarrek. Balioak ez badira bat, `40001` itzultzen du, paraleloan aldatutako lerroa mugitzeko saihestea.
- Iturri eta helburuko taula fisikoak ez direbaline, `MoveTxnReq::forbid_one_pc` beti egia da; atzekoak fase bakarreko komisoa itzultzen badu, akatsa sortzen da.
- `MoveHost`: transakzioan blokeatzea, lerroak eta indizeak irakurten eta idaztea, bakantzia detekzioa, triggeren `!Send` ostaltzari rola.
