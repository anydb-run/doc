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

  အချိန်မရွေး ဖန်တီးနိုင်ပြီး ရေရှည်အိပ်ပျော်နေတတ်သော အကန့်အသတ်မဲ့ မိုက်ခရိုဒေတာဘေ့စ်များကို ရင်ဆိုင်ရစဉ် ဟာ့ဒ်ဝဲအရင်းအမြစ်များ မလုံလောက်သဖြင့် အားမှီနိုင်စွမ်း မရှိတော့ပေ။

- လည်ပတ်မှု ရှုပ်ထွေးမှု မြင့်မားခြင်း —

  ဖန်တီးရေးသားမှု ချေးကြေး ဆက်လက်ကျဆင်းလာသည်နှင့်အတူ၊ "စာတစ်ကြောင်းဖြင့် ဝဘ်ဆိုက်တစ်ခု တည်ဆောက်ခြင်း" သည် ပုံမှန်ဖြစ်လာပါသည်။

  အင်တယ်ဂျင့်များအတွက် ပတ်ဝန်းကျင် တည်ဆောက်ခြင်း၊ key များကို ဖွဲ့စည်းခြင်း သည် အသစ်သော လည်ပတ်မှု သုံးစွဲမှုအသုံးများ ဖြစ်လာလျက်ရှိပါသည်။

  ဒေတာဘေ့စ်၊ object storage၊ domain၊ certificate၊ email နှင့် အချိန်ဇယားအတိုင်း လုပ်ဆောင်မှုများ၊ စသည်တို့။

  ဆာဗ်စ်အများစုသည် လွတ်လပ်စွာ လည်ပတ်ပြီး၊ ထိန်းသိမ်းမှုသုံးစွဲမှုအသုံးများ မြင့်မားသည်။

- ပြန့်ဆွဲနိုင်မှု ကန့်သတ်ထားခြင်း —

  [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) ကို ပမာဏတင်ပြသော နည်းလမ်းများသည် SQLite နှင့် object storage ပေါ်တွင် တည်ဆောက်ထားသည်။ စတင်မှု လွယ်ကူသော်လည်း၊ တစ်ခုချင်းဒေတာဘေ့စ်၏ capacity cap သည် 10 GB အထိသာ ရှိပြီး၊ write များသည် single-point serial သို့ ကန့်သတ်ခံရသည်။

  မည်သည့် app တစ်ခုကို ကိုယ်လှမ်းဖြင့် ဖန်တီးထားသည်ဖြစ်စေ၊ ၎င်း၏ traffic သက်တံပြိုကျသွားသကဲ့သို့ data များစွာ တိုးပွားလာလျှင်၊ capacity နှင့် throughput အဆောက်အအုံ၏ ceiling ကို အလျင်ပြင် မိပါလိမ့်မည်။

အသစ်သော ခေတ်ကူးသည် အသစ်သော အဆောက်အအုံကို လိုအပ်ပါသည်။

AnyDB ကို ဤအတွက်ပင် ဖန်တီးထားပြီး Rust ကို အခြေခံ၍ သုညမှစတင် တည်ဆောက်ထားကာ ဉာဏ်ရည်တုခေတ်အတွက် အကန့်အသတ်မဲ့ ဒေတာဘေ့စ်များကို ထောက်ပံ့နိုင်သည့် full-stack အခြေခံအုတ်မြစ်အဖြစ် ရည်ရွယ်ထားသည်။

AnyDB = Object Storage + Database + Serverless Function Runtime + အချိန်ဇယားအတိုင်းလုပ်ဆောင်မှုများ + Mail Server + Certificate အလိုအလျောက် အချင်း + Domain ခွဲခြားမှု + …

## Architecture အားသာချက်များ

### အကန့်အသတ်မဲ့ ဒေတာဘေ့စ်နှင့် အကန့်အသတ်မဲ့ ဇယားများကို ထောက်ပံ့ခြင်း

ရိုးရာဒေတာဘေ့စ်တွင် ဒေတာဘေ့စ်တစ်ခု သို့မဟုတ် ဇယားတစ်ခု ဖန်တီးသည်နှင့် filesystem တွင် directory အသစ်နှင့် physical file အများအပြားကို ဖန်တီးရသကဲ့သို့ system directory များကိုလည်း ပြန်လည်ကူးယူရသည်။ ထို့ကြောင့် MB အများအပြားသော disk space နှင့် များစွာသော memory၊ file handle များကို သုံးစွဲရပြီး သောင်းနှင့်ချီ ဖန်တီးလိုက်သည်နှင့် node ကို ပြိုလဲစေနိုင်သည်။

AnyDB တွင် organization၊ ဒေတာဘေ့စ်နှင့် ဇယားတစ်ခုစီသည် unified key space အတွင်းရှိ အလွယ်တကူ နံပါတ်ပါ prefix သာဖြစ်ပြီး physical file မဖန်တီးဘဲ သီးခြား process သို့မဟုတ် သတ်မှတ်ထားသော memory pool ကိုလည်း မခွဲဝေပေးပေ။

အလွတ် organization သို့မဟုတ် အလွတ်ဒေတာဘေ့စ်တစ်ခု ဖန်တီးလျှင် disk တွင် metadata 1 KB ခန့်သာ တိုးလာပြီး အလွတ်ဇယားတစ်ခု ဖန်တီးလျှင် metadata ဘိုက်အောက်မိဆယ်ဂဏန်းခန့်သာ တိုးလာသည်။

ဒေတာနှင့် metadata များကို လိုအပ်သည့်အချိန်တွင်သာ load လုပ်ပြီး idle ဖြစ်နေသည့်အခါ အလိုအလျောက် ထုတ်ပယ်ပေးသည်။ ထို့ကြောင့် cluster အတွင်း agent သန်းပေါင်းများစွာက ဖန်တီးပြီးနောက် ရေရှည်အိပ်ပျော်နေသော ဒေတာဘေ့စ်နှင့် ဇယားများ ရှိနေသည့်တိုင် request မရှိသည့်အချိန်တွင် memory ကုန်ကျစရိတ်သည် သုညနီးပါးဖြစ်ပြီး request ရှိသည်နှင့် ချက်ချင်း တုံ့ပြန်နိုင်သည်။

### အခြေခံအုတ်မြစ်တစ်ခုတည်းဖြင့် full-stack ကို ဖုံးလွှမ်းပြီး O&M ကုန်ကျစရိတ်ကို လျှော့ချခြင်း

တစ်ခုတည်းသော image က ဝက်ဘ်ဆိုက် backend အတွက် လိုအပ်သည့်စွမ်းဆောင်ရည်အားလုံးကို ထောက်ပံ့ပေးပြီး လိုအပ်သည့်အချိန်တွင်သာ အသုံးပြုနိုင်သည်—

- distributed relational database (PostgreSQL နှင့် compatible ဖြစ်ပြီး vector search နှင့် full-text search တို့ကို အတွင်းပိုင်းတွင် ပါဝင်ထားသည်)
- S3 နှင့် compatible ဖြစ်သော object storage
- server မရှိသော function runtime
- ဖြန့်ဝေထားသော scheduled task
- email ဆာဗာ
- certificate အလိုအလျောက် လျှောက်ထားခြင်း
- အာဏာရှိသော domain name ခွဲခြားသတ်မှတ်ခြင်း

External cloud service ဆယ်ခုကျော်အကြား API key များကို အကြိမ်ကြိမ် configure လုပ်စရာ မလိုတော့ဘဲ organization တစ်ခုစီအတွက် unified authorization, quota နှင့် one-click revocation တို့ကို ပြုလုပ်နိုင်သည်။

serverless function runtime၊ database engine နှင့် object storage တို့ကို တစ်ခုတည်းသော process အတွင်း ပေါင်းစပ်ထားခြင်းကြောင့် service များကြား ဆက်သွယ်မှုကုန်ကျစရိတ်ကို တိုက်ရိုက်ဖယ်ရှားနိုင်ပြီး performance ကို သိသိသာသာ မြှင့်တင်ပေးသည်—

- network hop အများအပြားနှင့် gateway ကုန်ကျစရိတ်များကို ဖယ်ရှားခြင်း—

  ရိုးရာ cloud architecture တွင် function က ဒေတာဘေ့စ်ကို ရှာဖွေရာ၌ network၊ TLS handshake နှင့် connection pool proxy တို့ကို ဖြတ်သန်းရသည် (တစ် data center အတွင်းဆို 1 မှ 5 millisecond ခန့်၊ region မတူသည့်နေရာများကြား သို့မဟုတ် HTTP gateway ဖြတ်သန်းပါက 10 မှ 30 millisecond ခန့်)။ function သို့မဟုတ် database က cloud object storage တွင် read/write လုပ်ရာ၌လည်း HTTPS၊ signature authentication နှင့် gateway forwarding တို့ကို ဖြတ်သန်းရသည် (တစ်ကြိမ်လျှင် 10 မှ 50 millisecond ခန့်၊ long-tail latency သည် 50 မှ 150 millisecond ခန့်အထိ ရှိနိုင်သည်)။

  business request တစ်ခုတွင် ဒေတာဘေ့စ်ရှာဖွေမှု အကြိမ်အနည်းငယ်နှင့် file read/write အကြိမ်တစ် သို့မဟုတ် နှစ်ပါဝင်ရုံဖြင့် service များကြား network round-trip တစ်ခုတည်းကပင် millisecond ဆယ်ဂဏန်းမှ ရာဂဏန်းအထိ ကုန်ဆုံးနိုင်သည်။

- process အတွင်း တိုက်ရိုက်ချိတ်ဆက်ခြင်းဖြင့် end-to-end အမြန်နှုန်းကို သိသိသာသာ မြှင့်တင်ခြင်း—

  AnyDB သည် အတွင်းပိုင်းတွင် embed ထားသော `workerd` function runtime၊ database engine နှင့် object storage တို့ကို တစ်ခုတည်းသော process အတွင်း ပေါင်းစပ်ထားပြီး တစ်ခုတည်းသော `hio` event loop ကို အမျှဝေသုံးစွဲသည်။ function ကိုယ်ပိုင် node ရှိ ဒေတာဘေ့စ်၊ object storage နှင့် event trigger များကို ဝင်ရောက်ရာတွင် process အတွင်း channel ကိုသာ တိုက်ရိုက်သုံးစွဲသဖြင့် HTTP မရှိ၊ အပို encryption handshake မရှိနှင့် external gateway forwarding လည်း မရှိပေ။

  ကိုယ်ပိုင် node အတွင်း ဒေတာဘေ့စ်ရှာဖွေမှုနှင့် object read/write တစ်ကြိမ်စီ၏ latency သည် 0.1 မှ 0.5 millisecond အဆင့်အထိ လျော့ကျသွားပြီး cluster cross-node တွင် internal network QUIC direct connection ကို သုံးစွဲပါက 0.5 မှ 2 millisecond ခန့်သာ ရှိသည်။

  ရိုးရာ service အများအပြားကို ပေါင်းစပ်တည်ဆောက်ထားသော architecture နှင့် နှိုင်းယှဉ်ပါက တစ်ကြိမ်စီသော storage နှင့် ဒေတာဘေ့စ်ဆက်သွယ်မှု latency ကို 10 မှ 50 ဆအထိ လျှော့ချနိုင်သည်။ တစ်ခုတည်းသော request အတွင်း ဒေတာဘေ့စ်ကို အဆက်မပြတ်ရှာဖွေခြင်း၊ file များကို read/write ခြင်းနှင့် callback များကို trigger ခြင်းတို့ ပါဝင်သည့် typical interface နှင့် agent task များတွင် end-to-end response speed သည် ပုံမှန်အားဖြင့် 5 မှ 20 ဆအထိ မြင့်တက်လာပြီး high concurrency အောက်ရှိ long-tail latency ကိုလည်း သိသိသာသာ ကျဉ်းမြောင်းစေသည်။

### Storage ကုန်ကျစရိတ် အလွန်ကျဆင်းခြင်း

- object storage—erasure code နှင့် layered transparent compression ပေါင်းစပ်ခြင်း

  ရိုးရာ three-replica နည်းလမ်းသည် hard disk space ကို 3 ဆ သုံးစွဲရသည်နှင့် နှိုင်းယှဉ်ပါက erasure code သည် 1.5 ဆ (small cluster တွင် `2+1`၊ `4+2`) သို့မဟုတ် 1.25 ဆ (large cluster တွင် `8+2`၊ `16+4`) သာ လိုအပ်သဖြင့် redundancy နည်းလမ်းတစ်ခုတည်းဖြင့်ပင် space 50% မှ 58% အထက် သက်သာစေနိုင်သည်။

  Rust ဖြင့် pure implement လုပ်ထားတဲ့ `mzstd` နှင့် LZ4 tiered transparent compression ကို ထပ်ဖြည့်လိုက်ရင်၊ log၊ JSON နှင့် text အမျိုးအစား object တွေအတွက် တန်ဖိုး 50% မှ 75% အထိ ထပ်ချွေတာနိုင်တယ် (compress လုပ်ပြီးသား audio/video နှင့် image တွေကို auto skip လုပ်ထားတဲ့အတွက် compute resource အကုန်မဝင်)။

- Relational database: traditional PostgreSQL three-replica အနေနဲ့ ကြည့်ရင် cost လျော့ချမှု ကြီးမားစွာ ရှိတယ်

  Traditional HA PostgreSQL ကိုတော့ ပုံမှန်အားဖြင့် primary ၁ + standby ၂ နဲ့ three-replica deploy လုပ်ပြီး၊ table data၊ index နှင့် log တွေကို သုံးကွပ်စာသိမ်းထားရတယ်။

  တစ်ချိန်တည်းမှာပဲ，PostgreSQL က default အနေနဲ့ 2 KB ထက်ကြီးတဲ့ large field တွေကို တစ်ခုချင်း compression (TOAST၊ `pglz` or `lz4` သုံးတာ) trigger လုပ်ပေးပြီး၊ regular business table မှာရှိတဲ့ small row များစွာ၊ short text နှင့် index page တွေကို အခြေခံ compression လုပ်လို့ မရပါဘူး။

  AnyDB ကိုတော့ table နှင့် index တွေကို data block အကွက်ဖြင့် tiered compression လုပ်ပေးတယ် (hot tier မှာ LZ4 သုံး၊ warm/cold tier မှာ compression ratio ပိုမြင့်တဲ့ `mzstd` သုံးပြီး shared dictionary support တော့ရှိတယ်)，ပြီးတော့ erasure coding (1.5x or 1.25x) နဲ့ disk ဝင်ပေးတာဖြစ်ပြီး，background process မှာတောင် merge တစ်ကြိမ်ပဲ လုပ်ရတယ်။

  Compression ratio နှင့် erasure coding အရအမီ ပေါင်းစပ်ကြည့်ရင်—business က large text အဓိကဖြစ်ဖြစ် (PostgreSQL မှာ TOAST compression trigger ဖြစ်သွားပေမဲ့)，total disk usage က traditional three-replica ရဲ့ 1/3 မှ 1/5 အထိပဲ ဖြစ်တတ်ပြီး၊ regular small row နှင့် index များစွာဖြစ်ရင်တော့ disk usage က 1/5 မှ 1/10 အထိ နည်းနိုင်တယ်။

### Single-database limit ကို ကျော်လွှားပြီး smooth horizontal scaling

- အလွန်ပေါ့ပါးစွာ စတင်နိုင်ပြီး traffic များပြားလာပါက DB ပြောင်းရွှေ့စရာ မလို:

  AnyDB က underneath က distributed sharding storage နဲ့ naturally build လုပ်ထားတယ်။

  လွယ်လင့်တကူ ဖန်တီးထားသော micro-database များသည် traffic များပြားစွာ တိုးလာသည့်အခါ shard များနှင့် node များကြား အလိုအလျောက် scale out နိုင်ပြီး، downtime, split သို့မဟုတ် engine များကြား migration တို့ မလိုအပ်ပေ။

- State မရှိတဲ့ compute layer:

  Persistent data အားလုံးကို object storage layer မှာ စုဝေးထားပြီး၊ compute node local မှာမဆို ကြာအောင် မသိမ်းရဲတဲ့、လိုအပ်တိုင်း ပစ်ချနိုင်တဲ့ acceleration cache ပဲ တန်ဖိုးထားတယ်။

  Compute node တွေကို traffic အရ လိုအပ်တိုင်း scale up/down လုပ်နိုင်ပြီး၊ accidental crash ဖြစ်သွားရင်တောင် local disk ကို rescue လုပ်စရာမလိုဘူး，lease expiry (default 15 seconds，လိုအပ်ရင် configure လုပ်နိုင်) ဖြစ်ပြီးတဲ့နောက် အခြား node တွေက auto takeover လုပ်ပေးပြီး၊ committed transaction တွေ zero loss ဖြစ်တယ်။

- Hot scaling support တယ်:

  Storage node နှင့် storage pool တွေအားလုံးကို downtime မရှိဘဲ online extension လုပ်နိုင်ပြီး၊ service မိတ်ပြီး data migration (dump) လုပ်ရတာ သို့မဟုတ် old data rebuild လုပ်ရတာ မလိုတော့ဘူး။

  ဥပမာ စတင်တက်ချိန်မှာ machine 3 နဲ့ `2+1` storage pool တည်ဆောက်ပြီး，data ကြီးလာပြီး မachines အသစ် ထည့်လိုက်တဲ့နောက်，space ထိန်းသိမ်းမှု ပိုကောင်းတဲ့ `8+2` ratio နဲ့ new pool mount လုပ်နိုင်ပြီး，new pool weight ပိုမြင့်အောင် adjust လုပ်ပေးရုံနဲ့ new data တွေက auto နဲ့ new pool ပြောင်းသွားတယ်။

  အဟောင်းစက်များကို offline လုပ်လိုက်ပါက အဟောင်းပုလျ၏ weight ကို 0 သို့ လျှောပါ၊ backend က automatically rate-limited အဖြစ် အဟောင်း data များကို အသစ်ပုလျသို့ migrate လုပ်ပေးပြီး online read/write traffic အတွက် လမ်းလှန်ပေးမည်။ migrate ပြီးရင် အဟောင်းပုလျကို safely retire လုပ်နိုင်မည်။

- Background merge နှင့် online query များကို decouple လုပ်ထားခြင်း:

  disk-intensive data compaction နှင့် garbage collection ကို independent low-cost machines ပေါ်သို့ offload လုပ်၍ asynchronous အဖြစ် run လုပ်နိုင်သည်၊ online queries အတွက် compute နှင့် disk bandwidth မလိမ်ယူဘဲ high concurrency အောက်တွင် latency ကို stable ရှိစေသည်။

### In-house Bottom-Layer Runtime နှင့် Connection Sleeping

- In-house asynchronous runtime နှင့် networking library:

  Bottom-layer က in-house developed [hio](https://atomgit.com/anydb/hio) ပေါ်တွင် build လုပ်ထားပြီး asynchronous scheduling, file I/O, TCP, UDP, TLS, HTTP, QUIC network stack တို့ကို full coverage ပေးသည်။ Linux ပေါ်တွင် `io_uring` ကို default enable လုပ်ထားပြီး `epoll` နှင့် auto-compatible ဖြစ်သည်။

  Per-core single-threaded architecture ကို use လုပ်ထားပြီး worker threads နှင့် CPU cores များကို 1:1 binding လုပ်ထားသည်။ core တစ်ခုစီသည် independent event loop နှင့် dedicated memory pool ကို own လုပ်ထားပြီး hot path ပေါ်ကွက်မှ cross-core lock contention နှင့် context switching ကို eliminate လုပ်ထားသည်။

  Platform များစွာရှိ real hardware 11 စင်းနှင့် benchmark scenarios 103 ခုတို့တွင် နှိုင်းယှဉ်စမ်းသပ်မှုအရ mainstream Rust async runtime များထက် ပျမ်းမျှ ×1.4 ပိုမိုမြန်ဆန်သည်။

- Idle connections အများအပြားသည် memory ကို သိပ်မသုံးစွဲပေ:

  Linux ပေါ်တွင် benchmark မှ 20,000 idle TCP connections များသည် heap memory 311.2 KiB သာ use လုပ်ပြီး connection တစ်ခုလျှင် 15 bytes ဖြစ်သည်။

  Connection တစ်ခု idle ဖြစ်သွားပါက system က read/write cache နှင့် execution context များကို release လုပ်ပေးပြီး mark-only listening port တစ်ခုလျှင် ကျန်သိမ်းထားသည်၊ memory ကို further waste မလုပ်တော့။

  Extended idle period တွင် ရှိသော connections များ၏ session state များကို further consolidated packing လုပ်ပြီး empty ဖြစ်သွားသော physical memory များကို periodic compaction လုပ်ကာ operating system သို့ return လုပ်ပေးသည်။

  Client က new request send လုပ်သည့်အခါ system က instantly wake up လုပ်ပြီး previous state ကို restore လုပ်ပေးသည်၊ application level တွင် disruption မခံစားရ။

## Quick Start

Docker ကို command တစ်ခုဖြင့် persistent volume ပါဝင်သော single-node instance ကို launch လုပ်နိုင်သည် (password ကို သင့်၏ password ဖြင့် replace လုပ်ပါ):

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

Local development, health check နှင့် Compose orchestration အပေါ် ပိုမိုသော အချက်အလက်များအတွက် [Development Environment](./deploy/dev.md) ကို ရှုမြင်ပါ။ Bare-metal binary installation နှင့် high-availability cluster setup အတွက် [Production Cluster](./deploy/cluster.md) ကို ရှုမြင်ပါ။

`ANYDB_POSTGRESQL_PASSWORD` သည် default PostgreSQL password သတ်မှတ်ရန်အတွက်သာ အသုံးပြုပါသည်။ S3 object storage access key ကိုလ

## Documentation Navigation

- [စနစ်ဆွဲကားချက်](./arch/overview.md)။ Full-stack layer တွေရဲ့ တည်နေရာ၊ multi-tenant governance နဲ့ အတပ်အထက်တိုင်း process တစ်ခုထဲမှာ ပေါင်းစပ်ပုံ။
- [Object Storage အတပ်](./arch/storage.md)။ S3 protocol နဲ့ compatible၊ erasure code၊ layered compression၊ hot expansion၊ consensus routing နဲ့ raw disk direct write။
- [Relational Database အတပ်](./arch/db.md)။ PostgreSQL နဲ့ compatible၊ object-oriented storage အတွက် key-value engine၊ two-level cache၊ stateless computation နဲ့ distributed transaction။
- [Function Runtime နဲ့ Extension Services](./arch/runtime.md)။ နှီးနှောထားတဲ့ `workerd` function runtime၊ distributed scheduled tasks၊ email၊ certificate နဲ့ domain resolution။
- [Development Environment](./deploy/dev.md)။ Docker single-node မြန်ဆန်စွာ start လုပ်ခြင်း၊ persistence စစ်ဆေးခြင်း၊ multi-organization စီမံခန့်ခွဲမှုနဲ့ Compose orchestration။
- [Production Cluster](./deploy/cluster.md)။ Linux binary package နဲ့ systemd deploy၊ 3-node high availability နဲ့ storage–compute separation cluster။
- [Initialization နဲ့ Credential Management](./deploy/init.md)။ Single-node password၊ all engine initialization (PostgreSQL နဲ့ S3 keys) နဲ့ root admin recovery။
- [Control Plane ဝတ္တဝေးနဲ့ Token](./deploy/control.md)။ Database နဲ့ HTTP interface ဝတ္တဝေး၊ unified token model။
- [PostgreSQL Setup နဲ့ Permissions](./pg/provision.md)။ Multi-organization multi-database management၊ role authorization နဲ့ built-in extensions။
- [Object Storage Setup နဲ့ Deployment](./storage/provision.md)။ Storage pool၊ access keys၊ client on
- [ဖန်ရှင် runtime provision နှင့် deploy](./fn/provision.md) - ဖန်ရှင် ထုတ်လွှင့်ခြင်း၊ trigger ခေါ်ဆိုခြင်းနှင့် process အတွင်း binding။
- [ပြင်ဆင်ချက်ဖိုင် ကိုယ့်အကျင့်](./deploy/config.md) - `node.nt` နှင့် optional role များအတွက် `.nt` ဖိုင်များ၊ environment variable များအတွက် အပြည့်အဝ ရှင်းလင်းချက်။
- [Domain name ကျောက်စာ](./dns/provision.md) - authoritative zone နှင့် record များ၊ email dynamic synthesized record များ။
- [Certificate အလိုအလျောက်](./cert/provision.md) - ACME auto issuance နှင့် renewal၊ hot reload နှင့် multi-endpoint push။
- [Email service](./mail/provision.md) - email domain provision၊ DKIM၊ routing နှင့် forwarding၊ outbound email account။

## မူလကုဒ်မှ ဆောက်လုပ်ခြင်း-

role အလိုက် binary size ကို လျှော့လိုပါက သို့မဟုတ် kernel development ချဉ်းကပ်လိုပါက open source repo `anydb` ကို clone လုပ်၍ build ပြုလုပ်နိုင်ပါသည် (Rust toolchain နှင့် [Bun](https://bun.sh) ကို ကြိုတင် install လုပ်ရမည်)：

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Locked version ရှိ standalone workerd ကို pull လုပ်သည် (app workspace dependency များကို ကျောက်စာရန် လိုအပ်သည်)
./sync.js

# Server-side (anydbd) နှင့် command-line tool (anydb) ကို build လုပ်သည်
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Default build တွင် PostgreSQL, S3, object storage, distributed key-value, consensus, scheduled tasks, domain name ကျောက်စာနှင့် email capabilities ပါဝင်ပြီး Bazel install လုပ်ရန် မလိုပါ။ Serverless function runtime (`workerd`) ကိုလည်း build တွင် ထည့်လိုပါက Bazel ကို install လုပ်ပြီး `worker_workerd` feature ကို ဖွင့်လိုက်ပါ။

အခန်းကဏ္ဍအလိုက် သီးခြားဆောက်လုပ်မှု ဥပမာများ-

```sh
# သိမ်းဆည်းမှုအခြေခံအုတ်မြစ် (အော်ဘ်ဂျက်၊ ကီး-တန်ဖိုး၊ သက်သေခံဆွေးနွေးမှုနှင့် သိမ်းဆည်းမှု) ကိုသာ ဆောက်လုပ်ခြင်း-
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# PostgreSQL နှင့် S3 ဂိတ်ဝေ့ကိုသာ ဆောက်လုပ်ခြင်း-
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Development ချဉ်းကပ်ပြီး test suite ကို run လိုပါက `./init.sh` ကို execute လုပ်၍ shared development script များကို install လုပ်ပြီးနောက် `./test.sh` ကို run လုပ်ပါ။ Build မတိုင်မီ `./sync.js --dry-run` ဖြင့် workspace directory များကို ကြိုတင် စစ်ဆေးနိုင်သည်။ Workspace validation, module-based testing နှင့် offline build ရှင်းလင်းချက်များအတွက် [Single-repo Build & Test](https://atomgit.com/anydb/anydb/blob/main/BUILD.md) ကို ကြည့်ပါ။

## ဆက်စပ် သိုလှောင်မှုများနှင့် ထပ်ဆောင်း ဖတ်ရှုရန်

- [Docker Hub တရားဝင် မီရှင်း](https://hub.docker.com/r/anydb/anydb)：Linux AMD64 နှင့် ARM64 architecture နှစ်မျိုးအတွက် ကြိုတင်တည်ဆောက်ထားသော မီရှင်းများ။
- [ကွန်တိန်နာ စီမံခန့်ခွဲမှုနှင့် တစ်ချက်နှိပ် ဖွံ့ဖြိုးရေး ပတ်ဝန်းကျင်](https://github.com/anydb-run/docker)：node တစ်လုံးနှင့် ဒေတာဘေ့စ် နှစ်ခုပါ ဖွံ့ဖြိုးရေး စီမံခန့်ခွဲမှု၊ မူလ PostgreSQL နှိုင်းယှဉ် ပတ်ဝန်းကျင်နှင့် ဝက်ဘ် ကွန်ဆိုးလ်။
- [ကိုက်ညီမှု စမ်းသပ်ရေး အစု](https://atomgit.com/anydb/compat)：လက်တွေ့ ဒရိုင်ဗာများနှင့် open-source အက်ပ်လီကေးရှင်းများအတွက် အစမှအဆုံး ကိုက်ညီမှု အတည်ပြုခြင်း။
- [စွမ်းဆောင်ရည် အကဲဖြတ်ရေး နယ်ပယ်](https://atomgit.com/anydb/bench)：YCSB၊ TPC-H နှင့် object storage ပေါင်းစပ် workload benchmark များ။
