# anydb_plpgsql

PostgreSQL 19 ning PL/pgSQL kompilyatori, interpretatori va istisno subtransaksiya dvigateli.

U `CREATE FUNCTION`, `CREATE PROCEDURE` va anonim `DO` bloklarini indekslangan IR ga kompilyatsiya qilib, tegishli `hio` reaktorida bajaradi; o'zgaruvchan slotlar kompilyatsiya paytida raqamlanadi, ish vaqtida esa `Vec<OwnedDatum>` indeksi orqali bevosita o'qiladi, nom bo'yicha qidiruv amalga oshirilmaydi.

## Ishlatish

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

  // Har bir yadro uchun alohida kesh; mos kelishda kompilyatsiya qilingan IR bevosita qayta ishlatiladi.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Haqiqiy ijrochi `prepare/execute` amallarini TiKV transaksiyasi va katalogiga ulaydi.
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

## Imkoniyatlar

- Parametrlar va qaytariladigan qiymatlar: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalyarlar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Boshqaruv oqimi: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamik `EXECUTE ... USING`.
- Istisnolar: `EXCEPTION` bloki ichiga kirilganda yashirin saqlash nuqtasi yoziladi; qo'lga kiritilgandan keyin faqat shu blok yozgan ma'lumotlar va yangi pessimistik qulf ortga qaytariladi, mahalliy o'zgaruvchilar saqlanib qoladi, transaksiya qayta ishlatilishiga tayyor bo'lib qoladi (`25P02` holatiga o'tmaydi) va `GET STACKED DIAGNOSTICS` to'ldiriladi.
- Transaksiya boshqaruvi: faqat eng yuqori darajadagi atomik bo'lmagan `CALL procedure()` `COMMIT`/`ROLLBACK` ga ruxsat beradi; ochiq transaktsiyalar, oddiy funksiyalar, triggerlar va `EXCEPTION` bloki ichida `2D000` qaytariladi. `COMMIT` orqali ajralgan `FOR rec IN SELECT` kursori siklga kirilganda allaqachon materializatsiya qilingan bo'ladi.
- `LANGUAGE sql` ichki tahlili: `InlineEligibility` o'zgaruvchanlik, takroriy hisoblash, `STRICT` mosligi, `SECURITY DEFINER`, funksiya darajasidagi `SET` va rekursiv chaqiruv halqasini tekshiradi.

## Semantika

- `DECLARE ... CONSTANT` albatta dastlabki qiymatga ega bo'lishi kerak; doimiy qiymatlarga yozish kompilyatsiya paytida rad etiladi; `NOT NULL` o'zgaruvchiga `NULL` yozilganda `22004` xatosi chiqariladi.
- `GET CURRENT DIAGNOSTICS` faqat `ROW_COUNT` ni qabul qiladi; `GET STACKED DIAGNOSTICS` istisno maydonlarini qabul qiladi, faol protsessor mavjud bo'lmasa esa `0Z002` xatosini chiqaradi.
- `AND` / `OR` SQL ning uch qiymatli mantiqiga muvofiq qisqartiriladi, shu sababli `false AND expr` ifodasida `expr` hisoblanmaydi.
- Blok ichiga kirilganda shu blokda e'lon qilingan slotlar qayta o'rnatiladi; sikl ichidagi `DECLARE` bloki har bir iteratsiyada bo'sh o'zgaruvchilar to'plami bilan boshlanadi.
- `END` belgisi blok yoki sikl belgisi bilan mos kelishi kerak, ichma-ich bloklar esa albatta nuqtali vergul bilan tugatilishi lozim.
- `OUT` parametrlarga ega `RETURNS SETOF record` funksiyasi `RETURN NEXT;` orqali satrlarni qaytaradi; `OUT` parametrlarga ega skalyar funksiya bajarilish yakunida chiqish satrini qaytaradi.

## Dizayn

`PlSqlHost` — qo'shimcha xarajatsiz `!Send` treydi; chaqiruvchi tomon uni bir yadro ichida statik taqsimot orqali uzatadi. Interpretator hostga faqat SQL matni va parametrlarni topshiradi, ifodadagi funksiya chaqiruvlari hamda tur o'zgartirishlari ham host orqali bajariladi, shu sababli bu yerda katalog va tur I/O sga bog'liqlik yo'q.

`LoweredRoutine` kompilyatsiya natijasini `anydb_sql_vm` darajasiga tushirib, muzlatilgan kirish nuqtasini hosil qiladi: u rutina nomi va umumiy virtual mashinaning kirish blokini saqlaydi, `run` esa PostgreSQL ifoda semantikasi asosida chaqiruv yadrosida bajariladi. Kompilyatsiya ifodasi keyinchalik rivojlantirilishda davom etishi mumkin, chaqiruvchi esa faqat shu imzoga tayanadi.

`EXCEPTION` saqlash nuqtasining chuqurligi `PlSqlHost::savepoint_depth` orqali taqdim etiladi; `TableStore` chuqurlik noldan katta bo'lganda optimistik `kv_flush` ni kechiktiradi, shu tariqa diskka yozilgan kalitlarni lokal ravishda olib tashlab bo'lmasligining oldini oladi.

Funksiya keshi OID yoki manba matni gashi bo'yicha indekslanadi va LRU ni saqlash uchun intruziv bog'langan ro'yxatdan foydalaniladi; qidiruv, ro'yxatda yuqoriga ko'tarish va keshdan chiqarish operatsiyalari `O(1)` vaqt talab qiladi.
