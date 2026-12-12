# anydb_plpgsql

PostgreSQL 19-un PL/pgSQL kompilyatoru, interpretatoru və istisna alt-müəssisə mühərriki.

O, `CREATE FUNCTION`, `CREATE PROCEDURE` və anonim `DO` bloklarını indekslənmiş IR-ə kompilyasiya edir və mənsub olduğu `hio` reaktoru üzərində icra edir; dəyişən yuvaları kompilyasiya mərhələsində nömrələnir, iş zamanı isə ad axtarışı aparılmadan birbaşa `Vec<OwnedDatum>` indeksi ilə oxunur.

## İstifadə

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

  // Hər nüvə üçün bir keş; uyğunluq halında kompilyasiya edilmiş IR birbaşa yenidən istifadə olunur.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Real icraçı `prepare`/`execute` əməliyyatlarını TiKV müəssisəsinə və kataloquna bağlayır.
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

## İmkanlar

- Parametrlər və qaytarılan dəyərlər: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalyar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Nəzarət axını: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamik `EXECUTE ... USING`.
- İstisnalar: `EXCEPTION` əhatə edən bloqa daxil olarkən gizli saxlama nöqtəsi yığa əlavə olunur; tutulduqdan sonra yalnız həmin blokun yazıları və yeni pessimistik kilidlər geri qaytarılır, lokal dəyişənlər saxlanılır, müəssisə bərpası əlçatan olur (`25P02` vəziyyətinə keçmir) və `GET STACKED DIAGNOSTICS` doldurulur.
- Müəssisə nəzarəti: yalnız ən yuxarı səviyyədəki qeyri-atomik `CALL procedure()` `COMMIT`/`ROLLBACK` icazə edir; açıq müəssisələr, adi funksiyalar, tetikləyicilər və `EXCEPTION` blokları daxilində `2D000` qaytarılır. `COMMIT`-i keçən `FOR rec IN SELECT` kursoru dövrə daxil olarkən artıq materializasiya olunur.
- `LANGUAGE sql` daxili analiz: `InlineEligibility` dəyişkənliyi, təkrar hesablama, `STRICT` uyğunluğunu, `SECURITY DEFINER`-i, funksiya səviyyəli `SET`-i və rekursiv çağırış dövrələrini yoxlayır.

## Semantika

- `DECLARE ... CONSTANT` mütləq ilkin dəyərlə təchiz olunmalıdır; sabitə qiymət təyin edilməsi kompilyasiya mərhələsində rədd edilir; `NOT NULL` dəyişəninə `NULL` yazılarkən `22004` xətası verilir.
- `GET CURRENT DIAGNOSTICS` yalnız `ROW_COUNT`-u qəbul edir; `GET STACKED DIAGNOSTICS` isə istisna sahələrini qəbul edir və aktiv emalçı olmadıqda `0Z002` xətası verir.
- `AND` / `OR` SQL-in üçdəyərli məntiqinə uyğun qısaqapanma ilə işləyir, ona görə də
- Blok daxil olarkən bu blokda elan edilmiş yuvalar sıfırlanır; dövr daxilindəki `DECLARE` bloku hər iterasiyada boş dəyişənlərdən başlayır.
- `END` etiketi blok və ya dövr etiketi ilə uyğun olmalıdır; qoşalaşmış bloklar nöqtəli vergüllə başa çatmalıdır.
- `OUT` parametrləri olan `RETURNS SETOF record` funksiyaları sətirləri `RETURN NEXT;` ilə qaytarır; `OUT` parametrləri olan skalyar funksiyalar isə icra sonuna çatdıqda çıxış sətirlərini qaytarır.

## Dizayn

`PlSqlHost` sıfır xərcləməli `!Send` treytidir; çağırıcı tərəf onu tək nüvə daxilində statik paylama ilə ötürür. Şərhverici yalnız SQL mətnini və parametrləri hosta təhvil verir, ifadələrdəki funksiya çağırışları və tip çevirmələri də host vasitəsilə həyata keçirilir, buna görə burada kataloqa və tip I/O-suna asılılıq yoxdur.

`LoweredRoutine` kompilyasiya məhsulunun `anydb_sql_vm` səviyyəsinə endirilmiş dondurulmuş giriş nöqtəsidir: o, rutinin adını və paylaşılan virtual maşının giriş blokunu saxlayır; `run` isə PostgreSQL ifadə semantikasına uyğun olaraq çağırış nüvəsində icra olunur. Kompilyasiya nümayəndəsi sonrakı inkişafa uğraya bilər, çağırıcı tərəf isə yalnız bu imzaya arxalanır.

`EXCEPTION` üçün saxlama nöqtəsinin dərinliyi `PlSqlHost::savepoint_depth` vasitəsilə açıqlanır; `TableStore` dərinlik sıfırdan böyük olduqda optimist `kv_flush` əməliyyatını təxirə salaraq artıq disyə yazılmış açarların yerli olaraq çıxarıla bilməməsinin qarşısını alır.

Funksiya keşişi OID-ə və ya mənbə mətninin heşinə görə indekslənir; LRU-nu saxlamaq üçün intruziv siyahıdan istifadə edilir; axtarış, yüksəltmə və çıxarma əməliyyatlarının hamısı `O(1)` mürəkkəbliyindədir.
