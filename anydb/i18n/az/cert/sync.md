# Sıcaq yükləmə və çox nöqtəli ötürmə

Sertifikatın imzalanması və ya yenilənməsi tamamlandıqda AnyDB sertifikatları daxili xidmətlərə və xarici kənar düyülərə avtomatik paylayır; əl ilə məxsusi açarın kopyalanması və ya xətti prosesin yenidən başlatılması zərurətini aradan qaldırır.

## Poçt xidməti ilə sıfır yenidənbaşlatma inteqrasiyası

AnyDB poçt xidməti (`465` üzrə implisit TLS və `587` üzrə eksplisit STARTTLS) şifrləmə ilə saxlanan sertifikat və məxsusi açarları birbaşa `anydb.tls_cert_store` sistem cədvəlindən oxuyur:

- Sertifikatlaşdırma avtomatlasdırma axını imzalanma və ya yenilənməni tamamladıqdan sonra ən yeni sertifikatı `anydb.tls_cert_store`-ə yazır.
- Poçt xidməti sertifikat versiyasının yeniləndiyini qeyd etdikdən sonra avtomatik sıcaq yükləməni həyata keçirir; xətti bağlantılar kəsilmir və prosesin yenidən başlatılması da tələb olunmur.
- Əgər sertifikat əl ilə və ya xarici pipeline-dan yazılmalıdır, idarəetmə portu interfeysini `POST /api/v1/tls-cert/upsert` çağırmaq mümkündür (gələcək versiyalarda şifrləmə SQL funksiyaları eyni vaxtda təqdim olunacaq, təfərrüat üçün [İdarəetmə düzümünün bölgüsü və tokenlər](../deploy/control.md) baxın).

## Bulud CDN bəndi və TCP ötürmə

- CDN bəndi: Sertifikat əlavə edilərkən və ya yenilənərkən trigger bütün aktiv CDN bağlarına yeni nəsil tapşırıqlarını yaradır; Alibaba Cloud CDN / ESA, Cloudflare SaaS və Tencent Cloud EdgeOne-da sertifikatların avtomatik sinxronlaşdırılmasını və köhnəlmiş bulud sertifikatlarının gündəlik təmizlənməsini dəstəkləyir.
- TCP ötürmə: Konfiqurasiya edilmiş xarici məqsəd nöqtələrinə sertifikat ötürülməsini dəstəkləyir; məqsəd nöqtənin aktivləşdirilməsi və ya sertifikatın yenilənməsi zamanı trigger `anydb.invoke('/cert/push')` vasitəsilə ötürmə axını avtomatik oyandırılır.

## Alarm və ariza diaqnostikası

- Sertifikatın imzalanması, ötürülməsi və ya gündəlik təmizlik tapşırıqlarının yenidən cəhdlərinin bitməsindən sonra məlumat `ops.err_log`-a yazılır və trigger `anydb.invoke('/cert/alert')` vasitəsilə alarm funksiyası oyandırılıb bildiriş göndərilir.
- Əgər funksiya müvəqqətən əlçatan deyilsə, qeydiyyatdan keçmiş zamanlı skan tapşırığı `cert-scan` funksiya bərpalandıqdan sonra gözləyən tapşırıqları avtomatik qəbul edərək işə salır.
- Trigger ötürməsi ilə birbaşa əlaqəli uğursuzluqlar və dövr qoruma qoparılmasının qeydləri [Trigger funksiyası çağırışı](../fn/trigger.md) vasitəsilə `anydb.trigger_error` üzrə sorğulana bilər.

## Növbəti addım

- [Açılış və dəployment](./provision.md): Sertifikat vəziyyəti cədvəli, trigger və zamanlı tapşırıqların dəployment addımlarını nəzərdən keçirin.
- [Poçt açılışı və domen təsdiqi](../mail/provision.md): Artıq avtomatik hazırlanmış domen sertifikatı ilə şifrləməli poçt göndərişinə və qəbata başlamaq.
