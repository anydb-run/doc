# ဖွဲ့စည်းပုံ အကျဉ်းချုပ်

AnyDB သည် protocol access၊ function runtime၊ relational database နှင့် erasure-coded object storage တို့ကို တစ်ခုတည်းသော process base တွင် ပေါင်းစပ်ထားပြီး လိုအပ်ချက်အရ လွတ်လပ်စွာ scale နိုင်သော role node များအဖြစ် ချိုးပင်းနိုင်ပါသည်။

```mermaid
flowchart TD
  subgraph app["Function runtime နှင့် extension service များ"]
    direction LR
    WEB["DNS / certificate / email<br>လိုအပ်သည့်အခါ ဖွင့်"]
    WK["Function runtime<br>built-in workerd"]
    CRON["Scheduled tasks<br>pg_cron / trigger"]
  end

  subgraph db["Database နှင့် interface layer"]
    direction LR
    PG["PostgreSQL protocol<br>pgvector / full-text search"]
    KV["Distributed key-value နှင့် transaction<br>LSM / two-tier hybrid cache"]
    S3["S3 object gateway<br>9000"]
  end

  subgraph obj["Object storage layer"]
    direction LR
    OBJ[("Erasure-coded object storage<br>tiered compression / online hot expansion")]
    CON["QuePaxa consensus<br>MementoHash routing"]
  end

  subgraph base["Base engine"]
    direction LR
    HIO["hio async runtime<br>io_uring / core binding / connection sleep"]
    DISK["Storage medium<br>local directory / Linux raw NVMe"]
  end

  WEB --> WK
  CRON -. လွှတ် .-> WK
  WK ==>|SQL read/write| PG
  WK ==>|object read/write| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. topology member .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## အဆင့်လိုက် စာရွက်စာတမ်း လမ်းညွှန်

- [Object Storage လွပ်](./storage.md) : S3 protocol ချိတ်ဆက်နိုင်မှု၊ Erasure Coding၊ Tiered Compression၊ Hot Scaling၊ Consensus Routing နှင့် Raw Disk Direct Write။
- [Relational Database လွပ်](./db.md) : PostgreSQL ချိတ်ဆက်နိုင်မှု၊ object-oriented storage key-value engine၊ two-level cache၊ stateless computation နှင့် distributed transactions။
- [Function Runtime နှင့် Extended Services](./runtime.md) : embedded `workerd` function runtime၊ distributed scheduled tasks၊ email၊ certificates နှင့် domain name resolution။

## လွပ်တိုင်း မျှလွှမ်းပေါင်းသည့်နည်းလမ်း

လွပ်ခွဲခြားခြင်းသည် microservice များစုံ တစ်ဖက်သို့တစ်ဖက် ပို့သည့်အဓိပ္ပာယ်မရှိပါ။ AnyDB သည် mechanism နှစ်မျိုးဖြင့် စွမ်းရည်အားလုံးကို တစ်ခုတည်းအဖြစ် ပေါင်းစပ်ပေးထားသည်။

- in-process တိုက်ရိုက်ချိတ်ဆက်ခြင်း နှင့် cross-node မျက်ရည်ကြည်လင်စွာ ပြောင်းလဲခြင်း :

  စက်တစ်လုံးတွင် တပ်ဆင်ထားလျှင်၊ လွပ်တိုင်းတိုင်းသည် process တစ်ခုတည်းအတွင်း တိုက်ရိုက်ခေါ်ဝေါ်ပြီး network serialization overhead မရှိပါ။

  စက်များစွာတွင် ခွဲလိုက်လျှင်၊ API set တစ်ခုတည်းသည် node များကြား QUIC network calls အဖြစ် အလိုအလျောက် ပြောင်းလဲသွားမည် (intranet တွင် encryption မလုပ်ဘဲ + CRC32C checksum ဖြင့် overhead လျှော့ချပြီး၊ public network တွင် mutual TLS encryption authentication ဖွင့်ထား)၊ upper-layer logic မပြောင်းပါ။

- On-demand module trimming နှင့် directory-based role orchestration :

  Server တွင် compile-time တွင် module များကို လိုအပ်သည့်အရ ရှုထွင်းနိုင်ပြီး，runtime တွင် config directory ထဲတွင် `.nt` file သက်ဆိုင်ရာကို ပြီးတင်ထားခြင်းဖြင့် local machine role ကို သတ်မှတ်နိုင်သည်။

  Image တစ်ခုတည်းဖြင့် all-in-one single node ကို စတင်နိုင်ပြီး၊ storage-only node، consensus witness node، background merge node သို့မဟုတ် stateless protocol gateway တို့အဖြစ် ခွဲခြားနိုင်သည်။

## အဖွဲ့အစည်းအများ စီမံခန့်ခွဲမှု

တစ်ပြိုင်နက် multi-tenant mechanism သည် protocol အားလုံးအတွင်း ပြွန်စီးသွားပြီး၊ organization အရေအတွက်အများများကို cluster တစ်ခုတည်းကို လုံခြုံစွာ ချိတ်ဆက်သုံးစွဲနိုင်အောင် ချေချာထားသည်။

- Lightweight isolation : organization နှင့် database အလိုက် data space နှင့် permissions ကို ခွဲခြားထားပြီး၊ idle organization များသည် resident thread နှင့် memory ကို လွန်စွာမသုံးပါ။
- Timeouts နှင့် quotas : organization، database، role، session - တို့အတွက် timeout limit ၄ ချက်အဆင့်ကို ပံ့ပိုးပြီး၊ PostgreSQL နှင့် S3 resource quotas များကို တစ်ပြိုင်နက် ကန့်သတ်ထားသည်။
- Real-time metering : organization တစ်ခုတစ်ခုအလိုက် compute، read/write، storage usage များကို ဆက်တိုက် စာရင်းဇယားတင်ထားပြီး، billing နှင့် cost allocation နှင့် တိုက်ရိုက်ချိတ်ဆက်ရန် ပြဿနာမရှိ။

## နောက်ဆုံး အဆင့်များ

- [Object Storage လွပ်](./storage.md) : persistence foundation design ကို ပိုမိုလေ့လာရန်။
- [Relational Database လွပ်](./db.md) : distributed transactions နှင့် caching mechanism ကို ပိုမိုလေ့လာရန်။
- [Function Runtime နှင့် Extended Services](./runtime.md) : function runtime နှင့် scheduled tasks ကို ပိုမိုလေ့လာရန်။
- [Development Environment](../deploy/dev.md) : Docker ဖြင့် local machine တွင် single-node instance ကို မြန်ဆန်စွာ စတင်ရန်။
