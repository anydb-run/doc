# anydb_partition

Shtresa deklarative e ndarjes në pjesë për anydb.

`RANGE`, `LIST`, `HASH` dhe nënpjesët e shumë shtrese pjestojnë një katalog të vetëm pjesëshar. Çdo pjesë posedon një `phys_table_id` të pavarur; `DROP PARTITION` shkatërron vetëm një interval fizik, me kohëzvarrje të pavarur nga numri historik i rreshtave.

Prerja e pjesëve nuk varet nga `TypePartitionTableScan` që TiKV ende nuk e ka zbatuar: planifikuesi fillimisht preron sipas predikateve, pastaj zgjat pjesët e goditura në `Append` me konkurrencë me kufi. Rrugëzimi me gamë është kërkim binar mbi kufij të vazhdueshëm, rrugëzimi me listë është një kërkim tuple i normalizuar, rrugëzimi me hash është një kërkim modulo.

`UPDATE` ndërpjesor ndalon komitetin në një fazë kur tabela fizike burimore dhe synuese nuk përputhen; kalohet gjithmonë përmes një transaksioni Percolator. Përditësimi i pamjeve materializuese dhe mbajtimi inkremental i CDC shihet te `anydb_ddl`.

## Përdorim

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
  // Kur goditet një pjesë, dërgohet vetëm një skanim; kur goditen dhjetëra mijëra pjesë, dritarja nuk ekalon buxhetin.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfaqe

### Katalogu i pjesëve

- `SchemeCfg`, `PartitionScheme::new`: deklaron çelësin e ndarjes në pjesë, politikën dhe identitetin e tabelës rrënjë; gjatë ndërtimit kontrollon gjerësinë e kufijve, llojin dhe mbivendosjen.
- `PartitionMeta`: emri i pjesës, numri i tabelës logjike, numri i tabelës fizike, mbulim opsional i `TierPolicy` dhe gjendja e ciklit jetësor.
- `PartitionDirectory::route`: rrugëzon çdo shtresë të çelësit të ndarjes në pjesë deri te pjesa e lagësht, për të përdorur me `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: preron sipas `PartPred`, kthen listën e pjesëve të lagësht të renditura sipas rendit të gamës; pjesët `Detached` përjashtohen automatikisht.
- `PartitionDirectory::attach`, `create_default`: para shtimit të një pjesëje të re, skanon rreshtat ekzistues të pjesës `DEFAULT`; refuzohet nëse goditen kufij të rinj ose pjesë eksplicite.
- `PartitionDirectory::set_tier_policy`: mbulon politikën e nivelit tabelor sipas pjesës; pjesët `Hash` refuzojnë shtresëzimin automatik bazuar në gamë.
- `begin_detach`, `poll_detach`, `drop_partition`: shkëputje dyfazore; fillimisht refuzohet shkrimi i ri dhe pritet që transaksionet e vjetra të boshësohen për çdo tabelë fizike të lagësht nën atë pjesë dhe nënpemën e saj, pastaj shkatërrohen këto tabela fizike; nëse dështon, thirrja mund të përsëritet.
- `PartitionDirectory::publication_identity`: kur `publish_via_partition_root` është e vërtetë, numri i tabelës logjike merr tabelën rrënjë, numri i tabelës fizike tregon gjithmonë pjesën e lagësht.

### Ershje dhe ndalim i parakohshëm i renditur

- `FanoutBudget`: mbështon dritaren e përshtatshme të `kv/flow`, `max_in_flight` përcakton kufirin e konkurrencës brenda një dritareje.
- `AppendPlan::execute`: paraqet skanimet sipas dritareve, mysqja i ekzekuton me konkurrencë brenda dritares; numri i dritareve rritet linearisht me numrin e pjesëve, ndërsa numri i skanimeve nëkohore ruhet me kufi.
- `AppendPlan::execute_stream`: çdo herë kur mbaron një faqe, iu jep thirrësit për konsumim, nuk ruan rreshta historikë të pjesëve; kur thirrja kthen `ControlFlow::Break`, ndalon menjëherë, nuk skanon më pjesët pasuese dhe kontrollon buxhetin e deklarimit në fillim të çdo rroti dritareje.
- `OrderedAppendPlan`: kur `ORDER BY` fillon me çelës të plotë të gamës së ndarjes në pjesë dhe nuk ka predikate të mbetur filtruese, skanon sipas rendit të pjesëve dhe ndalon parakohësisht; pjesa e parazgjedhjes, politikat jo-të-gamës ose renditjet jo-të-ravijëzuara kthehen automatikisht në `Append` të zakonshëm. Faqet e shkurtra të papërdoruara konsiderohen thyerje e marrëveshjes nga mysqja.

### Lëvizje rreshtash ndërpjesore

- `MovePlan`: rrugët burim/synim, dy shtresa çelësh ndarjeje, rreshti i vjetër dhe i ri me artikuj indeksesh, vartësit unikë që kërkojnë rikontrollim.
- `move_row`: bllokon rreshtin e vjetër dhe verifikon që vlera e tij përputhet me rreshtin e vjetër në plan, fshin rreshtin e vjetër dhe indekset, verifikon kufijtë e synimit dhe vartësit unikë, fut rreshtin e ri dhe indekset, aktivizon `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` dhe `RETURNING` në rendin e PostgreSQL; ngjarja `BEFORE UPDATE` bart vlera të OLD dhe NEW. Nëse vlera e bllokuar nuk përputhet, kthen `40001`, duke shmangur lëvizjen e rreshtave të modifikuar konkurrent.
- Kur tabela fizike burimore dhe synuese nuk përputhen, `MoveTxnReq::forbid_one_pc` është gjithmonë e vërtetë; nëse prapë kthet komitet në një fazë, raportohet gabim.
- `MoveHost`: roli mysqjor `!Send` për bllokim brenda transaksionit, lexim/shkrim rreshtash dhe indeksesh, eksplorim unikaliteti, aktivizues.
