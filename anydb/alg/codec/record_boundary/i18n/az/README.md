# Blokdan-bloğa qeyd sərhədlərinin skan edilməsi

Hər hansı şəkildə bölgülmüş bayt axınında tam qeydləri müəyyənləşdirir. Skaner sahələrin başlanğıcını, sitat və qaçış vəziyyətlərini saxlayır, girişi yaddaşa yazmır və yaddaş ayırmır. Ayırıcılarla ayrılmış mətnin bloklarla oxunması və ya kodlaşdırılmış qeydlərin sətir-sətir göndərilməsi üçün uyğundur.

## İstifadə qaydası

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` ayırıcıyı, sitat işarəsini və qaçış işarəsini ardıcıl qəbul edir. Yalnız sahənin əvvəlindəki sitat işarəsi sitat rejimini aktivləşdirir. Sitat işarəsi ilə qaçış işarəsi eyni olduqda, ardıcıl iki sitat işarəsi hərfi sitatı bildirir. Bu iki bayt müxtəlif məlumat bloklarına aid olsa belə, düzgün müəyyənləşdirilir. `Scanner::text` qaçış işarəsindən sonrakı bir baytı keçir.

`feed` yalnız hələ skan edilməmiş hissəni qəbul edir. Qaytarılan uzunluq cari dilimin başlanğıcından hesablanır və sonundakı yeni sətir işarəsini də əhatə edir. Sərhədə çatdıqda vəziyyət avtomatik sıfırlanır, qalan dilim isə yenidən ötürülə bilər. `None` qaytarılması cari blokun tükəndiyini, vəziyyətin isə saxlanıldığını və növbəti blokun ötürüləcəyini bildirir. Cari qeyddən imtina etmək üçün `reset` çağırılmalıdır.

`split` tam buferdəki qeydləri birbaşa istifadəyə götürür, sətir sonlarını və yeni sətir işarəsi olmayan son hissəni saxlayır. O yalnız sərhədləri bölür. Giriş başa çatdıqda qeyri-tam sitatların qəbul edilib-edilməyəcəyini və sahə xətalarının necə bildiriləcəyini yuxarı səviyyəli ayırdedici müəyyənləşdirir.
