# Kluster produkzioan

Makina bakarraren sistematik kluster produkzioanetara igarotzen da, irudiak aldatu edo kanpoko koordenazio-komponenteak sartu behar izan gabe.

Host bakoitzeko [NestedText](https://nestedtext.org/) konfigurazio-zezkua prestatu eta `/etc/anydb`-n jartzeko, hiru-noduko simetria handiko erabilgarritasun kluster bat deitu daiteke, edo, gainera, papeleen arabera banatuz, biltegiratzea eta kalkuluak bereiztuz.

Produkzio-inguruneak instalazio-modu bi batera onartzen ditu: GitHub-eko kargatik Linux binario-paketea deskargatu eta systemd-en eskerutan utzi, edo zuzenean Docker irudi ofiziala erabiliz kontainera exekutatu.

## Binarioa instalatu (gomendatua makina zurruntasuneko produkzioan)

Adibide honetan, egitura dagokion konprimatutako paketea GitHub-eko kargatik deskargatzen da eta SHA-256 laburpena egiaztatzen da; `VERSION` helburuko argitalpen-bertsioarekin ordezkatu (adib. `v0.1.0`) eta `ARCH` `x86_64` edo `aarch64`-rekin ordezkatu:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Konprimatutako paketea `anydb/` azpikartelera deskomprimatu omen da, lanean dagoen zezkua kutsatu ez dadin; barruko egitura hau da:

- `anydb/anydbd`: zerbitzariaren program nagusia
- `anydb/anydb`: komando-lerroko bezeroa eta erabilera-lanerako tresnak
- `anydb/conf/`: makina bakarraren lehenetsitako konfigurazio-zezkua (`node.nt`, `obj.nt`, `pg.nt`, `s3.nt` barne)
- `anydb/anydb.service`: systemd zerbitzu-elementu txantiloia
- `anydb/LICENSE`: kode irekiaren lizentzia

Binarioa, konfigurazio-zezkua eta systemd zerbitzu-elementua sistemaren bideetara instalatu, eta datuen zeskua sortu:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Produkzio-ingurunean `ANYDB_POSTGRESQL_PASSWORD` `/etc/default/anydb` bidez edo systemd estaldura-fitxategi bidez (`sudo systemctl edit anydb`) ezarri, pasahitza elementu-fitxategian kodetu beharrean; `adb1` eroteko administrazio-tokena lehenengo deitu ondoren `anydb init` bidez eskuratu.

Konfigurazio-fitxategi bakoitzaren eremu-esanahiak eta balio lehenetsiak [Konfigurazio-fitxategien erreferentzia](./config.md) ikus.

## Portuak eta sare-enplana

Kanpora zuzendutako portuak (`5432`, `9000`, `9187`) gaindituz, nodoen arteko QUIC komunikazioak `peer_listen`-tik hasten diren UDP portu jarraian hiru erabiliko ditu (lehenetsia `9200`-tik `9202`-ra).

Klusteraren barruko sarearen su-herbean UDP portu-taldea ahalbideratu, deitu aurretik.

`admin_listen`-k osasun-egiaztapenak, kontrol-metrikaak eta administrazio-interfazeak eskaintzen ditu; produkzio-ingurunean barruko sarearen edo makinaren helbideari lotu, ez zuzenean sare publikoan esposatzen.

## Eszenatoki 1: Hiru-noduko simetria handiko erabilgarritasun klustera

Demagun barruko sareko hiru hostu `10.0.0.1` (nodo 1), `10.0.0.2` (nodo 2) eta `10.0.0.3` (nodo 3) direla; batera, hiruren kopia-testigantza-konsentsua eta `2+1` ezabatze-kode objektu-pila osatzen dute, nodo bakarra geldiz gabe datuak ez galtzen eta zerbitzua ez eten.

Nodo 1-n konfigurazio-zezkua `./conf` sortu, eta honako lau fitxategiak idatzi:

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

Nodo 2-n eta 3-n zeskua bera erabili, baizik eta `node.nt`-ko `node_id`, `admin_listen` eta `peer_listen` balioak aldatu: nodo 2-arako (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) eta nodo 3-arako (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Host hiruak modu hauetako edozein bidez abiaraz daitezke:

Modu A: Makina zurruntasuneko systemd abiaraztea

Konfigurazioa `/etc/anydb`-ra kopiatu, `/etc/default/anydb`-n datu-basearen pasahitza idatzi eta abiarazi:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Aurrealdean abiarazte-agina egiaztatu ere bai:

```sh
anydbd --conf-dir /etc/anydb
```

Modu B: Docker kontainera abiaraztea

Hiru makinak bakoitzean konfigurazio lokalak eta datuen zeskua ezaugarritu, eta kontainera ostalari-sarearen moduan abiarazi:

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

Hiru nodoak guztiz abiarazita, nodo-egonkortasunaren egoera eta testigantza-konsentsuaren egoera egiaztatu:

Lehen, nodoaren erantzunetako behin-behineko `adb1` eroteko administrazio-balioak eskuratu, eta gero honako administrazio-interfaze-erreqiak exekuta.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Une honetan, edozein nodoko `5432` edo `9000` porta idatzi eta zatiketa-bideratzearen eta objektu-mailaren bidez nodoen arteko iraunkortasuna automatikoki beteko da; negozio aldetik aurrealdean laugarren mailako karga-repartitzaile arrunta lotu eta kanpo sarrera bakarra eskaini daiteke.

## Eszenatoki 2: Papeleen arabera banatutako biltegiratze-kalkulu bereiztutako klustera

Eraketa-igorera hazten jarraitzen badu, egoera-dun biltegiratzea eta egoera-oraindik ez den kalkulu-sarrera bereizita deitu daitezke, maila bakoitzak berez hedatu edo murrizten duena.

- Protojoko-ate egoera-oraindik ez den bakartua (adib. nodo 4 `10.0.0.4`):

  `node.nt`-n tokiko biltegiratzea eta konsentsua itxi, eta bakio atzeko klusterari bideratzen den bide-zerrenda mantendu; konfigurazio-zezkuan `pg.nt` edo `s3.nt` jarri besterik ez.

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

- Asinhoko prentsio nodoa bakartua:

  Balio baxuko makinan `compact.nt` konfiguratu, eta `anydbd --roles compact` edo `anydb-compactd` epe-zerbitzaria exekutatu.

  LSM batzeketa eta zabor-bilketa lerroko kargu-nodotik kanpora eraman.

- Zentroen arteko TLS bikoitza indartu:

  Nodoek sare publikoaren bidez komunikatzen direnean, `node.nt`-ko `tls` atalean `peer_ca_cert`, `peer_cert` eta `peer_key` osoak konfiguratu behar dira, nodoen arteko QUIC autentifikazio bikoitza eta zigiztapena gaituaz.

- Linux-en NVMe zurruntasunez zuzenean idatzi:

  Produkzioko biltegiratze-nodoak `obj.nt`-ko `nvme_li`-n bloke gailu zurruntasunaren bidea adieraz dezakete.

  Lehen aldiz huts zurruntasuneko diskoa hasieratzean, `--roles obj --init-raw-cluster <32-bit hamaseitariko kluster-identifikatzailea> --init-raw-device <gailu-nagusia:gailu-sekundarioa:byte-zenbakia>` bidez gailuaren nortasuna esplizituki onartu behar da, sistema-diskoa akatsen idatzi ez dadin.

## Hurrengo urratsak

- [Hasierapena eta balio-kudeaketa](./init.md): Klusterreko nodoetan `admin_uds` eta `anydb init` bidez motor guztien hasierapen bateratua burutu.
- [PostgreSQL ezarpena eta baimenak](../pg/provision.md): Datu-basearekin konektatu, anitza erakusten duen baliabideak kudeatu, integratutako hedapenak erabili eta erabilera kontsultatu.
- [Objektu-biltegiratze ezarpena eta deitzea](../storage/provision.md): Sarbide-ak eskuratu eta AWS CLI edo SDK bidez objektuak irakurri/idatzi.
- [Objektu-biltegiratzearen lerroko hedapena eta erabilerak](../storage/ops.md): Aurrekista, hedapena beroan, pisu-bideratzea eta huts egitea mantsotasunez.
- [Funtzioen exekuzio-denbora ezarpena eta deitzea](../fn/provision.md): Funtzioak deitu, gakoak kudeatu eta trukatzaileak konfiguratu.
- [Konfigurazio-fitxategien erreferentzia](./config.md): `.nt` konfigurazio-fitxategi guztien eta ingurune-aldagaien azalpen osakoa ikusi.
- [Arkitektura orokorra](../arch/overview.md): mailazko diseinua, tenant anitako gobernantza eta mailen integrazio modua (xehetasunez, [Objektu-biltegirako maila](../arch/storage.md) eta [Datu-base erlazionaleko maila](../arch/db.md) ikusi).
