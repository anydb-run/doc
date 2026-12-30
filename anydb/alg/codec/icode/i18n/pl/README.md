# icode

Biblioteka kolumnowej serializacji binarnej dla Rusta i JavaScriptu.

Strona Rusta nie wymaga zależności od `serde` – implementacja kodowania i dekodowania jest realizowana poprzez wyprowadzenie `icode::Encode` i `icode::Decode`. Strona JavaScriptu korzysta z [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), który zapewnia kodowanie, dekodowanie oraz generowanie statycznego kodu; format linii jest interoperacyjny ze stroną Rusta.

Wygenerowany produkt wykorzystuje deterministyczny format kodowania w porządku little-endian, dzięki czemu na maszynach o różnych architekturach i porządkach bajtów generowany jest identyczny strumień bajtów.

W tym samym formacie ramki, po dodaniu pól z wartościami domyślnymi na końcu struktury, stare i nowe struktury mogą odczytywać wzajemnie. Rust umożliwia żądanie wybranych z wejścia łańcuchów za pomocą `&str`.

Przy aktualizacji ze starego formatu ramki najpierw odczytaj istniejące dane starym dekoderem, a następnie ponownie zakoduj nowym enkoderem. Zsynchronizuj aktualizację po stronie Rust i JavaScript. Gdy stare i nowe formaty współistnieją, wybieraj dekodownik za pomocą zewnętrznego identyfikatora wersji – nie można określić formatu wyłącznie na podstawie ostatniego bajtu.

## Ocena wydajności

${ ./bench.md }

## Użycie

### Rust

Pełny, gotowy do uruchomienia kod znajduje się w [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// Dla typów
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Zachowaj oryginalną kolejność i typy pól; nowe pola dodawaj wyłącznie na końcu struktury.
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

// Atrybut na poziomie kontenera `#[icode(default)]` powoduje, że dla pól bez osobnego określenia domyślnie stosowany jest `Default::default()`.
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
  // 1. Podstawowe kodowanie i dekodowanie struktur oraz wyliczeń; pochodzenie `icode::Encode` i `icode::Decode`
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

  // 2. Ponowne użycie bufora, zmniejszenie alokacji na stercie między wywołaniami
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Dekodowanie pól `&'a str` bez kopiowania (pożyczanie)
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Dwukierunkowa kompatybilność ewolucji pól na końcu struktury (w tym zagnieżdżonych struktur)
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

Opis interfejsów i cech pochodnych:

- `encode` / `decode`: punkty wejścia do jednorazowej serializacji i deserializacji.
- `Buffer`: ponowne użycie wewnętrznych buforów kolumnowych i stanu kodera między wywołaniami, eliminując powtarzalne alokacje pamięci.
- `Encode` / `Decode<'a>` / `DecodeOwned`: traity kodowania i dekodowania obsługujące pochodzenie makra; po wyłączeniu domyślnego feature'u `derive` kompilowane są wyłącznie podstawowe interfejsy i ręczne implementacje.
- `#[derive(icode::Encode, icode::Decode)]`: obsługuje struktury nazwane, struktury krotkowe, struktury jednostkowe oraz wyliczenia, w tym z parametrem czasu życia pożyczania.

### JavaScript

Strona JavaScript udostępnia kodowanie i dekodowanie przez [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); pełny przykład znajduje się w [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Bezpośrednie użycie kombinatorów do kodowania i dekodowania kolumnowego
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

// 2. Dwukierunkowa kompatybilność ewolucji pól na końcu struktury
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Wyliczenia w postaci rzadkich tablic (puste miejsca oznaczają warianty bez ładunku)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generowanie modułów JS do kodowania i dekodowania na żądanie na podstawie opisów numerycznych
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

Opis modułów JavaScript:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: kodowanie i dekodowanie rozdzielone na niezależne kombinatory; ładunki struktur, krotek i wyliczeń mapowane są na tablice pozycyjne, z optymalizacją wycinania drzewa przez pakowacza.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: generowanie statycznych modułów JS do kodowania i dekodowania na podstawie opisów typów numerycznych, z masowym wygenerowaniem za pomocą narzędzia wiersza poleceń `icode2js`.
- Pełną listę typów, kody błędów oraz opis generowania kodu znajdziesz w [dokumentacji icode.js](https://atomgit.com/i18n-site/rs/tree/main/icode.js).

## Ewolucja i kompatybilność struktur

Struktury dopasowują pola pozycyjnie. Zachowaj niezmienioną kolejność, typ i sposób kodowania już zakodowanych pól; aby umożliwić odczyt między wersjami, dołączaj pola o wartościach domyślnych na końcu. Zasada ta dotyczy również zagnieżdżonych struktur oraz struktur w kolekcjach.

- Przy odczycie starych danych przez nową strukturę domyślne wartości są uzupełniane wyłącznie dla brakujących kolumn końcowych. Jeśli zadeklarowana istniejąca kolumna jest obcięta, zwracany jest błąd.
- Stara struktura odczytująca nowe dane pomija nieznane kolumny końcowe, a przy ponownym kodowaniu je gubi. Gdy należy zachować rozszerzone pola, zapis powinien wykonać program znający pełną strukturę.
- Zamiana kolejności pól tego samego typu może niepostrzeżenie zmienić ich znaczenie. Zwykłe krotki i obciążenia enumów nie mają granic niezależnej struktury – w razie potrzeby rozszerzenia należy użyć opakowania w strukturę. W przypadku enumu z wieloma wariantami dołączenie wariantu z strukturą na końcu przy zerowej liczbie nowych wariantów pozwala na dwukierunkowy odczyt między wersjami. Rozszerzenie enumu jedno-wariantowego do wielowariantowego zmienia układ kolumny etykiet i nie jest obsługiwane.
- Zachowaj unikalność kluczy w kolekcjach. Jeśli po odczycie różne klucze scalą się w tę samą wartość, `BTreeMap` i `BTreeSet` zwracają `Error::DuplicateKey`.

Opis atrybutów konfiguracyjnych:

- `#[icode(default)]` (pole): oznacza nowo dodane pole na końcu struktury; przy braku wywoływane jest `Default::default()`. Pola niepominięte po tym atrybucie również muszą być oznaczone jako `default` lub `skip`.
- `#[icode(default)]` (struktura): włącza `Default::default()` dla wszystkich pól bieżącej struktury, które nie mają osobnej konfiguracji i nie są pomijane; typy pól muszą implementować `Default`.
- `#[icode(default = wyrażenie)]`: określa wyrażenie inicjalizujące dla brakującego pola; stosuje się do typów nieimplementujących `Default` lub scenariuszy wymagających nielike domyślnej wartości. W wyrażeniu `Self` odnosi się do oryginalnej struktury lub enumu, a `return` zwraca wyłącznie wartość początkową tego pola.
- `#[icode(skip)]`: pomija kodowanie i dekodowanie danego pola; podczas dekodowania wypełniane jest przez `Default::default()` lub, w połączeniu z `#[icode(skip, default = wyrażenie)]`, przez podaną wartość początkową.
- `#[icode(crate = ścieżka)]`: określa ścieżkę rozszerzenia makra przy ponownym eksportowaniu `icode` przez opakowujący crate.

Gdy brakuje całego zagnieżdżonego pola, obiekt jest konstruowany zgodnie z regułami inicjalizacji pola zewnętrznego. W przypadku `EndpointV2` z przykładu: odczyt istniejącego starego punktu końcowego bez `port` zwróci `8080`. Jeśli brakuje całego punktu końcowego, a na poziomie zewnętrznym użyto `#[icode(default)]`, wyprowadzone `EndpointV2::default()` ustawia port na `0`.

## Format ramki

Każda wartość korzeniowa jest kodowana jako jedna ramka, zawierająca kolejno: dane kolumn, metadane struktur w kolejności przedrostkowej oraz całkowitą długość metadanych zapisaną w odwrotnej kolejności bajtów. Liczby całkowite metadanych i licznik wyjątków spakowanych kolumn używają najkrótszego bezsygnalowego LEB128.

Gdy nie ma węzłów struktur, na końcu ramki zapisywane jest nadal `0`. Np. `()` jest kodowane jako `[0]`, a `7u8` jako `[7, 0]`. Nawet jeśli nowo dodany wariant enumu wprowadza strukturę po raz pierwszy, o ile dana ramka z niej nie korzysta, układ ramki istniejących wariantów pozostaje bez zmian.

Grupy kolumn struktury emitują węzeł wyłącznie, gdy liczba elementów jest większa od zera; puste kolekcje, `Option::None` i warianty enumu z zerową liczbą nie generują ładunku ani węzła. Węzeł najpierw zapisuje zwarty nagłówek `(liczba pól << 2) | (ma ładunek << 1) | ma potomka`, a następnie – tylko gdy odpowiadająca flaga jest równa 1 – niezerową liczbę bajtów ładunku i niezerową liczbę bajtów metadanych potomnych. Liczba pól nie uwzględnia `skip`, ale zawiera pola zerobajtowe; długość potomnych nie obejmuje bieżącego węzła.

Niech `w` oznacza liczbę zapisywanych pól, `r` liczbę odczytywanych pól, a `p` długość wymagany prefiksu.

- Jeśli `w < p`, dekodowanie jest odrzucane.
- W przeciwnym przypadku odczytywanych jest pierwszych `min(w, r)` kolumn. Każdy węzeł zagnieżdżony stosuje tę regułę niezależnie.
- Gdy `w <= r`, ładunek i metadane potomne w obrębie tego węzła muszą zostać zużyte dokładnie, a pozostałe `r - w` pól przyjmuje wartości domyślne.
- Gdy `w > r`, nieznany ogon jest pomijany zgodnie z granicami węzła; wewnętrzna zawartość nieznanych kolumn nie jest analizowana.

Regułę tę można zweryfikować przez wysokość drzewa. Węzły liściowe ustalają wspólny prefiks na podstawie liczby pól – nawet kolumna zajmująca zero bajtów pozwala stwierdzić, czy istnieje. Węzeł nadrzędny po odczycie nagłówka węzła podrzędnego najpierw wyodrębnia poddrzewo według dwóch długości, a następnie rekurencyjnie dekoduje wewnątrz wycinka. Dzięki temu niezależnie od liczby kolumn ogonowych uzupełnionych lub pominiętych przez węzeł podrzędny, węzeł nadrzędny odczytuje kolejną kolumnę rodzeństwa od końca poddrzewa. Każdy odwiedzony węzeł jest czytany tylko raz, a czas pominięcia nieznanego poddrzewa jest niezależny od jego rozmiaru.

Ta gwarancja wymaga, aby wejściowa ramka była ważna i aby obie strony ustaliły wspólny prefiks. Ramka nie zawiera nazw ani typów pól, więc nie można automatycznie rozpoznać zamiany kolejności pól o tej samej szerokości, ani zweryfikować wewnętrznej semantyki nieznanych kolumn końcowych.

## Weryfikacja kolumn

- Każdy przyrost w kolumnie spakowanej bitowo musi spełniać `base + delta <= 255`; nieużywane bity wyższe ostatniego bajtu muszą być zerowe. Dekoder może najpierw udowodnić na podstawie szerokości bitowej, że cała kolumna nie przepełni, w przeciwnym razie sprawdza pozycję po pozycji.
- `PFOR` wykorzystuje okrągłe okno. Niech `d = (value - base) mod 256`. Gdy `d < 15`, półbajt zapisuje bezpośrednio `d`. Pozostałe wartości zapisują znacznik `15`, a oryginalny bajt jest umieszczany w tabeli escape kolejno według znaczników. Znaczniki i wpisy tabeli muszą być zgodne jeden do jednego.
- Kolumny długości używają znacznika `255` do przechowywania długości w kolumnie pomocniczej. Najpierw sprawdza się, czy każda wartość pomocnicza wynosi co najmniej `255`, a następnie sprawdza się górny limit całkowitej długości.
- Słownik łańcuchów najpierw weryfikuje kodowanie UTF-8 każdego wpisu, a następnie sprawdza duplikaty. Kandydaty o tej samej sumie kontrolnej są porównywane bajt po bajcie. Nowe numery przydzielane są od `0` w kolejności pierwszego wystąpienia; już widziane numery mogą się powtarzać. Przy dekodowaniu najpierw w wierszu po wierszu sprawdza się numer, potem sumuje liczbę bajtów danego wiersza i weryfikuje limit, wreszcie potwierdza, że wszystkie wpisy zostały wykorzystane.
- Enkoder może dobierać metodę kompresji na podstawie próbkowania. Dekoder rozstrzyga o poprawności wyłącznie na podstawie pełnych danych lub dowodliwych granic.

## Limity dekodowania

`decode` i `Buffer::decode` domyślnie ograniczają rozwiniętą długość w kolumnach; wartość domyślna to `DEFAULT_LIMIT` (`2^24`). Dla kolekcji limit liczy się od sumy elementów we wszystkich wierszach tej samej kolumny; dla tablic o stałej długości – od rozwiniętej liczby elementów; dla łańcuchów – od całkowitej liczby bajtów UTF-8 po rozwinięciu. Współczynnik kompresji nie wpływa na limit.

`decode_with_limit(raw, max_len)` i `Buffer::decode_with_limit(raw, max_len)` dostosowują limit wyłącznie dla bieżącego wywołania. Na platformach 64-bitowych można podać zakres `0..=2^30-1`, na 32-bitowych maksimum to `2^27-1`; wartości poza zakresem zwracają `Error::Len`. Przy kodowaniu nie stosuje się domyślnego limitu dekodowania. Przy przetwarzaniu dużych partii należy ustawić wystarczający limit na stronie odczytu lub kodować partiami. Limit obejmuje wyłącznie kolumny faktycznie dekodowane w ramce. Wartości domyślne brakujących pól są konstruowane przez kod lokalny; wywołujący musi oddzielnie kontrolować ich narzut oraz całkowite zużycie pamięci wyniku.

## Główne założenia projektowe

- Deterministyczny porządek little-endian: wszystkie liczby całkowite i zmiennoprzecinkowe kodowane są w stałym porządku little-endian o określonej szerokości bitowej, dzięki czemu generowany strumień bajtów nie zależy od porządku bajtów ani szerokości wskaźników platformy.
- Przechowywanie kolumnowe i podział na płaszczyzny bajtów: pola o tej samej nazwie przechowywane są sąsiadowo; liczby całkowite (po odjęciu wartości bazowej ramki) i zmiennoprzecinkowe dzielone są na płaszczyzny efektywnych bajtów, co poprawia lokalną korelację dla `zlib` i `zstd`.
- Adaptacyjne kodowanie kolumn: dla płaszczyzn bajtów dobierane są stałe, pakowanie o zmiennej szerokości bitowej, poprawki wyjątków `PFOR` lub kanał surowy, w zależności od rozkładu wartości; kolumny tekstowe przełączają się między stałymi, słownikiem z podziałem na przedziały i kanałem surowych fragmentów, w zależności od kardynalności.
- Izolacja prymitywów wektorowych: implementacje wektorów zależne od architektury skoncentrowane są w jednolitym wewnętrznym traitu rdzeniowym; architektury little-endian kierowane są do ścieżek SIMD, pozostałe architekury oraz resztkowe długości wycofywane są do implementacji skalarnych.
- Pełna weryfikacja dekodowania: zgodnie z deterministycznymi regułami sprawdza się ogon ramki, kanoniczny LEB128, bijekcję niezerowych flag węzłów, granice kolumn, niezużyte bity dopełniające zerem na końcu spakowanych kolumn, wartości dyskryminatorów enumów oraz poprawność UTF-8.

## Szczegóły testów wydajnościowych

${ ./bench/detail.md }
