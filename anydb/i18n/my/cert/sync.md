# Hot loading နှင့် endpoint များသို့ push

certificate ထုတ်လွှတ်ခြင်း သို့မဟုတ် renewal ပြီးဆုံးပါက AnyDB သည် certificate များကို internal services များနှင့် external edge nodes များသို့ အလိုအလျောက် ဖွင့်ချိတ်ပေးသည်။ private key များကို လက်ဖြင့် copy လုပ်ခြင်း သို့မဟုတ် online process များကို restart လုပ်ရန် မလိုအပ်တော့ပါ။

## Email ဝန်ဆောင်မှုနှင့် zero-restart integration

AnyDB email ဝန်ဆောင်မှု（`465` implicit TLS နှင့် `587` explicit STARTTLS）သည် system table `anydb.tls_cert_store` မှ encrypted သိမ်းထားသော certificate နှင့် private key များကို တိုက်ရိုက် ဖတ်ယူသည်：

- certificate automation flow မှ ထုတ်လွှတ်ခြင်း သို့မဟုတ် renewal ပြီးဆုံးပါက နောက်ဆုံး certificate ကို `anydb.tls_cert_store` သို့ ရေးသွင်းမည်။
- email ဝန်ဆောင်မှုသည် certificate version update ကို တွေ့ရှိပါက hot loading အလိုအလျောက် လုပ်ဆောင်မည်။ online connection များ ပြတ်တောက်မည် မဟုတ်ဘဲ process restart လုပ်ရန် မလိုအပ်ပါ။
- လက်ဖြင့် သို့မဟုတ် external pipeline မှတစ်ဆင့် certificate ရေးသွင်းလိုပါက admin port API `POST /api/v1/tls-cert/upsert` ကို ခေါ်သုံးနိုင်သည်（နောက်ထပ် version များတွင် encrypted SQL function များကိုလည်း sync လုပ်ပြီး ထည့်သွင်းပေးမည်၊ အသေးစိတ် [Control plane ပိုင်းခြားခြင်းနှင့် token](../deploy/control.md) ကို ကြည့်ပါ）。

## Cloud CDN binding နှင့် TCP push

- CDN binding：certificate အသစ် ထည့်သွင်းခြင်း သို့မဟုတ် update ပြုလုပ်သည့်အခါ trigger သည် active CDN binding များအားလုံးအတွက် နောက်တစ် round job များကို ဖန်တီးမည်။ Alibaba Cloud CDN / ESA၊ Cloudflare SaaS နှင့် Tencent Cloud EdgeOne များသို့ certificate auto-sync လုပ်ပြီး ကုန်ဆုံးသွားသော cloud certificate များကို နေ့တိုင်း clean up လုပ်ပေးသည်။
- TCP push：external target endpoint များသို့ certificate push လုပ်နိုင်သည်။ target activate လုပ်သည့်အခါ သို့မဟုတ် certificate update ပြုလုပ်သည့်အခါ trigger `anydb.invoke('/cert/push')` မှတစ်ဆင့် push flow ကို အလိုအလျောက် start ပေးမည်။

## Alert နှင့် troubleshooting

- issuance၊ push သို့မဟုတ် daily cleanup job retry limit ကို ရောက်နေပါက `ops.err_log` သို့ ရေးသွင်းပြီး trigger `anydb.invoke('/cert/alert')` မှတစ်ဆင့် alert function ကို start ပေးကာ notification ပို့မည်။
- function ယခင်ပိုင်း မသုံးနိုင်ပါက၊ ယခင်မှတ်ပွဲထားသော scheduled scan job `cert-scan` သည် function ပြန်သုံးနိုင်သည့်အခါ pending job များကို ကိုယ်တိုင် ဆက်လက်လုပ်ဆောင်ပေးမည်။
- trigger dispatch နှင့်ပတ်သက်သော failure များ သို့မဟုတ် anti-loop circuit breaker log များကို [Trigger မှ function ခေါ်ကြောင်း](../fn/trigger.md) အရ `anydb.trigger_error` မှ ရှာဖွေနိုင်သည်။

## ဆက်တိုက်

- [Provision နှင့် deploy](./provision.md)：certificate status table၊ trigger နှင့် scheduled jobs များ deploy လုပ်နည်းများ ပြန်ကြည့်ပါ။
- [Email provision နှင့် domain verification](../mail/provision.md)：auto-provisioned domain certificate ကိုသုံးပြီး encrypted sending နှင့် receiving ကို activate ပြုလုပ်ပါ။
