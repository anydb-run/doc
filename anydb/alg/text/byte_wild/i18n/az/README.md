# Bayt joker simvolları ilə uyğunlaşdırma

İstənilən bayt ardıcıllığını, o cümlədən sıfır bayt və qeyri-sahəli UTF-8-i birbaşa uyğunlaşdırır, simvol kodlaşdırması tələb olunmur. Açar filtrləri, host qaydaları və SQL-dəki `LIKE` yoxlamaları üçün uyğundur. Uyğunlaşdırma bütün giriş məlumatını əhatə edir və proses boyu heç bir yaddaş ayrılmır.

## Bayt joker simvolları

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` böyük/kiçik hərflərə həssasdır. `*` istənilən uzunluğu, `?` isə bir baytı uyğunlaşdırır. `[a-z]` ilə `[z-a]` eyni aralığı ifadə edir; əvvəldəki `^` çoxluğu inkar edir. Əyri xətt növbəti baytı qaçışa alır, bağlanmamış sol mötərizə isə hərfi şəkildə uyğunlaşdırılır.

## SQL-də LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % istənilən sayda simvolu, `_` isə bir bayt əvəzinə bir simvolu uyğunlaşdırır.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Yalnız ingilis hərflərinin böyük/kiçik vəziyyəti birləşdirilir.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // `ESCAPE '%'` ardınca gələn faiz işarəsini hərfi qiymətə çevirir.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Nümunə qaçış simvolu ilə bitə bilməz.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: böyük/kiçik hərflərə həssasdır, standart olaraq qaçış üçün əyri xətt işlədilir.
- `like_match_ci`: ingilis hərflərinin böyük/kiçik vəziyyətinə həssas deyil, standart olaraq qaçış üçün əyri xətt işlədilir.
- `like_match_with`: qaçış simvolunu fərdiləşdirir; `None` ötürüldükdə qaçış söndürülür, `Fold::Ascii` isə ingilis hərflərini birləşdirir.

`_` Unicode kod nöqtələri əsasında sayılır: bir çin simvolu və ya bir emojisi hər biri bir `_` tutur. Qaçış yoxlaması joker simvoldan əvvəl aparıldığından, `ESCAPE '%'` hərfi faiz işarəsini uyğunlaşdıra bilir. Tam Unicode böyük/kiçik hərf birləşdirməsi tələb olunursa, əvvəlcə hər iki tərəfi kiçik hərflərə çevirin, sonra `like_match` istifadə edin.

## Seçimlər

`LIKE` yalnız son `%` üçün geri qayıtma mövqeyini saxlayır və geri qayıtma yalnız irəli istiqamətdə baş verir. Nümunə sabit olduqda icra müddəti mətnin uzunluğu ilə xətti şəkildə artır və ən pis halda mətn uzunluğu ilə nümunə uzunluğunun hasilinə çatır. Əvvəldəki hərfi hissə bir dəfə dilimləmə ilə müqayisə edilir; `%`-dən sonra isə böyük/kiçik hərflərə həssas ardıcıl hərfi hissələr bir dəfə simvol axtarışı ilə yerləşdirilir.

Bayt joker simvolları da yalnız son dəyişən uzunluqlu joker simvolun mövqeyini qeyd edir, lakin geri qayıtma zamanı nümunənin son hissəsinin təkrar müqayisəsi baş verə bilər; uzun nümunələr və təkrarlanan girişlər icra müddətini artırır.

Hər iki üsul qısa nümunələr və qısa mətnlər üçün nəzərdə tutulub. Eyni nümunəni çox uzun mətnlərdə dəfələrlə uyğunlaşdırmaq lazım gələrsə, əvəzində tərs indeksdən və ya əvvəlcədən kompilyasiya olunmuş regular ifadələrdən istifadə edilməlidir.
