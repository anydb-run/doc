# የመስመር ላይ ክላስተር

ከአንድ ማሽን ወደ የመስመር ላይ ክላስተር ሲሸጋገሩ፣ አወቀራጭ ማቀዝቀዣን መቀየር ወይም ውጫዊ ኮርዲኔሽን ክፍል መግባት አያስፈልግም።

ለእያንዳንዱ አቀመጫ ያለ [NestedText](https://nestedtext.org/) ማጠራቀሚያ ዶር ዘርፊ በ `/etc/anydb` ውስጥ ማኖረት እንጂ፣ ሶስት-ኖድ ዝርያዊ ባህሪነት ክላስተርን ማቀመጥ ወይም በሪሎል ተከፋፍለው የማከማቻ-ማስፋፊያ ውጥጥ አርክቲተክተር ማዘጋጀት ይቻላል።

የመስመር ላይ ሁኔታ ሁለት ማሳጠሪያ ዘዴዎችን በአንድ ጊዜ ይገባዋል፦ በ GitHub Releases ከተፈጠረ Linux ባይናሪ መጋጭ ተጫኝተው በ systemd ገዢ ሥር፣ ወይም በቀጥታ በሚገደበው Docker አወቀራጭ ኮንቴይነር ማሥፈር።

## ባይናሪ ማሳጠር (የመስመር ላይ ነጭ ማሽን ለአመክሯለህ)

በአብረሱ ከ GitHub Releases ከተፈጠረ ተስማሪ አርክቲተክተር መጫኝ ገባይ ማጫኝና SHA-256 ማጠቃለያን ማረጋገጠ። `VERSION`ን ወደ ግብ ለባለው ማገባለሻ ቁጥር (ለምሳሌ `v0.1.0`)፣ `ARCH`ን ወደ `x86_64` ወይም `aarch64` ቀይር፦

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

መጫኝ ገባይ በአንድነት ወደ `anydb/` ታናሹ ዶር ዘርፊ ሲፈከር፣ የሚፈጠርበት ሥራ ዶር ዘርፊን ከመጥበብ ለመጠበቅ፣ ውስጣዊ መዋቅረ አቀማማጃ እንደሚከተለው ነው፦

- `anydb/anydbd`፦ የሰርቨር ዋና መስፋፊያ
- `anydb/anydb`፦ የትእዛዝ መስኮት ክሊየንት እና የግልጽ ሥራ መሣሪያ
- `anydb/conf/`፦ ዋና ማይጫ አቀማማጃ ዶር ዘርፊ (ዝቶ `node.nt`፣ `obj.nt`፣ `pg.nt`፣ `s3.nt`)
- `anydb/anydb.service`፦ የsystemd አገልግሎት ክፍል ሞዴል
- `anydb/LICENSE`፦ የክፍት ምንጭ ፈቃድ

ባይናሪን፣ ማጠራቀሚያ ዶር ዘርፊን እና የsystemd አገልግሎት ክፍልን ወደ ሥርዓት መንገድ ማሳጠር፣ የመረጃ ዶር ዘርፊንም ማዘጋጀት፦

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

በሥነ ጣበቅ ሁኔታ `ANYDB_POSTGRESQL_PASSWORD`ን በ `/etc/default/anydb` ወይም በsystemd ክፍል ሻሻያ (sudo systemctl edit anydb) በመጠቀም ማስገባት፣ ቃል ምስጠራን በክፍል ፋይል ውስጥ በሚገደበው መንገድ አቅርብ ማለት ነው፤ የራቅ ገዢ `adb1` የአስተዳደር ቶኬንን በመጀመሪያ ማቀመጫ ውስጥ `anydb init`ን በመጠቀም አግኙ።

የእያንዳንዱ ማጠራቀሚያ ፋይል መስክ ትርጉም እና ዋና እሴቶችን በ [ማጠራቀሚያ ፋይል ማጣቀሻ](./config.md) ውስጥ ያውቁ።

## የፖርት እና የሕብረት ፀረጀታ

ከውጫዊ ፖርቶች (`5432`፣ `9000`፣ `9187`) ውጭ፣ ከኖዶች መካከል ያለው QUIC ማውጫ-መጋቢያ ከ `peer_listen` ጀምሮ ሶስት ቀጥሎ የሚከሱ UDP ፖርቶችን ይጠቀማል (ዋና `9200` እስከ `9202`)።

ከማቀመጫ ሁሉም ላይ ክላስተር ውስጣዊ ኔትወርክ ፋዋየርዋል በሚያካትትበት UDP ፖርቶችን ማስገባት አለብዎት።

`admin_listen` የማጣራት ጥርፍ፣ የኮንትሮል መለኪያ እና የአስተዳደር ኢንተርፌይ ይሰጣል፤ በመስመር ላይ ሁኔታ ውስጣዊ ኔትወርክ ወይም አቀመጫ አድራሻ ላይ ማያያዝ፣ በቀጥታ ወደ ቀጥሎ ሕብረት ማጋጠም ማስገባት አይመከራም።

## ሁነታ 1፦ ሶስት-ኖድ ዝርያዊ ባህሪነት ክላስተር

ሶስት ውስጣዊ ኔትወርክ አቀመጫዎች በቀጥታ `10.0.0.1` (ኖድ 1)፣ `10.0.0.2` (ኖድ 2)፣ `10.0.0.3` (ኖድ 3) ቢሆኑ፣ በአንድነት ሶስት-ገባይ ቁልፍ ምስክር ስምምነት እና `2+1` የማስተካከያ ኮድ ኦብጄክት ቦዝን ይፈጥራሉ፣ አንድ ኖድ ከጣ በመሥጠት መረጃን ከማጣት እና አገልግሎትን ከመቋረጥ ይጠብቃሉ።

በኖድ 1 ላይ `./conf` ማጠራቀሚያ ዶር ዘርፊ ፍጠር፣ እነዚህን አራት ፋይሎች ዘግጅ፦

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

በኖድ 2 እና ኖድ 3 ላይ ተመሳሳይ ዶር ዘርፊ በመጠቀም፣ `node.nt` ውስጥ ያለውን `node_id`፣ `admin_listen` እና `peer_listen`ን ለኖድ 2 (`2`፣ `10.0.0.2:9187`፣ `10.0.0.2:9200`) እና ለኖድ 3 (`3`፣ `10.0.0.3:9187`፣ `10.0.0.3:9200`) ቀይር።

ሶስቱ አቀመጫዎችን በሚከተሉት ዘዴዎች ማንኛውንም አገልግሎት አነሱ።

ዘዴ A፦ ነጭ ማሽን systemd መነሻ

ማጠራቀሚያን ወደ `/etc/anydb` ቅጣ፣ በ `/etc/default/anydb` ውስጥ የመረጃ ቤት ቃል ምስጠራን በመጻጻፍ ጀምር፦

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

ሙሉ በሙሉ በማዘጋጁ ሥር ማሳያ ማስገባት ይቻላል፦

```sh
anydbd --conf-dir /etc/anydb
```

ዘዴ B፦ Docker ኮንቴይነር መነሻ

በሶስቱ አቀመጫዎች ላይ በቀጥታ የአካባቢ ማጠራቀሚያ እና የመረጃ ዶር ዘርፊዎችን ለማያያዝ፣ ኮንቴይነሩን በአቀመጫ ኔትወርክ ዞን ላይ አነሱ፦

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

ሶስቱም ኖዶች ከተነሡ በኋላ፣ የኖድ ዝግጁ ሁኔታ እና የምስክር ስምምነት ሁኔታ ይረጋገጹ፦

በመጀመሪያ ከኖድ ግባይ ከተፈጠረ የገባይ-ራቅ `adb1` ቶኬን በመጠቀም የአስተዳደር ማስረጃን አግኙ፣ ከዚያም በሚከተሉት የአስተዳደር ኢንተርፌይ ጥያቄዎችን ያከናወኑ።

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

በዚህ ጊዜ ወደ ማንኛውም ኖድ `5432` ወይም `9000` ፖርት መረጃ ሲጻፍ፣ በሽፋጅ መንገድ እና የኦብጄክት ደረጃ በአቀመጫዎች መካከል ያለ ቀጣይነት ሥርጋጊት በተፈጥሯዊ መንገድ ይጠናወቃል፤ በንግድ ወገን ደግሞ በፊት ላይ ራብዴ-ጥርፍ የፍቃድ ማጠፈጋኛን በማያያዝ ውጫዊ አንድ-መስኮት ግቤት ማቅረብ ይቻላል።

## ሁነታ 2፦ በሪሎል ተከፋፍለው የማከማቻ-ማስፋፊያ ውጥጥ ክላስተር

በንግድ ፍጥነት ሲጨምር፣ በሪሎል ላይ ያለ ማከማቻን ከማይረዳ የሕንፍፈያ ግቤት ለይተው ማቀመጥ፣ እያንዳንዱ ደረጃ በራሱ ላይ ማጠፈጋጋት ወይም ማሳጠር ይቻላል።

- በራሱ ላይ የማይረዳ የፕሮቶኮል ግቤት (ለምሳሌ ኖድ 4 `10.0.0.4`)፦

  በ `node.nt` ውስጥ ዘርፊ ማከማቻን እና ስምምነትን ዝጋ፣ ወደ ተኮር ክላስተር የሚያመለክቱ መንገዶችን ብቻ በማቆየት፣ በማጠራቀሚያ ዶር ዘርፊ ውስጥ `pg.nt` ወይም `s3.nt` ብቻ አስቀምጥ።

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

- በራሱ ላይ የሚፈጽም የመጨረሻ-ጋጭ ኖድ፦

  በዝቅ ዋጋ ማሽን ላይ `compact.nt`ን ማጠራቀም፣ `anydbd --roles compact`ን ወይም በራሱን የሚጠብቅ `anydb-compactd`ን ለመስፋፈን።

  የLSM ማገናኘት እና የቆስተ ኃጢያት ንጽህፍን ከመስመር ላይ ጥያቄ ኖዶች ውጭ ያውጡ።

- ከሕንፍፈያ ቤት በላይ የሁለት-አቅጣጫ TLS ጠጣራ፦

  ኖዶች በቀጥሎ ሕብረት መካከል ሲገናኙ፣ በ `node.nt` ውስጥ በ `tls` ክፍል ያለውን ሙሉ `peer_ca_cert`፣ `peer_cert` እና `peer_key`ን ማስገባት፣ ከኖዶች መካከል ያለውን QUIC የሁለት-አቅጣጫ ማረጋገጫ እና ቁልፍ ማጠቃልለት ያስፈልጋል።

- በLinux ላይ ነፃ NVMe ቀጥተኛ መጻጻፍ፦

  በሥነ ጣበቅ የማከማቻ ኖዶች በ `obj.nt` ውስጥ በ `nvme_li` የነፃ ክፍል መሣሪያ መንገድን ማስታወቅ ይችላሉ።

  በመጀመሪያ ነፃ ክፍል ዲስክን ሲጀምሩ፣ በ `--roles obj --init-raw-cluster <32-bit hex ክላስተር መለያ> --init-raw-device <major:minor:bytes>` በማቅረብ የመሣሪያ መለያ በቀጥታ ማረጋገጥ ያስፈልጋል፣ የሥርዓት ዲስክን በስህተት መጻጻፍን ለመከላከል።

## ቀጣይ ደረጃ

- [ማስጀመሪያ እና ማስረጃ አስተዳደር](./init.md)፦ በክላስተር ኖዶች ላይ `admin_uds` እና `anydb init`ን በመጠቀም ሁሉንም ኢንጂን በአንድነት ማስጀመር።
- [PostgreSQL ግቤት እና ሥሪት](../pg/provision.md)፦ ከመረጃ ቤት ጋር ማገናኘት፣ ከፍተኛ ድርጅት ጥቅሞችን ማስተዳደር፣ ባለው ማጠፈጋጋትን መጠቀም እና የጥቅም መጠን መጠየቅ።
- [የኦብጄክት ማከማቻ ግቤት እና ማቀመጫ](../storage/provision.md)፦ የግቤት ቁልፍን አግኝ፣ በAWS CLI ወይም SDK በመጠቀም ኦብጄክቶችን ክፈት/ጻፍ።
- [የኦብጄክት ማከማቻ መስመር ላይ ማስፋፊያ እና የግልጽ ሥራ](../storage/ops.md)፦ መጀመሪያ ማረጋገጫ፣ ሙቀት ማስፋፊያ፣ በክብደት መቀያየር እና ምቹ ማጽጃ።
- [የፋንክሽን ግብ መስፈርት እና ማቀመጫ](../fn/provision.md)፦ ፋንክሽን ማቀመጥ፣ ቁልፎችን ማስተዳደር እና ተነሳሽ ነገሮችን ማስገባት።
- [ማጠራቀሚያ ፋይል ማጣቀሻ](./config.md)፦ ሁሉንም `.nt` ማጠራቀሚያ ፋይሎች እና የአካባቢ ለውጫዎችን ሙሉ ማብራሪያ ማሳየት።
- [አርኪቴክቹር አጠቃላይ ማስረጃ](../arch/overview.md)፡ ደረጃዎቹን ዝግጅት፣ ብዙ ተቆያ ግዛት እና እያንዳንዱ ደረጃ ማገናጀታ ዘዴ ለማወቅ (ለዝርዝር [ኦጅክት መጠቀሚያ ደረጃ](../arch/storage.md) እና [ግንኙነት ዳታቤዝ ደረጃ](../arch/db.md) ይመልከቱ)።
