# Arxitektura baxışı

AnyDB protokol qoşulmasını, funksiyalar işləmə mühitini, münasibətdərlik verilənlər bazasını və erasure kodu obyektlər saxlama sahəsini eyni proses əsasında birləşdirir və lazımi olduqda müstəqil şəkildə genişləndirilə bilən rol düyünlərinə bölür.

```mermaid
flowchart TD
  subgraph app["Funksiyalar işləmə mühiti və genişləndirmə xidmətləri"]
    direction LR
    WEB["DNS / Sertifikat / E-poçt<br>Lazımi olduqda aktivləşdirilir"]
    WK["Funksiyalar işləmə mühiti<br>Daxili workerd"]
    CRON["Dövri vəzifələr<br>pg_cron / tetikləyicilər"]
  end

  subgraph db["Verilənlər bazası və interfeys qatı"]
    direction LR
    PG["PostgreSQL protolu<br>pgvector / tam mətn axtarışı"]
    KV["Daşılmış açar-dəyər və tranzaksiyalar<br>LSM / iki səviyyəli hibrid kəş"]
    S3["S3 obyekt qapısı<br>9000"]
  end

  subgraph obj["Obyektlər saxlama qatı"]
    direction LR
    OBJ[("Erasure kodu obyektlər saxlama<br>Hierarxik sıxışdırma / onlayn isti genişləndirmə")]
    CON["QuePaxa konsens<br>MementoHash marşrutlaşdırma"]
  end

  subgraph base["Aşağı səviyyəli mühərrik"]
    direction LR
    HIO["hio asinxron mühit<br>io_uring / nüvəyə bağlama / əlaqənin yuxuya paslanması"]
    DISK["Saxlama mühiti<br>Yerli qovluq / Linux çılpaq NVMe"]
  end

  WEB --> WK
  CRON -. Oyanma .-> WK
  WK ==>|SQL oxu-yazma| PG
  WK ==>|Obyekt oxu-yazma| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topologiya üzvü .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Qatların sənəd naviqasiyası

- [Obyektlər saxlama qatı](./storage.md): S3 protokol uyğunluğu, erasure kodu, hierarxik sıxışdırma, isti genişləndirmə, konsens marşrutlaşdırma və çılpaq diska birbaşa yazma.
- [Münasibətdərlik verilənlər bazası qatı](./db.md): PostgreSQL uyğunluğu, obyektlər saxlamaya yönəlmiş açar-dəyər mühərriyi, iki səviyyəli kəş, vəziyyətsiz hesablama və daşılmış tranzaksiyalar.
- [Funksiyalar işləmə mühiti və genişləndirmə xidmətləri](./runtime.md): Daxili `workerd` funksiyalar işləmə mühiti, daşılmış dövrü vəzifələr, e-poçt, sertifikat və domen həll edilməsi.

## Qatların necə birləşdirildiyi

Qatlaşma çox mikro-xidmətin bir-birinə ötürməsi demək deyil. AnyDB iki mexanizm vasitəsilə bütün qabiliyyətləri vahid bütünə birləşdirir.

- Eyni proses birbaşa qoşulması və düyünlər arası şəffaf keçid:

  Tək maşın quraşdırması zamanı qatlar eyni proses daxilində birbaşa çağırılır, şəbəkə seriyalaşdırma xərcləri yoxdur.

  Çoxlu maşına bölündükdən sonra eyni interfeys avtomatik düyünlər arası QUIC şəbəkə çağırmasına keçir (daxili şəbəkədə əsasən şifrələməsiz + CRC32C yoxlaması xərcləri azaltmaq üçün, ictimai şəbəkə üzərində iki tərəfli TLS şifrəli autentifikasiya), yuxarı məntiq dəyişmir.

- Lazımi olduqda kəsilmə və kataloq əsaslı rol orqanizasiyası:

  Server kompilyasiya zamanı modulları lazımi olduqda kəsməyə imkan verir; çalışma zamanı konfiqurasiya kataloquna uyğun `.nt` faylını yerləşdirməklə lokal rol təyinatı müəyyən edilir.

  Eyni obraz həm tam qabiliyyətli tək düyün kimi, həm də təmiz saxlama düyünü, konsens şahid düyünü, fon birləşdirmə düyünü və vəziyyətsiz protokol qapısı kimi işə salına bilər.

## Çox tenant idarəetməsi

Bütün protolları birləşdirən vahid çox tenant mexanizmi, böyük sayda təşkilatların eyni klasteri təhlükəsiz şəkildə ortaq istifadəsinə imkan verir.

- Yüngül izolyasiya: təşkilat və verilənlər bazası əsasında məlumat məkanı və səlahiyyətləri ayrılır; boş təşkilatlar demək olar ki, sabit iplik və yaddaş tutmur.
- Vaxt bitməsi və limit: təşkilat, verilənlər bazası, rol və sessiya dərəcəsində dörd səviyyəli vaxt bitməsi məhdudiyyəti dəstəklənir; PostgreSQL və S3 resurs limitləri vahid şəkildə nəzarət edilir.
- Real vaxt ölçməsi: təşkilat üzrə hesablama, oxu-yazma və saxlama istifadəsi davamlı statistik edilir; birbaşa qiymət hesablaması və xərçəng paylanması üçün rahat inteqrasiya olunur.

## Növbəti addımlar

- [Obyektlər saxlama qatı](./storage.md): Pərinləşdirmə əsasının dizaynını dərin şəkildə öyrənin.
- [Münasibətdərlik verilənlər bazası qatı](./db.md): Daşılmış tranzaksiya və kəş mexanizmlərini dərin şəkildə öyrənin.
- [Funksiyalar işləmə mühiti və genişləndirmə xidmətləri](./runtime.md): Funksiyalar işləmə mühiti və dövrü vəzifələri dərin şəkildə öyrənin.
- [İnkişaf mühiti](../deploy/dev.md): Docker vasitəsilə lokal maşında tək düyün nümunəsini sürətli işə salın.
