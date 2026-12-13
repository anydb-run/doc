# anydb_valkey_lua

AnyDB Valkey(Redis) သည် Lua 5.1 script နှင့် Valkey 9 Function runtime ကို သာယီဆန်းနိုင်ပြီး၊ cooperative stackless/register asynchronous virtual machine မှတဆင့် storage command များကို မောင်းနှင်ကာ thread pool သုညနှင့် cross-core blocking သုညကို တင်ဆက်သည်။

## Default သည် RESP2 ဖြစ်ပြီး `setresp(3)` ဖြင့် RESP3 ကို activate လုပ်သည်။

- upstream Valkey specification နှင့် ကိုက်ညီအောင် တည်ဆောက်ထားပြီး၊ `EVAL`၊ `EVALSHA`၊ `EVAL_RO`၊ `EVALSHA_RO`၊ `FCALL`၊ `FCALL_RO` ခေါ်ဆိုမှုတိုင်းတွင် RESP2 ဖြင့် script runtime environment ကို သီးခြားစီ initialize လုပ်ကာ၊ client connection-level protocol version ကို မထင်မြှင့်ဘဲ မပျက်စီးအောင် ဆောင်ရွက်သည်။
- script နှင့် Function အတွင်း၌ `redis` နှင့် `server` global interface table များကို တစ်ပြိုင်နက် mount လုပ်ထားပြီး၊ `redis.setresp(3)` သို့မဟုတ် `server.setresp(3)` ဖြင့် RESP3 ကို explicitly enable လုပ်နိုင်သည် (မည်သည့်အခါမဆို `setresp(2)` ကို ခေါ်ဆို၍ ပြန်ဖြတ်နိုင်သည်)။ ထို့နောက် `call` / `pcall` နှင့် return value များသည် နောက်ဆုံး protocol version အရ bidirectional type conversion ကို ဆောင်ရွက်မည်။
- RESP3 mode တွင် `{ ok = ... }`၊ `{ err = ... }`၊ `{ double = ... }`၊ `{ big_number = ... }`၊ `{ verbatim_string = { format = ..., string = ... } }`၊ `{ map = ... }` နှင့် `{ set = ... }` အပါအဝင် special type mapping အားလုံးကို ပံ့ပိုးသည်။ client ကြားထံ ပြန်လည်ပေးသောအခါ connection session တွင် သဘောတူညီထားသော version အရ automatically encode သို့မဟုတ် downgrade output ပြုလုပ်မည်။
