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

  İstənilən vaxt yaradılan və uzun müddət yuxuda olan sonsuz mikrodatabazalar qarşısında donanım sərhədlərinə çatır və aciz qalır.

- İdarəetmə mürəkkəbliyi yüksəkdir:

  Təkmilləşdirmə xərcləri azaldildıqca, «bir cümlə ilə veb-sayt yaratmaq» norma halına gəldi.

  Ağıllı agentlər üçün mühit qurmaq, açarları konfiqurasiya etmək yeni əməliyyat xərclərinə çevrilir.

  Məlumat bazaları, obekt saxlanması, domen adları, sertifikatlar, e-poçt və zamanlanmış tapşırıqlar… eləcə də daha çox.

  Çoxsaylı xidmətlər müstəqil işləyir, idarəetmə xərcləri yüksəkdir.

- Miqyasın genişləndirilməsi məhdudlaşdırılıb:

  [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) kimi həllər SQLite və obekt saxlanmasına əsaslanır; yüngül başlasa da, tək baza həcm limiti cəmi 10 GB-dir, yazma əməliyyatları isə tək nöqtəli ardıcıl işləməyə məhdudlaşdırılıb.

  İstənilən bir tətbiqin trafiki və məlumatı kəskin artanda, qısa müddətdə həcm və prozsəss memarlıq tavanına toqrayır.

Yeni dövr yeni memarlıq tələb edir.

AnyDB məhz bu üçün yaradılıb: Rust-dan sıfırdan qurulub, süni intellekt dövrü üçün sonsuz databazaları dəstəkləyən tamstək təməl platforma kimi dizayn edilib.

AnyDB = obekt saxlanma + məlumat bazası + serversiz funksion icra mühiti + zamanlanmış tapşırıqlar + e-poçt serveri + sertifikatların avtomatlaşdırılmış müraciəti + domen adı təhlili + …

## Arxitektura üstünlükləri

### Sonsuz databazalar və sonsuz cədvəllər üçün dəstək

Anan databazalarda hər yeni baza və ya cədvəl yaradıldıqda fayl sistemində yeni qovluqlar və bir neçə fiziki fayl açılır, sistem kataloqları kopyalanır, bir neçə MB disk, nəzərəçarpan dərəcədə xatıma və fayl descriptoru tutulur; on minlərlə obyekt yaradıldıqda düyün batır.

AnyDB-də hər təşkilat, baza və cədvəl bəndirilmiş açar məkanında yüngül nömrələnmiş prefiksdən ibarətdir; fiziki fayl yaradılmır, müstəqil proses və ya sabit xatıma hovuzu da qoşulmur.

Boş təşkilat və ya boş baza yaradıldıqda diskdə cəmi ~1 KB metaməlumat artır; boş cədvəl yaradıldıqda isə yalnız bir neçə yüz bayt metaməlumat əlavə olunur.

Məlumat və metaməlumatlar tələb olunanda yüklənir, boş qalanda avtomatik sıxışdırılır: klasterdə agentlər tərəfindən yaradılmış və uzun müddət yuxuda olan milyonlarla baza və cədvəl olsa belə, tələb olmadığı anda xatıma xərci demək olar ki, sıfırdır, tələb gəldikdə dərhal cavab verilir.

### Tək əsas platforma bütün steki qaplayır, əməliyyat xərclərini azaldır

Tək bir obraz tam veb sayt arxa tərəfinin bütün qabiliyyətlərini birləşdirir, tələbə görə aktivləşdirmək kifayətdir:

- Dəfralandırılmış əlaqəli baza (PostgreSQL ilə uyğun, daxili vektor və tam mətn axtarışı ilə)
- S3 uyğun obyekt saxlanması
- Serverless funksiya işçi mühiti
- Dəfralandırılmış zamanlı zadlar
- Poçt serveri
- Sertifikatların avtomatlaşdırılmış əldə edilməsi
- İnəncləndirilmiş domen adları qeydiyyatı

Onlarla xarici bulud xidmətləri arasında təkrar-təkrar açar tənzimlənməsinə ehtiyac qalmır; tək təşkilat ətrafında icazələr, limitlər və bir kliklə geri qaytarma bəhdus şəkildə idarə olunur.

Serverless funksiya işçi mühitini, baza mühərrikinə və obyekt saxlamasını eyni prosesdə birləşdirmək xidmətlərarası rabitə xərcini birbaşa ləğv edir və nəzərəçatdır performans qazancı gətirir:

- Çox pilləli şəbəkə və şəbəkə qapısı xərcindən imtina:

  Anan bulud arxitekturasında funksiyanın bazaya müraciəti şəbəkə, TLS əl-salamlaşması və bağlantı hovuzu vəkili vasitəsilə keçir (eyni server otağında adətən 1–5 ms, bölgəarası və ya HTTP qapıçılığı ilə tez-tez 10–30 ms); funksiya və ya bazanın bulud obyekt saxlanmasına oxuma-yazma əməliyyatları HTTPS, imza təsdiqi və qapıçı yönləndirməsindən keçməlidir (dəfə-dəfə 10–50 ms, uzun quyruq adətən 50–150 ms).

  Yaradılmış biznes tələbində cəmi bir neçə baza sorğusu və bir-iki fayl oxuma-yazması olsa belə, birbaşa xidmətlərarası şəbəkə gedə-gəlişi onlarla–yüzlərlə milliseconds sərf edir.

- Proses daxilində birbaşa bağlantı, uc-dan uca xeyli sürətlənmə:

  AnyDB daxili `workerd` funksiya işçi mühitini, baza mühərrikinə və obyekt saxlamasını eyni prosesdə birləşdirir və hamısı eyni `hio` hadisə dövrünü paylaşır; funksiyaların bu düyündəki baza, obyekt saxlama və hadisə tetikləyicilərinə müraciəti birbaşa prosesdaxili kanaldan keçir — sıfır HTTP, əlavə şifrələmə əl-salamlaşması yox, xarici qapıçı yönləndirməsi yox.

  Bu düyün daxilində tək baza sorğusu və obyekt oxuma-yazması 0,1–0,5 ms səviyyəsinə enir (klaster daxilində düyünlərarası daxili şəbəkə QUIC birbaşa bağlantısı belə yalnız 0,5–2 ms).

  Anan çox xidmətli birməşğul arxitekturala nisbətən tək saxlama və baza sorğusu rabitə gecikməsi 10–50 dəfə azalır; bir tələbdə ardıcıl baza sorğuları, fayl oxuma-yazması və geri çağırma tetikləməsi olan tipik interfeyslər və agent zadları üçün uc-dan uca cavab sürəti adətən 5–20 dəfə artır, yüksək konkurentlıqda uzun quyruq gecikmə də xeyli daralır.

### Saxlama xərclərinin kəskin azalması

- Obyekt saxlama: Silmə-kodu və təbəqəli şeffaf sıxışdırma

  Anan üç qat nüsxə 3 dəfə HDD sahəsi tələb etdiyi halda, silmə-kodu cəmi 1.5 dəfə (kiçik klaster `2+1`, `4+2`) hətta 1.25 dəfə (böyük klaster `8+2`, `16+4`) sahə yetərli olur; yalnız artıqlıq şəkli ilə 50%–58% və daha çox yer qənaət olunur.

  Üstəgəl təmiz Rust-da tətbiq olunan `mzstd` və LZ4 təbəqəli şeffaf sıxışdırması ilə jurnal, JSON və mətn tipli obyektlər adətən əlavə 50%–75% yer qənaət edir (əvvəlcədən sıxılmış audio-video və şəkillər avtomatik keçilir, hesablamaya boşa xərclənir).

- Əlaqəli baza: Anan PostgreSQL üç qat nüsxə ilə müqayisədə xeyli xərclər azalması

  Anan yüksək əlçatanlıq PostgreSQL adətən bir başlıca–iki ikinçi üç nüsxə yerləşdirilməsi ilə işləyir; cədvəl məlumatları, indekslər və jurnallar hamısı tam üç nüsxə saxlanılır.

  Həmçinin, PostgreSQL standart olaraq yalnız 2 KB-dan böyük sahələr üçün tək dəyər sıxışdırmasını (TOAST, `pglz` və ya `lz4` ilə) təmin edir; adi biznes cədvəllərindəki sayı çox olan kiçik sətirlər, qısa mətnlər və indeks səhifələri demək olar ki, sıxışdırılmır.

  AnyDB cədvəlləri və indeksləri məlumat blokları bütövlüyü ilə təbəqəli sıxışdırır (isti təbəqə üçün LZ4, ilıq-sərdəli təbəqə üçün sıxışdırma nisbəti daha yüksək `mzstd` və paylaşılan leksikon dəstəyi), sonra silmə-kodu ilə (1.5 dəfə və ya 1.25 dəfə) diske yazılır; fon işində də yalnız bir dəfə birləşdirmə aparılır.

  Sıxışdırma nisbəti və silmə-kodu üstünlüklərinin ümumi nəticəsi: işload əsasən böyük mətnlərdən ibarət olsa belə (PostgreSQL artıq TOAST sıxışdırmasını tetikləmişdir), ümumi HDD istifadəsi adətən anan üç nüsxənin üçdə birindən beşdə birinə düşür; əgər işload əsasən adi kiçik sətirlər və çox sayda indeksdirsə, HDD istifadəsi hətta beşdə birə ondda birə qədər enir.

### Tək BZ limitinin aşılması, hamar üfuqi genişlənmə

- Çox yüngül başlanğıc, həddən artıq trafikdə BZ köçürülməsi yoxdur:

  AnyDB əsasda təbii şəkildə dafralandırılmış parçalı saxlamaya əsaslanır.

  İxtiyarla yaradılan mikro-BZ-lər trafik kəskin artanda avtomatik olaraq bölmələr və düyünlər üzərində genişləyir; fasiləsiz bölmə və ya mühərrik-üstü köçürmə tələb olunmur.

- Vəziyyətsiz hesablamada qatı:

  Bütün davamlı məlumatlar obyekt saxlama qatında toplanır; hesablama düyünləri lokal yalnız istənilən vaxt atıla bilən sürətləndirici keş saxlayır.

  Hesablama düyünləri trafikə görə istənilən vaxt artırılıb-azaldıla bilər; gözlənilmədən söndülsə belə lokal diski xilas etmək lazım deyil — icara müddəti bitdikdə (standart 15 sn, tələbə görə konfiqurasiya oluna bilər) digər düyünlər avtomatik idarəni öz üzərinə götürür, commit edilmiş əməliyyatlar sıfır itki ilə qorunur.

- Sıx isledildikdə genişləndirmə dəstəyi:

  Saxlama düyünləri və saxlama hovuzları fasiləsiz onlayn genişləndirməni tam dəstəkləyir; fasilə, baza köçürmə və ya köhnə məlumatların yenidən qurulması tələb olunmur.

  Məsələn, başlanğıc mərhələsində 3 maşınla `2+1` saxlama hovuzu qurulub; məlumat artdıqca yeni maşınlar əlavə olunduqda daha sərfəli `8+2` nisbəti ilə yeni hovuz birbaşa quraşdırıla bilər — yeni hovuzun çəkisini artırmaq kifayətdir ki, yeni məlumatlar avtomatik olaraq yeni hovuza yönəlşin.

  Köhnə maşınları işdən çıxarmaq lazım olduqda köhnə hovuzun çəkisini 0-a endirin; fon işi köhnə məlumatları yeni hovuza avtomatik, məhdudlaşdırılmış sürətlə köçürərək onlayn oxuma-yazma trafiyinin yolunu açıb, boşaldıqdan sonra köhnə hovuz təhlükəsiz şəkildə işdən çıxarıla bilər.

- Background birləşdirmə və onlayn sorğuların ayrılması:

  Diskə ağır düşən məlumat birləşdirməsi və zibil yığımı müstəqil, ucuz maşınlara ayrılıb asinxron rejimdə işlədilə bilər; bu, onlayn sorğuların hesablama qabiliyyətinə və disk zolaq eninə xələl gətirmir, yüksək konkurentlıqda gecikmənin sabitliyini təmin edir.

### Özümüzün ayaqaltı işçi mühiti və bağlantı yuxusu

- Özümüzün asinxron işçi mühiti və şəbəkə kitabxanası:

  Ayaqaltı qat özümüzün [hio](https://atomgit.com/anydb/hio) kitabxanasına əsaslanır; asinxron planlaşdırma, fayl I/O, eləcə də TCP, UDP, TLS, HTTP və QUIC şəbəkə yığınlarını tam əhatə edir; Linux-da standart `io_uring` aktivdir və `epoll` ilə avtomatik uyğunluq saxlanılır.

  Hər mərkəzə bir iş parçası arxitekturası tətbiq olunur: işçi iş parçaları CPU mərkəzləri ilə bir-birinə bağlıdır, hər mərkəz fərdi hadisə dövrü və xatıma hovuzu ilə ayrılıqda saxlanılır; isti yollarda mərkəzarası qıfıl mübarizəsi və kontekst dəyişməsi aradan qaldırılır.

  11 platforma-üstü real maşında, 103 benchmark ssenarisinin müqayisəsində, əsaslı Rust async runtime-a nisbətən orta mərtəbə xısalması ×1.4-dir.

- Böyük miqdardakı boşda bağlantılar demək olar ki, yaddaş tutmur:

  Linux-da həqiqi ölçməyə görə 20,000 boş TCP bağlantısı cəmi 311.2 KiB yığın xatıması tutur — bağlantı başına 15 bayt.

  Bağlantı boş qaldıqda sistem onun oxuma-yazma keşlərini və icra kontekstini azad edir, yalnız çox kiçik bir marker ilə port dinləməyi saxlayır, xatıma boşa sərf etmir.

  Uzun müddət hərəkətsiz bağlantılarda sessiya vəziyyəti daha da mərkəzləşdirilip paketləşdirilir; boşalan fiziki xatıma müntəzəm şəkildə təşkil olunub əməliyyat sistemə qaytarılır.

  Müştəri yeni tələb göndərdiyi anda sistem dərhal oyanıb əvvəlki vəziyyəti bərpa edir; biznes tərəf üçün heç bir kənar təsir yoxdur.

## Sürətli tanışıq

Docker-da tək əmrlə davamlı həcmi olan tək-düyün nümunəsini başlat (şifrəni öz şifrənizlə əvəz edin):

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

Daha ətraflı lokal inkişaf, sağlamlaşma yoxlaması və Compose orqanlaşdırması üçün [İnkişaf mühiti](./deploy/dev.md)-nə baxın; istehsal üçün çıplak maşın ikili quraşdırması və yüksək əlçatanlıq klasteri üçün [İstehsal klasteri](./deploy/cluster.md)-nə baxın.

`ANYDB_POSTGRESQL_PASSWORD` yalnız standart PostgreSQL parolunu təyin etmək üçün nəzərdə tutulur; S3 obyektlərin saxlanması giriş açarlarını eyni zamanda intizamlaşdırmaq istəyirsinizsə, [İntizamlaşdırma və etibarlılıq idarəetməsi](./deploy/init.md) səhifəsinə baxın.

## Sənəd naviqasiyası

- [Arxitektura ümumi baxışı](./arch/overview.md): tam stek qatlar üzrə mövqeləndirmə, multi-tenant idarəetməsi və hər qatın eyni prosessdə inteqrasiya mexanizmi.
- [Obyektlərin saxlanması qatı](./arch/storage.md): S3 protokoluna uyğunluq, erasure kodu, qatlı sıxışdırma, dinamik genişləndirmə, konsensus yönləndirməsi və boş diska birbaşa yazma.
- [Relasiyalı verilənlər bazası qatı](./arch/db.md): PostgreSQL-ə uyğunluq, obyektlərə əsaslanan saxlama üçün açar-dəyər mühərriki, iki səviyyəli kəşf, vəziyyətsiz hesablama və paylanmış tranzaksiyalar.
- [Funksiyaların işlətmə mühiti və genişləndirilən xidmətlər](./arch/runtime.md): daxili `workerd` funksiyaların işlətmə mühiti, paylanmış zamanlanmış tapşırıqlar, elektron poçt, sertifikatlar və domen adının həlli.
- [Tərtibat mühiti](./deploy/dev.md): Docker tək düyün sürətli işə düşməsi, davamlılığın yoxlanılması, çox təşkilatlı idarəetmə və Compose orkestrasiyası.
- [Onlayn klaster](./deploy/cluster.md): Linux ikilik quraşdırma paketi və systemd ilə quraşdırma, üç düyünlü yüksək əlçatanlıq və yaddaş-hesablama ayrılığı klasteri.
- [İntizamlaşdırma və etibarlılıq idarəetməsi](./deploy/init.md): tək maşın şifrəsi, bütün mühərriklərin intizamlaşdırılması (PostgreSQL və S3 açarları) və kök administratorun bərpası.
- [İdarəetmə səthində bölgü və tokenlar](./deploy/control.md): verilənlər bazarı və HTTP interfeysləri arasında bölgü və bəhdə token modeli.
- [PostgreSQL aktivləşdirmə və icazələri](./pg/provision.md): çox təşkilatlı, çox bazarlı idarəetmə, rolların təsdiqlənməsi və daxili genişləndirmələr.
- [Obyektlərin saxlanması aktivləşdirmə və quraşdırması](./storage/provision.md): yaddaş hövzəsi, giriş açarları, müştərinin qoşulması və onlayn genişləndirmə.
- [Funksiyaların işlətmə mühiti aktivləşdirmə və quraşdırması](./fn/provision.md): funksiyaların nəşri, tetikləyicinin çağırılması və proses daxilində bağlanma.
- [Konfiqurasiya faylları istinadı](./deploy/config.md): `node.nt` və hər bir seçilə bilən rol `.nt` faylları ilə mühit dəyişənlərinin tam izahı.
- [Domen adının həlli](./dns/provision.md): avtoritar zonalar və qeydlər, elektron poçt dinamik sintez qeydləri.
- [Sertifikatların avtomatlaşdırılması](./cert/provision.md): ACME avtomatik sertifikatların verilməsi və davam etdirilməsi, dinamik yükləmə və çox nöqtəli push.
- [Elektron poçt xidməti](./mail/provision.md): elektron poçt domeninin aktivləşdirilməsi, DKIM, yönləndirmə və göndərmə hesabı.

## Mənbə kodundan quraşdırma

Rollara görə ikilik ölçüsünü kəsmək və ya nüvənin inkişafında iştirak etmək istəyirsinizsə, açıq kod anbarını birbaşa klonlayıb quraşdırma apara bilərsiniz (əlindən Rust alətlər zənciri və [Bun](https://bun.sh) quraşdırın):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Qidalanmış versiyalı müstəqil workerd-i əldə et (tətbiq emek sahəsinin asılılıqlarını həll etmək üçün lazımdır)
./sync.js

# Server tərəfini (anydbd) və komanda sətri alətini (anydb) quraşdır
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Standart quraşdırmada PostgreSQL, S3, obyektlərin saxlanması, paylanmış açar-dəyər, konsensus, zamanlanmış tapşırıqlar, domen adının həlli və elektron poçt qabiliyyətləri artıq daxildir, Bazel quraşdırmaq tələb olunmur. Serverless funksiyaların işlətmə mühitini (`workerd`) də daxil etmək istəyirsinizsə, Bazel quraşdırdıqdan sonra `worker_workerd` xüsusiyyətini aktivləşdirin.

Rolların birləşməsinə görə müstəqil quraşdırma nümunələri:

```sh
# Yalnız yaddaş təməlinin (obyektlər, açar-dəyər, konsensus və sıxma) quraşdırılması
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Yalnız PostgreSQL və S3 qapılarının quraşdırılması
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

İnkişafda iştirak etmək və test dəstini işlətmək istəyirsinizsə, əvvəlcə `./init.sh` əmrini icra edərək ortaq tərtibat ssenarilərini quraşdırın, sonra `./test.sh` əmrini işlətin; quraşdırma əvvəl `./sync.js --dry-run` əmri ilə emek sahəsi qovluğunun əvvəlcədən yoxlanılması da mümkündür. Əlavə emek sahəsi yoxlaması, modula görə test və offlayn quraşdırma haqqında məlumat üçün [Tək anbar quraşdırması və test](https://atomgit.com/anydb/anydb/blob/main/BUILD.md) baxın.

## Əlaqəli repozitoriyalar və əlavə oxu materialları

- [Docker Hub rəsmi imicləri](https://hub.docker.com/r/anydb/anydb): Linux AMD64 və ARM64 arxitekturaları üçün əvvəlcədən qurulmuş imiclər.
- [Konteyner orkestrasiyası və bir kliklə inkişaf mühiti](https://github.com/anydb-run/docker): Tək maşın və iki məlumat bazalı inkişaf orkestrasiyası, nativ PostgreSQL müqayisə mühiti və veb konsolu.
- [Uyğunluq test dəsti](https://atomgit.com/anydb/compat): Real sürücülər və açıq mənbəli tətbiqlər üçün ucdan uca uyğunluq yoxlaması.
- [Məhsuldarlıq qiymətləndirmə iş sahəsi](https://atomgit.com/anydb/bench): YCSB, TPC-H və obyekt saxlama qarışıq yüklü baz testləri.
