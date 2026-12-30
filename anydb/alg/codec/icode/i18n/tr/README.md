# icode

Rust ve JavaScript için sütun tabanlı ikili serileştirme kütüphanesi.

Rust tarafı `serde` bağımlılığı gerektirmez; kodlama ve kod çözme, `icode::Encode` ve `icode::Decode` trait'lerinin türetilmesiyle sağlanır. JavaScript tarafı, [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) tarafından kodlama, kod çözme ve statik kod üretimi sunulur; Rust tarafıyla aynı hat formatında karşılıklı çalışır.

Çıktı deterministik little-endian kodlama formatını kullanır; farklı mimarilere ve bayt sıralarına sahip makineler tutarlı bayt akışı üretir.

Aynı frame biçiminde, struct'ın sonuna varsayılan değerli alanlar eklendikten sonra eski ve yeni struct'lar birbirini okuyabilir. Rust, girdi içindeki dizeleri `&str` ile ödünç almayı destekler.

Eski frame biçiminden yükseltme sırasında, mevcut verileri önce eski çözümleyiciyle okuyun, ardından yeni kodlayıcıyla yeniden kodlayın. Rust ve JavaScript taraflarını eş zamanlı olarak güncelleyin. Eski ve yeni biçimler bir arada varken, çözümleyiciyi seçmek için harici bir sürüm tanımlayıcısı kullanın; yalnızca son bayta dayanarak biçimi belirlemeyin.

## Performans Değerlendirmesi

${ ./bench.md }

## Kullanım

### Rust

Tam ve çalıştırılabilir kod için [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs) dosyasına bakın.

```rust
use icode::{Buffer, decode, encode};

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
enum Kind {
  Sensor,
  Gateway,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct Metric {
  id: u32,
  kind: Kind,
  label: String,
  value: f32,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct BorrowedLog<'a> {
  host: &'a str,
  code: u16,
}

// `Default` uygulamamış türler için, kod çözme sırasında eksik değerler `#[icode(default = ...)]` ile başlatılır.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Mevcut alan sırası ve türleri korunur; yeni alanlar yalnızca yapının sonuna eklenir.
#[derive(Debug, Default, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV2 {
  host: String,
  #[icode(default = 8080)]
  port: u16,
  #[icode(default)]
  tls: bool,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct ProfileV1 {
  name: String,
  endpoint: EndpointV1,
}

// Konteyner düzeyindeki `#[icode(default)]`, ayrı olarak belirtilmemiş alanlar için varsayılan olarak `Default::default()` kullanır.
#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
#[icode(default)]
struct ProfileV2 {
  name: String,
  endpoint: EndpointV2,
  retry: u16,
  #[icode(default = "guest".to_owned())]
  role: String,
  #[icode(default = Limit(100))]
  quota: Limit,
  #[icode(skip, default = Limit(1))]
  local_limit: Limit,
  #[icode(skip)]
  cached: bool,
}

fn main() {
  // 1. Yapılar ve enum'lar için temel kodlama ve kod çözme; `icode::Encode` ve `icode::Decode` türetilir.
  let metric_li = vec![
    Metric {
      id: 1001,
      kind: Kind::Sensor,
      label: "temp".into(),
      value: 23.5,
    },
    Metric {
      id: 1002,
      kind: Kind::Gateway,
      label: "uplink".into(),
      value: 99.0,
    },
  ];
  let raw = encode(&metric_li);
  let back: Vec<Metric> = decode(&raw).unwrap();
  assert_eq!(metric_li, back);
  println!("encoded bytes: {}", raw.len());

  // 2. `Buffer` yeniden kullanılarak çağrılar arası yığın tahsisi azaltılır.
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Sıfır kopyalamalı ödünç alma ile `&'a str` alanları kod çözülür.
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Yapıların sonundaki alanların çift yönlü uyumlu evrimi (iç içe yapılar dahil).
  let v1 = ProfileV1 {
    name: "node".into(),
    endpoint: EndpointV1 {
      host: "10.0.0.1".into(),
    },
  };
  let v1_raw = encode(&v1);
  let v2_from_v1: ProfileV2 = decode(&v1_raw).unwrap();
  assert_eq!(
    v2_from_v1,
    ProfileV2 {
      name: "node".into(),
      endpoint: EndpointV2 {
        host: "10.0.0.1".into(),
        port: 8080,
        tls: false,
      },
      retry: 0,
      role: "guest".into(),
      quota: Limit(100),
      local_limit: Limit(1),
      cached: false,
    }
  );

  let v2 = ProfileV2 {
    name: "worker".into(),
    endpoint: EndpointV2 {
      host: "10.0.0.2".into(),
      port: 9000,
      tls: true,
    },
    retry: 3,
    role: "admin".into(),
    quota: Limit(500),
    local_limit: Limit(8),
    cached: true,
  };
  let v2_raw = encode(&v2);
  let v1_from_v2: ProfileV1 = decode(&v2_raw).unwrap();
  assert_eq!(
    v1_from_v2,
    ProfileV1 {
      name: "worker".into(),
      endpoint: EndpointV1 {
        host: "10.0.0.2".into(),
      },
    }
  );
}
```

Arayüz ve türetilen özellik açıklamaları:

- `encode` / `decode`: Tek seferlik serileştirme ve ters serileştirme giriş noktaları.
- `Buffer`: Dahili sütun arabelleği ve kodlayıcı durumunun çağrılar arasında yeniden kullanılmasını sağlayarak tekrarlayan bellek tahsisini önler.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Türetilen makrolar tarafından üretilen kodlama ve kod çözme trait'lerini destekler; varsayılan `derive` özelliği devre dışı bırakıldığında yalnızca temel arayüzler ve manuel uygulamalar derlenir.
- `#[derive(icode::Encode, icode::Decode)]`: Adlandırılmış yapıları, demet yapılarını, birim yapılarını ve enum'ları destekler; ödünç alma yaşam döngüsü parametrelerini de içerir.

### JavaScript

JavaScript tarafı, kodlama ve kod çözme işlemlerini [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) aracılığıyla sağlar; tam örnek [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js) dosyasındadır.

```js
import {
  bool as boolE,
  def as defE,
  enu as enuE,
  enuVal as enuValE,
  f32 as f32E,
  str as strE,
  struct as structE,
  u16 as u16E,
  u32 as u32E,
  vec as vecE
} from '@i18n.site/icode/encode.js'
import {
  bool as boolD,
  def as defD,
  enu as enuD,
  enuVal as enuValD,
  f32 as f32D,
  str as strD,
  struct as structD,
  u16 as u16D,
  u32 as u32D,
  vec as vecD
} from '@i18n.site/icode/decode.js'
import { DEF, ENUM, STR, STRUCT, U16, VEC } from '@i18n.site/icode/const.js'
import gen from '@i18n.site/icode/gen.js'

// 1. Sütun tabanlı kodlama ve kod çözme için doğrudan kombinatörler kullanılır.
const metricE = structE([u32E, enuE(2), strE, f32E]),
  metricD = structD([u32D, enuD(2), strD, f32D]),
  listE = vecE(metricE),
  listD = vecD(metricD),
  metric_li = [
    [1001, 0, 'temp', 23.5],
    [1002, 1, 'uplink', 99.0]
  ],
  raw = listE(metric_li)

console.log('decoded metrics:', listD(raw))

// 2. Yapıların sonundaki alanların çift yönlü uyumlu evrimi.
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Seyrek dizi enum'ları (boşluklar, yükü olmayan varyantları temsil eder).
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Sayısal tanımlamalara dayanarak isteğe bağlı içe aktarılan JS kodlama ve kod çözme modülleri üretilir.
const schema = {
    Kind: [ENUM, ['Sensor', 'Gateway']],
    Endpoint: [
      STRUCT,
      [
        ['host', STR],
        ['port', [DEF, U16, 8080]],
        ['tags', [VEC, STR]]
      ]
    ],
    Node: [
      STRUCT,
      [
        ['kind', 'Kind'],
        ['tags', [VEC, STR]],
        ['endpoint', 'Endpoint']
      ]
    ]
  },
  file_li = gen(schema)

console.log(
  'generated files:',
  file_li.map(([path]) => path + '.js')
)
```

JavaScript modül açıklamaları:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Kodlama ve kod çözme, bağımsız kombinatörlere ayrılır; yapılar, demetler ve enum yükleri konum tabanlı dizilere eşlenir ve paketleyici ile isteğe bağlı ağaç budama optimizasyonu yapılır.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Sayısal tür tanımlamalarına dayanarak statik JS kodlama ve kod çözme modülleri oluşturur; `icode2js` komut satırı aracılığıyla toplu olarak çıktı verir.
- Tam tür listesi, hata kodları ve kod üretimi açıklamaları [icode.js belgelerinde](https://atomgit.com/i18n-site/rs/tree/main/icode.js) yer almaktadır.

## Yapısal Gelişim ve Uyumluluk

Struct'lar alanları konuma göre eşleştirir. Kodlanmış alanların sırasını, türünü ve kodlama biçimini değiştirmeden koruyun, sonuna varsayılan değerli alanlar ekleyerek sürümler arası okuma yapabilirsiniz. Bu kural iç içe struct'lar ve koleksiyonlardaki struct'lar için de geçerlidir.

- Yeni struct eski verileri okurken yalnızca eksik son sütunlar için varsayılan değer doldurulur. Bildirilmiş hâlde bulunan sütunlar kısaltıldığında hata döndürülür.
- Eski yapılar yeni veri okurken bilinmeyen sondaki sütunları atlar ve yeniden kodlamada bu sütunlar düşer. Genişletme alanlarının korunması gerekiyorsa, tam yapıyı anlayan program yazmalıdır.
- Aynı tipteki alanların sırasını değiştirmek anlamı sessizce değiştirebilir. Sıradan demetler ve enum yükleri bağımsız bir yapı sınırına sahip değildir; genişletme gerektiğinde bir yapı ile sarmalanabilirler. Çok varyantlı bir enum'un sonuna yapı içeren bir varyant eklenir ve yeni varyant sayısı sıfır ise, eski ve yeni sürümler çift yönlü okuyabilir; tek varyantlı bir enum'un çok varyantlı bir enum'a genişletilmesi etiket sütunu düzenini değiştirir ve bu durum bu kapsamda değildir.
- Topluluk anahtarlarının benzersizliğini koruyun. Okuma sonrasında farklı anahtarlar aynı değere birleştirilirse `BTreeMap` ve `BTreeSet` `Error::DuplicateKey` döndürür.

Yapılandırma özniteliği açıklamaları:

- `#[icode(default)]` (alan): Yapının sonuna eklenen yeni alanı işaretler; eksik olduğunda `Default::default()` çağrılır. Bu özniteliğin ardından gelen atlanmayan alanların da `default` veya `skip` olarak işaretlenmesi gerekir.
- `#[icode(default)]` (yapı): Mevcut yapıda ayrı olarak yapılandırılmamış ve atlanmamış alanlar için toplu olarak `Default::default()` etkinleştirilir; alan türlerinin `Default` uygulaması gerekir.
- `#[icode(default = ifade)]`: Eksik alanlar için bir başlatma ifadesi belirtir; `Default` uygulanmamış türler veya sıfır dışı varsayılan değer gerektiren durumlar için uygundur. İfade içindeki `Self`, kaynak yapıya veya enum'a işaret eder; `return` yalnızca bu alanın başlangıç değerini döndürür.
- `#[icode(skip)]`: Bu alanın kodlanmasını ve kod çözülmesini yoksayar; kod çözme sırasında `Default::default()` ile doldurulur veya `#[icode(skip, default = ifade)]` ile bir başlangıç değeri belirtilebilir.
- `#[icode(crate = yol)]`: `icode`'u bir crate aracılığıyla yeniden dışa aktarırken makro genişletme yolunu belirtir.

İç içe bir alanın tamamı eksik olduğunda, nesne dış alanın başlatma kurallarına göre oluşturulur. Örnekteki `EndpointV2` üzerinden bakıldığında, mevcut eski bir uç nokta okunurken `port` eksikse `8080` değeri elde edilir. Tüm uç nokta eksikse ve dış katman `#[icode(default)]` kullanıyorsa, türetilen `EndpointV2::default()` portu `0` olarak ayarlar.

## Çerçeve biçimi

Her kök değer bir çerçeve olarak kodlanır; sırasıyla sütun verileri, önceden sıralanmış yapı meta verileri ve bayt tersiyle yazılan toplam meta veri uzunluğu yer alır. Meta veri tamsayıları ve paketlenmiş sütun anomali sayıları, en kısa işaretsiz LEB128 kullanılarak temsil edilir.

Yapı düğümü yoksa bile çerçeve sonuna bir `0` yazılır. Örneğin `()` `[0]` olarak, `7u8` `[7, 0]` olarak kodlanır. Yeni eklenen bir enum varyantı ilk kez bir yapı tanıtsa bile, bu çerçeve onu kullanmadığı sürece mevcut varyantların çerçeve düzeni değişmez.

Yapı sütun grupları yalnızca eleman sayısı sıfırdan büyük olduğunda düğüm yayımlar; boş koleksiyonlar, `Option::None` ve sıfır sayılı enum varyantları ne yük üretir ne de düğüm yazar. Düğüm önce sıkıştırılmış bir başlık yazar: `(alan sayısı << 2) | (yük var << 1) | alt öğe var`, ardından yalnızca ilgili bayrak 1 olduğunda sıfırdan farklı yük bayt sayısı ve sıfırdan farklı alt öğe meta veri bayt sayısı yazılır. Alan sayısı `skip`'i hariç tutar, sıfır bayt alanları içerir; alt öğe uzunluğu mevcut düğümü içermez.

Yazılan alan sayısına `w`, okunan alan sayısına `r`, zorunlu önek uzunluğuna `p` denilsin.

- `w < p` olduğunda çözümleme reddedilir.
- Aksi halde ilk `min(w, r)` sütun okunur. Her iç içe geçmiş düğüm bu kuralı bağımsız uygular.
- `w <= r` olduğunda, bu düğüm içindeki yük ve alt öğe meta verisi tam olarak tüketilmelidir; kalan `r - w` alan için varsayılan değerler kullanılır.
- `w > r` olduğunda, düğüm sınırlarına göre bilinmeyen sonda atlanır; bilinmeyen sütunların iç içeriği ayrıştırılmaz.

Bu kural, ağaç yüksekliğine göre doğrulanabilir. Yaprak düğümleri alan sayısıyla ortak öneki belirler; sütun sıfır bayt kaplasa bile varlığı tespit edilebilir. Ebeveyn düğüm, alt düğüm başlığını okuduktan sonra önce iki uzunluğa göre alt ağacı ayırır, ardından dilim içinde özyinelemeli olarak kodu çözer. Dolayısıyla alt düğüm kaç tane son sütun tamamlarsa veya atarsa, ebeveyn düğüm bir sonraki kardeş sütunu alt ağacın sonundan okur. Her ziyaret edilen düğüm yalnız bir kez okunur; bilinmeyen alt ağaçları atlama süresi alt ağacın boyutundan bağımsızdır.

Bu garanti, girdi çerçevesinin geçerli olmasını ve iki tarafın ortak önek üzerinde anlaştığını gerektirir. Çerçeve alan adlarını ve türlerini taşımadığından, aynı genişlikteki alanların sırasının değişmesini otomatik olarak tanıyamaz ve bilinmeyen son sütunların dahili semantiğini doğrulayamaz.

## Sütun Doğrulaması

- Bit paketli sütundaki her artış `base + delta <= 255` koşulunu sağlamalıdır; son baytın kullanılmayan üst bitleri sıfır olmalıdır. Kod çözücü, önce bit genişliğiyle tüm sütunun taşmayacağını kanıtlayabilir; aksi hâlde her öğeyi tek tek kontrol eder.
- `PFOR` döngüsel bir pencere kullanır. `d = (value - base) mod 256` olarak tanımlansın. `d < 15` olduğunda yarım bayt doğrudan `d` olarak yazılmalıdır. Geri kalan değerler `15` işaretini yazar ve orijinal baytlar işaret sırasına göre kaçış tablosuna kaydedilir. İşaretler ile tablo girdileri bire bir karşılık olmalıdır.
- Uzunluk sütununda, yardımcı sütunda saklanan uzunluklar `255` işaretiyle belirtilir. Önce her yardımcı değerin en az `255` olduğu kontrol edilir, ardından toplam uzunluk sınırı denetlenir.
- String sözlüğü önce her girdinin UTF-8 kodlamasını doğrular, ardından benzersizlik kontrolü yapar. Karması aynı olan aday girdiler bayt bayt karşılaştırılır. Yeni numaralar `0`'dan başlayarak ilk görünüm sırasına göre artırılır; daha önce görülmüş numaralar tekrar kullanılabilir. Kod çözme sırasında satır satır önce numara kontrol edilir, ardından o satırın bayt sayısı toplanarak üst sınır denetlenir ve son olarak tüm girdilerin kullanıldığı doğrulanır.
- Kodlayıcı, örnekleme yöntemine göre sıkıştırma biçimini seçebilir. Çözücü yalnızca tam veriye veya kanıtlanabilir sınırlara dayanarak geçerliliği belirler.

## Çözme üst sınırı

`decode` ve `Buffer::decode` varsayılan olarak sütun başına genişletme uzunluğunu sınırlar; varsayılan değer `DEFAULT_LIMIT` (`2^24`) dür. Koleksiyonlar, aynı sütundaki tüm satırlardaki öğelerin toplam sayısına göre hesaplanır; sabit uzunluklu diziler, genişletme sonrası öğe sayısına göre; dizgiler, genişletme sonrası toplam UTF-8 bayt sayısına göre hesaplanır. Sıkıştırma oranı sınırı etkilemez.

`decode_with_limit(raw, max_len)` ve `Buffer::decode_with_limit(raw, max_len)` yalnızca bu çağrı için sınırı ayarlar. 64-bit platformlarda `0..=2^30-1` aralığı belirtilebilir; 32-bit platformlarda en yüksek değer `2^27-1`'dir. Aralığın dışındaki değerler `Error::Len` döndürür. Kodlama sırasında varsayılan çözme üst sınırı uygulanmaz. Büyük miktarda veri işlerken okuma tarafında yeterli bir üst sınır ayarlanmalı veya veriler parçalar halinde kodlanmalıdır. Üst sınır yalnızca çerçeve içinde fiilen çözülen sütunları kısıtlar. Eksik alanların varsayılan değerleri yerel kod tarafından oluşturulur; çağıran tarafın bu değerlerin kaynak tüketimini ve sonuçların toplam bellek kullanımını ayrıca kontrol etmesi gerekir.

## Temel Tasarım

- Deterministik little-endian: Tüm tamsayılar ve kayan noktalı sayılar, sabit little-endian sıralaması ve bit genişliği düzenine göre kodlanır; üretilen bayt akışı, platformun bayt sıralamasından ve işaretçi genişliğinden bağımsızdır.
- Sütun tabanlı depolama ve bayt düzlemlerine bölme: Aynı ada sahip alanlar bitişik olarak toplanır; tamsayılar (çerçeve referans noktasından çıkarıldıktan sonra) ve kayan noktalı sayılar, etkin bayt düzlemlerine bölünerek `zlib` ve `zstd` için yerel korelasyon artırılır.
- Uyarlanabilir sütun kodlaması: Bayt düzlemleri, değer dağılımına göre sabit, bit genişliği paketleme, `PFOR` istisna yamaları veya ham kanal seçeneklerinden birini seçer; dizgi sütunları tabana göre sabit, kademeli sözlük ve ham dilim kanalları arasında geçiş yapar.
- Vektör primitiflerinin ayrıştırılması: Mimariye özgü vektör uygulamaları, dahili birleşik çekirdek trait'inde toplanır; little-endian mimariler SIMD yoluna yönlendirilirken, diğer mimariler ve kalan uzunluklar skaler uygulamalara geri döner.
- Çözme bütünlük denetimi: Belirleyici kurallara göre çerçeve sonu, standart LEB128, düğüm sıfır olmayan işaretlerinin bire-bir eşlemesi, sütun sınırları, sıkıştırılmış sütunların sonunda kullanılmayan sıfır bitleri, sayısal ayırt edici değerler ve UTF-8 geçerliliği doğrulanır.

## Performans Değerlendirmesi Detayları

${ ./bench/detail.md }
