# Produkcijski cluster

Prehod iz samostojne namestitve v produkcijski cluster poteka brez menjave slik ali uvedbe zunanjih koordinacijskih komponent.

Za vsak gostitelj je treba pripraviti le konfiguracijsko mapo [NestedText](https://nestedtext.org/) in jo prenesti v `/etc/anydb`; s tem je mogoče razporediti tri-vozliščni simetrično visoko razpoložljiv cluster ali pa arhitekturo še razčleniti po vlogah v ločeno shranjevanje in računanje.

V produkcijskem okolju je podprtih dveh načinov namestitve: prenos binarne datoteke Linux prek GitHub Releases z upravljanjem s systemd ali pa neposredno zagon kontejnerja z uradno Docker sliko.

## Namestitev binarne datoteke (priporočeno za goli metal v produkciji)

Spodnji primer prenese stiskano datoteko za ustrezno arhitekturo s GitHub Releases in preveri SHA-256 povzetek; spremenite `VERSION` v ciljno različico izdaje (npr. `v0.1.0`) in `ARCH` v `x86_64` ali `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Stiskano datoteko odvijte v podrejeni mapi `anydb/`, da ne bi onesnažili trenutne delovne mape; notranja struktura je naslednja:

- `anydb/anydbd`: glavni strežniški program
- `anydb/anydb`: ukaznorednijski odjemalnik in orodja za upravljanje in vzdrževanje
- `anydb/conf/`: privzeta konfiguracijska mapa za samostojno namestitev (vsebuje `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: predlog servisne enote systemd
- `anydb/LICENSE`: odprtokodna licenca

Namestite binarno datoteko, konfiguracijsko mapo in systemd servisno enoto v sistemske poti ter ustvarite podatkovno mapo:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

V produkcijskem okolju nastavite `ANYDB_POSTGRESQL_PASSWORD` prek `/etc/default/anydb` ali s pomočjo systemd nadomestne datoteke (`sudo systemctl edit anydb`), da izognete trdemu kodiranju gesla v servisni enoti; skrbniški žeton korenega najemnika `adb1` po prvi namestitvi pridobite z ukazom `anydb init`.

Pomen in privzete vrednosti polj v konfiguracijskih datotekah so opisani v [Referenci konfiguracijskih datotek](./config.md).

## Načrtovanje portov in omrežja

Poleg zunanjih portov (`5432`, `9000`, `9187`) komunikacija QUIC med vozlišči zahteva tri zaporedne UDP porte, ki se začnejo s `peer_listen` (privzeto od `9200` do `9202`).

Pred razporedditvijo omrežite ta nabor UDP portov v požarni zidu notranjega omrežja clusterja.

`admin_listen` zagotavlja preverjanje zdravja, merilne kazalnike in skrbniški vmesnik; v produkcijskem okolju ga povežite na notranji ali lokalni naslov, da se izognete neposredni izpostavljenosti javnemu omrežju.

## Scenarij 1: Simetrično visoko razpoložljiv cluster s tremi vozlišči

Privzemimo tri notranje gostitelje: `10.0.0.1` (vozlišče 1), `10.0.0.2` (vozlišče 2) in `10.0.0.3` (vozlišče 3), ki skupaj sestavljajo bazen s trikratkimi kopijami, pričevalskim konsenzom in kodo za popravilo izgub `2+1`, kar omogoča delovanje brez izgube podatkov in prekinitve storitve ob padcu enega vozlišča.

Na vozlišču 1 ustvarite konfiguracijsko mapo `./conf` in vanjo vnesite naslednje štiri datoteke:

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

Na vozlišču 2 in 3 uporabite isto mapo; v `node.nt` spremenite samo `node_id`, `admin_listen` in `peer_listen` – za vozlišče 2 v (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) in za vozlišče 3 v (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Na vseh treh gostiteljih storitev zaženite s katerimkoli od naslednjih načinov.

Način A: zagon prek systemd na golom metalu

Konfiguracijo kopirajte v `/etc/anydb`, v `/etc/default/anydb` vnesite geslo baze podatkov, nato zaženite:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Zagon lahko neposredno preverite v prvi planu:

```sh
anydbd --conf-dir /etc/anydb
```

Način B: zagon prek Docker kontejnerja

Na vsakem od treh gostiteljev poveži lokalno konfiguracijsko in podatkovno mapo, kontejner pa zaženite v gostiteljskem omrežnem načinu:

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

Ko so vsa tri vozlišča zagnana, preverite pripravljenost vozlišč in stanje pričevalskega konsenza:

Najprej iz enkratnega žetona korenega najemnika `adb1` v odzivu vozlišča pridobite skrbniške verodajnike, nato izvedite naslednje poizvedbe skrbniškega vmesnika.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Zapis podatkov na poljuben port (`5432` ali `9000`) kateregakoli vozlišča se samodejno trajno shrani med vozlišči prek usmerjanja fragmentov in objektnega sloja; poslovna stranka v prednji konici poveže navaden štirismerni uravnavalec obremenitve in s tem ponudi enotno zunanje vstopno mesto.

## Scenarij 2: Cluster, razdeljen po vlogah v ločeno shranjevanje in računanje

Ko poslovna pretočnost narašča, je mogoče shranjevanje s stanjem ločiti od računalniških vstopnih točk brez stanja in vsak sloj samostojno skalirati.

- Samostojen protokolski odprti brez stanja (npr. vozlišče 4 `10.0.0.4`):

  V `node.nt` onemogočite lokalno shranjevanje in konsenz, obdržite le seznam usmeritev k ozadnemu clusterju, v konfiguracijski mapi pa imejte samo `pg.nt` ali `s3.nt`.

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

- Samostojno asinhrono stiskanje vozlišča:

  Na poceni stroju konfigurirajte `compact.nt` in zaženite `anydbd --roles compact` ali ločeno nadzornik `anydb-compactd`.

  Združevanje LSM in odstranjevanje neuporabnih podatkov prestavite iz vozlišč za neprekinjene poizkave.

- Obojmenski TLS med podatkovnimi centri:

  Ko vozlišča komunicirajo prek javnega omrežja, morate v odseku `tls` datoteke `node.nt` konfigurirati popolna `peer_ca_cert`, `peer_cert` in `peer_key`, s čimer omogočite obojmensko preverjanje identitete in šifriranje QUIC med vozlišči.

- Neposredno pisanje na goli NVMe pod Linuxom:

  Vozlišča za shranjevanje v produkciji lahko v `nvme_li` datoteke `obj.nt` določijo pot do goli blok naprave.

  Prvič prazno goli diskovno napravo inicializirajte z izrecnim potrditvijo identitete naprave prek `--roles obj --init-raw-cluster <32-mestna šestnajsterična oznaka clusterja> --init-raw-device <glavna_napreda:podrejena_napreda:štilo_bajtov>`, da se izognete nenamernemu pisanju na sistemski disk.

## Naslednji koraki

- [Inicializacija in upravljanje verodajnikov](./init.md): z `admin_uds` in `anydb init` na vozlišču clusterja izvedite enotno inicializacijo vseh motorjev.
- [Provisioniranje in dovoljenja za PostgreSQL](../pg/provision.md): povezovanje z bazo podatkov, upravljanje virov več organizacij, uporaba vgrajenih razširitev in poizvedba porabe.
- [Provisioniranje in razporedditev objektnega shranjevanja](../storage/provision.md): pridobite dostopne ključe in s pomočjo AWS CLI ali SDK berite ter pišite objekte.
- [Online širjenje in vzdrževanje objektnega shranjevanja](../storage/ops.md): predhodni pregled, toplo skaliranje, usmerjanje prometa s tehtno vrednostjo in nežno izpraznitev.
- [Provisioniranje in razporedditev funkcij](../fn/provision.md): razporedditev funkcij, upravljanje ključev in konfiguriranje sprožilcev.
- [Referenca konfiguracijskih datotek](./config.md): popolne navodila za vse `.nt` konfiguracijske datoteke in spremenljivke okolja.
- [Arhitekturni pregled](../arch/overview.md): spoznavanje delitve na plasti, upravljanja večnajemniškega okolja ter načina integracije posameznih plasti (podrobneje v [plasti za shranjevanje objektov](../arch/storage.md) in [plasti relacijskih baz podatkov](../arch/db.md)).
