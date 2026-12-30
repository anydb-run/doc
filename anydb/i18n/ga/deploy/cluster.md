# Clúster ar Líne

Agus tú ag dul ó aon host go clúster ar líne, ní gá íomhánna a athrú ná comhpháirte comhordaithe sheachtracha a chur isteach.

Is leor do gach host earráid chumraíochta [NestedText](https://nestedtext.org/) a ullmhú agus í a chur i `/etc/anydb`, agus is féidir leat clúster ard-inúsáidteachas siméadrach trí nod a shuiteáil, nó, níos faide, scaradh stórála agus ríomha de réir páipéire a dhéanamh.

Sa ghníomhaíocht ar líne, tugtar tacaíocht don dá dhóigh suiteála: íomhá bhéarnaíoch Linux a íoslódáil trí GitHub Releases agus í a thabhairt le systemd, nó íomhá oifigiúil Docker a úsáid go díreach chun contáinir a rith.

## An Béarnaíoch a Shuiteáil (Molta ar Choire Éadómhar ar Líne)

Sa sampla thíos, íoslódáiltear comhpacáil den archíteacht chuí ó GitHub Releases agus seiceáiltear an t-athráite SHA-256. Cuir `VERSION` in ionad an uimhir léaráide a bhfuiltear ag díriú uirthi (m.sh. `v0.1.0`), agus cuir `ARCH` in ionad `x86_64` nó `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Díphacáiltear an comhpacáil go fo-theilgín `anydb/` go comhchoiteann, chun an comhpháirt oibre reatha a chur as gá, agus is é an struchtúr inmheánach mar a leanas:

- `anydb/anydbd`: an clár príomha an fhreastalaí
- `anydb/anydb`: an gcléantach líne ordaithe agus uirlisí oibríochta
- `anydb/conf/`: earráid chumraíochta réamhshocraithe don aon host (lena bhfuil `node.nt`, `obj.nt`, `pg.nt`, `s3.nt` ann)
- `anydb/anydb.service`: teimpléad aonad seirbhíse systemd
- `anydb/LICENSE`: ceadúnas foinsí oscailte

Suidh an béarnaíoch, an earráid chumraíochta agus aonad seirbhíse systemd ar an bhealaí siostam, agus cruthaigh earráid dháta:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Sa ghníomhaíocht, socraigh `ANYDB_POSTGRESQL_PASSWORD` trí `/etc/default/anydb` nó comhad osclaíochta systemd (`sudo systemctl edit anydb`), chun cas a shocrú go docht i gcomhad an aonaid a sheachaint; faigh tógán bainistíochta an tennant fréamhach `adb1` trí `anydb init` tar éh an chéad chur i gcrích.

Féach ar [Tagairt Chumhaid Cumraíochta](./config.md) do chiall agus do luachaí réamhshocraithe na réimsí i ngach comhad cumraíochta.

## Pórtál agus Pleanáil Idirlíon

Os cionn na bpointí beoigh eimpíseacha (`5432`, `9000`, `9187`), glacfaidh cumarsáid QUIC idir nodanna trí phort UDP leanúnach ó `peer_listen` (réamhshocraithe: ó `9200` go `9202`).

Roimh an suíomh, tabhair le leide na pórtál UDP seo a mhéadú ar an bhfeasach téarnachta sa líon istigh an chluain.

Cuir `admin_listen` ar fáil do sheiceáil sláinte, do mhaisiúchán agus don earrán bainistíochta. Sa chomhshaide ar líne, ceanglaigh é le seoladh istigh nó seoladh an áirithe féin, chun nochtadh díreach chuig an idirlíon phoiblí a sheachaint.

## Scéal 1: Clúster Ard-Inúsáidteachas Shiméadrach Trí Nod

Má bhíonn trí host istigh ar `10.0.0.1` (Nod 1), `10.0.0.2` (Nod 2) agus `10.0.0.3` (Nod 3) ag comhdhéanamh comhairliúcháin bhreathnóraí trí shiombail agus iasca eontais chódú éirrithe `2+1`, ceadófar do nod amháin a bhaint amach gan cailliúint dáta ná doradlann seirbhíse.

Cruthaigh earráid chumraíochta `./conf` ar Nod 1, agus scríobh na ceithre chomhad seo a leanas:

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

Úsáid an earráid chéanna ar Nod 2 agus Nod 3, ní amháin `node_id`, `admin_listen` agus `peer_listen` i `node.nt` a athrú go luachanna Nod 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) agus Nod 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Tosaíonn na trí host an tseirbhís ar aon bhealach a leanas.

Bealach A: Túsú systemd ar Choire Éadómhar

Cóipeáil an chumraíocht go `/etc/anydb`, scríobh cas an bhunscóir i `/etc/default/anydb` agus ansin tosú:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Is féidir an t-ordú túsú a sheiceáil go díreach sa bharrcheo:

```sh
anydbd --conf-dir /etc/anydb
```

Bealach B: Túsú Contáinir Docker

Ar gach host de na trí, ceanglaigh earráidí cumraíochta agus dáta áitiúla, agus tosú an t-contáinir i nglór líone an ghníomhaíochta:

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

Nuair atá na trí nod á gcuma ag rith, seiceáil stádas r-eisiméireachta an nód agus stádas comhairliúcháin an bhreathnóraí:

Ar dtús, faigh creidmheasa bainistíochta ó thógán amháin don tennant fréamhach `adb1` i gcomhfhreagr na nod, ansin rith na haidirneacha bainistíochta seo a leanas.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Ag an bpointe seo, scríobhtar dáta chuig pórtál `5432` nó `9000` ar aon nod, agus déantar é a choinneáil go huathoibríoch trasna na nod tríd an rútabhualadh scagáin agus an ceann eontais; is leor don taobh gnothaí a chur síos air féin le meicniúil maíre-bhallaíochta céim a cheathair a chur ar an ngnáthbhealach chun ionad céannach a chur ar fáil go mion.

## Scéal 2: Clúster Scartha Stóráil agus Ríomha de Réir Páipéire

Nuair a bhíonn sruth an ghnothaí ag méadú, is féidir an stóráil stáitmhionnach agus an ionad ríomha státlann a scaradh agus a suíomhú go neamhspleách, agus gach céim a leathnú nó a laghdú go neamhspleách.

- Geata prótacail státlann neamhspleách (m.sh. Nod 4, `10.0.0.4`):

  Díchuisigh stóráil áitiúil agus comhairliúchtas i `node.nt`, ná liosta rútaí le feiceal ar an gcuma gachán a choinneáil, agus ná ach `pg.nt` nó `s3.nt` a chur sa earráid chumraíochta.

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

- Nod comhluchtaithe asínchróin neamhspleách:

  Ar mhaisíní costais ísle, cuir `compact.nt` i gcumraíocht, agus rith `anydbd --roles compact` nó próiseas coisctire neamhspleách `anydb-compactd`.

  Iarraigh an chomhcheangal LSM agus an amlasbhailiú amach ó na nodanna chuardaigh ar líne.

- Láithriú chéim dhúbailte TLS trasna na bhfoirgníonna:

  Nuair a bhíonn cumarsáid idir nodanna trasna an idirlíon phoiblí, is gá `peer_ca_cert`, `peer_cert` agus `peer_key` a chur i gcumraíocht go hiomlán sa chuid `tls` i `node.nt`, chun aithint chéim dhúbailte agus criptiú QUIC a chumasú idir na nodanna.

- Scríobh Díreach NVMe ar Choire Éadómhar Linux:

  Is féidir le nodanna stórála sa ghníomhaíocht an chosán aonadaithe gacháin a chur i gcaighdeán sa `nvme_li` i `obj.nt`.

  Ag an gcéad uair a chuirtear diosca amh folamh i gcur i bhfeidhm, ní mór aithint an gacháin a dheimhniú go soiléir trí `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>`, chun scríobh ar an diosca siostam go botúnach a sheachaint.

## An chéad chéim eile

- [Túsú agus Bainistiú Creidmheasa](./init.md): Déan túsú aonadaithe ar gach inneall ar na nodanna an chluain trí `admin_uds` agus `anydb init`.
- [PostgreSQL a Chur ar Fáil agus Ceada](../pg/provision.md): Ceangail le bunscóir, bainistigh acmhainní il-eitleán, úsáid leathnúcháin áitiúla agus cuardaigh úsáid.
- [Stóráil Eontais a Chur ar Fáil agus a Chur i gCumas](../storage/provision.md): Faigh eochracha rochtana agus léigh/scríobh eintí tríd AWS CLI nó SDK.
- [Leathnú Ar Líne agus Oibríocht Stórála Eontais](../storage/ops.md): Seiceáil roimh, leathnú te, treá maise agus folamhuíocht mhaireach.
- [Rith Nóiméad Fheidhmeacha a Chur ar Fáil agus a Chur i gCumas](../fn/provision.md): Cuir feidhmeacha i gcuimse, bainistigh eochracha agus cuir truaigéirí i gcumraíocht.
- [Tagairt Chumhaid Cumraíochta](./config.md): Féach ar mhíniú iomlán ar gach comhad cumraíochta `.nt` agus ar athrógchomhchrimheacha an chumhaí.
- [Achoimre ar an Architeocht](../arch/overview.md): Tuig an dealú ciseachtaí, rialú il-ónach agus modhanna comhcheangail gach ciseachta (féach freisin ar [Ciseachta Stórais Eagraí](../arch/storage.md) agus [Ciseachta Bunachair Sonas Gaolmhar](../arch/db.md)).
