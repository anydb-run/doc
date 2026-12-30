# anydb_partition

anydb se deklaratiewe partisionlaag.

`RANGE`, `LIST`, `HASH` en meerlaagse subpartisioning deel 'n partisiongids. Elke partision het 'n onafhanklike `phys_table_id`; `DROP PARTITION` vernietig slegs een fisieke interval, en die verloopstyd is onafhanklik van die historiese reëlgetal.

Partisionkapping is nie afhanklik van die nog nie-geïmplementeerde `TypePartitionTableScan` van TiKV nie: die beplanner kapp eers volgens predikate en brei dan die getrefde partisioning uit as 'n begrensde-parallelle `Append`. Reikingsrouting is 'n binêre soektog oor kontinue grense, lysrouting is 'n genormaliseerde-tupelsoektog, en hash-routing is 'n modulus-soektog.

Kruispartision-`UPDATE` verbied eenfase-kommitting wanneer die bron- en teikenfisieke tabelle verskil; alles gaan deur 'n enkele Percolator-transaksie. Gerealiseerde-uitsigverfriging en CDC-inkrementele onderhoud: sien `anydb_ddl`.

## Gebruik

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
  // 'n enkele getrefde partision vereis slegs een skandering; by duisende getrefde partisioning bly die venster binne begroting.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfasie

### Partisiongids

- `SchemeCfg`, `PartitionScheme::new`: verklaar partisionersleutels, strategie en worteltabel-identiteit; by konstruksie word grensbreedte, tipe en oorvloeiing geverifieer.
- `PartitionMeta`: partisionnaam, logiese tabelnommer, fisieke tabelnommer, opsionele `TierPolicy`-opskorting en lewensiklusstatus.
- `PartitionDirectory::route`: route via die partisionersleutel van elke laag na blaarpartisioning, vir gebruik met `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: kap volgens `PartPred` en keer 'n blarelys terug in reikingsvolgorde; `Detached`-partisioning word outomaties uitgesluit.
- `PartitionDirectory::attach`, `create_default`: skandeer die bestaande reëls in die `DEFAULT`-partision vóór 'n nuwe partision bygevoeg word; word afgewees as nuwe grense of eksplisiete partisioning getref word.
- `PartitionDirectory::set_tier_policy`: oorskryf tabelvlak-strategie op partisionbasis; `Hash`-partisioning wys outomatiese reikingsbasis-stellering af.
- `begin_detach`, `poll_detach`, `drop_partition`: tweefase-afkoppeling; verwerp eers nuwe skrywings en wag totdat ou transaksies in elke blarefisieke tabel onder hierdie partision en sy subtakke uitgeloop het, dan word dié fisieke tabelle vernietig; kan by mislukking herhaal word.
- `PartitionDirectory::publication_identity`: wanneer `publish_via_partition_root` waar is, neem die logiese tabelnommer die worteltabel; die fisieke tabelnommer wys altyd na blaarpartisioning.

### Uitbreiding en geordende vroeë stop

- `FanoutBudget`: omsluit die selfaanpassende venster van `kv/flow`; `max_in_flight` bepaal die parallelle boonste perk per venster.
- `AppendPlan::execute`: dien skandering per venster in; die gasvoerder voer parallel binne 'n venster uit; die aantal vensters groei lineêr met die aantal partisioning, terwyl die aantal aktiewe skanderinge begrens bly.
- `AppendPlan::execute_stream`: soos-sodra 'n bladsy klaar is, word dit aan die aanroeper oorgedra; historiese partisionreëls word nie bewaar nie; as die terugroeping `ControlFlow::Break` terugkeer, stop dit onmiddellik, skandeer nie verdere partisioning nie, en kontroleer die stellingsbegroting aan die begin van elke venster.
- `OrderedAppendPlan`: wanneer `ORDER BY` met 'n volledige reikingspartisionersleutel begin en geen oorblywende filterpredikate het nie, word partisioning in volgorde gescandeer met vroeë beëindiging; standaardpartisioning, nie-reikingsstrategie of nie-gelykgestelde ordening val outomaties terug na 'n gewone `Append`. 'n Onuitputbare kortbladsy word as 'n gasvoerder-oortreding beskou.

### Kruispartision reëlverskuiwing

- `MovePlan`: bron/teikenpad, tweelaagse partisionersleutels, oudreël en nuwe reël met hul indeksitems, unieke beperkings wat herverifieer moet word.
- `move_row`: sluit die oudreël vas en verifieer dat sy waardes ooreenstem met die oudreël in die plan; verwyder die oudreël en indekse; verifieer teikengrense en unieke beperkings; voer die nuwe reël en indekse in; activeer `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` en `RETURNING` in PostgreSQL-volgorde; die `BEFORE UPDATE`-gebeurtenis dra beide OLD- en NEW-waardes. By onsamenspanning van geslote waardes word `40001` teruggegee om te vermy dat 'n reël verskuif word wat parallel gewysig is.
- Wanneer die bron- en teikenfisieke tabelle verskil, is `MoveTxnReq::forbid_one_pc` altyd waar; die agterkant gee 'n fout terug by eenfase-kommitting.
- `MoveHost`: `!Send`-gasvoerderrol vir vasluiting binne 'n transaksie, lees/skryf van reëls en indekse, uniekheidsontdekking en triggers.
