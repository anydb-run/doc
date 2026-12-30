# anydb_partition

Stratul de partționare declarativă al anydb.

`RANGE`, `LIST`, `HASH` și sub-partiționarea pe mai multe niveluri partajează un singur director de partitii. Fiecare partiție deține un `phys_table_id` independent, iar `DROP PARTITION` distruge doar un interval fizic, având o durată independentă de numărul istoric de rânduri.

Decuparea partțiilor nu depinde de `TypePartitionTableScan`, neimplementată încă în TiKV: planificatorul decupează mai întâi pe predicat, apoi expandează partțiile potrivite într-un `Append` cu concurență delimitată. Rutarea pe interval este o căutare binară pe granițe continue, rutarea pe listă este o căutare unică de tuplu normalizat, iar rutarea pe hash este o căutare unică prin modul.

`UPDATE`-ul inter-partițional interzice commit-ul într-o singură fază atunci când tabelele fizice sursă și destinație difer, folosind în mod uniform o tranzacție Percolator. Actualizarea vederilor materializate și întreținerea incrementală prin CDC sunt detaliate în `anydb_ddl`.

## Utilizare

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
  // La potrivirea unei singure partitii se emite o singură scanare; la potrivirea a peste zece mii de partitii, fereastra nu depășește totuși bugetul.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfață

### Director de partitii

- `SchemeCfg`, `PartitionScheme::new`: declară cheia de partționare, politica și identitatea tabelei rădăcină; la construcție se validează lățimea granițelor, tipurile și suprapunerea.
- `PartitionMeta`: numele partției, numărul de tabel logic, numărul de tabel fizic, opționala suprascriere `TierPolicy` și starea ciclului de viață.
- `PartitionDirectory::route`: rutează la partiția frunzie în funcție de cheia de partționare de pe fiecare nivel, pentru utilizarea de `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: decupare pe `PartPred`, returnând lista frunziilor ordonată pe interval; partțiile `Detached` sunt excluse automat.
- `PartitionDirectory::attach`, `create_default`: înainte de adăugarea unei partitii noi se scanează rândurile existente ale partției `DEFAULT`; se refuză dacă se potrivește o graniță nouă sau o partiție explicită.
- `PartitionDirectory::set_tier_policy`: suprascrierea pe partiție a politicii de nivel definite pe tabel; partțiile `Hash` refuză împărțirea automată pe interval.
- `begin_detach`, `poll_detach`, `drop_partition`: detașare în două faze; se refuză mai întâi scrierile noi și se așteaptă epuizarea tranzacțiilor vechi din fiecare tabel fizic
- `PartitionDirectory::publication_identity`: când `publish_via_partition_root` este adevărat, numărul de tabel logic se ia din tabelul rădăcină, iar numărul de tabel fizic indică întotdeauna partitia foaie.

### Fanout și terminare timpurie ordonată

- `FanoutBudget`: fereastră adaptivă care encapsulează `kv/flow`, `max_in_flight` determină limita de concurență per fereastră.
- `AppendPlan::execute`: trimite scanări pe ferestre, gazda execută concurrent în interiorul ferestrei, numărul de ferestre crește liniar cu numărul de partiții, iar numărul de scanări în curs rămâne mărginit.
- `AppendPlan::execute_stream`: la fiecare pagină completată, o transmite apelantului pentru consum, fără a reține rânduri de partiții istorice; când apelul de înapoi returnează `ControlFlow::Break`, se oprește imediat, nu mai scanează partițiile ulterioare și verifică bugetul enunțului la începutul fiecărei runde de fereastră.
- `OrderedAppendPlan`: când `ORDER BY` începe cu cheia completă de partiționare pe interval și nu există predicți de filtrare reziduale, scanează în ordinea partițiilor și termină anticipat; partiționarea implicită, strategia non-interval sau ordonarea nealiniată revin automat la `Append` obișnuit. Paginile scurte neepuizate sunt considerate încălcare a contractului gazdei.

### Mutarea rândurilor între partiții

- `MovePlan`: căi sursă/țintă, chei de partiționare pe două niveluri, rândul vechi și rândul nou împreună cu intrările lor de indice, constrângeri de unicitate care necesită revalidare.
- `move_row`: blochează rândul vechi și verifică dacă valorile lui coincid cu rândul vechi din plan, șterge rândul vechi și indicii, verifică limitele țintă și constrângerile de unicitate, inserează rândul nou și indicii, activează declanșatoarele în ordinea PostgreSQL: `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` și `RETURNING`; evenimentul `BEFORE UPDATE` poartă simultan valorile OLD și NEW. În cazul unei neconcordanțe ale valorilor blocate, se returnează `40001`, pentru a evita mutarea rândurilor deja modificate concurent.
- Când tabelul fizic sursă și tabelul fizic țintă diferă, `MoveTxnReq::forbid_one_pc` este mereu adevărat; backendul semnalează în continuare o eroare la comiterea într-o singură fază.
- `MoveHost`: trăsătură de gazdă `!Send` pentru blocare în tranzacție, citire/scriere a rândurilor și indicilor, detectare de unicitate și declanșatoare.
