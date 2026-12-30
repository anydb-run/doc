# icode

Rust və JavaScript üçün sütunvari ikili serializasiya kitabxanası.

Rust tərəfində `serde`-dən asılılıq tələb olunmur; kodlaşdırma və açma `icode::Encode` və `icode::Decode` törəmələri vasitəsilə reallaşdırılır. JavaScript tərəfində kodlaşdırma, açma və statik kod yaradılması [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) vasitəsilə təmin olunur və Rust tərəfinin sətir formatı ilə qarşılıqlı uyğunluğu var.

Nəticə determinativ kiçik-endian kodlaşdırma formatından istifadə edir; fərqli arxitekturalı və bayt sıralı maşınlar eyni bayt axını verir.

Eyni kadr formatında strukturan sonuna standart qiymətli sahələr əlavə edildikdən sonra köhnə və yeni strukturlar bir-birini oxuya bilir. Rust girişdəki sətirləri `&str` vasitəsilə ödünç almağı dəstəkləyir.

Köhnə kadr formatından keçərkən əvvəlcə mövcud məlumatları köhnə dekodlaşdırıcı ilə oxuyun, sonra yeni kodlaşdırıcı ilə yenidən kodlayın. Rust və JavaScript tərəflərini sinxron yeniləyin. Köhnə və yeni formatlar birgə mövcud olduqda dekodlaşdırıcı seçimi üçün xarici versiya işarəsindən istifadə edin; formatı yalnız son bayta əsasən müəyyən etməyin.

## Performans qiymətləndirməsi

${ ./bench.md }

## İstifadə

### Rust

Tam işləyən kodu [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs) faylında görə bilərsiniz.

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

// Default reallaşdırmayan tiplər üçün açma zamanı məlumat çatışmadıqda `#[icode(default = ...)]` vasitəsilə ilkinləşdirmə aparılır.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Mövcud sahələrin sırası və tipləri dəyişdirilmir, yalnız strukturun sonuna yeni sahələr əlavə edilir.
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

// Konteyner səviyyəsindəki `#[icode(default)]` ayrıca göstərilməyən sahələr üçün standart olaraq Default::default() istifadə edir.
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
  // 1. Struktur və enum üçün əsas kodlaşdırma və açma; `icode::Encode` və `icode::Decode` törədilir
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

  // 2. Buffer-dan təkrar istifadə edilməklə çağırışlar arası yığın ayırması azaldılır
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. `&'a str` sahələrinin sıfır köçürməli borclanma yolu ilə açılması
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Strukturun son sahələrinin təkamülü üçün ikitərəfli uyğunluq (nəzərdə tutulan strukturlar daxil)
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

İnterfeys və törəmə xüsusiyyətlərin izahı:

- `encode` / `decode`: Tək dəfəlik serializasiya və deserializasiya giriş nöqtələri.
- `Buffer`: Daxili sütun buferi və kodlaşdırıcı vəziyyətinin çağırışlar arası təkrar istifadəsi, təkrar yaddaş ayırmasının qarşısının alınması.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Törəmə makro ilə yaradılan kodlaşdırma və açma trait-ları; standart `derive` xüsusiyyəti deaktiv edildikdə yalnız əsas interfeyslər və əl ilə reallaşdırmalar kompilyasiya olunur.
- `#[derive(icode::Encode, icode::Decode)]`: Adlandırılmış strukturları, demət strukturlarını, vahid strukturları və enum-ları dəstəkləyir, həmçinin borclanma ömrü parametrlərini qəbul edir.

### JavaScript

JavaScript tərəfində kodlaşdırma və açma [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) vasitəsilə təmin olunur; tam nümunə [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js) faylında əlçatanlıq edir.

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

// 1. Sütunvari kodlaşdırma və açma üçün kombinatorlardan birbaşa istifadə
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

// 2. Strukturun son sahələrinin təkamülü üçün ikitərəfli uyğunluq
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Seyrək massiv enum-u (boşluqlar yükü olmayan variantları ifadə edir)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Rəqəmsal təsvirlərə əsasən tələb olunan JS kodlaşdırma və açma modullarının yaradılması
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

JavaScript modullarının izahı:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Kodlaşdırma və açma müstəqil kombinatorlara bölünür; strukturlar, demətlər və enum yükləri yerləşim massivlərinə çevrilir və paketləyici ilə tələb olunan hallarda ağac optimizasiyası aparılır.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Rəqəmsal tip təsvirlərinə əsasən statik JS kodlaşdırma və açma modulları yaradır; `icode2js` komanda sətiri vasitəsilə toplu şəkildə çıxış verilir.
- Tip siyahısı, xəta kodları və kod yaradılması izahı [icode.js sənədlərində](https://atomgit.com/i18n-site/rs/tree/main/icode.js) təqdim olunur.

## Strukturun təkamülü və uyğunluq

Strukturlar sahələri mövqe əsasında uyğunlaşdırır. Kodlanmış sahələrin sırasını, tipini və kodlama üsulunu dəyişdirməyin; sona standart qiymətli sahələr əlavə etməklə versiyalar arası oxuma mümkündür. Bu qəidə iç-içə strukturlara və toplulqlardakı strukturlara da aiddir.

- Yeni struktur köhnə məlumatları oxuyarkən yalnız çatmayan son sütunlara standart qiymət verir. Elan edilmiş mövcud sütun kəsilirsə xəta qaytarılır.
- Köhnə struktur yeni məlumatları oxuyarkən naməlum son sütunları keçir, yenidən kodlanarkən isə bu sütunlar atılır. Genişləndirilmiş sahələri saxlamaq tələb olunursa, tam strukturu bilən proqram tərəfindən yenidən yazılmalıdır.
- Eyni tipdəki sahələrin sırasının dəyişdirilməsi mənani sükutla dəyişə bilər. Adətən tuple və enum yükləri müstəqil struktur sərhədi yoxdur; genişlənmə lazımdısa struktur qabığından istifadə edin. Çox variantlı enum-da sona struktur ehtiva edən variant əlavə edildikdə və yeni variant sayı sıfırdırsa köhnə və yeni versiyalar bir-birinə qarşı oxuya bilir; tək variantlı enum-un çox variantlı enum-a çevrilməsi niş sütunu düzülüşünü dəyişdirir və bu siyahıda qeyd olunmur.
- Toplu açarlarının unikalığını qoruyun. Oxunduqdan sonra fərqli açarlar eyni qiymətə birləşirsə `BTreeMap` və `BTreeSet` `Error::DuplicateKey` qaytarır.

Konfiqurasiya atributlarının izahı:

- `#[icode(default)]` (sahə): Strukturun sonuna əlavə edilmiş yeni sahəni işarələyir; məlumat çatışmadıqda `Default::default()` çağırılır. Bu atributdan sonra gələn və keçilməyən sahələr də `default` və ya `skip` ilə işarələnməlidir.
- `#[icode(default)]` (struktur): Cari strukturdakı ayrıca konfiqurasiya edilməmiş və keçilməyən sahələr üçün `Default::default()` funksiyasını vahid şəkildə aktivləşdirir; sahələrin tipləri `Default` reallaşdırmalıdır.
- `#[icode(default = ifadə)]`: Çatmayan sahələr üçün başlanğıc ifadəsini təyin edir; `Default` tətbiq edilməyən tiplərə və sıfırdan fərqli standart qiymət tələb olunan hallara uyğundur. İfadədəki `Self` ilkin struktura və ya enum-a işarə edir, `return` isə yalnız həmin sahənin başlanğıc qiymətini qaytarır.
- `#[icode(skip)]`: Sahənin kodlaşdırılmasını və açılmasını nəzərə almır; açma zamanı `Default::default()` ilə doldurulur və ya `#[icode(skip, default = ifadə)]` ilə ilkin dəyər təyin edilə bilər.
- `#[icode(crate = yol)]`: `icode` paketini paket vasitəsilə yenidən ixrac edərkən makronun genişlənmə yolunu təyin edir.

Bütün qövsəməli sahə çatmırsa obekt xarici sahənin başlanğıc qəidəsinə görə qurulur. Məsəlindəki `EndpointV2` nümunəsində mövcud köhnə növbətini oxuyarkən `port` çatmırsa `8080` alınır. Bütün növbət çatmırsa və xarici səviyyədə `#[icode(default)]` istifadə olunursa törədilən `EndpointV2::default()` portu `0`-a qoyur.

## Kadr formatı

Hər kök qiymət bir kadr kimi kodlanır; ardıcıl olaraq sütun məlumatları, pre-yerdə düzülmüş struktur metadata, bayt tərsinə yazılmış metadata ümumi uzunluğu saxlanılır. Metadata tamamlar və paketlənmiş sütun istisna sayları ən qısa işarəsiz LEB128-dən istifadə edir.

Struktur düyünü olmadıqda kadrın sonuna yenə `0` yazılır. Məsələn `()` `[0]` kimi `7u8` isə `[7, 0]` kimi kodlanır. Əlavə olunmuş enum variantı ilk dəfə struktur daxil etsə belə bu kadr onu istifadə etmirsə mövcud variantların kadr düzülüşü dəyişmir.

Struktur sütun qrupu element sayı sıfırdan böyükdükcə düyün yaradır; boş toplular, `Option::None` və sıfır saylı enum variantları nə yük, nə düyün yaratmır. Düyün əvvəlcə yığcam başlığı `(sahə_sayı << 2) | (yük_var_mı << 1) | nəsil_var_mı` yazır, sonra yalnız müvafiq işarə 1 olduqda qeyri-sıfır yük bayt sayını və qeyri-sıfır nəsil metadata bayt sayını yazır. Sahə sayı `skip`-dən istisna olunur, sıfır bayt sahələr daxil edilir; nəsil uzunluğu cari düyünü əhatə etmir.

Yazılan sahə sayını `w`, oxunan sahə sayını `r`, məcburi başlanğıc uzunluğunu `p` kimi qəbul edək.

- `w < p` olduqda dekodlaşdırma rədd olunur.
- Əks halda əvvəlki `min(w, r)` sütun oxunur. Hər qövsəməli düyün bu qəidəni müstəqil tətbiq edir.
- `w <= r` olduqda bu düyündəki yük və nəsil metadata tam tükənmiş olmalıdır; qalan `r - w` sahə standart qiymətlərdən istifadə edir.
- `w > r` olduqda naməlum son qism düyün sərhətinə görə keçilir; naməlum sütunların daxili məzmunu təhlil edilmir.

Bu qəidə ağac hündürlüyünə görə yoxlana bilər. Yal düyünlər sahə sayı ilə ümumi başlanğıcı müəyyən edir; belə ki sütun sıfır bayt tutursa belə mövcudluğu müəyyən oluna bilir. Ata düyün uşaq düyünün başlığını oxuduqdan sonra əvvəlcə iki uzunluğa görə alt ağacı kəsir, sonra bu dilim daxilində rekursiv dekodlaşdırır. Buna görə uşaq düyün nə qədər son sütun doldursa da keçirsə belə ata düyün alt ağacın sonunda növbəti qardaş sütununu oxuyur. Hər ziyarət edilmiş düyün yalnız bir dəfə oxunur; naməlum alt ağacın atlanması müddəti alt ağacın ölçüsündən asılı deyil.

Bu zəmanət giriş kadrının etibarlı olmasını və hər iki tərəfin ümumi başlanğıca razılaşmasını tələb edir. Kadr sahə adlarını və tiplərini daşımır; eyni enli sahələrin sırasının dəyişməsini avtomatiki müəyyən edə bilməz və naməlum son sütunların daxili mənalarını yoxlaya bilməz.

## Sütun validasiyası

- Bit paketlənmiş sütunlardakı hər artım `base + delta <= 255` şərtini ödəməlidir; son baytda istifadə olunmayan yüksək bitlər sıfır olmalıdır. Dekodlaşdırıcı əvvəlcə bit eni ilə bütün sütunun taşmasının mümkün olmadığını isbat edərək yoxlaya bilər, əks halda qeydə-qeyd yoxlayır.
- `PFOR` dövri pəncərədan istifadə edir. `d = (value - base) mod 256` qəbul edək. `d < 15` olduqda yarım bayta birbaşa `d` yazılmalıdır. Qalan qiymətlər üçün işarə `15` yazılır, ilkin bayt isə işarə sırası ilə kaçış cədvəlinə saxlanılır. İşarələr və cədvəl qeydləri bir-birinə uyğun olmalıdır.
- Uzunluq sütunları `255` işarəsi ilə köməkçi sütunda saxlanan uzunluğu qeyd edir. Əvvəlcə hər köməkçi qiymətin ən azı `255` olduğunu yoxlayın, sonra ümumi uzunluq hadini yoxlayın.
- Sətr lüğəti əvvəlcə hər qeydin UTF-8 kodlaşdırmasını yoxlayır, sonra dublikatları tapır. Eyni heşi olan namizəd qeydlər bayt-bayt müqayisə olunur. Yeni indekslər `0`-dan başlayaraq ilk görünmə sırası ilə artır; əvvəl görülən indekslər təkrar oluna bilər. Dekodlaşdırmada sətir-bə-sətir əvvəlcə indeks yoxlanılır, sonra həmin sətirin bayt sayı toplanır və had yoxlanılır, sonda bütün qeydlərin istifadə olunduğu təsdiqlənir.
- Kodlaşdırıcı nümunə əsasında siqmatma üsulunu seçə bilər. Dekodlaşdırıcı yalnız tam məlumat və ya isbat olunan haddlar əsasında etibarlılığı müəyyən edir.

## Dekodlaşdırma haddları

`decode` və `Buffer::decode` defolt olaraq sütuna görə genişlənmiş uzunluğu məhdudlaşdırır; defolt qiymət `DEFAULT_LIMIT` (`2^24`) təşkil edir. Toplular eyni sütundakı bütün sətirlərin ümumi element sayına görə hesablanır, sabit uzunluqlu massivlər genişlənmiş element sayına görə, sətirlər isə genişlənmiş UTF-8 bayt ümumi sayına görə hesablanır. Siqmatma nisbəti limiti təsirləndirmir.

`decode_with_limit(raw, max_len)` və `Buffer::decode_with_limit(raw, max_len)` yalnız cari çağırışa təsir edir. 64-bit platformalarda `0..=2^30-1` aralığı qeyd oluna bilər, 32-bit platformalarda maksimum `2^27-1`-dir; həddən kənara çıxsaydı `Error::Len` qaytarılır. Kodlaşdırma zamanı defolt dekodlaşdırma limiti tətbiq olunmur. Böyük həcmdə məlumat işləyərkən oxuma tərəfində kifayət qədər limit qurmaq və ya partiyalarla kodlamaq lazımdır. Limit yalnız kadrda həqiqətən dekodlaşdırılan sütunları məhdudlaşdırır. Çatmayan sahələrin standart qiymətləri lokal kod tərəfindən qurulur; çağırıcı onların xərclərini və nəticələrin ümumi yaddaş tutumunu ayrıca idarə etməlidir.

## Əsas dizayn

- Determinativ kiçik-endian sırası: Bütün tam və nöqtəli ədədlər sabit kiçik-endian sırası və bit genişliyi üzrə kodlaşdırılır; yaranan bayt axını platformanın bayt sırasından və göstərici genişliyindən asılı olmur.
- Sütunvari saxlama və bayt müstəvilərinə bölünmə: Eyniadlı sahələr ardıcıl şəkildə toplanır; tam ədədlər (çərçivə istinad nöqtəsindən çıxıldıqdan sonra) və nöqtəli ədədlər effektiv bayt müstəvilərinə bölünür, bu da `zlib` və `zstd` üçün lokal korrelyasiyanı artırır.
- Adaptiv sütun kodlaşdırması: Bayt müstəviləri dəyərlərin paylanmasına görə sabit, bit genişliyi ilə paketlənmiş, `PFOR` anomaliya yaması və ya ilkin kanal variantlarından birini seçir; string sütunları isə bazaya görə sabit, kateqoriyalı lüğət və ilkin dilim kanalları arasında keçid edir.
- Vektor primitivlərinin təcridi: Arxitekturadan asılı vektor reallaşdırmaları daxildə vahid nüvə trait-ında birləşdirilir; kiçik-endian arxitekturalar SIMD yoluna yönləndirilir, digər arxitekturalar və qalıq uzunluqlar isə skalyar reallaşdırmaya keçir.
- Dekodlaşdırma tam validasiyası: deterministik qəidalara görə kadr sonu, kanonik LEB128, düyün qeyri-sıfır işarə bijeksiyası, sütun sərhətləri, siqmatlanmış sütunların sonundakı istifadə olunmayan sıfır doldurma bitləri, enum diskriminant qiymətləri və UTF-8 etibarlılığı yoxlanılır.

## Performans qiymətləndirməsinin təfərrüatları

${ ./bench/detail.md }
