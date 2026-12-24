# anydb_valkey_server

AnyDB Valkey(Redis) — holatni saqlamaydigan koʻp yadroli server tomoni; soʻrovlar taqsimoti, taqsimlangan `WATCH`/`MULTI`/`EXEC` tranzaksiyalar, siyrak cheksiz mantiqiy bazalar (`u64`), koʻp ijarachili ACL va Pub/Sub klasterli voqealar magistralini oʻzida saqlaydi.

## Ulanish darajasi va skript darajasidagi protokol strategiyalari

- Mijoz portlari standart holatda RESP2 orqali xizmat koʻrsatadi, `HELLO 2` / `HELLO 3` orqali dinamik almashtirishni qoʻllab-quvvatlab, obuna rejimi buyruqlari oq roʻyxatini, toʻsib qoʻyilgan javoblarni va push-kadr formatini sinxron ravishda moslashtiradi.
- Server tomonidagi Lua va Function taqsimot yoʻllari (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) standart holatda har safar RESP2 orqali host-koʻprikini ishga tushiradi; skript `redis.setresp(3)` / `server.setresp(3)` ni chaqirganda host protokol versiyasini almashtiradi va yakunda aloqaning oʻzi kelishgan versiyasiga muvofiq chiqish protokol javobini yozadi. RESP2 ulanishining RESP3 funksiyalarini, RESP3 ulanishining esa RESP2 funksiyalarini bajarishini toʻliq qoʻllab-quvvatlaydi.
