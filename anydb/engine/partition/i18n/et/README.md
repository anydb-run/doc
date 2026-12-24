# anydb_partition

anydb deklaratiivne partitsioonikiht.

`RANGE`, `LIST`, `HASH` ja mitmetasemeline alampartitsioonid jagavad üht partitsioonikataloogi. Igal partitsioonil on oma `phys_table_id` ning `DROP PARTITION` hävitab ainult ühe füüsilise intervalli, mistõttu kulutus ei sõltu ajalooliste ridade arvust.

Partitsioonide kärpimine ei sõltu TiKV-s veel rakendamata `TypePartitionTableScan`-ist: planeerija kärpib esmalt predikaatide järgi ja laiendab seejärel tabatud partitsioonid piiratud samaaegsusega `Append`-toiminguteks. Vahemikurouteerimine on kahendotsing pidevate piiride vahel, loendurouteerimine on üks normaliseeritud tupleotsing ja hashrouteerimine on üks modulo-operaatori otsing.

Partitsioonidevaheliste `UPDATE`-toimingute korral on üheastmeline kinnitamine keelatud, kui allika ja sihtfüüsilised tabelid erinevad; kõik sellised toimingud läbivad ühtse Percolator'i transaktiooni. Materjaliseeritud vaate värskendamine ja CDC inkrementaalne hooldus on kirjeldatud jaotises `anydb_ddl`.

## Kasutamine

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
  // Ühe tabatud partitsiooni korral algatatakse ainult üks skaneerimine; isegi kümnete tuhandete partitsioonide korral ei ületa aken eelarvet.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Liidesed

### Partitsioonikataloog

- `SchemeCfg`, `PartitionScheme::new`: deklareerivad partitsioonivõtme, strateegia ja juurtabeli identiteedi; konstrueerimise ajal kontrollitakse piiride laiust, tüüpi ja kattuvust.
- `PartitionMeta`: partitsiooni nimi, loogilise tabeli number, füüsilise tabeli number, valikuline `TierPolicy` ülekirjutus ja elutsükliseisund.
- `PartitionDirectory::route`: suunab iga kihi partitsioonivõtme järgi lehtpartitsioonini; kasutatakse `INSERT`/`UPDATE`-toimingutes.
- `PartitionDirectory::prune`: kärpib `PartPred` järgi ja tagastab vahemiku järgi järjestatud lehtede loendi; `Detached`-partitsioonid jäetakse automaatselt välja.
- `PartitionDirectory::attach`, `create_default`: enne uue partitsiooni lisamist skaneeritakse `DEFAULT`-partitsiooni olemasolevad read ning uue piiri või väljendatud partitsiooni tabamisel lükatakse toiming tagasi.
- `PartitionDirectory::set_tier_policy`: ülekirjutab tabelitaseme strateegia partitsiooni järgi; `Hash`-partitsioonid keelavad vahemikupõhise automaatse tasemestamise.
- `begin_detach`, `poll_detach`, `drop_partition`: kaheastmeline eemaldamine; esmalt keelatakse uued kirjutused ja oodatakse, kuni partitsiooni ning selle alampuude iga lehefüüsilise tabeli vanad transaktioonid tühjenevad, seejärel hävitatakse need füüsilised tabelid. Ebaõnnestumise korral saab protsessi korrata.
- `PartitionDirectory::publication_identity`: kui `publish_via_partition_root` on tõene, võetakse loogilise tabeli numbrina juurtabeli number, füüsilise tabeli number viitab alati lehtpartitsioonile.

### Harunemine ja järjekorrapõhine varajane lõpetamine

- `FanoutBudget`: ümbritseb `kv/flow` adaptiivset akent; `max_in_flight` määrab ühe akna samaaegsete toimingute ülempiiri.
- `AppendPlan::execute`: esitab skaneerimised akende kaupa; peremees täidab neid akna piires paralleelselt. Akende arv kasvab lineaarselt partitsioonide arvuga, samal ajal kui samaaegsete skaneerimiste arv jääb piiratuks.
- `AppendPlan::execute_stream`: iga lehekülje valmimisel edastatakse see kohe kõneleja tarbimiseks, ilma ajaloolisi partitsiooniridu säilitamata. Kui tagasisidefunktsioon tagastab `ControlFlow::Break`, peatatakse töö kohe ega skaneerita järgmisi partitsioone; iga akna alguses kontrollitakse ka lause eelarvet.
- `OrderedAppendPlan`: kui `ORDER BY` algab kogu vahemikupartitsiooni võtmega ja puuduvad järelejäänud filtreerimispredikaadid, skaneeritakse partitsioonid järjekorras ning töö lõpetatakse varakult. Vaikepartitsiooni, mittestandardse vahemikustrateegia või ebaühtlase järjestuse korral tagastatakse automaatselt tavaline `Append`. Lühikese lehekülje täielikku kasutamata jätmist peetakse peremeese rikkumiseks.

### Partitsioonidevaheline ridade teisaldamine

- `MovePlan`: allika ja sihi teed, kahe kihi partitsioonivõtmed, vana ja uus rida koos nende indeksielementidega ning kontrollimist vajavad unikaalsuspiirangud.
- `move_row`: lukustab vana rea ja kontrollib, et selle väärtused vastaksid plaanis olevatele vana rea väärtustele; kustutab vana rea ja indeksid, kontrollib sihtpiire ning unikaalsuspiiranguid, seejärel lisab uue rea ja indeksid. PostgreSQL'i järjekorras käivitatakse `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` ja `RETURNING`; `BEFORE UPDATE` sündmus kannab kaasa nii OLD kui ka NEW väärtusi. Kui lukustatud väärtused ei vasta ootustele, tagastatakse `40001`, et vältida paralleelselt muudetud ridade teisaldamist.
- Kui allika ja sihtfüüsilised tabelid erinevad, on `MoveTxnReq::forbid_one_pc` alati tõene; tagandis tagastab üheastmelise kinnitamise katse korral endiselt vea.
- `MoveHost`: transaktioonisisesed lukustused, ridade ja indeksite lugemine ning kirjutamine, unikaalsuse kontrollimine ja käivitajate `!Send`-peremees.
