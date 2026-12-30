# Fonksiya icra mühiti və genişləndirmə xidmətləri

Obekt saxlama və relasional verilənlər bazası təməli üzərində AnyDB eyni proses daxilində serverless fonksiya icra mühitini, paylanmış zamanlanmış tapşırıqları və veb sayt arxa tərəfində tez-tez istifadə olunan kommunikasiya və domen adı infrastrukturunu inteqrasiya edir.

## Serverless fonksiya icra mühiti təbəqəsi

Cloudflare açıq mənbəli [workerd](https://github.com/cloudflare/workerd) mühərrikinin serverless fonksiya icra mühiti kimi inteqrasiyası; JavaScript və WebAssembly kodunun birbaşa icrasını dəstəkləyir, agentlərə və təvliyəçilərə biznes məntiqini birbaşa məlumatların yanında yerləşdirməyə imkan verir.

- Eyni prosesdən verilənlər bazası, obekt saxlama və e-poçta birbaşa çıxış:

  Funksiyalar AnyDB-nin eyni xidmət sistemi daxilində işləyir; daxili əlaqələr (binding) vasitəsilə təşkilatın öz verilənlər bazasına (yalnız oxu və ya oxu-yazma), obekt saxlama qutularına və e-poçt göndərmə qabiliyyətinə birbaşa çıxış mümkündür.

  Biznes kodunda artıq xarici bağlantı zəncirlərini və bir sıra üçüncü tərəf interfeys açarlarını qoşmağa ehtiyac qalmır; bu, həmçinin xarici şəbəkə qapısı vasitəsilə əlavə gecikmənin qarşısını alır.

  Həmçinin şifrə açarlarının idarəedilməsi, standart `fetch` istəkləri və çıxış şəbəkə siyasətinin tənzimi təklif olunur.

- Atomar buraxılış və tranzaksiya hadisəsi tərpətməsi:

  Kod paketləri versiya siyahısı əsasında atomar şəkildə buraxılır və dəyişdirilir; quraşdırmada əlaqəli zamanlanmış tapşırıq konfiqurasiyası avtomatik sinxronizasiya olunur.

  Daxili verilənlər bazası tranzaksiya göndəriş qutusuna əsaslanan hadisə tərpətmə mexanizmi: biznes verilənlər bazasına yazıldıqda eyni tranzaksiya daxilində tərpətmə hadisəsi qeydə alınır, beləliklə məlumatların təsdiqi ilə fonksiya tərpətməsinin dəqiqliyi təmin edilir; çatdırılma uğursuz olarsa, eksponensial geri çəkilmə ilə avtomatik yenidən cəhd edilir.

- Çox icarədar təcridi və resurs mühafizə nəzarəti:

  V8 təcrid edilmiş sandbox-da icra olunur; çəkirə (core) görə paralel instansların sayı nəzarət olunur, ayrıca hər instans üçün yaddaş (standart 64 MB) və tək icra zaman limiti (standart 30 saniyə) qoyulur, beləliklə anormal skriptlərin düyünü çökürməsinin qarşısı alınır.

## Zamanlanmış tapşırıq təbəqəsi

Paylanmış açar-dəyər təməli üzərində qurulan bəhət tənzimləmə təbəqəsi; bir mühərrik həm verilənlər bazası dövrü tapşırıqlarını, həm də serverless fonksiya zamanlanmış oyandırılmasını əhatə edir, ayrıca xarici tənzimləmə sistemi quraşdırmağa ehtiyac yoxdur.

- `pg_cron` uyğunluğu və xidmətlər arasında tənzimləmə:

  Verilənlər bazası daxilində nativ `pg_cron` 1.6 uyğunluğu; standart SQL vasitəsilə dövrü və tək zamanlanmış tapşırıqları idarə etmək, icra tarixinə baxmaq mümkündür.

  Eyni tənzimləmə mühərriki həmçinin cədvələ əsasən serverless funksiyaları və ya hadisə axınlarını birbaşa tərpətməyə imkan verir; müntəzəm məlumat təmizləmə, müntəzəm hesabat toplama və agentlərin zamanlanmış oyandırılması üçün uyğundur.

- Paylanmış təkrar icradan qorunma və uğursuzluqdan özü-özünü bərpa:

  Tənzimləmə vəziyyəti paylanmış açar-dəyər parçalarında (shard) saxlanılır; parça epox barıqı və tapşırıq icarəsi (standart 30 saniyə) ilə icra təsdiqi həyata keçirilir.

  Hər müddətini bitmiş tapşırıq eyni an yalnız qanuni baş düyün tərəfindən bir dəfə təsdiq edilir; icra düyünü fasiləsiz çökərsə, icarə müddəti keçdikdən sonra başqa düyün avtomatik üstünlük alır, beləliklə nə tapşırıq icra edilmir, nə də təkrar icra olunur.

- Hadisə əsaslı oyandırma və paralellik idarəedilməsi:

  Tənzimləmə dövrü ən erkən müddət bitmə zamanına görə dəqiq uyğun yuxu oyanması ilə işləyir; yeni tapşırığın yazılması və ya parça dəyişikliyi olduqda dərhal reaksiya verir, yüksək tezlikli boş sorğuların CPU-yə təsirinin qarşısını alır; həmçinin tək düyündə maksimal paralellik məhdudiyyəti qoyulur, mərkəzləşdirilmiş tərpətmənin yuxarı axını çökürməsinin qarşısı alınır.

## E-poçt, sertifikatlar və domen adı həlli

"Bir cümlə ilə tam veb saytın yayına çıxma" ssenarisi üçün tələb olunan zaman istifadəyə verilir və veb sayt arxa tərəfində tez-tez istifadə olunan şəbəkə və kommunikasiya infrastrukturunu tamamlayır; eyni saxlama və çox icarədar icazə sistemi ilə paylaşılır:

- E-poçt xidməti: tələb olunan zaman gələn və çıxış e-poçt qabiliyyətləri aktivləşdirilir; serverless funksiyalarla əlaqəli e-poçt emalı dəstəklənir.
- Sertifikatların avtomatlaşdırılmış əldə edilməsi: domen TLS sertifikatları mərkəzləşdirilmiş şəkildə yoxlanılır, saxlanılır və paylanır; çox domenli HTTPS əməliyyatı sadələşdirilir.
- Otoritar domen adı həlli: daxili UDP/TCP otoritar domen adı həlli xidməti; verilənlər bazası və obekt saxlama ilə birlikdə saytı hostinq üçün tam paket təklif edir.

## Növbəti addımlar

- [Arxitektura ümumi baxışı](./overview.md): qatlıq quruluşu, çox icarədar idarəetməsi və təbəqələr arasındakı inteqrasiya mexanizmləri üzərində xülasə.
- [İntizamlanma mühiti](../deploy/dev.md): Docker vasitəsilə tək düyün təcrübəsini sürətlə başlatmaq.
- [Konfiqurasiya fayllarına baxış](../deploy/config.md): `worker.nt`, `cron.nt`, `mail.nt` və `dns.nt` konfiqurasiya qeydlərinə baxın.
- [Fonksiya icra mühitinin aktivləşdirilməsi və quraşdırılması](../fn/provision.md): funksiyaların buraxılması, zamanlanmış ifadələrin konfiqurasiyası və açarların idarəedilməsi.
- [Domen adı həlli](../dns/provision.md): otoritar zonalar, qeydlər və dinamik sintez qeydləri.
- [Sertifikat avtomatlaşması](../cert/provision.md): avtomatik imzalama, yeniləmə və sıfır yenidən başladma ilə isti yükləmə.
- [E-poçt xidməti](../mail/provision.md): e-poçt xidmətinin aktivləşdirilməsi, domen təsdiqi və marşrutlaşdırma hesabının konfiqurasiyası.
