# anydb_plpgsql

PostgreSQL 19'un PL/pgSQL derleyicisi, yorumlayıcısı ve istisna alt-işlem motoru.

`CREATE FUNCTION`, `CREATE PROCEDURE` ve anonim `DO` bloklarını dizinli IR'ye derleyerek içinde bulunduğu `hio` reaktöründe yürütür; değişken yuvaları derleme zamanında numaralandırılır, çalışma zamanında doğrudan `Vec<OwnedDatum>` alt indeksiyle okunur, ad araması yapılmaz.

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

  // Her çekirdek için bir önbellek; isabet durumunda derlenmiş IR doğrudan yeniden kullanılır.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Gerçek yürütücü, prepare/execute işlemlerini TiKV işlemleri ve dizine bağlar.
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

## Özellikler

- Parametreler ve dönüşler: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalerler, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Kontrol akışı: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamik `EXECUTE ... USING`.
- İstisnalar: `EXCEPTION` içeren bir bloğa girildiğinde örtük bir kurtarma noktası yığına eklenir; yakalama sonrasında yalnızca bu bloğun yazdıkları ve yeni karamsar kilitler geri alınır, yerel değişkenler korunur, işlem kullanılabilir durumuna döner (`25P02` durumuna girilmez) ve `GET STACKED DIAGNOSTICS` doldurulur.
- İşlem kontrolü: Yalnızca en üst düzey atomik olmayan `CALL procedure()` işlemleri `COMMIT`/`ROLLBACK` yapabilir; açık işlemler, normal fonksiyonlar, tetikleyiciler ve `EXCEPTION` blokları içinde `2D000` döndürülür. `COMMIT` ötesi `FOR rec IN SELECT` imleçleri, döngüye girildiğinde somutlaştırılmıştır.
- `LANGUAGE sql` satır içi analizi: `InlineEligibility`, değişkenlik, tekrarlanan değerlendirme, `STRICT` uyumu, `SECURITY DEFINER`, fonksiyon düzeyinde `SET` ve özyinelemeli çağrı döngülerini denetler.

## Semantik

- `DECLARE ... CONSTANT` bir başlangıç değerine sahip olmalıdır; sabitlere yapılan atamalar derleme zamanında reddedilir; `NOT NULL` bir değişkene `NULL` yazıldığında `22004` hatası verilir.
- `GET CURRENT DIAGNOSTICS` yalnızca `ROW_COUNT` kabul eder; `GET STACKED DIAGNOSTICS` istisna alanlarını kabul eder ve aktif bir işleyici olmadığında `0Z002` hatası verir.
- `AND` / `OR` operatörleri SQL'in üç değerli mantığına göre kısa devre yapar; bu nedenle `false AND expr` ifadesi `expr`'i değerlendirmez.
- Bir bloğa girildiğinde, o blokta bildirilen yuvalar sıfırlanır; döngü içindeki `DECLARE` blokları her yinelemede boş değişkenlerle başlar.
- `END` etiketi, blok veya döngü etiketiyle aynı olmalıdır; iç içe bloklar noktalı virgülle bitirilmelidir.
- `OUT` parametreli `RETURNS SETOF record` fonksiyonları satırları `RETURN NEXT;` ile döndürür; `OUT` parametreli skaler fonksiyonlar ise yürütme sonuna ulaştığında çıktı satırını döndürür.

## Tasarım

`PlSqlHost`, sıfır ek yük gerektirmeyen bir `!Send` trait'idir; çağırıcı taraf, tek bir çekirdek içinde statik dağıtım yoluyla aktarım yapar. Yorumlayıcı, SQL metnini ve parametreleri yalnızca ana makineye iletir; ifadelerdeki fonksiyon çağrıları ve tür dönüşümleri de ana makine üzerinden yürütülür, bu nedenle burada dizine veya tür G/Ç'sine bağımlı değildir.

`LoweredRoutine`, derleme çıktısının `anydb_sql_vm`'e indirilen donmuş giriş noktasıdır: rutin adını ve paylaşılan sanal makinenin giriş bloğunu saklar; `run`, PostgreSQL ifade semantiğiyle çağrı yapılan çekirdek üzerinde yürütülür. Derleme temsili gelecekte geliştirilmeye devam edilebilirken çağırıcı taraf yalnızca bu imzaya güvenir.

`EXCEPTION` kurtarma noktalarının derinliği `PlSqlHost::savepoint_depth` aracılığıyla dışarıya açılır; `TableStore`, derinlik sıfırdan büyük olduğunda iyimser `kv_flush` işlemini erteleyerek diske yazılmış anahtarların yerel olarak geri alınamamasını önler.

Fonksiyon önbelleği, OID veya kaynak metin karma değerine göre dizinlenir ve LRU'yu yönetmek için müdahaleci bir bağlı liste kullanır; arama, yükseltme ve eleme işlemlerinin tümü `O(1)`'dir.
