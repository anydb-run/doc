# anydb_valkey_server

AnyDB Valkey(Redis) သည် stateless multi-core server-side တစ်ခုဖြစ်ပြီး request scheduling၊ distributed `WATCH`/`MULTI`/`EXEC` transaction များ၊ sparse infinite logical database (`u64`)၊ multi-tenant ACL နှင့် Pub/Sub cluster event bus တို့ကို တွဲဆောင်ဆောင်ရွက်ပေးသည်။

## Connection-level နှင့် script-level protocol policy များ

- Client port သည် မူလက RESP2 protocol ဖြင့် အပြင်ဘက်သို့ service ပေးပြီး `HELLO 2` / `HELLO 3` များကို runtime တွင် dynamic ဖြင့် switch လုပ်နိုင်သည့်အပြင် subscription mode command whitelist၊ blocking reply နှင့် push frame format တို့ကိုလည်း တစ်ပြိုင်နက် sync ပြုလုပ်သည်။
- Server-side Lua နှင့် Function scheduling path များ (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) သည် မူလက တစ်ကြိမ်စီ RESP2 ဖြင့် host bridge ကို launch လုပ်သည်။ Script က `redis.setresp(3)` / `server.setresp(3)` ကို call လုပ်သည့်အခါ host protocol version ကို switch ပြုလုပ်ပြီး နောက်ဆုံးတွင် connection ၏ own negotiated version အတိုင်း wire protocol response ကို ရေးထုတ်သည်။ RESP2 connection မှ RESP3 function များ execute လုပ်ခြင်းနှင့် RESP3 connection မှ RESP2 function များ execute လုပ်ခြင်းတို့ကို အပြည့်အဝ support ပေးသည်။
