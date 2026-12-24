# anydb_plpgsql

PostgreSQL 19'un PL/pgSQL derleyicisi, yorumlayıcısı ve istisna alt-işlem motoru.

`CREATE FUNCTION`, `CREATE PROCEDURE` ve anonim `DO` bloklarını, ait olduğu `hio` reaktöründe çalışan dizinlenmiş bir ara gösterime (IR) derler; değişken yuvaları derleme zamanında numaralandırılır ve çalışma zamanında ad araması gerektirmeden `Vec<OwnedDatum>` üzerinden doğrudan dizine göre okunur.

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

- Parametreler ve dönüş değerleri: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skaler, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Akış kontrolü: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamik `EXECUTE ... USING`.
- İstisna yönetimi: `EXCEPTION` içeren bir bloğa girildiğinde örtük bir kurtarma noktası itilir; yakalandıktan sonra yalnızca o blok içinde gerçekleştirilen yazma işlemleri ve yeni karamsar kilitler geri alınır, yerel değişkenler korunur, işlem kullanılabilir kalır (`25P02` durumuna girilmez) ve `GET STACKED DIAGNOSTICS` doldurulur.
- İşlem kontrolü: Yalnızca en üst düzey atomik olmayan `CALL procedure()` işlemleri `COMMIT`/`ROLLBACK` yapabilir; açık işlemler, normal fonksiyonlar, tetikleyiciler ve `EXCEPTION` blokları `2D000` döndürür. `COMMIT` ötesi `FOR rec IN SELECT` imleçleri döngü başında somutlaştırılır.
- `LANGUAGE sql` satır içi analizi: `InlineEligibility`, değişkenliği, tekrarlanan değerlendirmeyi, `STRICT` uyumunu, `SECURITY DEFINER`'ı, fonksiyon düzeyindeki `SET`'leri ve özyinelemeli çağrı döngülerini kontrol eder.

## Semantik

- `DECLARE ... CONSTANT` ifadesinin bir başlangıç değerine sahip olması gerekir; sabitlere yapılan atamalar derleme zamanında reddedilir; `NOT NULL` bir değişkene `NULL` yazmak `22004` hatasını tetikler.
- `GET CURRENT DIAGNOSTICS` yalnızca `ROW_COUNT`'u kabul eder; `GET STACKED DIAGNOSTICS` istisna alanlarını kabul eder ve aktif bir işleyici yoksa `0Z002` hatası fırlatır.
- `AND` / `OR` operatörleri SQL'in üç değerli mantığına göre kısa devre değerlendirmesi yapar, bu nedenle `false AND expr` ifadesi `expr`'i değerlendirmez.
- Bir bloğa girildiğinde içinde bildirilen değişken yuvaları sıfırlanır; döngü içindeki `DECLARE` bloklarının değişkenleri her yineleme başında boştur.
- `END` etiketi, bulunduğu bloğun veya döngünün etiketiyle eşleşmelidir; iç içe bloklar noktalı virgülle sonlandırılmalıdır.
- `OUT` parametreli `RETURNS SETOF record` fonksiyonları `RETURN NEXT;` ile satır döndürür; `OUT` parametreli skaler fonksiyonlar ise yürütme sonuna ulaştığında çıktı satırını döndürür.

## Tasarım

`PlSqlHost`, sıfır maliyetli bir `!Send` trait'idir; çağırıcı taraf tarafından tek bir çekirdek içinde statik dağıtım yoluyla aktarılır. Yorumlayıcı, ana makineye yalnızca SQL metnini ve parametreleri iletir; ifadelerdeki fonksiyon çağrıları ve tür dönüşümleri de ana makine aracılığıyla gerçekleştirilir, bu nedenle bu katman dizine veya tür G/Ç'sine bağlı değildir.

`LoweredRoutine`, derleme çıktısının `anydb_sql_vm`'e indirgenmesiyle elde edilen dondurulmuş bir giriş noktasıdır: rutin adını ve paylaşılan sanal makinenin giriş bloğunu depolar; `run` yöntemi, çağrı çekirdeğinde PostgreSQL ifade semantiğiyle yürütülür. Derlenmiş gösterim gelişmeye devam edebilirken çağırıcı taraf yalnızca bu tek imzaya güvenir.

`EXCEPTION` kaydedilen nokta derinliği `PlSqlHost::savepoint_depth` üzerinden dışa açılır; derinlik sıfırdan büyük olduğunda, `TableStore` kalıcılaştırılmış anahtarların yerel olarak boşaltılamaz hale gelmesini önlemek amacıyla iyimser `kv_flush` işlemini erteler.

Fonksiyon önbelleği OID veya kaynak metin karma değerine göre indekslenir ve LRU listesi istilacı bağlı listeyle sürdürülür; arama, yükseltme ve listeden çıkarma işlemleri hepsi `O(1)` karmaşıklığındadır.
