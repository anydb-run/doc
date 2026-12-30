# Münasibət verilənlər bazası qatı

Obyekt anbarı qatının üzərində PostgreSQL ilə yerli şəkildə uyğun, həm tək maşın rejimində yüngüllüyü, həm də üfüqi genişləndirmə imkanlarını təmin edən paylanmış münasibət verilənlər bazası qurulur.

## PostgreSQL ilə uyğunluq

- Yerli protokol və ekosistem uyğunluğu:

  PostgreSQL xətt protokoluna birbaşa uyğundur; `psql` və müxtəlif dillərdəki mövcud driverlər vasitəsilə biznes kodunu dəyişdirmədən qüsursuz şəkildə qoşulmaq mümkündür.

  Əməliyyatların tam dəstəyi, sorğu optimallaşdırması, cədvəllərin onlayn dəyişdirilməsi və lojik replikasiya təqdim olunur; əsas verilənlər bazası kimi işləməklə yanaşı, ehtiyat nüsxə, yalnız-oxu paylanması və ya rəvan köçürmə üçün mövcud PostgreSQL lojik replikasiya axınlarına abunə olmaq da mümkündür.

- Qutudan çıxan daxili plaginlər:

  Aşağıdakı geniş istifadə olunan PostgreSQL plaginlərini Rust dilində yenidən yazaraq mühərrikin tərkibinə daxili şəkildə daxil etmişik; xarici dinamik kitabxanaların quraşdırılmasına ehtiyac yoxdur, aktivləşdirmək üçün `CREATE EXTENSION` əmrini icra etmək kifayətdir:

  - [pgvector](https://github.com/pgvector/pgvector): Vektorların saxlanması və oxşarlıq axtarışı; agentlərin yaddaşı və semantik axtarış üçün istifadə olunur.
  - [pg_cron](https://github.com/citusdata/pg_cron): Verilənlər bazasında daxili vaxtlaşdırılmış tapşırıqlar; standart Cron sintaksisi ilə SQL əməliyyatlarını müəyyən aralıqlarla icra edir.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Üçlüklərə əsaslanan mətnin qeyri-dəqiq uyğunlaşdırılması və oxşarlıq axtarışı.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Hashlama, şifrələmə və parol xülasələri kimi geniş istifadə olunan şifrələmə və şifrəni açma funksiyaları.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Müxtəlif standart formatlarda qlobal bənzərsiz UUID identifikatorları yaradır.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Böyük-kiçik hərfləri nəzərə almayan simvol tipli; əsasən e-poçt ünvanları və istifadəçi adları üçün istifadə olunur.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Çoxdilli simvolların aksent nişanlarını aradan qaldıraraq vahid axtarışı asanlaşdırır.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Simvollar arası redaktə məsafəsini və səslənmə oxşarlığını hesablayır.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Bir sütunda yüngül açar-deyər cütləri toplusunu saxlayır.

  Bundan əlavə, mühərrik çin və çoxdilli tam mətn axtarışını yerli şəkildə dəstəkləyir, həmçinin ehtiyaca görə xarici PostgreSQL plaginlərinin yüklənməsinə imkan verən yerli C genişləndirmə uyğunluq qatı təqdim edir.

## Obyekt anbarı üzərində qurulmuş açar-deyər mühərriki

- Obyekt anbarına yönəlmiş paylanmış mühərrik ([SlateDB](https://github.com/slatedb/slatedb) istinadla):

  Ənənəvi verilənlər bazaları cədvəlləri və indeksləri birbaşa bir qrup yerli fayla yazır; bu da tək maşının tutumu və fayl descriptoru sayı ilə məhdudlaşır.

  AnyDB, [SlateDB](https://github.com/slatedb/slatedb) yanaşmasını nəzərə alaraq paylanmış LSM mühərrikini birbaşa obyekt anbarı qatı üzərində qurur: yazma əməliyyatları əvvəlcə yazma öncəsi jurnalda saxlanılır, verilənlər diski boşaldıldıqdan sonra dəyişdirilməz, sıralanmış verilənlər faylları və versiya siyahıları formalaşır və hamısı obyekt anbarı qatında saxlanılır.

  Ənənəvi üç nüsxəli paylanmış verilənlər bazaları ilə müqayisədə (verilənlər üç nüsxədə saxlanılır və hər üç nüsxə ayrı-ayrılıqda yenidən birləşdirilir), obyekt anbarı qatında birbaşa yerləşmə silinmə kodu və şəffaf sıxışdırma üstünlüklərini təbii şəkildə miras alır; disk tutumu yarıdan çox azalır, çoxnüsxəli yenidən birləşdirmənin yaratdığı əlavə yazma və hesablama itkiləri də aradan qalxır.

  Fon rejimində verilənlər fayllarının birləşdirilməsi və zibilin təmizlənməsi yalnız bir dəfə icra olunur; üstəlik, bu işlər ucuz maşınlar üzərində tətbiq edilmiş ayrıca `anydb-compactd` prosesinə bölüşdürülərək onlayn sorğuların CPU və disk zolağını işğal etmədən asinxron şəkildə tamamlana bilər.

- Obyekt anbarı ilə verilənlər bazası mühərrikinin birləşdirilməsi uzaq çağırış xərclərini aradan qaldırır:

  Bazarda geniş yayılmış «verilənlər bazası + bulud obyekt anbarı» həllərində hər jurnal yazma və ya soyuq verilənlərin geri yüklənməsi zamanı xarici S3 xidmətinə HTTPS çağırışı edilməlidir; domen adının həll edilməsi, şifrəli əl sıxışdırması, imza ilə autentifikasiya və şlyuz vasitəsilə ötürülmə səbəbindən tək sorğu adətən 10–50 millisekund çəkir, uzun quyruq hallarında isə 50–150 millisekunddan çox ola bilər. Yüksək tezlikli yazma əməliyyatları həmçinin əhəmiyyətli interfeys çağırışları hesabı yaradır.

  AnyDB obyekt anbarı ilə verilənlər bazası mühərrikini vahid sistemdə birləşdirərək xarici S3 şlyuz kanalını tamamilə aradan qaldırır:

  Tək maşın və ya hesablama-anbar qarışıq düyünlərdə verilənlər bazası mühərriki eyni proses daxilində obyekt anbarı qatına birbaşa müraciət edir; şəbəkə serializasiyası xərcləri sıfırdır, birbaşa yerli NVMe oxu-yazma əməliyyatlarından istifadə olunur, tək gediş-gəliş 0,1–0,5 millisekund səviyyəsindədir.

  Çoxdüyünlü klasterlərdə, hətta müxtəlif maşınlar arasında oxu-yazma zamanı da düyünlər arası yüngül QUIC ikili uzunmüddətli birbaşa əlaqədən istifadə olunur (daxili şəbəkədə standart olaraq şifrələnməmiş birbaşa ötürülmə və CRC32C yoxlaması, internet üzərindən isə ehtiyaca görə ikitərəfli TLS şifrəli autentifikasiyası tətbiq edilir); yerli şəbəkədə gediş-gəliş adətən 0,5–2 millisekund çəkir.

  Ümumi hesablamalara görə, xarici bulud obyekt anbarına qoşulan arxitekturalarla müqayisədə AnyDB əməliyyat jurnallarının sinxron yazılması və soyuq sorğuların geri yüklənməsi sahəsindəki iki əsas yolda gecikməni adətən 10–50 dəfə azalda bilir (bir neçə on millisekunddan submillisekund və ya 1–2 millisekund səviyyəsinə), eyni zamanda xarici obyekt anbarının sorğu başına hesablanan xərclərini tamamilə aradan qaldırır.

  8 nüvəli YCSB etalon testində ucdan-uca SQL nöqtə sorğularının median gecikməsi təxminən 0,13 millisekund, oxu-yazma qarışıq yükündə median gecikmə isə təxminən 0,86 millisekund olmuşdur; ümumi cavab yerli verilənlər bazası səviyyəsindədir.

## İki səviyyəli qarışıq keş və ehtiyaca görə soyuq oxu

- Yaddaş və yerli diskdən ibarət iki səviyyəli qarışıq keş ([foyer](https://github.com/foyer-rs/foyer) istinadla):

  Obyekt anbarının aşağı xərci və sonsuz tutumunu, həmçinin yerli verilənlər bazası səviyyəsində aşağı gecikməni bir araya gətirmək üçün mühərrik [foyer](https://github.com/foyer-rs/foyer) yanaşmasını nəzərə alaraq hər nüvə üçün kilidsiz iki səviyyəli qarışıq keş həyata keçirib.

  Birinci səviyyədə yaddaş daxilində `S3-FIFO` keşindən, ikinci səviyyədə isə yerli NVMe bölgə diski keşindən istifadə olunur; tez-tez daxil olunan isti verilənlər bloklarını yalnız diske keçirmək üçün tezlik filtrindən istifadə edilərək, bəzən baş verən böyük cədvəl skanlarının isti keşi boşaltmasının qarşısı alınır.

  Eyni verilənlər blokuna eyni vaxtda daxil olan geri yüklənmə sorğuları da avtomatik olaraq birləşdirilərək təkrarlanmadan çıxılır; bu, isti verilənlərin keşdən çıxmasının keşin çökməsinə səbəb olmasının qarşısını alır.

- Ətraflı ehtiyaca görə soyuq oxu:

  Soyuq sorğu keşdə tapılmadıqda, bütün verilənlər faylını yükləməyə ehtiyac yoxdur.

  Nöqtə sorğuları standart 16 KB verilənlər bloku ölçüsü (4 KB–64 KB arasında tənzimlənə bilər) ilə dəqiq aralıq əsasında götürülür; soyuq faylın son hissəsi ilk dəfə oxunduqda indeks və filtrlər 64 KB-lıq bloklarla birləşdirilərək geri yüklənir.

  Aralıq skanları isə bitişik blokları avtomatik olaraq maksimum 1 MB-lik fasiləsiz oxu hissələrinə birləşdirərək soyuq başlanğıc gecikməsi ilə ardıcıl ötürmə qabiliyyəti arasında tarazlıq yaradır.

## Vəziyyətsiz hesablama və dayanıqlıq təminatı

- Hesablama qatı vəziyyətsizdir, istənilən vaxt genişləndirilə və ya kiçildilə bilər, nasazlıq yükü yoxdur:

  Bağlantılar və sorğuların icrasından məsul SQL şlyuzu tamamilə vəziyyətsizdir, yerli sahədə heç bir daimi məlumat saxlamır, trafikə uyğun olaraq düyünlərin sayı istənilən vaxt artırılıb azaldıla bilər.

  Şerqlərə bölünmüş oxuma-yazma əməliyyatlarını həyata keçirən açar-dəyər hesablama düyünləri də etibarlı məlumatı yerli diskdə saxlamağa arxalanmır: yaddaş yazma buferləri və iki səviyyəli keş yalnız istənilən vaxt atıla bilən sürətləndirmə qatlarıdır; düyünlər şerqlərə yalnız müddətli müstəsra hüquq əsasında xidmət göstərir.

  İstənilən hesablama düyünü gözlənilməzdən enerjisi kəsilə, proses öldürülə və ya birbaşa çıxarılırsa, əl ilə bərpa və ya yerli diskdən köçürmə tələb olunmur.

  Köhnə düyünün müddəti başa çatdıqda (varsayılan olaraq 15 saniyə, ehtiyaca görə konfiqurasiya edilə bilər) və ya o, öhdəliyi ötürmək üçün fəal şəkildə söndürüldükdə, klasterdəki digər düyünlər şerqləri avtomatik olaraq öz üzərinə götürür: əvvəlcə obyekt saxlama qatında dövr nömrəsi atomar şəkildə artırılaraq maneə qurulur və köhnə düyündən qala biləcək gecikmiş yazmalar birbaşa rədd edilməklə beyni bölünmənin qarşısı alınır; sonra obyekt saxlamaqatından ən son siyahı oxunur və diska yazılmamış jurnallar yenidən işlənir, beləliklə xidmət sürətlə bərpa olunur.

- Daimiləşdirmə təminatı (təsdiqlənmiş əməliyyatlarda sıfır itki):

  Münasibət verilənlər bazasındakı bütün əməliyyatların təsdiqlənməsi — istər bir şerqdə, istərsə də şerqlərarası olsun — mütləq sinxron qrup təsdiqi yolundan keçir: bir neçə paralel əməliyyatın əvvəlcədən yazılmış jurnalları partiyalar halında birləşdirilir və yalnız obyekt saxlama qatına daimi şəkildə yazılıb təsdiq alındıqdan sonra müştəriyə təsdiqin uğurlu olduğu bildirilir.

  Bir neçə düyünlü klasterdə jurnallar alt qatda bir neçə maşın üzrə ehtiyatlı şəkildə disklərə yazılır; müştəri `COMMIT` əməliyyatının uğurlu olduğunu aldıqdan sonra, hesablama düyününün növbəti millisekundda enerjisi kəsilərsə belə, təsdiqlənmiş məlumatlar heç vaxt itmir (sıfır məlumat itkisi), təsdiqlənməmiş əməliyyatlar isə nasazlıqdan sonra bərpa zamanı avtomatik olaraq geri alınır.

  Alt qatdakı açar-dəyər mühərriki eyni zamanda seçili asinxron partiya halında diskə yazma rejimini qoruyub saxlayır; bu rejim çox qısa zaman pəncərəsində məlumat itkisinə dözməyə və maksimum ötürmə qabiliyyəti təmin etməyə üstünlük verən keş tipli ssenarilərdə tələbə görə seçilə bilər, standart SQL əməliyyatları isə varsayılan qaydada sinxron diskə yazmanı ciddi şəkildə təmin edir.

## Dağıdılmış əməliyyatların reallaşdırılması

- Mərkəzsiz zaman təminatı və çoxversiyalı anlık görüntülər:

  AnyDB müstəqil mərkəzi zaman serverinə arxalanmır; bununla da mərkəzi tək nöqtə maneəsi və düyünlərarası zaman möhürü əldə etmək üçün əlavə gediş-gəlişlər aradan qaldırılır.

  Hər bir düyün ümumi monoton artan versiya zaman möhürləri yaratmaq üçün qarışıq məntiq saatından (HLC) istifadə edir; bütün məlumatlar açar və zaman möhürü əsasında çoxversiyalı şəkildə saxlanılır, oxuma sorğuları isə birbaşa müvafiq anlık görüntü versiyasını oxuyur, oxuma ilə yazma bir-birini bloklamır.

- Yerli yazma buferi və yüngül saxlama nöqtələri:

  Əməliyyatın icrası zamanı edilən dəyişikliklər əvvəlcə yerli örtük qatında buferlənir və təsdiq edilənədək alt qatdakı saxlama sistemini çirkləndirmir.

  Daxiləşdirilmiş `SAVEPOINT` və lokal geri alma yalnız həmin alt əməliyyatın öz dəyişdirdiyi açarları ləğv edir; xərclər alt əməliyyatın dəyişiklik miqdarı ilə düz mütənasibdir və mürəkkəb biznes məntiqi ilə istisna idarəetməsi üçün uyğundur.

- Bir şerqli sıfır koordinasiya sürətli yolu:

  Əksər hallarda bir verilənlər bazası və ya bir şerq daxilindəki əməliyyatlar mürəkkəb iki mərhələli təsdiq prosedurasını işə salmağa ehtiyac duymur.

  Təsdiq zamanı bütün dəyişikliklər eyni şerqdə yerləşirsə, mühərrik şerq daxilində yazma toqquşmalarını və ilkin şərtləri ardıcıl yoxlayır, bir dəfə sinxron qrup təsdiqi ilə jurnala yazaraq atomar şəkildə qüvvəyə minir; əlavə əməliyyat vəziyyəti qeydi və düyünlərarası koordinasiya xərcləri olmur.

- Şerqlərarası ehtiyaca görə iki mərhələli təsdiq:

  Bir əməliyyat eyni vaxtda bir neçə şerqi dəyişdirdikdə, avtomatik olaraq birincil açarı yeganə atomar təsdiq nöqtəsi kimi istifadə edən iki mərhələli təsdiqə keçir:

  Birinci mərhələ (hazırlıq): iştirakçı bütün şerqlərə paralel şəkildə daimi niyyət kilidləri (birincil açarın yerini və müddətini qeyd edir) və gözləyən qeydlər yazılır, sinxron şəkildə disklərə salınır; istənilən şerq toqquşma aşkar etdikdə əməliyyat dərhal dayandırılır və niyyət kilidləri təmizlənir.

  İkinci mərhələ (birincil açar üzrə atomar təsdiq): birincil açarın yerləşdiyi şerqə təsdiqlənmiş vəziyyət və təsdiq zaman möhürü yazılır, sinxron şəkildə disklərə salınır. Bu addım uğurla tamamlandıqda bütün dağıdılmış əməliyyat atomar şəkildə qüvvəyə minmiş sayılır; koordinasiya düyünü həmin anda çöksə belə, sonradan qalmış niyyət kilidlərini oxuyan sorğular avtomatik olaraq birincil açarın vəziyyətini yoxlayaraq təsdiqi davam etdirəcək və ya müddəti keçmiş kilidləri təmizləyəcəkdir.

  Üçüncü mərhələ (qalan şerqlərdə qüvvəyə minmə): digər iştirakçı şerqlərdəki niyyət kilidləri paralel şəkildə rəsmi məlumat versiyalarına çevrilir və kilid qeydləri təmizlənir.

- Tam təcrid səviyyələri və pessimist sətir kilidləri:

  PostgreSQL standartlarına uyğun `READ COMMITTED` (varsayılan, hər bir ifadə ən son təsdiqlənmiş anlık görüntünü oxuyur), `REPEATABLE READ` (əməliyyat səviyyəli anlık görüntü təcridi) və dağıdılmış `SERIALIZABLE` (təsdiq zamanı oxu çoxluğunu və predikat dövrünü yoxlayaraq yazma əyilməsinin qarşısını alır) təcrid səviyyələrinə yerli dəstək verilir.

  Həmçinin `SELECT ... FOR UPDATE` və `FOR SHARE` pessimist sətir kilidləri dəstəklənir; yüksək rəqabətli populyar sətirlərin yenilənmələri birbaşa növbəyə qoyularaq kilidlənir, optimist təkrar cəhdlərin boşuna dövr etməsinin qarşısı alınır.

## Sonsuz verilənlər bazaları və sonsuz cədvəllər

Standart PostgreSQL-də hər yeni verilənlər bazası və ya cədvəl yaradıldıqda fayl sisteminə yeni qovluq, bir neçə fiziki fayl yaradılır və sistem kataloqları kopyalanır; bu, bir neçə MB disk sahəsi, nəzərəçarpacaq daimi yaddaş və fayl desriptoru tələb edir, on minlərlə belə obyektlə düyün çökə bilər.

AnyDB-də hər bir təşkilat, verilənlər bazası və cədvəl yalnız vahid, sıralanmış açar fəzasındakı yüngül nömrələnmiş prefiksdən ibarətdir; bütün sətir məlumatları, indekslər və sistem kataloqları vahid açar-dəyər kodlaşdırması ilə saxlanılır.

Verilənlər bazası və cədvəl yaratmaq fiziki fayllar yaratmır, ayrıca proses və ya sabit yaddaş havuzu ayırmır: boş bir təşkilat və ya verilənlər bazası yaradıldıqda diskdə yalnız təxminən 1 KB metaməlumat əlavə olunur; boş cədvəl yaradıldıqda isə cədvəl strukturuna aid yalnız bir neçə yüz bayt metaməlumat əlavə edilir.

İş vaxtı metaməlumatlar və məlumat blokları ehtiyaca görə yüklənir, boş qalanlar isə avtomatik silinir. Klasterdə milyonlarla agentin yaratdığı, lakin uzun müddət fəal olmayan verilənlər bazaları və cədvəllər olsa belə, sorğu olmadıqda yaddaş xərcləri demək olar ki, sıfırdır; sorğu gələndə isə dərhal cavab verilir, biznes yükü kəskin artdıqda eyni alt qat şerqləmə mexanizmi

## Uzaq perspektiv planı

Gələcəkdə eyni baza üzərində Valkey, MariaDB və Oracle protokolları üçün dəstək genişləndiriləcək.

Bu, sadəcə bir neçə verilənlər bazasını eyni prosesə yerləşdirmək deyil, əksinə, alt qatın ayrılma dizaynından irəli gəlir:

- Protokol ilə yaddaş icrasının ayrılması:

  Obyekt yaddaşı, paylanmış əməliyyat açar-dəyərləri, indekslər, tam mətn axtarışı, eləcə də ümumi SQL sorğu planı və icraçı — hamısı konkret verilənlər bazası xətti protokollarından ayrılıb.

  Yeni verilənlər bazası protokolunu əlavə etmək üçün yalnız müvafiq şəbəkə protokolunu və sintaksis dialektinə uyğunlaşdırmanı həyata keçirmək kifayətdir; sınaqdan keçirilmiş yaddaş və icra nüvəsi birbaşa yenidən istifadə olunur.

- Birləşdirilmiş çoxtenantlı və açar fəzası təcridi:

  Şəbəkə dinləməsi, təşkilati təcrid, icazələrin yoxlanılması və real vaxt istifadə ölçməsi dizaynın ilk mərhələsindən etibarən mühərrik növünə görə abstraktlaşdırılıb; müxtəlif protokollar məlumatları müstəqil açar fəzası prefiksləri ilə saxlayaraq bir-birinə təsir etmir.

  Gələcəkdə bir neçə verilənlər bazası protokolu işə salındıqda belə, yalnız eyni yaddaş klasterini və istismar sistemi dəstəkləmək kifayət edəcək; hər bir verilənlər bazası üçün ayrıca yerləşdirmə və ehtiyat nüsxələmə tələb olunmayacaq.

## Növbəti addım

- [Funksiyaların işləmə zamanı və genişləndirmə xidmətləri](./runtime.md): Eyni prosesdəki serversiz funksiyalar, vaxtlaşdırılmış tapşırıqlar və veb-sayt arxa infrastrukturunu öyrənin.
- [PostgreSQL-in aktivləşdirilməsi və icazələr](../pg/provision.md): Təşkilat, verilənlər bazası və rol yaradın, daxili genişləndirmələri aktivləşdirin.
- [Qoşulma və gündəlik istifadə](../pg/usage.md): `psql`, dil sürücüləri, vektor axtarışı, vaxtlaşdırılmış tapşırıqlar və hesabat sorğularından istifadə edin.
- [Onlayn klaster](../deploy/cluster.md): Üç düyünlü yüksək mövcudluqlu və ya yaddaş-hesablama ayrılıqlı klaster yerləşdirin.
