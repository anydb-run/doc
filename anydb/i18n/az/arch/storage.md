# Obekt yaddaş qatı

Obekt yaddaş qatı bütün sistemin davamlı əsasını təşkil edir, bərabər düyün (peer-to-peer) tərkibi əsasında qurulur, xarici xidmətlərdən asılı olmadan konsensus formalaşdıra bilir, erasure kodu və qatlı şəffaf sıxışdırma ilə məlumat saxlanılır, fasiləsiz onlayn isti genişləndirmə dəstəklənir.

## S3 protokoluna uyğunluq

- Standart interfeys qutudan çıxarılmağa hazırdır:

  Xarici tərəfdə S3 protokoluna təbii uyğunluq mövcuddur; imzalama autentifikasiyası, parçalı yükləmə, versiya nəzarəti, server tərəfli şifrələmə, əlçatmazlıq siyasətləri, cross-origin konfiqurasiyası və həyat dövrü avtomatik təmizləməsi dəstəklənir.

  Mövcud dillərdəki S3 müştəriləri və alətləri heç bir dəyişiklik tələb etmaksız birbaşa qoşula bilər.

- Böyük və kiçik obektlərin bütöv optimallaşdırılması:

  Kiçik obektlər yazılmazdan əvvəl avtomatik paketləşdirilir və birləşdirilir, böyük sayda kiçik faylların indeksini partlatması qarşısıalınır; böyük obektlər üçün axınlı oxuma/yazma tədbiq olunur, bütün fayl keşdə saxlanmır.

  Yaddaş bərkiləri və obekt metaməlumatları paylanmış açar-dəyər qatında təkrar istifadə olunur, həqiqi məlumat blokları birbaşa obekt yaddaş qatına yerləşdirilir.

## Erasure kodu yaddaş

- Klaster miqyasına görə səliqəli konfiqurasiya:

  Erasure kodu bir nüsxə məlumatı `K` ədəd məlumat blokuuna bölr, sonra `M` ədəd yoxlama bloku hesablanır; cəmi `K+M` parça fərqli düyünlərə və ya disklərə yayılmış şəkildə saxlanılır.

  Zədələnən məlumat bloku olmağınısa yoxlama bloku olmağını, eyni zamanda zədələnən parça sayı `M`-dən çox olmadıqda, qalan istənilən `K` parça ilə ilkin məlumat tam şəkildə bərpası mümkündür.

  Məsələn, `2+1` cəmi 3 parça, istənilən 1 parça zədələnsə, qalan 2 parça ilə bərpa mümkündür; `4+2` cəmi 6 parça, eyni zamanda istənilən 2 parça zədələnsə belə tam bərpa mümkündür.

  Tək düyün üçün standart birbaşa yazma (`1+0`), əlavə artıqlıq yoxdur.

  Klasterdə düyün sayı artıqca, yoxlama blokları daha çox məlumat bloku üzərinə paylanır, vahid effektiv yaddaş xərçəyi azalır.

  3 düyünlü kiçik klaster üçün `2+1` quraşdırmaq olar, cəmi 1.5 dəfə sahə kifayətdir, üçlü artıq nüsxəyə nisbətən 50% disk qənaəti; 6 disk və artıq üçün `4+2` quraşdırmaq olar, eyni 1.5 dəfə sahə ilə eyni zamanda iki disk nasına dözmək mümkündür; 10 disk və artıq böyük klasterlər üçün `8+2` və ya `16+4` quraşdırmaq olar, cəmi 1.25 dəfə sahə kifayətdir, üçlü artıq nüsxəyə nisbətən 58% və üstü disk qənaəti.

- Ləng diskin keçirilməsi və paralel oxunma:

  Sistem hər diskin sağlamlıq vəziyyətini real vaxtda izləyir, ləng və ya nasib diskləri avtomatik keçir.

  Oxunma zamanı çox diskdən paralel götürülür; `K` parça toplandığı təqdirdə dərhal tam məlumat bərpası həyata keçirilir, tək ləng disk ümumi cavabı ləngitməz.

- Fon özüniaxlıdıcı və avtomatik yer vermə:

  Fon müntəzəm yoxlama aparır və zədələnmiş və ya itmiş məlumat parçalarını bərpa edir.

  Onlayn oxuma/yazma yükünün şiddətli olması aşkarlandığı təqdirdə, özüniaxlıdıcı tapşırıq avtomatik sürəti azaldır və yer verir, biznes zolağını qorur.

## Qatlı şəffaf sıxışdırma

- Sərinlik dərəcəsinə görə sıxışdırma:

  Aşağı qatda saf Rust-da həyata keçirilmiş `mzstd` (Zstandard) və LZ4 birləşdirilib.

  Sər məlumatlar üçün sürətli sıxışdırma gecikməni qoruyur; ilıq və sərin məlumatlar üçün yüksək sıxışdırma nisbəti `mzstd` tədbiq olunur və ortaq lüğət dəstəklənir; məlumat bazası qeydləri, JSON, loq və mətn kimi adi məlumatlar üçün adətən daha 50%-75% sahə qənaət etmək mümkündür.

- Avtomatik sıxışdırılamayan məlumatların keçirilməsi:

  JPEG, PNG, WebP, MP4, GZIP kimi artıq sıxışdırılmış formatlar və şifrələnmiş yüksək entropiyalı məlumatlar avtomatik tanınır; sıxışdırmaq mümkün olmasa birbaşa ilkin halda diskə yazılır, CPU sərf olunmur; sıxışdırma mənfəəti çox az olduqda da avtomatik ilkin mətn saxlanılır.

- Qatlı xərçək qənaəti:

  Erasure kodu ilə şəffaf sıxışdırma birlikdə, traditional sıxışdırılmamış üçlü artıq nüsxə həllinə nisbətən, adi mətn və strukturlu məlumatlar üçün disk zəbtı adətən əvvəlkinin rübündən səkkizdə birinə endirilə bilər.

## Onlayn isti genişləndirmə və incə söndürmə

- Yeni poolun onlayn yeniləşdirilməsi (məsələn, `2+1`-dən `8+2`-yə):

  Mövcud yaddaş poolarının `K+M` disk yerləşdirməsi qapanır, genişləndirmə zamanı köhnə disklərin ləğv edilməsi və məlumatın yenidən hesablanması tələb olunmur.

  Klasterin kiçik miqyasdan genişləndirilməsindən sonra yalnız yeni maşınları daha səmərəli geniş nisbətlə (məsələn, `8+2`) yeni pool kimi qeydiyyatdan keçirmək kifayətdir; sistem bütün yeni düyünlərin onlayn olduğunu, disk sayının uyğun olduğunu və ünvan ziddiyyətinin olmadığını öncə yoxlayır və sonra atomik şəkildə onlayn edir, bütün prosesdə xidmət fasilə olunmur.

  Hər düyün fon rejimində klaster topologiyasının dəyişikliklərini izləyir; düyün əlavə və ya silinməsində və ya ünvan dəyişməsində bağlantıları avtomatik isti yeniləyir, xidmətin yenidən başladılması tələb olunmur.

- Çəki əsaslı yeni məlumat yönəltmə:

  Hər pool üçün müstəqil yazı çəkisini tənzimləmək mümkündür. Yeni pool onlayn olduqdan sonra çəki artırılırsa, yeni məlumatlar avtomatik daha səmərəli yeni pula axar, köhnə məlumatlar köhnə pulda qalıb oxunmağa davam edir.

- Sürət məhdudiyyəti ilə boşaltma və təhlükəsiz köhnə puldan çıxarma:

  Köhnə `2+1` pulun təqaüdə çıxarılması və ya köhnə maşınların əvəz edilməsi tələb olunduqda, köhnə pulun çəkisini 0-ə qoyub boşaltma vəziyyətinə keçid edin.

  Fon köhnə məlumatları yeni pula sürət məhdudiyyəti ilə köçürür, qeydə alma davamı və məzmun yoxlamasını dəstəkləyir; indeks dəyişdikdən sonra köhnə məlumatlar silinir. Paralel yazma ilə rastlaşdıqda avtomatik geri çəkilir, boşaldıldıqdan sonra köhnə pulu təhlükəsiz şəkildə təqaüdə çıxarmaq və ya köhnə maşınları azad etmək mümkündür.

## Konsensus protokolu və uyğun yönləndirmə

- QuePaxa şahid konsensusu:

  Öz istehsalı [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) əsasında klaster üzvləri, parça mənsubiyyəti və əsas-zəmanə keçidləməsi idarə olunur, ayrıca metaməlumat klasterindən asılı deyil.

  Normal halda bir məzmun məlumat mübadiləsi ilə təsdiqləmə mümkündür; şəbəkə titrəyi və ya düyün nasibi rast gəldikdə avtomatik konvergensiyaya keçid olunur, beyin bölünməsi qarşısıalınır.

- MementoHash uyğun yönləndirmə:

  [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) əsasında parçalar bərabər şəkildə fərqli düyünlərə xəritələnir, ağırlı virtual düyün halqası saxlanmasına ehtiyac yoxdur.

  Yeni düyün əlavə və ya ləğv edildikdə yalnız təsirlənən kiçik hissə məlumat köçürülür, genişləndirmə zamanı bütün şəbəkədə məlumat köçürməsi qarşısıalınır.

## Lokal kataloq və Linux çıplaq disk birbaşa yazma

Təminat və asan qurulum üçün birbaşa lokal kataloqla oxuma/yazma, qutudan çıxarılmağa hazırdır.

Linux istehsal klasterləri çıplaq diskləri birbaşa nəzarət altına ala bilər, fayl sistemindən keçməklə əlavə xərclər azaldılır.

## Növbəti addım

- [Münasibət məlumat bazası qatı](./db.md): obekt yaddaşın üzərinində qurulan paylanmış açar-dəyər mühərriki, ikiqatlı keş və PostgreSQL uyğun həyata keçirilməsi ilə tanış olun.
- [Obekt yaddaşın qurulması və yerləşdirilməsi](../storage/provision.md): yaddaş poolarının və əlçatmazlıq açarlarının konfiqurasiyası.
- [Oxuma/yazma və müştəri qoşulması](../storage/usage.md): AWS CLI və SDK ilə obektlərin oxunması və yazılması.
- [Onlayn genişləndirmə və əməliyyat](../storage/ops.md): öncədən yoxlama, yeni poolun qoşulması, çəki ilə yönləndirmə və köhnə poolun boşaltılması.
- [Konfiqurasiya faylı əsasına](../deploy/config.md): `obj.nt` və `s3.nt`-nin tam konfiqurasiya parametrlərinin təsviri.
