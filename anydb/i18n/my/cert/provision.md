# ဖွင့်လှစ်ခြင်းနှင့် တင်ဆက်ခြင်း

AnyDB ၏ TLS certificate အလိုအလျောက် module သည်「database state table + SQL trigger + scheduled scan + function runtime」ပေါ်အခြေခံ၍ issuance နှင့် renewal တစ်လွှာလုံးကို အလိုအလျောက် ဆောင်ရွက်ပေးပြီး TLS certificate ကို `anydb.tls_cert_store` တွင် write-in လုပ်ကာ email service နှင့် database အတွက် zero-restart hot loading ဖြစ်စေသည်။

Module source code သည် `proto/cert/` တွင်ရှိပြီး၊ process state တစ်ခုလုံးကို database table တွင် persist လုပ်ထားကာ memory တွင် task state သိမ်းဆည်းမှု မပါဝင်ပါ။ Process restart ပြီးနောက် အလိုအလျောက် recover နိုင်သည်။

## ဖွဲ့စည်းပုံနှင့် မူဝါဒများ

- `pg_cron`：`cron.nt` ဖွင့်လှစ်ပြီးနောက်၊ scheduled task ဖြင့် full scan ကို period-wise wake-up လုပ်သည် (`worker:///cert/scan`)။
- Function runtime：`worker.nt` ဖွင့်လှစ်ကာ TLS certificate အလိုအလျောက် function တင်ဆက်ပြီး database နှင့် bind လုပ်သည်။
- Domain DNS API：Alibaba Cloud၊ Huawei Cloud၊ Tencent Cloud ၏ cloud DNS API မှတဆင့် ACME `DNS-01` verification `TXT` record တို့ကို အလိုအလျောက် read/write နှင့် cleanup ဆောင်ရွက်နိုင်သည်။

## တင်ဆက်ခြင်းအဆင့်များ

1. Target database တွင် `proto/cert/sql/` အောက်ရှိ initialization script (table creation၊ state function၊ trigger နှင့် scheduled scan task) တို့ကို import လုပ်သည်။
   - Trigger သည် `anydb.invoke('/cert/scan')`၊ `anydb.invoke('/cert/push')`၊ `anydb.invoke('/cert/alert')` တို့ဖြင့် function ကို wake-up လုပ်ပြီး၊ အသေးစိတ်ကို [Trigger function invocation](../fn/trigger.md) တွင်ကြည့်ရှုပါ။
   - Scheduled task script `50_cron.sql` သည် per-minute scan task ကို register လုပ်ပေးသည် -

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. TLS certificate အလိုအလျောက် function (proto/cert/package/worker/) ကို တင်ဆက်ပြီး၊ `anydb.invoke` သုံးသော path သည် function entry point တစ်ခုတည်းသို့ map ဖြစ်အောင် ဆောင်ရွက်ကာ၊ [ဖွင့်လှစ်ခြင်းနှင့် တင်ဆက်ခြင်း](../fn/provision.md) အတိုင်း function key ကို configure လုပ်ပါ (cloud DNS credential နှင့် ACME account key တို့ကို envelope encryption ဖြင့် သိမ်းဆည်းပြီး code package တွင် write-in မလုပ်ပါ)။
3. `cert.*` state table တွင် TLS certificate အလိုအလျောက် စီမံခန့်ခွဲသင့်သော domain နှင့် သက်ဆိုင်သော DNS account တို့ကို register လုပ်ပါ။

`proto/cert/deploy.js` တွင် အထက်ပါ SQL import နှင့် function deployment process တို့ကို encapsulate ထားပြီး၊ automated deployment entry point အဖြစ် တိုက်ရိုက်အသုံးပြုနိုင်သည်။

## Issuance နှင့် Cleanup state machine

- TLS certificate issuance: new order ကြီးတင်ခြင်း၊ DNS challenge မှာတင်နေခြင်း၊ ACME order polling၊ CSR submit နှင့် certificate save တို့ကို အဆင့်ဆင့် ကျော်လွှားသည်။ မအောင်မြင်ပါက exponential backoff ဝင်သွားပြီး၊ retry ကုန်သွားပါက `ops.err_log` တွင် write-in လုပ်ကာ alert function ကို trigger လုပ်သည်။
- DNS challenge cleanup: verification record ပါရောက်ပြီးနောက် အလိုအလျောက် cleanup queue တွင်ဝင်သွားသည်။ DNS မှာပြောင်းလဲမူကျမီ ownership record ကို အရင် verify လုပ်ပြီး၊ ဤ system မှ စီမံခန့်ခွဲထားသော `TXT` record မဟုတ်သည့် record ကို မှားယွင်းစွာ delete မလုပ်နိုင်ရန် ဆောင်ရွက်သည်။

## နောက်တစ်ဆင့်

- [Hot loading နှင့် multi-endpoint push](./sync.md)：TLS certificate ကို email service သို့ hot loading လုပ်ခြင်း၊ cloud CDN သို့ သို့မဟုတ် TCP target သို့ push လုပ်ခြင်းတို့ကို နားလည်ပါ။
- [Email provisioning နှင့် domain verification](../mail/provision.md)：email service တွင် အလိုအလျောက် ထုတ်လွှင့်ပြီးသော TLS certificate ကို reuse လုပ်ပါ။
