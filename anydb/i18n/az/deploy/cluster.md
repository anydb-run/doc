# İşlək klaster

Tək makindən işlək klasterə keçid zamanı heç bir görüntünün dəyişdirilməsi və ya xarici koordinasiya komponentinin əlavə edilməsi tələb olunmur.

Hər host üçün bir [NestedText](https://nestedtext.org/) konfiqurasiya qovluğu hazırlayıb onu `/etc/anydb` yerləştmək kifayətdir – belə şəkildə üçdüyünlü simmetrik yüksək əlçatanlıq klasteri qura, ya da rola görə saxlama–hesablama fasiləsi arxitekturasına bölmək mümkündür.

İşlək mühit eyni anda iki quraşdırma üsulunu dəstəkləyir: GitHub Releases vasitəsilə Linux binar paketini endirib systemd vasitəsilə idarə etdirmək və ya rəsmi Docker görüntüsü ilə konteyner işlətmək.

## Binarın quraşdırılması (işlək xam maşın üçün tövsiyə olunur)

Aşağıdakı nümunə GitHub Releases-dən uyğun arxitekturaya aid sıxılmış paketi endirir və SHA-256 xülasəsini yoxlayır; lütfən, `VERSION`-i hədəf buraxılış nömrəsi ilə (məsələn, `v0.1.0`), `ARCH`-ı isə `x86_64` və ya `aarch64` ilə əvəz edin:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

Sıxılmış paket birmənalı şəkildə `anydb/` alt qovluğuna açılır, cari iş qovluğunun çirklənməsinin qarşısı alınır; daxili strukturu aşağıdakı kimidir:

- `anydb/anydbd`: server tərəfi əsas proqram
- `anydb/anydb`: komuta sətri müştərisi və əməliyyat alətləri
- `anydb/conf/`: defolt tək makin konfiqurasiya qovluğu (`node.nt`, `obj.nt`, `pg.nt`, `s3.nt` daxildir)
- `anydb/anydb.service`: systemd xidmət vahidi şablonu
- `anydb/LICENSE`: açıq mənbə lisenziyası

Binarı, konfiqurasiya qovluğunu və systemd xidmət vahidini sistem yollarına quraşdırın və məlumat qovluğunu yaradın:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

İstehsal mühitində `ANYDB_POSTGRESQL_PASSWORD`-u `/etc/default/anydb` və ya systemd üstünlük faylı (`sudo systemctl edit anydb`) vasitəsilə quraşdırın, şifrəni vahid faylində sabit kod kimi qeydiyyatdan çıxarmayın; kök icarəçi `adb1` idarəetmə tokenini ilk quraşdırmadan sonra `anydb init` vasitəsilə əldə edin.

Konfiqurasiya fayllarının sahə məna və defolt qiymətləri [Konfiqurasiya faylları istinadı](./config.md)-da göstərilir.

## Portlar və şəbəkə planlaşdırması

Xarici portlar (`5432`, `9000`, `9187`) ilə yanaşı, düyünlərarası QUIC kommunikasiyası `peer_listen`-dən başlayan ardıcıl üç UDP portunu (defolt `9200` dan `9202`-yə) işğal edir.

Quraşdırmadan əvvəl klaster daxili şəbəkə firewall-də bu UDP portlar qrupunu açıq qoyun.

`admin_listen` sağlam qeyd yoxlaması, monitorinq göstəriciləri və idarəetmə interfeysini təmin edir; işlək mühitdə daxili şəbəkə və ya yerli makin ünvanına bağlayın, ictimai internetə birbaşa açıq qoymayın.

## Senario 1: Üçdüyünlü simmetrik yüksək əlçatanlıq klasteri

Üç daxili şəbəkə hostunun sırası ilə `10.0.0.1` (düyün 1), `10.0.0.2` (düyün 2), `10.0.0.3` (düyün 3) olduğunu fərz edin; onlar birlikdə üç nüsxəli şahid konsensusu və `2+1` parçalanmış kod obyektlər hovuzunu təşkil edir, tək düyünün qəza halında heç bir məlumat itkisi və xidmət kəsilməsi olmadan davam edir.

Düyün 1-də `./conf` konfiqurasiya qovluğunu yaradın və aşağıdakı dörd faylı yazın:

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

Düyün 2 və düyün 3-də eyni qovluğu istifadə edin, yalnız `node.nt`-dəki `node_id`, `admin_listen` və `peer_listen`-i müvafiq olaraq düyün 2 üçün (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) və düyün 3 üçün (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`) dəyişdirin.

Üç hostda xidməti aşağıdakı üsullardan istənilən bir ilə işə salın.

Üsul A: Xam maşında systemd ilə işə salma

Konfiqurasiyanı `/etc/anydb`-a kopyalayın, `/etc/default/anydb`-də məlumat bazası şifrəsini yazdıqdan sonra işə salın:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Əvvəlki cəbhədə işə salma əmrlərini birbaşa yoxlaya bilərsiniz:

```sh
anydbd --conf-dir /etc/anydb
```

Üsul B: Docker konteyneri ilə işə salma

Üç hostda yerli konfiqurasiya və məlumat qovluqlarını ayrı-ayrılıqda bağlayın və host şəbəkə rejimi ilə konteyneri işə salın:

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

Bütün üç düyün işə salındıqdan sonra, düyün hazırlıq vəziyyətini və şahid konsensusu vəziyyətini yoxlayın:

Əvvəlcə düyün cavabındakı bir dəfəlik kök icarəçi `adb1` tokenindən idarəetmə sənədlərini əldə edin, sonra aşağıdakı idarəetmə interfeysi sorğularını icra edin.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Bu məqamda istənilən düyünün `5432` və ya `9000` portuna yazılan məlumatlar parça marşrutlaşdırma və obyektlər qatı vasitəsilə düyünlərarası davamlılıq avtomatik təmin edilir; biznes tərəfi ön cəbhədə adətən dördüncü qat yük balansı ilə ümumi bir giriş təmin edə bilər.

## Senario 2: Rola görə saxlama–hesablama fasiləsi klasterinə bölmə

İş yükü artırdaqca, vəziyyətli saxlama və vəziyyətsiz hesablama girişini ayrı-ayrılıqda quraşdırmaq və hər qatı müstəqil şəkildə genişləndirmək və ya məhdudlaşdırmaq mümkündür.

- Müstəqil vəziyyətsiz protokol qapısı (məsələn, düyün 4 `10.0.0.4`):

  `node.nt`-də yerli saxlama və konsensusu bağlayın, yalnız arxa klasterə yönəldən marşrut siyahısını saxlayın və konfiqurasiya qovluğunda yalnız `pg.nt` və ya `s3.nt` yerləşdirin.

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

- Müstəqil asinxron sıxışdırma düyünü:

  Aşağı xərc makində `compact.nt` konfiqurasiyası yaradın, `anydbd --roles compact` və ya müstəqil daemon proqramı `anydb-compactd` işlədin.

  LSM birləşməsi və zibil toplayıcıyı onlayn sorğu düyünlərindən çıxarın.

- Otaqlararası ikiyönlü TLS gücləndirməsi:

  Düyünlər ictimai internet üzərində kommunikasiya qurduqda, `node.nt`-dəki `tls` bölməsində tam `peer_ca_cert`, `peer_cert` və `peer_key` konfiqurasiyası edilməlidir; beləliklə düyünlərarası QUIC ikiyönlü avtentifikasiyası və şifrələmə aktivləşdirilir.

- Linux-da xam NVMe birbaşa yazma:

  İstehsal saxlama düyünləri `obj.nt`-dəki `nvme_li` sahəsində xam blok cihaz yolunu elan edə bilər.

  Boş xam diski ilk dəfə təşkil etdikdə, `--roles obj --init-raw-cluster <32rəqəmli heksadesimal klaster identifikatoru> --init-raw-device <əsas_cihaz_nömrəsi:icə_cihaz_nömrəsi:bayt_sayı>` vasitəsilə cihaz kimliyini açıq şəkildə təsdiqləməklə, sistem diskinə yanlış yazı qarşısını alın.

## Növbəti addımlar

- [İnitsializasiya və sənəd idarəetməsi](./init.md): Klaster düyünlərində `admin_uds` və `anydb init` vasitəsilə bütün mühərlər üçün vahid initsializasiyanı tamamlayın.
- [PostgreSQL qeydiyyatı və icazələri](../pg/provision.md): Məlumat bazasına qoşulma, çoxtəşkilatlı resursların idarəetməsi, daxili genişləndirmələrdən istifadə və istifadə həcmi sorğuları.
- [Obyektlər saxlanma qeydiyyatı və quraşdırma](../storage/provision.md): Ehtiyat açarlarını əldə edin və AWS CLI və ya SDK vasitəsilə obyektləri oxuyun/yazın.
- [Obyektlər saxlanma onlayn genişləndirmə və əməliyyat](../storage/ops.md): Əvvəlcədən yoxlama, istilik genişləndirmə, çəki balansı və səlis boşaltma.
- [Funksiyalar icra vaxtı qeydiyyatı və quraşdırma](../fn/provision.md): Funksiyaların quraşdırılması, açarların idarəetməsi və tetikləyicilərin konfiqurasiyası.
- [Konfiqurasiya faylları istinadı](./config.md): Bütün `.nt` konfiqurasiya fayllarının və mühit dəyişənlərinin tam təsviri üçün baxın.
- [Arxitektura icmalı](../arch/overview.md): qatlı dizayn, çoxkirayəli idarəetmə və qatların inteqrasiya üsulları ilə tanış olun (ətraflı: [Obyekt saxlama qatı](../arch/storage.md) və [Relyasiya verilənlər bazası qatı](../arch/db.md)).
