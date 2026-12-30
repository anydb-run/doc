# Koma online

Ji yek gerrê ve bike komeya online, bêyî guherandina wêşeyê an daxistineyê ji beşa hevkarî ya derve.

Tenasê ji bo her hostekê yek pênaseya [NestedText](https://nestedtext.org/) amade bike û bide cihê `/etc/anydb`, tu dikare komeya sê-giravî ya hevseng a hêza bilind bi cih bixê, an jî zêdetir li gorî rolan parçe bike wek mîmariya ji berhevdan û hesabkirinê cuda.

Jêgira online bi heman demî her du rêyên sazkirinê distîşîne: bi dîtina pakêta bînera Linux ji GitHub Releases û veguhestina wê bo systemd, an jî rasterast bi wêşeya fermî ya Docker de containerê bide destpêkirin.

## Sazkirina bîner (ji bo bira nûnê ya online tê pêşniyar kirin)

Mînakê jêrîn pakêka mîmariya têkildar ji GitHub Releases dikişîne û xulasaya SHA-256 dîsane. `VERSION` bi hejmara guhertina belavkirina armanc (mînak `v0.1.0`) biguherîne, `ARCH` jî bi `x86_64` an `aarch64` biguherîne:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Pakêk hemû di binpelga `anydb/` de tê vekeşandin, da ku pîlîna dîrektora kar a niha neyê kirin, avahiya navxweyî wiha ye:

- `anydb/anydbd`：Bernameya sereke ya aliyê xizmetê
- `anydb/anydb`：Klijenta rêzê bi kar û amûlên operasyonê
- `anydb/conf/`：Dîrektora pênaseyê ya yek-giravî ya bindestê (bi `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`：Şablona yekîneya xizmeta systemd
- `anydb/LICENSE`：Destûrnâme ya çavkaniya veqetandî

Bîner, dîrektora pênaseyê û yekîneya xizmeta systemd li rêya sîstemê de saz bike, û dîrektora daneyan çêke:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Di jêgira çalakê de `ANYDB_POSTGRESQL_PASSWORD` bi rêya `/etc/default/anydb` an dosya guhertina systemd (`sudo systemctl edit anydb`) bi cih bike, da ku pîlanê bi awayê koda sabît di dosyaya yekîneyê de neyê kirin; nîşana rêvebirina `adb1` ya xerîba serdest piştî sazkirina yekem bi `anydb init` bixwînin.

Wateya her qadê di dosyayên pênaseyê de û nirxên bindestê li [Referansa dosyaya pênaseyê](./config.md) bibînin.

## Planînkirina port û torê

Ji bilî portên derve (`5432`, `9000`, `9187`), têkiliya QUIC di navbera giravan de sê portên UDP yekser ji `peer_listen` ve dihewîne (bindest `9200` heta `9202`).

Berî sazkirinê, van portên UDP li şeşeya torê ya navxweyî ya komê veke.

`admin_listen` kontrolê tenduristî, pîvanên nîşander û nûmûneyên rêveberiyê peyda dike; di jêgira online de, wê bi adresa torê ya navxweyî an bixwe ve girê bidin, da ku rasterast li torê ya giştî neyê xuyakirin.

## Dîroka yekem: Komeya sê-giravî ya hevseng a hêza bilind

Heke sê hostên torê ya navxweyî wek `10.0.0.1` (girava 1), `10.0.0.2` (girava 2), `10.0.0.3` (girava 3) bin, ew bi hev re konsensûsa sê-çalika şahîdanê û meşeya koda paşvebirinê ya `2+1` diafirînin, qebûlkirina mirina yek giravê bê windakirina daneyan û bê danîna xizmetê.

Li girava 1 dîrektora pênaseyê `./conf` çêke û van çar dosyan binivîse:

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

Li girava 2 û 3 heman dîrektorê bikar bînin, tenê `node_id`, `admin_listen` û `peer_listen` di `node.nt` de biguherînin: ji bo girava 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) û ji bo girava 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Sê host bi yek ji rêyên jêrîn xizmetê bide destpêkirin.

Rêya A：Destpêkirina systemd li ser bira nûnê

Pênaseyê biguhe `/etc/anydb`, paşê pîlana daneyan di `/etc/default/anydb` de binivîse û destpêke:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Dikare rasterast li pêş de fermana destpêkirinê biserûnde:

```sh
anydbd --conf-dir /etc/anydb
```

Rêya B：Destpêkirina bi containerê Docker

Li her sê hostên, dîrektora pênase û daneyên herêmî ve girêkin û bi moda torê ya hostê containerê bide destpêkirin:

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

Piştî ku hemû sê giran hatine destpêkirin, rewşa amadebûna giravan û rewşa konsensûsa şahîdanê biserûnin:

Berî her tiştî, bîrayên rêveberiyê ji nîşana yekcar a `adb1` ya xerîba serdest di bersiva giravê de bixwînin, paşê pirsên nûmûneya rêveberiyê ya jêrîn bimeşînin.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Di vê demê de, dema daneyan li porta `5432` an `9000` ya her giravê bên nivîsandin, bi rêya rêjeya parçeyan û qatê meşeyê wekberbexudî navbera giravan otomatîk pêk tê; aliyê kar di perçeya pêş de yekbarê torê yê çar-qat ve girê bike da weqî nûmûneya yekgirtî ya derve bide.

## Dîroka duyem：Li gorî rolan parçekirina komeya ji berhevdan û hesabkirinê cuda

Dema ku leza kar zêde bibe, dikare berhevdana bi rewş û derveya hesabkirinê ya bê rewş ji hev cuda werin sazkirin, her qat bi awayekî serbixwe mezin an biçûk bibe.

- Derveya protokolê ya serbixwe ya bê rewş (mînak girava 4 `10.0.0.4`)：

  Di `node.nt` de berhevdana herêmî û konsensûsê bigire, tenê lîsteya rêjeyên ku bi komeya paşîn ve diçin bimejê, û di dîrektora pênaseyê de tenê `pg.nt` an `s3.nt` bide.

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

- Girava silkirinê ya asînkron a serbixwe：

  Li ser amûra bi lêgerîna kêm `compact.nt` saz bike, `anydbd --roles compact` an jî dema serbixwe `anydb-compactd` bimeşîne.

  Hevkirina LSM û vegerandina bermahiyê ji giravên pirsê ya online derbaxe.

- Starkirina TLS a du-alî di navbera şefên cuda de：

  Dema girav di nav torê ya giştî de bi hev re têkilî dikin, divê di beşa `tls` ya `node.nt` de `peer_ca_cert`, `peer_cert` û `peer_key` bi tevahî werin pênasekirin, da ku nasname û şîfrewiya du-alî ya QUIC di navbera giravan de were çalak kirin.

- Nivîsandina rasterast a NVMe ya xav li ser Linux：

  Giravên berhevdana çalak dikarin li `nvme_li` ya `obj.nt` de rêya amûra bloka xav bibêjin.

  Bi destpêkirina yekem a perçeyê vala yê xav, divê nasnameya amûrê bi `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` bi awayekî zelal were pejîrandin, da ku nivîsandina xelet li ser perçeya sîstemê neyê kirin.

## Gava piştgirtî

- [Destpêkirin û rêvebiriya bîrayan](./init.md)：Li ser giravên komê, bi `admin_uds` û `anydb init` destpêkirina yekgirtî ya hemû motoran temam bike.
- [Çalakkirina PostgreSQL û rêçeyên destûrê](../pg/provision.md)：Girêdana banga daneyan, rêvebiriya çavkaniyên pîşeyî, bikaranîna berfirehbûnên navxweyî û pirsên leza bikaranînê.
- [Çalakkirin û sazkirina berhevdana meşeyan](../storage/provision.md)：Xwendina anaşeya veqatandinê û nivîsandin/xwendina meşeyan bi AWS CLI an SDK.
- [Mezinkirina online û operasyona berhevdana meşeyan](../storage/ops.md)：Kontrola pêşîn, mezinkirina garm, berdana barê bi giraniyê û valakirina nerm.
- [Çalakkirin û sazkirina dema çalakkirina fonksiyonan](../fn/provision.md)：Sazkirina fonksiyonan, rêvebiriya anaşeyan û pênasekirina tetîqeran.
- [Referansa dosyaya pênaseyê](./config.md)：Xwendina ravekirina bi tevahî ya hemû dosyayên pênaseyê yên `.nt` û guhertinên jêgira.
- [Koka Giştî ya Pêkanînê](../arch/overview.md): fêmkirina sênana qatan, birêvebirina pir-tenant û rêyên yekbûna her qatê (ji bo zêdetir, bibînin [Qata Depoya Objektan](../arch/storage.md) û [Qata Daneya Têkildar](../arch/db.md)).
