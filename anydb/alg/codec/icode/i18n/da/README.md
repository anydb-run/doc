# icode

Et kolonnebaseret bibliotek til binær serialisering til Rust og JavaScript.

Rust-siden er uafhængig af `serde` og implementerer kodning og afkodning ved hjælp af `icode::Encode` og `icode::Decode`. JavaScript-siden leverer kodning, afkodning og statisk kodegenerering via [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) og er kompatibel med Rust-sidens linjeformat.

Resultatet anvender en deterministisk little-endian-kodning, så maskiner med forskellige arkitekturer og byteordning producerer identiske bytestrømme.

Under the same frame format, after appending fields with default values to the tail of a struct, old and new structs can read each other. Rust supports borrowing strings from the input using `&str`.

When upgrading from an old frame format, first read the existing data with the old decoder, then re-encode with the new encoder. Update both the Rust and JavaScript sides in sync. When old and new formats coexist, use an external version identifier to select the decoder; do not rely solely on the last byte to determine the format.

## Ydeevneevaluering

${ ./bench.md }

## Brug

### Rust

Se den fuldt fungerende kode i [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs).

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

// For typer uden implementeret Default bruges `#[icode(default = ...)]` til at initialisere manglende værdier under af
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Bevar den oprindelige fælderækkefølge og datatyper. Tilføj kun nye felter i slutningen af strukturen.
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

// På container-niveau bruger `#[icode(default)]` `Default::default()` som standard for felter, der ikke er angivet separat.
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
  // 1. Grundlæggende kodning og afkodning af strukturer og enum'er, med udledte `icode::Encode` og `icode::Decode`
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

  // 2. Genbrug af Buffer for at reducere heap-allokeringer mellem kald
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Zero-copy lånetafkodning af `&'a str`-felter
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Tovejskompatibel fæludvikling i slutningen af strukturer (inkl. nestede strukturer)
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

Beskrivelse af grænseflader og udledte egenskaber:

- `encode` / `decode`: Indgangspunkt for enkeltserialisering og enkelt-deserialisering.
- `Buffer`: Genbruger interne kolonnebuffere og koderstilstand mellem kald og undgår gentagne hukommelsesallokeringer.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Understøtter kodning/afkodning-trait'ér genereret af udledende makroer. Når standard `derive`-funktionen er deaktiveret, kompileres kun kernegrænsefladerne og manuelle implementeringer.
- `#[derive(icode::Encode, icode::Decode)]`: Understøtter navngivne strukturer, tuplestrukturer, enhedsstrukturer og enum'er samt lånede livscyklusparametre.

### JavaScript

JavaScript-siden leverer kodning og afkodning via [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode). Et komplet eksempel findes i [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js).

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

// 1. Brug kombinatorer direkte til kolonnebaseret kodning og afkodning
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

// 2. Tovejskompatibel fæludvikling i slutningen af strukturer
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Sparsomt array enum (huller repræsenterer varianter uden payload)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generer JS-kodnings/-afkodningsmoduler til import efter behov baseret på numeriske beskrivelser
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

Beskrivelse af JavaScript-moduler:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Kodning og afkodning adskilles som uafhængige kombinatorer. Strukturer, tuples og enum-payloads kortlægges alle som positionsbaserede arrayer og optimeres med tree-shaking efter behov i bundlere.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Genererer statiske JS-kodnings/-afkodningsmoduler ud fra numeriske typebeskrivelser og udskriver dem batchvist via kommandolinjen `icode2js`.
- Se [icode.js-dokumentationen](https://atomgit.com/i18n-site/rs/tree/main/icode.js) for en fuldstændig typeliste, fejkoder og oplysninger om kodegenerering.

## Strukturel udvikling og kompatibilitet

Structs match fields by position. Keep the order, types, and encoding of already-encoded fields unchanged, and appending fields with default values to the tail enables cross-version reading. This rule also applies to nested structs and structs within collections.

- When a new struct reads old data, only missing tail columns are filled with default values. An error is returned when a declared column is truncated.
- An old struct reading new data skips unknown tail columns and discards them upon re-encoding. When extended fields need to be preserved, a program that understands the full struct should write them back.
- Swapping the order of same-type fields can silently change semantics. Plain tuples and enum payloads have no independent struct boundaries; wrap them in a struct when extension is needed. A multi-variant enum with struct-containing variants appended at the end can be read bidirectionally by old and new versions when the new variant count is zero; extending a single-variant enum to a multi-variant enum changes the label column layout and is not covered here.
- Maintain uniqueness of collection keys. If different keys merge into the same value after reading, `BTreeMap` and `BTreeSet` return `Error::DuplicateKey`.

Beskrivelse af konfigurationsegenskaber:

- `#[icode(default)]` (felt): Markerer et nyt felt i slutningen af en struktur. Hvis feltet mangler, kaldes `Default::default()`. Ikke-skip felter efter denne egenskab skal også markeres med `default` eller `skip`.
- `#[icode(default)]` (struktur): Aktiverer samlet `Default::default()` for alle felter i den aktuelle struktur, der ikke er konfigureret separat og ikke er markeret som skip. Felttypen skal implementere `Default`.
- `#[icode(default = expression)]`: Specifies an initialization expression for missing fields, applicable to types that do not implement `Default` or where a non-zero default value is required. `Self` in the expression refers to the original struct or enum, and `return` only returns the initial value of that field.
- `#[icode(skip)]`: Ignorerer kodning og afkodning af feltet. Ved afkodning udfyldes feltet med `Default::default()`, eller en initialværdi angives ved kombination med `#[icode(skip, default = udtryk)]`.
- `#[icode(crate = sti)]`: Angiver stien til makroekspansion, når `icode` re-eksporteres gennem en indkapslende crate.

When an entire nested field is missing, the object is constructed according to the outer field's initialization rules. Taking `EndpointV2` in the example, reading an existing old endpoint with a missing `port` yields `8080`. If the entire endpoint is missing and the outer field uses `#[icode(default)]`, the derived `EndpointV2::default()` sets the port to `0`.

## Frame format

Each root value is encoded as a frame, containing column data, pre-order-traversed struct metadata, and the total metadata length written in reverse byte order. Metadata integers and packed column exception counts both use minimal unsigned LEB128.

When no struct nodes are present, a `0` is still written at the end of the frame. For example, `()` encodes to `[0]` and `7u8` encodes to `[7, 0]`. Even if a newly added enum variant introduces a struct for the first time, the frame layout of existing variants remains unchanged as long as that variant is not used in this frame.

Struct column groups emit nodes only when the element count is greater than zero; empty collections, `Option::None`, and zero-count enum variants produce no payload and write no nodes. A node first writes a compact header `(field_count << 2) | (has_payload << 1) | has_descendants`, then writes the non-zero payload byte count and non-zero descendant metadata byte count only when the corresponding flag is 1. Field count excludes `skip` but includes zero-byte fields; descendant length does not include the current node.

Let the number of written fields be `w`, the number of read fields be `r`, and the length of the required prefix be `p`.

- If `w < p`, decoding is rejected.
- Otherwise, read the first `min(w, r)` columns. Each nested node applies this rule independently.
- When `w <= r`, the payload and descendant metadata within this node must be exactly exhausted; the remaining `r - w` fields use default values.
- When `w > r`, skip the unknown tail at node boundaries without parsing the internal content of unknown columns.

This rule can be verified by tree height. Leaf nodes determine the shared prefix by field count, and even if a column occupies zero bytes, its presence can still be determined. After a parent node reads the child node header, it first slices out the subtree based on the two lengths, then recursively decodes within the slice. Therefore, regardless of how many tail columns a child node fills or skips, the parent node reads the next sibling column from the end of the subtree. Each visited node is read only once, and the time to skip an unknown subtree is independent of the subtree's size.

This guarantee requires that the input frame is valid and that both sides agree on a shared prefix. The frame carries no field names or types, so it cannot automatically detect reordering of same-width fields, nor can it verify the internal semantics of unknown tail columns.

## Column validation

- Each delta in a bit-packed column must satisfy `base + delta <= 255`, and unused high bits in the last byte must be zero. The decoder can first prove via bit width that the entire column does not overflow; otherwise, check item by item.
- `PFOR` uses a circular window. Let `d = (value - base) mod 256`. When `d < 15`, the nibble must directly encode `d`. All other values write the marker `15`, and the original byte is stored in the escape table in marker order. Markers and table entries must correspond one-to-one.
- Length columns use `255` as a marker to store lengths in an auxiliary column. First verify that every auxiliary value is at least `255`, then check the total length upper bound.
- The string dictionary first validates the UTF-8 encoding of each entry, then checks for duplicates. Candidate entries with the same hash are compared byte by byte. New IDs start from `0` and increment in order of first appearance; seen IDs may repeat. During decoding, each row first checks the ID, then accumulates that row's byte count and checks the limit, and finally confirms that all entries have been used.
- The encoder can select the compression method based on sampling. The decoder determines validity based solely on complete data or provable bounds.

## Decoding limits

`decode` and `Buffer::decode` limit expanded length per column by default, with the default value being `DEFAULT_LIMIT` (`2^24`). Collections are counted by the total number of elements across all rows in the same column, fixed-length arrays by the expanded element count, and strings by the total expanded UTF-8 byte count. Compression ratio does not affect the limit.

`decode_with_limit(raw, max_len)` and `Buffer::decode_with_limit(raw, max_len)` adjust only the current call. On 64-bit platforms the range is `0..=2^30-1`; on 32-bit platforms the maximum is `2^27-1`; out-of-range values return `Error::Len`. The default decoding limit is not applied during encoding. When processing large batches, the reader must set a sufficient limit or encode in batches. The limit constrains only the columns actually decoded in the frame. Default values for missing fields are constructed by local code; the caller must separately control their overhead and the total memory usage of the result.

## Kerne-design

- Deterministisk little-endian: Alle heltal og flydende tal kodnes med fast little-endian-ordning og bitbredde, så den resulterende bytestrøm er uafhængig af platformens byteordning og peglerbredde.
- Kolonnebaseret lagring og byteplaneopdeling: Felter med samme navn lagres samlet kontinuerligt. Heltal (efter subtraktion af rammebasen) og flydende tal opdeles efter effektive byteplaner for at forbedre den lokale korrelation for `zlib` og `zstd`.
- Adaptiv kolonnekodning: Byteplaner vælger konstant, bitbreddepakning, `PFOR`-fejlrettelse eller rå kanal baseret på værdifordelingen. Strengkolonner skifter mellem konstant, opdelte ordbøger og rå skæringer baseret på kardinalitet.
- Isolation af vektorprimitiver: Arkitekturspecifikke vektorimplementeringer konvergerer i en fælles intern kerne-trait. Little-endian-arkitekturer henvises til SIMD-stier, mens andre arkitekturer og restlængder falder tilbage på skalare implementeringer.
- Decoding completeness checks: verify frame tail, canonical LEB128, bijection of non-zero node flags, column boundaries, unused zero-padding bits at the end of compressed columns, enum discriminants, and UTF-8 validity, all following deterministic rules.

## Ydeevne-evalueringsdetaljer

${ ./bench/detail.md }
