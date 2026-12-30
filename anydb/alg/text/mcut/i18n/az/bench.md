![mcut və əsas Rust tokenləşdirmə kitabxanalarının yaddaş istismarı və çoxdilli emal sürətinin müqayisəsi](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Test platforması: **Apple M2 Max** (`darwin · arm64 · yerli test · bench profile (LTO=fat)`), hər bir mühərrik müstəqil alt prosesdə təcrid olunaraq toplanır ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Mühərrik | Şan başlanğıc (ms) | Daimi Live yaddaş (KB) | Maks RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Sabit rejimdə hər bölmə |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 dəfə / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 dəfə / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 dəfə / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 dəfə / 662424 B |

- **Sıfır daimi yaddaş və çox aşağı RSS**: `mcut-stream` / `mcut-sm` yalnız `&'static [u8]` vasitəsilə oxuma səhifə xətası keçidi ilə işləyir, `Init Heap = 0.0 KB`, `jieba-rs` (32.5 MB yaddaş) və `charabia` (44.7 MB yaddaş)-a nisbətən təqribən bir mərtəbə fiziki yaddaş qənaət edir.
- **Isti yolda sıfır yaddaş bölməsi**: `cut_each` axın interfeysi hər sənəd segmentasiyasında `0` yaddaş bölməsi həyata keçirir; `jieba-rs` və `charabia` isə hər çağırışda müvafiq olaraq `1` və minlərlə yaddaş bölməsi yaradır.
- **Sadələşdirilmiş və ənənəvi çincə ilə çoxdilli tam dəstək**: `mcut-stream` və `mcut-sm` sadələşdirilmiş çincəni, ənənəvi çincəni, yaponca, tayca və yeddi dildə qarışıq mətnləri yerli şəkildə dəstəkləyir; `charabia` isə oflayn standart xüsusiyyətlər çərçivəsində yapon dilini əhatə etmir, ətraflı məlumat üçün [tam qiymətləndirmə təfərrüatlarına](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md) baxın.
