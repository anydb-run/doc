# Produkční cluster

Přechod ze jednotlivého stroje na produkční cluster nevyžaduje výměnu obrazu ani zavádění externích koordinačních komponent.

Stačí pro každého hostitele připravit jeden adresář s konfigurací [NestedText](https://nestedtext.org/) a umístit jej do `/etc/anydb`, a lze tak nasadit tříuzlový symetrický vysoce dostupný cluster nebo ho dále rozčlenit na architekturu se separovaným úložištěm a výpočtem podle rolí.

Produkční prostředí podporuje současně dva způsoby instalace: stáhnutí binárního balíčku pro Linux přes GitHub Releases a svěření do péče systemd, nebo přímý provoz kontejneru pomocí oficiálního Docker obrazu.

## Instalace binárky (doporučeno pro produkční holý stroj)

Následující příklad stáhne komprimovaný soubor pro danou architekturu z GitHub Releases a ověří SHA-256 souhrn. Nahraďte `VERSION` cílovou verzní značkou vydání (např. `v0.1.0`) a `ARCH` hodnotou `x86_64` nebo `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Komprimovaný soubor se uniformně rozbalí do podadresáře `anydb/`, aby nedošlo k znečištění aktuálního pracovního adresáře. Vnitřní struktura je následující:

- `anydb/anydbd`: hlavní serverová aplikace
- `anydb/anydb`: příkazový řádek klient a operační nástroj
- `anydb/conf/`: výchozí adresář s konfigurací pro jediný uzel (obsahuje `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: šablona systemd servisní jednotky
- `anydb/LICENSE`: open-source licence

Nainstalujte binárku, adresář s konfigurací a systemd servisní jednotku do systémových cest a vytvořte datový adresář:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

V produkčním prostředí nastavte `ANYDB_POSTGRESQL_PASSWORD` přes `/etc/default/anydb` nebo systemd soubor přepisu (`sudo systemctl edit anydb`), abyste se vyvarovali tvrdému zakódování hesla do souboru jednotky; správcovský token kořenového tenantu `adb1` získejte přes `anydb init` po prvním nasazení.

Význam a výchozí hodnoty polí jednotlivých konfiguračních souborů naleznete v [Referenci konfiguračních souborů](./config.md).

## Plánování portů a sítě

Kromě externích portů (`5432`, `9000`, `9187`) bude komunikace QUIC mezi uzly obsahovat tři po sobě jdoucí UDP porty počínaje `peer_listen` (výchozí `9200` až `9202`).

Před nasazením otevřete v firewallu vnitřní sítě clusteru tuto sadu UDP portů.

`admin_listen` poskytuje kontrolu stavu, metriky monitorování a správní rozhraní. V produkčním prostředí jej navážte na vnitrosíťovou nebo lokální adresu, abyste předešli přímé expozici do veřejné sítě.

## Scénář 1: Tříuzlový symetrický vysoce dostupný cluster

Předpokládejme, že tři interní hostitelé jsou `10.0.0.1` (uzel 1), `10.0.0.2` (uzel 2) a `10.0.0.3` (uzel 3) a společně tvoří třídílný konsenzus svědčení a objektový pool s korekčním kódováním `2+1`, který toleruje výpadok jednoho uzlu bez ztráty dat ani přerušení služby.

Na uzlu 1 vytvořte adresář s konfigurací `./conf` a zapište následující čtyři soubory:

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

Na uzlu 2 a uzlu 3 použijte stejný adresář a změňte pouze `node_id`, `admin_listen` a `peer_listen` v `node.nt` na hodnoty uzlu 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) a uzlu 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Službu na všech třech hostitelských strojích spusťte jedním z následujících způsobů.

Způsob A: spuštění přes systemd na holém stroji

Zkopírujte konfiguraci do `/etc/anydb`, zadejte heslo do databáze v `/etc/default/anydb` a spusťte službu:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Můžete také přímo v popředí ověřit příkaz pro spuštění:

```sh
anydbd --conf-dir /etc/anydb
```

Způsob B: spuštění Docker kontejneru

Na každém z tří hostitelských strojů připojte místní adresáře s konfigurací a daty a spusťte kontejner v režimu sítě hostitele:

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

Po spuštění všech tří uzlů ověřte připravenost uzlů a stav konsenzu svědčení:

Nejdříve z jednorázového tokenu kořenového tenantu `adb1` v odpovědi uzlu získejte správcovské přihlašovací údaje a poté proveďte následující dotazy správního rozhraní.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Napsání dat na port `5432` nebo `9000` libovolného uzlu se automaticky perzistuje napříč uzly přes rozdělování do segmentů a vrstvu objektů; na straně aplikace stačí na frontu navázat běžný čtyřvrstvý vyvažovač zátěže pro jednotný vnější vstupní bod.

## Scénář 2: Rozdělení clusteru podle rolí – separace úložiště a výpočtu

Pokud se propustnost aplikace dále zvyšuje, můžete stateful úložiště a stateless výpočetní vstupní bod nasadit odděleně s nezávislým škálováním jednotlivých vrstev.

- Samostatný stateless protokolová brána (např. uzel 4 `10.0.0.4`):

  V `node.nt` vypněte lokální úložiště a konsenzus, ponechte pouze seznam tras ukazujících na backend cluster a do adresáře s konfigurací dejte pouze `pg.nt` nebo `s3.nt`.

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

- Samostatný asynchronní kompresní uzel:

  Na levném stroji nakonfigurujte `compact.nt` a spusťte `anydbd --roles compact` nebo samostatný démon `anydb-compactd`.

  Přesunete slučování LSM a sběr odpadu z uzlů online dotazů.

- Zpevnění obousměrným TLS napříč datovými centry:

  Při komunikaci uzlů přes veřejnou síť je nutné v sekci `tls` souboru `node.nt` nakonfigurovat kompletní `peer_ca_cert`, `peer_cert` a `peer_key` pro zapnutí obousměrného ověření a šifrování QUIC mezi uzly.

- Přímý zápis do holého NVMe v Linuxu:

  Produkční úložné uzly mohou v `nvme_li` souboru `obj.nt` deklarovat cestu k holému blokovému zařízení.

  Při první inicializaci prázdného holého disku je nutno pomocí `--roles obj --init-raw-cluster <32místný_hexadecimální_identifikátor_clusteru> --init-raw-device <hlavní_číslo_zařízení:vedlejší_číslo_zařízení:počet_bajtů>` explicitně schválit identitu zařízení, aby nedošlo k náhodnému zápisu do systémového disku.

## Další kroky

- [Inicializace a správa přihlašovacích údajů](./init.md): na clusteru uzlu dokončete unifikovanou inicializaci všech engineů přes `admin_uds` a `anydb init`.
- [Zprovoznění a oprávnění PostgreSQL](../pg/provision.md): připojení k databázi, správa víceorganizačních zdrojů, použití vestavěných rozšíření a dotazování na využití.
- [Zprovoznění a nasazení Objektového úložiště](../storage/provision.md): získání přístupných klíčů a čtení/zápis objektů přes AWS CLI nebo SDK.
- [Online škálování a provoz Objektového úložiště](../storage/ops.md): předkontrola, horké škálování, řízení zátěže podle vah a plynulé vysušení.
- [Zprovoznění a nasazení Runtime pro funkce](../fn/provision.md): nasazení funkcí, správa klíčů a konfigurace spouštěčů.
- [Referenze konfiguračních souborů](./config.md): úplná dokumentace všech konfiguračních souborů `.nt` a proměnných prostředí.
- [Přehled architektury](../arch/overview.md)：Znalost vrstevnatého návrhu, správy multi-tenantu a způsobu integrace jednotlivých vrstev（viz podrobně [Vrstva objektového úložiště](../arch/storage.md) a [Vrstva vztahové databáze](../arch/db.md)）。
