# ඔන්ලයින් ක්ලස්ටරය

si:එක් මැෂින් පද්ධතියකින් ඔන්ලයින් ක්ලස්ටරයක් වෙත පරිවර්තනය කිරීමට ඉමේජ් මාරු කිරීමක් හෝ බාහිර සම්බන්ධීකරණ අංග හඳුන්වා දීමක් අවශ්‍ය නැහැ.

සෑම සත්කාරකයකටම [NestedText](https://nestedtext.org/) වින්‍යාස ඩිරෙක්ටරියක් සකසා `/etc/anydb` තුළ තැබීමෙන්ම, නෝඩ් තුනක සමමිතික ඉහළ පවතිනභාවය සහිත ක්ලස්ටරයක් ස්ථාපනය කළ හැකිය; නැතහොත් භූමිකා අනුව ගබඩා-ගණනය වෙන් කළ වාස්තුවිද්‍යාවක් බවට වැඩිදුරටත් වෙන් කළ හැකිය.

ඔන්ලයින් පරිසරය ස්ථාපන ක්‍රම දෙකකටම සහාය දක්වයි: GitHub Releases හරහා Linux බයිනරි පැකේජයක් බාගෙන systemd වෙත කළමනාකරණය පැවරීම, නැතහොත් නිල Docker ඉමේජය භාවිතයෙන් සෘජුවම කන්ටේනරයක් ධාවනය කිරීම.

## බයිනරිය ස්ථාපනය (ඔන්ලයින් බේර්-මෙටල් සඳහා නිර්දේශිතයි)

පහත උදාහරණය GitHub Releases වෙතින් අදාළ ආකෘතියේ සංකෝචන පැකේජය බාගෙන SHA-256 සාරාංශය තහවුරු කරයි. `VERSION` ඉලක්ක නිකුත් කිරීමේ අනුවාදය (උදාහරණයක් ලෙස `v0.1.0`) ලෙසද, `ARCH` `x86_64` හෝ `aarch64` ලෙසද ප්‍රතිස්ථාපනය කරන්න:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

සංකෝචන පැකේජය ඒකාකාරීව `anydb/` උප ඩිරෙක්ටරියට විස්තාරණය කරන්න; එමගින් වත්මන් වැඩ කරන ඩිරෙක්ටරිය දූෂණය වීම වළක්වයි. අභ්‍යන්තර ව්‍යුහය පහත පරිදිය:

- `anydb/anydbd`: සේවාදායක ප්‍රධාන වැඩසටහන
- `anydb/anydb`: විධාන පේළි සේවාදායකය සහ මෙහෙයුම්-නඩත්තු මෙවලම්
- `anydb/conf/`: පෙරනිමි තනි-යන්ත්‍ර වින්‍යාස ඩිරෙක්ටරිය (`node.nt`, `obj.nt`, `pg.nt`, `s3.nt` ඇතුළත්ව)
- `anydb/anydb.service`: systemd සේවා ඒකක අච්චුව
- `anydb/LICENSE`: විවෘත මූලාශ්‍ර බලපත්‍රය

බයිනරිය, වින්‍යාස ඩිරෙක්ටරිය සහ systemd සේවා ඒකකය පද්ධති මාර්ගයට ස්ථාපනය කර දත්ත ඩිරෙක්ටරියක් සාදන්න:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

නිෂ්පාදන පරිසරයේදී `/etc/default/anydb` හෝ systemd ආවරණ ගොනුවක් (`sudo systemctl edit anydb`) හරහා `ANYDB_POSTGRESQL_PASSWORD` සකසන්න; එමගින් මුරපදය ඒකක ගොනුවට සෘජුව ලියා තැබීම වළක්වයි. මූලික කුලී ගැනුම්කරු `adb1` හි කළමනාකරණ ටෝකනය පළමු ස්ථාපනයෙන් පසු `anydb init` හරහා ලබාගන්න.

එක් එක් වින්‍යාස ගොනුවේ ක්ෂේත්‍ර අර්ථය සහ පෙරනිමි අගයන් සඳහා [වින්‍යාස ගොනු යොමුව](./config.md) බලන්න.

## වරාය සහ ජාල සැලසුම

බාහිර වරායන් (`5432`, `9000`, `9187`) හැර, නෝඩ් අතර QUIC සන්නිවේදනය `peer_listen` සිට අඛණ්ඩ UDP වරාය තුනක් (පෙරනිමියෙන් `9200` සිට `9202` දක්වා) භාවිත කරයි.

ස්ථාපනයට පෙර ක්ලස්ටරයේ අභ්‍යන්තර ජාල ෆයර්වෝලය මගින් මෙම UDP වරාය කාණ්ඩය විවෘත කරන්න.

`admin_listen` සෞඛ්‍ය පරීක්ෂාව, අධීක්ෂණ මිනුම් සහ කළමනාකරණ අතුරුමුහුණත් සපයයි. ඔන්ලයින් පරිසරයේදී එය අභ්‍යන්තර ජාල හෝ ප්‍රාදේශීය ලිපිනයකට බැඳ තබන්න; සෘජුවම පොදු ජාලයට නිරාවරණය නොකරන්න.

## අවස්ථාව එක: නෝඩ් තුනක සමමිතික ඉහළ පවතිනභාවය සහිත ක්ලස්ටරය

අභ්‍යන්තර ජාල සත්කාරක තුනක් පිළිවෙළින් `10.0.0.1` (නෝඩ් 1), `10.0.0.2` (නෝඩ් 2), `10.0.0.3` (නෝඩ් 3) ලෙස උපකල්පනය කරමු. ඒවා එක්ව ත්‍රි-ප්‍රතිකාර සාක්ෂි සම්මුතියක් සහ `2+1` දෝෂ-නිවැරදි කේත වස්තු තටාකයක් සාදන අතර, එක නෝඩ් එකක් බිඳ වැටීමකදී දත්ත නැති නොවී සහ සේවාව නවතා නොදමා ඉවසයි.

නෝඩ් 1 මත `./conf` වින්‍යාස ඩිරෙක්ටරිය සාදා පහත ගොනු හතර ලියන්න:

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

නෝඩ් 2 සහ නෝඩ් 3 මතද එම ඩිරෙක්ටරියම භාවිත කර, `node.nt` හි `node_id`, `admin_listen` සහ `peer_listen` පිළිවෙළින් නෝඩ් 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) සහ නෝඩ් 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`) ලෙස පමණක් වෙනස් කරන්න.

සත්කාරක තුන පහත ඕනෑම ක්‍රමයකින් සේවාව ආරම්භ කරන්න.

ක්‍රමය A: බේර්-මෙටල් systemd ආරම්භ කිරීම

වින්‍යාසය `/etc/anydb` වෙත උපිලිපිවී, `/etc/default/anydb` හි දත්ත මාතෘකා මුරපදය ලියූ පසු ආරම්භ කරන්න:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

ඉදිරිතලයේ (foreground) ආරම්භ වින්

```sh
anydbd --conf-dir /etc/anydb
```

ක්‍රමය B: Docker කන්ටේනර් ආරම්භ කිරීම

හෝස්ට් තුනේ ස්ථානීය වින්‍යාසය සහ දත්ත නාමාවලි mount කර, host network mode එකෙන් කන්ටේනර් ආරම්භ කරන්න:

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

නෝඩ් තුනම ආරම්භ වූ පසු, node readiness තත්ත්වය සහ witness consensus තත්ත්වය තහවුරු කරන්න:

පළමුව node response හි one-time root tenant `adb1` token එකෙන් admin credentials ලබාගෙන, පසුව පහත admin API query execute කරන්න.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

මෙම අවස්ථාවේ ඕනෑම node එකක `5432` හෝ `9000` port එකට දත්ත ලිවීම, shard routing සහ object layer හරහා ස්වයංක්‍රීයව cross-node persistence සිදුකරයි; business side එකේ frontend එකට සාමාන්‍ය L4 load balancer එකක් සම්බන්ධ කිරීමෙන් ඒකාබද්ධ entry point එකක් බාහිරට ලබාදිය හැක.

## අවස්ථාව 2: role අනුව storage-compute වෙන් කළ cluster එකකට බෙදීම

ව්‍යාපාරික throughput තවදුරටත් වැඩි වන විට, stateful storage සහ stateless compute entry එක වෙන වෙනම deploy කර, එක් එක් layer එක ස්වාධීනව scale කළ හැක.

- ස්වාධීන stateless protocol gateway (උදා: node 4 `10.0.0.4`):

  `node.nt` තුළ local storage සහ consensus අක්‍රීය කර, backend cluster වෙත යන routing list පමණක් තබන්න, සහ config directory එකේ `pg.nt` හෝ `s3.nt` පමණක් තබන්න.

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

- ස්වාධීන async compaction node:

  අඩු වියදම් machine එකක `compact.nt` configure කර, `anydbd --roles compact` හෝ standalone daemon `anydb-compactd` ධාවනය කරන්න.

  LSM merge සහ garbage collection online query node වලින් ඉවත් කරන්න.

- දත්ත මධ්‍ය අතර ද්වි-දිශා TLS ශක්තිමත් කිරීම:

  Node වල් public network හරහා සන්නිවේදනය කරන විට, `node.nt` හි `tls` section එකේ සම්පූර්ණ `peer_ca_cert`, `peer_cert` සහ `peer_key` configure කර, node අතර QUIC mutual authentication සහ encryption සක්‍රීය කළ යුතුය.

- Linux raw NVMe direct write:

  Production storage node වලට `obj.nt` හි `nvme_li` තුළ raw block device path නිවේදනය කළ හැක.

  හිස් raw disk එකක් පළමු වරට initialize කිරීමේදී, system disk එකට වැරදීමෙන් ලිවීම වළක්වා ගැනීමට, `--roles obj --init-raw-cluster <අක්ෂර 32ක hex cluster හැඳුනුම> --init-raw-device <ප්‍රධාන උපාංග අංකය:අනු උපාංග අංකය:බයිට් ගණන>` හරහා device identity එක පැහැදිලිව අනුමත කළ යුතුය.

## ඊළඟ පියවර

- [ආරම්භ කිරීම සහ credentials කළමනාකරණය](./init.md): cluster node වල `admin_uds` සහ `anydb init` හරහා සම්පූර්ණ engine එකේ ඒකාබද්ධ initialization සම්පූර්ණ කරන්න.
- [PostgreSQL provision සහ අවසර](../pg/provision.md): database වෙත සම්බන්ධ වීම, බහු-සංවිධාන සම්පත් කළමනාකරණය, built-in extensions භාවිතය සහ usage query කිරීම.
- [Object storage provision සහ deployment](../storage/provision.md): access key ලබාගෙන AWS CLI හෝ SDK හරහා object කියවීම/ලිවීම.
- [Object storage online expansion සහ operations](../storage/ops.md): precheck, hot expansion, weight drainage සහ graceful draining.
- [Function runtime provision සහ deployment](../fn/provision.md): function deploy කිරීම, keys කළමනාකරණය සහ triggers configure කිරීම.
- [Config file reference](./config.md): සියලුම `.nt` config files සහ environment variables සඳහා සම්පූර්ණ විස්තර බලන්න.
- [ස්ථාපත්‍ය දළ විශ්ලේෂණය](../arch/overview.md)：ස්තරීකෘත සැලසුම, බහු-කුලීකරු පාලනය සහ එක් එක් ස්තර ඒකාබද්ධ කරන ආකාරය තේරුම් ගන්න（විස්තර සඳහා [වස්තු ගබඩා ස්තරය](../arch/storage.md) සහ [සම්බන්ධතා දත්ත සමුදාය ස්තරය](../arch/db.md) බලන්න）。
