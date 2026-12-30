# ဖန်ရှင် runtime နှင့် ချဲ့ထွင်ဝန်ဆောင်မှုများ

object storage နှင့် relational database အခြေခံပေါ်တွင်၊ AnyDB သည် serverless ဖန်ရှင် runtime၊ distributed scheduled tasks၊ နှင့် web backend တွင် အသုံးများသော ဆက်သွယ်ရေးနှင့် domain name အခြေခံသားရွက်များကို တစ် process တွင် ပေါင်းစပ်ထည့်သွင်းထားသည်။

## Serverless ဖန်ရှင် runtime အဆင့်

Cloudflare open-source engine [workerd](https://github.com/cloudflare/workerd) ကို serverless ဖန်ရှင် runtime အဖြစ် အသုံးပြုထားပြီး JavaScript နှင့် WebAssembly code ကို တိုက်ရိုက် လည်ပတ်နိုင်ကာ，agent များနှင့် developer များအနေဖြင့် business logic ကို data အနီးတွင် တိုက်ရိုက် deploy လုပ်နိုင်သည်။

- တစ် process တွင် database၊ object storage နှင့် email ကို တိုက်ရိုက် ချိတ်ဆက်-

  ဖန်ရှင်များသည် AnyDB ၏ တစ်စနစ်တည်း service architecture အတွင်း လည်ပတ်ပြီး built-in bindings များဖြင့် သက်ဆိုင်ရာ organization ၏ database (read-only သို့မဟုတ် read/write)၊ object storage bucket များနှင့် email sending functionality ကို တိုက်ရိုက် access လုပ်နိုင်သည်။

  Business code အနေဖြင့် external connection string များနှင့် third-party API key များကို ပေါင်းစပ်တည်ဆောက်ရန် မလိုတော့ဘဲ，outbound gateway ကျော်၍ ဖြတ်သန်းရသည့် အပို latency လည်း ကျေစေလိုက်သည်။

  နှင့် encryption key management၊ standard `fetch` request များနှင့် outbound network policy control များကိုလည်း ထောက်ပံ့သည်။

- Atomic publishing နှင့် transaction-based event triggering-

  Code package များကို version manifest အရ atomic publishing နှင့် switching လုပ်ပြီး，deploy အချိန်တွင် ချိတ်ဆက်ထားသော scheduled task configuration များကို အလိုအလျောက် sync လုပ်သည်။

  Database transaction outbox ကို အခြေခံသော built-in event triggering mechanism ရှိသည်- business data ကို database တွင် write လုပ်ရင်း တစ် transaction တည်းအတွင်း trigger event ကို မှတ်တမ်းတင်ပြီး，data commit နှင့် function triggering တို့ သေချာစွာ ကိုက်ညီမှုရှိစေကာ，delivery မအောင်မြင်ပါက exponential backoff ဖြင့် auto retry လုပ်သည်။

- Multi-tenant isolation နှင့် resource guardrails-

  V8 isolated sandbox ပေါ်တွင် လည်ပတ်ပြီး，core အလိုက် concurrent instance အရေအတွက်ကို ကட்டுသတ်ကာ，instance တစ်ခုချင်း၏ memory (default 64 MB) နှင့် execution တစ်ကြိမ် timeout (default 30 စက္ကန့်) တို့ကို limit သတ်မှတ်ထားပြီး，exception script များက node ကို ပျက်စီးစေခြင်းမှ ကာကွယ်သည်။

## Scheduled tasks အဆင့်

Distributed key-value အခြေခံပေါ်တွင် တည်ဆောက်ထားသော unified scheduling layer ဖြစ်ပြီး，engine တစ်ခုတည်းဖြင့် database periodic tasks နှင့် serverless function scheduled waking တို့ကို တစ်ပြိုင်နက် ချယ်လ်လုပ်နိုင်ကာ，external scheduling system ကို သီးခြား deploy လုပ်ရန် မလိုတော့ပါ။

- `pg_cron` နှင့် cross-service scheduling နှင့် ညီညွတ်-

  Database အတွင်း native နှင့် `pg_cron` 1.6 ကို ညီညွတ်ထားပြီး，standard SQL ဖြင့် periodic tasks နှင့် one-time scheduled tasks များကို manage လုပ်နိုင်ကာ，execution history ကိုလည်း query လုပ်နိုင်သည်။

  တစ် engine တည်းဖြင့် plan အရ serverless functions သို့မဟုတ် event streams များကို တိုက်ရိုက် trigger လုပ်နိုင်ပြီး，data ကို သတ်မှတ်အချိန်အလိုက် ရွှေ့ချွတ်ခြင်း၊ အချိန်မှတ်တွင် report များ စုစည်းခြင်းနှင့် agent များကို အချိန်မှတ်တွင် ဖွင့်မိခင်းများအတွက် သင့်တော်သည်။

- Distributed duplicate execution prevention နှင့် failure self-recovery-

  Scheduling state များကို distributed key-value shard များတွင် persistently store လုပ်ထားပြီး，shard epoch fence နှင့် task lease (default 30 စက္ကန့်) ကို ပေါင်းစပ်၍ execution ကို claim လုပ်သည်။

  Due task တစ်ခုချင်းစီသည် time point တစ်ခုတည်းတွင် legitimate master node တစ်ခုသာ တစ်ကြိမ်တည်း claim လုပ်သည်။ Execution node က နောက်ဆက်တွဲတွင် crash ဖစ်ပါက，lease သက်တမ်းကုန်ပြီးအခါ node အခြားများက auto takeover လုပ်ပြီး，miss လွတ်သွားခြင်းမရှိဘဲ duplicate execution မရှိစေပါ။

- Event-driven waking နှင့် concurrency control-

  Scheduling loop သည် earliest due time အရ precise sleep/wake လုပ်ပြီး，new task များ write လုပ်ခြင်း သို့မဟုတ် shard switching ဖစ်သည့်အခါ သုံးသပ်တုန်းတည်း respond လုပ်ကာ，high-frequency empty polling ကို CPU တွင် သုံးစွဲမှုကို ရှောင်ရှားသည်。 တစ်ပြိုင်နက် node တစ်ခု၏ maximum concurrency ကို limit သတ်မှတ်ထားပြီး，concentrated triggering များက downstream ကို ပျက်စီးစေခြင်းမှ ကာကွယ်သည်။

## Email၊ certificates နှင့် domain name resolution

"အခေါ်တစ်ခွန်းဖြင့် website အတိုင်းအတာတစ်ခုလုံး online ပါ" သည့် use case အတွက်，on-demand ဖြင့် enable လုပ်ခြင်းဖြင့် web backend တွင် အသုံးများသော network နှင့် communication အခြေခံသားရွက်များကို ပြည့်စုံစေပြီး，တစ်စနစ်တည်း storage နှင့် multi-tenant permission system ကို share လုပ်သည်-

- Email service- on-demand ဖြင့် inbound receiving နှင့် outbound sending functionality များကို enable လုပ်နိုင်ပြီး，serverless functions နှင့် တွဲလျက် email processing ကို support လုပ်သည်။
- Certificate automation- domain TLS certificates များကို centralized verification၊ storage နှင့် distribution လုပ်ပြီး，multiple domains HTTPS operations ကို ပိုမိုရိုးရှင်းစေသည်။
- Authoritative domain name resolution- built-in UDP/TCP authoritative DNS service ပါဝင်ပြီး，database နှင့် object storage ဖြင့် တစ်နေရာတည်းတွင် site hosting ကို ပြီးစီးစေသည်။

## နောက်ဆက်တွဲအဆင့်များ

- [Architecture overview](./overview.md)- layered structure，multi-tenant governance နှင့် တစ် layer တစ်ခုချင်း၏ integration mechanism များကို ပြန်လည် သုံးသပ်သည်။
- [Development environment](../deploy/dev.md)- Docker ဖြင့် single node ကို rapid launch လုပ်၍ experience လုပ်နိုင်သည်။
- [Configuration file reference](../deploy/config.md)- `worker.nt`၊ `cron.nt`၊ `mail.nt` နှင့် `dns.nt` configuration explanations များကို ကြည့်ရှုနိုင်သည်။
- [Function runtime provisioning and deployment](../fn/provision.md)- functions များ publish လုပ်ခြင်း၊ scheduled expressions များ configure လုပ်ခြင်းနှင့် keys များ manage လုပ်ခြင်း။
- [Domain name resolution](../dns/provision.md)- authoritative zones，records နှင့် dynamically synthesized records များ။
- [Certificate automation](../cert/provision.md)- automated issuance/renewal နှင့် zero-restart hot loading များ။
- [Email service](../mail/provision.md)- email service provisioning，domain verification နှင့် routing account configuration များ။
