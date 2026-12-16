# anydb_plpgsql

PostgreSQL 19-un PL/pgSQL kompilyatoru, inteqresi və istisna alt-transaksiya mühərriki.

Bu, `CREATE FUNCTION`, `CREATE PROCEDURE` və anonim `DO` bloklarını indekslənmiş IR-ə kompilyasiya edir; IR sahib `hio` reaktorda icra olunur; dəyişən slotları kompilyasiya vaxtı nömrələnir və icra vaxtı `Vec<OwnedDatum>` vasitəsilə birbaşa indeksə görə oxunur, ad axtarışı aparılmır.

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

  // Hər core üçün bir keş; xəlitə halında kompilyasiya edilmiş IR birbaşa yenidən istifadə olunur.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Əsl icracı prepare/execute-i TiKV transakiyalarına və kataloqa bağlayır.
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

## Qabiliyyətlər

- Parametr və qayıtlar: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalyarlar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- İdarə axını: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamik `EXECUTE ... USING`.
- İstisnalar: `EXCEPTION` ilə bloğa daxil olanda implicit savepoint push olunur; tutulmadan sonra yalnız həmin blokdə aparılmış yazma əməliyyatları və yeni pessimistik qıflar geri qaytarılır, lokal dəyişənlər saxlanılır, transaksiya işlək qalır (`25P02`-yə daxil olunmur) və `GET STACKED DIAGNOSTICS` doldurulur.
- Transaksiya idarəetməsi: yalnız üst səviyyəli atomik olmayan `CALL procedure()` `COMMIT`/`ROLLBACK`-a icazə verir; açıq transaksiyalar, adi funksiyalar, tetikləyicilər və `EXCEPTION` blokları `2D000` qaytarır. `COMMIT`-ə uzanan `FOR rec IN SELECT` kursoru dövr başladığı anda materializasiya olunur.
- `LANGUAGE sql` daxili təhlil: `InlineEligibility` volatilliyi, təkrarlı qiymətləndirməni, `STRICT` uyğunluğunu, `SECURITY DEFINER`, funksiya səviyyəsində `SET` və rekursiv çağırış dövrünü yoxlayır.

## Semantik

- `DECLARE ... CONSTANT` əsas qiymətə malik olmalıdır; sabitə təyinat kompilyasiya zamanı rədd edilir; `NOT NULL` dəyişənə `NULL` yazmaq `22004` xətasını yaradır.
- `GET CURRENT DIAGNOSTICS` yalnız `ROW_COUNT` qəbul edir; `GET STACKED DIAGNOSTICS` istisna sahələrini qəbul edir və aktiv məcburlayıcı olmadıqda `0Z002` xətasını yaradır.
- `AND` / `OR` SQL üçqiymətli məntiqinə əsasən qısa qiymətləndirməyə uğrayır, beləliklə `false AND expr` ifadəsi `expr`-i qiymətləndirmir.
- Blokun daxil olunması onun bildirdiyi yaddaş sahələrini sıfırlayır; dövr daxilindəki `DECLARE` bloku hər təkrarda boş dəyişənlərlə başlayır.
- `END` etiketi onun bloku və ya dövrünün etiketi ilə uyğun gəlməlidir; qoşaq bloqlar nöqte-virgül ilə yekunlaşmalıdır.
- `OUT` parametrləri olan `RETURNS SETOF record` funksiyası sətirləri `RETURN NEXT;` vasitəsilə qaytarır; `OUT` parametrləri olan skalyar funksiya icra sona çatdıqda çıxış sətirini qaytarır.

## Dizayn

`PlSqlHost` sıfır yüklə `!Send` trait-diridir; çağırıcılar onu tək mərkəzi daxilində statik dispetch vasitəsilə ötürür. İnterpretor hosta yalnız SQL mətni və parametrləri ötürür, ifadələrdəki funksiya çağırışları və tip çevirmələri də host vasitəsilə həyata keçir, buna görə bu qat kataloqlara və tip I/O-dan asılı deyil.

`LoweredRoutine` kompilyasiya nəticəsini `anydb_sql_vm`-ə endirdikdən sonra donmuş giriş nöqtəsidir: o, rutina adını və ortaq virtual maşının giriş bloğunu saxlayır, `run` isə PostgreSQL ifadə semantikasına uyğun olaraq çağırış mərkəzində icra olunur. Kompilyasiya təmsili inkişafa davam edə bilər, halbuki çağırıcılar yalnız bu bir imzaya asılıdırlar.

`EXCEPTION` üçün savepoint dərinliyi `PlSqlHost::savepoint_depth` vasitəsilə açıqlanır; dərinlik sıfırdan böyük olduqda `TableStore` artıq saxlanılmış açarların yerlilə çıxarılmasını qeyri-mümkün etməmək üçün optimist `kv_flush`-ı təxirə salır.

Funksiya keşi OID və ya mənbə mətni hashi ilə indekslənir və LRU siyahısını invaziv zəncirvari siyahı vasitəsilə saxlayır; axtarış, yüksəlmə və çıxarış bütün hallarda `O(1)`-dir.
