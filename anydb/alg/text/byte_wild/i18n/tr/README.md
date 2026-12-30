# Bayt joker karakteri eşleştirmesi

Herhangi bir bayt dizisini doğrudan eşleştirir; sıfır bayt ve geçersiz UTF-8 dahil olmak üzere karakter kod çözme gerektirmez. Anahtar filtreleme, ana bilgisayar kuralları ve SQL'deki `LIKE` denetimleri için uygundur. Eşleştirme tüm girdiyi kapsar ve işlem boyunca bellek tahsis edilmez.

## Bayt joker karakteri

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` büyük/küçük harfe duyarlıdır. `*` herhangi bir uzunluğu, `?` ise tek bir baytı eşleştirir. `[a-z]` ile `[z-a]` aynı aralığı belirtir; baştaki `^` ise kümenin tümleyenini alır. Ters bölü, kendisinden sonraki baytı kaçırır; kapanmayan bir sol köşeli parantez ise değişmez değer olarak eşleştirilir.

## SQL'deki LIKE

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % herhangi sayıda karakteri, _ ise bir bayt yerine bir karakteri eşleştirir.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Yalnızca İngilizce harflerin büyük/küçük harf durumunu birleştirir.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%', kendisinden hemen sonra gelen yüzde işaretini değişmez değer olarak ele alır.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Desen bir kaçış karakteriyle sonlanamaz.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: Büyük/küçük harfe duyarlıdır, varsayılan olarak ters bölüyle kaçış yapar.
- `like_match_ci`: İngilizce harflerin büyük/küçük harf durumuna duyarlı değildir, varsayılan olarak ters bölüyle kaçış yapar.
- `like_match_with`: Kaçış karakteri özelleştirilebilir; `None` geçilerek kaçış kapatılır, `Fold::Ascii` ile İngilizce harflerin büyük/küçük harf durumu birleştirilir.

`_` Unicode kod noktasına göre sayılır; bir Çince karakter veya bir emoji birer `_` olarak sayılır. Kaçış denetimi joker karakterden önce yapıldığı için `ESCAPE '%'` değişmez yüzde işaretini eşleştirebilir. Tam Unicode büyük/küçük harf birleştirmesi gerektiğinde, önce her iki taraf da küçük harfe dönüştürülmeli, ardından `like_match` kullanılmalıdır.

## Ödünleşimler

`LIKE`, yalnızca son `%` karakterinin geri dönüş konumunu saklar ve geri dönüş yalnızca ileri doğru ilerler. Desen sabit olduğunda süre metin uzunluğuyla doğrusal olarak artar; en kötü durumda metin uzunluğu ile desen uzunluğunun çarpımını aşmaz. Baştaki değişmez değerler tek bir dilim karşılaştırmasıyla, `%` sonrasındaki büyük/küçük harfe duyarlı ardışık değişmez değerler ise tek bir karakter aramasıyla konumlandırılır.

Bayt joker karakteri de yalnızca son değişken uzunluklu joker karakterin konumunu kaydeder, ancak geri dönüş desenin son ekinin tekrar tekrar karşılaştırılmasına yol açabilir; uzun desenler ve tekrarlayan girdiler süreyi artırır.

Her ikisi de kısa desenler ve kısa metinler için tasarlanmıştır. Aynı desen çok uzun bir metin üzerinde tekrar tekrar eşleştirilecekse, ters indeks veya önceden derlenmiş düzenli ifadeler kullanılmalıdır.
