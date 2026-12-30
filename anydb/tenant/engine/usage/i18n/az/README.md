# anydb_usage

Müxtəlif təşkilatların CPU vaxtı və saxlama dəyişiklikləri TiKV-ya partiya halında yazılır. Əsas istəklər yalnız artımları yerli növbəyə ötürür. PostgreSQL və Valkey xidmətləri `UsageReceiver::into_metered` istifadə edir, yalnız tarifə məlumatlarını və yazma progressini qeydə alır. Giriş rolları, şəbəkə axını, oxu-yazma əməliyyatlarının sayı kimi diaqnostik göstəricilər idarəetmə tərəfində yaddaşda saxlanılır.

## İstifadəçi üzrə CPU yekunu

Təşkilat, mühərrikit, DB instansı, UTC saati və verilənlər bazası istifadəçi nömrəsinə görə faktiki əyalət CPU nanosaytı toplanır. Bir neçə bağlantı, rol və düyün eyni istifadəçi nömrəsindən istifadə edərkən onlar birləşdirilir. Eyni nömrəli fərqli təşkilatlar, mühərrikitlər və ya DB instansları müstəqil saxlanılır. Bağlanmamış istifadəçi nömrəli istəklər ayrıca qeydə alınır. Sistem istəkləri və ixstaslaşdırılmış idarəetmə bazaları tarifəyə daxil edilmir.

`TiKvUsageStore::cpu_usage` `UsagePeriod` əsasında bir bazanın tam saat intervalını oxuyur; başlanğıc daxildir, son daxil etmir. Tək keçiddə, açar diapazonuna görə səhifəli oxunuşla bütün istifadəçilərin toplanmış nanosaytları götürülür; qaytarış dəyərinə `None` atributlanmamış istifadəni göstərir. Baza üzrə ümumi cəm bütün detalların cəmidir; baza üçün ayrıca saxlanma və ya tarifə qeydəalması tələb olunmur. Vahidlərin çevrilməsi yalnız çıxış zamanı aparılır: hər biri 500 nanosayt olan iki ifadənin cəmi 1 mikrosayt edir.

`cpu_usage`, `storage_usage` və `database_usage` alt qatda yoxlama interfeysləridir və çağırış tərəfinin verdiyi intervaldan istifadə edirlər. Hesab kitabçasının təsdiqlənməsi üçün `confirmed_usage` istifadə olunur, eyni zamanda davamlı saxlama progressi yoxlanılır.

## Baza üzrə uzlaşdırma

`TiKvUsageStore::database_usage` eyni TiKV snapşotundan CPU və tutum oxuyur. CPU yalnız göstərilən intervaldan oxunur. Tutum malik və saat üzrə səhifəli şəkildə bazanın dəyişiklik tarixçəsi oxunur; dövrün başlanğıcından əvvəlki xalis dəyişikliklərlə balans bərpa edilir. Səhifələr arası yalnız cari malikin hesablanma vəziyyəti və yekunlaşdırılmış istifadəçi oxunumları saxlanılır.

Məsələn, əvvəlki ayda 24 bayt yazılıb, cari ayın birinci günündə heç bir əməliyyat aparılmayıb, lakin bütün gün 24 bayt·gün tutumu qalır. Fon oxunuşu zamanı bu dövr müəyyən edilir; sakit baza üçün saatba-saat qeydəalma tələb olunmur. Tarixi dəyişikliklər dövrün başlanğıq balansının bərpası üçün də istifadə olunur; köçürmə qeydlərinin tətbiqindən əvvəl tam şəkildə saxlanmalıdır.

Qaytarış dəyəri istifadəçi nömrəsinə görə `Share` ayrılır. CPU icra edənə, tutum malikə aid edilir. Atributlanmamış qeydlər ayrıca göstərilir. Oxunuş istifadəsi TiKV-ya yazılmır; tarixi dəyişikliklər neçə qədər çoxdursa, yenidən hesablama üçün lazım olan oxunuşlar da bir o qədər artır.

## Yeniləmə

- `UsageCollector::flush_in` növbəti təqdimata qalan müddəti qaytarır. Qeydə alınmış yazma tərəfi boşda olanda yalnız növbəti UTC tam saatı gözləyir; hər təşkilat üçün ayrıca zamanlayıcı işə salınmır. Eyni toplayıcının bütün təşkilatları ortaq bir son saati paylaşır.
- PostgreSQL-in detalları və yazma progressi `<prefix>_pg` altında, Valkey-in `<prefix>_valkey` altında yerləşir. Hər hədəf açar məkanı üçün dəyişikliklər açara görə sıralanır və bloklar halında təqdim olunur. Təsdiqlənmiş partiyaların təkrar qeydiyyatı zamanı artıq bitmiş bloklar keçilir. Təkrar qeydiyyat intervalı qurulmuş dövr ilə 5 saniyənin kiçik dəyəri götürülür; yeni istəklər gözlənilməz.
- Qarışıq yerləşdirmədə PostgreSQL və Valkey hər biri bütün iş nüvələrinin istifadəsini müstəqil yekunlaşdırır. Hər ikisi idarəetmə panelini ortaq istifadə edir, təqdimat progressini müstəqil qeydə alır. İdarəetmə paneli yalnız müşahidə məqsədilədir; yenidən hesaba yazıla bilməz.

Növbə dolanda PostgreSQL növbəti ölçmədən əvvəl yenidən cəhd edir. Təkrar cəhd hələ də dolu olarsa, yeni ifadələr rədd edilir — bu, gömülü çağırışçıların eyni tapşırıq daxilində öz növbəsini boşaltmaq üçün gözləməsinin qarşısını alır. Valkey kimlik və ya baza dəyişəndə köhnə aid olunmanı saxlayır və növbədə yer açılaqda çatdırılır. Gözləmə vaxtı CPU-ya daxil edilmir. Davamlı saxlama uğursuz olduqda və yazılmağa gözləyən CPU detalları həddə çatanda, toplayıcı növbədən yeni data çıxarmanı dayandırır və əvvəlki partiyalar üzrə yenidən təqdim edir. PostgreSQL dayandırıldıqda `finish_input` vasitəsilə növbədəki qalan data götürülür, sonra son partiya təqdim olunur. Partiya təkrarı yalnız bərpası mümkündür olan qeydləri işlənir; prosess qeyri-adi dayanmadan əvvəl təqdim olunmamış yaddaşda olan data geri qaytarıla bilməz.

## Yalnız dəyişən saxlama istifadəsini yaz

Hər proses yerli tutum dəyişikliyini müstəqil cəmiyyət edir. CPU standart olaraq hər dəqiqədə partiya qəbulu həyata keçirir. Saxlama üzrə xalis dəyişiklik 128 MB-ə çatdıqda, dəqiqə sərhədində qəbul edilir. Digər dəyişikliklər növbəti UTC tam saatına qədər gözləyir. Dəyişiklik olmayan bazalar qeyd əmələ gətirmir. Normal çıxış, açıq flush və tutum təzyiqi əvvəlcədən qəbul tələb edə bilər.

## Əlçatmazlıq: Dublikatı aradan qaldırma

Yalnız eyni partiyaya aid təkrarlanmalarda dublikatı aradan qaldırılır. İki düyün hər biri 5 millisekund sərf edir; rəqəmlər eyni olsa belə, ümumi 10 millisekund qəbul edilir. İki düyün hər biri 80 MB artırır; hər biri yerli olaraq qalıb tam saatda qəbul olunur, 128 MB-ə çatıb-yatmamasını yoxlamaq üçün düyünlər arası sorğuya müraciət edilmir.

İki düyün hər biri 128 MB artırır; ümumi artım 256 MB olmalıdır. TiKV eyni tranzaksiyada partiya oxuma ilə qəbul getirişi və dəyişən sətirləri oxuyur, birləşdirəndən sonra atomik yazır. Vaxt keçirsə təkrarlanma ilkin partiya nömrəsini təkrar istifadə edir. Artıq qəbul olunmuş bloklar keçirilir, ziddiyyətli bloklar yenidən oxunur. Hər yazı ucunda müstəqil düyün nömrəsi olmalıdır; eyni biznes dəyişikliyi yalnız bir yazı ucuna təhvil verilir.

- Yerli təxirə salma sessiya qeydinə aid xalis dəyişiklikdən istifadə edir, toplanma vaxtına görə saata qatır. PostgreSQL müvəqqətən sətir məlumatını hesablayır; indeks silmədə tam ilkin dəyər ölçüsü yoxdur. Valkey zəncirinin yoxlanması yazı tranzaksiyasında oxunan köhnə uzunluğa əsaslanaraq xalis fərqi hesablayır; eyni açara cəmiyyət təyin edildikdə yalnız son dəyər qəbul olunur. Mənsubiyyəti naməlum tutum ayrıca qeyd olunur. Sessiya qeydindən əvvəl kompensasiya edilmiş dəyişiklikləri bərpa etmək mümkün deyil.
- Hər dəyişikliyə nail ola bilinəndə, `StorageBatch::record`-a sahib, qəbul vaxtı və dəyişiklikdən əvvəl/sonra bayt sayı ötürülür. Mənbə tərəfindən təsdiqlənən dəqiqəyə görə `advance` çağırılır, sonra toplayıcının `flush`-i işə salınır. Eyni partiya dəyişiklikləri üçün yalnız bir mənbə seçilir.
- `TiKvUsageStore::storage_usage` əvvəlki tutum və təsdiq olunan tam saat intervalına əsaslanaraq son tutum və cəmi bayt-millişaniedəkini qaytarır. Sorğu atıl müddətləri atlayır, birbaşa balans və aralığa görə hesablayır. 100 MB artırıldıqdan sonra yarım saat ərzində boşaldılırsa və hər iki dəyişiklik qeydə alınıbsa, 50 MB·saat hesablanır.

## Qeydin tam olması müəyyən edilir

Hər mühərrikin hər düyünü üçün bir qəbul getirişi sətiri təkrar istifadə edilir. Xidmət başladıqda `register_writer` çağırılır və TiKV-də bu prosesin zaman damğəsi qeydə alınır. İşçi nüvə qeydiyyat tamam olduqdan sonra biznes sorğularını qəbul edir. Partiya nömrəsi hədəf açar məkanına görə ayrı-ayrılıqda artırılır; təkrarlama zamanı digər mühərriklərin emal ardıcıllığına etibar olunmur. Qalxdırma zamanı hər eyni vaxtda işləyən yazı ucu müstəqil düyün nömrəsinə ehtiyac duyar.

Hər tam saatda `flush_metered` əvvəlcə növbədəki məlumatları emal edir, bütün bloklar qəbul edildikdən sonra getiriş yenilənir. Bu düyün üçün istifadə yoxdusa belə, yalnız bu sətir yenilənir. Toxlayıcı təhvil verilən artımlara görə təsdiq edir. Hesab bağlandıqdan sonra təhvil verilən CPU hələ bağlanmamış saata qatılır, tutum təxirə salma toplanma anına görə qeydə alınır. Artıq təhvil verilməyən və ya kompensasiya edilmiş dəyişiklikləri bərpa etmək mümkün deyil.

`source_progress` düyün nömrəsini və vəziyyəti qaytarır. Saat, təsdiq olunan intervala daxil olmayan son tarix kimi qəbul olunur.

- `Starting` düyün nömrəsinin qeydə alındığını, lakin hələ mühərrikin hər düyünü üçün təsdiq vaxtlarının yoxlanıldığını göstərir. Bu dövrdə istifadə yazmaq olmur. Yoxlama uğursuz olarsa, eyni düyün nömrəsi ilə təkrar cəhd etmək mümkündür; boşluq yaranmaz.
- `Active` yazıya icazə verildiyini göstərir. Düyun qoşulub-soxulduqda getiriş sonuncu təsdiq olunan mövqeydə qalır.
- `Closed` dayandırma təqdimatının tamamlandığını bildirir. Hələ yazma ucları mövcud olduqda artıq bağlanmış düyünləri gözləməyə ehtiyac yoxdur. Hamısı bağlandıqda ən çox son təsdiqlənmiş tam saat nöqtəsi oxuna bilər.
- `Gap` qeyri-adi nəzarətə keçilməsini, dayandırma zamanı məlumatların tam boşalmamasını və ya tutum qeydlərinin itirilməsini bildirir. Sonrakı toplama davam etdirilə bilər, lakin yenidən başladılma boşluğu avtomatik aradan qaldırmayacaq.
- `Unknown` qeydə alınmamış yazmaların mövcudluğunu bildirir. Heç bir qeydiyyat qeydi olmadıqda və ya mənbə bilinmədikdə təsdiqləmə rədd edilir.

`confirmed_usage` eyni TiKV an görüntüsündə həmin mühərrikdəki bütün düyünlərin və tək verilənlər bazasının istifadəsini oxuyur. Təsdiqləmə vaxtı fəal düyünlərlə hesabat verməyən düyünlərin vaxtlarından ən kiçiyi götürülür. Qeydiyyatda olan düyünlər yalnız bu vaxtı məhdudlaşdıra bilər, lakin istifadənin sıfır olduğunu ayrıca sübut edə bilməz. Bir düyündəki boşluq eyni mühərrikdəki bütün təşkilatların sonrakı dövrlərə dair məlumat yayımlamasını əngəlləyir. Problemin aradan qaldırılması zamanı əvvəlcə düyün nömrəsini, vaxtı və ilkin təfərrüatları yoxlayın, təqdimat irəliləyişini saxlayın və təsirlənən dövrlərin hesablaşmasını dayandırın. Boşluğun düzəldilməsi ilə yenidən təsdiqləmə hələ bir-birinə bağlanmayıb.

Bu dəfə təqdimat irəliləyişinin ikili formatı dəyişdirildi. Prototipin birgə sınaqlarında boş sınaq açarlar məkanından istifadə olunur. Köhnə formatla oxuma xəta verəcək; irəliləyiş sətirlərini birbaşa silib köhnə partiyaları yenidən işə salmaq mümkün deyil.

Təqdim edilməmiş yaddaş məlumatları, bir neçə düyün tərəfindən eyni hadisənin təkrar toplanması və yenidən başladıldıqdan sonra fərqli partiya nömrəsi ilə yenidən işə salınma yuxarı axın tərəfindən kalibrlənməlidir. Təxmini məlumatlar birbaşa hesablaşmaya daxil edilmir.

## Oxuma nümunəsi

`examples/read_cpu.rs` etibarlı arxa planın təsdiqlənmiş bir intervalı necə oxuduğunu nümayiş etdirir. Nümunə yalnız mövcud açarlar məkanını oxuyur və heç bir resurs yaratmır. Aşağı axın istifadəçiləri sorğularını yalnız icazə verilmiş yalnız-oxu hesab arayüzü vasitəsilə etməli, TiKV etibarlılıq məlumatlarını yaymamalıdırlar.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Çıxışda əvvəlcə `source` ilə başlayan düyün irəliləyişləri, ardınca isə hər sətirdə verilənlər bazası istifadəçi nömrəsi və CPU nanosekundu göstərilir. Sıfır istifadəçi nömrəsi mənsubiyyətin olmadığını bildirir. Saat nömrələri Unix dövründən hesablanır; nümunədəki təsdiqləmə vaxtı mənbənin faktiki olaraq bütün hesabatları təqdim etdiyi son vaxtla əvəz edilməlidir.
