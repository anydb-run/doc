# anydb_partition

az anydb deklaratív particiónáló rétege.

A `RANGE`, `LIST`, `HASH` és a többszintű altarticiók egy közös particiónkatalógust használnak. Minden partición rendelkezik egyedi `phys_table_id` értékkel; a `DROP PARTITION` egyetlen fizikai intervallumot szüntet meg, és az időigény független a korábbi sorok számától.

A particiónvágás nem függ a TiKV-ben még nem megvalósított `TypePartitionTableScan`-ról: a planner először predikátum szerinti vágást végez, majd a talált particiókat korlátos párhuzamosságú `Append`-ekként fejti ki. A tartományalapú irányítás a folyamatos határokon végzett bináris keresés, a listaalapú irányítás egy normalizált tuple-keresés, a hashalapú irányítás egy modulo-keresés.

Ha a forrás és a cél fizikai táblája eltér, a particiókon átívelő `UPDATE` nem engedélyezi az egyfázisú elkövetést; egy egységes Percolator tranzakció keretében fut. A materializált nézet frissítéséről és a CDC inkrementális karbantartásáról lásd: `anydb_ddl`.

## Használat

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
  // Ha egyetlen particiótalálat van, csupán egy szkennelést ad ki; ha több tízezer particiót ér el, az ablak mérete nem lépi túl a keretet.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfész

### Partiónkatalógus

- `SchemeCfg`, `PartitionScheme::new`: particiónkulcs, stratégia és gyökértábla-azonosító deklarációja; a konstrukció a határok szélességét, típusát és átfedését ellenőrzi.
- `PartitionMeta`: particiónév, logikai táblaszám, fizikai táblaszám, opcionális `TierPolicy` felülírás és élettarományi állapot.
- `PartitionDirectory::route`: a rétegenkénti particiónkulcs alapján irányít a levélparticiókhoz, `INSERT`/`UPDATE` használata esetén.
- `PartitionDirectory::prune`: `PartPred` szerinti vágás; tartomány szerinti sorrendben rendezett levélpartició-lista visszaadása; a `Detached` particiók automatikusan kizárásra kerülnek.
- `PartitionDirectory::attach`, `create_default`: új partició hozzáadása előtt a `DEFAULT` partició meglévő sorait leskenneli; ha egy sor az új határokba vagy egy explicit particióba esik, elutasítja.
- `PartitionDirectory::set_tier_policy`: particióankénti táblaszintű stratégia felülírása; a `Hash` particiók elutasítják a tartományalapú automatikus rétegzést.
- `begin_detach`, `poll_detach`, `drop_partition`: kétfázisú leválasztás; először elutasítja az új írásokat, és vár, amíg a particiónak és fa szerinti leszármazottjainak minden levél fizikai tábláján a korábbi tranzakciók lezárulnak, majd szünteti ezeket a fizikai táblákat; hiba esetén ismételten hívható.
- `PartitionDirectory::publication_identity`: ha `publish_via_partition_root` true, a logikai táblaszám a gyökértáblából származik, a fizikai táblaszám mindig a levélparticióra mutat.

### Szórás és rendezett korai leállítás

- `FanoutBudget`: a `kv/flow` adaptív ablakát burkoló; a `max_in_flight` határozza meg az egyetlen ablakon belüli párhuzamossági felső limitet.
- `AppendPlan::execute`: ablakonkénti szkennelést ad; a host az ablakon belül párhuzamosan hajtja végre. Az ablakok száma lineárisan nő a particiók számával, miközben az egyszerre futó szkennelések száma korlátos marad.
- `AppendPlan::execute_stream`: minden befejezett oldalt azonnal átad a hívónak, nem tárol korábbi particiónsorokat; ha a visszahívás `ControlFlow::Break`-et ad, azonnal leáll, nem szkennel tovább a következő particiókat, és minden ablak elején ellenőrzi az utasításkeretet.
- `OrderedAppendPlan`: ha az `ORDER BY` teljes tartományparticiós kulccsal kezdődik és nincs maradvány szűrőpredikátum, particiónkénti sorrendben szkennel és korán leáll; az alapértelmezett partició, nem tartományalapú stratégia vagy nem egyezős rendezés esetén automatikusan visszatér a sima `Append`-hez. A nem teljesen feldolgozott rövid oldal hostszempontból szerződésszegésnek minősül.

### Partciókon átívelő soráthelyezés

- `MovePlan`: forrás/cél útvonal, kétszintű particiónkulcs, régi és új sor az indexelemekkel, valamint az újra ellenőrizendő egyediségi korlátok.
- `move_row`: zárolja a régi sort, ellenőrzi, hogy értéke egyezik a tervek régi sorával; törli a régi sort és az indexeket, ellenőrzi a célhatárokat és az egyediségi korlátokat, beszúrja az új sort és az indexeket; PostgreSQL sorrendben kezeli a `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` és `RETURNING` eseményeket; a `BEFORE UPDATE` esemény egyszerre viszi a régi (OLD) és az új (NEW) értékeket. Zárolási értékek eltérése esetén `40001`-et ad, hogy elkerülje a párhuzamosan módosított sor áthelyezését.
- Ha a forrás és a cél fizikai táblája eltér, a `MoveTxnReq::forbid_one_pc` mindig true; a backend egyfázisú elkövetés esetén hibát jelez.
- `MoveHost`: tranzakción belüli zárolás, sor- és index-olvasás/írás, egyediségi keresés, trigger-kezeléshez szükséges `!Send` hostszerep.
