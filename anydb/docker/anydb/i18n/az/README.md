# AnyDB konteyner görüntüsünün qurulması və ictimaiyə yayımlanması

AnyDB üçün çoxarxitekturalı konteyner görüntüsü tərifləri, əsas xidmət konfiqurasiyaları və avtomatlaşdırılmış kompilyasiya-göndərmə alətləri təqdim olunur.

Görüntü minimal dinamik işləmə mühiti əsasında hazırlanır; həcmi azaltmaqla yanaşı, xarici genişləndirmə modullarının dinamik yüklənməsi imkanını qoruyur. Quraşdırıldığı andan etibarən paylanmış açar-dəyər yaddaş klasterlərinə qoşula və uyğun protokollar üzrə xidmət göstərə bilir.

## Qovluq izahı

- `.dockerignore`: qurma kontekstinin ağ siyahısı; yalnız çarpaz kompilyasiya məhsullarına və standart konfiqurasiya qovluğuna giriş icazəsi verilir
- `Dockerfile`: çarpaz arxitekturalı məhsulların paketlənməsi üçün yüngül işləmə mühiti görüntüsü tərifidir
- `Dockerfile.source`: çarpaz kompilyasiya mühiti olmayan şəraitdə müstəqil çoxmərhələli mənbə kodu quruluşu üçün tərifdir
- `dist.js`: Bun əsasında çarpaz arxitekturalı kompilyasiya, ictimai arxivə göndərmə və qısa təqdimat səhifəsinin sinxronizasiyası skriptidir
- `conf/anydb.nt`: görüntüyə daxil edilən standart server konfiqurasiyası şablonudur

## Konteyner klasterini tez işə salmaq

Yerləşdirmə anbarı PD və TiKV imiclərinin qurulmasından və yayımlanmasından məsuldur. AnyDB imici yalnız öz serverini, istemçisini və standart konfiqurasiyalarını paketləyir. Klasteri işə salmaq üçün yerləşdirmə anbarını klonlamaq kifayətdir.

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Ən sadə nümayiş klasterini işə salın (məlumatlar ./data/pd və ./data/tikv qovluqlarında saxlanılır)
./up.js

# Və ya parolsuz pgAdmin və phpMyAdmin konsollarını ehtiva edən yerli bir klikli inkişaf mühitini işə salın (sistem dilinə avtomatik uyğunlaşır)
./dev.js
```

GitHub-a daxil olmaq mümkün deyilsə, AtomGit ünvanından klonlamaq olar: `https://atomgit.com/anydb/docker.git`. Qovluq və seçimlər haqqında ətraflı məlumat üçün [konteyner yerləşdirmə arxivinə](https://github.com/anydb-run/docker) baxın.

## Görüntü seçimi və qurma strategiyası

- İşləmə mühiti əsası olaraq [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) qeyri-imtiyazlı variantından istifadə olunur; yalnız minimal işləmə mühiti dinamik kitabxanaları və sertifikatlar saxlanılır, komanda şərhçiləri və paket idarəediciləri aradan qaldırılır, lakin xarici genişləndirmələrin dinamik yüklənməsi imkanı qorunur
- Kompilyasiya zamanı tam link optimallaşdırması, vahid kompilyasiya vahidi, istisnaların dərhal dayandırılması strategiyası və simvolların kəsilməsi aktivləşdirilir; qonaq maşında çarpaz kompilyasiya ilə iki arxitekturalı icraolunan fayllar hazırlandıqdan sonra onlar birbaşa əsas görüntüyə yerləşdirilir
- Prosesor təlimatlarının əsas səviyyəsi baxımından masaüstü və server platformaları AVX2 və AES təlimat dəstlərini, gömülü və yüksək sıxlıqlı server platformaları isə genişləndirilmiş şifrələmə və vektor təlimat dəstlərini dəstəkləməlidir

## Kompilyasiya və ictimaiyə yayımlama

### Mühit tələbləri

- Yayımlama skriptini işə salmaq üçün lazımi Bun işləmə mühiti
- Alət zənciri üçün müəyyən edilmiş versiyalı gecə Rust kompilyatoru və standart kitabxana mənbə komponentləri
- Çarpaz arxitekturalı kompilyasiya üçün Zig və paket qurucusu
- Hədəf ictimai görüntü arxivinə autentifikasiya və giriş prosesi əvvəlcədən tamamlanmış konteyner mühiti

### Bir klikli yayımlama prosesi

Görüntü paketləmə qovluğuna daxil olduqdan sonra ehtiyaca uyğun olaraq önizləmə, rəsmi ictimaiyə göndərmə, yalnız qısa təqdimat səhifəsinin yenilənməsi və ya yerli tək arxitekturalı yoxlama həyata keçirilə bilər:

```bash
cd anydb/docker/anydb

# Müəyyən edilmiş konteksti, arxiv adını, versiya nömrəsini və icra ediləcək əmrlər ardıcıllığını önizləyin
./dist.js --dry-run

# İki arxitekturalı məhsulları çarpaz kompilyasiya edin, qarışıq siyahılı görüntü hazırlayın, ictimai arxivə göndərin və ingilis dilində qısa təqdimat səhifəsini sinxronizasiya edin
./dist.js

# Yalnız arxivin ingilis dilində qısa təqdimat səhifəsini Docker Hub-a sinxronizasiya edin; görüntünün kompilyasiyası və göndərilməsi baş verməyəcək
./dist.js --readme-only

# Yalnız yerli olaraq cari arxitektura üçün görüntü qurun və yoxlayın; ictimaiyə göndərilməyəcək
./dist.js --no-push --platforms linux/arm64
```

Skriptin geniş istifadə olunan seçimlərinin izahı:

- `--image`: hədəf görüntü arxivinin adını əvəz edir; göstərilmədikdə əvvəlcə mühit dəyişənlərindən, sonra isə hazırda daxil olunmuş hesabın standart arxivindən oxunur
- `--tag`: yayımlanacaq görüntü üçün əlavə etiket təyin edir; standart olaraq versiya etiketi, versiya artı commit xülasəsi etiketi və "latest" etiketi eyni anda yayımlanır
- `--platforms`: hədəf qurma platformaları siyahısını əvəz edir; standart olaraq geniş yayılmış şəxsi kompüter və bulud server prosessor arxitekturaları əhatə olunur
- `--glibc`: hədəf əsas kitabxananın minimum uyğunluq versiyası son eklesini əvəz edir
- `--context`: konteyner mühitinin kontekst adını açıq şəkildə təyin edir; göstərilmədikdə işlək düyünlər avtomatik olaraq bir-bir yoxlanılır
- `--builder`: çoxarxitekturalı qurucu nümunəsinin adını əvəz edir
- `--skip-build`: kompilyator qurma mərhələsini atlayır və yerli hədəf qovluğunda mövcud olan buraxılış məhsullarından istifadə edərək onları yenidən paketləyir
- `--no-push`: ictimaiyə göndərmə əməliyyatını deaktiv edir; tək platforma qurma zamanı görüntü birbaşa yerli görüntü kitabxanasına yerləşdirilir
- `--readme`: Docker Hub arxivinin qısa təqdimat səhifəsini yeniləmək üçün istifadə ediləcək sənəd yolunu açıq şəkildə təyin edir (standart olaraq əvvəlcə yerləşdirmə arxivinin kök sənədi istifadə olunur, limit aşıldıqda isə daxili yalnız ingilis dilində mənbə sənədinə keçilir)
- `--readme-only`: yalnız Docker Hub arxivinin qısa təqdimat səhifəsini sinxronizasiya edir; kompilyasiya və görüntü göndərilməsi atlanır
- `--no-readme`: görüntü göndərildikdən sonra Docker Hub arxivinin qısa təqdimat səhifəsinin sinxronizasiyası atlanır
- `--dry-run`: yalnız təhlil nəticələrini və əmr planını çap edir; real kompilyasiya və ya görüntü göndərilməsi baş vermir

### Müstəqil mənbə kodu ilə çoxmərhələli qurma

Öncədən quraşdırılmış çarpaz kompilyatoru olmayan davamlı inteqrasiya mühitində əsas kod iş sahəsinin kök qovluğunda standart çoxmərhələli tərif faylını işə salaraq paketləmə və göndərməni tamamlamaq olar:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
