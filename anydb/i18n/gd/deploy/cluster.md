# Ciùban air-loidhne

Bho aon-chomhaire gu ciùban air-loidhne, gun dhìth eadar-ghnàthachadh ìomhaighean no toirt a-steach co-phàirtean cho-chaidreachais a-muigh.

Chan eil feum ach air stòr cumhaidh [NestedText](https://nestedtext.org/) a shuidheachadh do gach làimhse agus a chur ann an `/etc/anydb`, gus ciùban trì-nòd samhach àrd-fhaighilleachd a chur an àite, no mar an àirde a sgaradh a-rèir phrìomhachd gu cruth sgaradh stòraidh is àireamhaichidh.

Taiceadh an àrainn air-loidhne dà dhòigh stàlaidh aig an aon àm: a' luchdachadh sgrùbhadh dà-àireamhach Linux bho GitHub Releases agus a chur fo smachd systemd, no a' cleachdadh ìomhaigh Docker oifigeil gu dìreach airson aonadan a ruith.

## Stàladh a' dhà-àireamaich (air a mholadh airson meatailt lomh air-loidhne)

Tha an eisimpleir gu h-ìosal a' luchdachadh pàcadh sgrùbhte a rèir an t-àireamaich bho GitHub Releases agus a' dearbhadh geàrr-chuspaireachd SHA-256; cuir an àite `VERSION` an àireamh-bharraich a tha thu ag iarraidh (m.e. `v0.1.0`), agus cuir an àite `ARCH` an `x86_64` no `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Tha a' phàcadh sgrùbhte air fhuasgladh gu farsaing ann an fo-stòr `anydb/`, gus seasmhaicheas an stòir-obrach làithil a dhìon; is seo an structar a-staigh:

- `anydb/anydbd`: prògram prìomhach an t-seirbheis
- `anydb/anydb`: glèir a' chlàra-àraim agus uisgean-seirbheis
- `anydb/conf/`: stòr cumhaidh àbhaisteach aon-chomhair (a' toirt a-steach `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: modal aonad seirbheis systemd
- `anydb/LICENSE`: cead-dhìomhainn fosgailte

Stalaich an dà-àireamhach, an stòr cumhaidh agus aonad seirbheis systemd air slighean an t-siostain, agus cruthaich stòr dàta:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Ann an àrainn saothrachaidh, cuir `ANYDB_POSTGRESQL_PASSWORD` tro `/etc/default/anydb` no faidhle còdarachd systemd (`sudo systemctl edit anydb`), gus seachn a chur air an facal-faire a chur ann am faidhle an aonaid; faighibh an token smachd tùs-tenant `adb1` tro `anydb init` às deidh an chiad sgaradh.

Tha brìgh is luachan àbhaisteach raointean gach faidhle cumhaidh ann am [Iomraidh Faidhle Cumhaidh](./config.md).

## Planaidh Pòrtaichean is Dhealaich

A bharrachd air na pòrtaichean a-muigh (`5432`, `9000`, `9187`), bheir co-iomadachd QUIC eadar nòdan trì phòrtaichean UDP leantainneach bho `peer_listen` gu h-àrd (àbhaisteach `9200` gu `9202`).

Ro-sgaradh, cùm na pòrtaichean UDP seo fosgailte air balla-tùil eadar-aghaidh a' chiùbain.

Tha `admin_listen` a' toirt seachad sgrùdadh slàinte, tomhasan sgrùdadh agus eadar-aghaidh riaghlaidh; ann an àrainn air-loidhne, ceangail esan ri seòladh eadar-aghaidh no àireamhachadh, gus seachn a chur air leaghadh dìreach gu lìonra poblach.

## Suimean I: Ciùban trì-nòd samhach àrd-fhaighilleachd

Ma bha trì làimhse eadar-aghaidh `10.0.0.1` (nòd 1), `10.0.0.2` (nòd 2), `10.0.0.3` (nòd 3) a' cruthachadh ciùban trì-fhianaiche conaltraidh is bogsa eadar-ghnàth `2+1`, gabhail le nòd aonainn a dhol à seòl gun chall dàta no gun sgaoileadh seirbheis.

Cruthaich stòr cumhaidh `./conf` air nòd 1, agus sgrìobh na ceithir fhaidhilean a leanas:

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

Cleachd an aon stòr cumhaidh air nòd 2 is nòd 3, le bhith a' cur `node_id`, `admin_listen` is `peer_listen` ann an `node.nt` gu nòd 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) is nòd 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Tòisich an t-seirbheis air na trì làimhse tro aon de na dòighean a leanas.

Dòigh A: Tòiseachadh systemd meatailt lomh

Dèan eadar-dhealbhachd a' chumhaidh gu `/etc/anydb`, sgrìobh facal-faire an stòrais-dàta ann an `/etc/default/anydb` an uairsin tòisich:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Faodaidh tu an ìomhaigh-tòiseachaidh a dhearbhadh anns an roinn roimhe gu dìreach:

```sh
anydbd --conf-dir /etc/anydb
```

Dòigh B: Tòiseachadh aonad Docker

Air na trì làimhse, ceangail stòran cumhaidh is dàta làithil fa leth, is tòisich an t-aonad ann am modal lìonra an t-àine:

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

Nuair a bhios na trì nòdan air an tòiseachadh gu lèir, dearbhaich staid deiseil nan nòdan is staid conaltraidh fianaiche:

An toiseach, faigh dearbhaidhean smachd bho token aonair `adb1` tùs-tenant ann an freagairt nòd, an uairsin cuir an sgrùdadh eadar-aghaidh smachd a leanas an gnìomh.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Aig an ùine seo, nuair a sgrìobhas tu dàta gu phòrt `5432` no `9000` air nòd sam bith, gheibhear cùmhnant eadar-nòd gu fèin-ghnàthach tro shlighe shuidhreach is a' bheulaibh eadar-ghnàth; air an taobh gnothachais, ceangail iomadh-ùrlàir cèitean gu còmhraidh gus slighe aonaid a thairgsinn airson seirbheis a-muigh.

## Suimean II: Sgaradh a-rèir phrìomhachd gu ciùban sgaradh-stòraidh is àireamhaichidh

Nuair a mhaireas sruth gnothachais a' fàs, faodar stòradh staidte is beulaibh àireamhaichidh gun staid a sgaradh, gach sreath a leudachadh no a lughdachadh neo-eisimeileach.

- Beulaibh pròtacal gun staid neo-eisimeileach (m.e. nòd 4 `10.0.0.4`):

  Ann an `node.nt`, thuit stòradh làithil is conaltraidh, fàg a-mhàin slighe-shiostar gu ciùban cùil, is cuir a-mhàin `pg.nt` no `s3.nt` anns an stòr cumhaidh.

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

- Nòd pàrachaidh neo-shioncronach neo-eisimeileach:

  Cum `compact.nt` air inneal saor, ruith `anydbd --roles compact` no seirbheiseach neo-eisimeileach `anydb-compactd`.

  Thuit aonachadh LSM is cruinneachad saillbhair bhon nòd sgrùdadh air-loidhne.

- Neo-dhualtasan dà-thaobhach TLS eadar àitean:

  Nuair a bhios nòdan a' co-obrachadh tro lìonra poblach, feumaidh tu `peer_ca_cert`, `peer_cert` is `peer_key` gu lèir a chur ann an earrann `tls` de `node.nt`, gus dearbhachd is crioptachadh dà-thaobhach QUIC eadar nòdan a chur an gnìomh.

- Sgrìobhadh dìreach NVMe lomh Linux:

  Faodaidh nòd stòraidh saothrachaidh slighe inneal bloc lomh a mhìneachadh ann an `nvme_li` de `obj.nt`.

  Air a' chiad dhealbhadh de dh'ionad lomh fhalamh, feumaidh tu aontaicheas dìreach an inneil a dhèanamh tro `--roles obj --init-raw-cluster <aithne ciùbain 32-figear siùbhsa-chòig> --init-raw-device <àireamh aonad prìomh:àireamh aonad eile:àireamh byt>`, gus seachn a chur air sgrìobhadh mì-fhreagarrach ris an t-uisge-cumhachd.

## An ath cheum

- [Dealbhadh is Riaghladh Dearbhaidh](./init.md): Crìochnaich dealbhadh aonaid nan einnsinean uile tro `admin_uds` is `anydb init` air nòd an ciùbain.
- [PostgreSQL Tòiseachadh is Uasgarrachdan](../pg/provision.md): Ceanglaich ris an stòr-dàta, riaghlaich goireasan iomadh eagrachaidh, cleachd leudachaidhean a-staigh is lorg dùmhlachd.
- [Tòiseachadh is Sgaradh Stòraidh Eadar-ghnàth](../storage/provision.md): Faigh eòlas-faire agus dèan leughadh/sgrìobhadh eadar-ghnàth tro AWS CLI no SDK.
- [Leudachadh Air-loidhne is Cumail-seirbheis Stòraidh Eadar-ghnàth](../storage/ops.md): Sgrùdadh roimhe, leudachadh teth, stiùiradh cuideim is falamhachadh gràsmhor.
- [Tòiseachadh is Sgaradh Ruith-fhinsian](../fn/provision.md): Sgairich finsianan, riaghlaich eòlasan-faire agus cum stèidhean trùgadh.
- [Iomraidh Faidhle Cumhaidh](./config.md): Seall na mìneachaidhean iomlan air na faidhlichean `.nt` cumhaidh uile is caipleann àrainneis.
- [Sealladh Coitcheann na h-Arcaideil](../arch/overview.md)：Tuig an dealbhachd smàirn, riaghladh nan uidir iolair agus dòighean aonachaidh gach smùir（faic [Sreath Stòraidh Obyeactan](../arch/storage.md) agus [Sreath Bun-dàta Dàimh-eòlach](../arch/db.md) airson mion-fhiosrachadh）。
