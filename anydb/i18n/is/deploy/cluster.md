# Línuklasir

Framan einvél yfir í línuklasir, án þess að skipta um mynd eða innleiða ytri samstillingareiningar.

Nægir að undirbúa [NestedText](https://nestedtext.org/) stillingadreppi fyrir hverja höfuðvél og setja hann í `/etc/anydb`, til að setja upp þriggja nýta samhverfa háðgagnkvæmni klasa, eða skipta frekar eftir hlutverki í aðskilda geymslu-ræknunaruppbyggingu.

Línuaðstæðurnar styðja bæði tvennt uppsetningarhætti: niðrlasa Linux tvítalspakka frá GitHub Releases og leyfa systemd að stýra honum, eða keyra potta beint með vörpun Docker mynd.

## Uppsetning tvítals (mælt með í hreint vönd línunni)

Fylgiskjal niðrar samþjöppuðan pakka fyrir viðeigandi vöndlagna frá GitHub Releases og staðfestir SHA-256 yfirlit; skiptiðu út `VERSION` fyrir markmiðsútgáfunúmer (t.d. `v0.1.0`) og `ARCH` fyrir `x86_64` eða `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Samþjöppuða pakki opnast í `anydb/` undirmöppu til að forðast óhreinleika í núverandi vinnuskrá; innri uppbygging er þessi:

- `anydb/anydbd`: Aðalkerfi þjónustumanns
- `anydb/anydb`: Skipanalínutengi og rekstursverkfæri
- `anydb/conf/`: Sjálfgerð einvél stillingadreppi (inniheldur `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: systemd þjónustueiningarsnið
- `anydb/LICENSE`: Opinn forritunarlísinnet

Settu tvítal, stillingadreppi og systemd þjónustueiningu á kerfaslóð og búðu til gögnaskrá:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Í framleiðsluaðstæðum skaltu stilla `ANYDB_POSTGRESQL_PASSWORD` í gegnum `/etc/default/anydb` eða systemd yfirskrifaskrá (`sudo systemctl edit anydb`), til að forðast að koda lykilorð beint í einingaskrá; stjórnunartakk rót-tenntans `adb1` skaltu henta með `anydb init` eftir fyrstu uppsetningu.

Skilgreining og sjálfgeð gildi stillingareita sást í [Stillingarskrávarni](./config.md).

## Gátta og nettengingaráætnir

Að frádrátt fyrir utanaðkomandi gátta (`5432`, `9000`, `9187`), notar QUIC samskipti milli nýta þrír samfelldir UDP gáttir frá `peer_listen` (sjálfgeð `9200` til `9202`).

Áður en uppsetning er lokið, skaltu hafa frjálsgert þessar UDP gáttir í eldveginum í innri neti klasans.

`admin_listen` gefur heilsuskýrslu, vöktunartölur og stjórnunarsvörunir; í línunni skaltu tengja innri netvæði eða staðbundna völd og forðast beina vöðrun á alnetið.

## Tilfæri eitt: Þriggja nýta samhverf klasi með háðgagnkvæmni

Gerum ráð fyrir að þrír innri netið völnir séu `10.0.0.1` (nút 1), `10.0.0.2` (nút 2), `10.0.0.3` (nút 3), sem saman mynda þriggja vitna sátt og `2+1` krossstrangar hlutapóll, þolir ein núta slökkna án gögnataps eða þjónustuhlutur.

Í nút 1, búðu til stillingadreppi `./conf` og skrifaðu eftirfarandi fjórar skrár:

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

Í nút 2 og nút 3, notaðu sömu stillingadreppi; skiptiðu bara út `node_id`, `admin_listen` og `peer_listen` í `node.nt` fyrir nút 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) og nút 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Allar þrír völnirnar ræsast með önnu af eftirfarandi hatti:

Hætti A: Hreint vönd systemd ræsing

Afritaðu stillinguna í `/etc/anydb` og skrifaðu gagnagrunnslykilorð í `/etc/default/anydb` áður en ræsing:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Einnig er hægt að staðfesta ræsingarskipun beint í framhlið:

```sh
anydbd --conf-dir /etc/anydb
```

Hætti B: Docker pottur ræsing

Í hverri völnir, festu staðbundna stillingu og gögnaskrá og ræstu pottinn í völnar nethátt:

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

Eftir að allir þrír nýtur eru í gangi, skaltu staðfesta núta tæka stöðu og vitna sátt stöðu:

Fyrst henta stjórnunarauðkenningu úr einu sinni rót-tennta `adb1` takki frá núta svari, og keyra eftirfarandi stjórnunarsvörunir.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Ef gögn eru skrivein í `5432` eða `9000` gátt hvaða núta sem er, þá eru þau sjálfkrafa varðveitt yfir nýtur í gegnum skrefgreiningarleiðangur og hlutaslag; viðskiptaöldir halda beint fjögurra laga leiðjara fram að eitt samskiptavæði.

## Tilfæri tvö: Skipting eftir hlutverki í aðskildan geymslu-ræknunar klasa

Þegar viðskiptaflæði heldur að vaxta, er hægt að skipta á stöðugri geymslu og óstöðugri ræknunarinnangang og uppsetja hvort lag sjálfstætt til að vaxta eða minna.

- Sjálfstæður óstöðugur samskiptagáttur (t.d. nút 4 `10.0.0.4`):

  Í `node.nt` slökkvaðu á staðbundinni geymslu og sátt og gætdu aðeins leiðlista sem vísa í baklagna klasann; í stillingadreppinum skaltu einungis setja `pg.nt` eða `s3.nt`.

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

- Sjálfstæður óbein þjappa nút:

  Á lággjald völnum, stilltu `compact.nt`, keyrðu `anydbd --roles compact` eða sjálfstæðan vaktardæmi `anydb-compactd`.

  Flyttu LSM samruna og rusluprentun út úr innri spurnanýta.

- Yfir kerfi tvíbeint TLS styrk:

  Þegar nýtur samskipti yfir alnetið, skal í `tls` hluta `node.nt` skilgreina fullkomna `peer_ca_cert`, `peer_cert` og `peer_key`, til að virkja tvíbeina QUIC auðkenningu og dulritun milli nýta.

- Linux hreint NVMe bein skrifa:

  Framleiðslugagnanýtur geta skilgreint hreint blokkatækjaslóð í `nvme_li` í `obj.nt`.

  Við upphafsstillingu hreins tóms disks, skal beint staðfesta tækjauðkenningu með `--roles obj --init-raw-cluster <32-stafa hex klasamerkt> --init-raw-device <aðaltæki:flokkur:stærð>` til að forðast óvilja skrifa á kerfadiskinn.

## Næstu skref

- [Upphafsstilling og auðkenningarstjórnun](./init.md): Í klasanýta, í gegnum `admin_uds` og `anydb init`, lokaðu einu uppsetningu öll keyrslugerð.
- [PostgreSQL opnun og heimild](../pg/provision.md): Tengdu gagnagrunn, stjórnaðu fjölda samtaka auðlinda, notaðir innri útgáfur og spurtast um notkun.
- [Hluta geymslu opnun og uppsetning](../storage/provision.md): Fengu aðgangslykla og lestur/skrifa hluti með AWS CLI eða SDK.
- [Hluta geymslu í gangi aukning og rekstur](../storage/ops.md): Forskoðun, heit aukning, þyngdarleiðangur og fínnir tómun.
- [Fall keyrslugerð opnun og uppsetning](../fn/provision.md): Uppseta fell, stjórna lyklum og skilgreina hvöta.
- [Stillingarskrávarni](./config.md): Skoðaðu alla `.nt` stillingarskrá og umhverfisbreytur fullkomlega.
- [Yfirlit yfir arkitektúr](../arch/overview.md): til að skilja hönnunina í lögum, stjórnun fjölleigu og samræmingu laganna (sjá nánar [hlutgoymslulag](../arch/storage.md) og [sambandsgagnagrunnalag](../arch/db.md)).
