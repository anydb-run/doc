# mcut_bench

Müstəqil etalon qiymətləndirmə aləti eyni korpus və kompilyasiya optimallaşdırma meyarları çərçivəsində [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) ilə aparıcı Rust sözlərə ayırma kitabxanalarının ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) məhsuldarlığını, soyuq başlanğıc zamanı yaddaş istifadəsini və prosesin RSS tutumunu qarşılaşdırır.

Bu alət yalnız yerli qiymətləndirmə və məlumat toplama üçün nəzərdə tutulub, xarici yayımlanmır.

## İcra üsulu

```bash
# Bütün mühərriklərin müstəqil alt-proses yaddaş və ötürmə qabiliyyəti qiymətləndirməsini icra et
cargo run --profile bench -p mcut_bench

# SVG qrafiklər və sənəd generatoru üçün JSON toplanmış nəticələri çıxar
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Müqayisəli SVG qrafikləri yaradın və Çin/İngilis dilində qiymətləndirmə sənədinə yazın
./bench/bench.js --local

# Ən çox istifadə olunan sadə və ənənəvi Çin yazısı ilə qarışıq test cümlələrinin Precise / Search söz parçalama nəticələrini çap et
cargo run --profile bench -p mcut_bench -- --sample
```

## Qiymətləndirmə dizaynı

- Proses izolasiyası: Ötəri nəzarət rejimi hər mühərriklə müstəqil `--worker <engine>` alt-prosesi törədir, fərqli kitabxanaların daxili statik keşlərinin və yüklənmiş lüğətlərin bir-birinin yığın yaddaşını və `Max RSS`-i çirkləndirməsinin qarşısını alır.
- Yaddaş statistikasi: Özəl `#[global_allocator]` atom sayğacı vasitəsilə yığanda canlı baytlar, yığın zirvəsi və ayırma sayı real vaxtda qeydə alınır; `libc::getrusage` vasitəsilə sistemin əsl yüksək səviyyəli qalıcı çoxluğu (`Max RSS`) toplanır.
- Ssenari əhatə dairəsi: Eyni zamanda `mcut-stream` (ötəri böyük lüğət), `mcut-sm` (kiçik lüğət), `mcut-zh` və əsas çəkidlə müqayisə olunur; sadə Çin qısa cümlələri (`zh_short`), sadə Çin uzun sənədləri (`zh_doc`), ənənəvi Çin uzun sənədləri (`zht_doc`), Çin axtarış rejimi (`zh_search`), Yapon uzun sənədləri (`ja_doc`), Tayland uzun sənədləri (`th_doc`) və yedi dildən ibarət qarışıq uzun sənədləri (`mixed_doc`) əhatə olunur.
- Müqayisə həddi: `charabia` offline məhdudiyyətlər daxilində `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` xüsusiyyətlərini aktivləşdirir (`japanese` və `korean` xüsusiyyətləri daxil deyil, çünki tikilmə mərhələsində internet üzərindən böyük lüğətləri yükləmək tələb olunur).
