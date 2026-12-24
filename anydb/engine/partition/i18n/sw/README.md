# anydb_partition

Safu ya migawanyiko ya kidioklari ya anydb.

`RANGE`, `LIST`, `HASH` na migawanyiko midogo ya tabaka kadhaa hutumia saraka moja ya migawanyiko. Kila mgawanyiko una `phys_table_id` yake ya kujitegemea; `DROP PARTITION` huhitaji tu kuangamiza eneo moja la kifizikia, na muda unaotumika hautegemei idadi ya mistari ya kihistoria.

Ukaguzi wa migawanyiko hautegemei `TypePartitionTableScan` ambayo bado haijatengenezwa katika TiKV: mpangaji huanza kwa kukata migawanyiko kwa kuzingatia sharti, kisha hupanua migawanyiko iliyofanana kuwa `Append` yenye ushindani uliowekewa kikomo. Uelekezaji wa masafa hutumia utafutaji wa mbili kwenye mipaka mfululizo, uelekezaji wa orodha hutumia utafutaji mmoja wa tuple iliyosanifishwa, na uelekezaji wa hashi hutumia utafutaji mmoja wa modulo.

`UPDATE` inayovuka migawanyiko hupigwa marufuku kutumia utoaji wa hatua moja iwapo meza za kifizikia za chanzo na lengo ni tofauti; badala yake, yote hutumia shughuli moja ya Percolator. Kuhusu kusanifu maoni yaliyotengenezwa na kudumisha ongezeko la CDC, tazama `anydb_ddl`.

## Matumizi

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
  // Iwapo mgawanyiko mmoja tu unafanana, ukaguzi hutumwa mara moja tu; hata iwapo maelfu ya migawanyiko inafanana, dirisha bado halizidi bajeti.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Vizio

### Saraka ya migawanyiko

- `SchemeCfg`, `PartitionScheme::new`: hutangaza ufunguo wa mgawanyiko, mkakati na utambulisho wa meza mkuu; wakati wa kujengwa, huhakikisha upana wa mipaka, aina na kufuatana kwa migawanyiko inayovuka.
- `PartitionMeta`: jina la mgawanyiko, namba ya meza ya kimantiki, namba ya meza ya kifizikia, uwezekano wa kuzibua `TierPolicy` na hali ya mzunguko wa maisha.
- `PartitionDirectory::route`: huelekeza kwenye migawanyiko ya majani kwa kuzingatia ufunguo wa mgawanyiko katika kila tabaka, kwa ajili ya `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: hukata migawanyiko kwa kuzingatia `PartPred` na kurudisha orodha ya majani iliyopangwa kwa mpangilio wa masafa; migawanyiko ya `Detached` huondolewa kiotomatiki.
- `PartitionDirectory::attach`, `create_default`: kabla ya kuongeza mgawanyiko mpya, hupitia mistari iliyopo katika mgawanyiko wa `DEFAULT` na kukataa iwapo mistari hiyo inafanana na mpaka mpya au mgawanyiko uliotajwa wazi.
- `PartitionDirectory::set_tier_policy`: huzibua sera ya kiwango cha meza kwa kuzingatia mgawanyiko; migawanyiko ya `Hash` hukuruzuka kutumia uainishaji wa tabaka unaotegemea masafa.
- `begin_detach`, `poll_detach`, `drop_partition`: huondoa migawanyiko kwa hatua mbili; kwanza hukataa maandishi mapya na kusubiri shughuli za zamani katika mgawanyiko huo na kila meza ya kifizikia ya chini ya mti wake zikamilike, kisha huangamiza meza hizo za kifizikia; iwapo itashindwa, inaweza kuitwa tena.
- `PartitionDirectory::publication_identity`: iwapo `publish_via_partition_root` ni kweli, namba ya meza ya kimantiki hutumia meza mkuu, huku namba ya meza ya kifizikia daima ikielekeza kwenye mgawanyiko wa chini.

### Uenezi na kukoma mapema kwa mpangilio

- `FanoutBudget`: hufungashia dirisha linalozidiwa kiotomatiki la `kv/flow`, huku `max_in_flight` likiweka kikomo cha juu cha ushindani katika dirisha moja.
- `AppendPlan::execute`: huwasilisha ukaguzi kwa kila dirisha, huku programu mwenza ikitekeleze kwa ushindani ndani ya dirisha hilo; idadi ya madirisha huongezeka kwa kulingana na idadi ya migawanyiko, huku idadi ya ukaguzi unaendelea ikiwa na kikomo.
- `AppendPlan::execute_stream`: kila ukurasa unapokamilika, huupitisha kwa mpiga simu ili uotumiwe, bila kuhifadhi mistari ya migawanyiko ya kihistoria; iwapo kauli ya kurudisha inarudisha `ControlFlow::Break`, ukaguzi hunakatiwa mara moja bila kupitia migawanyiko inayofuata, na bajeti ya kauli huhakikiwa mwanzoni mwa kila dirisha.
- `OrderedAppendPlan`: iwapo `ORDER BY` huanza kwa ufunguo kamili wa mgawanyiko wa masafa na hakuna sharti la kuchuja linalobaki, hupitia migawanyiko kwa mpangilio na kunakatiwa mapema; mgawanyiko chaguo-msingi, mikakati isiyo ya masafa au mpangilio usiolingana hurejea kiotomatiki kwenye `Append` ya kawaida. Ukurasa mfupi usiotumika kikamilifu huchukuliwa kuwa ukiukaji wa mkataba na programu mwenza.

### Uhamishaji wa mistari kati ya migawanyiko

- `MovePlan`: njia za chanzo na lengo, ufunguo wa mgawanyiko wa tabaka mbili, mistari ya zamani na mipya pamoja na vipengele vyake vya fahirisi, na masharti ya kipekee yanayohitaji kuthibitishwa tena.
- `move_row`: hufunga mstari wa zamani na kuhakikisha thamani yake inalingana na mstari wa zamani uliowekwa katika mpango, huaondoa mstari wa zamani na fahirisi yake, huhakikisha mipaka ya lengo na masharti ya kipekee, kisha huingiza mstari mpya na fahirisi yake; kwa mpangilio wa PostgreSQL, huzindua `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` na `RETURNING`; tukio la `BEFORE UPDATE` pia hubeba thamani za OLD na NEW. Iwapo thamani zilizofungwa hazilingani, hukurudisha `40001` ili kuepuka kuhamisha mistari iliyobadilishwa kwa ushindani.
- Iwapo meza za kifizikia za chanzo na lengo ni tofauti, `MoveTxnReq::forbid_one_pc` daima huwa kweli; upande wa nyuma bado hukurudisha hitilafu iwapo utoaji wa hatua moja unajaribiwa.
- `MoveHost`: ni programu mwenza isiyo na uwezo wa kutumwa kwa njia ya `!Send` inayofunga, kusoma na kuandika mistari na fahirisi ndani ya shughuli, kugundua upekee na kuzindua matriga.
