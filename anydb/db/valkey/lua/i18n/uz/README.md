# anydb_valkey_lua

AnyDB Valkey(Redis) Lua 5.1 skriptlari va Valkey 9 Function ish vaqti bilan mos keladi; u hamkorlikka asoslangan steksiz/reyestrli asinxron virtual mashina orqali saqlash buyruqlarini ishga tushiradi, thread pool va yadro o'rtasidagi blokirovka yo'q.

## Standartda RESP2 ishlaydi, `setresp(3)` esa RESP3'ni yoqadi.

- Yuqori oqimdagi Valkey standartlariga muvofiq, har bir `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` va `FCALL_RO` chaqiruvi skript ish muhitini RESP2 asosida mustaqil ravishda boshlaydi; mijoz ulanish darajasidagi protokol versiyasini meros qilmaydi va ifloslantirmaydi.
- Skript va Function ichida `redis` hamda `server` global interfeys jadvallari bir vaqtning o'zida ulanadi; `redis.setresp(3)` yoki `server.setresp(3)` orqali RESP3'ni oshkora yoqish mumkin (shuningdek, istalgan payt `setresp(2)` orqali eski holatga qaytish mumkin). Keyingi `call` / `pcall` chaqiruvlari va qaytish qiymatlari eng so'nggi protokol versiyasiga muvofiq ikki tomonlama tur o'zgartirishdan o'tadi.
- RESP3 rejimida `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` va `{ set = ... }` kabi barcha maxsus turdagi ma'lumotlarni to'liq tasvirlash qo'llab-quvvatlanadi; mijozga qaytarilganda esa ulanish sessiyasida kelishilgan versiyaga muvofiq ular avtomatik ravishda kodlanadi yoki pastroq versiyaga keltiriladi.
