# anydb_plpgsql

PostgreSQL 19'un PL/pgSQL derleyicisi, yorumlayıcısı ve istisna alt-işlem motoru.

`CREATE FUNCTION`, `CREATE PROCEDURE` ve adlandırılmamış `DO` bloklarını dizinli IR'a derler; bu IR, sahipli `hio` reaktöründe çalışır; değişken yuvaları derleme zamanında numaralandırılır ve çalışma zamanında `Vec<OwnedDatum>` üzerinden doğrudan dizinle okunur, isim araması yapılmaz.

## Kullanım

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // Çekirdek başına bir önbellek; isabet durumunda derlenmiş IR doğrudan yeniden kullanılır.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Gerçek yürütücü, hazırla/çalıştır işlemlerini TiKV işlemlerine ve kataloğa bağlar.
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## Yetenekler

- Parametreler ve dönüşler: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skaler, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Akış kontrolü: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamik `EXECUTE ... USING`.
- İstisnalar: `EXCEPTION` içeren bir bloğa girildiğinde örtük bir kayıtlı nokta (savepoint) oluşturulur; yakalama sonrası yalnızca o blokta yapılan yazmalar ve yeni pesimistik kilitler geri alınır, yerel değişkenler korunur, işlem kullanılabilir kalmaya devam eder (`25P02` durumuna geçilmeden) ve `GET STACKED DIAGNOSTICS` doldurulur.
- İşlem kontrolü: yalnızca üst seviye atomik olmayan `CALL procedure()`, `COMMIT`/`ROLLBACK`'a izin verir; açık işlemler, sıradan işlevler, tetikleyiciler ve `EXCEPTION` blokları `2D000` döndürür. Bir `COMMIT` içinden geçen `FOR rec IN SELECT` imleci, döngü başladığında somutlaştırılır.
- `LANGUAGE sql` satır içi çözümleme: `InlineEligibility`, oynaklığı, yinelenen değerlendirmeyi, `STRICT` hizalamasını, `SECURITY DEFINER`'ı, işlev düzeyi `SET`'i ve özyinelemeli çağrı döngülerini denetler.

## Semantik

- `DECLARE ... CONSTANT` başlangıç değeri taşımak zorundadır; sabite atama derleme zamanında reddedilir; bir `NOT NULL` değişkene `NULL` yazmak `22004` hatası üretir.
- `GET CURRENT DIAGNOSTICS` yalnızca `ROW_COUNT` değerini kabul eder; `GET STACKED DIAGNOSTICS` istisna alanlarını kabul eder ve etkin bir işlemci bulunmadığında `0Z002` hatası üretir.
- `AND` / `OR`, SQL üç değerli mantığına göre kısa devre yapar; bu nedenle `false AND expr` ifadesi `expr`'i değerlendirmez.
- Bir bloğa girildiğinde o blokun bildirdiği yuvalar sıfırlanır; bir döngü içindeki `DECLARE` bloğu her yinelemede boş değişkenlerle başlar.
- Bir `END` etiketi, ait olduğu blok veya döngünün etiketiyle eşleşmelidir; iç içe bloklar noktalı virgülle sonlandırılmalıdır.
- `OUT` parametreli bir `RETURNS SETOF record` işlevi satırları `RETURN NEXT;` yoluyla döndürür; `OUT` parametreli bir skaler işlev, yürütme sona erdiğinde çıktı satırını döndürür.

## Tasarım

`PlSqlHost`, sıfır maliyetli bir `!Send` trait'idir; çağıranlar bunu tek bir çekirdek içinde statik dağıtım yoluyla iletir. Yorumlayıcı yalnızca SQL metnini ve parametreleri konağa iletir; ifadelerdeki işlev çağrıları ve tür dönüşümleri de yine konak üzerinden geçer, bu nedenle bu katman kataloğlara veya tür G/Ç'sine bağımlı değildir.

`LoweredRoutine`, derlenmiş çıktının `anydb_sql_vm`'e indirgemesi sonrası dondurulmuş giriş noktasıdır: rutin adı ve paylaşılan sanal makinenin giriş bloğunu saklar; `run` ise PostgreSQL ifade semantiğiyle çağıran çekirdekte çalıştırılır. Derleme temsili gelişmeye devam edebilir, oysa çağıranlar yalnızca bu tek imzaya bağımlıdır.

`EXCEPTION` için kayıt noktası derinliği `PlSqlHost::savepoint_depth` üzerinden açıklanır; derinlik sıfırdan büyük olduğunda `TableStore`, optimistik `kv_flush`'u ertelerek zaten kalıcılaştırılmış anahtarların yerel olarak çıkarılamaz hâle gelmesini engeller.

İşlev önbelleği, OID veya kaynak metni karmasıyla indekslenir ve içkin bağlantılı liste yoluyla bir LRU listesi sürdürür; aramalar, yükseltmeler ve atımların tümü `O(1)`'dir.
