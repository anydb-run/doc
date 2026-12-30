# Bloklar Arasında Kayıt Sınırı Taraması

İstediğiniz şekilde bölünmüş bayt akışlarından tam kayıtları konumlandırır. Tarayıcı alan başlangıcı, tırnak ve kaçış durumunu korur; girdiyi saklamaz ve bellek ayırmaz. Ayraçlı metinleri blok blok okumak veya kodlanmış kayıtları satır satır göndermek için uygundur.

## Kullanım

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

`Scanner::csv` sırasıyla ayırıcıyı, tırnağı ve kaçış karakterini alır. Yalnızca alanın başındaki tırnak referans modunu açar. Tırnak ile kaçış karakteri aynı olduğunda, art arda iki tırnak işareti metinsel tırnak anlamına gelir. Bu iki bayt farklı veri bloklarına ait olsa bile doğru biçimde algılanır. `Scanner::text`, kaçış karakterinden sonraki bir baytı atlar.

`feed` yalnızca henüz taranmamış kısmı kabul eder. Dönen uzunluk, mevcut dilimin başlangıcından hesaplanır ve sondaki satır sonunu içerir. Bir sınıra ulaşıldığında durum otomatik sıfırlanır; kalan dilim aktarılmaya devam edilebilir. `None` döndürülmesi, mevcut bloğun tükendiği ve durumun korunarak bir sonraki bloğa geçilebileceği anlamına gelir. Mevcut kaydı bırakmak için `reset` çağrılır.

`split`, tampon bellekteki kayıtları doğrudan referans olarak kullanır; satır sonlarını ve satır sonu içermeyen son parçayı korur. Yalnızca sınırları belirler. Girdi sonlandığında eksik tırnağın kabul edilip edilmeyeceği ve alan hatalarının nasıl raporlanacağı üst katman ayrıştırıcısına aittir.
