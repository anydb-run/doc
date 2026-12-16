# anydb_plpgsql

PostgreSQL 19 PL/pgSQL kompilyatori, interpresatori va istisno alt-transaksiya dvigateli.

Ushbu modul `CREATE FUNCTION`, `CREATE PROCEDURE` va anoniimli `DO` bloklarini indekslangan IR'ga kompilyatsiya qiladi; IR egasi bo'lgan `hio` reaktorda ishga tushiriladi; o'zgaruvchan slotlar kompilyatsiya vaqtida raqamlangan bo'lib, runtime paytida `Vec<OwnedDatum>` orqali to'g'ridan-to'g'ri indeks bo'yicha o'qiladi, nom bo'yicha qidiruv amalga oshirilmaydi.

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

  // Har bir yadro uchun bitta kesh; peshshida kompilyatsiya qilingan IR to'g'ridan-to'g'ri qayta ishlatiladi.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Haqiqiy ijrochi prepare/execute'ni TiKV transaktsiyalari va katalogga ulaydi.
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
- Istisnolar: `EXCEPTION` bloqiga kirish noyob savepoint qo'shaydi; qabul qilgandan so'ng faqat shu blokda bajarilgan yozishlar va yangi pesimistik blokirovkalar orqaga olib tashlanadi, mahalliy o'zgaruvchilar saqlanib qoladi, tranzaksiya foydalanish mumkin bo'lib qoladi (`25P02` holatiga tushmasdan) va `GET STACKED DIAGNOSTICS` to'ldiriladi.
- Transaksiya nazorati: faqat yuqori darajadagi atom bo'lmagan `CALL procedure()` `COMMIT`/`ROLLBACK` ga ruxsat beradi; aniq transaksiyalar, oddiy funksiyalar, teginarlar va `EXCEPTION` bloklari `2D000` qaytaradi. `COMMIT` davrini qamrab olgan `FOR rec IN SELECT` kursori sikl boshlanganda materializatsiya qilinadi.
- `LANGUAGE sql` ichki tahlil: `InlineEligibility` o'zgaruvchanlik, takroriy baholash, `STRICT` mosligi, `SECURITY DEFINER`, funksiya darajasidagi `SET` va rekursiv chaqirish sikllarini tekshiradi.

## Semantika

- `DECLARE ... CONSTANT` boshlang'ich qiymatga ega bo'lishi shart; konstantaga qo'yish kompilyatsiya vaqtida rad etiladi; `NOT NULL` o'zgaruvchiga `NULL` yozish `22004` xatoni keltirib chiqaradi.
- `GET CURRENT DIAGNOSTICS` faqat `ROW_COUNT` qabul qiladi; `GET STACKED DIAGNOSTICS` istisno maydonlarini qabul qiladi va faol qo'llovchi mavjud bo'lmasa `0Z002` ni keltirib chiqaradi.
- `AND` / `OR` SQL uch qiymatli mantiq bo'yicha qisqartirilgan baholashni amalga oshiradi, shuning uchun `false AND expr` ifodasida `expr` baholanmaydi.
- Blokga kirish uning e'lon qilgan slotlarini qayta tiklaydi; sikl ichidagi `DECLARE` bloqi har bir takrorlashda bo'sh o'zgaruvchilar bilan boshlanadi.
- `END` yorlig'i uning tegishli bloki yoki siklining yorlig'i bilan mos bo'lishi kerak; cho'zilgan bloklar nuqtai vergul bilan tugashi shart.
- `OUT` parametrli `RETURNS SETOF record` funksiya qatorlarni `RETURN NEXT;` orqali qaytaradi; `OUT` parametrli skalyar funksiya ijro boshidan oxirigacha yetganda chiqish qatorini qaytaradi.

## Dizayn

`PlSqlHost` nol xarajatli `!Send` xususiyatidir; chaqiruvchilar uni bir yadro ichida statik yo'naltirish orqali uzatadi. Interpretator faqat SQL matnini va parametrarni mezonga topshiradi, ifodalar ichidagi funksiya chaqirishlari va tur konversiyalari ham mezonga o'tadi, shu sababli bu qatlam kataloglar yoki tur kirish-chiqishiga bog'liq emas.

`LoweredRoutine` kompilyatsiya natijasi `anydb_sql_vm` ga pastga tushirilgandan keyingi muzlatilgan kirish nuqtasidir: u subrutina nomini va umumiy virtual mashinaning kirish blokini saqlaydi, `run` esa chaqiruvchi yadroda PostgreSQL ifoda semantikasi bilan ishlaydi. Kompilyatsiya ifodalanishi o'zgarishni davom ettira oladi, ammo chaqiruvchilar faqat ushbu bir imzoga tayanadi.

`EXCEPTION` uchun saqlash nuqtasi chuqurligi `PlSqlHost::savepoint_depth` orqali ochiq bo'ladi; chuqurlik noldan katta bo'lganda `TableStore` allaqachon saqlangan kalitlarni mahalliy ravishda olib tashqonimay olish uchun optimistik `kv_flush` ni kechiktiradi.

Funksiya keshi OID yoki manba matni xeshi bo'yicha indekslangan va intruziv bog'langan ro'yxat orqali LRU ro'yxatini saqlaydi; qidirish, ko'tarish va chiqarishlar barchasi `O(1)` darajada amalga oshiriladi.
