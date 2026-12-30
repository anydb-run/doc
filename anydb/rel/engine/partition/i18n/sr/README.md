# anydb_partition

Deklarativni sloj particioniranja u anydb.

`RANGE`, `LIST`, `HASH` i višeslojne podparticije dele jedan zajednički katalog particija. Svaka particija poseduje nezavisan `phys_table_id`; `DROP PARTITION` zahteva samo uništavanje jednog fizičkog opsega, nezavisno od istorijskog broja redova.

Krčenje particija ne zavisi od `TypePartitionTableScan` koji TiKV još nije implementirao: planer prvo izvršava krčenje po predikatu, zatim proširuje pogođene particije u `Append` sa ograničenom konkurentnošću. Rutiranje po opsegu je binarna pretraga na kontinualnim granicama, rutiranje po listi je jedna tražnja normalizovanog korita, a rutiranje po hešu je jedna tražnja po ostatku modula.

Međuparticijski `UPDATE` zabranjuje jednofazni commit kada su izvorna i ciljna fizička tabela različite; sve se odvija kroz jednu Percolator transakciju. Osvežavanje materijalizovanih pogleda i CDC inkrementalno održavanje vidi u `anydb_ddl`.

## Korisćenje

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
  // Kada je pogođena jedna particija, emituje se samo jedna skeniranja; kada su pogođene desetine hiljada particija, prozor i dalje ne prelazi budžet.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfejs

### Katalog particija

- `SchemeCfg`, `PartitionScheme::new`: deklarišu particijski ključ, strategiju i identitet korena tabele; pri konstrukciji se validira širina, tip i preklapanje granica.
- `PartitionMeta`: naziv particije, logički broj tabele, fizički broj tabele, opciono prekrivanje `TierPolicy` i stanje životnog ciklusa.
- `PartitionDirectory::route`: rutira do listne particije po ključu particije na svakom nivou, za `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: krči po `PartPred`, vraća listu listnih particija poređanih po opsegu; `Detached` particije se automatski isključuju.
- `PartitionDirectory::attach`, `create_default`: pre dodavanja nove particije skeniraju postojeće retke u `DEFAULT` particiji; ako pogodi nove granice ili eksplicitnu particiju, odbija.
- `PartitionDirectory::set_tier_policy`: po particiji prekriva tabelsku strategiju; `Hash` particije odbacuju automatizovano nivoisanje zasnovano na opsegu.
- `begin_detach`, `poll_detach`, `drop_partition`: dvofazno odvajanje; prvo se odbijaju nova pisanja i čeka se praznjenje starih transakcija na svakoj listnoj fizičkoj tabeli u toj particiji i njenom poddrvetu, zatim se te fizičke tabele uništavaju; u slučaju neuspeha poziv se može ponoviti.
- `PartitionDirectory::publication_identity`: kada je `publish_via_partition_root` tačno, logički broj tabele uzima se iz korena, a fizički broj tabele uvek ukazuje na listnu particiju.

### Širenje i uređeno rano prekidanje

- `FanoutBudget`: enkapsulira adaptivni prozor iz `kv/flow`; `max_in_flight` određuje gornju granicu konkurentnosti u jednom prozoru.
- `AppendPlan::execute`: skeniranja se podnose prozor po prozor, domaćin ih izvršava konkurentno unutar prozora; broj prozora linearno raste sa brojem particija, dok broj istovremeno aktivnih skeniranja ostaje ograničen.
- `AppendPlan::execute_stream`: čim se završi jedna stranica, preda se pozivaocu na konzumaciju, bez zadržavanja istorijskih redova particija; kada kallback vrati `ControlFlow::Break`, odmah staje, više ne skenira preostale particije i na početku svakog kruga prozora proverava budžet izraza.
- `OrderedAppendPlan`: kada `ORDER BY` počinje punim ključem za opseg i ne ostaje preostali predikat filtriranja, skenira po redu particija i rano prestaje; default particija, neopseška strategija ili neusklađeno sortiranje automatski se vraćaju na običan `Append`. Nepotpuna stranica koja nije iscrpljena smatra se kršenjem ugovora sa strane domaćina.

### Kretanje redova preko particija

- `MovePlan`: izvorna/ciljna putanja, particijski ključevi na dva nivoa, stari i novi redovi sa svojim indeksiranim stavkama, jedinstvena ograničenja koja zahtevaju ponovnu proveru.
- `move_row`: zaključava stari red i proveri da li njegove vrednosti odgovaraju starom redu iz plana, briše stari red i indekse, validuje ciljne granice i jedinstvena ograničenja, ubacuje novi red i indekse, okida `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` i `RETURNING` u PostgreSQL poretku; `BEFORE UPDATE` događaj nosi i OLD i NEW vrednosti. Kada zaključana vrednost ne odgovara, vraća se `40001` kako bi se izbeglo pomeranje retka koji je konurentno izmenjen.
- Kada izvorna i ciljna fizička tabela nisu iste, `MoveTxnReq::forbid_one_pc` je uvek tačno; backend ipak vraća grešku pri jednofaznom commitu.
- `MoveHost`: `!Send` uloga domaćina za zaključavanje unutar transakcije, čitanje/pisanje redova i indeksa, detekciju jedinstvenosti i okidače.
