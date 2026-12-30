# anydb_partition

anydb-in deklarativ particiya təbəqəsi.

`RANGE`, `LIST`, `HASH` və çoxmərtəbəli alt-partisiyalar ümumi bir particiya kataloqundan istifadə edir. Hər particiyanın müstəqil `phys_table_id`-i var; `DROP PARTITION` yalnız bir fiziki intervalın imhasını tələb edir, sərf olunan vaxt keçmiş sətir sayından asılı deyil.

Partisiya kəsilməsi TiKV-də hələ həyata keçirilməmiş `TypePartitionTableScan`-a əsaslanmır: planlaşdırıcı əvvəlcə predikat üzrə kəsilmə aparır, sonra uyğun particiya yarpaqlarını məhdud konkurentlikli `Append` kimi açır. Diapazon marşrutlaşması davamlı sərhədlər üzrə binar axtarımdır, siyahı marşrutlaşması bir normallaşdırılmış kərgidə axtarımdır, heş marşrutlaşması isə bir modul qalıq axtarımdır.

Partisiya arası `UPDATE` mənbə və məqsəd fiziki cədvəlləri fərqli olduqda bir mərhələli commit qadağandır; vahid şəkildə bir Percolator tranzaksiyasından istifadə olunur. Materializasiya olunmuş görünüş yeniləməsi və CDC inkremental saxlanması üçün `anydb_ddl`-ə baxın.

## İstifadə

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
  // Uyğun bir particiya yaxalandıqda yalnız bir skan göndərilir; on minlərlə particiya yaxalandıqda pəncərə büdcəni aşmır.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## İnterfeys

### Partisiya kataloqu

- `SchemeCfg`, `PartitionScheme::new`: particiya açarını, strategiyasını və kök cədvəl kimliyini elan edir; quraşdırma zamanı sərhəd eninin, tipin və üst-üstə düşmənin yoxlanılması aparılır.
- `PartitionMeta`: particiya adı, məntiqi cədvəl nömrəsi, fiziki cədvəl nömrəsi, ixtiyari `TierPolicy` override və yaşam dövrü durumu.
- `PartitionDirectory::route`: hər mərtəbənin particiya açarı üzrə yarpaq particiyaya marşrutlaşdırılır, `INSERT`/`UPDATE` üçün istifadə olunur.
- `PartitionDirectory::prune`: `PartPred` üzrə kəsilmə, diapazon ardıcıllığı ilə düzülüş yarpaq siyahısını qaytarır; `Detached` particiyalar avtomatik istisna edilir.
- `PartitionDirectory::attach`, `create_default`: yeni particiya əlavə etməzdən əvvəl `DEFAULT` particiyasının mövcud sətirlərini skan edir; yeni sərhədə və ya açıq particiyaya yaxalandıqda rədd edir.
- `PartitionDirectory::set_tier_policy`: particiya üzrə cədvəl səviyyəli strategiyayı əvəz edir; `Hash` particiyası diapazon əsaslı avtomatik təbəqələşməni rədd edir.
- `begin_detach`, `poll_detach`, `drop_partition`: iki mərhələli çıxarma; əvvəl yeni yazıları rədd edir və həmin particiya ilə alt ağacındakı hər yarpaq fiziki cədvəlinin köhnə tranzaksiyalarının boşalmasını gözləyir, sonra bu fiziki cədvəlləri imha edir; uğursuz olduqda təkrar çağırıla bilər.
- `PartitionDirectory::publication_identity`: `publish_via_partition_root` doğru olduqda məntiqi cədvəl nömrəsi kök cədvəldən götürülür, fiziki cədvəl nömrəsi isə həmişə yarpaq particiyaya yönəlir.

### Fanout və sıralı erkən dayandırma

- `FanoutBudget`: `kv/flow`-un adaptiv pəncərəsini sarlayır; `max_in_flight` tək pəncərənin konkurentlik üst limitini təyin edir.
- `AppendPlan::execute`: pəncərə üzrə skan göndərir, ev sahibı pəncərə daxilində konkurent icra edir; pəncərə sayı particiya sayı ilə xətti artır, eyni anda getdiyi skan sayı isə sərhədli qalır.
- `AppendPlan::execute_stream`: hər bir səhifə tamamlandığı anda onu çağırana ötürür, keçmiş particiya sətirlərini saxlamır; geri çağırma `ControlFlow::Break` qaytaranda dərhal dayanır, sonrakı particiyaları skan etmir və hər pəncərə dövrünün əsasında ifadə büdcəsini yoxlayır.
- `OrderedAppendPlan`: `ORDER BY` tam diapazon particiya açarı ilə başlayır və qalan filtr predikatı yoxdursa, particiya ardıcıllığı ilə skan aparır və erkən dayandırır; default particiya, diapazon olmayan strategiya və ya uyğun olmayan sıralama avtomatik adi `Append`-ə qayıdır. Qısa səhifənin tükənməməsi ev sahibinin öhdəliyini pozması kimi qəbul edilir.

### Partisiya arası sətir köçürməsi

- `MovePlan`: mənbə/məqsəd yolu, iki qatlı particiya açarları, köhnə və yeni sətirlər və onların indeks məqamları, təkrar yoxlanılması lazım olan unikal məhdudiyyətlər.
- `move_row`: köhnə sətiri qıxlamaq və dəyərinin plandakı köhnə sətirlə uyğunluğunu yoxlamaq, köhnə sətiri və indeksləri silmək, məqsəd sərhədlərini və unikal məhdudiyyətləri yoxlamaq, yeni sətiri və indeksləri daxil etmək, PostgreSQL ardıcıllığı ilə `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` və `RETURNING` tetikləyicilərini fəallaşdırmaq; `BEFORE UPDATE` hadisəsi həm OLD, həm də NEW dəyərlərini daşıyır. Qıxlanacaq dəyərin uyğun olmaması `40001` qaytarır, konkurent dəyişdirilmiş sətirin köçürülməsinin qarşısını alır.
- Mənbə və məqsəd fiziki cədvəlləri fərqli olduqda `MoveTxnReq::forbid_one_pc` həmişə doğrudur; backend bir mərhələli commit qaytarsa, xəta mesajı verilir.
- `MoveHost`: tranzaksiya daxilində qıxlama, sətir və indeks oxuma-yazma, unikalıq tədqiqi, tetikləyicilərin `!Send` ev sahib rolu.
