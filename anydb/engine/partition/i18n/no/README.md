# anydb_partition

Deleklaratative partisjonslaget i anydb.

`RANGE`, `LIST`, `HASH` og flerlags subpartisjoner deler én felles partisjonskatalog. Hver partisjon har et eget `phys_table_id`, og `DROP PARTITION` krever bare å fjerne ett fysisk intervall – tidsforbruket er uavhengig av historisk radantall.

Partisjonsklipping stoler ikke på TiKVs ennå uimplementerte `TypePartitionTableScan`: planleggeren klipper først basert på predikat, og utvider deretter de trafte partisjonene til en begrenset parallell `Append`. Områderuteing er binær søk på kontinuerlige grenser, listeruteing er ett normert tuplesøk, og hasjruteing er ett modulosøk.

Krysspartisjons `UPDATE` forbyr énfase-kommitt når kilde- og målens fysiske tabeller er ulike, og bruker i stedet én Percolator-transaksjon. Oppdatering av materialiserte visninger og inkrementell CDC-vedlikehold – se `anydb_ddl`.

## Bruk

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
  // Når én partisjon treffes, sendes det bare ett skanning; når over ti tusen partisjoner treffes, holder vinduet seg innenfor budsjettet.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Grensesnitt

### Partisjonskatalog

- `SchemeCfg`, `PartitionScheme::new`: erklær partisjonsnøkler, strategi og roottabell-identitet; ved konstruksjon valideres grensebredde, type og overlapning.
- `PartitionMeta`: partisjonsnavn, logisk tabellnummer, fysisk tabellnummer, valgfri `TierPolicy`-override og livssyklusstatus.
- `PartitionDirectory::route`: rute til bladpartisjon ved partisjonsnøkkelen på hvert nivå, brukt av `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: klipp med `PartPred`, returnerer en liste over bladpartisjoner i områdestiv; `Detached`-partisjoner ekskluderes automatisk.
- `PartitionDirectory::attach`, `create_default`: før ny partisjon legges til, skannes eksisterende rader i `DEFAULT`-partisjonen; treff på nye grenser eller eksplisitte partisjoner avvises.
- `PartitionDirectory::set_tier_policy`: overrir tabellnivå-strategien per partisjon; `Hash`-partisjoner avviser automatisk områs-basert lagering.
- `begin_detach`, `poll_detach`, `drop_partition`: to-fasert uttak; avvis først nye skrivinger og vent til gamle transaksjoner i hver blad-fysisk tabell under partisjonens undertre er tømt, deretter ødelegges disse fysiske tabellene, kan gjentas ved feil.
- `PartitionDirectory::publication_identity`: når `publish_via_partition_root` er sann, hentes logisk tabellnummer fra roottabellen, mens fysisk tabellnummer alltid peker til bladpartisjon.

### Fanout og ordnet tidlig avslutting

- `FanoutBudget`: kapsler `kv/flow` sin adaptive vindu, `max_in_flight` bestemmer parallellgrensen per vindu.
- `AppendPlan::execute`: sender skanning per vindu, verten kjører parallelt innenfor vinduet, antall vinduer vokser lineært med antall partisjoner, mens antall samtidige skanninger holdes begrenset.
- `AppendPlan::execute_stream`: hver gang en side er ferdig, leveres den til kalleren; historiske partisjonsrader lagres ikke. Når callback returnerer `ControlFlow::Break`, stoppes umiddelbart, ingen skanning av videre partisjoner, og statement-budsjettet sjekkes i begynnelsen av hver vundurunde.
- `OrderedAppendPlan`: når `ORDER BY` starter med en komplett områspartisjonsnøkle og det ikke finnes residual filterpredikat, skannes i partisjonsrekkefølge og avsluttes tidlig; default-partisjoner, ikke-områs-strategier eller ikke-justerte sorteringer faller automatisk tilbake til vanlig `Append`. Korte sider som ikke utnyttes tolkes som vertsbrot.

### Krysspartisjons radflytting

- `MovePlan`: kilde-/målpasser, to-lags partisjonsnøkler, gammel og ny rad med sine indeks-poster, unike constraints som krever gjenkontroll.
- `move_row`: låse gammel rad og verifisere at verdiene samsvarer med den planlagte gamle radden, slette gammel rad og indeks, verifisere målgrænser og unike constraints, sette inn ny rad og indeks, utløse `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` og `RETURNING` i PostgreSQL-rekkefølge; `BEFORE UPDATE`-hendelsen bærer både OLD- og NEW-verdier. Ved konflikt i lås-verdi returneres `40001` for å unngå å flytte rader som er endret koncurrent.
- Når kilde- og målens fysiske tabeller er ulike, er `MoveTxnReq::forbid_one_pc` alltid sann; backend gir fortsatt feil ved énfase-kommitt.
- `MoveHost`: `!Send`-vertesroll for låsing, lesing/skriving av rader og indekser, unikhetsdetektering og triggerer innen transaksjonen.
