# anydb_partition

Deklarativni sloj particioniranja za anydb.

`RANGE`, `LIST`, `HASH` i višeslojne potparticije dijele zajednički direktorij particija. Svaka particija posjeduje vlastiti `phys_table_id`; `DROP PARTITION` zahtijeva uništenje samo jednog fizikalnog raspona, a vrijeme izvođenja ne ovisi o broju povijesnih retaka.

Odstranjivanje particija ne ovisi o `TypePartitionTableScan`, koji u TiKV-u još nije implementiran: planer prvo odstranjuje prema predikatima, a zatim pogodite particije razvija u ograničeno paralelni `Append`. Rutiranje opsega je binarna pretraga na kontinuiranim granicama, rutiranje liste jedna pretraga normaliziranog n-torka, a rutiranje po hašu jedna pretraga po modulu.

Kroz-particijski `UPDATE` zabranjuje jednofazno potvrđivanje kada izvorna i ciljna fizikalna tablica nisu iste; sve se izvodi kroz jednu Percolator transakciju. Za osvježavanje materijaliziranih pogleda i inkrementalno održavanje CDC-a vidite `anydb_ddl`.

## Korištenje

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
  // Kada se pogodi jedna particija, pošilja se samo jedno skeniranje; kada se pogode više od deset tisuća particija, prozor i dalje ne prelazi proračun.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Sučelje

### Direktorij particija

- `SchemeCfg`, `PartitionScheme::new`: deklarira ključ particioniranja, strategiju i identitet korijenske tablice; tijekom konstrukcije provjerava širinu granica, tip i preklapanje.
- `PartitionMeta`: naziv particije, logički broj tablice, fizikalni broj tablice, opcionalna nadgradnja `TierPolicy`-ja te stanje životnog ciklusa.
- `PartitionDirectory::route`: prema ključu particioniranja na svakom sloju rutira do particije lista, namijenjeno za `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: odstranjuje prema `PartPred` i vraća popis particija lista poredanih po opsegu; `Detached` particije automatski se isključuju.
- `PartitionDirectory::attach`, `create_default`: prije dodavanja nove particije skenira postojeće retake u `DEFAULT` particiji; ako se pogodi nova granica ili eksplicitna particija, operacija se odbija.
- `PartitionDirectory::set_tier_policy`: na razini particije nadgraduje tabličnu politiku; `Hash` particije odbacuju automatsko slojavanje temeljeno na opsegu.
- `begin_detach`, `poll_detach`, `drop_partition`: dvofazno odvajanje; prvo se odbijaju nova pisanja i čeka se prazne starije transakcije na svakoj fizikalnoj tablici lista u toj particiji i njezinom podstabilu, zatim se te fizikalne tablice unište; nakon neuspjeha poziv se može ponoviti.
- `PartitionDirectory::publication_identity`: kada je `publish_via_partition_root` istinita, logički broj tablice preuzima se s korijenske tablice, dok fizikalni broj tablice uvijek pokazuje na particiju lista.

### Raspršenje i uređeno rano završavanje

- `FanoutBudget`: omotava adaptivni prozor iz `kv/flow`-a, a `max_in_flight` određuje gornju granicu konkurencije u jednom prozoru.
- `AppendPlan::execute`: skeniranje se predaje po prozorima, domaćin izvodi konkuirno unutar prozora; broj prozora linearno raste s brojem particija, a broj skeniranja istovremeno u tijeku ostaje ograničen.
- `AppendPlan::execute_stream`: svaki dovršena stranica odmah se preda pozivniku, povijesni retci particija ne zadržavaju se; kada povratna funkcija vrati `ControlFlow::Break`, odmah se prestane, sljedeće particije se više ne skeniraju, a na početku svakog prozora provjerava se proračun izjave.
- `OrderedAppendPlan`: kada `ORDER BY` počinje punim ključem opsega particioniranja i nema preostalih filtrirajućih predikata, skeniranje ide po redoslijedu particija s ranim završavanjem; particija po zadani, strategija koja nije opsega ili nepoređano sortiranje automatski se vraćaju na obični `Append`. Nepotpuna stranica koja nije u potpunosti iscrpljena smatra se prekršajem domaćina.

### Pomicanje retaka između particija

- `MovePlan`: izvorna/ciljna putanja, ključevi particioniranja na dva sloja, stari i novi retak te njihove indeksne stavke, jedinstvena ograničenja koja zahtijevaju ponovnu provjeru.
- `move_row`: zaključa se stari retak i provjeri jesu li njegove vrijednosti u skladu s planiranim starym retkom, obriše se stari retak i indeks, provjeri se ciljne granice i jedinstvena ograničenja, umetne se novi retak i indeks, te se triggeri aktiviraju u PostgreSQL redoslijedu: `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` i `RETURNING`; događaj `BEFORE UPDATE` istovremeno nosi OLD i NEW vrijednosti. Kada zaključane vrijednosti ne odgovaraju, vrati se `40001` kako se ne bi pomaknuo retak koji je već konkurentno izmijenjen.
- Kada izvorna i ciljna fizikalna tablica nisu iste, `MoveTxnReq::forbid_one_pc` uvijek je istinita; pozadinski sustav i dalje vraća pogrešku kod pokušaja jednofaznog potvrđivanja.
- `MoveHost`: `!Send` domaćinska uloga za zaključavanje u transakciji, čitanje i pisanje retaka i indeksa, provjeru jedinstvenosti te triggera.
