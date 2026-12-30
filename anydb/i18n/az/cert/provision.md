# Aktivasiya və quraşdırma

AnyDB-nin sertifikat avtomatlaşdırma modulu «məlumat bazası vəziyyət cədvəli + SQL tetikləyicisi + planlı skan + funksion runtime» əsasında tam prosesi avtomatik sertifikat verilməsi və yenilənməsini təmin edir, sertifikatları `anydb.tls_cert_store` cədvəlinə yazır ki, e-poçt xidməti və məlumat bazası sıfır yenidən yığılma ilə isti yükləmə vasitəsilə istifadə etsin.

Modulun mənbə kodu `proto/cert/` qovuzunda yerləşir, prosesin vəziyyəti tamamilə məlumat bazası cədvəllərində saxlanılır, yaddaşda tapşırıq vəziyyətinin saxlanılmasından asılı deyil, proses yenidən başladıldıqdan sonra avtomatik bərpa olunur.

## Tərkib və asılılıqlar

- `pg_cron`: `cron.nt` aktiv edildikdən sonra, planlı tapşırıqlarla tam skanlaşdırmayı müntəzəm olaraq oyatmaq üçün istifadə olunur (`worker:///cert/scan`).
- Funksion runtime: `worker.nt`-ni aktiv edin, sertifikat avtomatlaşdırma funksiyasını quraşdırın və məlumat bazasına bağlayın.
- Domen DNS interfeysi: Aliyun, Huawei Cloud və Tencent Cloud-un bulud DNS API-ları vasitəsilə ACME `DNS-01` təsdiqi üçün `TXT` qeydlərinin avtomatik oxunma-yazma və təmizlənməsini dəstəkləyir.

## Quraşdırma addımları

1. Hədəf məlumat bazasında `proto/cert/sql/` qovuzundakı inisiallaşdırma skriptlərini (cədvəl yaratma, vəziyyət funksiyaları, tetikləyicilər və planlı skan tapşırıqları) idxal edin.
   - Tetikləyicilər `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')` vasitəsilə funksiyaları oyadır, ətraflı məlumat üçün baxın: [Tetikləyicilərin funksiya çağırması](../fn/trigger.md).
   - Planlı tapşırıq skripti `50_cron.sql` hər dəqiqə skan tapşırıq qeydiyyatı aparır:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Sertifikat avtomatlaşdırma funksiyasını quraşdırın (`proto/cert/package/worker/`), `anydb.invoke`-in istifadə etdiyi yolun eyni funksiya girişinə xəritələndiyinə əmin olun və [Aktivasiya və quraşdırma](../fn/provision.md)-ya uyğun olaraq funksiya açarlarını konfiqurasiya edin (bulud DNS etibarlılıqları və ACME hesab açarı məktub şifrələməsi ilə saxlanılır, kod paketinə yazılmır).
3. Sertifikatların avtomatik idarə edilməsi tələb olunan domenləri və müvafiq DNS hesablarını `cert.*` vəziyyət cədvəllərində qeydiyyatdan keçirin.

`proto/cert/deploy.js` yuxarıda qeyd olunan SQL idxalı və funksiya quraşdırma prosesini kapsullayır, avtomatik quraşdırma girişi kimi birbaşa istinad üçün istifadə edilə bilər.

## Sertifikat verilməsi və təmizləmə vəziyyət maşini

- Sertifikat verilməsi: ardıcıl olaraq yeni sifariş yaratma, DNS tələbinin qüvvəyə baxmasının gözlənməsi, ACME sifarişinin sorğu edilməsi, CSR-in təqdim edilməsi və sertifikatın saxlanması mərhələlərindən keçir; uğursuzluq zamanı eksponensial geri çəkilmə rejiminə keçir, təkrar cəhətlər tükəndikdən sonra `ops.err_log`-a yazılır və alerta funksiyası tetiklənir.
- DNS tələb təmizlənməsi: təsdiq qeydlərinin müddəti bitdikdən sonra avtomatik təmizləmə növbəsinə daxil olur; DNS-də dəyişiklik etməzdən əvvəl mənsubiyyət qeydini yoxlamaq lazımdır ki, bu sistem tərəfindən idarə edilməyən `TXT` qeydləri səhvən silinməsin.

## Növbəti addım

- [İsti yükləmə və çox növlü ötürmə](./sync.md): sertifikatların e-poçt xidmətinə necə isti yüklənildiyini, bulud CDN-ə və ya TCP hədəflərinə necə ötürüldüyünü öyrənin.
- [E-poçt aktivasiyası və domen təsdiqi](../mail/provision.md): e-poçt xidmətində avtomatik verilmiş TLS sertifikatlarını yenidən istifadə edin.
