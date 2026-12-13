# AnyDB ကွန်တိန်နာအိုင်မေ့ခ်် တည်ဆောက်ခြင်းနှင့် အများသုံးကွန်ရက်ပေါ်တင်ခြင်း

AnyDB အတွက် များစွာသော architecture များအတွက် ကွန်တိန်နာအိုင်မေ့ခ််သတ်မှတ်ချက်များ၊ အခြေခံဝန်ဆောင်မှုချိန်ညှိမှုများနှင့် အလိုအလျောက်စနစ်ဖြင့် ဖွဲ့စည်းတင်ပို့ရေးကိရိယာများကို ပံ့ပိုးပေးသည်။

အိုင်မေ့ခ််သည် အလွန်ရိုးရှင်းသော ဒိုင်းနမစ်လည်ပတ်မှုအခြေခံပေါ်တွင် ထုပ်ပိုးထားပြီး အရွယ်အစားကို လျှော့ချထားသည့်တိုင် ပြင်ပတိုးချဲ့မော်ဂျူးများကို ဒိုင်းနမစ်ဖြင့် တင်ဆက်နိုင်စွမ်းကို ဆက်လက်ထိန်းသိမ်းထားသည်။ ဖွင့်သုံးလိုက်ချင်းဖြင့် ဖြန့်ဝေထားသော key-value သိုလှောင်ရေးကလစ်တာများနှင့် ချိတ်ဆက်နိုင်ပြီး ကိုက်ညီသော ပရိုတိုကောဝန်ဆောင်မှုများကို ပေးနိုင်သည်။

## Directory structure အကျဉ်းချုပ်

- `.dockerignore`：တည်ဆောက်ရေး context whitelist ဖြစ်ပြီး ဖြတ်ကျော်ဖွဲ့စည်းထားသော ထုတ်ကုန်များနှင့် ပုံမှန်ချိန်ညှိမှုဒိုင်းရိုက်တရီများကိုသာ ခွင့်ပြုသည်
- `Dockerfile`：cross-architecture output packaging အတွက် lightweight runtime image definition
- `Dockerfile.source`：cross-compiler မရှိသော environment တွင် သီးသန်း multi-stage source build definition
- `dist.js`：Bun အခြေခံထားသော များစွာသော architecture များအတွက် ဖွဲ့စည်းခြင်း၊ အများသုံးကွန်ရက်သိုလှောင်ရုံသို့ တင်ပို့ခြင်းနှင့် အကျဉ်းချုပ်စာမျက်နှာ မျှော်စင်ခြင်း စက်ပရိုဂရမ်
- `conf/anydb.nt`：အိုင်မေ့ခ််ထဲသို့ ထည့်သွင်းထားသော ပုံမှန်ဝန်ဆောင်မှုဘက်ခြမ်း ချိန်ညှိမှုစံပြဖိုင်

## ကွန်တိန်နာကလစ်တာကို အမြန်တင်လည်ပတ်ခြင်း

နေ့စဉ်အသုံးပြုမှု၊ ပြသမှုအစီအစဉ်နှင့် စီမံခန့်ခွဲမှုကွန်ဆိုင်းလ်ပါဝင်သော ကိုယ်ပိုင်စက်တစ်ခုတည်းဖြင့် ဖွံ့ဖြိုးရေးပတ်ဝန်းကျင်တို့ကို သီးခြားအောက်သိုလှောင်ရုံများအဖြစ် ခွဲထုတ်ထားသဖြင့် ယင်း deploy သိုလှောင်ရုံကို တိုက်ရိုက် clone လုပ်၍ တင်လည်ပတ်နိုင်သည်：

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# ပေါ့ပါးသော ပြသမှုကလစ်တာကို တင်လည်ပတ်ခြင်း（./data/pd နှင့် ./data/tikv တို့ကို အလိုအလျောက် mount လုပ်သည်）
mkdir -p data/pd data/tikv
docker compose up -d

# သို့မဟုတ် အတွင်းပိုင်းကွန်ဆိုင်းလ်ပါဝင်သော ပြည့်စုံသည့် ကိုယ်ပိုင်စက်ပတ်ဝန်းကျင်ကို တစ်ချက်နှိပ် ဖွံ့ဖြိုးစမ်းသပ်ရေးစက်ပရိုဂရမ်ဖြင့် တင်လည်ပတ်ခြင်း
cd dev && ./up.js
```

GitHub သို့ ဝင်ရောက်မရနိုင်ပါက AtomGit လိပ်စာဖြင့် clone လုပ်နိုင်သည်：`https://atomgit.com/anydb/docker.git`။ ဒိုင်းရိုက်တရီနှင့် ရွေးချယ်စရာများအကြောင်း အသေးစိတ်ရှင်းလင်းချက်များကို [ကွန်တိန်နာ deploy သိုလှောင်ရုံ](https://github.com/anydb-run/docker) တွင် ကြည့်ရှုနိုင်သည်။

## Image selection နှင့် build strategy

- လည်ပတ်မှုအခြေခံအဖြစ် [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) ၏ အာဏာမပေးသော ဗားရှင်းကို အသုံးပြုထားပြီး အနည်းဆုံး လည်ပတ်မှုဒိုင်းနမစ်လိုင်းဘရီများနှင့် ယုံကြည်စိတ်ချရမှုစာချုပ်များကိုသာ ထိန်းသိမ်းထားသည်။ အမိန့်ရှင်းပြသည့် interpreter နှင့် package manager တို့ကို ဖယ်ရှားထားသော်လည်း ပြင်ပတိုးချဲ့မော်ဂျူးများကို ဒိုင်းနမစ်ဖြင့် တင်ဆက်နိုင်စွမ်းကိုမူ ဆက်လက်ထိန်းသိမ်းထားသည်
- Compile လုပ်ချိန်တွင် full link-time optimization၊ single compile unit၊ direct abort exception strategy နှင့် symbol stripping များကို enable လုပ်ပြီး၊ host machine ပေါ်တွင် cross-compile ဖြင့် dual-architecture executable များကို ထုတ်ပြီး base image တွင် တိုက်ရိုက် install လုပ်ထားသည်
- Processor instruction baseline အနေဖြင့် desktop နှင့် server platforms တွင် AVX2 နှင့် AES instruction sets များကို support လုပ်ရပြီး၊ embedded နှင့် high-density server platforms တွင် extended encryption နှင့် vector instruction sets များကို support လုပ်ရသည်

## Compile နှင့် public ထုတ်လွှင့်ခြင်း

### Environment requirements

- Publishing script ကို run လုပ်ရန်အတွက် လိုအပ်သော Bun runtime
- Toolchain configuration တွင် specified version ရှိသော nightly Rust compiler နှင့် standard library source components များ
- Cross-architecture cross-compilation အတွက် သုံးသော Zig နှင့် wrapper builder
- Target public image repository authentication login ပြီးသွားသော container engine environment

### တစ်ခါသင်္ချါး ထုတ်လွှင့်စီမံကိန်း

အိုင်မေ့ခ််ထုပ်ပိုးရေးဒိုင်းရိုက်တရီသို့ ဝင်ရောက်ပြီးနောက် လိုအပ်သလို ကြိုတင်ကြည့်ရှုခြင်း၊ တရားဝင်အများသုံးကွန်ရက်သို့ တင်ပို့ခြင်း၊ အကျဉ်းချုပ်စာမျက်နှာကိုသာ အပ်ဒိတ်လုပ်ခြင်း သို့မဟုတ် ကိုယ်ပိုင်စနစ်တစ်မျိုးတည်းအတွက် စစ်ဆေးခြင်းတို့ကို ဆောင်ရွက်နိုင်သည်：

```bash
cd anydb/docker/anydb

# Recognized context၊ repository name၊ version number နှင့် execute လုပ်ရန် pending command sequence များကို preview လုပ်ပါ
./dist.js --dry-run

# ဖြတ်ကျော်ဖွဲ့စည်းထားသော architecture နှစ်မျိုးလုံး၏ ထုတ်ကုန်များကို ဖွဲ့စည်းကာ mixed manifest အိုင်မေ့ခ််တစ်ခု ပြုလုပ်ပြီး အများသုံးကွန်ရက်သိုလှောင်ရုံသို့ တင်ပို့ကာ အင်္ဂလိပ်ဘာသာ အကျဉ်းချုပ်စာမျက်နှာကိုလည်း မျှော်စင်ခြင်း
./dist.js

# သိုလှောင်ရုံ၏ အင်္ဂလိပ်ဘာသာ အကျဉ်းချုပ်စာမျက်နှာကိုသာ Docker Hub သို့ မျှော်စင်အပ်ဒိတ်လုပ်ပြီး အိုင်မေ့ခ််ဖွဲ့စည်းခြင်းနှင့် တင်ပို့ခြင်းတို့ကို မစတင်ပေ
./dist.js --readme-only

# Local-only current architecture image ကို build လုပ်ပြီး verify လုပ်ရန်၊ public မှာ push မလုပ်ပါ
./dist.js --no-push --platforms linux/arm64
```

Common script options များ၏ အဓိပ္ပာယ်ဖော်ပြချက်：

- `--image`：Target image repository name ကို override လုပ်သည်၊ pass မလုပ်ပါက environment variable သို့မဟုတ် current logged-in account ၏ default repository ကို ဖတ်သည်
- `--tag`：Specified publishing အတွက် image tag များကို add လုပ်သည်၊ default အနေဖြင့် version tag၊ version + commit digest tag နှင့် latest tag များကို တစ်ပြိုင်နက် ထုတ်လွှင့်သည်
- `--platforms`：Target build platform list ကို override လုပ်သည်၊ default အနေဖြင့် common personal computer နှင့် cloud server processor architectures များကို ပါဝင်သည်
- `--glibc`：Target base library minimum compatibility version suffix ကို override လုပ်သည်
- `--context`：Container engine context name ကို explicitly specify လုပ်သည်၊ pass မလုပ်ပါက live node များကို automatically detect လုပ်သည်
- `--builder`：Multi-architecture builder instance name ကို override လုပ်သည်
- `--skip-build`：Compiler build step ကို skip လုပ်ပြီး local target directory အတွင်း သိမ်းထားပြီးသော release output များကို reuse လုပ်ကာ ပြန် packaging လုပ်သည်
- `--no-push`：Public push action ကို disable လုပ်ပြီး single-platform build အခါ local image library တွင် တိုက်ရိုက် install လုပ်သည်
- `--readme`：Docker Hub သိုလှောင်ရုံ၏ အကျဉ်းချုပ်စာမျက်နှာကို အပ်ဒိတ်လုပ်ရန် အသုံးပြုမည့် စာတမ်းလမ်းကြောင်းကို ရှင်းလင်းသတ်မှတ်ခြင်း（ပုံမှန်အားဖြင့် deploy သိုလှောင်ရုံ၏ root စာတမ်းကို ဦးစားပေးအသုံးပြုပြီး အရွယ်အစားကန့်သတ်ချက်ကျော်လွန်ပါက အတွင်းပိုင်းရှိ အင်္ဂလိပ်ဘာသာသက်သက် မူလစာတမ်းသို့ ပြန်လည်သုံးသည်）
- `--readme-only`：Docker Hub သိုလှောင်ရုံ၏ အကျဉ်းချုပ်စာမျက်နှာကိုသာ မျှော်စင်အပ်ဒိတ်လုပ်ပြီး ဖွဲ့စည်းခြင်းနှင့် အိုင်မေ့ခ််တင်ပို့ခြင်းတို့ကို ဖြတ်သန်းခြင်း
- `--no-readme`：အိုင်မေ့ခ််ကို တင်ပို့ပြီးနောက် Docker Hub သိုလှောင်ရုံ၏ အကျဉ်းချုပ်စာမျက်နှာ မျှော်စင်ခြင်းကို ဖြတ်သန်းခြင်း
- `--dry-run`：Parse results နှင့် command plan များကို print လုပ်ခြင်းသာ၊ actual compilation သို့မဟုတ် image push များကို trigger မလုပ်ပါ

### သီးသန့် source code multi-stage build

ဖြတ်ကျော်ဖွဲ့စည်းရေး compiler များ ကြိုတင်တပ်ဆင်ထားခြင်းမရှိသော အဆက်မပြတ်ပေါင်းစပ်မှု (CI) ပတ်ဝန်းကျင်များတွင် အဓိကကုဒ်လုပ်ငန်းဧရိယာ၏ root ဒိုင်းရိုက်တရီ၌ စံ multi-stage description ဖိုင်ကို လည်ပတ်ခြင်းဖြင့် ထုပ်ပိုးတင်ပို့မှုကို ပြီးစီးနိုင်သည်：

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
