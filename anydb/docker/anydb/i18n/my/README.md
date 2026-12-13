# AnyDB container deployment နှင့် image ထုတ်လွှင့်ခြင်း

AnyDB အတွက် multi-architecture container image များ၊ local demo orchestration cluster နှင့် public ထုတ်လွှင့် tool များကို ဖြက်လျှက်ပေးသည်။

Image များသည် minimal dynamic runtime packaging အပေါ် အခြေခံပြီး compact size နှင့် external extension capability တို့ကို တစ်ပြိုင်နက် ထိန်းသိမ်းကာ၊ install ပြီး ချက်ချင်း TiKV cluster နှင့် connect လုပ်ပြီး PostgreSQL၊ MariaDB နှင့် Valkey protocol services များကို test လုပ်နိုင်သည်။

## Directory structure အကျဉ်းချုပ်

- `.dockerignore`：build context whitelist ဖြစ်ပြီး compile output များနှင့် default config directory များကိုသာ allow လုပ်သည်
- `.env`：demo orchestration တွင်သုံးသော default image tag များနှင့် host machine port mapping environment variable များ
- `Dockerfile`：cross-architecture output packaging အတွက် lightweight runtime image definition
- `Dockerfile.source`：cross-compiler မရှိသော environment တွင် သီးသန်း multi-stage source build definition
- `dist.js`：Bun အခြေခံ cross-architecture compilation နှင့် public repository push script
- `docker-compose.yml`：single-node demo cluster orchestration file၊ persistent data directory များကို explicitly mount လုပ်ထားသည်
- `conf/anydb.nt`：container အတွင်း main service config template၊ default ဖြင့် same network အတွင်း PD node နှင့် connect လုပ်သည်
- `conf/pd.toml`：replica တစ်ခုတည်းသော PD service config
- `conf/tikv.toml`：second-generation interface နှင့် TTL ကို enable လုပ်ထားသော TiKV storage config

## Image selection နှင့် build strategy

- Runtime base image အဖြစ် [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) non-privileged variant ကို သုံးပြီး minimal runtime library များနှင့် certificates များကိုသာ ထားကာ shell interpreter နှင့် package manager များကို ဖယ်ရှားထားသည်၊ size ကို နည်းစေရုံသာမက dynamic loading ဖြင့် external PostgreSQL extension များကို load လုပ်နိုင်စွမ်းကိုလည်း ထိန်းသိမ်းထားသည်
- Compile လုပ်ချိန်တွင် full link-time optimization၊ single compile unit၊ direct abort exception strategy နှင့် symbol stripping များကို enable လုပ်ပြီး၊ host machine ပေါ်တွင် cross-compile ဖြင့် dual-architecture executable များကို ထုတ်ပြီး base image တွင် တိုက်ရိုက် install လုပ်ထားသည်
- Processor instruction baseline အနေဖြင့် desktop နှင့် server platforms တွင် AVX2 နှင့် AES instruction sets များကို support လုပ်ရပြီး၊ embedded နှင့် high-density server platforms တွင် extended encryption နှင့် vector instruction sets များကို support လုပ်ရသည်

## Demo cluster ကို start လုပ်ခြင်း

အောက်ပါ orchestration တွင် metadata scheduling node၊ distributed key-value storage node နှင့် main service များကို တစ်ပြိုင်နက် start လုပ်ပြီး persistent data directory များကို host machine working directory တွင် တိုက်ရိုက် mount လုပ်ထားကာ disk write များကို observe လုပ်ရလွယ်ပြီး container rebuild ပြီးနောက် state များကို preserve လုပ်နိုင်သည်။

1. Host machine persistent mount directory များကို create လုပ်ပြီး cluster ကို background မှာ start လုပ်ပါ：

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Host machine နှင့် container data volume mapping များမှာ အောက်ပါအတိုင်းဖြစ်သည်：

- `./data/pd` ကို scheduling node `/pd-data` တွင် mount လုပ်ထားပြီး cluster topology နှင့် timestamp allocation state များကို persistent မှတ်သားရန် သုံးသည်
- `./data/tikv` ကို storage node `/tikv-data` တွင် mount လုပ်ထားပြီး underlying key-value data နှင့် log data များကို persistent မှတ်သားရန် သုံးသည်

3. Cluster health status နှင့် built-in probe များကို check လုပ်ပါ：

```bash
# Container running status နှင့် health check status များကို ကြည့်ခြင်း
docker compose ps

# Built-in diagnostic tool ကို run လုပ်ပြီး metadata node၊ storage engine နှင့် protocol listener connectivity များကို verify လုပ်ပါ
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Management endpoint health နှင့် liveness probe များကို access လုပ်ပါ
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Protocol listener port များကို connect လုပ်ပြီး read/write test လုပ်ပါ：

```bash
# PostgreSQL protocol port ကို connect လုပ်ပါ
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# MariaDB protocol port ကို connect လုပ်ပါ
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Valkey protocol port ကို connect လုပ်ပါ
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Persistent directory များကို ကြည့်ခြင်း၊ stop နှင့် data reset လုပ်ခြင်း：

```bash
# Host machine mount directory အောက်တွင် persistent data file များကို check လုပ်ပါ
ls -lh data/tikv data/pd

# Container များကို stop လုပ်ပြီး unmount လုပ်ကာ host machine disk data များကို preserve လုပ်ထားပြီး next time ပြန် restore လုပ်နိုင်ရန်
docker compose down

# Brand new cluster initialization လိုပါက local data directory များကို clear လုပ်ပါ
rm -rf data/pd data/tikv
```

Host machine ပေါ်တွင် separately named daemon context ကို enable လုပ်ထားပါက `--context` parameter ကို add လုပ်ပါ သို့မဟုတ် corresponding environment variable ကို export လုပ်ပြီးမှ orchestration command များကို run လုပ်ပါ။

## Compile နှင့် public ထုတ်လွှင့်ခြင်း

### Environment requirements

- Publishing script ကို run လုပ်ရန်အတွက် လိုအပ်သော Bun runtime
- Toolchain configuration တွင် specified version ရှိသော nightly Rust compiler နှင့် standard library source components များ
- Cross-architecture cross-compilation အတွက် သုံးသော Zig နှင့် wrapper builder
- Target public image repository authentication login ပြီးသွားသော container engine environment

### တစ်ခါသင်္ချါး ထုတ်လွှင့်စီမံကိန်း

Container directory တွင် ဝင်ပြီးနောက် preview၊ official public push သို့မဟုတ် local single-architecture verification များကို လိုအပ်ချက်အရ run လုပ်နိုင်သည်：

```bash
cd anydb/docker/anydb

# Recognized context၊ repository name၊ version number နှင့် execute လုပ်ရန် pending command sequence များကို preview လုပ်ပါ
./dist.js --dry-run

# Dual-architecture output များကို cross-compile လုပ်ပြီး mixed manifest image ကို make လုပ်ကာ public repository တွင် push လုပ်ပါ
./dist.js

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
- `--dry-run`：Parse results နှင့် command plan များကို print လုပ်ခြင်းသာ၊ actual compilation သို့မဟုတ် image push များကို trigger မလုပ်ပါ

### သီးသန့် source code multi-stage build

Pre-installed cross-compiler မရှိသော continuous integration environment တွင် code workspace root directory တွင် standard multi-stage definition file ကို run လုပ်ပြီး packaging နှင့် push လုပ်နိုင်သည်：

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
