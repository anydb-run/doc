# anydb_partition

Det deklarativede partisjonslaget i anydb.

`RANGE`, `LIST`, `HASH` og fleirtableige underpartisjonar deler ein felles partisjonskatalog. Kvart partisjon har eiga `phys_table_id`, og `DROP PARTITION` treng berre å slette eitt fysisk intervall; tidsbruken er uavhengig av historisk radermengd.

Partisjonskryping byggjer ikkje på `TypePartitionTableScan`, som framleis ikkje er implementert i TiKV: planleggjaren krypar først etter predikatar og utvidar deretter treffande partisjonar til eit avgrensa samansett `Append`. Område-rutering er ein binærsøking på kontinuerlege grenser, liste-rutering er eitt normalisert tuppelsøk, og hasj-rutering er eitt modulosøk.

Raderoverføring mellom partisjonar: `UPDATE` forbyd eittfase-forplikting når kjelde- og målfysiske tabellar er ulike, og går samansett gjennom éin Percolator-transaksjon. Oppdatering av materialiserte visar og inkrementell vedlikehald for CDC: sjå `anydb_ddl`.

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
  // Treffer éin partisjon gjev berre eitt skanning; treffer ti tusen partisjonar overstig ikkje vindauget budsjettet.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Grensesnitt

### Partisjonskatalog

- `SchemeCfg`, `PartitionScheme::new`: deklarerer partisjonsnøkler, strategi og rot-tabellidentitet; ved konstruksjon validerer breidde, type og overlapping av grenser.
- `PartitionMeta`: partisjonsnavn, logisk tabellnummer, fysisk tabellnummer, valfrå `TierPolicy`-overskriving og livssykels-status.
- `PartitionDirectory::route`: rutearer til bladfarti via partisjonsnøklar i kvar layer, for `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: krypar ved `PartPred`, gjev att eit bladlist i områdeordning; `Detached`-partisjonar vert automatisk utgåande.
- `PartitionDirectory::attach`, `create_default`: før nye partisjonar vert lagt til, skanner eksisterande rader i `DEFAULT`-partisjonen; ved treff på nye grenser eller eksplisitte partisjonar vert det avvist.
- `PartitionDirectory::set_tier_policy`: overskriv tabellpolicy per partisjon; `Hash`-partisjonar avviser automatisk lagdeling basert på område.
- `begin_detach`, `poll_detach`, `drop_partition`: tofasefråkopling; først nekte ny skrive og vente på at gamle transaksjonar i kvar bladfartis fysikktabell under partisjonen og underslaget er tomme, deretter slette desse fysikktabellane; ved feil kan kallet gjerast att.
- `PartitionDirectory::publication_identity`: når `publish_via_partition_root` er sann, tek det logiske tabellnummer frå rot-tabellen, medan det fysiske tabellnummer alltid peikar til bladfarti.

### Fanout og ordna tidleg avbrot

- `FanoutBudget`: kapslar det adaptive vindauget i `kv/flow`; `max_in_flight` avgrensar samanset i eitt vindauge.
- `AppendPlan::execute`: sender skanning per vindauge; vertshosten køyrer samansett innan vindauget. Talet på vindaug aukar lineært med talet på partisjonar, medan talet på samanset skanningar blir halde avgrensa.
- `AppendPlan::execute_stream`: for kvar fullførte side gjev han den til kallarparten for konsum; rader frå tidlegare partisjonar vert ikkje halde. Når tilbakespeilet gjev `ControlFlow::Break`, stoppar det umiddelbart utan å skanne vidare partisjonar, og sjekkar uttale-budsjettet ved start av kvart vindauge.
- `OrderedAppendPlan`: når `ORDER BY` startar med fullstendig område-partisjonsnøkkel og det ikkje finst restpredikatar, skannar det i partisjonsrekkjefølgje og avbryt tidleg; standardpartisjon, ikkje-område-strategi eller ikkje-samsvarande sorting går automatisk attende til vanleg `Append`. Uhausta kort-sider vert behandla som ein brudd på vertshosten.

### Raderoverføring mellom partisjonar

- `MovePlan`: kjelde-/mål-vegar, to partisjonsnøkler, gamle og nye rader med indeksposter, unikheitskrav som treng gjenkontroll.
- `move_row`: låsar gamle rader og validerer at verdien samsvarer med den planlagde gamle raden, slettar gamle rader og indeks, validerer målgrenser og unikheitskrav, set inn nye rader og indeks, triggerer `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` og `RETURNING` i PostgreSQL-rekkefølge; `BEFORE UPDATE`-hendelse bærer både OLD- og NEW-verdiar. Når låsverdiar ikkje samsvarar, gjev `40001` for å unngå overføring av rader som er endra parallelt.
- Når kjelde- og målfysiske tabellar er ulike, er `MoveTxnReq::forbid_one_pc` alltid sann; bakenden gjev likevel feilmelding ved eittfase-forplikting.
- `MoveHost`: lås- og skrive-lèseoperasjonar, indeks, unikitetsprobing og `!Send`-vertshost-rolle for triggjarar.
