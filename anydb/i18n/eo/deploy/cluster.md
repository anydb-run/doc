# Produktajna amasaro

De unuajna maŝino al produktajna amasaro, sen bezono ŝanĝi imagojn aŭ enigi eksterajn koordinatorajn komponentojn.

Sufiĉas prepari [NestedText](https://nestedtext.org/) agordan direktorion por ĉiu gastigilo kaj meti ĝin en `/etc/anydb`, por deploji tri-nodan simetrian alte disponan amasaron, aŭ plu dividi laŭ roloj en stokon-komputon apartigantan arkitekturon.

La produktajna medio samtempe subtenas du instalan metodojn: eltendi Linux-duajnan pakaĵon per GitHub Releases kaj doni ĝin al systemd por administrado, aŭ rekte uzi oficialan Docker-imagon por ruli kontejon.

## Instali la duajnaron (rekomendita por produktajna nuda maŝino)

La jena ekzemplo eltendas la korespondan arkitekturan prematan pakaĵon de GitHub Releases kaj kontrolas la SHA-256 resumon. Bonvolu anstataŭi `VERSION` per celo-eldona versinumero (ekz. `v0.1.0`) kaj `ARCH` per `x86_64` aŭ `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

La premata pakaĵo estas unue malpakita en la `anydb/` subdirektorion, por eviti polui la nunezan laboran direktorion. La interna strukturo estas jena:

- `anydb/anydbd`: servflanka ĉefprogramo
- `anydb/anydb`: komandlinia kliento kaj operac-administra ilo
- `anydb/conf/`: defaŭltan unuajnan agordan direktorion (kun `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: systemd-serva unuaĵa ŝablono
- `anydb/LICENSE`: malfermkoda permesilo

Instali la duajnaron, agordan direktorion kaj systemd-servan unuaĵon al sistemojaj vojoj, kaj krei datan direktorion:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

En produktajna medio, bonvolu per `/etc/default/anydb` aŭ systemd-superrida dosiero (`sudo systemctl edit anydb`) agordi `ANYDB_POSTGRESQL_PASSWORD`, por eviti hardkodigi la pasvorton en la unuaĵan dosieron; la radik-lokatenan `adb1` administran jeton bonvolu akiri per `anydb init` post la unua deplojo.

Por la signifo kaj defaŭltaj valoroj de ĉiu agordodosiera kampo, vidu [Agordodosieran referencon](./config.md).

## Pordo- kaj retplanado

Krom la eksteraj pordoj (`5432`, `9000`, `9187`), inter-noda QUIC-komunikado okupos tri konsecutivajn UDP-pordojn komence de `peer_listen` (defaŭlte `9200` ĝis `9202`).

Antaŭ deplojo, bonvolu malfermi ĉi tiun serion da UDP-pordoj en la amasara interneta fajrmuraro.

`admin_listen` provizas sanan kontrolon, monitorajn indicojn kaj administran interfacojn. En produktajna medio, bonvolu ligi al interneta aŭ loĝmaŝina adreso, por eviti rektan eksterigon al la publikreto.

## Scenaro 1: Tri-noda simetria alte dispona amasaro

Supozu ke tri internretaj gastigiloj estas `10.0.0.1` (Nodo 1), `10.0.0.2` (Nodo 2), `10.0.0.3` (Nodo 3), kiuj komune formas tria-kopieca atesta konsento kaj `2+1` erarkoda objektpulo, tolerante ununodan ĉeson sen datumperdo aŭ servaĵrompo.

Kreiu agordan direktorion `./conf` sur Nodo 1 kaj skribu la sekvajn kvar dosierojn:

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

Sur Nodo 2 kaj Nodo 3, uzu saman direktorion, nur ŝanĝante en `node.nt` la `node_id`, `admin_listen` kaj `peer_listen` respektive al Nodo 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) kaj Nodo 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

La tri gastigiloj lanĉas la servon per iu ajn el la sekvaj metodoj.

Metodo A: Nuda maŝina systemd-lanĉo

Kopiu la agordon al `/etc/anydb`, skribu la datumbazan pasvorton en `/etc/default/anydb`, tiam lanĉu:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Oni ankaŭ povas rekte provi la lanĉkomandon en la antaŭplano:

```sh
anydbd --conf-dir /etc/anydb
```

Metodo B: Docker-konteja lanĉo

Sur ĉiu el la tri gastigiloj montu la lokajn agordan kaj datan direktoriojn, kaj lanĉu la kontejon en gastigila reto-reĝimo:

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

Post kiam ĉiuj tri nodoj lanĉiĝis, kontrolu la nodan pretstaton kaj atestan konsenton-staton:

Unue akiru administrajn kreadojn el la unufoja radik-tenanta `adb1`-jeto en la nodo-respondo, poste efiku la sekvajn administrajn interfacajn enketojn.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Tiam, skribo de datumaĵoj al la `5432` aŭ `9000` pordo de ajna nodo aŭtomate plenumos transnodan daŭraron per fragmenta vojaĵo kaj objektaŭgo; la negoce, ligante normalan kvarŝtupan ŝarĝekvilibrilon antaŭe, povas eksterigi unuecan enirejon.

## Scenaro 2: Laŭroloj dividita en stokon-komputon apartigatan amasaron

Kiam la negoce prena-vojo daŭre kreskas, oni povas malsame deploji statan stokadon kaj nestatan komputan enirejon, ĉiu aŭtonome etaleblas.

- Sendependa nestata protokola pordego (ekz. Nodo 4 `10.0.0.4`):

  En `node.nt`, malŝaltu lokan stokadon kaj konsenton, tenu nur la vojan liston indikan al la malantaŭa amasaro, kaj en la agorda direktorio metu nur `pg.nt` aŭ `s3.nt`.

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

- Sendependa asinkrona densiga nodo:

  Sur malkostega maŝino agordu `compact.nt`, rulu `anydbd --roles compact` aŭ la sendependan gardan procezon `anydb-compactd`.

  Movu la LSM-fandiĝon kaj ruban forigon for de la enreta demandanta nodo.

- Trans-lokcentra reciproka TLS-fortigo:

  Kiam nodoj interkomunikas tra la publikreto, necesas en la `tls` sekcio de `node.nt` agordi plenan `peer_ca_cert`, `peer_cert` kaj `peer_key`, por aktivigi internodan QUIC-reciprokan atestadon kaj ĉifradon.

- Linux nuda NVMe rekta skribo:

  Produktaj stokaj nodoj povas deklari nudan blokmaŝinan vojon en `nvme_li` de `obj.nt`.

  Por unuan-foja iniciigado de blanka nuda disko, necesas per `--roles obj --init-raw-cluster <32-bita heksadecimala amasara identigilo> --init-raw-device <ĉefa-dispozicio:sekunda-dispozicio:bytero-nombro>` eksplicite aprobi la ekipaĵan identon, por eviti faldon skribi al la sistemo-disko.

## Sekvaj paŝoj

- [Iniciigado kaj kreditaĵa administrado](./init.md): Plenumu unuecan tutmotoran iniciigadon sur amasarnodoj tra `admin_uds` kaj `anydb init`.
- [PostgreSQL provizado kaj permesoj](../pg/provision.md): Konektu al la datumbazo, admintru plurorganizaciajn resursojn, uzu enkonstruitajn etendojn kaj enketu uzon.
- [Objekta stokado provizado kaj deplojo](../storage/provision.md): Akiru aliro-ŝlosilojn kaj legu/skribu objektojn per AWS CLI aŭ SDK.
- [Objekta stokado enreta etendo kaj operado](../storage/ops.md): Prekontrolo, varmetodo etendo, peza-kaŝa trafika diverto kaj dolĉa malplenigo.
- [Funkcia rulumtempa provizado kaj deplojo](../fn/provision.md): Deploju funkciojn, admintru ŝlosilojn kaj agordu kaŝilojn.
- [Agordodosieran referencon](./config.md): Konsultu plenan priskribon de ĉiuj `.nt` agordodosieroj kaj medio-variabloj.
- [Superrigardo pri la Arkitekturo](../arch/overview.md): kompreni la etalan desegnon, la multutenantan administradon kaj la interligon de la diversaj niveloj (vidu detale [la objekta-stoka nivelo](../arch/storage.md) kaj [la rilacia-datumbaza nivelo](../arch/db.md)).
