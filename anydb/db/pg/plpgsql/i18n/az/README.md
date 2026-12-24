# anydb_plpgsql

PostgreSQL 19 üçün PL/pgSQL kompilyatoru, interpretatoru və istisna alt-müqavilə mühərriki.

O, `CREATE FUNCTION`, `CREATE PROCEDURE` və anonim `DO` bloklarını indekslənmiş aralıq təsvirə (IR) kompilyasiya edir; bu IR öz `hio` reaktorunda işləyir. Dəyişən yuvaları kompilyasiya zamanı nömrələnir və icra zamanı ad axtarışı tələb olunmadan birbaşa indeks üzrə `Vec<OwnedDatum>` vasitəsilə oxunur.

## İstifadə qaydası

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

  // Hər nüvə üçün bir keş; uyğunluq halında kompilyasiya olunmuş IR birbaşa yenidən istifadə olunur.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Əməli icraçı `prepare/execute` əməliyyatlarını TiKV müqavilələri və kataloqu ilə əlaqələndirir.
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

## Xüsusiyyətlər

- Parametrlər və qaytarılan qiymətlər: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalyar qiymətlər, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- İdarə axını: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamik `EXECUTE ... USING`.
- İstisnaların idarə edilməsi: `EXCEPTION` olan bloka daxil olarkən gizli saxlama nöqtəsi yaradılır; istisna tutulduqdan sonra yalnız həmin blok daxilində həyata keçirilən yazma əməliyyatları və yeni pessimistik kilidlər geri alınır. Lokal dəyişənlər qorunur, müqavilə isə istifadə oluna bilən vəziyyətdə qalır (`25P02` vəziyyətinə keçmir) və `GET STACKED DIAGNOSTICS` məlumatları doldurulur.
- Müqavilənin idarə edilməsi: yalnız ən yuxarı səviyyədəki atomik olmayan `CALL procedure()` `COMMIT`/`ROLLBACK` icazə verir; açıq müqavilələr, adi funksiyalar, tetikleyicilər və `EXCEPTION` blokları `2D000` qaytarır. `COMMIT`-dən keçən `FOR rec IN SELECT` kursoru dövrə başlanarkən materialaşdırılır.
- `LANGUAGE sql` daxili təhlili: `InlineEligibility` dəyişkənliyi, təkrar hesablama, `STRICT` uyğunluğunu, `SECURITY DEFINER`-i, funksiya səviyyəli `SET`-ləri və rekursiv çağırış dövrələrini yoxlayır.

## Semantik

- `DECLARE ... CONSTANT` mütləq ilkin qiymətə malik olmalıdır; sabitə qiymət təyin edilməsi kompilyasiya zamanı rədd edilir; `NOT NULL` dəyişəninə `NULL` yazmaq `22004` istisnasını doğurur.
- `GET CURRENT DIAGNOSTICS` yalnız `ROW_COUNT`-u qəbul edir; `GET STACKED DIAGNOSTICS` isə istisna sahələrini qəbul edir və aktiv emalçı olmadıqda `0Z002` istisnası yaradır.
- `AND` / `OR` SQL-in üç qiymətli məntiqinə uyğun olaraq qısa dövrlü hesablama aparır, buna görə də `false AND expr` ifadəsi `expr`-i hesablamaqdan çəkinir.
- Bloka daxil olarkən onun elan edilmiş dəyişən yuvaları sıfırlanır; dövr daxilindəki `DECLARE` bloklarında dəyişənlər hər iterasiyanın əvvəlində boş olur.
- `END` etiketi mütləq öz blokunun və ya dövrünün etiketi ilə uyğun gəlməlidir; iç-içə bloklar nöqtəli vergül ilə başa çatmalıdır.
- `OUT` parametrləri olan `RETURNS SETOF record` funksiyaları `RETURN NEXT;` vasitəsilə sətirləri qaytarır; `OUT` parametrləri olan skalyar funksiyalar isə icra sona çatdıqda çıxış sətirini qaytarır.

## Dizayn

`PlSqlHost` sıfır xərcli `!Send` treydidir; çağırıcı tərəf onu statik yönləndirmə vasitəsilə eyni nüvə daxilində ötürür. Interpretator hosta yalnız SQL mətnini və parametrləri ötürür; ifadələrdəki funksiya çağırışları və tip çevirmələri də host vasitəsilə həyata keçirilir. Buna görə bu qat kataloqa və ya tip I/O-suna asılı deyil.

`LoweredRoutine` kompilyasiya nəticəsinin `anydb_sql_vm` səviyyəsinə endirilməsindən sonra dondurulmuş giriş nöqtəsidir: o, rutinin adını və paylaşılan virtual maşının giriş blokunu saxlayır; `run` metodu çağırış nüvəsində PostgreSQL ifadə semantikasına uyğun icra olunur. Kompilyasiya təsviri inkişaf etdirilə bilər, çağırıcı tərəf isə yalnız bu yeganə imzaya arxalanır.

`EXCEPTION` saxlama nöqtələrinin dərinliyi `PlSqlHost::savepoint_depth` vasitəsilə açıqlanır; dərinlik sıfırdan böyük olduqda `TableStore` artıq diskə yazılmış açarların yerli olaraq silinməsinin qarşısını almaq üçün optimist `kv_flush` əməliyyatını gecikdirir.

Funksiya keşi OID-ə və ya mənbə mətninin həşinə görə indekslənir və müdaxiləli siyahı vasitəsilə LRU siyahısını idarə edir; axtarış, sıralamanın yüksəldilməsi və siyahıdan çıxarma əməliyyatlarının hamısı `O(1)` vaxt aparır.
