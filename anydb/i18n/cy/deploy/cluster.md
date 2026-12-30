# Clwstr Rhwngol

Symud o un peiriant i glwstr rhwngol, heb newid delweddau neu gyflwyno cydrannau cydgysylltu allanol.

Mae'n ddigon paratoi cyfeiriadur cofnod [NestedText](https://nestedtext.org/) ar gyfer pob gweinydd a'i osod yn `/etc/anydb` i ddyrchymellu glwstr tair nodd symudraddol ardderfynedd uchel, neu hysbydd gollwng ymhellach yn ôl rôl i fformat gwraniadu storio a chyfrifo.

Mae'r amgylchedd rhwngol yn cefnogaidd ddwy ffordd osod ar yr un pryd: lawrlwytho pecyn binodeg Linux trwy GitHub Releases a'i roi i'w rheoli gan systemd, neu gweithredu canlynnau gan ddefnyddio delwedd Docker swyddogol.

## Gosod binodeg (argymhellir ar gyfer metel nudd rhwngol)

Mae'r enghraifft a ganlyn yn lawrlwytho'r pecyn cywasgedig ar gyfer y dyluniad cywain o GitHub Releases ac yn gwirio crynodeb SHA-256; amnewidiwch `VERSION` â rhif fersiwn y gyhoeddi targed (e.e. `v0.1.0`), ac amnewidiwch `ARCH` â `x86_64` neu `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Rhoddir y pecyn cywasgedig i'w ddatgwyro'n gyfunol i'r isgyfeiriadur `anydb/`, gan ateb gwenwyniad y cyfeiriadur gweithredo cyfredol; dyma'r strwythur mewnol:

- `anydb/anydbd`: program prif y gweinydd
- `anydb/anydb`: cleient llinell gorchymell a thollau gofal a chadw
- `anydb/conf/`: cyfeiriadur cofnod safonol un peiriant (yn cynnwys `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: temple uned gwasanaeth systemd
- `anydb/LICENSE`: trwydded god agored

Gosodwch y binodeg, y cyfeiriadur cofnod a uned gwasanaeth systemd i lwybrau system, ac creu cyfeiriadur data:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Yn yr amgylchedd cynhyrchu, gosodwch `ANYDB_POSTGRESQL_PASSWORD` trwy `/etc/default/anydb` neu ffeil gynnedd systemd (`sudo systemctl edit anydb`), gan ateb codi allwedd yn y ffeil uned; cysylltwch token rheoli tenant gwreiddiol `adb1` ar ôl y tro cyntaf drwy `anydb init`.

Gweler [Cyfeiriadur cofnod](./config.md) am ystyr y meini ac eu gwerthoedd diofynnyddol.

## Cynllunio porthau a rhwydwaith

Ar wahân i'r porthau allanol (`5432`, `9000`, `9187`), mae cyfathrebu QUIC rhwng y noddau yn cymryd tri phorth UDP olleol sy'n dechrau o `peer_listen` (ddiogysg `9200` hyd `9202`).

Caniatwch y grŵp porth UDP hwn yn wal tân mewnol y glwstr cyn dyrchymellu.

Mae `admin_listen` yn darparu gwerthwysgogach, metrigau arsylwyddol ac rhyngwyneb rheoli; trolwch gysylltu cyfeiriad mewnol neu'r peiriant cywain yn yr amgylchedd rhwngol, i ateb ymgymeriwr ar y rhwydwaith cyhoeddus.

## Senario 1: Glwstr tair nodd symudraddol ardderfynedd uchel

Tybedir tair gweinydd mewnol: `10.0.0.1` (nodd 1), `10.0.0.2` (nodd 2), `10.0.0.3` (nodd 3), sy'n ffurfio pŵl oeddau tair copi cysondeb tystio a `2+1` cod dileu, gan ganiatáu adlewyrchiad nodd unig heb golli data neu gwasanaeth.

Ar nodd 1, creuwch cyfeiriadur cofnod `./conf` ac ysgrifennwch y pedair ffeil a ganlyn:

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

Ar noddau 2 a 3, defnyddiwch yr un cyfeiriadur, gan amnewid dim ond `node_id`, `admin_listen` a `peer_listen` yn `node.nt` i nodd 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) a nodd 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Cychwynwch y gwasanaeth ar y tri gweinydd trwy un o'r fforddau a ganlyn.

Ffordd A: Cychwyn systemd ar feddal nudd

Copïewch y cofnod i `/etc/anydb`, ysgrifennwch allwedd y data i `/etc/default/anydb` ac yna cychwynn:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Gellir hefyd wirio gorchymen cychwyn yn y blaen:

```sh
anydbd --conf-dir /etc/anydb
```

Ffordd B: Cychwyn canlynnu Docker

Ar bob un o'r tri gweinydd, cysylltwch y cyfeiriadau cofnod a data lleol, a chychwynn y canlynnu mewn ffordd rhwyd gweinydd:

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

Ar ôl i bob un o'r tri nodd gychwyn, gwiriwch cyflwr barodrwydd y nodd a chyflwr cysondeb tystio:

Casglwn y gredyd rheoli drwy ddefnyddio token tenant gwreiddiol `adb1` unwaith yn unig o ymateb y nodd, yna gweithredu ymholiadau'r rhyngwyneb rheoli a ganlyn.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Yn y pwynt hwn, bydd unrhyw ddata a ysgrifennir i borth `5432` neu `9000` unrhyw nodd yn cael ei barhaiddio rhwng y noddau'n awtomatig trwy lwythfathwydd traws y haen oeddau; ar ochr y busnes, mae digon cysylltu cydbwys lwyth pedair haen arferol ar y blaen i darparu mewnfa gyfunol allanol.

## Senario 2: Gwahanu yn ôl rôl i glwstr gwraniadu storio a chyfrifo

Pan fydd trothwy busnes yn parhau i dyfu, gellir gwasgaredig storio gyda gyflymiad a mewnfa cyfrifo heb gyflymiad ar wahân, gan ehangu neu leihau pob haen yn annibynnol.

- Porthllawr protocol heb gyflymiad annibynnol (e.e. nodd 4 `10.0.0.4`):

  Wrthi storio lleol a chynghorol yn `node.nt`, cadwch dim ond rhestr lwyth sy'n pwyntio at y glwstr cefn, a gosodwch dim ond `pg.nt` neu `s3.nt` yn y cyfeiriadur cofnod.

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

- Nodd cywasgu anghydlyn annibynnol:

  Gosodwch `compact.nt` ar beiriant is gost, a gweithredu `anydbd --roles compact` neu broses gwarchod annibynnol `anydb-compactd`.

  Trawsfero cysylltu LSM a chasglu gwastraff o'r noddau holi ar-lein.

- Gwanhau TLS dau ffordd rhwng canolfannau peiriannau:

  Pan fydd noddau'n cyfathrebu drwy'r rhwydwaith cyhoeddus, rhaid cadarnhau `peer_ca_cert`, `peer_cert` a `peer_key` cyflawn o dan `tls` yn `node.nt`, i wneud QUIC dau ffordd adleoliad a chifreiddio rhwng noddau yn weithredol.

- Sgrifennu uniongyrchol NVMe nudd Linux:

  Gall noddau storio cynhyrchu ddatguddio llwybr dyfais bloc nudd o dan `nvme_li` yn `obj.nt`.

  Ar y tro cyntaf i ddechrau gwn nudd wag, rhaid cadarnhau hunaniaeth y dyfais yn offferynnol drwy `--roles obj --init-raw-cluster <32-hex cluster ID> --init-raw-device <major:minor:bytes>`, i ateb ysgrifennu methiant ar y disg system.

## Cam nesaf

- [Dechrau a rheoli credyd](./init.md): Cwblhau dechrau cymhagledig yr holl ynghyd trwy `admin_uds` a `anydb init` ar noddau'r glwstr.
- [PostgreSQL agor a chymwysedd](../pg/provision.md): Cysylltu at ddata, rheoli nwyddau lluosog, defnyddio ehangau mewnol a holi defnydd.
- [Storio object agor a chyhoeddi](../storage/provision.md): Casglu allwedd dolen a darllen/ysgrifennu objectau trwy AWS CLI neu SDK.
- [Storio object ehangu ar-lein a gweithredu](../storage/ops.md): Gwerthwysu cyn erbyn ehangu byw, dosbarthu pwysau a gwastraffu glân.
- [Rheoliant runtime agor a chyhoeddi](../fn/provision.md): Cyhoeddi gweithfelloedd, rheoli allweddau a gosod triggerau.
- [Cyfeiriadur cofnod](./config.md): Gweld adnabuad cyflawn o bob ffeil cofnod `.nt` a newidynnau amgylcheddol.
- [Trosolwg Architechtur](../arch/overview.md)：Deall y dyluniad haenog, llywodraethu llawer tenant a dull integreiddio pob haen (am fanylion rhagor, gwelwch [Haen Storio Eitemau](../arch/storage.md) a [Haen Bases Data Perthynasol](../arch/db.md)).
