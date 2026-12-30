# Axın tezlik qiymətləndirməsi

`freq_sketch` sabit sahədən istifadə edərək bayt açarlarının görünmə tezliyini qiymətləndirir. İlkin açarları saxlamaq tələb olunmur; təkrarlanma sayını bir dəfə yazmaq və eyni konfiqurasiyaya malik müxtəlif dilimləri birləşdirmək dəstəklənir.

## İstifadə qaydası

Nümunədə iki dilimdə eyni məhsulun görünmə sayı hesablanır.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Parametr seçimi

- `Sketch<W, D>` D sətirdən və hər sətirdə W işarəsiz sayğıcdan ibarətdir; sayğac sahəsi 4 × W × D bayt yer tutur. Sətir eni birdən böyük 2 dərəcəsi, sətir sayı isə müsbət olmalıdır. Bütün sətir indekslərinin cəmi ən çox 64 bit yer tutmalıdır; ölçü kompilyasiya zamanı yoxlanılır.
- `add` və `estimate` açar üçün yalnız bir dəfə həş hesablayır. Hər sətirdə bir-biri ilə üst-üstə düşməyən bit seqmentlərindən istifadə edərək yuvalar seçilir, sorğu zamanı isə bütün sətirlərdəki ən kiçik sayğac götürülür. Həş toqquşmaları nəticəni yüksəltə bilər. Sətir sayı sabit olduqda, sətir eninin artırılması adətən toqquşmaları azaldır.
- `add_hash` və `estimate_hash` mövcud bərabər paylanmış həşdən yenidən istifadə edir. Ardıcıl nömrələr birbaşa həş kimi istifadə edilə bilməz. Bütün dilimlər, sorğular və yeniləmələr eyni kodlaşdırma, həş alqoritmi və toxumdan istifadə etməlidir.
- `merge` yuvalar üzrə toplama aparır; dilimdə eyni açarın çəkiləri bir-birinə əlavə olunur. Təkrar birləşdirmə sayımı təkrarlana bilər. Bir yuva `u32::MAX` həddinə çatdıqdan sonra artım dayandırılır; bu həddi aşan tezliklər aşağı qiymətləndirilə bilər. `total` ümumi çəkini ayrıca yığır və `u64::MAX` həddinə çatdıqdan sonra artım dayandırılır.

Yeniləmə və sorğu hər biri D yuvaya müraciət edir, birləşdirmə isə bütün sayğac cədvəlini gəzir.

## Saxlama və bərpa

`write` bayt buferinə ümumi çəki, sayğac eni və qrup sayını əlavə edir. Hər səkkiz yuvanın sıfırdan fərqli mövqeləri bir baytla işarələnir; yalnız sıfırdan fərqli qiymətlər yazılır və bütün cədvəl maksimum qiymətə uyğun olaraq bir-dörd baytlıq kiçik-uc kodlaşdırma ilə yazılır.

`read` tam an görüntüsünü oxuyur, uzunluğu və hər sətirdəki çəkini yoxlayır. Sayğac doyma həddinə çatdıqdan sonra sətirlərin cəmi ümumi çəkidən aşağı ola bilər. An görüntüsünün sərhədlərini qeydə almaq, sətir sayı, sətir eni, açar kodlaşdırması və həş alqoritminin eyni qalmasını təmin etmək çağırış edən tərəfin məsuliyyətidir. Bərpadan sonra yeniləmə və birləşdirməyə davam etmək mümkündür.
