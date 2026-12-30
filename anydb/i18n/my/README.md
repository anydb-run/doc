<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="AnyDB ဝေဟေသတင်းတရားစမ်းသပ်ရန် နှိပ်ပါ" />
    </picture>
  </a>
</p>

# AnyDB

ကိုယ်လပ်သိသင့်စွမ်းရည်ခေတ်တွင်၊ ဒေတာဘေ့စ်၏ အဓိက အသုံးပြုသူများသည် လူသားများမှ အင်တယ်ဂျင့်များသို့ ပြောင်းလဲလျက်ရှိပါသည်။

စကားပြောခြင်းတစ်ကြိမ်၊ အလုပ်တစ်ခု၊ အပလီကေးရှင် ထုတ်လုပ်ခြင်းတစ်ကြိမ် — ဒေတာဘေ့စ်များကို မည်သည့်အချိန်၊ မည်သည့်နေရာ၌မဆို ဖန်တီးနိုင်ပြီး အဆက်မပြတ် တိုးပွားလျက်ရှိပါသည်။

ဒေတာဘေ့စ် မကန့်သတ်ချက်မရှိသော ဤသစ်သော ပုံစံသည် မူလဒေတာဘေ့စ် အဆောက်အအုံကို တိုက်ရိုက် ဖျက်သိမ်းလိုက်ပါသည် —

- ခံနိုင်ခြေမရှိသော အဆုံးမမရှိသည့် မိုက်ခရိုဒေတာဘေ့စ်များ —

  မူလဒေတာဘေ့စ်များသည် instance လျှင် process၊ shared memory နှင့် connection pool ကို ချေမွေးပြီး၊ အလုပ်မလုပ်ရဲသော်ပင် memory များစွာကို သိမ်းသက်ပေးရပါသည်။

  မည်သည့်အချိန်၌မဆို ဖန်တီးပြီး မြင့်တန်းသိမ်းဆည်းထားသော အဆုံးမမရှိသည့် မိုက်ခရိုဒေတာဘေ့စ်များကို လက်ခံရမည်ဆိုလျှင်၊ hardware နှင့် ဘီလ် နှစ်ခုလုံး သက်တံပြိုကျ ဖြစ်ပါသည်။

- လည်ပတ်မှု ရှုပ်ထွေးမှု မြင့်မားခြင်း —

  ဖန်တီးရေးသားမှု ချေးကြေး ဆက်လက်ကျဆင်းလာသည်နှင့်အတူ၊ "စာတစ်ကြောင်းဖြင့် ဝဘ်ဆိုက်တစ်ခု တည်ဆောက်ခြင်း" သည် ပုံမှန်ဖြစ်လာပါသည်။

  အင်တယ်ဂျင့်များအတွက် ပတ်ဝန်းကျင် တည်ဆောက်ခြင်း၊ key များကို ဖွဲ့စည်းခြင်း သည် အသစ်သော လည်ပတ်မှု သုံးစွဲမှုအသုံးများ ဖြစ်လာလျက်ရှိပါသည်။

  ဒေတာဘေ့စ်၊ object storage၊ domain၊ certificate၊ email နှင့် အချိန်ဇယားအတိုင်း လုပ်ဆောင်မှုများ၊ စသည်တို့။

  ဆာဗ်စ်အများစုသည် လွတ်လပ်စွာ လည်ပတ်ပြီး၊ ထိန်းသိမ်းမှုသုံးစွဲမှုအသုံးများ မြင့်မားသည်။

- ပြန့်ဆွဲနိုင်မှု ကန့်သတ်ထားခြင်း —

  [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) ကို ပမာဏတင်ပြသော နည်းလမ်းများသည် SQLite နှင့် object storage ပေါ်တွင် တည်ဆောက်ထားသည်။ စတင်မှု လွယ်ကူသော်လည်း၊ တစ်ခုချင်းဒေတာဘေ့စ်၏ capacity cap သည် 10 GB အထိသာ ရှိပြီး၊ write များသည် single-point serial သို့ ကန့်သတ်ခံရသည်။

  မည်သည့် app တစ်ခုကို ကိုယ်လှမ်းဖြင့် ဖန်တီးထားသည်ဖြစ်စေ၊ ၎င်း၏ traffic သက်တံပြိုကျသွားသကဲ့သို့ data များစွာ တိုးပွားလာလျှင်၊ capacity နှင့် throughput အဆောက်အအုံ၏ ceiling ကို အလျင်ပြင် မိပါလိမ့်မည်။

အသစ်သော ခေတ်ကူးသည် အသစ်သော အဆောက်အအုံကို လိုအပ်ပါသည်။

AnyDB သည် ဤရည်ရွယ်ချက်အတွက် မွေးဖွားလာပြီး၊ Rust ပေါ်တွင် သုညမှစတင် တည်ဆောက်ထားပါသည်။

## နည်းပညာအဆောက်အအုံ

AnyDB = Object Storage + Database + Serverless Function Runtime + အချိန်ဇယားအတိုင်းလုပ်ဆောင်မှုများ + Mail Server + Certificate အလိုအလျောက် အချင်း + Domain ခွဲခြားမှု + …

### Object Storage လှွာ

Object storage လှွာသည် စနစ်တစ်ခုလုံး၏ persistence အခြေခံဖြစ်ပြီး၊ peer-node ဒီဇိုင်းကို အသုံးပြုကာ external service မှ မမှီခိုဘဲ consensus တည်ဆောက်နိုင်သည်။ Erasure coding နှင့် layered transparent compression ပေါ်တွင် data သိမ်းဆည်းပြီး၊ service မပိတ်ဘဲ online hot scaling ကို ပံ့ပိုးပေးသည်။

#### S3 Protocol နှင့် အလှုပ်ရှားနိုင်ခြင်း

- Standard interface များသည် ဖွင့်ပြီး တိုက်ရိုက် အသုံးပြုနိုင် —

  S3 protocol နှင့် native ဖြင့် အလှုပ်ရှားနိုင်ပြီး၊ signature authentication၊ multipart upload၊ version control၊ server-side encryption၊ access policy၊ cross-origin configuration နှင့် lifecycle အလိုအလျောက် ရာနှုန်းရှုံးရှုံးခြင်းကို ပံ့ပိုးပေးသည်။

  ရှိပြီးသား programming languages များ၏ S3 client များနှင့် tools များကို ပြောင်းလဲမဖြစ်စေဘဲ တိုက်ရိုက် ဝင်ရောက်နိုင်ပါသည်။

- အကြီး-အငယ် object များ ချိန်ညီသော optimization —

  အငယ် object များကို မရေးသားမီ အလိုအလျောက် package ချပြီး consolidate လုပ်ထားခြင်းဖြင့်၊ အများစွအငယ် file များ index ကို ပေါ့ပ်သွားခြင်းမှ ကာကွယ်သည်။ အကြီး object များအတွက် streaming read/write ကို အသုံးပြုပြီး၊ file တစ်ခုလုံးကို memory တွင် cache မထားပါ။

  Storage bucket များနှင့် object metadata သည် distributed key-value layer ကို ပြန်အသုံးပြုပြီး၊ တကယ့် data block များသည် object storage layer တွင် တိုက်ရိုက် သိမ်းဆည်းခံရသည်။

#### Erasure Coding သိမ်းဆည်းမှု

- Cluster အရွယ်အစားအရ လွယ်ကူစွာ ဖွဲ့စည်းနိုင်ခြင်း —

  Erasure coding သည် data တစ်ခုကို `K` data block များအဖြစ် ခွဲတည်ပြီး၊ ထပ်မံ `M` parity block များကို တွက်ချက်ကာ၊ စုစုပေါင်း `K+M` shard များ ဖြစ်လာပြီး၊ node များ သို့မဟုတ် hard drive များအပေါ်တွင် ချဲ့ဖွင့်သိမ်းဆည်းသည်။

  Data block မဆို၊ parity block မဆို ပျက်စီးခြင်းဖြစ်ပါစေ၊ တစ်ချိန်တည်း ပျက်စီးသော အရေအတွက် `M` ထက် မကျော်လွန်ပါက၊ ကျန်ရသော `K` shard များထဲမှ မည်သည့်အရေအတွက်မဆို အသုံးပြု၍ မူလ data ကို အပြည့်အစုံ ပြန်လည်ထုတ်ယူနိုင်ပါသည်။

  ဥပမာအားဖြင့် `2+1` သည် စုစုပေါင်း 3 မျှာပြီး၊ မည်သည့် 1 မျှာ ပျက်စီးသောပုံစံ ဖြစ်ပါက ကျန် 2 မျှာဖြင့် ပြန်လည်ပြင်ညွှတ်နိုင်သည်။ `4+2` သည် စုစုပေါင်း 6 မျှာပြီး၊ တစ်ချိန်တည်း မည်သည့် 2 မျှာ ပျက်စီးသော်လည်း အပြည့်အစုံ ပြန်လည်ပြင်ညွှတ်နိုင်ပါသည်။

  Single-node အတွက် default သည် direct write (`1+0`) ဖြစ်ပြီး၊ additional redundancy မရှိပါ။

  Cluster nodes များစွာ ရှိလေ၊ parity block များကို data block များအပေါ် ပိုမို မျှတစွာ ခွဲဝေနိုင်လေ၊ unit ပေါ် ပိုမို အလုပ်လုပ်နိုင်သော storage cost လျှော့လေ့ရှိသည်။

  3-node သော ကလပ်စတစ် cluster အတွက် `2+1` ဖွဲ့စည်းနိုင်ပြီး၊ space 1.5 ဆသာ လိုအပ်ကာ three-replica ထက် hard drive 50% ချွေတာနိုင်သည်။ 6 drives ထက်ပိုများလျှင် `4+2` ဖွဲ့စည်းနိုင်ပြီး၊ ထပ်တူ 1.5 ဆ space တွင် drives တစ်ချိန်တည်း 2 ခု ပျက်စီးမှုကို ခံနိုင်သည်။ 10 drives ထက်ပိုများသော မြင့်မားသော cluster အတွက် `8+2` သို့မဟုတ် `16+4` ဖွဲ့စည်းနိုင်ပြီး၊ space 1.25 ဆသာ လိုအပ်ကာ three-replica ထက် hard drive 58%+ ချွေတာနိုင်ပါသည်။

- နှေးကွာသော drive skip နှင့် parallel read —

  စနစ်သည် hard drive တစ်ခုချင်းစီ၏ ကျန်းမာရေးအခြေအနေကို real-time လက်ညှိလက်မောင်းဖြင့် follow လုပ်ပြီး၊ နှေးကွာသော သို့မဟုတ် ပျက်စီးသော drive များကို အလိုအလျောက် skip လုပ်သည်။

  Read ပြုလုပ်ချိန်တွင် drives များစွာ parallel ဖြင့် pull ပြုလုပ်ပြီး၊ `K` shards ပြည့်စုံသည့်အခါ တိုက်ရိုက် မူလ data တစ်ခုလုံး ပြန်လည်ထုတ်ယူကာ၊ drive တစ်ခုတည်း၏ နှေးကွာမှုသည် စနစ်တစ်ခုလုံး၏ response ကို နှေးကွေးစေခြင်း မဖြစ်စေပါ။

- Background self-healing နှင့် အလိုအလျောက် yielding —

  Background တွင် ပုံမှန်စွာ data shard များကို စစ်ဆေးပြီး ပျက်စီး သို့မဟုတ် လက်လွတ်ကျသော shard များကို ပြန်လည်ပြင်ဆင်သည်။

  Online read/write အလုပ်များနေကြောင်း တွေ့ရှိလျှင်၊ self-healing task သည် အလိုအလျောက် မြန်နှုန်းလျှော့ပြီး ချစ်မိရှာသည့် business bandwidth ကို သိမ်းမယူပါ။

#### အလွှာလိုက် ပျဉ်း compression

- Hot/Cold သာစီးကွဲ compression —

  အောက်အဆင့်တွင် pure Rust ဖြင့် real ဖြစ်သော `mzstd` (Zstandard) နှင့် LZ4 ကို integrate ထားသည်။

  Hot data အတွက် ultra-fast compression ကို အသုံးပြုပြီး latency ကို ထိန်းသိမ်းထားသည်။ Warm/Cold data အတွက် compression ratio မြင့်သော `mzstd` ကို shared dictionary ပံ့ပိုးဖြင့် အသုံးပြုသည်။ Database records၊ JSON၊ logs နှင့် text စသည့် ဖြစ်ပေါ်လေ့ရှိသော data များအတွက်၊ ပုံမှန်အားဖြင့် နောက်ထပ် 50% မှ 75% ထိ space ချွေတာနိုင်ပါသည်။

- အလိုအလျောက် compress မရသော data ကို skip လုပ်ခြင်း —

  JPEG, PNG, WebP, MP4, GZIP စသည့် compressed formats များနှင့် encrypted high-entropy data များကို အလိုအလျောက် identify လုပ်ပြီး၊ compress မရလျှင် မူကွဲအတိုင်း disk တွင် ရေးသားကာ CPU ကို ဖုန်မပစ်ရ။ Compression အကျိုးအမြတ် အလွန်နည်းပါးသောအခါ သမတိမူလ data ကို မူကွဲအတိုင်း သိမ်းဆည်းသည်။

- Stacked cost reduction —

  Erasure coding နှင့် transparent compression ကို ပေါင်းစပ်သုံးခြင်းဖြင့်၊ မူလ compression မရှိသော three-replica နည်းလမ်းများနှင့် ချိန်တွယ်လျှင်၊ text နှင့် structured data အတွက် hard drive အသုံးအနှုန်းကို မူလ၏ တစ်လေးဝေမှ တစ်ရှစ်ဝေ သို့ လျှော့ချနိုင်ပါသည်။

#### Online Hot Scaling နှင့် Graceful Decommissioning

- မျက်နှာပြင်ပြန့် pool တစ်ခုကို online upgrade လုပ်ခြင်း (ဥပမာ `2+1` မှ `8+2` သို့ upgrade) —

  ရှိပြီးသား storage pool များ၏ `K+M` သည် disk တွင် lock ချထားပြီး၊ scale up လုပ်ရန် မျက်နှာပြင်ပြန့် drives များကို မောင်းထုတ်ပြီး data recalculate မပြုလုပ်ရပါ။

  Cluster ကို သိပ်မကြီးမားသော scale မှ စတင်ချဲ့ပြန့်ပါက၊ မျက်နှာပြင်ပြန့် machines များကို space ပိုချွေတာသော wide ratio (ဥပမာ `8+2`) ဖြင့် မျက်နှာပြင်ပြန့် pool အဖြစ် အဖွဲ့အစည်းခွဲချခံရရုံသာလုံ။ စနစ်သည် မျက်နှာပြင်ပြန့် nodes များအားလုံး online ဖြစ်ခြင်း၊ drive အရေအတွက် match ဖြစ်ခြင်းနှင့် address conflict မရှိခြင်းကို advance ပြင်ဆင်စစ်ဆေးပြီးနောက်، atomic ဖြင့် online ချနိုင်ပြီး၊ တစ်လမ်းစဉ် service မပိတ်ရ။

  Node တစ်ခုချင်းစီသည် background တွင် cluster topology အပြောင်းအလဲများကို ဆက်လက် monitor လုပ်ပြီး၊ node များ မျက်နှာပြင်ပြန့် ထည့်ခြင်း/ဖယ်ရှားခြင်း သို့မဟုတ် address များ အပြောင်းအလဲဖြစ်သောအခါ၊ connections များကို အလိုအလျောက် hot refresh လုပ်ကာ၊ service restart မလိုအပ်ပါ။

- Weight အရ မျက်နှာပြင်ပြန့် data ဖြင့် traffic routing လုပ်ခြင်း —

  Pool တစ်ခုချင်းစီသည် write weight ကို လွတ်လပ်စွာ adjust လုပ်နိုင်သည်။ မျက်နှာပြင်ပြန့် pool online ဖြစ်ပြီးနောက် weight ကို မြှင့်တင်လိုက်ပါက၊ မျက်နှာပြင်ပြန့် data များသည် space ပိုချွေတာသော မျက်နှာပြင်ပြန့် pool သို့ အလိုအလျောက် ပျော်သွားပြီး၊ မျက်နှာပြင်ပြန့် data များသည် မူလ pool တွင် မူလအတိုင်း remain ဖြစ်ကာ ပုံမှန် read ချိတ်ဆက်နိုင်သည်။

- Rate-limited drain နှင့် မျက်နှာပြင်ပြန့် pool များ၏ ဘေးကင်းသော decommission —

  မျက်နှာပြင်ပြန့် `2+1` pool များကို decommission လုပ်ရန် သို့မဟုတ် မျက်နှာပြင်ပြန့် machines များကို ဖယ်ရှားရန် လိုအပ်ပါက၊ မျက်နှာပြင်ပြန့် pool ၏ weight ကို 0 သို့ ချထားကာ draining state သို့ ဝင်ရောက်စေပါ။

  Background တွင် rate limit ဖြင့် မျက်နှာပြင်ပြန့် data များကို မျက်နှာပြင်ပြန့် pool သို့ ပြောင်းရွှေ့လျှက်၊ breakpoint resume နှင့် content verification ပံ့ပိုးပေးသည်။ Index ပြောင်းလဲပြီးနောက် မျက်နှာပြင်ပြန့် data များကို ဖယ်ရှားသည်။ Parallel writes ဖြစ်ပါက အလိုအလျောက် ခွေးရှောင်ပြီး၊ ပြောင်းရွှေ့မှု ပြီးဆုံးပြီးနောက် မျက်နှာပြင်ပြန့် pool ကို ဘေးကင်းစွာ decommission လုပ်နိုင်သို့မဟုတ် မျက်နှာပြင်ပြန့် machines များကို recover လုပ်နိုင်ပါသည်။

#### Consensus Protocol နှင့် Consistent Hashing

- QuePaxa witness consensus —

  In-house ဖန်တီးခဲ့သော [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) ပေါ်တွင် အခြေခံ၍ cluster membership၊ shard ownership နှင့် primary/standby failover ကို ပြုစုပြီး၊ မျက်နှာပြင်ပြန့် metadata cluster ပေါ် မတွင်ခြုံပါ။

  ပုံမှန်အခြေအနေတွင် network round-trip တစ်ကြိမ်ဖြင့် commit ကို confirm လုပ်နိုင်သည်။ Network jitter သို့မဟုတ် node failure တွေ့ရှိပါက အလိုအလျောက် လွှဲပြောင်းပြီး converge လုပ်ကာ၊ split-brain မဖြစ်စေရန် ကာကွယ်သည်။

- MementoHash မျှတသော routing —

  [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) ပေါ်တွင် အခြေခံ၍ shard များကို nodes အားလုံးတွင် မျှတစွာ map လုပ်ပြီး၊ မျက်နှာပြင်ပြန့် virtual node ring ကို စောင့်ရှောက်ရန် မလိုအပ်ပါ။

  Node များ မျက်နှာပြင်ပြန့် ထည့်ခြင်း သို့မဟုတ် ဖယ်ရှားခြင်းဖြစ်ပါက သက်ဆိုင်သော data တစ်အပိုင်းသက်သက်သာ ပြောင်းရွှေ့ပြီး၊ scale up ၏ အကျိုးသက်ရောက်မှုဖြင့် စနစ်တစ်ခုလုံး၏ data ပြောင်းရွှေ့မှုကြီးမားခြင်းကို ကာကွယ်သည်။

#### Local Directory နှင့် Linux Raw Disk တိုက်ရိုက် Write

Development နှင့် lightweight deployment အတွက် local directory များကို တိုက်ရိုက် read/write လုပ်ပြီး၊ ဖွင့်ပြီးတိုက်ရိုက် အသုံးပြုနိုင်ပါသည်။

လိုင်နပ်စ်ထုတ်လုပ်မှုကလပ်စုသည် နီးကပ်သောဟတ်ဒစ်ကို တိုက်ရိုက်ထိန်းချုပ်နိုင်ပြီး ဖိုင်စစ်တမ်ကို လွှားကင်းကာ ထပ်နေသောအခကြေးငွေကို လျှော့ချသည်။

### ဆက်နွှဲဒေတာဘေ့စ်လွှာ

အာရဝတ္ထုသိမ်းသိပ်မှုလွှာပေါ်တွင် PostgreSQL မူရင်းသဘောတရားနှင့် ညီမျှသော ခွဲဝေဆက်နွှဲဒေတာဘေ့စ်ကို တည်ဆောက်ပြီး၊ တစ်စက်တည်းအလွန်ပေါ့ပါးမှုနှင့် ယင်းအတိုင်းအတာအရ ကျယ်ပြန့်စွမ်းအားကို ညှိနှိုင်းထားသည်။

#### PostgreSQL နှင့်ညီမျှခြင်း

- မူရင်းပရိုတိုကောလ်နှင့် ဘဝနည်းရိုး ညီမျှမှု -

  PostgreSQL လေးချိုးပရိုတိုကောလ်နှင့် တိုက်ရိုက်ညီမျှပြီး `psql` နှင့် ဘာသာစကားအလိုက် မူလဒရိုင်ဗာများဖြင့် ချောမွေ့စွာချိတ်ဆက်နိုင်ကာ လုပ်ငန်းသမားတရားကုဒ်ပြင်ဆင်ရန် မလိုဘူး။

  ပြည့်စုံသောထပ်ခေါင်းလုပ်ဆောင်ချက်များ၊ ခေါင်းစာရှာဖွေမှုအမြန်ပြုပြင်မှု၊ အလိုက်တိုက်အပြန်အလှန်ပြောင်းလဲမှုနှင့် သဘာဝကူးယူမှုများကို ထောက်ပံ့သည်။ လီဒါဒေတာဘေ့စ်အဖြစ်တစ်ဦးတည်းလည်ပတ်မှုအပြင်၊ လက်ရှိ PostgreSQL သဘာဝကူးယူမှုစီးဆင်းမှုကို အသံလွှင့်ယူပြီး ပုံရိပ်အသစ်တင်ခြင်း၊ အဖတ်တည်းဖြတ်လမ်းခွဲခြင်း သို့မဟုတ် အေးအေးစေးစေးပြောင်းရွှေ့ခြင်းအတွက် အသုံးပြုနိုင်သည်။

- ဖွင့်သည်နှင့်တစ်ပြိုင်နက် အသုံးပြုနိုင်သော အတွင်းပေါင်းပလပ်ဂျ်များ -

  ကျွန်တော်တို့သည် အောက်ပါအသုံးများသော PostgreSQL ပလပ်ဂျ်များကို Rust ဖြင့် ပြန်လည်ရေးသားပြီး ဂျင်အင်တွင်း တိုက်ရိုက်ထည့်သွင်းထားကာ၊ အပြင်ဘက်ယာယီပေါင်းဆက်မိသောစာတည်းစာဖတ်ကို တပ်ဆင်ရန်မလိုဘဲ `CREATE EXTENSION` ကို လည်ပတ်ခြင်းဖြင့် တက်ဆောင်နိုင်သည် -

  - [pgvector](https://github.com/pgvector/pgvector) - ဗျက်တာသိမ်းသိပ်မှုနှင့် တူညီမှုရှာဖွေခြင်း၊ စိတ်ပူဇွန်မှတ်သားမှုနှင့် အဓိပ္ပာယ်တရားရှာဖွေမှုအတွက် အသုံးပြုသည်။
  - [pg_cron](https://github.com/citusdata/pg_cron) - ဒေတာဘေ့စ်အတွင်းတပ်ဆင်ထားသော အချိန်ဇယားလုပ်ဆောင်ချက်များ၊ စံ Cron အချင်းချင်းဖြင့် SQL ကို သတ်မှတ်အချိန်ကာလတိုင်း လည်ပတ်အောင်လုပ်သည်。
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html) - သုံးစည်းစာလုံးအခြေခံ ဓာတ်ပုံအလွန်ရပ်တမ်းနှင့် တူညီမှုရှာဖွေခြင်း။
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html) - ဟက်ရှ်၊ ချုပ်ဆိုခြင်းနှင့် ကုလားတရားအဖွဲ့စည်းစနစ်တို့အပါအဝင် အသုံးများသော စာဝှက်စာဖွင့်လုပ်ဆောင်ချက်များ။
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html) - စံပုံစံအမျိုးမျိုးဖြင့် လွှမ်းခြုံသောတစ်ခါတည်းသတ်မှတ်ခြင်း UUID များကို ထုတ်လုပ်သည်。
  - [citext](https://www.postgresql.org/docs/current/citext.html) - အက္ခရာအသေးအကြီးကို မရှေးမြင်သော စာလုံးစောင်းအမျိုးအစား၊ အီးမေးလ်နှင့် ယူဆာနမ့်များအတွက် အသုံးများသည်။
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html) - ဘာသာစကားအသီးသီးစာလုံးများမှ အသံအမှတ်အသားများကို ဖယ်ရှားပြီး ယေဘုယျရှာဖွေမှုကို လွယ်ကူစေသည်။
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html) - စာလုံးစောင်းပြင်ဆင်မှုအကွာအဝေးနှင့် အသံတူညီမှုကို တွက်ချက်သည်။
  - [hstore](https://www.postgresql.org/docs/current/hstore.html) - တစ်ခရုတည်းတွင် ပေါ့ပါးသော အသားချတ်တန်ဖိုးအတွဲများစုကို သိမ်းသိပ်သည်။

  ထို့အပြင်၊ ဂျင်အင်သည် တရုတ်ဘာသာနှင့် ဘာသာစကားအစုံအလုံးအတွက် စာပေအပြည့်ရှာဖွေမှုကို မူရင်းသဘောတရားဖြင့် ထောက်ပံ့ပြီး၊ မူရင်း C ချဲ့ထွင်မှုညီမျှလွှာကို ပေးစွမ်းကာ လိုအပ်ချက်အလိုက် အပြင်ဘက် PostgreSQL ပလပ်ဂျ်များကို သွင်းယူနိုင်သည်။

#### အရာဝတ္ထုသိမ်းသိပ်မှုပေါ်တွင် တည်ဆောက်ထားသော အသားချတ်တန်ဖိုးဂျင်အင်

- အရာဝတ္ထုသိမ်းသိပ်မှုသို့ ချိဳးမျက်နှာပြုသော ခွဲဝေဂျင်အင် ([SlateDB](https://github.com/slatedb/slatedb) ကို ကြည့်ပါ) -

  သမိုင်းရအခြေခံ ဒေတာဘေ့စ်များသည် ဇယားနှင့် ရှာဖွေစနစ်များကို တိုက်ရိုက်အနီးစားဖိုင်စုအဖြစ် မှတ်တမ်းတင်ပြီး၊ တစ်စက်တည်းသောအားနှင့် ဖိုင်ကြိုးဖွင့်ပေါင်းကိရိယာများ၏ အကန့်အသတ်ခံရသည်။

  AnyDB သည် [SlateDB](https://github.com/slatedb/slatedb) ၏ မူလကို အမှီထားပြီး ခွဲဝေ LSM ဂျင်အင်ကို အရာဝတ္ထုသိမ်းသိပ်မှုလွှာပေါ်တွင် တိုက်ရိုက်တည်ဆောက်ထားသည် - ရိုက်ထည့်ခြင်းအပေါ်တွင် အရင်မှ ရိုက်ထည့်အမှတ်တန်းမှတ်တမ်းများ မှတ်တမ်းတင်ပြီး၊ ဒေတာဖိုင်ပေါ်သွင်းပြီးနောက် ပြောင်းလဲမရသော အစီအစဉ်ဆိုင်ရာ ဒေတာဖိုင်များနှင့် ဗားရှင်းစာရင်းတမ်းများ ဖွဲ့စည်းကာ အားလုံးကို အရာဝတ္ထုသိမ်းသိပ်မှုလွှာထဲသို့ သွင်းသွင်းသည်။

  သမိုင်းရအခြေခံ သုံးစာပုံကူးယူမှုခွဲဝေဒေတာဘေ့စ်များနှင့် (ဒေတာကို သုံးပုံစုကူးထားပြီး သုံးပုံစုစီးစီး ပြန်လည်ပေါင်းစည်းခြင်း) နှိုင်းယှဉ်ပါက၊ တိုက်ရိုက်အရာဝတ္ထုသိမ်းသိပ်မှုလွှာပေါ်တွင် တည်ရှိသည့်အခါ သဘာဝတရားဖြင့် ပြင်ဆင်ရေးကုဒ်နှင့် မမြင်သောချုံ့ခွဲခြင်းအားသာချက်များကို ဆက်ခံရပြီး၊ ဟတ်ဒစ်သုံးစွဲမှုထက်ဝက်ကျော် ချို့ဆင်းကာ အမြောက်အမြားကူးယူမှုပြန်လည်ပေါင်းစည်းမှုကြောင့်ဖြစ်သော ထပ်လွန့်လွဲရေးနှင့် စွမ်းအင်လစစ်ဖြုံးလွန်မှုကို ဖယ်ရှားပေးသည်။

  နောက်ခံဒေတာဖိုင်ပေါင်းစည်းမှုနှင့် ကျန်ရစ်မှိုသိမ်းဆည်းမှုသည် တစ်ကြိမ်တည်းလည်ပတ်ရုံဖြင့် လုံလောက်ပြီး၊ ပေါင်းလက်ခံတစ်ခုတည်း `anydb-compactd` သို့ ထုတ်ပေးကာ ဈေးသက်သက်မီးများပေါ်တွင် တပ်ဆင်ပြီး အချိန်မရွေးလည်ပတ်စေသည်၊ အလိုက်တိုက်ခေါင်းစာရှာဖွေမှု၏ CPU နှင့် ဒစ့်စ်သန်းလျှပ်စစ်ကို မပြိုင်ကန်စေပါ။

- အရာဝတ္ထုသိမ်းသိပ်မှုနှင့် ဒေတာဘေ့စ်ဂျင်အင် ပေါင်းစည်းခြင်း၊ အပြင်ဘက်လျှပ်စစ်ခေါ်ယူမှုအခကြေးငွေကို ချွေတာခြင်း -

  ကုန်ကြေးဝေစုများတွင် တွေ့ရလေ့ရှိသော "ဒေတာဘေ့စ်နှင့် မြောက်တန်းအရာဝတ္ထုသိမ်းသိပ်မှု" နည်းလမ်းများတွင်၊ မှတ်တမ်းတင်ခြင်းကိုဖိုင်သို့သွင်းခြင်း သို့မဟုတ် အေးသောဒေတာကို မူရင်းနေရာမှ ပြန်ရှာသည့်အခါ အပြင်ဘက် S3 ဝန်ဆောင်မှုသို့ HTTPS ဖြင့် ခေါ်ယူရပြီး၊ ဒိုမိန်းရှာဖွေခြင်း၊ ချုပ်ဆိုချိတ်ဆက်မှု၊ လက်မှတ်အမှတိပြေလည်ဖော်ပြခြင်းနှင့် လမ်းခွဲဖြတ်သန်းမှုများကို ဖြတ်သန်းရသည်၊ တစ်ကြိမ်ချီယူမှုအတွက် ပုံမှန်အားဖြင့် 10 မှ 50 မီလီစက္ကန့်အထိ ကြာပြီး ကာလရှည်သုံးစွဲသူများသည် 50 မှ 150 မီလီစက္ကန့်ကျော်အထိ ရှိလေ့ရှိကာ၊ မကြာခဏရိုက်ထည့်မှုများမှတစ်ဆင့် အပြင်ဘက်ကြိတ်ဆက်မှုခန့်မှန်းတွက်ချက်မှုအခကြေးငွေများ များသိပ်ဖြစ်ပေါ်သည်။

  AnyDB သည် အရာဝတ္ထုသိမ်းသိပ်မှုနှင့် ဒေတာဘေ့စ်ဂျင်အင်ကို စနစ်တစ်ခုတည်းထဲတွင် ပေါင်းစပ်ထားပြီး၊ အပြင်ဘက် S3 လမ်းခွဲလွှာကို အမှန်တကယ်ဖြတ်ရှောင်ထားသည် -

  တစ်စက်တည်း သို့မဟုတ် သိမ်းသိပ်မှုနှင့် တွက်ချက်မှုအရောအနှောနောက်ခံလူတစ်သားတည်းတွင်၊ ဒေတာဘေ့စ်ဂျင်အင်သည် ဂျင်အင်တစ်ခုတည်းအတွင်း အရာဝတ္ထုသိမ်းသိပ်မှုလွှာကို တိုက်ရိုက်ခေါ်ယူပြီး၊ မြန်နှုန်းလျှော့ချမှုအခကြေးငွေမရှိဘဲ တိုက်ရိုက်အနီးအနာ NVMe ဖတ်ရေးလုပ်ကာ တစ်ကြိမ်ပြန်လည်မှုသည် 0.1 မှ 0.5 မီလီစက္ကန့်အဆင့်တွင် ရှိသည်။

  နောက်ခံလူအသီးသီးကလပ်စုတွင်၊ မီးအစုံအရောအနှောဖတ်ရေးလုပ်သော်လည်း၊ နောက်ခံလူများကြားတွင် သန့်စင် QUIC သစ်ပေါင်းအရှည်ချိတ်ဆက်မှုဖြင့် တိုက်ရိုက်ဆက်သွယ်မှုပြုသည် (အတွင်းဘက်အင်တာနက်တွင် မူလအခြေအနေ၌ ချုပ်ဆိုမှုမလိုဘဲ တိုက်ရိုက်ပို့စ်ပေးပြီး CRC32C မှတ်စုဆောင်ခြင်းနှင့်အတူ၊ အပြင်ဘက်အင်တာနက်ကျော်လွားပါက လိုအပ်ချက်အလိုက် ဒှူဘက် TLS ချုပ်ဆိုအတည်ပြုခြင်းကို တက်ဆောင်သည်)၊ အနီးအနာအင်တာနက်အတွင်း ပြန်လည်မှုပုံမှန်အားဖြင့် 0.5 မှ 2 မီလီစက္ကန့်အနီးနားတွင် ရှိသည်။

  အစုအပေါင်းတွက်ချက်မှုအရ၊ အပြင်ဘက်မြောက်တန်းအရာဝတ္ထုသိမ်းသိပ်မှုတည်ဆောက်ပုံနှင့် နှိုင်းယှဉ်ပါက AnyDB သည် ထပ်ခေါင်းမှတ်တမ်းသုံးစွဲမှုကို ဖိုင်သို့သွင်းခြင်းနှင့် အေးသောခေါင်းစာရှာဖွေမှုကို မူရင်းနေရာမှ ပြန်ရှာခြင်း ဤပင်မလမ်းကြောင်းနှစ်ခုပေါ်တွင် တစ်ခေါင်းပျော့မှုကို 10 မှ 50 ဆလျှော့ချနိုင်သည် (ပေါင်းများစွာမီလီစက္ကန့်မှ မီလီစက္ကန့်ငယ်များ သို့မဟုတ် 1 မှ 2 မီလီစက္ကန့်အထိ လျှော့ချသည်)၊ တပြိုင်နက်တွင် အပြင်ဘက်အရာဝတ္ထုသိမ်းသိပ်မှု၏ တစ်ကြိမ်ချီယူမှုအခကြေးငွေကို ပြည့်စုံချွေတာနိုင်သည်။

  8 core YCSB အခြေခံတိုင်းတာမှုတွင် မိတ်ဆက်မှ မိတ်ဆက်အထိ SQL ခေါင်းစာရှာဖွေမှု အလယ်တန်းတစ်ခေါင်းပျော့မှုသည် 0.13 မီလီစက္ကန့်ခန့်ရှိပြီး၊ ဖတ်ရေးရောဖတ်ရေးရော သဘောတရားအလယ်တန်းတစ်ခေါင်းပျော့မှုသည် 0.86 မီလီစက္ကန့်ခန့်ရှိကာ စုစုပေါင်းတုံ့ပြန်မှုသည် အနီးအနာဒေတာဘေ့စ်အဆင့်နှင့် နီးကပ်သည်။

#### ဂဏန်းနှစ်ထပ်အရောအနှောသိမ်းသိပ်မှုနှင့် လိုအပ်ချက်အလိုက်အေးသောဖတ်ခြင်း

- မီးပေါင်းနှင့် အနီးအနာမီးနှစ်ထပ်အရောအနှောသိမ်းသိပ်မှု ([foyer](https://github.com/foyer-rs/foyer) ကို ကြည့်ပါ) -

  အရာဝတ္ထုသိမ်းသိပ်မှု၏ ဈေးသက်ခြင်းနှင့် အကန့်မသတ်အားနှင့် ယေဘုယျဒေတာဘေ့စ်ကဲ့သို့သော တစ်ခေါင်းပျော့မှုငယ်သောကို လက်ခံရရှိရန် ဂျင်အင်သည် [foyer](https://github.com/foyer-rs/foyer) ကိုအမှီထားပြီး တစ်လုံးတည်းမီးလျှော့ချမှုမရှိသော ဂဏန်းနှစ်ထပ်အရောအနှောသိမ်းသိပ်မှုကို ထိန်းချုပ်သည်။

  ပထမထပ်တွင် မီးပေါင်းအတွင်းရှိ `S3-FIFO` သိမ်းသိပ်မှုကိုအသုံးပြုပြီး ဒုတိယထပ်တွင် အနီးအနာ NVMe အပိုင်းအဒတ်မီးသိမ်းသိပ်မှုကိုအသုံးပြုကာ၊ ကြိမ်နှုန်းစစ်ဆေးခြင်းဖြင့် အကြိမ်ပေါင်းများစွာပြန်လည်မိတ်ဆက်သော အဖူဖောင်းဒေတာအပိုင်းများကိုသာ မီးထဲသို့သွင်းသွင်းပြီး ရှောင်ရှားမှုအများကြီးမဟုတ်ဘဲ ဇယားအကြီးစွာရှာဖွေမှုများကြောင့် အဖူဖောင်းသိမ်းသိပ်မှုကို အလွတ်အမြင်ဖြစ်စေခြင်းကို ကာကွယ်သည်။

  တစ်ခုတည်းသော ဒေတာအပိုင်းအတွက် ပြိုင်ပွဲပြန်လည်မိတ်ဆက်ခြင်းတောင်းဆိုမှုများကိုလည်း အလိုအလျောက်ပေါင်းစပ်ပြီး အတူတူလွဲချော်မှုကိုဖယ်ရှားကာ၊ အဖူဖောင်းမတည်ငြိမ်ခြင်းကြောင့် သိမ်းသိပ်မှုပျက်ကျမှုဖြစ်ပေါ်စေခြင်းကို ကာကွယ်သည်။

- အကျယ်ပြန့်ချွန်ဆင်လိုအပ်ချက်အလိုက်အေးသောဖတ်ခြင်း -

  အေးသောခေါင်းစာရှာဖွေမှုသည် သိမ်းသိပ်မှုမှ မတွေ့ပါက ဒေတာဖိုင်လုံးလုံးကို အောက်ဆွဲရန်မလိုဘူး။

  ခေါင်းစာရှာဖွေမှုသည် မူလ 16 KB ဒေတာအပိုင်း (4 KB မှ 64 KB အထိပြင်ဆင်နိုင်သည်) ပြည့်စုံအကွာအဝေးဖြင့် ဆွဲယူပြီး ပထမအကြိမ်အေးသောဖိုင်စွပ်ကို ဖတ်သည့်အခါ 64 KB တစ်ကြိမ်ပြိုင်ဆွဲယူကာ ရှာဖွေစနစ်နှင့်စစ်ဆေးခြင်းများကို ပြန်လည်ဆွဲယူသည်။

  range scan တွင် အနီးတစ်ဝိုက်ရှိ ဘလောက်များကို အလိုအလျောက် ပေါင်းစပ်ပြီး အများဆုံး 1 MB အထိ ဆက်တိုက်ဖတ်ရှုမှုအဖြစ် ပြုလုပ်ကာ အအေးစတင်မှု နှောင့်နှေးမှုနှင့် အစဉ်လိုက် ဒေတာပို့ဆောင်နှုန်းတို့ကို ဟန်ချက်ညီစေသည်။

#### Stateless တွက်ချက်မှုနှင့် ထာဝရသိမ်းဆည်းမှု အာမခံချက်

- တွက်ချက်မှုအလွှာသည် stateless ဖြစ်သဖြင့် မည်သည့်အချိန်၌မဆို အရွယ်အစား တိုးလျှော့နိုင်ပြီး ဖြစ်ပျက်မှုဖြစ်လျှင်လည်း ဝန်ထုပ်ဝန်ပိုးမရှိပေ။

  ချိတ်ဆက်မှုနှင့် မေးမြန်းမှုများကို အကောင်အထည်ဖော်ရန် တာဝန်ရှိသော SQL gateway သည် အပြည့်အဝ stateless ဖြစ်ပြီး ဒေသတွင်းတွင် ထာဝရသိမ်းဆည်းထားသော ဒေတာတစ်စုံတစ်ရာကို မသိမ်းဆည်းဘဲ traffic အလိုက် နိုဒ်များကို မည်သည့်အချိန်၌မဆို တိုးလျှော့နိုင်သည်။

  အပိုင်းခွဲ read/write များကို သယ်ဆောင်သော key-value တွက်ချက်မှုနိုဒ်များသည်လည်း authoritative data ကို local disk တွင် သိမ်းဆည်းထားခြင်းမရှိပေ။ Memory write buffer နှင့် two-level cache တို့သည် မည်သည့်အချိန်၌မဆို discard လုပ်နိုင်သော acceleration layers များသာဖြစ်ပြီး နိုဒ်များသည် lease ပါရှိသော exclusive access မှတစ်ဆင့်သာ shard များကို ဝန်ဆောင်မှုပေးသည်။

  တွက်ချက်မှုနိုဒ်တစ်ခုခု unexpected power loss ဖြစ်သွားခြင်း၊ process ဖျက်လွှတ်ခံရခြင်း သို့မဟုတ် တိုက်ရိုက် offline ဖြစ်သွားခြင်းတို့ ဖြစ်ပေါ်သည့်အခါ လူကိုယ်တိုင် rescue လုပ်ခြင်း သို့မဟုတ် local disk ကို copy လုပ်ခြင်း လုပ်ဆောင်စရာမလိုပေ။

  နိုဒ်အဟောင်း၏ lease ကာလ (default 15 စက္ကန့်၊ လိုအပ်သလို configure နိုင်) ပြီးဆုံးခြင်း သို့မဟုတ် ကိုယ်တိုင် stop လုပ်ပြီး handover ပြုလုပ်နောက်ပိုင်းတွင် cluster အတွင်းရှိ အခြားနိုဒ်များသည် shard ကို အလိုအလျောက် take over လုပ်သည်။ ပထမဦးစွာ object storage layer တွင် epoch number ကို atomically increment လုပ်၍ fence တစ်ခု တည်ဆောက်ကာ နိုဒ်အဟောင်းမှ ကျန်ရစ်နိုင်သော delayed write များကို တိုက်ရိုက် reject လုပ်ကာ split-brain ကို ကာကွယ်သည်။ ထို့နောက် object storage မှ နောက်ဆုံး inventory ကို ဖတ်ရှုပြီး disk သို့ မ flush ရသေးသော log များကို replay လုပ်ခြင်းဖြင့် service ကို လျင်မြန်စွာ ပြန်လည်စတင်နိုင်သည်။

- ထာဝရသိမ်းဆည်းမှု အာမခံချက် (committed transaction များ လုံးဝမဆုံးရှုံး)။

  ဆက်နွှယ်ဒေတာဘေ့စ်၏ transaction commit အားလုံး—single shard တွင်းဖြစ်စေ၊ cross-shard ဖြစ်စေ—သည် မဖြစ်မနေ synchronous group commit path မှ ဖြတ်သန်းရမည်။ Concurrent transaction များ၏ write-ahead log များကို batch အဖြစ် ပေါင်းစပ်ပြီး object storage layer သို့ persistent write လုပ်ပြီး acknowledgment ရရှိသည်အထိ စောင့်ဆိုင်းရမည်ဖြစ်သောအခါမှသာ client ကသို့ commit အောင်မြင်ကြောင်း ပြန်လည်ပြောပြမည်။

  Multi-node cluster တွင် log များကို အောက်ခံ system မှ multi-machine redundant disk write သို့ ရောက်ရှိစေသည်။ Client က `COMMIT` အောင်မြင်ကြောင်း acknowledgment ရရှိပြီးသည့်အချိန်မှစ၍ နောက်တစ် millisecond တွင် တွက်ချက်မှုနိုဒ် power off ဖြစ်သွားသည်ဖြစ်စေ committed data များ လုံးဝမဆုံးရှုံးနိုင်ပေ (zero data loss)။ Uncommitted transaction များမှာမူ failure recovery ပြီးနောက် အလိုအလျောက် rollback ဖြစ်မည်။

  အောက်ခံ key-value engine တွင် optional asynchronous batch write-through mode ကိုလည်း ထားရှိထားပြီး အလွန်တိုတောင်းသော window အတွင်း data loss ကို လက်ခံနိုင်ပြီး အမြင့်ဆုံး throughput ကို ရှာဖွေသော cache-type workloads အတွက် လိုအပ်သလို ရွေးချယ်အသုံးပြုနိုင်သည်။ သို့သော် standard SQL transactions မှာမူ default တွင် synchronous write-through ကို တင်းကျပ်စွာ အာမခံထားသည်။

#### Distributed transaction အကောင်အထည်ဖော်မှု

- ဗဟိုချုပ်ကိုင် အချိန်ပေးမှုမရှိခြင်းနှင့် multi-version snapshot များ။

  AnyDB သည် သီးခြား central time server တစ်ခုကို မှီခိုခြင်းမရှိသဖြင့် central single-point bottleneck နှင့် နိုဒ်များကြား timestamp ယူရာတွင် ဖြစ်ပေါ်သော additional round-trip များကို ရှောင်ရှားနိုင်သည်။

  နိုဒ်တစ်ခုစီသည် hybrid logical clock (HLC) ကို အသုံးပြု၍ global monotonically increasing version timestamp များကို ဖန်တီးသည်။ Data အားလုံးကို key နှင့် timestamp အရ multi-version ဖြင့် သိမ်းဆည်းထားသဖြင့် read request များသည် သက်ဆိုင်ရာ snapshot version ကို တိုက်ရိုက်ဖတ်ရှုနိုင်ပြီး read နှင့် write တို့ အပြန်အလှန် block မရှိပေ။

- Local write buffer နှင့် lightweight savepoint များ။

  Transaction execute လုပ်နေစဉ် ပြောင်းလဲမှုများကို ပထမဦးစွာ local overlay layer တွင် buffer သိမ်းဆည်းထားပြီး commit မပြုလုပ်မီ အောက်ခံ storage ကို မညှိညာစေပါ။

  Nested `SAVEPOINT` နှင့် partial rollback တို့သည် ထို sub-transaction ကိုယ်တိုင် ပြောင်းလဲခဲ့သော key များကိုသာ undo လုပ်သဖြင့် overhead သည် sub-transaction ၏ ပြောင်းလဲမှုပမာဏနှင့် proportional ဖြစ်သည်။ ရှုပ်ထွေးသော business logic နှင့် exception handling များအတွက် သင့်လျော်သည်။

- Single shard အတွင်း coordination မရှိသော fast path။

  Database တစ်ခုတည်း သို့မဟုတ် shard တစ်ခုတည်းသာ ပါဝင်သော transaction များ၏ အများစုသည် ရှုပ်ထွေးသော two-phase commit ကို initiate လုပ်စရာမလိုပေ။

  Commit ချိန်တွင် ပြောင်းလဲမှုအားလုံးသည် တစ်ခုတည်းသော shard အတွင်း၌ ရှိနေပါက engine သည် ထို shard အတွင်းတွင် write conflict နှင့် precondition များကို serially validate လုပ်သည်။ Synchronous group commit တစ်ကြိမ်ဖြင့် log သို့ ရေးသွင်းခြင်းအားဖြင့် atomically အာဏာသက်ရောက်စေပြီး additional transaction state record များ မရှိဘဲ နိုဒ်များကြား coordination overhead မရှိပေ။

- Cross-shard လိုအပ်သည့်အခါ two-phase commit။

  Transaction တစ်ခုက shard များစွာကို တစ်ပြိုင်နက် ပြောင်းလဲသည့်အခါ primary key ကို single atomic commit point အဖြစ် အသုံးပြုသော two-phase commit သို့ အလိုအလျောက် upgrade လုပ်သည်။

  ပထမအဆင့် (prepare)။ Participating shard များအားလုံးသို့ persistent intent lock (primary key position နှင့် expiry time ကို မှတ်တမ်းတင်ထားသည်) နှင့် pending records များကို concurrently write လုပ်ကာ synchronously disk သို့ သိမ်းဆည်းသည်။ Shard တစ်ခုခုတွင် conflict တွေ့ရှိသည်နှင့် immediately abort လုပ်ကာ intent lock များကို cleanup ပစ်သည်။

  ဒုတိယအဆင့် (primary key atomic commit)။ Primary key တည်ရှိသော shard သို့ committed status နှင့် commit timestamp ကို write လုပ်ကာ synchronously disk သို့ သိမ်းဆည်းသည်။ ဤအဆင့် အောင်မြင်သွားသည်နှင့် distributed transaction တစ်ခုလုံးသည် atomically committed ဖြစ်သွားသည်။ Coordinator node ထိုအချိန်တွင် crash ဖြစ်သွားသည်ဖြစ်စေ ကျန်ရစ်နေသော intent lock များကို နောက်ပိုင်းတွင် ဖတ်ရှုသည့် request များသည် primary key status ကို အလိုအလျောက် query လုပ်ကာ commit ကို advance သွားခြင်း သို့မဟုတ် expired lock များကို cleanup ပစ်မည်။

  တတိယအဆင့် (secondary shard commit)။ အခြား participating shard များရှိ intent lock များကို concurrently formal data version များအဖြစ် convert လုပ်ကာ lock records များကို cleanup ပစ်သည်။

- ပြည့်စုံသော isolation level များနှင့် pessimistic row lock များ။

  PostgreSQL standard များဖြစ်သော `READ COMMITTED` (default, statement တိုင်းတွင် နောက်ဆုံး committed snapshot ကို ဖတ်ရှုသည်)၊ `REPEATABLE READ` (transaction-level snapshot isolation) နှင့် distributed `SERIALIZABLE` (commit ချိန်တွင် read set နှင့် predicate epoch ကို validate လုပ်ကာ write skew ကို ကာကွယ်သည်) တို့ကို native support ပေးထားသည်။

  `SELECT ... FOR UPDATE` နှင့် `FOR SHARE` pessimistic row lock များကိုလည်း support ပေးထားသဖြင့် high-contention hotspot row updates တွင် lock queue တွင် တိုက်ရိုက် စောင့်ဆိုင်းရပြီး optimistic retry spin များကို ရှောင်ရှားနိုင်သည်။

#### အကန့်အသတ်မရှိသော databases နှင့် tables

Native PostgreSQL တွင် database သို့မဟုတ် table တစ်ခုကို create လုပ်သည်နှင့် file system တွင် directory အသစ်၊ physical files အများအပြားနှင့် system catalogs များကို copy ရသဖြင့် disk MB များနှင့် considerable resident memory နှင့် file handles များကို သုံးစွဲရသည်။ ထိုသို့ သောင်းဂဏန်းအထိ create လုပ်သည်နှင့် နိုဒ်များကို overload ဖြစ်စေနိုင်သည်။

AnyDB တွင် organization၊ database နှင့် table တစ်ခုစီသည် unified ordered key space အတွင်းရှိ lightweight numeric prefix များသာဖြစ်ပြီး row data များ၊ indexes များနှင့် system catalogs များအားလုံးကို unified key-value encoding ဖြင့် သိမ်းဆည်းထားသည်။

Database နှင့် table create လုပ်ခြင်းသည် physical files မဖန်တီးခြင်း၊ dedicated process သို့မဟုတ် fixed memory pool မ allocate ခြင်းတို့ဖြစ်သည်။ Empty organization သို့မဟုတ် empty database တစ်ခုကို create လုပ်သည်နှင့် disk တွင် metadata 1 KB ခန့်သာ တိုးလာသည်။ Empty table တစ်ခုကို create လုပ်သည်နှင့် table schema metadata ဘိုက်ရာဂဏန်းအနည်းငယ်သာ တိုးလာသည်။

Runtime metadata နှင့် data blocks များကို on-demand ဖြင့် load လုပ်ပြီး idle ဖြစ်နေသောများကို အလိုအလျောက် evict လုပ်သည်။ Cluster အတွင်း agents များက create လုပ်ပြီးနောက် အလွန်ကြာရှည်စွာ dormant နေသော databases နှင့် tables များ သောင်းပေါင်းများစွာ ရှိနေသည်ဖြစ်စေ request မရှိသည့်အချိန်တွင် memory overhead သည် near-zero ဖြစ်ပြီး request ရှိသည်နှင့် immediately respond လုပ်နိုင်သည်။ Workload မြင့်မားလာသည့်အခါ အောက်ခံ sharding mechanism တစ်ခုတည်းက automatically horizontal scale-up ပေးသည်။

#### အနာဂတ်အစီအစဉ်များ

နောက်ပိုင်းတွင် အောက်ခံ platform တစ်ခုတည်းပေါ်တွင် Valkey၊ MariaDB နှင့် Oracle protocol များအတွက် support ကို တိုးချဲ့မည်။

ဤသည်မှာ databases အမျိုးအစားများကို process တစ်ခုတည်းအတွင်း ရိုးရိုးရှင်းရှင်း ထည့်သွင်းထားခြင်းမဟုတ်ဘဲ အောက်ခံ၏ decoupled design မှ ဆင်းသက်လာသည်။

- Protocol နှင့် storage execution decoupling။

  Object storage, distributed transaction key-value, indexes, full-text search နှင့် generic SQL query planner and executor တို့အားလုံးသည် specific database wire protocol များနှင့် decoupled ဖြစ်သည်။

  Database protocol အသစ်တစ်ခုကို integrate လုပ်ရန်အတွက် သက်ဆိုင်ရာ network protocol နှင့် syntax dialect adapter တို့ကိုသာ implement လုပ်ရပြီး validated storage နှင့် execution kernel များကို တိုက်ရိုက် reuse လုပ်နိုင်သည်။

- Unified multi-tenancy နှင့် key space isolation။

  Network listener, organization isolation, permission check နှင့် real-time usage metering တို့ကို design စတင်ချိန်ကတည်းက engine type အလိုက် abstract လုပ်ထားပြီး protocol အမျိုးအစားအသီးသီးသည် independent key space prefix များဖြင့် data များကို သိမ်းဆည်းသဖြင့် အပြန်အလှန် interfere မရှိပေ။

  အနာဂတ်တွင် database protocol အမျိုးအစားများစွာကို enable လုပ်သည့်အခါတွင်လည်း storage cluster တစ်ခုတည်းနှင့် operations system တစ်ခုတည်းကိုသာ maintain လုပ်ရပြီး database အမျိုးအစားတစ်ခုစီအတွက် separate deployment နှင့် backup မလုပ်ရဘူးပေ။

### Serverless function runtime အလွှာ

Cloudflare ၏ open-source engine [workerd](https://github.com/cloudflare/workerd) ကို serverless function runtime အဖြစ် integrate လုပ်ထားပြီး JavaScript နှင့် WebAssembly code များကို တိုက်ရိုက် execute လုပ်နိုင်စေသဖြင့် agents နှင့် developers များသည် business logic ကို data ၏ အနီးတွင် တိုက်ရိုက် deploy လုပ်နိုင်သည်။

- same process အတွင်း database, object storage နှင့် email တို့ကို တိုက်ရိုက်ချိတ်ဆက်ခြင်း:

  Functions များသည် AnyDB ၏ တစ်ခုတည်းသော service system အတွင်း execute လုပ်ပြီး built-in bindings များမှတစ်ဆင့် မိမိ organization ၏ database (read-only သို့မဟုတ် read-write), object storage buckets နှင့် email sending capability များကို တိုက်ရိုက် access လုပ်နိုင်သည်။

  Business code များသည် external connection strings နှင့် third-party API key များစွာကို ပေါင်းစပ်စရာမလိုတော့ဘဲ external gateway မှ ဖြတ်သန်းရာမှ ဖြစ်ပေါ်သော additional latency များကိုလည်း ရှောင်ရှားနိုင်သည်။

  Cryptographic key management, standard `fetch` requests နှင့် outbound network policy control တို့ကိုလည်း provide လုပ်ထားသည်။

- Atomic deployment နှင့် transaction event triggering။

  Code packages များကို version manifest ဖြင့် atomically deploy နှင့် switch လုပ်ပြီး deployment ချိန်တွင် associated scheduled task configurations များကို အလိုအလျောက် sync လုပ်သည်။

  Database transaction-based outbox pattern ပေါ်အခြေခံသော event triggering mechanism ကို built-in ထည့်သွင်းထားသည်။ Business data ကို database သို့ write လုပ်နေစဉ် တစ်ချိန်တည်းတွင် transaction တစ်ခုတည်းအတွင်း trigger event ကို register လုပ်နိုင်သဖြင့် data commit နှင့် function triggering တို့ တင်းကျပ်စွာ consistent ဖြစ်စေပြီး delivery failure တွင် exponential backoff ဖြင့် အလိုအလျောက် retry လုပ်မည်။

- Multi-tenant isolation နှင့် resource guardrails။

  V8 သီးခြား sandbox အပေါ် အခြေခံ၍ လည်ပတ်ပြီး၊ core တစ်ခုစီအလိုက် တစ်ပြိုင်နက် လည်ပတ်နိုင်သော instance အရေအတွက်ကို ထိန်းချုပ်ကာ instance တစ်ခုစီ၏ မှတ်ဉာဏ် (မူလ 64 MB) နှင့် တစ်ကြိမ် လည်ပတ်မှု timeout (မူလ 30 စက္ကန့်) ကို ကန့်သတ်ထားသဖြင့် ပုံမှန်မဟုတ်သော script များက နိုဒ်ကို ပျက်စီးစေခြင်းမှ ကာကွယ်ပေးသည်။

### အချိန်သတ်မှတ်ထားသော တာဝန်အလွှာ

ဖြန့်ဝေထားသော key-value အခြေခံအုတ်မြစ်အပေါ် တည်ဆောက်ထားသည့် တစ်စုတည်းသော scheduling အလွှာဖြစ်ပြီး၊ engine တစ်ခုတည်းဖြင့် database periodic tasks နှင့် serverless functions များ၏ အချိန်သတ်မှတ် နိုးထမှုများကို တစ်ပြိုင်နက် ထိန်းချုပ်နိုင်သဖြင့် အပြင်ပိုင်း scheduling system ကို သီးခြား ထပ်မံတပ်ဆင်စရာ မလိုပေ။

- `pg_cron` နှင့် cross-service scheduling တို့နှင့် ကိုက်ညီမှု:

  Database အတွင်း မူလကတည်းက `pg_cron` 1.6 နှင့် ကိုက်ညီပြီး၊ standard SQL ကိုသုံး၍ periodic tasks နှင့် တစ်ကြိမ်သာ လည်ပတ်မည့် အချိန်သတ်မှတ် tasks များကို စီမံနိုင်သည့်အပြင် execution history များကိုလည်း query လုပ်နိုင်သည်။

  အလားတူ scheduling engine တစ်ခုတည်းဖြင့် ဇယားအတိုင်း serverless functions သို့မဟုတ် event streams များကို တိုက်ရိုက် trigger လုပ်နိုင်သဖြင့် ဒေတာများကို သီးသန့် အချိန်အရေအတွက်ဖြင့် သန့်စင်ခြင်း၊ အချိန်သတ်မှတ်စုစည်းပြီး reports ထုတ်ခြင်းနှင့် agents များကို အချိန်သတ်မှတ် နိုးထစေခြင်းတို့အတွက် သင့်လျော်သည်။

- ဖြန့်ဝေထားသော ပြန်လည်လည်ပတ်မှု ကာကွယ်ရေးနှင့် အမှားဖြစ်ပါက ကိုယ်တိုင် ပြန်လည်ကောင်းမွန်ရေး:

  Scheduling အခြေအနေများကို ဖြန့်ဝေထားသော key-value shards များတွင် မပြတ်သိမ်းဆည်းထားပြီး၊ shard epoch barrier နှင့် task lease (မူလ 30 စက္ကန့်) များဖြင့် tasks တစ်ခုစီကို လက်ခံလည်ပတ်သည်။

  Deadline ပြည့်သော task တစ်ခုစီကို တစ်ချိန်တည်းတွင် နာမည်ရ primary node တစ်ခုကသာ တစ်ကြိမ် လက်ခံလည်ပတ်မည်။ Execution node က အလယ်တွင် crash ဖြစ်သွားပါက lease ပြည့်ပြီးနောက် အခြား node များက ကိုယ်တိုင် လက်ခံလည်ပတ်မည်ဖြစ်သဖြင့် task မပျက်ကျဘဲ ပြန်လည်လည်ပတ်ခြင်းလည်း မဖြစ်ပေါ်ပေ။

- Event အခြေပြု နိုးထမှုနှင့် concurrency ထိန်းချုပ်မှု:

  Scheduling loop သည် အစောဆုံး deadline အချိန်အလိုက် တိကျစွာ sleep နှင့် wake up လုပ်ပြီး၊ tasks အသစ်များ ရေးသွင်းသည့်အခါ သို့မဟုတ် shard switchover ဖြစ်သည့်အခါ ချက်ချင်း response ပေးသဖြင့် မကြာခဏ polling လုပ်ခြင်းကြောင့် CPU သုံးစွဲမှု မြင့်တက်ခြင်းမှ ကာကွယ်ပေးသည်။ ထို့ပြင် node တစ်ခုစီ၏ အများဆုံး concurrency အရေအတွက်ကို ကန့်သတ်ထားသဖြင့် တစ်ချိန်တည်း များစွာ trigger ဖြစ်ခြင်းက downstream များကို ပျက်စီးစေခြင်းမှ ကာကွယ်ပေးသည်။

### အီးမေးလ်၊ နှစ်သက်ခံလက်မှတ်နှင့် ဒိုမိန်း ဖြေရှင်းမှု

"စာတစ်ကြောင်းဖြင့် ဝက်ဘ်ဆိုက်တစ်ခုလုံးကို အွန်လိုင်းတင်ခြင်း" scenario အတွက် လိုအပ်သည့်အခါ ဖွင့်သုံးနိုင်ပြီး ဝက်ဘ်ဆိုက် backend တွင် မကြာခဏသုံးသော network နှင့် ဆက်သွယ်ရေး အခြေခံအဆောက်အအုံများကို ပြည့်စုံစေသည်။ ထို့ပြင် တစ်ခုတည်းသော storage နှင့် multi-tenant permission system ကို မျှဝေအသုံးပြုနိုင်သည်:

- အီးမေးလ်ဝန်ဆောင်မှု: လိုအပ်သည့်အခါ inbound mail နှင့် outbound mail စွမ်းဆောင်ရည်များကို ဖွင့်သုံးနိုင်ပြီး serverless functions များနှင့် ပေါင်းစပ်၍ mail များကို process လုပ်နိုင်သည်။
- Certificate အလိုအလျောက် လျှောက်ထားမှု: Domain TLS certificate များကို တစ်စုတည်း စစ်ဆေး၊ သိမ်းဆည်းနှင့် ဖြန့်ဝေပေးသဖြင့် domain အများစု၏ HTTPS ထိန်းသိမ်းမှုကို လွယ်ကူစေသည်။
- အာဏာပြဳ DNS: UDP/TCP အာဏာပြဳ domain name resolution service ကို အတွင်းပိုင်း တပ်ဆင်ထားပြီး database နှင့် object storage တို့နှင့် ပေါင်းစပ်ကာ ဝက်ဘ်ဆိုက် hosting ကို တစ်နေရာတည်းတွင် ပြီးစီးစေနိုင်သည်။

### Multi-tenant governance အလွှာ

တစ်စုတည်းသော multi-tenant mechanism သည် protocol အားလုံးတစ်လျှောက် အသုံးပြုထားသဖြင့် organization အများအပြားသည် တစ်ခုတည်းသော cluster ကို ဘေးကင်းစွာ မျှဝေအသုံးပြုနိုင်သည်။

- ပေါ့ပါးသော isolation:

  Organization နှင့် database အလိုက် data space နှင့် permission များကို သီးခြားခွဲထားပြီး၊ idle organization များသည် resident thread နှင့် memory ကို သိပ်မသုံးစွဲပေ။

- Timeout နှင့် quota:

  Organization, database, role နှင့် session ဟူ၍ အဆင့်လေးဆင့် timeout ကန့်သတ်ချက်များကို ထောက်ပံ့ပြီး PostgreSQL နှင့် S3 တို့၏ resource quota များကို တစ်စုတည်း ထိန်းချုပ်သည်။

- အချိန်နှင့်တစ်ပြေးညီ တိုင်းတာမှု:

  Organization အလိုက် compute, read/write နှင့် storage usage များကို အဆက်မပြတ် စာရင်းကောက်ယူသဖြင့် billing နှင့် cost allocation တို့နှင့် တိုက်ရိုက်ချိတ်ဆက်ရန် လွယ်ကူသည်။

### အလွှာတစ်ခုစီကို မည်သို့ ပေါင်းစပ်ထားသနည်း

အလွှာခွဲထားခြင်းသည် microservice အစုများကြား အချက်အလက်များကို အကြိမ်ကြိမ် ပို့လွှတ်ရခြင်းကို ဆိုလိုခြင်းမဟုတ်ပေ။ AnyDB သည် mechanism နှစ်ခုဖြင့် စွမ်းဆောင်ရည်အားလုံးကို တစ်ခုတည်းသော တစ်စုတည်းအဖြစ် ပေါင်းစပ်ထားသည်။

- တစ် process အတွင်း တိုက်ရိုက် ချိတ်ဆက်မှုနှင့် node များကြား ပွင့်လင်းစွာ ပြောင်းလဲချိတ်ဆက်မှု:

  Single-node deployment တွင် အလွှာတစ်ခုစီသည် တစ် process အတွင်း တိုက်ရိုက် call ချီးမြှုပ်သဖြင့် network serialization overhead မရှိပေ။

  စက်အများအပြားအဖြစ် ခွဲထားသည့်အခါ တစ်ခုတည်းသော interface များသည် node များကြား QUIC network calls အဖြစ် အလိုအလျောက် ပြောင်းလဲသွားသည် (LAN တွင် မူလက encryption မပြုဘဲ CRC32C checksum ဖြင့် overhead လျှော့ချပြီး၊ public network များကြားတွင်မူ mutual TLS encryption နှင့် authentication ကို ဖွင့်သုံးသည်)။ အထက်အလွှာ logic များမှာ မပြောင်းလဲဘဲ ဆက်လက်အသုံးပြုနိုင်သည်။

- လိုအပ်သည့်အခါ ဖြတ်တောက်ခြင်းနှင့် directory အခြေပြု role အစီအစဉ်:

  Server-side သည် compile-time တွင် လိုအပ်သော module များကို ဖြတ်တောက်နိုင်ပြီး၊ runtime တွင် config directory အတွင်း သက်ဆိုင်ရာ `.nt` ဖိုင်များကို ထည့်သွင်းခြင်းဖြင့် ထိုစက်၏ role ကို ဆုံးဖြတ်နိုင်သည်။

  Image တစ်ခုတည်းဖြင့် full-featured single-node ကို စတင်နိုင်သကဲ့သို့ pure storage node, consensus witness node, background merge node သို့မဟုတ် stateless protocol gateway များအဖြစ်လည်း ခွဲခြားတပ်ဆင်နိုင်သည်။

## Architecture အားသာချက်များ

### High-density micro-database များနှင့် အလွန်နိမ့်ကျသော idle overhead

- Core တစ်ခုစီ၏ အလွန်နိမ့်ကျသော baseline noise:

  အောက်ခံအဆင့်သည် ကိုယ်ပိုင်พัฒนา per-core single-threaded runtime [hio](https://atomgit.com/anydb/hio) ကို အခြေခံထားပြီး၊ core တစ်ခု၏ resident memory သည် 64 KB ထက်နည်းပြီး core အတွင်း lock-free scheduling ကို အသုံးပြုသည်။

  Platform များစွာရှိ real hardware 11 စင်းနှင့် benchmark scenarios 103 ခုတို့တွင် နှိုင်းယှဉ်စမ်းသပ်မှုအရ mainstream Rust async runtime များထက် ပျမ်းမျှ ×1.4 ပိုမိုမြန်ဆန်သည်။

- Idle connections အများအပြားသည် memory ကို သိပ်မသုံးစွဲပေ:

  Linux တွင် real measurement အရ idle TCP connections 20,000 ခုသည် heap memory 311.2 KiB သာ သုံးစွဲပြီး connection တစ်ခုလျှင် 15 bytes ခန့်ဖြစ်သည် ([hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem) ကို ကြည့်ပါ)။

  အချိန်ကြာမြင့်စွာ idle နေသော session များသည် အလိုအလျောက် dehydration နှင့် sleep အခြေအနေသို့ ဝင်ရောက်ပြီး idle physical memory ကို OS သို့ ပြန်လည်အပ်နှံသည်။

- Idle micro-database များသည် resident process မရှိပေ:

  Organization နှင့် database များကို unified key space အတွင်း lightweight isolation ဖြင့် ခွဲထားပြီး၊ idle DB များအတွက် သီးခြား process သို့မဟုတ် fixed memory pool များ မ assign ပေးသဖြင့် node တစ်ခုတည်းဖြင့် idle DB အများအပြားကို ခံနိုင်ရည်ရှိသည်။

### Storage ကုန်ကျစရိတ် အလွန်ကျဆင်းခြင်း

- Erasure coding နှင့် transparent compression ပေါင်းစပ်မှု:

  Erasure coding သည် traditional three-replica စနစ်ထက် disk space 50% မှ 58% ကျော်အထိ ကုန်ကျစရိတ် လျှော့ချပေးပြီး၊ `mzstd` နှင့် LZ4 tiered transparent compression တို့ကို ထပ်မံအသုံးပြုခြင်းဖြင့် structured data နှင့် text data များ၏ actual disk usage သည် traditional uncompressed three-replica ၏ 1/4 မှ 1/8 အထိ လျော့ကျနိုင်သည်။

- External object storage ဆိုင်းငံ့ခံ ဘဏ္ဍာရင်း မလိုအပ်ခြင်း:

  ဒေတာများကို ကိုယ်ပိုင်ဒစ်ပေါ်တွင် တိုက်ရိုက်သိမ်းဆည်းသဖြင့် တတိယပါတီ cloud object storage ၏ request fees နှင့် outbound traffic fees များကို ဖြတ်တောက်နိုင်ပါသည်။

### Single-database limit ကို ကျော်လွှားပြီး smooth horizontal scaling

- အလွန်ပေါ့ပါးစွာ စတင်နိုင်ပြီး traffic များပြားလာပါက DB ပြောင်းရွှေ့စရာ မလို:

  Database တစ်ခုတည်းသည် 10 GB နှင့် single-point write ကန့်သတ်ချက်များကြောင့် အကန့်အသတ်ရှိသော approaches များနှင့် မတူဘဲ AnyDB ၏ အောက်ခံအဆင့်သည် မူလကတည်းက distributed shard storage ကို အခြေခံထားသည်။

  လွယ်လင့်တကူ ဖန်တီးထားသော micro-database များသည် traffic များပြားစွာ တိုးလာသည့်အခါ shard များနှင့် node များကြား အလိုအလျောက် scale out နိုင်ပြီး، downtime, split သို့မဟုတ် engine များကြား migration တို့ မလိုအပ်ပေ။

- Background merge နှင့် online query များကို decouple လုပ်ထားခြင်း:

  I/O-intensive data merge နှင့် reclamation များကို သီးခြား ကုန်ကျစရိတ်နိမ့်သော စက်များတွင် ရွေးချယ်လည်ပတ်နိုင်သဖြင့် high concurrency အခြေအနေတွင် query latency ကို တည်ငြိမ်စွာ ထိန်းသိမ်းနိုင်သည်။

### အခြေခံအုတ်မြစ်တစ်ခုတည်းဖြင့် full-stack ကို ဖုံးလွှမ်းပြီး O&M ကုန်ကျစရိတ်ကို လျှော့ချခြင်း

- External service အစုများ ပေါင်းစပ်တပ်ဆင်ရခြင်းကို နှုတ်ဆက်ခြင်း:

  Image တစ်ခုတည်းဖြင့် database (vector နှင့် full-text search ပါဝင်သည်), S3 object storage နှင့် လိုအပ်သည့်အခါ ဖွင့်သုံးနိုင်သော DNS, certificate automation, email, scheduled tasks နှင့် serverless function runtime တို့ကို တစ်စုတည်း ထိန်းချုပ်သည်။

  External cloud service ဆယ်ခုကျော်အကြား API key များကို အကြိမ်ကြိမ် configure လုပ်စရာ မလိုတော့ဘဲ organization တစ်ခုစီအတွက် unified authorization, quota နှင့် one-click revocation တို့ကို ပြုလုပ်နိုင်သည်။

- Native protection နှင့် usage-based metering:

  Tier-four timeout control, resource quota နှင့် real-time usage metering တို့သည် protocol အားလုံးကို ဖုံးလွှမ်းထားသဖြင့် runaway tasks များကို တားဆီးနိုင်သည့်အပြင် actual consumption အလိုက် တိုက်ရိုက် billing လုပ်ရန်လည်း လွယ်ကူသည်။

## တစ်လုံးတည်း node development လမ်းညွှန်

Official image ကို [Docker Hub](https://hub.docker.com/r/anydb/anydb) တွင် (`anydb/anydb`) ထုတ်ဝေထားပြီး Linux AMD64 နှင့် ARM64 architectures နှစ်မျိုးစလုံးကို ထောက်ပံ့သည်။ ထို့ပြင် non-privileged `distroless` အပေါ် အခြေခံတည်ဆောက်ထားသည်။

Image တွင် server-side `anydbd`, client `anydb` နှင့် default single-node configuration တို့ ပါဝင်ပြီး စတင်လည်ပတ်သည်နှင့် object storage, PostgreSQL, S3 gateway နှင့် management/monitoring interface များကို အလိုအလျောက် enable လုပ်ပေးသည်။

### Command တစ်ခုတည်းဖြင့် စတင်ခြင်း

Image ကို pull ယူပြီး persistent volume ပါသော single-node instance ကို စတင်ပါ။ Password ကို သင့် password ဖြင့် အစားထိုးပါ:

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Default ဖြင့် expose လုပ်ထားသော local ports များမှာ:

- `127.0.0.1:5432`: PostgreSQL protocol entry point ဖြစ်ပြီး default username နှင့် database name တို့သည် `anydb` ဖြစ်သည်။
- `127.0.0.1:9000`: S3 object storage entry point ဖြစ်ပြီး default ဖြင့် SigV4 signature verification ကို enable လုပ်ထားသည်။
- `127.0.0.1:9187`: O&M management entry point ဖြစ်ပြီး `/livez` liveness probe, `/healthz` readiness probe နှင့် `/metrics` monitoring metrics တို့ကို ပံ့ပိုးသည်။

Data များကို host directory တစ်ခုနှင့် တိုက်ရိုက် mount လုပ်လိုပါက non-privileged container (default UID `65532`) ၏ write permission မလုံလောက်မှုမှ ကာကွယ်ရန် လက်ရှိ user နှင့် တူညီသော `--user` ကို pass in လုပ်ရန် အကြံပြုသည်:

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Node ၏ health status ကို စစ်ဆေးခြင်း

နိုဒ်များ အဆင်သင့်ဖြစ်ကြောင်း အတည်ပြုပြီး မှတ်တမ်းထုတ်ပြချက်များကို ကြည့်ရှုပါ-

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

PostgreSQL ပရိုတိုကိုယ်စတက်ကို စစ်ဆေးရန် မီရှင်းအတွင်း ပါဝင်သော ဒိုင်ဂျနိုစတစ် အမိန့်များကို တိုက်ရိုက်လည်ပတ်နိုင်သည်-

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### ဒေတာဘေ့စ်သို့ ချိတ်ဆက်ပြီး အမြဲတမ်းသိမ်းဆည်းမှုကို အတည်ပြုခြင်း-

မီရှင်းတွင် `anydb` ကလိုင်းန့် ပါဝင်သဖြင့် အိမ်ရှင်ကွန်ပျူတာတွင် `psql` မတပ်ဆင်ထားသော်လည်း ဇယားတည်ဆောက်၍ တိုက်ရိုက်ရှာဖွေနိုင်သည်-

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

ကိုယ်ပင်ကွန်ပျူတာတွင် `psql` သို့မဟုတ် မည်သည့်ဘာသာစကားမဆို PostgreSQL ဒရိုင်ဗာ တပ်ဆင်ထားပါက စံနည်းအတိုင်း တိုက်ရိုက်ချိတ်ဆက်ပါ-

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

ကွန်တိန်နာကို ပြန်လည်စတင်ပြီး ဒေတာများသည် အောက်ခံအော်ဘ်ဂျက် စတိုက်အလွှာသို့ အမြဲတမ်းသိမ်းဆည်းထားပြီးဖြစ်ကြောင်း အတည်ပြုပါ-

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### အဖွဲ့အစည်းများစွာ စီမံခန့်ခွဲမှုနှင့် S3 ဂိတ်ဝေ့ကို စမ်းသပ်ခြင်း-

ပါဝင်သော ကလိုင်းန့်ဖြင့် အဖွဲ့အစည်းတစ်ခုတည်ဆောက်ပြီး အဖွဲ့အစည်းစာရင်းကို ကြည့်ရှုပါ-

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

တစ်နိုဒ်တည်းရှိ S3 ဂိတ်ဝေ့ပေါ်တ်ကို စစ်ဆေးပါ။ အမည်မဲ့ဝင်ရောက်မှုဖြင့် အမြစ်လမ်းကြောင်းသို့ ဝင်ရောက်သောအခါ S3 စံနှုန်းအတိုင်း `403 AccessDenied` ကို ပြန်လည်ပေးပို့မည်ဖြစ်ပြီး၊ ယင်းသည် ခွင့်ပြုချက်လမ်းကြောင်း စတင်လုပ်ဆောင်နေပြီဖြစ်ကြောင်း ဖော်ပြသည်-

```sh
curl -i http://127.0.0.1:9000/
```

အဖွဲ့အစည်းအတွက် ဝင်ရောက်ခွင့်ဖွင့်သော့များ ထုတ်ပေးပြီးနောက်၊ S3 နှင့်ကိုက်ညီသော မည်သည့် SDK သို့မဟုတ် အမိန့်မျဉ်းကိရိယာမဆို၏ အဆုံးစွန်လိပ်စာကို `http://127.0.0.1:9000` သို့ ရည်ညွှန်း၍ တစ်ခုတည်းသော အင်စတင့်အတွင်း အော်ဘ်ဂျက်များကို ဖတ်ရေးနိုင်သည်-

### Compose ဖြင့် ကိုယ်ပင်ဖွံ့ဖြိုးတိုးတက်ရေး ပတ်ဝန်းကျင်ကို စီစဉ်ခြင်း-

ကိုယ်ပင်ကွန်ပျူတာတွင် ရေရှည်ဖွံ့ဖြိုးတိုးတက်ရေးအတွက် ဝှက်စာများ၊ ဒေတာဗော်လျူမ်များနှင့် ကျန်းမာရေးစစ်ဆေးမှုများကို စီမံရန် `compose.yaml` ကို အသုံးပြုရန် အကြံပြုသည်-

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

စတင်ပြီး ကျန်းမာရေးစစ်ဆေးမှု အောင်မြင်သည်အထိ စောင့်ဆိုင်းပါ-

```sh
docker compose up -d --wait
docker compose ps
```

ဝှက်စာမလိုသော ဝက်ဘ်ကွန်ဆိုးလ် (pgAdmin 4၊ DbGate စသည်) သို့မဟုတ် မူရင်း PostgreSQL နှိုင်းယှဉ်ပတ်ဝန်းကျင်ပါဝင်သည့် တစ်ချက်တည်းစီစဉ်မှု လိုအပ်ပါက၊ သီးခြား [ကွန်တိန်နာတပ်ဆင်မှု ရီပိုစစ်ထရီ](https://github.com/anydb-run/docker) ကို တိုက်ရိုက်အသုံးပြုနိုင်သည် (ပြည်တွင်းမီရှင်း - [AtomGit](https://atomgit.com/anydb/docker))-

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## ကလပ်စတာတပ်ဆင်မှု လမ်းညွှန်-

တစ်နိုဒ်စနစ်မှ ကလပ်စတာသို့ ကူးပြောင်းရာတွင် မီရှင်းကို ပြောင်းလဲရန် သို့မဟုတ် ပြင်ပညှိနှိုင်းမှုအစိတ်အပိုင်းများ ထည့်သွင်းရန် မလိုအပ်ပါ-

အိမ်ရှင်ကွန်ပျူတာတစ်လုံးစီအတွက် [NestedText](https://nestedtext.org/) ကိရိယာစာရွက်စာတမ်းဒိုင်ရက်တစ်ခု ပြင်ဆင်ကာ `/etc/anydb` သို့ မောင့်တင်ရုံဖြင့် နိုဒ်သုံးခုပါ အမြင့်ဆုံးအသုံးဝင်မှု ကလပ်စတာကို စတင်နိုင်ပြီး၊ ထပ်မံ၍ သိမ်းဆည်းမှုနှင့် တွက်ချက်မှု ခွဲထုတ်ထားသော ဖွဲ့စည်းပုံအဖြစ်ပါ ပြောင်းလဲနိုင်သည်-

### ပေါ်တ်များနှင့် ကွန်ရက်စီမံခန့်ခွဲမှု-

ပြင်ပသို့ ဖွင့်ထားသော ပေါ်တ်များ (`5432`၊ `9000`၊ `9187`) အပြင်၊ နိုဒ်များအကြား QUIC ဆက်သွယ်မှုသည် `peer_listen` မှ စတင်သော ဆက်တိုက် UDP ပေါ်တ်သုံးခု (မူလတန်ဖိုး `9200` မှ `9202`) ကို အသုံးပြုမည်-

တပ်ဆင်မှုမပြုလုပ်မီ ကလပ်စတာ၏ အတွင်းကွန်ရက် ဖိုင်ယာဝေါလ်တွင် ဤ UDP ပေါ်တ်အစုကို ဖွင့်ထားပါ-

### ဖြစ်ရပ်တစ် - နိုဒ်သုံးခုပါ အချိုးညီ အမြင့်ဆုံးအသုံးဝင်မှု ကလပ်စတာ-

အတွင်းကွန်ရက်အိမ်ရှင်ကွန်ပျူတာသုံးလုံးမှာ `10.0.0.1` (နိုဒ် 1)၊ `10.0.0.2` (နိုဒ် 2) နှင့် `10.0.0.3` (နိုဒ် 3) ဟု ယူဆပါ။ ၎င်းတို့သည် ကူးယူမှုသုံးခုပါ သက်သေခံဆွေးနွေးမှုနှင့် `2+1` ပြင်းထန်ပျက်စီးမှုကာကွယ်ရေးကုဒ် အော်ဘ်ဂျက်ပူးတွဲကို ဖွဲ့စည်းကာ၊ နိုဒ်တစ်ခု ပျက်သွားသော်လည်း ဒေတာမဆုံးရှုံးဘဲ ဝန်ဆောင်မှုမပြတ်တောက်စေနိုင်သည်-

နိုဒ် 1 ပေါ်တွင် ကိရိယာစာရွက်စာတမ်းဒိုင်ရက် `./conf` ကို တည်ဆောက်ပြီး အောက်ပါဖိုင်လေးခုကို ရေးသွင်းပါ-

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

နိုဒ် 2 နှင့် နိုဒ် 3 တို့တွင်လည်း အလားတူ ဒိုင်ရက်ကို အသုံးပြုပြီး `node.nt` အတွင်းရှိ `node_id` နှင့် `peer_listen` တို့ကို `2` / `10.0.0.2:9200` နှင့် `3` / `10.0.0.3:9200` အသီးသီးသို့သာ ပြောင်းလဲပါ-

အိမ်ရှင်ကွန်ပျူတာသုံးလုံးတွင် ကိုယ်ပင်ကိရိယာစာရွက်စာတမ်းနှင့် ဒေတာဒိုင်ရက်များကို သီးခြားမောင့်တင်ပြီး၊ အိမ်ရှင်ကွန်ပျူတာ၏ ကွန်ရက်မုဒ်ဖြင့် ကွန်တိန်နာများကို စတင်ပါ-

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

နိုဒ်သုံးခုလုံး စတင်ပြီးနောက် နိုဒ်များအဆင်သင့်ဖြစ်ကြောင်းနှင့် သက်သေခံဆွေးနွေးမှုအဖွဲ့ဝင်များကို အတည်ပြုပါ-

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

ယခုအခါ နိုဒ်မည်သည့်နိုဒ်၏ `5432` သို့မဟုတ် `9000` ပေါ်တ်သို့ ဒေတာရေးသွင်းပါက ဖြန့်ကြဲမှုလမ်းကြောင်းနှင့် အော်ဘ်ဂျက်အလွှာတို့မှတစ်ဆင့် နိုဒ်များအကြား အမြဲတမ်းသိမ်းဆည်းမှုကို အလိုအလျောက် ပြုလုပ်မည်ဖြစ်သည်။ လုပ်ငန်းဘက်တွင် ရှေ့ပိုင်း၌ သာမန် လေးထပ်စတေး လိုင်းဘယ်လန့်စ်ကို ချိတ်ဆက်ထားရုံဖြင့် ပြင်ပမှ တစ်သမတ်တည်းဝင်ရောက်နိုင်သည်-

### ဖြစ်ရပ်နှစ် - အခန်းကဏ္ဍအလိုက် သိမ်းဆည်းမှုနှင့် တွက်ချက်မှု ခွဲထုတ်ထားသော ကလပ်စတာ-

လုပ်ငန်းစွမ်းဆောင်ရည် ဆက်လက်တိုးတက်လာသောအခါ၊ အခြေအနေရှိသော သိမ်းဆည်းမှုနှင့် အခြေအနေမရှိသော တွက်ချက်မှုဝင်ရောက်မှုများကို သီးခြားတပ်ဆင်ကာ အလွှာတစ်ခုစီကို လွတ်လပ်စွာ တိုးချဲ့သို့မဟုတ် လျှော့ချနိုင်သည်-

- အခြေအနေမရှိသော သီးခြား ပရိုတိုကိုယ်ဂိတ်ဝေ့ (ဥပမာ နိုဒ် 4 `10.0.0.4`)-

  `node.nt` တွင် ဒေသဆိုင်ရာသိမ်းဆည်းမှုနှင့် သက်သေခံဆွေးနွေးမှုကို ပိတ်ထားပြီး၊ နောက်ခံကလပ်စတာသို့ ရည်ညွှန်းသော လမ်းကြောင်းစာရင်းကိုသာ ထိန်းသိမ်းထားပါ။ ထို့ပြင် ကိရိယာစာရွက်စာတမ်းဒိုင်ရက်တွင် `pg.nt` သို့မဟုတ် `s3.nt` ကိုသာ ထားရှိပါ-

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- သီးခြား အဆက်မပြတ် သိမ်းဆည်းမှု နိုဒ်-

  ကုန်ကျစရိတ်နိမ့်သော စက်တစ်လုံးတွင် `compact.nt` ကို စီမံပြီး `anydbd --roles compact` သို့မဟုတ် သီးခြားနောက်ခံလုပ်ငန်း `anydb-compactd` ကို လည်ပတ်ပါ-

  LSM ပေါင်းစည်းမှုနှင့် အမှိုက်ရှင်းလင်းမှုတို့ကို အွန်လိုင်းရှာဖွေမှုနိုဒ်များမှ ရွှေ့ပါ-

- ဒေသခွဲများအကြား နှစ်ဖက်သတ်မှတ် TLS ခိုင်မာမှု-

  နိုဒ်များသည် အများသုံးကွန်ရက်မှတစ်ဆင့် ဆက်သွယ်သောအခါ၊ `node.nt` ၏ `tls` အပိုင်းတွင် `peer_ca_cert`၊ `peer_cert` နှင့် `peer_key` တို့အပြည့်အစုံကို စီမံထားရမည်ဖြစ်ပြီး၊ နိုဒ်များအကြား QUIC နှစ်ဖက်သတ်မှတ်အတည်ပြုချက်နှင့် ဖွင့်ပိတ်အသုံးပြုမှုကို စတင်ရမည်-

- Linux ဘလန်း NVMe တိုက်ရိုက်ရေးသွင်းမှု-

  ထုတ်လုပ်မှုသိမ်းဆည်းမှုနိုဒ်များသည် `obj.nt` ၏ `nvme_li` တွင် ဘလန်းဘလောက်စက်ဖိုင်လမ်းကြောင်းကို ကြေညာနိုင်သည်-

  ဘလန်းဒစ်စက်ကို ပထမဆုံးစတင်တည်ဆောက်ရာတွင်၊ `--roles obj --init-raw-cluster <32-bit ဟက်ဆဒီဆီမယ် ကလပ်စတာမှတ်တမ်း> --init-raw-device <အဓိကစက်ဖိုင်နံပါတ်:ဒုတိယစက်ဖိုင်နံပါတ်:ဘိုက်အရေအတွက်>` ဖြင့် စက်ဖိုင်အထောက်အထားကို တရားဝင်အတည်ပြုရမည်ဖြစ်ပြီး၊ စနစ်ဒစ်စက်များကို မမှန်မကန်ရေးသွင်းမိခြင်းမှ ကာကွယ်ပေးသည်-

### ကိရိယာစီမံခန့်ခွဲမှုများ အမြန်ရှာဖွေမှု-

`node.nt` တွင် အသုံးများသော ဖီးလ်များ၏ ရှင်းလင်းချက်-

- `node_id` - ကလပ်စတာအတွင်း တစ်မျိုးတည်းသော နိုဒ်နံပါတ်-
- `worker_core_cnt` - လုပ်ငန်းဆောင်ရွက်သည့် ကိုယ်ပင်အရေအတွက်။ စနစ်သည် လုပ်ငန်းကိုယ်ပင်တစ်ခုစီအတွက် သီးခြားဖြစ်ရပ်လှည့်ပတ်မှုကို ချိတ်ဆက်ပေးပြီး၊ နောက်ခံပြန်လည်ရယူမှုနှင့် ပြောင်းလဲမှုစီးဆင်းမှုများကို ကိုင်တွယ်ရန် အခြေခံအုတ်မြစ်ကိုယ်ပင်များကို ထပ်ဆောင်းထားရှိသည်-
- `pin_cpu_li` - ရွေးချယ်နိုင်သော CPU ကိုယ်ပင်ချိတ်ဆက်မှုစာရင်း (ဥပမာ `1,2,3,4`)၊ ထုတ်လုပ်မှုပတ်ဝန်းကျင်တွင် ကိုယ်ပင်များအကြား ခွဲထားရေးအတွက် အသုံးပြုသည်-
- `keyspace_prefix` - အင်ဂျင်အသီးသီးက အတူတကွအသုံးပြုသည့် ကီးစပေ့စ်၏ ယုတ္တိဗေဒရှေ့ဆက်စာသား-
- `data_dir` - ဒေသဆိုင်ရာ အော်ဘ်ဂျက်စတိုက်နှင့် ဒိုင်ရက်တာမက်တာဒေတာများကို ဒစ်စက်ပေါ်တွင် သိမ်းဆည်းမည့် လမ်းကြောင်း-
- `admin_listen` - ကျန်းမာရေးစစ်ဆေးမှု၊ မှတ်တမ်းထုတ်ပြချက်နှင့် စီမံခန့်ခွဲမှုအင်တာဖေ့စ်များ နားထောင်မည့် လိပ်စာ-
- `peer_listen` - နိုဒ်များအကြား QUIC အတွင်းလမ်းကြောင်း နားထောင်မည့် လိပ်စာ-
- `consensus` - ကလပ်စတာမှတ်တမ်း `cluster_id`၊ သက်သေခံဆွေးနွေးမှုအဖွဲ့ဝင်များ `consensus_peer_li`၊ စတင်ရာလိပ်စာများ `seed_li`၊ သက်သေခံစာရင်း `witness_li` နှင့် အစပိုင်းဖြန့်ကြဲမှုအရေအတွက် `shard_count`-
- `tls` - ဖောက်သည်များနှင့် နိုဒ်များအကြား သယ်ဆောင်မှုလုံခြုံရေးစီမံခန့်ခွဲမှု။ `mode` (`disabled`၊ `allow`၊ `require`)၊ `cert`၊ `key` နှင့် နိုဒ်များအကြား နှစ်ဖက်သတ်မှတ်အတည်ပြုချက်အတွက် `peer_ca_cert`၊ `peer_cert`၊ `peer_key` တို့ ပါဝင်သည်-
- ရွေးချယ်နိုင်သော အခန်းကဏ္ဍဖိုင်များ - တစ်ဒိုင်ရက်တွင် လိုအပ်သလို `obj.nt`၊ `pg.nt`၊ `s3.nt`၊ `compact.nt`၊ `cron.nt`၊ `worker.nt`၊ `dns.nt` နှင့် `mail.nt` တို့ကို ထည့်သွင်းသို့မဟုတ် ဖယ်ရှားနိုင်သည်-

## မူလကုဒ်မှ ဆောက်လုပ်ခြင်း-

အခန်းကဏ္ဍအလိုက် ဘိုင်နာရီအရွယ်အစားကို လျှော့ချလိုသည် သို့မဟုတ် ကာယကံရှင်ဖွံ့ဖြိုးတိုးတက်မှုတွင် ပါဝင်လိုပါက၊ အဓိကရီပိုစစ်ထရီ၏ အမြစ်ဒိုင်ရက်တွင် စတင်ပြီး ကုဒ်ကို ကုဒ်ပြုလုပ်နိုင်သည်-

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

အခန်းကဏ္ဍအလိုက် သီးခြားဆောက်လုပ်မှု ဥပမာများ-

```sh
# သိမ်းဆည်းမှုအခြေခံအုတ်မြစ် (အော်ဘ်ဂျက်၊ ကီး-တန်ဖိုး၊ သက်သေခံဆွေးနွေးမှုနှင့် သိမ်းဆည်းမှု) ကိုသာ ဆောက်လုပ်ခြင်း-
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# PostgreSQL နှင့် S3 ဂိတ်ဝေ့ကိုသာ ဆောက်လုပ်ခြင်း-
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

တစ်ဌာန်ချင်း workspace စစ်ဆေးမှု၊ မော်ဂျူးအလိုက် စမ်းသပ်မှုများ အကောင်အထည်ဖော်ခြင်းနှင့် အော့ဖ်လိုင်း တည်ဆောက်ခြင်း ရှင်းလင်းချက်အတွက် [တစ်ဌာန်ချင်း တည်ဆောက်ခြင်းနှင့် စမ်းသပ်ခြင်း](https://atomgit.com/anydb/anydb/blob/main/BUILD.md) ကို ကြည့်ပါ။

## ဆက်စပ် သိုလှောင်မှုများနှင့် ထပ်ဆောင်း ဖတ်ရှုရန်

- [Docker Hub တရားဝင် မီရှင်း](https://hub.docker.com/r/anydb/anydb)：Linux AMD64 နှင့် ARM64 architecture နှစ်မျိုးအတွက် ကြိုတင်တည်ဆောက်ထားသော မီရှင်းများ။
- [ကွန်တိန်နာ စီမံခန့်ခွဲမှုနှင့် တစ်ချက်နှိပ် ဖွံ့ဖြိုးရေး ပတ်ဝန်းကျင်](https://github.com/anydb-run/docker)：node တစ်လုံးနှင့် ဒေတာဘေ့စ် နှစ်ခုပါ ဖွံ့ဖြိုးရေး စီမံခန့်ခွဲမှု၊ မူလ PostgreSQL နှိုင်းယှဉ် ပတ်ဝန်းကျင်နှင့် ဝက်ဘ် ကွန်ဆိုးလ်။
- [ကိုက်ညီမှု စမ်းသပ်ရေး အစု](https://atomgit.com/anydb/compat)：လက်တွေ့ ဒရိုင်ဗာများနှင့် open-source အက်ပ်လီကေးရှင်းများအတွက် အစမှအဆုံး ကိုက်ညီမှု အတည်ပြုခြင်း။
- [စွမ်းဆောင်ရည် အကဲဖြတ်ရေး နယ်ပယ်](https://atomgit.com/anydb/bench)：YCSB၊ TPC-H နှင့် object storage ပေါင်းစပ် workload benchmark များ။
