# anydb_index

Sekundære indekser, klyngeverdier, vektorindekser og nettbasert gjeninnfylling i anydb.

Nøkkel-verdi-koding er strengt i samsvar med TiKV 9 `IndexScanExecutor`: Unike klyngeindekser skrives som `IndexValueForClusteredIndexVersion1`, vanlige indekser legger håndtaket til slutt på nøkkelen, og både `NULLS DISTINCT` og `NULLS NOT DISTINCT` i PostgreSQL har entydig semantikk. Delindekser og uttryksindekser evalueres lokalt før skriving; `INCLUDE`-dekkede kolonner lagres som lokale verdier og dekodes av `KvScan` i stedet for å sendes videre til TiKV.

Vektorindekser tilbyr en KV-naboliste og et binært format for `VectorFloat32`, partisjonert ifølge Mode A med `[0x04, scope]`, og støtter L2-, cosinus- og indreproduktbasert søk. Nettbasert indeksering bruker tilstandsmaskinen `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; bare `Public` er synlig for optimereren.

## Bruk

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // Dekoder tilbake til nøkkelkolonner, INCLUDE-kolonner og håndtak, uten å slå opp i tabellen.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Grensesnitt

### Nøkler og verdier

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` med faste åtte byte; `Common` (som omfatter alle Mode A-tabeller) bruker versjonert header `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: Avgjør om håndtak og verdiemerker skal legges til basert på `UNIQUE NULLS [NOT] DISTINCT`; `IndexSpec::key_of` koder kun nøkkelen, for gjenbruk ved sletting og overskriving av indekser.
- `IndexSpec` cachelagrer det felles nøkkeleprefikset ved første bruk, slik at senere oppføringer og dekoding ikke trenger å validere oppsettet på nytt.
- `IndexSpec::decode`: Gjenoppretter nøkkelkolonner, `INCLUDE`-kolonner og håndtak.
- `supports_tikv_index_pushdown`: Returnerer `false` dersom `INCLUDE`-kolonner er til stede.

### Delindekser og uttryksindekser

- `ExprPlan`: Kompiles fra bytekoder i katalogen ved hjelp av `compile_expr`, og gjenbruker den flate IR-evalueringen til `anydb_expr`.
- `Maintainer::on_update`: Når predikatet endres mellom `false/NULL <-> true`, legges kun den tilsvarende oppføringen til eller fjernes.

### Vektorindekser

- `KvHnsw`: Nøkkelintervaller for naboliste-rekker, vektorrekker, gravsteinsrekker og sammenslåingskøer; Mode A-områder er naturlig isolerte.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: Skriving, sammenslåing, gravsteinsmerking og søk; søk fyller ut det begrensede nabolaget på den sparsome grafen og degenrerer ikke til fullskala vektorsøking.
- `KvHnswIndex::with_logical_prefix`: Bytter ut SQL-fysisk tabelleprefiks med kallerens logiske prefiks, slik at ikke-SQL-motorer som Valkey Search kan dele samme implementasjon i uavhengige organisasjons- og gjeninnhentingsområder.
- `KvHnswIndex::with_hnsw_params`: Angir `M` og `EF_CONSTRUCTION` som brukes når konfigurasjonsrekken skrives for første gang.
- `UpperLayerCache`: En bare-les-cache for naboliste-rekker basert på `BoundedLru`; ved treff leses ingen ekstra gravsteinsrekker, og sammenslåing ugyldiggjør kun de omskrevne nøklene.

### Nettbasert gjeninnfylling

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: Avgjør basert på tilstanden om skriving og sletting skal vedlikeholdes.
- `write_reorg_batch`: Skriver et begrenset antall historiske oppføringer innenfor én TiKV-transaksjon. Dersom første fase returnerer `one_pc_commit_ts`, avsluttes transaksjonen direkte uten å sende en ekstra `Commit`. Ved tofasetransaksjon velges den største av `min_commit_ts` og `tso`; ved innsendingssvikt gjøres et best mulig forsøk på å rulle tilbake låsene. Nedgraderte oppføringer for `NULLS DISTINCT` får ikke lenger `Assertion::NotExist` knyttet til seg, slik at gjentatt gjeninnfylling ikke feilaktig registreres som entydighetsbrudd.
