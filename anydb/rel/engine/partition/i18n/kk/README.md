# anydb_partition

anydb-нің декларативті бөлімдік қабаты.

`RANGE`, `LIST`, `HASH` және көп деңгейлі ішкі бөлімдер бір бөлім каталогын ортақ пайдаланады. Әр бөлімнің дербес `phys_table_id`-і бар, `DROP PARTITION` тек бір физикалық аралықты ғана жоюды талап ете, уақыт шығыны тарихи жолдар санынан тәуелсіз.

Бөлім қиру TiKV-да әзірге іске аспалған `TypePartitionTableScan`-ға тәуелсіз: жоспарлаушы алдымен предикат бойынша қиып, содан кейін сөптеген бөлімдерді шектеулі параллелдікпен `Append` ретінде кеңейтеді. Ауқымдық бағыттау – үздіксіз шекараларда екілік іздеу, тізімдік бағыттау – бір реттік нормализацияланған кортеждік іздеу, хэш бағыттау – бір реттік модульдік іздеу.

Бөлімдер арасындағы `UPDATE` көз пен мақсат физикалық кестелері әртүрлі болған кезде бір кезеңді commit тыйым салынады, бірыңғай Percolator транзакциясы арқылы өткізіледі. Материализацияланған көріністі жаңарту мен CDC инкрементті басқару `anydb_ddl`-да қарасты

## Қолдану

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
  // Бір бөлімшеге сәйкес келгенде бір ғана сканерлеу жіберіледі; он мыңдаған бөлімшеге сәйкес келгенде де терезе бюджеттен аспайды.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Интерфейс

### Бөлімше каталоғы

- `SchemeCfg`, `PartitionScheme::new`: бөлімше кілті, стратегия мен түбір кесте тұлғасын мәлімдейді; құрағанда шекара енін, типін және қайталасуын тексереді.
- `PartitionMeta`: бөлімше атауы, логикалық кесте нөмірі, физикалық кесте нөмірі, қажет болса `TierPolicy` жоғарылауы мен өмірлік циклус күйі.
- `PartitionDirectory::route`: әр деңгейдің бөлімше кілті бойынша жапырақ бөлімшеге бағыттау, `INSERT`/`UPDATE` үшін.
- `PartitionDirectory::prune`: `PartPred` бойынша кесу, ауқымдық рет бойынша жапырақтар тізімін қайтару; `Detached` бөлімшелер автоматты түрде шығарылады.
- `PartitionDirectory::attach`, `create_default`: жаңа бөлімше қосу алдында `DEFAULT` бөлімшесінің бар жолдарын сканерлеу; жаңа шекараға немесе нақты бөлімшеге сәйкес келгенде бас тарту.
- `PartitionDirectory::set_tier_policy`: бөлімше бойынша кесте деңгейлі стратегияны жоғарылау; `Hash` бөлімшелер ауқымға негізделген автоматты қабаттауды қабылдамайды.
- `begin_detach`, `poll_detach`, `drop_partition`: екі кезеңді ажырату; алдымен жаңа жазуларды бас тартып, осы бөлімше және оның алғашқы ағашындағы әр жапырақ физикалық кестенің ескі транзакциялары босағанша күту, сосын осы физикалық кестелерді жою; сәтсіз болса қайталап шағаруға болады.
- `PartitionDirectory::publication_identity`: `publish_via_partition_root` шынайы болғанда логикалық кесте нөмірі түбір кестеден алынады, физикалық кесте нөмірі әрқашан жапырақ бөлімшеге бағытталады.

### Фан-аут және реттелген ерте тоқтау

- `FanoutBudget`: `kv/flow` бейімделгіш терезесін орайды, `max_in_flight` бір терезедегі параллельдік шегін анықтайды.
- `AppendPlan::execute`: терезе бойынша сканерлеуді жіберу, қонақүй терезе ішінде параллель орындайды, терезе саны бөлімше санымен сызықты өседі, бір мезгілде жүріп жатқан сканерлеу саны шектелген қалады.
- `AppendPlan::execute_stream`: әр бет толыққан сайын оны шақырушыға береді, тарихи бөлімше жолдарын сақтамайды; қайталау қолы `ControlFlow::Break` қайтарғанда бірден тоқтайды, келесі бөлімшелерді сканерлеуді жалғастырмайды және әр терезе кезеңінің басында сөйлем бюджетін тексереді.
- `OrderedAppendPlan`: `ORDER BY` толық ауқымдық бөлімше кілтімен басталып қалдық сүзгілеу предикаты болмаған кезде, бөлімше ретімен сканерлеп ерте тоқтату; ресми бөлімше, ауқымдық емес стратегия немесе сәйкес емес реттеу автоматты түрде қарапайым `Append`-ке қайтады. Қысқа бет толық орындалмаған қонақүйдің заңбұзылуы болып саналады.

### Бөлімшелер арасында жолды жылжыту

- `MovePlan`: дереккөз/мақсат жолы, екі қабатты бөлімше кілті, ескі және жаңа жолдар және олардың индекстік жазбалары, қайта тексеруді қажет ететін бірегейлік шектеулері.
- `move_row`: ескі жолды бұғаттап оның мәнін жоспарадағы ескі жолмен сәйкестігін тексеру, ескі жол мен индексті жояды, мақсат шекарасы мен бірегейлік шектеуін тексеру, жаңа жол мен индексті қою, PostgreSQL ретімен `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` және `RETURNING` триггерлерін іске қосу; `BEFORE UPDATE` оқиғасы OLD пен NEW мәндерін бір мезгілде иеленеді. Бұғатталған мән сәйкессіз болғанда `40001` қайтарылады, параллель өзгертілген жолды жылжытудан сақтайды.
- Дереккөз мен мақсат физикалық кестелері бірдей болмағанда `MoveTxnReq::forbid_one_pc` әрқашан ақиқат; артыңғы қызмет бір кезеңді тапсыру кезінде қатені қайтады.
- `MoveHost`: транзакция ішінде бұғаттау, жолдар мен индекстерді оқу/жазу, бірегейлік зерттеу, триггерлердің `!Send` қонақүй рөлі.
