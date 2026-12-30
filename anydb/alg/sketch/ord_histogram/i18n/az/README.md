# Sıralı açar histogramı

`ord_histogram` sıralana bilən açarları emal edir. Bir sıralama ilə hər açarın tezliyini, ilkin mövqeyini və açar ardıcıllığının korrelyasiya əmsalını təyin edir; fərqli qutu sayları ilə histogram qurulmasını dəstəkləyir. Bayt zəncirləri, tam ədədlər və mürəkkəb açarlar üçün uyğundur.

## İstifadə

Eyni açarlar həmişə eyni qutuda qalır. Hətta isti nöqtə hədəf qutu mövqeyini keçsə belə, onun tezliyi tam saxlanılır.

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## Qiymətləndirmə üsulu

- `Ranked::new` açarlar üzrə sıralayır; eyni açarlara orta rütbə verilir. Eyni buferdə tezliklər sıxışdırılır, qrup üzrə kovaryans yığılır. Boş nümunə və sabit qiymətlər üçün korrelyasiya əmsalı razılaşma əsasından bir götürülür.
- `histogram` qalan sətirlərin sayı və qutu sayına görə hədəfi tənzimləyir; hər qutuda ən azı bir fərqli açar saxlanılır. Hər qutu iki uc açarı və tezliyini, kumulyativ sətir sayını və qutu daxilindəki fərqli dəyər sayını qeyd edir.
- `selectivity_eq` qutunu ikilik axtarışla tapır. Qutu sərhədlərinin tezliyi dəqiqdir; qutular arası boşluqda sıfır qaytarılır. Qutu daxilindəki digər açarlar iki uc açar istisna edilmiş orta tezlikdən istifadə edir və mövcud olmayan açarları qiymətləndirə bilər.
- `selectivity_range` `Bound` vasitəsilə açıq və ya bağlanmış intervalı ayırd edir; iki ikilik axtarışla həll olunur. Tam qutu və məlum sərhədlər faktiki sətir sayı ilə hesablanır. Açarlarda yalnız ardıcıllıq olduqda qutu daxilindəki məsafəni infer etmək mümkün deyil; tək bilinməyən sərhəd daxili orta rütbə götürülür, iki fərqli sərhəd eyni qutuda olduqda bərabər paylanmanın gözlənilən eni ilə qiymətləndirilir. Qeyri-simmetrik və ya dar intervallar üçün qutu sayını artırmaq və ya dəqiq sayları saxlamaq tövsiyə olunur.

## Yaddaş və mürəkkəblik

Nümunənin sıralanması O(n log n) vaxt tələb edir; sıralandıqdan sonra fərqli açar sayına görə xətti qoşu aparılır. Histogram yalnız sərhəd açarlarını kopyalayır; sorğular O(log b) vaxtında işlənir, burada b qutu sayıdır. `into_counts` sıralama buferini ötürür. `retain_frequent` əvvəl seçir, sonra sıralayır; tezliyə görə azalma, eyni tezlikdə artırma qanununa görə prefiksi saxlayır. Hər ikisi ilkin tutumu qoruyur; uzunmüddətli kiçik nəticələr saxlanıldıqda lazımi olduqda xətirləmək olar.

## Əvvəlcədən toplanmış tezliklər

Açarlar üzrə qatı artırıcı müsbət tam tezliklər mövcuddursa, `Histogram::from_counts` vasitəsilə histogram birbaşa qura bilərsiniz. Vaxt fərqli açar sayına görə xətti artır; çəkilər üzrə açılmır. Sırasızlıq, təkrar açarlar, sıfır çəki və ya ümumi cəmin taşması `None` qaytarır.

`compact_counts` qonşu açarların çəkisini qrup daxilində ən böyük açara birləşdirərək yeridə işlənir; məhdud diapazon statistikasının yaddaş həcmi üçün uyğundur. Tutum birdən böyük olduqda minimum və maksimum açar saxlanılır; ümumi çəki dəyişmir. Qaytarılan qiymət bu birləşdirmənin törətdiyi maksimum kumulyativ sətir xətasıdır. Dəfələrlə sıxışdırma zamanı xəta yuxarı sərhədini toplamaq lazımdır. Sıxışdırılmış çəkilər tək açarın dəqiq tezliyi kimi istifadə edilə bilməz.
