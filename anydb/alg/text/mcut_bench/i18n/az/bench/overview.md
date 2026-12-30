![mcut və aparıcı Rust tokenizasiya kitabxanalarının yaddaş istifadəsi və çoxdilli ötürmə qabiliyyəti müqayisəsi](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Sınaq platforması: **Apple M2 Max** (`darwin · arm64 · yerli sınaq · bench profile (LTO=fat)`), hər mühərrik təcrid olunmuş müstəqil alt prosesdə toplanır ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Mühərrik | Soyuq başlanğıc (ms) | Daimi Live yığın (KB) | Maks RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Daimi hallarda hər təyinat |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 dəfə / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 dəfə / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 dəfə / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 dəfə / 662424 B |

- **Sıfır yığın daimi və çox aşağı RSS**: `mcut-stream` / `mcut-sm` yalnız `&'static [u8]` vasitəsilə yalnız oxunur səhifə saymazması istifadə edir, `Başlanğıc Yığın = 0.0 KB`, `jieba-rs` (32.5 MB yığın) və `charabia` (44.7 MB yığın) nisbətən təxminən bir qat fiziki yaddaş qənaət edir.
- **İsti yolunda sıfır yığın təyinatı**: `cut_each` axın interfeysi hər sənəd kəsilməsində `0` dəfə yığın təyinatı icra edir; `jieba-rs` və `charabia` hər sənəddə müvafiq olaraq `1` dəfə və minlərlə dəfə yığın təyinatı yaradır.
- **Sadələşdirilmiş və ənənəvi çincə ilə çoxdilli tam əhatə**: `mcut-stream` və `mcut-sm` sadələşdirilmiş çincəni, ənənəvi çincəni, yaponca, tayca və yeddi dildə qarışıq mətnləri yerli şəkildə dəstəkləyir; `charabia` oflayn standart xüsusiyyətlər çərçivəsində yaponca dilini ehtiva etmir, ətraflı məlumat üçün [tam qiymətləndirmə təfərrüatlarına](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md) baxın.
