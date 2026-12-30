# anydb_partition

`anydb`ның декларатив бүленеш катламы.

`RANGE`, `LIST`, `HASH` һәм күп дәрәҗәле атакылы бүленешләр бер бүленеш каталогын уртак куллана. Һәр бүленешнең үзенең бәйсез `phys_table_id` ы бар, `DROP PARTITION` бер физик аралыкны юк итүе җитә, вакыт тарихи рәкъ санына бәйле түгел.

Бүленеш киметү TiKV-дә хәзергә чаклы тормыштырылмаган `TypePartitionTableScan`-га таянмый: планлаштыручы алдан предикатлар буенча киметә, аннары табылган бүленешләрне чикләнмә параллель `Append` итең ача. Аралык юнәлтерү - өзлексез чикләрдә бинари эзләү, исемлек юнәлтерү - бер нормализацияләнгән кортез эзләү, хеш юнәлтерү - бер модуль буенча эзләү.

Бүленешләр аша `UPDATE` - чыганак һәм максат физик җәдвәлләр аерылып торганда бер баскычлы тапшыру тыелдырыла, барысы да бер Percolator транзакциясе аша бара. Материальлаштырылган күренмәне яңарту һәм CDC инкременталь саклау `anydb_ddl`-дә күрсәтелгән.

## Куллану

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
  // Бер бүленешкә туры калганда бер генә сканерлау җибәрелә; өч меңләп бүленешкә туры калганда да тәрәзә бюджеттан артмый.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Интерфейс

### Бүленеш каталогы

- `SchemeCfg`, `PartitionScheme::new`: бүленеш ачкычы, стратегия һәм тамыр җәдвәле аңлатмасын билгели; төзү вакытында чик киңлеген, типны һәм өрлеп ятканлыгын тикшерә.
- `PartitionMeta`: бүленеш исеме, логик җәдвәл номеры, физик җәдвәл номеры, сайланырга мөмкин булган `TierPolicy` өстенлекләнеше һәм гамәл вакыты халәте.
- `PartitionDirectory::route`: һәр катлам бүленеш ачкычы буенча яфрак бүленешләренә юнәлтерә, `INSERT`/`UPDATE` өчен кулланыла.
- `PartitionDirectory::prune`: `PartPred` буенча киметә, аралык тәртибендә тупланган яфрак исемлеген кайтара; `Detached` бүленешләр автоматик рәвештә чыгарыла.
- `PartitionDirectory::attach`, `create_default`: яңа бүленеш өстәлмәстән `DEFAULT` бүленешендәге барлык рәкләрне сканерлый, яңа чиккә яки ачык бүленешкә туры калганда тартып кире кайтара.
- `PartitionDirectory::set_tier_policy`: бүленеш буенча җәдвәл дәрәҗәсендәге стратегияне өстенлекләндерә; `Hash` бүленешләре аралыкка нигезләнгән автоматик катлаулаштыруны кабул итми.
- `begin_detach`, `poll_detach`, `drop_partition`: ике баскычлы аеру; башта яңа язылганнарны тартып кире кайтара һәм бу бүленеш һәм аның атаклы агачы астындагы һәр яфрак физик җәдвәлдәге көнүк транзакцияләрнең тамамлануын көтә, аннары шул физик җәдвәлләрне юк итә, уңышсыз булса кабат чакыру мөмкин.
- `PartitionDirectory::publication_identity`: `publish_via_partition_root` чын булганда логик җәдвәл номеры тамыр җәдвәленнән алына, физик җәдвәл номеры һәрвакыт яфрак бүленешкә күрсәтә.

### Үрмәү һәм тәртипле иртә туктату

- `FanoutBudget`: `kv/flow`-ның адаптив тәрәзәсен каплай, `max_in_flight` бер тәрәзә өчен параллельлек чиген билгели.
- `AppendPlan::execute`: тәрәзә буенча сканерлауларны тапшыра, ия тәрәзә эчендә параллель үтәргә, тәрәзәләр саны бүленешләр саны белән сызыклы арта, ә шул ук вакытта юлдагы сканерлаулар саны чикләнмә булып кала.
- `AppendPlan::execute_stream`: һәр бит тамамланганда аны чакыручыга бирә, тарихи бүленеш рәкләрен сакламый; кире кайту `ControlFlow::Break` кайтарганда юкка туктый, соңгы бүленешләрне сканерламай һәм һәр тәрәзә әйләнмәсе башында оператор бюджетын тикшерә.
- `OrderedAppendPlan`: `ORDER BY` тулы аралык бүленеш ачкычы белән башланып, калган фильтр предикаты булмаса, бүленеш тәртибендә сканерлый һәм алдан туктатыла; DEFAULT бүленеше, аралык булмаган стратегия яки туры килмәгән сортлау автоматик рәвештә гадәти `Append`-кә кире кайта. Кыска бит тулысынча сарыпланмаса, ия шартын бозуы санала.

### Бүленешләр аша рәк күчере

- `MovePlan`: чыганак/максат юллары, ике катлам бүленеш ачкычлары, көнүк һәм яңа рәкләр һәм аларның индекс элементлары, яңадан тикшерергә кирәк булган уникаль чикләүләр.
- `move_row`: көнүк рәкне блокалап аның кыйммәтенең пландагы көнүк рәк белән туры килүен тикшерә, көнүк рәкне һәм индексларны бетерә, максат чикләрен һәм уникаль чикләүләрне тикшерә, яңа рәкне һәм индексларны кертә, PostgreSQL тәртибе буенча `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` һәм `RETURNING` чакырыла; `BEFORE UPDATE` вакыйгасы OLD һәм NEW кыйммәтләрен бер үк вакытта йөртә. Блокланган кыйммәт туры килмәсә `40001` кайтарыла, параллель үзгәртелгән рәкне күчерүдән саклый.
- Чыганак һәм максат физик җәдвәлләр аерылып торганда `MoveTxnReq::forbid_one_pc` һәрвакыт чын; аркы ягы да бер баскычлы тапшыру кайтарганда хата китереп чыгара.
- `MoveHost`: транзакция эчендә блоклау, рәкләр һәм индексларны укып-язу, уникальлек тикшерү, триггерләрнең `!Send` ия роле.
