# anydb_partition

anydb deklarējamais partīciju slānis.

`RANGE`, `LIST`, `HASH` un vairāku līmeņu apakšpartīcijas koplieto vienu partīciju katalogu. Katrai partīcijai ir neatkarīgs `phys_table_id`, un `DROP PARTITION` ir jāiznīcina tikai viens fiziskais intervāls — izpildes laiks nav atkarīgs no vēstures rindu skaita.

Partīciju apgriešana nav atkarīga no TiKV vēl neimplementētās `TypePartitionTableScan`: plānots vispirms apgriež pēc noteikuma, pēc tam saskarotās partīcijas tiek izvirzītas ierobežota paralēlisma `Append` darbībā. Apgabala maršrutēšana ir binārais meklējums uz nepārtrauktām robežām, saraksta maršrutēšana ir viens normalizēta kārta meklējums, haša maršrutēšana ir viens moduļa paliekas meklējums.

Starppartīciju `UPDATE` ar atšķirīgiem avota un mērķa fiziskajām tabelēm aizliedz viena fāzes apstiprinājumu — vienmēr tiek izmantota viena Percolator transakcija. Materizētu skatu atsvaidzešana un CDC inkrementālā uzturēšana — redzami `anydb_ddl`.

## Lietošana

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
  // Kad tiek saskarta viena partīcija, tiek nosūtīta tikai viena skenēšana; kad tiek saskartas desmiti tūkstošu partīciju, logs joprojām nepārsniedz budžetu.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfeiss

### Partīciju katalogs

- `SchemeCfg`, `PartitionScheme::new`: deklarē partīciju atslēgu, stratēģiju un saknes tabulas identitāti; konstruējot tiek pārbaudītas robežu platumi, tipi un pārklāšanās.
- `PartitionMeta`: partīcijas nosaukums, loģiskais tabulas numurs, fiziskais tabulas numurs, neobligāts `TierPolicy` pārsvarējums un dzīves cikla stāvoklis.
- `PartitionDirectory::route`: katrā līmenī maršrutē uz lapu partīciju pēc partīcijas atslēgas; paredzēts `INSERT`/`UPDATE` lietošanai.
- `PartitionDirectory::prune`: apgriež pēc `PartPred`, atgriež lapu sarakstu, kas sakārtots pēc apgabala secības; `Detached` partīcijas tiek automātiski izslēgtas.
- `PartitionDirectory::attach`, `create_default`: pievienojot jaunu partīciju, vispirms tiek noskenētas `DEFAULT` partīcijas esošās rindas; ja tās atbilst jauniem robežakmeniem vai eksplīcijai partīcijai, darbība tiek noraidīta.
- `PartitionDirectory::set_tier_policy`: partīcijas līmenī pārklāj tabulas līmeņa stratēģiju; `Hash` partīcijas noraida apgabala balstītu automātisko slāņošanu.
- `begin_detach`, `poll_detach`, `drop_partition`: divu fāžu atvienošana; vispirms tiek noraidīta jaunā rakstīšana un gaidīts, līdz šīs partīcijas un tās apakškoka katras lapas fiziskajām tabelēm piederošās vecās transakcijas iztukšojas, pēc tam tiek iznīcinātas šīs fiziskās tabulas; pēc kļūdas izsaukumu var atkārtot.
- `PartitionDirectory::publication_identity`: ja `publish_via_partition_root` ir patiesība, loģiskais tabulas numurs tiek ņemts no saknes tabulas, bet fiziskais tabulas numurs vienmēr norāda uz lapu partīciju.

### Izkliede un kārtotais priekšlaicīgais pārtraukums

- `FanoutBudget`: ietina `kv/flow` adaptīvo logu, `max_in_flight` nosaka viena loga paralēlisma augšējo robežu.
- `AppendPlan::execute`: iesniedz skenēšanu pēc loga, hoste paralēli izpilda loga iekšienē, logu skaits aug lineāri pēc partīciju skaita, vienlaikus aktīvo skenēšanu skaits saglabā ierobežojumu.
- `AppendPlan::execute_stream`: katru pusi, kad tā ir pabeigta, uzreiz nodod izsaucesī izmantotājam, nesaglabā vēsturiskās partīciju rindas; kad atgriezeniskais izsaukums atgriež `ControlFlow::Break`, darbi nekavējoties apstājas, vairs neskenē sekojošās partīcijas, un katrā loga kārtas sākumā tiek pārbaudīts darbības budžets.
- `OrderedAppendPlan`: kad `ORDER BY` sākas ar pilnu apgabala partīcijas atslēgu un nav atlikušo filtrēšanas noteikumu, skenē partīciju secībā un priekšlaicīgi pārtrauc; noklusējuma partīcijas, neapgabala stratēģijas vai neatbilstošas kārtošanas automātiski atgriež parastā `Append`. Nepilnu lapu neizlietojumu uzskata par hostes saistību pārkāpumu.

### Starppartīciju rindu pārvietošana

- `MovePlan`: avota/mērķa ceļš, divu līmeņu partīcijas atslēgas, vecās un jaunās rindas ar to indeksu ierakstiem, atkārtoti jāpārbaudāmī unikālie nosacījumi.
- `move_row`: bloķē veco rindu un pārbauda, ka tās vērtības atbilst plāna vecajai rindai, dzēš veco rindu un indeksu, pārbauda mērķa robežas un unikālos nosacījumus, ievieto jauno rindu un indeksu, izsauca `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` un `RETURNING` triggerus PostgreSQL secībā; `BEFORE UPDATE` notikums vienlaikus nes OLD un NEW vērtības. Ja bloķētās vērtības neatbilst, tiek atgriezts `40001`, lai izvairītos no vienlaikus mainītās rindas pārvietošanas.
- Ja avota un mērķa fiziskās tabulas atšķiras, `MoveTxnReq::forbid_one_pc` vienmēr ir patiesība; aizmugure atgriež kļūdu, ja tā joprojām veic viena fāzes apstiprinājumu.
- `MoveHost`: transakcijas ietvaros izmantojamā bloķēšana, rindu un indeksu lasīšana/rakstīšana, unikāluma noteikšana, triggeru `!Send` hostes rolnis.
