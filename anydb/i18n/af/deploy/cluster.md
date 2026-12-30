# Aanlyn-kluster

Van 'n enkele masien na 'n aanlyn-kluster, sonder om beelde te vervang of eksterne kordineringskomponente in te bring.

Bereid slegs 'n [NestedText](https://nestedtext.org/) konfigurasiedirek vir elke gasheer toe en plaas dit by `/etc/anydb`, en jy kan 'n drie-node simmetriese hoë-beskikbare kluster implementeer, of dit verder volgens rol verdeel na 'n geskeide stowage-en-berekening-argitektuur.

Die aanlynomgewing ondersteun gelyktydig twee installasietogange: laai 'n Linux-binêre pakket via GitHub Releases af en laat systemd dit verseker, of gebruik die amptelike Docker-beeld direk om konteiners te uitvoer.

## Binêre installasie (aanbeveel vir aanlyn bare-metal)

Die onderstaande voorbeeld laai die arfief vir die aangeepte argitektuur via GitHub Releases af en verifieer die SHA-256-vertekening. Vervang `VERSION` met die teiken-uitgawegetal (bv. `v0.1.0`) en `ARCH` met `x86_64` of `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Die arfief word uniform in die `anydb/` subdirek uitpak om die huidige werkliggaam te beskerm; die interne struktuur is as volg:

- `anydb/anydbd`: bediener-hoofprogram
- `anydb/anydb`: opdragtelyn-klient en bedryfs- en onderhoudsinstrumente
- `anydb/conf/`: verstelde enkele-node konfigurasiedirek（bevat `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`）
- `anydb/anydb.service`: systemd-diens-eenheid-sjabloon
- `anydb/LICENSE`: oopbron-lisensie

Installeer die binêre, konfigurasiedirek en systemd-diens-eenheid in die stelselpaaie, en skep die data-direk:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Stel in produksieomgewings `ANYDB_POSTGRESQL_PASSWORD` via `/etc/default/anydb` of 'n systemd-oorsteurbestand (`sudo systemctl edit anydb`) in sodat wagwoorde nie in die eenheidbestand hardgekodeer word nie; die `adb1` wortelhuurder-bestuursteken word na die eerste implementering via `anydb init` verkry.

Vir veldbetekenis en verstelde waardes van konfigurasiebestande, sien [Konfigurasiebestand-verwysing](./config.md).

## Poorte en netwerkbeplanning

Behalwe die eksterne poorte（`5432`, `9000`, `9187`）gebruik tussen-node QUIC-kommunikasie drie aaneenlopende UDP-poorte wat begin by `peer_listen`（verstel: `9200` tot `9202`）.

Maak voor implementering hierdie groep UDP-poorte oop in die kluster se interne-netwerk-vuurmuur.

`admin_listen` verskaf gesondheidskontroles, toetsmetings en bestuurskoppelvlakke; koppel dit in aanlynomgewings aan 'n interne of plaaslike adres om dit nie direk aan die publieke netwerk te blootstel nie.

## Scenario 1: Drie-node simmetriese hoë-beskikbare kluster

Stel dat drie interne-netwerk-gashere onderskeidelik `10.0.0.1`（node 1）、`10.0.0.2`（node 2）en `10.0.0.3`（node 3）is, wat saam 'n driedubbele getui-konsensus en `2+1` erasure-code-objekpool vorm, wat 'n enkele-node-storing sonder dataverlies of diensonderbreking verdra.

Skep op node 1 'n konfigurasiedirek `./conf` en skryf die volgende vier bestande daarin:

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

Gebruik op node 2 en node 3 dieselfde direk, maar verander slegs `node_id`, `admin_listen` en `peer_listen` in `node.nt` na onderskeidelik node 2（`2`, `10.0.0.2:9187`, `10.0.0.2:9200`）en node 3（`3`, `10.0.0.3:9187`, `10.0.0.3:9200`）.

Begin die diens op die drie gashere met een van die volgende toegange.

Weg A: Bare-metal systemd-opstart

Kopieer die konfigurasie na `/etc/anydb`, skryf die databasiswagwoord in `/etc/default/anydb` en begin dan:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Jy kan ook die opstartopdrag direk in die voorgrond verifieer:

```sh
anydbd --conf-dir /etc/anydb
```

Weg B: Docker-konteiner-opstart

Munteer op elke gasheer onderskeidelik die plaaslike konfigurasie- en data-direkte, en begin die konteiner in gasheer-netwerk-modus:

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

Ná al drie nodes opgestart het, verifieer die node-gereedheidsstatus en die getui-konsensusstatus:

Verkry eers bestuurkredensies met die eenmalige `adb1` wortelhuurder-teken uit die node-antwoord, en voer dan die volgende bestuurskoppelvlak-navrae uit.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Wanneer data na `5432` of `9000` op enige node geskryf word, vind outomatiese tussen-node duursaamheid plaas via skyfeling-roetine en die objektlaag; bedryfskant kan 'n konvensionele vierlaag-belastingbalanseerder aan die voorkant koppel om 'n eenvormige eksterne ingang te verskaf.

## Scenario 2: Volgens rol verdeel na 'n geskeide stowage-en-berekening kluster

Wanneer besigheidsdeurlating verder toeneem, kan toestand-hawende stowage en toestandlose berekening-ingange apart geïmplementeer word, met onafhanklike op- en afkalandering per laag.

- Onafhanklike toestandlose protokol-gateway（bv. node 4 `10.0.0.4`）:

  Sluit in `node.nt` plaaslike stowage en konsensus af, behou slegs die roetelys na die agterste kluster, en plaas slegs `pg.nt` of `s3.nt` in die konfigurasiedirek.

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

- Onafhanklike assinkronie compacteer-node:

  Konfigureer `compact.nt` op 'n lae-koste masien en voer `anydbd --roles compact` of die onafhanklike hoederproses `anydb-compactd` uit.

  Verwyder LSM-samevoeging en afvalherwinning uit die aanlyn-vraagnodes.

- Tussensaal wederkerige TLS-versterking:

  Wanneer nodes oor die publieke netwerk kommunikeer, moet 'n volledige `peer_ca_cert`, `peer_cert` en `peer_key` in die `tls`-blok van `node.nt` konfigureer word om QUIC-wederkerige sertifisering en versleuteling tussen nodes aktief te maak.

- Linux blote NVMe-regskaif:

  Produksie-stowagenodes kan in `nvme_li` van `obj.nt` 'n blote blok-toestelpad verklaar.

  By die eerste initialisering van 'n leë blote skif, moet die toestelidentiteit uitdruklik gesanctioneer word met `--roles obj --init-raw-cluster <32-heksademiese kluster-ID> --init-raw-device <hoof-toestelnommer:sub-toestelnommer:bytegetal>` om onbedoelde skryf na die stelselskif te vermy.

## Volgende stappe

- [Initialisering en kredensiebeheer](./init.md): Voltooi die uniforme initialisering van alle enjins op klusternodes via `admin_uds` en `anydb init`.
- [PostgreSQL-aktivering en regte](../pg/provision.md): Koppel aan die databasis, bestuur multi-organisasie-bronne, gebruik ingeboude uitbreidings en raadpleeg gebruiksvolume.
- [Objekstowage-aktivering en implementering](../storage/provision.md): Verkry toegangssleutels en lees/skryf objekte via AWS CLI of SDK.
- [Objekstowage-aanlyn-uitbreiding en bedryf](../storage/ops.md): Voorkontroles, warm-uitbreiding, gewig-afleiding en soepele ontlading.
- [Funksie-uitvoeromgewing-aktivering en implementering](../fn/provision.md): Implementeer funksies, bestuur sleutels en konfigureer triggers.
- [Konfigurasiebestand-verwysing](./config.md): Raadpleeg die volledige dokumentasie van alle `.nt` konfigurasiebestande en omgewingsveranderlikes.
- [Argitektuur-opsomming](../arch/overview.md): Verstaan die gelaagde ontwerp, multitennant-bestuur en integrasie van elke laag (sien [Objiekberginglaag](../arch/storage.md) en [Relasionele databasislaag](../arch/db.md)).
