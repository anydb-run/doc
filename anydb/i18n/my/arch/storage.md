# အရာဝတ္ထုသိမ်းဆည်းခြင်းလွှာ

အရာဝတ္ထုသိမ်းဆည်းခြင်းလွှာသည် စနစ်တစ်ခုလုံး၏ သမာသိမ်းဆည်းခြင်းအခြေခံဖြစ်ပြီး၊ peer node ဒီဇိုင်းကို အသုံးပြုကာ အပြင်ဘက် service မမူတီးဘဲ consensus တည်ဆောက်နိုင်သည်။ Erasure coding နှင့် layer-wise transparent compression ဖြင့် ဒေတာသိမ်းဆည်းပြီး，service မရပ်ဘဲ online hot scaling ကို ပံ့ပိုးပေးသည်။

## S3 protocol နှင့် ကိုက်ညီမှု

- standard interface ကို out-of-the-box အသုံးပြုနိုင်：

  အပြင်ဘက်အနေဖြင့် S3 protocol ကို native ထောက်ပံ့ပြီး，signed auth，multipart upload，versioning，server-side encryption، access policy，cross-origin config နှင့် lifecycle auto-expiration cleanup တို့ကို ထောက်ပံ့သည်။

  လက်ရှိ ရှိနေသော ဘာသာစကားတိုင်း၏ S3 client နှင့် tools များကို ပြောင်းလဲမှုမလိုဘဲ တိုက်ရိုက် connect နိုင်သည်။

- ခဲ/ပဉ်း အရာဝတ္ထုများကို တစ်ပြိုင်နက် optimize：

  ပဉ်းအရာဝတ္ထုများကို မရေးမီ အလိုအလျောက် package/merge လုပ်ပြီး，small file အမြောက်အမြားဖြင့် index ကို မပျက်စီးအောင် ကာကွယ်သည်။ ကဲအရာဝတ္ထုများကို streaming I/O ဖြင့် ဆောင်ရွက်ပြီး，file အပြည့်ကို memory တွင် cache မထားဘဲ လုပ်သည်။

  storage bucket နှင့် object metadata များကို distributed key-value layer မှ ပြန်အသုံးပြုပြီး，အမှန်တကယ်သော data block များကို object storage layer တွင် တိုက်ရိုက်သိမ်းဆည်းသည်။

## Erasure coding ဖြင့် သိမ်းဆည်းခြင်း

- cluster အရွယ်အစားအလိုက် ပြောင်းလဲနိုင်：

  Erasure coding သည် data တစ်ခုကို `K` ခု၏ data block အဖြစ် ဖြတ်ဝှေ့ပြီး，`M` ခု၏ parity block ကို တွက်ချက်ကာ，စုစုပေါင်း `K+M` ခု shard များကို node/diverse disk များတွင် ပျံ့နှံ့သိမ်းဆည်းသည်။

  data block သက်ရှိ，parity block သက်ရှိ，တစ်ပြိုင်နက် ပျက်စီးမှု `M` ခု မကျော်လွန်ပါက，ကျန်ရှိသော shard များထဲမှ `K` ခု မည်သည့်အစုကိုမဆို အသုံးပြု၍ မူလ data ကို အပြည့်အစွာ ပြန်ထုတ်နိုင်သည်။

  ဥပမာ `2+1` မှာ စုစုပေါင်း 3 ခု，1 ခု ပျက်စီးလျှင် ကျန် 2 ခုဖြင့် ပြန်ထုတ်နိုင်သည်။ `4+2` မှာ စုစုပေါင်း 6 ခု，တစ်ပြိုင်နက် 2 ခု ပျက်စည်းလျှင်လည်း အပြည့်အစွာ ပြန်ထုတ်နိုင်သည်။

  single node ဖြစ်လျှင် default တွင် `1+0` ဖြင့် တိုက်ရိုက်ရေးပြီး，ထပ်ပေါင်း redundancy မရှိ။

  cluster တွင် node များလေ，parity block များကို data block ပိုများသောနေရာတွင် ပိုချွေ့နိုင်ပြီး，effective storage unit cost ပိုသက်သာလာသည်။

  node 3 ခုအသေးငယ် cluster သည် `2+1` ဖြစ်၍ space 1.5 ဆသာ လိုအပ်ပြီး，three-replica မျှလျှင် disk 50% သက်သာသည်။ disk 6 ခုခန့်အထက်တွင် `4+2` အသုံးပြုနိုင်ပြီး，space 1.5 ဆတူတူတွင် disk 2 ခု ပျက်စီးမှုကို တစ်ပြိုင်နက် ခံနိုင်သည်။ disk 10 ခုခန့်အထက် large cluster တွင် `8+2` သို့မဟုတ် `16+4` အသုံးပြုနိုင်ပြီး，space 1.25 ဆသာ လိုအပ်ကာ，three-replica မျှလျှင် disk 58% ခန့်အထက် သက်သာသည်။

- slow disk skip နှင့် concurrent reading：

  စနစ်သည် disk တစ်ချင်းချင်း၏ လက်ရှိအခြေအနေကို real-time တွင် monitor လုပ်ပြီး，slow disk သို့မဟုတ် fault disk တွေ့ပါက အလိုအလျောက် skip လုပ်သည်။

  data ရယူသည့်အခါ disk အများအပြားမှ concurrent ဖတ်ယူပြီး，`K` ခု shard ပြည့်ပါက တိုက်ရိုက် မူလ data ကို ပြန်စုပေါင်းနိုင်သည်။ slow disk တစ်ခုဖြင့် overall response မနှေးကွေးရ။

- background self-healing နှင့် auto yield：

  background တွင် periodical patrol ပြုလုပ်ကာ，ပျက်စီးသော သို့မဟုတ် ပျောက်ဆုံးသော data shard များကို ပြန်ပြုပြင်သည်။

  online read/write traffic များနေသည်ကို တွေ့ပါက，self-healing task သည် အလိုအလျောက် speed လျှော့၍ yield လုပ်ပြီး，business bandwidth မယူစားရ။

## အဆင့်ခွဲ တရားခံ လှစ်ခြင်း

- အပူ/အအေး data အဆင့်ခွဲ လှစ်ခြင်း：

  base layer တွင် pure Rust ဖြင့် အသက်အဝင် `mzstd` (Zstandard) နှင့် LZ4 ကို ပေါင်းစပ်ထားသည်။

  hot data ကို ultra-fast compression ဖြင့် latency ကို ကာကွယ်ပြီး，warm/cold data ကို high-ratio `mzstd` ဖြင့် compress လုပ်ကာ shared dictionary ကို ထောက်ပံ့သည်။ database record၊ JSON၊ log၊ text စသည့် common data များအတွက် သာမန် space 50%-75% အထပ်ပို သက်သာစေသည်။

- non-compressible data ကို အလိုအလျောက် skip：

  JPEG၊ PNG၊ WebP၊ MP4၊ GZIP စသည့် နိုင်ငံကုန် compression format များနှင့် encrypted high-entropy data ကို အလိုအလျောက် identify လုပ်ပြီး，compress နိုင်မရပါက တိုက်ရိုက်မူလအတိုင်း disk တွင် သိမ်းဆည်းကာ CPU မwaste လုပ်ရ။ compression gain အလွန်နည်းပါကလည်း auto မူလ data ကို သိမ်းဆည်းသည်။

- cost overlay သက်သာခြင်း：

  erasure coding နှင့် transparent compression ကို ပေါင်းလိုက်ပါက，traditional uncompressed 3-replica နှင့် နှိုင်းယှဉ်လျှင် common text နှင့် structured data များ၏ disk footprint သာမန် 1/4 မှ 1/8 သို့ လျှော့ချနိုင်သည်။

## Online hot scaling နှင့် graceful decommission

- new pool online upgrade (ဥပမာ `2+1` မှ `8+2` အထိ)：

  existing storage pool ၏ `K+M` သည် on-disk တွင် lock ဖြစ်နေပြီး，scaling တွင် old disk များကို မပြန်တွက်ရ။

  cluster ကို အသေးငယ်မှ ကြီးထွားလာသည့်နောက်，new machine များကို more space-saving wider ratio (ဥပမာ `8+2`) ဖြင့် new pool အဖြစ် configure လုပ်ပြီး，system pre-check တွင် new node အားလုံး online၊ disk count match၊ address conflict မရှိကြောင်း အတည်ပြုပြီး atomic online လုပ်နိုင်ကာ，စတင်မှဆုံးအထိ service မရပ်ဘဲ ဆောင်ရွက်နိုင်သည်။

  node တိုင်း background တွင် cluster topology changes ကို အမြဲ monitor လုပ်ပြီး，node add/remove သို့မဟုတ် address change တွင် auto hot-refresh connections၊ service restart မလို။

- weight အလိုက် new data ကို လမ်းကြောင်းညွှန်：

  pool တိုင်း write weight ကို independent adjust လုပ်နိုင်သည်။ new pool online ဖြစ်ပြီးသည့်နောက် weight မြှင့်လိုက်လျှင်，new data သည် အလိုအလျောက် more space-saving new pool တွင်းသို့ စီးဆင်းပြီး，old data သည် original pool တွင် အတူတူပင် read လုပ်နိုင်သည်။

- rate-limited drain နှင့် old pool safe decommission：

  old `2+1` pool decommission သို့မဟုတ် old machine များကို decommission လုပ်လိုပါက，old pool weight ကို 0 သို့ set လုပ်ကာ drain state တွင် ထည့်သည်။

  background သည် rate-limited ဖြင့် old data ကို new pool သို့ migrate လုပ်ပြီး，checkpoint resume နှင့် content verification ကို ထောက်ပံ့ကာ，index switch ဖြစ်ပြီးမှ old data များကို delete လုပ်သည်။ concurrent write တွင် auto yield လုပ်ပြီး，drain ပြီးလျှင် old pool ကို safe decommission သို့မဟုတ် old machine များကို reclaim လုပ်နိုင်သည်။

## Consensus protocol နှင့် consistent routing

- QuePaxa witness consensus：

  self-developed [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) ဖြင့် cluster member၊ shard ownership နှင့် primary/standby switchover ကို manage လုပ်ပြီး，independent metadata cluster ပေါ်တွင် မမူတီး။

  normal state တွင် network round-trip တစ်ခုဖြင့် commit confirm နိုင်သည်။ network jitter သို့မဟုတ် node failure တွင် auto convergent switchover လုပ်ပြီး，split-brain ကို ကာကွယ်သည်။

- MementoHash တူညီသော လမ်းကြောင်းရွေးချယ်မှု：

  [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) ဖြင့် shard များကို node များထဲတွင် even map လုပ်ပြီး，heavy virtual node ring ကို မလို。

  node add/remove လုပ်သည့်အခါ သက်ခံရသော data တစ်အပိုင်းငယ်လုံးသာ migrate လုပ်ပြီး，scaling ကြောင့် cluster တစ်ခုလုံး၏ data ကို အပြည့်အစွာ ပြောင်းရွှေ့ရသည့် အခြေအနေကို ကာကွယ်သည်。

## Local directory နှင့် Linux raw disk direct write

development နှင့် lightweight deployment တွင် local directory တွင် direct read/write လုပ်နိုင်ပြီး，out-of-the-box。

Linux production cluster တွင် raw disk ကို direct manage လုပ်ပြီး，filesystem ကို မပေါ်ဘဲ overhead လျှော့ချနိုင်သည်။

## နောက်တစ်ဆင့်

- [Relational DB layer](./db.md): object storage ပေါ်တွင် ဆောက်ထားသော distributed key-value engine၊ two-level cache နှင့် PostgreSQL-compatible implementation ကို သိရှိရန်။
- [Object storage provisioning and deployment](../storage/provision.md): storage pool နှင့် access key configure လုပ်ရန်။
- [Read/write and client integration](../storage/usage.md): AWS CLI နှင့် SDK ဖြင့် object read/write လုပ်ရန်။
- [Online scaling and operations](../storage/ops.md): pre-check၊ new pool mount၊ weight-based traffic steering နှင့် old pool drain။
- [Config file reference](../deploy/config.md): `obj.nt` နှင့် `s3.nt` ၏ full config items ရှင်းလင်းချက် ကြည့်ရှုရန်။
