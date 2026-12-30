<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="AnyDB dağıdırılmış məlumat bazasını sınaqdan keçirmək üçün klikləyin" />
    </picture>
  </a>
</p>

# AnyDB

İnsani intellekt dövründə məlumat bazalarının əsas istifadəçiləri insanlardan ağıllı agentlərə keçməkdədir.

Bir söhbət, bir tapşırıq, bir tətbiq yaradılması — məlumat bazaları istənilən vaxt istənilən yerdə yaradılır və daim artmaqdadır.

Bu sonsuz məlumat bazası modeli ənənəvi məlumat bazası memarlığını birbaşa parçaladı:

- Başa çıxa bilmədiyi kütləvi mikrobazalar:

  Ənənəvi məlumat bazaları instans üzrə proses, ümumi yaddaş və bağlantı qabı ayırır; boş işləyərkən belə böyük yaddaş sahəsini tutur.

  İstənilən vaxt yaradıla bilən, uzun müddət pasiv qalan sonsuz mikrobazalar qarşısında həm donanım, həm də xərccədvəli rəqəmləri tutmur.

- İdarəetmə mürəkkəbliyi yüksəkdir:

  Təkmilləşdirmə xərcləri azaldildıqca, «bir cümlə ilə veb-sayt yaratmaq» norma halına gəldi.

  Ağıllı agentlər üçün mühit qurmaq, açarları konfiqurasiya etmək yeni əməliyyat xərclərinə çevrilir.

  Məlumat bazaları, obekt saxlanması, domen adları, sertifikatlar, e-poçt və zamanlanmış tapşırıqlar… eləcə də daha çox.

  Çoxsaylı xidmətlər müstəqil işləyir, idarəetmə xərcləri yüksəkdir.

- Miqyasın genişləndirilməsi məhdudlaşdırılıb:

  [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) kimi həllər SQLite və obekt saxlanmasına əsaslanır; yüngül başlasa da, tək baza həcm limiti cəmi 10 GB-dir, yazma əməliyyatları isə tək nöqtəli ardıcıl işləməyə məhdudlaşdırılıb.

  İstənilən bir tətbiqin trafiki və məlumatı kəskin artanda, qısa müddətdə həcm və prozsəss memarlıq tavanına toqrayır.

Yeni dövr yeni memarlıq tələb edir.

AnyDB məqsədən üçün yaradılıb, Rust-dan sıfırdan qurulub.

## Texniki memarlıq

AnyDB = obekt saxlanma + məlumat bazası + serversiz funksion icra mühiti + zamanlanmış tapşırıqlar + e-poçt serveri + sertifikatların avtomatlaşdırılmış müraciəti + domen adı təhlili + …

### Obekt saxlanma qatı

Obekt saxlanma qatı bütün sistemin davamlı saxlanma təməlidir. Bərabər düyünlər dizaynından istifadə edir, xarici xidmətlərdən asılı olmadan konsensus formalaşdırır, silmə kodu və qatlı şəffaf sıxışdırma ilə məlumat saxlayır, fasiləsiz online istilik genişləndirməni dəstəkləyir.

#### S3 protokoluna uyğunluq

- Standart interfeys istifadəyə hazırdır:

  Xaricə S3 protokolunu təbii dəstəkləyir: imza autentifikasiyası, parça yükləmə, versiya idarəetməsi, server tərəfindən şifrələmə, giriş siyasəti, cross-origin konfiqurasiyası və həyat dövrü əsasınca avtomat möhlət quruması.

  Mövcud proqramlaşdırma dillərindəki S3 müştəri proqramları və alətlərini heç bir dəyişiklik olmadan birbaşa qoşmaq mümkündür.

- Böyük və kiçik obyektlərin birləşdirilmiş optimallaşdırması:

  Kiçik obyektlər yazılmadan əvvəl avtomat şəkildə birləşdirilib paketləndirilir, kütləvi kiçik faylların indeksi partlatmasının qarşısı alınır; böyük obyektlər üçün axın oxuma-yazma tətbiq olunur, bütün fayl yaddaşda saxlanmır.

  Saxlanma bəkərləri və obekt mətn-məlumatı paylaşımlı key-value qatından istifadə edir, real data blokları birbaşa obekt saxlanma qatına yerləşdirilir.

#### Silmə kodu saxlanma

- Klaster miqyasına uyğun çevik konfiqurasiya:

  Silmə kodu bir məlumatı `K` data bloku, daha sonra isə `M` yoxlama bloku kimi kəsir; ümumi `K+M` parça müxtəlif düyünlərə və ya disklərə bölünərək saxlanılır.

  Xəbərdar olunmuş data bloku olunsun, yoxsa yoxlama bloku — eyni vaxtda `M`-dən çox parça pozaılmadığı müddətcə qalan istənilən `K` parça ilə orijinal məlumat tam bərpası mümkündür.

  Məsələn, `2+1` ümumi 3 parça — istənilən 1 parça pozulsa, qalan 2 ilə bərpa; `4+2` ümumi 6 parça — eyni vaxtda istənilən 2 parça pozulsa belə tam bərpa.

  Tək maşında defolt birbaşa yazma (`1+0`), əlavə rezervi yoxdur.

  Klaster düyünləri çoxaldıqca, yoxlama blokları daha çox data bloku üzərində paylanır və vahid effektiv saxlanma xərcləri azalır.

  3 düyünlü kiçik klaster üçün `2+1` seçmək olar, cəmi 1.5 dəfə sahə kifayətdir, üç nüsxəli replikasiyaya nisbətən 50% disk qənaəti; 6 və daha çox disk üçün `4+2` seçmək olar, eyni 1.5 dəfə sahədə 2 diskin eyni vaxtda arızasını dözmək mümkündür; 10 və daha çox diskli böyük klaster üçün `8+2` və ya `16+4` seçmək olar, cəmi 1.25 dəfə sahə kifayətdir, üç nüsxəli replikasiyaya nisbətən 58% və ya daha çox disk qənaəti.

- Yavaş disk atlanması və paralel oxuma:

  Sistem hər diskin səhhətini real vaxtda izləyir, yavaş və ya arızalı disklərdən avtomat şəkildə keçir.

  Oxuma zamanı bir neçə diskdən paralel çəkilmə aparmır, `K` parça toplanan anda tam məlumat bərpa olunur, tək bir yavaş disk ümumi cavab sürətini yavaşlatmır.

- Fon selfi-bərpa və avtomat yol vermə:

  Fon rejimi mütəmadi yoxlanış keçirir, pozulmuş və ya itirmə məlumat parçalarını bərpa edir.

  Online oxuma-yazma sıxlığı yüksəldikdə, selfi-bərpa tapşırığı avtomatik sürəti azaldır, biznes yadrosunu qoruyur.

#### Qatlı şəffaf sıxışdırma

- Sıcak-soyuq qruplandırma sıxışdırması:

  Aşağı qatda saf Rust-dan tətbiq edilən `mzstd` (Zstandard) və LZ4 inteqrasiya olunub.

  Sıcak məlumatlar sürətli sıxışdırma ilə gecikməni azaldır; ılıq-soyuq məlumatlar yüksək sıxışdırma nisbətləri ilə `mzstd` istifadə edir və ortaq lüğət dəstəyini verir; məlumat bazası qeydləri, JSON, loqlar və mətn kimi adətən məlumatlar üçün əlavə 50%–75% sahə qənaəti mümkündür.

- Sıxışdırılamaz məlumatlara avtomat keçmə:

  JPEG, PNG, WebP, MP4, GZIP kimi artıq sıxışdırılmış formatlar və şifrələnmiş yüksək entropiyalı məlumatlar avtomatik tanınır; sıxışdırılmırsa birbaşa olduğu kimi diskə yazılır, CPU harcaması olmaz; sıxışdırma təsiri cəmi olduqda da avtomatik orijinal qeydlənir.

- Qatlanan xərclar azaltması:

  Silmə kodu və şəffaf sıxışdırma birləşdirildikdə, ənənəvi sıxışdırılmamış üçlü nüsxələməyə nisbətən, adətən mətn və struktur məlumatları üçün disk sahəsi dördə birdə və ya səkkizə birdə endirilə bilər.

#### Online istilik genişləndirmə və zərif xaricetmə

- Yeni hovuzun online tərtilməsi (məs., `2+1` → `8+2`):

  Mövcud saxlanma hovuzlarının `K+M` diskə yazılması kəsilməzdir; genişləndirmə üçün köhnə diskləri silib data yenidən hesablamaq lazım deyil.

  Klaster kiçik ölçüdən genişləndiriləndə, yeni maşınları daha yerdə qənaət edən geniş nisbətlə (məs., `8+2`) yeni hovuz kimi qeydiyyatdan keçirmək kifayətdir; sistem bütün yeni düyünlərin online olduğunu, disk sayının uyğunluğunu və ünvan ziddiyyətsizliyini qabaqcadan yoxladıqda atomik şəkildə qoşulma baş verir, fasiləsiz işləmə davam edir.

  Hər düyün fon rejimində klaster topologiyasındakı dəyişiklikləri izləyir; düyün əlavə olunduqda, silinəndə və ya ünvan dəyişəndə bağlantılar avtomat istilik yenilənir, xidmətin yenidən başlanmasına ehtiyac yoxdur.

- Özlüyə əsasən yeni məlumatları yönləndirmə:

  Hər hovuz üçün yazma özlüyü müstəqil tənzimlənə bilər. Yeni hovuz online olduqda özlüyü yüksəldilib, yeni məlumatlar avtomatik daha yerdə qənaət edən yeni hovuza axır; köhnə məlumatlar orijinal hovuzda olduğu kimi oxunur.

- Sürət məhdudlaşdırılmış boşaltma və köhnə hovuzun təhlükəsiz xaricetməsi:

  Köhnə `2+1` hovuzunun xaricetməsi və ya köhnə maşınların arxadan qoşulması üçün köhnə hovuzun özlüyünü 0-a qoyub boşaltma vəziyyətinə gətirin.

  Fon rejimində sürət məhdudlaşdırımlı köhnə məlumatların yeni hovuza köçürülməsi aparılır; köçürülmənin davam etdirilməsi və məzmun təsdiqi dəstəklənir, indeks dəyişdirildikdən sonra köhnə məlumat silinir; paralel yazma qarşılaşanda avtomat şəkildə yol verir, boşaltma tamamlandıqdan sonra köhnə hovuz təhlükəsiz xaric edilə və ya köhnə maşınlar geri qaytarıla bilər.

#### Konsensus protokolı və uyğunluq marşrutlaşması

- QuePaxa şahidlik konsensusu:

  Xüsusilə [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) əsasında klaster üzvlərini, parça mülkiyyətini və baş-yedək dəyişmələrini idarə edir, ayrı-ayrı metadata klasterinə ehtiyac yoxdur.

  Normale halda bir şəbəkə gedə-gəli ilə təsdiq olunur; şəbəkə qeyri-sabitliyi və ya düyün arızasında avtomatik konverqsiya dəyişməsi, split-brain-dən qorunur.

- MementoHash uyğunluq marşrutlaşması:

  [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) əsasında parçalar müxtəlif düyünlərə bərabər şəkildə xaric olunur, ağır virtual düyün halqasının saxlanmasına ehtiyac yoxdur.

  Yeni düyün əlavə edildikdə və ya xaric edildikdə cəmi təsirə uğrayan kiçik məlumat həcmi köçürülür; genişləndirmənin şəbəkə boyu məlumat köçürməsinə səbəb olmasının qarşısı alınır.

#### Lokal qovluq və Linux hamili disk birbaşa yazma

Təkmilləşdirmə və yüngül tətbiq üçün lokal qovluğa birbaşa oxuma-yazma, istifadəyə hazırdır.

Linux prodaksiya klasteraları çiplik sabit diskləri birbaşa qabağa alaraq, fayl sistemini atlayır və əlavə xərcləri azaldır.

### Relation verilənlər bazası qatı

Obyekt saxlama qatı üzərində PostgreSQL ilə native uyğunluğa malik paylanmış relation verilənlər bazası qurulur; tək düyün üçün asan işləmə ilə horizontaldı genişləndirmə qabiliyyətini eyni zamanda nəzərə alır.

#### PostgreSQL uyğunluğu

- Native protokol və ekosistem uyğunluğu:

  PostgreSQL wire protokoluna birbaşa uyğunluq təmin olunur; `psql` və müxtəlif dillərdə mövcud sürücülərlə səmərəli bağlantı mümkündür, biznes kodunu yenidən yazmağa ehtiyac yoxdur.

  Tam transaktsiyalar, sorğuların optimallaşdırılması, onlayn cədvəl dəyişiklikləri və loqik replikasiya dəstəklənir; müstəqil baş verilənlər bazası kimi işləmənin əlavəsinə, mövcud PostgreSQL loqik replikasiya axınlarına abunə olmaq mümkündür – ehtiyat nüsxəsi, yalnız oxunma yükünün bölüşdürülməsi və səmərəli miqrasiya üçün.

- Qutudan hazır əmələ gətirilmiş extension-lər:

  Aşağıdakı geniş istifadə olunan PostgreSQL extension-lərini Rust üzərində yenidən yazdıq; onlar engine-ə birbaşa daxildir, xarici dinamik kitabxanaların quraşdırılmasına ehtiyac yoxdur, sadəcə `CREATE EXTENSION` əmrini icra etmək kifayətdir:

  - [pgvector](https://github.com/pgvector/pgvector): vektor saxlama və bənzərlik axtarışı – intellektual agent yaddaş və semantik axtarış üçün.
  - [pg_cron](https://github.com/citusdata/pg_cron): verilənlər bazasında daxili zamanlayıcı işlər; standart Cron sintaksisi ilə mütəmadi SQL icrası.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): üçlüklərə (trigram) əsaslanan mətnin təxmini (fuzzy) uyğunluğu və bənzərlik axtarışı.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): heş, şifrələmə və şifrə xülasəsi kimi geniş istifadə olunan şifrələmə/deşifrələmə funksiyaları.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): müxtəlif standart formatlarda qlobal unikal identifikator (UUID) generasiyası.
  - [citext](https://www.postgresql.org/docs/current/citext.html): böyük/kiçik hərfləri nəzərə almıyan simvol ardıcıllığı tipi; adətən e-poçt və istifadəçi adları üçün.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): müxtəlif dillərdəki hərflərdən diaqritik işarələri götürmək, bərabər axtarış üçün.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): simvol ardıcıllığının redaktə məsafəsinin və oxunuş yaxınlığının hesablanması.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): tək sütun daxilində yüngül açar-dəyər cütləri toplusunun saxlanması.

  Əlavə olaraq, engine native olaraq Çin dilində və köpüldilli tam mətn axtarışını dəstəkləyir; eyni zamanda native C extension uyğunluq qatı təklif edir – xarici PostgreSQL extension-ları ehtiyac olarkən yüklənə bilər.

#### Obyekt saxlama üzərində qurulan açar-dəyər engine

- Obyekt saxlama üçün paylanmış engine (əsasən [SlateDB](https://github.com/slatedb/slatedb)):

  Ənənəvi verilənlər bazaları cədvəlləri və indeksləri birbaşa lokal fayl toplusu kimi yazır; bu, tək düyün tutumu və fayl sapası sayı ilə məhdudlaşır.

  AnyDB [SlateDB](https://github.com/slatedb/slatedb) yanaşmasına əsasən, paylanmış LSM engine-i birbaşa obyekt saxlama qatı üzərində qurur: yazılar əvvəlcə əvvəlcədən-yazma jurnalına (write-ahead log) göndərilir, data diskə yazıldıqdan sonra dəyişməz sıralı data faylları və versiya siyahıları əmələ gəlir, hamısı obyekt saxlama qatına yerləşir.

  Ənənəvi üç replikalı paylanmış verilənlər bazalarına (data üç replika şəklində saxlanılır, hər üçdə təkrar birləşdirmə aparılır) nisbətlə, birbaşa obyekt saxlama qatına yerləşmə silmə kodlaması (erasure coding) və şəffaf sıxışdırma üstünlüklərini təbii qəbul edir; disk tutumunda yarından çox qənaət olunur, çox replikalı təkrar birləşdirmənin əlavə yazı və hesablama xərcləri aradan qaldırılır.

  Fon data fayllarının birləşdirməsi və zibil təmizlənməsi yalnız bir dəfə icra olunur; əlavə olaraq, bu iş `anydb-compactd` adlı ayrıca prosesə bölünərək ucuz maşınlarda asyncron icra oluna bilər, onlayn sorğularla CPU və disk zolağı bant genişliyi uğrunda rəqabətə düşmür.

- Obyekt saxlama və verilənlər bazası engine-inin birləşməsi – uzaq çağırış xərcləri aradan qaldırılır:

  Bazarda geniş yayılmış «verilənlər bazası + bulud obyekt saxlama» həllərlərdə hər jurnal diskə yazılış və ya soyuq data qaytarılış zamanı xarici S3 xidmətinə HTTPS çağırışı aparılır; domen həlli, şifrə əl-salamı, imza təsdiqi və qayırıcı (gateway) ötürülməsi yolu ilə keçid olunur. Tək çağırış adətən 10–50 ms çəkir, uzun quyruq isə 50–150 ms-dən çox ola bilər; yüksək tezlikli yazılar əhəmiyyətli API çağırış xərcləri yaradır.

  AnyDB obyekt saxlamanı və verilənlər bazası engine-ini tək sistemə birləşdirir, xarici S3 qayırıcı zəncirini tam atlayır:

  Tək düyün və ya saxlama-hesablama eyni yerdə yerləşən düyünlərdə verilənlər bazası engine-i eyni proses daxilində birbaşa obyekt saxlama qatını çağırır; sıfır şəbəkə serialaşdırma xərcləri ilə birbaşa lokal NVMe oxuma-yazma aparılır, tək gediş-geliş 0,1–0,5 ms səviyyəsindədir.

  Çoxdünyüllü klasterlərdə, hətta düyünlərarası oxuma-yazma zamanı da düyünlər yüngül QUIC binar uzunmüddətli bağlantılar vasitəsilə birbaşa ünsiyyət qurur (daxili şəbəkədə standart olaraq şifrələnmədən birbaşa ötürmə CRC32C yoxlaması ilə, ictimai şəbəkəyə keçid zamanı ehtiyacına görə qarşılıqlı TLS şifrə təsdiqi aktivləşdirilir); lokal şəbəkədə gediş-geliş adətən 0,5–2 ms ətrafındadır.

  Ümumi hesablamaya görə, xarici bulud obyekt saxlama memarlığına nisbətlə, AnyDB transaktsiya jurnalının sinkron diskə yazılışı və soyuq sorğu qaytarılması bu iki əsas yolda gecikməni adətən 10–50 dəfə azaldır (onlarla ms-dən sub-ms və ya 1–2 ms-a), eyni zamanda xarici obyekt saxlamanın hər çağırış haqqını tam ləğv edir.

  8 çərpək YCSB standart testlərində uçdan-uca SQL nöqtə sorğusunun median gecikməsi təxminən 0,13 ms, oxuma-yazma qarışıq yük median gecikməsi isə təxminən 0,86 ms-dir; ümumi cavab lokal verilənlər bazası səviyyəsinə yaxındır.

#### İki səviyyəli hibrit keş və ehtiyaca görə soyuq oxuma

- Yaddaş + lokal disk – iki səviyyəli hibrit keş (əsasən [foyer](https://github.com/foyer-rs/foyer)):

  Obyekt saxlamanın aşağı xərcləri və sonsuz tutumuna yanaşı lokal verilənlər bazası kimi aşağı gecikməyə nail olmaq üçün engine [foyer](https://github.com/foyer-rs/foyer) əsasən hər çərpəkdə qıfalsız iki səviyyəli hibrit keş həyata keçirir.

  Birinci səviyyə yaddaşda `S3-FIFO` keşindən istifadə edir, ikinci səviyyə lokal NVMe regional disk keşindən; tezlik filtri yalnız təkrar-təkrar oxunan isti data bloklarının diskə yazılmasına icazə verir, təsadüfi böyük cədvəl skanının isti keşi boşalmasına mane olur.

  Eyni data bloku üçün eyni anda gedən qaytarılma çağırışları avtomatik birləşdirilə və təkrarları aradan qaldırılır – bu, isti açarın keşdə invalidasiyasından keş süqutunun qarşısını alır.

- İncə dənəli ehtiyaca görə soyuq oxuma:

  Sovuq sorğu keşdən tapılmadığında bütün data faylını yükləməyə ehtiyac yoxdur.

  Nöqtə sorğuları standart 16 KB data bloku üzrə dəqiq diapazon çəkərək əldə olunur (4 KB–64 KB aralığında tənzimlənə bilər); soyuq faylın sonunun ilk oxuma zamanı indeks və filtr birbaşa 64 KB partiyada bərabər götürülür.

  Aralıq skanlaşması qonşu blokları avtomatik olaraq maksimum 1 MB-lik ardıcıl oxuma əməliyyatlarına birləşdirərək soyuq başlanğıc gecikməsi ilə ardıcıl ötürmə qabiliyyəti arasında tarazlıq yaradır.

#### Vəziyyətsiz hesablama və dayanıqlıq təminatı

- Hesablama qatı vəziyyətsizdir; istənilən vaxt genişləndirilə və ya kiçildilə bilər, nasazlıq zamanı heç bir yük yaranmır:

  Əlaqələndirmə və sorğuların icrasından məsul SQL şlyuz tamamilə vəziyyətsizdir; yerli olaraq heç bir dayanıqlı məlumat saxlamır və trafikə uyğun olaraq düyünlərin sayı istənilən vaxt artırıla və ya azaldıla bilər.

  Fragmentların oxunma və yazılmasını həyata keçirən açar-dəyər hesablama düyünləri də etibarlı məlumatı saxlamaq üçün yerli disklərə arxalanmır: yaddaş yazma buferləri və iki səviyyəli keş yalnız istənilən vaxt atıla bilən sürətləndirmə qatlarıdır; düyünlər fragmentları yalnız müddətli münasibət hüququ ilə xidmət göstərir.

  Hesablama düyünlərindən hər hansı biri gözlənilməzdən kəsilə, öldürülə və ya birbaşa şəbəkədən çıxarılsa, əl ilə bərpa və ya yerli diskdən məlumat köçürmə tələb olunmur.

  Köhnə düyünün münasibəti bitdikdə (varsayılan olaraq 15 saniyə, ehtiyaca görə konfiqurasiya edilə bilər) və ya o, öhdəliyi təhvil vermək üçün fəal şəkildə söndürüldükdə, klasterdəki digər düyünlər fragmentları avtomatik olaraq öz üzərinə götürür: əvvəlcə obyekt anbarı qatında dövr nömrəsi atomik şəkildə artırılaraq maneə yaradılır və köhnə düyünün qala biləcək gecikmiş yazmaları birbaşa rədd edərək beyn bölgüsünün qarşısı alınır; sonra obyekt anbarından ən son siyahı oxunur və diske yazılmamış jurnallar yenidən işlənərək xidmət sürətlə bərpa edilir.

- Dayanıqlıq təminatı (təsdiqlənmiş əməliyyatlarda sıfır itki):

  Münasibət verilənlər bazasındakı bütün əməliyyatların təsdiqlənməsi — istər bir fragment daxilində, istərsə də fragmentlar arası olsun — mütləq sinxron qrup təsdiqi yolundan keçir: bir neçə paralel əməliyyatın əvvəlcədən yazılmış jurnalları partiyalar halında birləşdirilir və yalnız obyekt anbarı qatına dayanıqlı şəkildə yazıldıqdan və təsdiq alındıqdan sonra müştəriyə təsdiqin uğurlu olduğu bildirilir.

  Çoxdüyünlü klasterdə jurnallar alt qatda çoxmaşın artıqlıqla disklərə yazılır; müştəri `COMMIT` əməliyyatının uğurlu olduğunu aldıqdan sonra, hesablama düyünü növbəti millisekundda elektrikdən kəsilərsə belə, təsdiqlənmiş məlumatlar heç vaxt itmir (sıfır məlumat itkisi), təsdiqlənməmiş əməliyyatlar isə nasazlıqdan sonra bərpa zamanı avtomatik olaraq geri alınır.

  Alt qatdakı açar-dəyər mühərriki həmçinin seçmə qeyri-sinxron toplu diskə yazma rejimini qoruyur; bu rejim çox qısa zaman aralığında məlumat itkisinə dözümlü olan və maksimum ötürmə qabiliyyəti arzulayan keş tipli ssenarilərdə ehtiyaca görə istifadə edilə bilər, standart SQL əməliyyatları isə varsayılan olaraq sinxron diskə yazmanı ciddi şəkildə təmin edir.

#### Paylanmış əməliyyatların həyata keçirilməsi

- Mərkəzsiz zaman təminatı və çoxversiyalı anlık görüntülər:

  AnyDB müstəqil mərkəzi zaman serverinə arxalanmır, bununla da mərkəzi tək nöqtə maneəsini və düyünlər arasında zaman möhürü əldə etmək üçün əlavə gediş-gəlişləri aradan qaldırır.

  Hər bir düyün ümumi monoton artan versiya zaman möhürlərini yaratmaq üçün qarışıq məntiq saatından (HLC) istifadə edir; bütün məlumatlar açar və zaman möhürü əsasında çoxversiyalı saxlanılır, oxuma sorğuları isə birbaşa müvafiq anlık görüntü versiyasını oxuyur, buna görə oxuma və yazma bir-birini bloklamır.

- Yerli yazma buferi və yüngül saxlama nöqtələri:

  Əməliyyat icrası zamanı edilən dəyişikliklər əvvəlcə yerli örtük qatında buferlənir və təsdiq edilənədək alt qat anbarına təsir göstərmir.

  İç-içə `SAVEPOINT` və yerli geri alımlar yalnız həmin alt əməliyyatın dəyişdirdiyi açarları geri alır; xərclər alt əməliyyatın dəyişiklik miqdarı ilə mütənasib olduğundan mürəkkəb biznes məntiqi və xəta idarəetməsi üçün uyğundur.

- Bir fragmentlı koordinasiyasız sürətli yol:

  Əksər hallarda bir verilənlər bazası və ya bir fragment daxilindəki əməliyyatlar mürəkkəb iki mərhələli təsdiq mexanizmini işə salmağa ehtiyac duymur.

  Təsdiq zamanı bütün dəyişikliklər eyni fragment daxilində yerləşirsə, mühərrik fragment daxilində yazma toqquşmalarını və ilkin şərtləri ardıcıl yoxlayır, bir dəfə sinxron qrup təsdiqi ilə jurnala yazaraq atomik şəkildə qüvvəyə mindirir; əlavə əməliyyat vəziyyəti qeydi və düyünlərarası koordinasiya xərcləri olmur.

- Fragmentlar arası ehtiyaca görə iki mərhələli təsdiq:

  Bir əməliyyat eyni vaxtda bir neçə fragmentı dəyişdirdikdə, avtomatik olaraq birincil açarı yeganə atomik təsdiq nöqtəsi kimi istifadə edən iki mərhələli təsdiqə keçir:

  Birinci mərhələ (hazırlıq): iştirakçı bütün fragmentlara eyni vaxtda dayanıqlı niyyət kilidləri (birincil açarın mövqeyi və müddəti qeyd olunur) və gözlənilən qeydlər yazılır, həmçinin bunlar sinxron şəkildə disklərə salınır; fragmentlardan hər hansı biri toqquşma aşkar etdikdə əməliyyat dərhal dayandırılır və niyyət kilidləri təmizlənir.

  İkinci mərhələ (birincil açar üzrə atomik təsdiq): birincil açarın yerləşdiyi fragmenta təsdiqlənmiş vəziyyət və təsdiq zaman möhürü yazılır və sinxron şəkildə disklərə salınır. Bu addım uğurla tamamlandıqda bütün paylanmış əməliyyat atomik şəkildə qüvvəyə minmiş sayılır; koordinasiya düyünü həmin anda çöksə belə, sonradan qalmış niyyət kilidlərini oxuyan sorğular avtomatik olaraq birincil açarın vəziyyətini yoxlayaraq təsdiqi davam etdirəcək və ya müddəti keçmiş kilidləri təmizləyəcək.

  Üçüncü mərhələ (qalan fragmentlarda qüvvəyə minmə): digər iştirakçı fragmentlardakı niyyət kilidləri paralel şəkildə rəsmi məlumat versiyalarına çevrilir və kilid qeydləri təmizlənir.

- Full izolyasiya səviyyəsi və pessimist sətir kilidləri:

  PostgreSQL standartlarına uyğun `READ COMMITTED` (varsayılan, hər bir ifadə ən son təsdiqlənmiş anlık görüntünü oxuyur), `REPEATABLE READ` (əməliyyat səviyyəli anlık görüntü izolyasiyası) və paylanmış `SERIALIZABLE` (təsdiq zamanı oxu çoxluğunu və predikat dövr nömrələrini yoxlayaraq yazma qeyri-bərabərliyinin qarşısını alır) izolyasiya səviyyələrinə yerli dəstək verir.

  Həmçinin `SELECT ... FOR UPDATE` və `FOR SHARE` pessimist sətir kilidlərinə dəstək verir; yüksək rəqabətli populyar sətirlərin yenilənmələri növbəyə dayanaraq kilidlənir və optimist təkrar cəhdlərin boşuna işləməsinin qarşısı alınır.

#### Sonsuz verilənlər bazaları və sonsuz cədvəllər

PostgreSQL-də hər yeni verilənlər bazası və ya cədvəl yaradıldıqda fayl sisteminə yeni qovluq, bir neçə fiziki fayl yaradılır və sistem kataloqları kopyalanır; bu isə bir neçə MB disk sahəsi, xeyli daimi yaddaş və fayl desriptoru tutur, on minlərlə belə obyektlə düyün iflic ola bilər.

AnyDB-də hər bir təşkilat, verilənlər bazası və cədvəl yalnız vahid, sıralanmış açar fəzasındakı yüngül nömrələnmiş prefiksdən ibarətdir; bütün sətir məlumatları, indekslər və sistem kataloqları vahid açar-dəyər kodlaşdırması ilə saxlanılır.

Verilənlər bazası və cədvəl yaratmaq fiziki fayllar yaratmır, ayrıca proses və ya sabit yaddaş bloku ayırmır: boş təşkilat və ya boş verilənlər bazası yaradıldıqda diskdə yalnız təxminən 1 KB metaməlumat əlavə olunur; boş cədvəl yaradıldıqda isə cədvəl strukturuna aid yalnız bir neçə yüz bayt metaməlumat əlavə edilir.

İş vaxtı metaməlumatları və məlumat blokları ehtiyaca görə yüklənir, boş qalanlar isə avtomatik olaraq silinir. Klasterdə milyonlarla agentin yaratdığı, lakin uzun müddət fəal olmayan verilənlər bazaları və cədvəllər olsa belə, sorğu olmadıqda yaddaş xərcləri demək olar ki, sıfırdır; sorğu gələndə isə dərhal cavab verilir, biznes yükü kəskin artdıqda eyni alt qat fragment mexanizmi avtomatik olaraq üfüqi şəkildə genişlənir.

#### Uzaq perspektiv planları

Gələcəkdə eyni bazada Valkey, MariaDB və Oracle protokollarına dəstək genişləndiriləcək.

Bu, sadəcə bir neçə verilənlər bazasını eyni prosesə yerləşdirmək deyil, alt qatdakı ayrılma dizaynından irəli gələn həlldir:

- Protokol və anbar icrasının ayrılması:

  Obyekt anbarı, paylanmış əməliyyat açar-dəyəri, indekslər, tam mətn axtarışı, eləcə də ümumi SQL sorğu planları və icraçılarının hamısı konkret verilənlər bazası protokollarından ayrılıb.

  Yeni verilənlər bazası protokolunu əlavə etmək üçün yalnız müvafiq şəbəkə protokolunu və sintaksis dialektini uyğunlaşdırmaq kifayətdir; sınaqdan keçirilmiş anbar və icra nüvəsindən birbaşa istifadə edilə bilər.

- Vahid çoxmüstəvili izolyasiya və açar fəzası ayrılığı:

  Şəbəkə dinləməsi, təşkilat izolyasiyası, icazə yoxlaması və real vaxt istifadə ölçülməsi dizaynın ilk mərhələsindən mühərrik növlərinə uyğun abstraksiya edilib; müxtəlif protokollar məlumatları müstəqil açar fəzası prefiksləri ilə saxlayaraq bir-birinə təsir göstərmir.

  Gələcəkdə bir neçə verilənlər bazası protokolu işə salındıqda belə, hər bir verilənlər bazası üçün ayrıca quraşdırma və ehtiyat nüsxələmə tələb olunmadan yalnız vahid anbar klasteri və əməliyyat-baxım sistemi idarə ediləcək.

### Serversiz funksiya icra mühiti qatı

Cloudflare-in açıq mənbəli [workerd](https://github.com/cloudflare/workerd) mühərriki serversiz funksiya icra mühiti kimi inteqrasiya edilib; bu, agentlərin və tərtibatçıların biznes məntiqini birbaşa məlumatların yanında yerləşdirməyə imkan verir.

- Eyni proses daxilində verilənlər bazasına, obyekt anbarına və e-poçta birbaşa əlaqə:

  Funksiyalar AnyDB-nin eyni xidmət sistemində işləyir və daxili bağlamalar vasitəsilə həmin təşkilatın verilənlər bazasına (yalnız oxu və ya oxu-yazma), obyekt anbarı vedrələrinə və e-poçt göndərmə imkanlarına birbaşa daxil ola bilir.

  Biznes kodu artıq xarici əlaqə zəncirləri və çoxsaylı üçüncü tərəf interfeys açarları yığmağa ehtiyac duymur, həmçinin xarici şəbəkə şlyuzları üzərindən əlavə gecikmələrdən qurtulur.

  Həmçinin şifrələmə açarlarının idarə edilməsi, standart `fetch` sorğuları və çıxış şəbəkəsi siyasətlərinin idarə edilməsi təmin edilir.

- Atomik yayım və əməliyyat hadisəsinin işə salınması:

  Kod paketi versiya siyahısı ilə atomik şəkildə yayımlanır və dəyişdirilir; quraşdırma zamanı əlaqəli zamanlaşdırılmış tapşırıqların konfiqurasiyaları da avtomatik olaraq sinxronlaşdırılır.

  Daxili, verilənlər bazası əməliyyatlarının göndərmə qutusu əsasında işə salınan hadisə mexanizmi: biznes verilənlər bazasına yazı edərkən eyni əməliyyat daxilində işə salınacaq hadisə də qeyd olunur; bu, məlumatların təsdiqlənməsi ilə funksiyanın işə salınmasının ciddi şəkildə uyğun olmasını təmin edir, çatdırma uğursuz olduqda isə eksponensial gecikmə ilə avtomatik təkrar cəhd edilir.

- Çoxmüstəvili izolyasiya və resurs maneələri:

  V8 izolyasiya sandboksunda işlədilir; core-ə görə paralel instans sayı idarə olunur, tək instans yaddaşı (standart 64 MB) və tək icra vaxt limiti (standart 30 saniyə) qoyulur, anormal skriptlərin düyünü sıradan çıxarması qarşısı alınır.

### Zamanlı tapşırıq qatı

Paylaşımlı açar-qiymət əsası üzərində qurulan bəhdus sədləşdirmə qatı; tək mühərriklə həm məlumat bazasının dövri tapşıqlarını, həm də serversiz funksiyaların zamanlı oyatılmasını eyni vaxtda qaplayır, ayrıca xarici sədləşdirmə sisteminin quraşdırılmasına ehtiyac qalmır.

- `pg_cron`-a və xidmətlərarası sədləşdirməyə uyğunluq:

  Məlumat bazası daxilində `pg_cron` 1.6 ilə yerli uyğunluq; standart SQL ilə dövri tapşıqlar və tək dəfəlik zamanlı tapşıqlar idarə olunur, icra tarixçəsi sorğulanır.

  Eyni sədləşdirmə mühərriki plana görə serversiz funksiyaları və ya hadisə axınlarını birbaşa işə salır; dövri data təmizlənməsi, zamanlı hesabat cəmi və aqentlərin zamanlı oyatılması üçün uyğundur.

- Paylaşımlı təkrar icradan qorunma və nasazlıqdan öz-özünə bərpa:

  Sədləşdirmə vəziyyəti paylaşımlı açar-qiymət bölməsində saxlanılır; bölmə dövrü qəfəsi və tapşırıq icarəsi (standart 30 saniyə) ilə icra iddiası aparılır.

  Hər mövcud tapşırıq eyni vaxt nöqtəsində yalnız qanuni baş düyün tərəfindən bir dəfə qəbul edilir; icra düyünü vasitədən qusanda, icarə müddəti bitdikdə digər düyün avtomatik qəbul edir — nə təkrar icra, nə də çatmamaq olmur.

- Hadisə əsaslı oyatma və paralellik idarəetməsi:

  Sədləşdirmə dövrü ən erkən bitmə vaxtına görə dəqiq uyanış rejimində işləyir; yeni tapşırıq yazıldıqda və ya bölmə dəyişdikdə dərhal reaksiya göstərir, yüksək tezlikli boş gözləmənin CPU-yə yük vurmasının qarşısını alır; eyni vaxtda tək düyündə maksimum paralel tapşırıq sayı məhdudlaşdırılır, mərkəzi yükün aşağı axını sıradan çıxarması qarşılanır.

### Poçt, sertifikat və domen adının təhlili

«Bir cümlə ilə tam saytın işə salınması» ssenarisinə yönəlmişdir; lazımlı hallarda aktivləşdirməklə sayt backendi üçün adətən istifadə olunan şəbəkə və rabitə infrastrukturunu tamamlayır; eyni saxlama və çoxtenantlı icazə sistemini paylaşır:

- Poçt xidməti: lazımlı hallarda giriş poçt qəbulu və çıxış poçt göndərişi qabiliyyətləri aktivləşdirilir, serversiz funksiyalarla əlaqəli poçt emalı dəstəklənir.
- Sertifikatların avtomatik tələb edilməsi: domen TLS sertifikatları mərkəzləşdirilmiş şəkildə yoxlanılır, saxlanılır və paylanır; çoxsaylı domen üçün HTTPS əməliyyatları sadələşdirilir.
- Səlahiyyətli domen təhlili: daxili UDP/TCP səlahiyyətli domen adı təhlili xidməti; məlumat bazası və obyektlər saxlama ilə bərabər şəkildə sayt hostinqini bir tərəfdə tamamlayır.

### Çoxtenantlı idarəetmə qatı

Bəhdus çoxtenantlı mexanizm bütün protokollara nüfuz edir, sayı böyük təşkilatlar eyni klasteri təhlükəsiz şəkildə paylaşır.

- Yüngül izolyasiya:

  Təşkilat və məlumat bazasına görə data məkanı və icazələr ayrılır; boşda olan təşkilatlar daimi thread və yaddaş demək olar ki, tutmur.

- Vaxt limiti və kvota:

  Təşkilat, məlumat bazası, rol və sessiya dərəcəli vaxt limiti dəstəklənir; PostgreSQL və S3 resurs kvotaları bəhdus məhdudlaşdırılır.

- Realvaxt ölçmə:

  Təşkilata görə hesablamalar, oxuma-yazma və saxlama istifadəsi davamlı statistikalanır; birbaşa fəhtəsxana və xərçət paylanması ilə əlaqələndirmə asanlaşdırılır.

### Qatların necə inteqrasiyası

Qatlaşma bir neçə mikroxidmə arasındakı gediş-geliş demək deyil. AnyDB iki mexanizm vasitəsilə bütün qabiliyyətləri bəhdus bir bütünə inteqrasiya edir.

- Eyni prosesdə birbaşa əlaqə və düyünlərarası şəffaf keçid:

  Tək maşında quraşdırdıqda qatlar eyni proses daxilində birbaşa çağırılır; şəbəkə serialization xərcləri yoxdur.

  Bir neçə maşına bölündükdən sonra eyni interfeyslər avtomatik olaraq düyünlərarası QUIC şəbəkə çağırışlarına keçir (daxili şəbəkədə standart olaraq şifrələməsiz + CRC32C yoxlama xərcləri azalır, ictimai şəbəkə arası keçidlərdə ikiistiqamətli TLS şifrəli təsdiqi aktivləşir); yuxarı qatdakı məntiq dəyişmir.

- Lazımlılıqdan asılı kəsilmə və kataloq əsaslı rol tərtibi:

  Server tərəfi kompilasiya zamanı lazımlılıqdan asılı modulların kəsilməsini dəstəkləyir; runtime-da konfiqurasiya qovuğuna müvafiq `.nt` faylı qoyulması ilə yerli rol müəyyən olunur.

  Eyni image həm qədrətli tək düyün işə salmaq, həm də təmiz saxlama düyünü, konsensus şahid düyünü, background birləşdirmə düyünü və ya haləsiz protokol qapısı kimi bölünmək üçün istifadə oluna bilər.

## Arxitektura üstünlükləri

### Yüksək sıxlıqlı mikro-BM və çox aşağı boşda saxlama xərcləri

- Tək core üçün çox aşağı daxili səs-küy:

  Əsas təbii olaraq inhisar edilmiş core-ə-dək tək-thread runtime [hio](https://atomgit.com/anydb/hio) üzərində qurulur; tək core daimi yaddaşı 64 KB-dan aşağıdır, core daxilində qüfəsiz sədləşdirmə aparılır.

  11 platforma-üstü real maşında, 103 benchmark ssenarisinin müqayisəsində, əsaslı Rust async runtime-a nisbətən orta mərtəbə xısalması ×1.4-dir.

- Böyük miqdardakı boşda bağlantılar demək olar ki, yaddaş tutmur:

  Linux-da 20,000 boşda TCP bağlantısının yalnızca 311.2 KiB heap yaddaşı tutması, hər bağlantıya 15 bayt düşməsi (bax: [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Uzunmüddətli boşda olan sessiyalar avtomatik dehidratasiya-yuxu rejiminə keçir və boşda fiziki yaddaşı əməliyyat sistemində sərbəst burudur.

- Boşda mikro-BM-lər üçün sıfır daimi proses:

  Təşkilatlar və məlumat bazaları bəhdus açar məkanında yüngül şəkildə ayrılır; boşda olan BZ-lərə ayrıca proses və ya sabit yaddaş havuzu ayırmır, tək maşınlarda böyük sayda yuxuda olan BZ-lər saxlanıla bilər.

### Saxlama xərclərinin kəskin azalması

- Erasure coding və şəffaf sıxışdırmanın tətbiqi:

  Erasure coding ənənəvi üçlü nüsxəyə nisbətən disk məkanının 50 faizdən 58 faizdən çoxunu qənaət edir; sonra `mzstd` və LZ4 təbəqəli şəffaf sıxışdırma əlavə olunur — strukturlaşdırılmış və mətn növü məlumatların real disk zəmti ənənəvi sıxışdırılmamış üçlü nüsxənin dörd dəfədən səkkiz dəfəyə qədər azalır.

- Xarici obyektlər saxlama fəhtəsxanalarından xilas:

  Data birbaşa öz disklərinə düşür; xarici bulud obyektlər saxlamasının sorğu haqları və xarici şəbəkə trafiki xərcləri kəsilir.

### Tək BZ limitinin aşılması, hamar üfuqi genişlənmə

- Çox yüngül başlanğıc, həddən artıq trafikdə BZ köçürülməsi yoxdur:

  Tək BZ-nin 10 GB və tək nöqtə yazma məhdudiyyəti ilə sıxışdırılmış həlllərdən fərqli olaraq, AnyDB təməl səviyyədə paylaşımlı bölməli saxlama əsasındadır.

  İxtiyarla yaradılan mikro-BZ-lər trafik kəskin artanda avtomatik olaraq bölmələr və düyünlər üzərində genişləyir; fasiləsiz bölmə və ya mühərrik-üstü köçürmə tələb olunmur.

- Background birləşdirmə və onlayn sorğuların ayrılması:

  Disk üçün ağır olan data birləşdirməsi və geri qaytarma ayrıca aşağı xərc maşınlarında işlədirilə bilər; yüksək paralellikdə sorğaların gecikməsini sabit saxlayır.

### Tək əsas platforma bütün steki qaplayır, əməliyyat xərclərini azaldır

- Bir neçə xarici xidmətin yığılmasından xilas:

  Tək image bəhdus olaraq məlumat bazasını (vəktorrə və tam-mətn axtarış daxil), S3 obyektlər saxlamasını, lazımlı hallarda aktivləşdirilən domen təhlilini, sertifikatların avtomatik tələbini, poçtu, zamanlı tapşıqları və serversiz funksiyaların runtime-ını daşıyır.

  Onlarla xarici bulud xidmətləri arasında təkrar-təkrar açar tənzimlənməsinə ehtiyac qalmır; tək təşkilat ətrafında icazələr, limitlər və bir kliklə geri qaytarma bəhdus şəkildə idarə olunur.

- Yerli qorunma və istismar əsaslı ölçmə:

  Dərəcəli vaxt limiti, resurs kvotaları və realvaxt istifadə ölçməsi bütün protokolları qaplayır; nəzarətdən çıxmış tapşıqları saxlamaqla yanaşı, real istismar əsaslı birbaşa fəhtəsxana asanlaşdırılır.

## Tək maşında inkişaf öyrənişi

Rəsmi image [Docker Hub](https://hub.docker.com/r/anydb/anydb)da (`anydb/anydb`) yayımlanır; Linux AMD64 və ARM64 arxitekturaları təmin edilir, imtiyazsız `distroless` əsasında qurulur.

Image daxilində server tərəfi `anydbd`, istifadəçi tərəfi `anydb` və standart tək-düyün konfiqurasiyası var; işə salındıqda obyektlər saxlama, PostgreSQL, S3 qapısı və idarəetmə/monitorinq interfeysləri aktivləşir.

### Tək əmrlə işə salma

Image-i çəkin və davamlı qovşuqlu tək-düyün instansını işə salın; şifrəni öz parolunuzla əvəz edin:

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Standart olaraq açıq olan yerli portlar:

- `127.0.0.1:5432`: PostgreSQL protokol girişi; standart istifadəçi adı və BZ adı hər ikisi `anydb`-dir.
- `127.0.0.1:9000`: S3 obyektlər saxlama girişi; standart olaraq SigV4 imza yoxlaması açıqdır.
- `127.0.0.1:9187`: Əməliyyat idarəetmə girişi; `/livez` canlılıq yoxlanması, `/healthz` hazırlıq yoxlanması və `/metrics` monitorinq göstəriciləri təqdim olunur.

Əgər datanı birbaşa ev maşın qovuğuna asmaq istəyirsinizsə, imtiyazsız konteynerin (standart UID `65532`) yazma icazəsi çatışmazlığından qaçınmaq üçün cari istifadəçi ilə uyğun `--user` ötürmək tövsiyə olunur:

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Düyünün sağlam vəziyyətini yoxlama

Düyünün hazır olduğunu təsdiqləyin və göstəricilərin çıxışına baxın:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Görüntünün daxili diaqnoz əmrini birbaşa işlədərək PostgreSQL protokol yığınını da yoxlaya bilərsiniz:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Veritabanına qoşulun və dayanıqlı saxlamanı yoxlayın

Görüntüdə `anydb` müştərisi əvvəlcədən daxildir; hətta ev sahibi sistemdə `psql` quraşdırılmamış olsa belə, birbaşa cədvəl yarada və sorğu edə bilərsiniz:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Yerli sistemdə `psql` və ya istənilən dil üçün PostgreSQL sürücüsü quraşdırılıbsa, standart üsulla birbaşa qoşulun:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Konteyneri yenidən başladın və məlumatların alt səviyyəli obyekt seqmenti yaddaşında dayanıqlı şəkildə saxlandığını təsdiqləyin:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Bir neçə təşkilatın idarə edilməsini və S3 şlyuzunu sınayın

Daxili müştəri vasitəsilə təşkilat yaradın və təşkilatlar siyahısına baxın:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Eyni düyündəki S3 şlyuz portunu yoxlayın. Kök yola anonim giriş S3 standartlarına uyğun olaraq `403 AccessDenied` qaytarırsa, bu, autentifikasiya zəncirinin qüvvədə olduğunu göstərir:

```sh
curl -i http://127.0.0.1:9000/
```

Təşkilat üçün giriş açarı verdiyinizdən sonra istənilən S3-ə uyğun SDK-nın və ya komanda xətti alətinin ucunu `http://127.0.0.1:9000` ünvanına yönəldərək eyni instans daxilində obyektləri oxuyub yaza bilərsiniz.

### Compose vasitəsilə yerli inkişaf mühitini orkestrasiya edin

Uzunmüddətli yerli inkişaf üçün parolları, məlumat volümlərini və sağlamlıq yoxlamalarını idarə etmək məqsədilə `compose.yaml` istifadə tövsiyə olunur:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Başladın və sağlamlıq yoxlamasının uğurla keçməsini gözləyin:

```sh
docker compose up -d --wait
docker compose ps
```

Parolsuz veb konsolu (pgAdmin 4, DbGate və s.) və ya nativ PostgreSQL müqayisə mühiti ilə bir klikli orkestrasiya lazımdırsa, müstəqil [konteyner yerləşdirmə anbarından](https://github.com/anydb-run/docker) birbaşa istifadə edə bilərsiniz (Çin içi güzgü: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Klaster yerləşdirmə təlimatı

Tək düyünlü sistemdən klasterə keçmək üçün görüntünü dəyişməyə və ya xarici koordinasiya komponentləri əlavə etməyə ehtiyac yoxdur.

Hər ev sahibi sistem üçün yalnız bir [NestedText](https://nestedtext.org/) konfiqurasiya qovluğu hazırlayıb onu `/etc/anydb` yoluna bağlamaq kifayətdir; bununla üçdüyünlü yüksək mötəbərlik klasterini başlata və ya daha sonra hesablama ilə saxlama ayrılışı arxitekturasına bölə bilərsiniz.

### Port və şəbəkə planlaşdırması

Xarici portlardan (`5432`, `9000`, `9187`) əlavə, düyünlərarası QUIC rabitəsi `peer_listen` portundan başlayaraq ardıcıl üç UDP portundan (sözbazı `9200`–`9202`) istifadə edəcək.

Yerləşdirmədən əvvəl klasterin daxili şəbəkə firewallunda bu UDP portları qrupuna girişə icazə verin.

### Ssenari 1: Üçdüyünlü simmetrik yüksək mötəbərlik klasteri

Daxili şəbəkədəki üç ev sahibi sistemin müvafiq olaraq `10.0.0.1` (düyün 1), `10.0.0.2` (düyün 2) və `10.0.0.3` (düyün 3) olduğunu fərz edək. Onlar birgə üç nüsxəli şahid konsensusu və `2+1` silinmə kodlu obyekt hovuzu yaradaraq, tək düyünün fasiləsinə baxmayaraq məlumat itkisi və xidmət dayanması olmadan işə davam edə bilər.

Düyün 1-də `./conf` konfiqurasiya qovluğunu yaradın və aşağıdakı dörd faylı daxil edin:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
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

Düyün 2 və düyün 3-də eyni qovluqdan istifadə edin, yalnız `node.nt` faylında `node_id` və `peer_listen` dəyərlərini müvafiq olaraq `2` / `10.0.0.2:9200` və `3` / `10.0.0.3:9200` kimi dəyişdirin。

Üç əsas maşində (host) yerli konfiqurasiya və məlumat qovluqlarını ayrı-ayrılıqda qoşun, konteynerləri host şəbəkə rejimində başlatın:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Bütün üç düyün başladıqdan sonra, düyün hazır vəziyyətini və şahid konsensus üzvlərini yoxlayın:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Bu məqamda istənilən düyünün `5432` və ya `9000` portuna yazılan məlumat, parçalama marşrutlaşdırması və obyektlər qatı vasitəsilə avtomatik olaraq düyünlararası davamlı saxlanma ilə tamam olunur; biznes tərəfi ön planda adi dördüncü qat yük balansı qoşaraq xaricə bərabər giriş təmin edə bilər。

### Səhnə 2: Rol əsasınca ayrıştırılmış saxlama və hesablamalar klasteri

İş yükü davamlı artdıqca, vəziyyət saxlayan yaddaşı vəziyyətsiz hesablama girişindən ayırmaq olar, hər qatı müstəqil şəkildə genişləndirib kiçildmək olar.

- Müstəqil vəziyyətsiz protokol qapısı (məsələn, 4-cü düyün `10.0.0.4`):

  `node.nt`-də yerli yaddaş və konsensusu söndürün, yalnız arxa plan klasterinə aparan marşrut siyahısını saxlayın və konfiqurasiya qovluğuna yalnız `pg.nt` və ya `s3.nt` yerləşdirin.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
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

- Müstəqil asinxron sıxma düyünü:

  Aşağı xərc maşında `compact.nt`-ni quraşdırın və `anydbd --roles compact` əmrini və ya müstəqil demon prosesi `anydb-compactd`-ni işə salın.

  LSM birləşməsini və zibil toplanmasını onlayn sorğu düyünlərindən çıxarın.

- Müxtəlif server otaqları arasında ikitərəfli TLS gücləndirməsi:

  Düyünlər ictimai şəbəkə üzərindən ünsiyyət qurarkən, `node.nt`-nin `tls` bölməsində tam `peer_ca_cert`, `peer_cert` və `peer_key` parametrlərini quraşdırmaq və düyünlərarası QUIC ikitərəfli autentifikasiyası və şifrələməsini aktivləşdirmək zərurətdir.

- Linux-da yalın NVMe vasitəsilə birbaşa yazma:

  İstehsal yaddaş düyünləri `obj.nt`-nin `nvme_li` sahəsində yalın bloklu cihazın yolunu müəyyən edə bilər.

  Boş yalın diski ilk dəfə ilkinləşdirərkən, sistem diskinə səhvən yazılmasının qarşısını almaq üçün `--roles obj --init-raw-cluster <32-bit altılıq klaster identifikatoru> --init-raw-device <əsas cihaz nömrəsi:ikinci cihaz nömrəsi:bayt sayı>` parametrləri ilə cihaz kimliyini açıq şəkildə təsdiqləmək lazımdır.

### Konfiqurasiya parametrlərinə sürətli baxış

`node.nt`-nin çox işlədilmiş sahələrinin izahı:

- `node_id`: Klaster daxilində unikal düyün nömrəsi.
- `worker_core_cnt`: İşçi nüvələrin sayı; sistem hər işçi nüvəyə müstəqil hadisə dövrəsi əlaqələndirir və arxa plan zibil toplanması ilə dəyişiklik axınlarını emal etmək üçün əlavə infrastruktur nüvələrini saxlayır.
- `pin_cpu_li`: İxtiyari CPU nüvələri əlaqə siyahısı (məsələn, `1,2,3,4`); istehsal mühitində nüvələr arası təcrid üçün istifadə olunur.
- `keyspace_prefix`: Bütün mühərriklər tərəfindən ortaq istifadə olunan açar fəzasının məntiqi prefiksi.
- `data_dir`: Yerli obyekt hissələrinin və kataloq meta-məlumatlarının disyə yazıldığı yol.
- `admin_listen`: Sağlamlıq yoxlaması, monitorinq göstəriciləri və idarəetmə interfeysinin dinləmə ünvanı.
- `peer_listen`: Düyünlərarası daxili QUIC kanalının dinləmə ünvanı.
- `consensus`: Klaster identifikatoru `cluster_id`, konsensus üzvləri `consensus_peer_li`, toxum ünvanları `seed_li`, şahidlər siyahısı `witness_li` və ilkin şard sayı `shard_count`.
- `tls`: Müştəri ilə düyün arasında ötürmə təhlükəsizliyi konfiqurasiyası; `mode` (`disabled`, `allow`, `require`), `cert`, `key` və düyünlərarası ikitərəfli autentifikasiya üçün `peer_ca_cert`, `peer_cert`, `peer_key` parametrlərini əhatə edir.
- İxtiyari rol faylları: Eyni qovluqda `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` və `mail.nt` fayllarını ehtiyaca uyğun əlavə etmək və ya silmək olar.

## Mənbə kodundan quraşdırma

Əgər ikili faylın həcmini rolə uyğun azaltmaq və ya əsas qovşağın inkişafında iştirak etmək lazımdırsa, əsas repozitoriyun kök qovluğunda ilkinləşdirmə aparıb kompilyasiya etmək olar:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Rolların birləşməsinə görə müstəqil quraşdırma nümunələri:

```sh
# Yalnız yaddaş təməlinin (obyektlər, açar-dəyər, konsensus və sıxma) quraşdırılması
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Yalnız PostgreSQL və S3 qapılarının quraşdırılması
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Tək repozitoriyalı iş sahəsinin yoxlanılması, modullar üzrə testlərin icrası və oflayn quruluş təlimatları haqqında [Tək repozitoriyalı quruluş və testlər](https://atomgit.com/anydb/anydb/blob/main/BUILD.md) sənədinə baxın.

## Əlaqəli repozitoriyalar və əlavə oxu materialları

- [Docker Hub rəsmi imicləri](https://hub.docker.com/r/anydb/anydb): Linux AMD64 və ARM64 arxitekturaları üçün əvvəlcədən qurulmuş imiclər.
- [Konteyner orkestrasiyası və bir kliklə inkişaf mühiti](https://github.com/anydb-run/docker): Tək maşın və iki məlumat bazalı inkişaf orkestrasiyası, nativ PostgreSQL müqayisə mühiti və veb konsolu.
- [Uyğunluq test dəsti](https://atomgit.com/anydb/compat): Real sürücülər və açıq mənbəli tətbiqlər üçün ucdan uca uyğunluq yoxlaması.
- [Məhsuldarlıq qiymətləndirmə iş sahəsi](https://atomgit.com/anydb/bench): YCSB, TPC-H və obyekt saxlama qarışıq yüklü baz testləri.
