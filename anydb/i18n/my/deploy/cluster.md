# ပရော်ဖှေးရှင်း ကလပ်စတာ

တစ်လုံးတည်းစက်လုံးမှ ပရော်ဖှေးရှင်း ကလပ်စတာသို့ ရွှေ့လျော့ရာတွင် မှိုရိတ် ပြောင်းလဲခြင်း သို့မဟုတ် ပြင်ပ ညှိနှိပ်အစိတ်အပိုင်း ထည့်သွင်းစရာ မလိုပါ။

ဟိုစ့်တစ်ခုချင်းစီအတွက် [NestedText](https://nestedtext.org/) ချိန်ညှိချက်ဖိုင်လောက်တစ်ခု ပြင်ဆင်ပြီး `/etc/anydb` တွင် ထားရှိသည့်အခါ သုံးလုံးတူညီသော အမြင့်ရေပန်းစွမ်း ကလပ်စတာကို လွှာဆင်နိုင်သလို၊ လုပ်ဆောင်ချက်အလိုက် သိမ်းဆည်းခြင်း–တွက်ချက်ခြင်း ခွဲခြားဖွဲ့စည်းပုံသို့ ပိုမိုခွဲဝေနိုင်ပါသည်။

ပရော်ဖှေးရှင်းပတ်ဝန်းကျင်တွင် တပ်ဆင်နည်းနှစ်ကြောင်းကို တစ်ပြိုင်နက် ပံ့ပိုးထားသည် - GitHub Releases မှ Linux binary ဖိုင်ကို ခေါ်ယူပြီး systemd ဖြင့် စီမာန်ကိုင်တွယ်ခြင်း၊ သို့မဟုတ် တရားဝင် Docker မှိုရိတ်ဖြင့် container မောင်းတင်ခြင်း။

## Binary တပ်ဆင်ခြင်း (ပရော်ဖှေးရှင်း bare-metal အတွက် အကြံပြုသည်)

အောက်ပါနမူနာတွင် GitHub Releases မှ သင့်တော်သော architecture အတွက် compressed ဖိုင်ကို ခေါ်ယူပြီး SHA-256 digest ကို စစ်ဆေးပါ။ `VERSION` ကို target release version (ဥပမာ `v0.1.0`) ဖြင့် အစားထိုးရန်၊ `ARCH` ကို `x86_64` သို့မဟုတ် `aarch64` ဖြင့် အစားထိုးရန် -

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

compressed ဖိုင်ကို `anydb/` ခဲဖိုင်လောက်ထဲသို့ အတူတူ extract လုပ်ပြီး လက်ရှိ working directory ကို မပျက်စေရန်။ အတွင်းပိုင်း ဖွဲ့စည်းပုံမှာ -

- `anydb/anydbd` - server-side အဓိ program
- `anydb/anydb` - command-line client နှင့် operations tool
- `anydb/conf/` - မူလတစ်လုံးတည်းစက်လုံး ချိန်ညှိချက်ဖိုင်လောက် (`node.nt`၊ `obj.nt`၊ `pg.nt`၊ `s3.nt` ပါဝင်)
- `anydb/anydb.service` - systemd ဆာဗစ် unit template
- `anydb/LICENSE` - open-source လိုင်စင်

binary၊ ချိန်ညှိချက်ဖိုင်လောက်နှင့် systemd service unit ကို system path တွင် တပ်ဆင်ပြီး data directory ကို ဖွဲ့စည်းပါ -

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

ထုတ်လုပ်မှုပတ်ဝန်းကျင်တွင် `/etc/default/anydb` သို့မဟုတ် systemd override ဖိုင် (`sudo systemctl edit anydb`) ဖြင့် `ANYDB_POSTGRESQL_PASSWORD` ကို သတ်မှတ်ပြီး မှုခွက်ကို unit ဖိုင်ထဲသို့ hardcode မပြုပါ။ Root tenant `adb1` management token ကို ပထမဆုံး deployment ပြီးနောက် `anydb init` မှတစ်ဆင့် ရယူပါ။

ချိန်ညှိချက်ဖိုင်တစ်ခုစီ၏ field အဓိပ္ပာယ်နှင့် မူလတန်ဖိုးများကို [ချိန်ညှိချက်ဖိုင်အကိုးအကား](./config.md) တွင် ကြည့်ရှုပါ။

## Port နှင့် network ချဲ့ချပ်ရေး

ပြင်ပဖွင့်ထားသော port များ (`5432`၊ `9000`၊ `9187`) အပြင် node ကြား QUIC ဆက်သွယ်မှုသည် `peer_listen` မှစတင်သော ဆက်တိုက် UDP port သုံးခု (မူလတန်ဖိုး `9200` မှ `9202`) ကို လွှာကိုင်သည်။

deployment ပြီးမီ ကလပ်စတာ internal firewall တွင် UDP port တစ်စုလုံးကို ဖွင့်လှောင်ပေးပါ။

`admin_listen` သည် health check၊ monitoring metrics နှင့် management interface ကို ပံ့ပေးသည်။ ပရော်ဖှေးရှင်းပတ်ဝန်းကျင်တွင် internal address သို့မဟုတ် localhost address တွင် ချိတ်ဆက်ပြီး public network သို့ တိုက်ရိုက်ပေါ်လွင်ခြင်းကို ကင်းရှင်းပါ။

## Scenario ၁ - သုံးလုံးတူညီသော အမြင့်ရေပန်းစွမ်း ကလပ်စတာ

internal network တွင် ဟိုစ့်သုံးခုကို `10.0.0.1` (node 1)၊ `10.0.0.2` (node 2)၊ `10.0.0.3` (node 3) အဖြစ် သတ်မှတ်ပြီး replica သုံးခုသော witnessing consensus နှင့် `2+1` erasure coding object pool ကို ဖွဲ့စည်းကာ node တစ်ခု လက်ကွင်းကျသည့်အခါ data ဆုံးရှုံးခြင်းနှင့် service ပျက်တက်မှုကို ခံနိုင်ရည်ရှိစေသည်။

node 1 တွင် ချိန်ညှိချက်ဖိုင်လောက် `./conf` ကို ဖွဲ့စည်းပြီး အောက်ပါဖိုင်လေးခုကို မှတ်တမ်းတင်ပါ -

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 10.0.0.1:9187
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

node 2 နှင့် node 3 တွင် တူညီသော directory ကို သုံးပြီး `node.nt` ထဲမှ `node_id`၊ `admin_listen` နှင့် `peer_listen` တို့ကို node 2 အတွက် (`2`၊ `10.0.0.2:9187`၊ `10.0.0.2:9200`) နှင့် node 3 အတွက် (`3`၊ `10.0.0.3:9187`၊ `10.0.0.3:9200`) သို့ အလိုက်လိုက် ပြောင်းလဲပါ။

ဟိုစ့်သုံးခုကို အောက်ပါနည်းထဲမှ တစ်နည်းဖြင့် service မောင်းတင်ပါ။

နည်း (A) - bare-metal systemd မောင်းတင်ခြင်း

ချိန်ညှိချက်များကို `/etc/anydb` သို့ copy ပြီး `/etc/default/anydb` တွင် database မှုခွက် မှတ်တမ်းတင်ကာ မောင်းတင်ပါ -

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

foreground တွင် တိုက်ရိုက် မောင်းတင် command ကို စမ်းသပ်ကြည့်ရှုနိုင်ပါသည် -

```sh
anydbd --conf-dir /etc/anydb
```

နည်း (B) - Docker container မောင်းတင်ခြင်း

ဟိုစ့်သုံးခုတွင် local ချိန်ညှိချက်နှင့် data directory များကို mount ပြီး host network mode ဖြင့် container ကို မောင်းတင်ပါ -

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

node သုံးခုလုံး မောင်းတင်ပြီးနောက် node readiness status နှင့် witnessing consensus status ကို စစ်ဆေးပါ -

ပထမဦး node response ထဲမှ one-time root tenant `adb1` token ဖြင့် management credential ကို ရယူပြီး၊ ထို့နောက် အောက်ပါ management interface query များကို လှုပ်ရှားပါ။

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

ထိုအခါ node မှာမည်သည့် `5432` သို့မဟုတ် `9000` port သို့ data ကို မှတ်တမ်းတင်လျှင် sharding routing နှင့် object layer မှတစ်ဆင့် cross-node persistence ကို အလိုအလျောက် ပြီးစေသည်။ လုပ်ငန်းဘက်တွင် frontend တွင် L4 load balancer များ တပ်ဆင်ခြင်းဖြင့် ပြင်ပကို တစ်ခုတည်းသော entry point ကို ပံ့ပေးနိုင်ပါသည်။

## Scenario ၂ - လုပ်ဆောင်ချက်အလိုက် သိမ်းဆည်းခြင်း–တွက်ချက်ခြင်း ခွဲခြား ကလပ်စတာသို့ ခွဲဝေခြင်း

လုပ်ငန်း throughput ပိုမိုတိုးတက်လာပါက stateful storage နှင့် stateless compute entry point ကို ခွဲဝေ deployment လုပ်နိုင်ပြီး တစ်ခုချင်းစီကို မူနာတိုးလျှော့ ချဲ့ချုံ့နိုင်ပါသည်။

- မူလမရှိသော (stateless) protocol gateway (ဥပမာ node 4 `10.0.0.4`) -

  `node.nt` တွင် local storage နှင့် consensus ကို ပိတ်ထားပြီး backend ကလပ်စတာသို့ ဦးတည်သော routing list တစ်ခုတည်း ထားရှိကာ ချိန်ညှိချက်ဖိုင်လောက်တွင် `pg.nt` သို့မဟုတ် `s3.nt` တစ်ခုတည်း ထားရှိပါ။

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 10.0.0.4:9187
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

- မူလမရှိသော (stateless) async compaction node -

  အစျေးနည်းသော စက်ပစ္စည်းများတွင် `compact.nt` ကို ချိန်ညှိပြီး `anydbd --roles compact` ကို လှုပ်ရှားခြင်း သို့မဟုတ် independent daemon `anydb-compactd` ကို သုံးပါ။

  LSM merge နှင့် garbage collection ကို online query node မှ ထုတ်ချေပါ။

- Data center ကြား two-way TLS အခိုင်အမာပြုခြင်း -

  node များ public network ကြား ဆက်သွယ်သည့်အခါ `node.nt` ရှိ `tls` section တွင် `peer_ca_cert`၊ `peer_cert` နှင့် `peer_key` တို့ကို အပြည့်အစုံ ချိန်ညှိပြီး node ကြား QUIC two-way authentication နှင့် encryption ကို ဖွင့်လှောင်ရမည်။

- Linux bare NVMe direct write -

  ထုတ်လုပ်မှု storage node များတွင် `obj.nt` ရှိ `nvme_li` တွင် bare block device path ကို ကြေညာနိုင်ပါသည်။

  ပထမဆုံး blank bare disk ကို initialize လုပ်သည့်အခါ `--roles obj --init-raw-cluster <32-digit hex cluster ID> --init-raw-device <major:minor:bytes>` ဖြင့် device identity ကို တိုက်ရိုက်အတည်ပြုရမည်၊ system disk ကို အမှားဖြင့် ဖေါက်ခြင်းကို ကင်းရှင်းရန်။

## နောက်တစ်အဆင့်

- [Initialize နှင့် credential စီမာန်ကိုင်တွယ်ခြင်း](./init.md) - ကလပ်စတာ node များတွင် `admin_uds` နှင့် `anydb init` မှတစ်ဆင့် engine အားလုံးကို တစ်ပြုစုံ initialize လုပ်ပါ။
- [PostgreSQL ဖွင့်လှောင်ခြင်းနှင့် permission](../pg/provision.md) - database ချိတ်ဆက်ခြင်း၊ multi-organization resource စီမာန်ကိုင်တွယ်ခြင်း၊ built-in extension များ သုံးစွဲခြင်းနှင့် usage query လုပ်ခြင်း။
- [Object storage ဖွင့်လှောင်ခြင်းနှင့် deployment](../storage/provision.md) - access key ရယူခြင်းနှင့် AWS CLI သို့မဟုတ် SDK မှတစ်ဆင့် object များကို ဖတ်/ရေးခြင်း။
- [Object storage online scale-out နှင့် operations](../storage/ops.md) - pre-check၊ hot scale-out၊ weighted traffic rerouting နှင့် graceful drain။
- [Function runtime ဖွင့်လှောင်ခြင်းနှင့် deployment](../fn/provision.md) - function များ deployment လုပ်ခြင်း၊ secret များ စီမာန်ကိုင်တွယ်ခြင်းနှင့် trigger များ ချိန်ညှိခြင်း။
- [Config file အကိုးအကား](./config.md) - `.nt` config file များနှင့် environment variable များ၏ အပြည့်အစုံ လမ်းညွှန်ကို ကြည့်ရှုပါ။
- [ဖွဲ့စည်းပုံ အကျဉ်းချုပ်](../arch/overview.md)：အဆင့်ဆင့် ဒီဇိုင်း၊ Multi-tenant စီမံခန့်ခွဲမှု နှင့် အဆင့်တစ်လျှောက် ပေါင်းစပ်ပုံကို လေ့လာရန် (အသေးစိတ် [Object Storage အဆင့်](../arch/storage.md) နှင့် [Relational Database အဆင့်](../arch/db.md) ကို ကြည့်ပါ)။
