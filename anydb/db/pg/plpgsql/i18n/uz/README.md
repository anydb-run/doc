# anydb_plpgsql

PostgreSQL 19’ning PL/pgSQL kompilyatori, interpretatori va istisnolar uchun subtransaksiya mexanizmi.

U `CREATE FUNCTION`, `CREATE PROCEDURE` hamda anonim `DO` bloklarini indekslangan oraliq ifodaga (IR) kompilyatsiya qiladi; bu IR tegishli `hio` reaktorida ishlaydi. O‘zgaruvchilar uchun yuvalar kompilyatsiya paytida raqamlanadi va ish vaqtida `Vec<OwnedDatum>` orqali indeks bo‘yicha bevosita o‘qiladi, nom bo‘yicha qidiruv talab etilmaydi.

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

  // Har bir yadro uchun bitta kesh; mos kelishda kompilyatsiya qilingan IR bevosita qayta ishlatiladi.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Haqiqiy ijrochi `prepare/execute` operatsiyalarini TiKV transaksiyalari va katalogiga ulaydi.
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

- Parametrlar va qaytish qiymatlari: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, skalyar qiymatlar, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Boshqaruv oqimi: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, dinamik `EXECUTE ... USING`.
- Istisnolarni qayta ishlash: `EXCEPTION` bo‘lgan blokka kirilganda yashirin saqlash nuqtasi yuboriladi; istisno qo‘lga olingach, faqat shu blok ichida bajarilgan yozuvlar va yangi pessimistik qulflar ortga qaytariladi, mahalliy o‘zgaruvchilar saqlanib qoladi, transaksiya esa ishlatilishda davom etadi (`25P02` holatiga o‘tmaydi) va `GET STACKED DIAGNOSTICS` to‘ldiriladi.
- Transaksiyalarni boshqarish: faqat yuqori darajadagi atomik bo‘lmagan `CALL procedure()` `COMMIT`/`ROLLBACK` qilishga ruxsat etadi; ochiq transaksiyalar, oddiy funksiyalar, triggerlar va `EXCEPTION` bloklari esa `2D000` qaytaradi. `COMMIT` orqali ajralgan `FOR rec IN SELECT` kursori sikl boshida materializatsiya qilinadi.
- `LANGUAGE sql` ichki tahlili: `InlineEligibility` o‘zgaruvchanlik, takroriy hisoblash, `STRICT` mosligi, `SECURITY DEFINER`, funksiya darajasidagi `SET` hamda rekursiv chaqiruv halqalarini tekshiradi.

## Semantika

- `DECLARE ... CONSTANT` dastlabki qiymatga ega bo‘lishi shart; doimiy o‘zgaruvchiga qiyma berish kompilyatsiya paytida rad etiladi; `NOT NULL` o‘zgaruvchiga `NULL` yozish `22004` xatosini yuzaga keltiradi.
- `GET CURRENT DIAGNOSTICS` faqat `ROW_COUNT` ni qabul qiladi; `GET STACKED DIAGNOSTICS` esa istisno maydonlarini qabul qiladi va faol protsessor mavjud bo‘lmasa `0Z002` xatosini yuzaga keltiradi.
- `AND` / `OR` SQL’ning uch qiymatli mantiqiga muvofiq qisqartirilgan hisoblashni amalga oshiradi, shu sababli `false AND expr` ifodasi `expr` ni hisoblamaydi.
- Blokka kirilganda unda e’lon qilingan o‘zgaruvchilar yuvalari qayta o‘rnatiladi; sikl ichidagi `DECLARE` bloklarida o‘zgaruvchilar har bir iteratsiya boshida bo‘sh bo‘ladi.
- `END` belgisi o‘zi joylashgan blok yoki sikl belgisi bilan mos kelishi shart; ichma-ich bloklar nuqtali vergul bilan tugatilishi kerak.
- `OUT` parametrlarga ega `RETURNS SETOF record` funksiyasi `RETURN NEXT;` orqali satrlarni qaytaradi; `OUT` parametrlarga ega skalyar funksiya esa bajarilish oxiriga yetganda chiqish satrini qaytaradi.

## Dizayn

`PlSqlHost` — qo‘shimcha xarajatsiz `!Send` treyti; chaqiruvchi uni bir yadro ichida statik dispersiya orqali uzatadi. Interpretator hostga faqat SQL matni va parametrlarni yuboradi; ifodalardagi funksiya chaqiruvlari hamda tur o‘zgartirishlari ham host orqali bajariladi, shu sababli bu qatlam katalog yoki tur I/O ga bog‘liq emas.

`LoweredRoutine` — kompilyatsiya natijasini `anydb_sql_vm` darajasigacha tushirish orqali hosil qilingan muzlatilgan kirish nuqtasi: u rutin nomini va umumiy virtual mashinaning kirish blokini saqlaydi; `run` chaqiruv yadrosida PostgreSQL ifodalar semantikasi asosida bajariladi. Kompilyatsiya ifodasi keyinchalik rivojlantirilishi mumkin, chaqiruvchi esa faqat shu bitta imzo bilan ishlaydi.

`EXCEPTION` saqlash nuqtalarining chuqurligi `PlSqlHost::savepoint_depth` orqali taqdim etiladi; chuqurlik noldan katta bo‘lganda, `TableStore` optimistik `kv_flush` ni kechiktiradi, shu tariqa allaqachon doimlashtirilgan kalitlarning lokal ravishda olib tashlanib ketishiga yo‘l qo‘ymaydi.

Funksiyalar keshi OID yoki manba matni gashi bo‘yicha indekslanadi va intruziv bog‘langan ro‘yxat yordamida LRU ro‘yxatini saqlaydi; qidiruv, ro‘yxat boshiga ko‘tarish va ro‘yxatdan chiqarish operatsiyalari `O(1)` vaqt talab qiladi.
