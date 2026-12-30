# icode

A columnar binary serialization library for Rust and JavaScript.

The Rust side requires no `serde` dependency; encoding and decoding are derived via `icode::Encode` and `icode::Decode`. The JavaScript side provides encode/decode and static code generation through [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode), interoperable with the Rust wire format.

The output uses a deterministic little-endian encoding format, producing identical byte streams across different architectures and endiannesses.

Under the same frame format, once fields with default values are appended to the tail of a struct, old and new struct definitions can be mutually readable. Rust supports borrowing strings from the input via `&str`.

When upgrading from an old frame format, first read the existing data with the old decoder, then re-encode it with the new encoder. Update both the Rust and JavaScript sides in sync. When old and new formats coexist, use an external version identifier to select the decoder; do not rely solely on the trailing byte to determine the format.

## Performance Benchmark

${ ./bench.md }

## Usage

### Rust

See [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs) for the complete runnable code.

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

// For types that do not implement `Default`, use `#[icode(default = ...)]` to initialize on missing fields during decode.
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// Keep the original field order and types unchanged; append new fields only at the tail of the struct.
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

// The container-level `#[icode(default)]` applies `Default::default()` to fields not individually specified.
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
  // 1. Basic encode/decode for structs and enums, deriving `icode::Encode` and `icode::Decode`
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

  // 2. Reuse `Buffer` to reduce heap allocations across calls
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. Zero-copy borrowed decode of `&'a str` fields
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. Bidirectionally compatible tail-field evolution for structs (including nested sub-structs)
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

Interface and derive attribute reference:

- `encode` / `decode`: Single-pass serialization and deserialization entry points.
- `Buffer`: Reuses internal column buffers and encoder state across invocations, avoiding repeated memory allocations.
- `Encode` / `Decode<'a>` / `DecodeOwned`: Encode/decode traits generated by the derive macro; when the default `derive` feature is disabled, only the core interfaces and manual implementations are compiled.
- `#[derive(icode::Encode, icode::Decode)]`: Supports named structs, tuple structs, unit structs, and enums, including borrowed lifetime parameters.

### JavaScript

The JavaScript side provides encode/decode through [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode); see [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js) for a full example.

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

// 1. Perform columnar encoding and decoding directly via combinators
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

// 2. Bidirectionally compatible evolution of trailing struct fields
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. Sparse array enum (gaps represent payload-less variants)
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. Generate on-demand importable JS encode/decode modules from numeric descriptors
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

JavaScript module notes:

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`: Encode and decode are split into independent combinators. Structs, tuples, and enum payloads are all mapped to positional arrays, enabling tree-shaking with bundlers as needed.
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`: Generate static JS encode/decode modules from numeric type descriptors; batch output via the `icode2js` CLI.
- See the [icode.js docs](https://atomgit.com/i18n-site/rs/tree/main/icode.js) for the full type list, error codes, and code generation details.

## Struct Evolution and Compatibility

Structs match fields by position. Keep the order, types, and encodings of already-encoded fields unchanged, and append fields with default values at the tail to enable cross-version reading. This rule also applies to nested structs and structs within collections.

- When a new struct reads old data, it only fills missing trailing columns with default values. An error is returned if a column declared as present is truncated.
- When an old struct reads new data, it skips unknown trailing columns, and these columns are discarded upon re-encoding. To preserve extension fields, a program that understands the full structure must write them back.
- Reordering fields of the same type may silently change semantics. Plain tuples and enum payloads have no independent struct boundaries; wrap them in a struct when extension is needed. For multi-variant enums, appending a struct-bearing variant at the end allows bidirectional reading between old and new versions when the new variant count is zero; expanding a single-variant enum into a multi-variant enum changes the discriminant column layout and is not in this list.
- Maintain uniqueness of collection keys. If distinct keys collapse to the same value after reading, `BTreeMap` and `BTreeSet` return `Error::DuplicateKey`.

Configuration attribute reference:

- `#[icode(default)]` (field): Marks a newly appended field at the struct tail; when absent, calls `Default::default()`. Any non-skipped field after this attribute must also be marked `default` or `skip`.
- `#[icode(default)]` (struct): Enables `Default::default()` uniformly for fields in the current struct that are neither individually configured nor skipped; the field type must implement `Default`.
- `#[icode(default = expression)]`: Specifies an initialization expression for missing fields, applicable to types that do not implement `Default` or scenarios requiring non-zero default values. In the expression, `Self` refers to the original struct or enum, and `return` only returns the initial value of that field.
- `#[icode(skip)]`: Ignores encoding and decoding of the field; on decode, the value is filled via `Default::default()`, or specify an initial value with `#[icode(skip, default = expression)]`.
- `#[icode(crate = path)]`: Specifies the macro expansion path when re-exporting `icode` through a wrapper crate.

When an entire nested field is missing, the object is constructed according to the outer field's initialization rules. Taking `EndpointV2` from the example, reading an existing old endpoint without `port` yields `8080`. If the entire endpoint is missing and the outer field uses `#[icode(default)]`, the derived `EndpointV2::default()` sets the port to `0`.

## Frame Format

Each root value is encoded as a frame, storing in sequence: column data, struct metadata in pre-order, and the total metadata length written in byte-reversed order. Metadata integers and packed column exception counts both use shortest unsigned LEB128.

Even when no struct nodes are present, a `0` is still written at the end of the frame. For example, `()` encodes to `[0]`, and `7u8` encodes to `[7, 0]`. Even if a newly added enum variant introduces its first struct, the frame layout of existing variants remains unchanged as long as that variant is not used in the current frame.

A struct column group emits a node only when the element count is greater than zero. Empty collections, `Option::None`, and zero-count enum variants produce no payload and write no node. The node first writes a compact header `(field_count << 2) | (has_payload << 1) | has_descendants`, then writes the non-zero payload byte count and the non-zero descendant metadata byte count only when the corresponding flag is 1. Field count excludes `skip` fields but includes zero-byte fields; descendant length excludes the current node.

Let `w` be the number of written fields, `r` the number of read fields, and `p` the length of the required prefix.

- Decoding is rejected when `w < p`.
- Otherwise, read the first `min(w, r)` columns. Each nested node applies this rule independently.
- When `w <= r`, the payload and descendant metadata within this node must be exactly exhausted; the remaining `r - w` fields use default values.
- When `w > r`, skip unknown trailing content at node boundaries without parsing the internal content of unknown columns.

This rule can be verified by tree height. Leaf nodes determine the common prefix by field count; even a zero-byte column can be detected for presence. After a parent reads a child node header, it first slices out the subtree by the two lengths, then recursively decodes within the slice. Thus, regardless of how many trailing columns a child fills or skips, the parent reads the next sibling column from the end of the subtree. Each visited node is read only once; skipping an unknown subtree takes time independent of subtree size.

This guarantee requires that the input frame is valid and that both sides agree on the common prefix. The frame carries no field names or types, so it cannot automatically detect same-width field reordering, nor verify the internal semantics of unknown trailing columns.

## Column validation

- Each delta in a bit-packed column must satisfy `base + delta <= 255`, and the unused high bits in the last byte must be zero. The decoder may first prove via bit width that the entire column will not overflow; otherwise, it must check each item individually.
- `PFOR` uses a circular window. Let `d = (value - base) mod 256`. When `d < 15`, the nibble must store `d` directly. All other values are written with marker `15`, and the original bytes are stored in the escape table in marker order. Markers and table entries must be in one-to-one correspondence.
- Length columns use `255` as a marker to indicate that the actual length is stored in an auxiliary column. First verify that each auxiliary value is at least `255`, then check the total length limit.
- The string dictionary first validates the UTF-8 encoding of each entry, then checks for duplicates. Candidate entries with the same hash are compared byte by byte. New IDs start at `0` and increment in order of first appearance; previously seen IDs may be reused. During decoding, for each row: first check the ID, then accumulate the row's byte count and check the limit, and finally confirm that all entries have been used.
- The encoder may select a compression scheme based on sampling. The decoder determines validity solely on the basis of the complete data or provable bounds.

## Decode Limits

`decode` and `Buffer::decode` limit the expanded length per column by default, with a default of `DEFAULT_LIMIT` (`2^24`). Collections are counted by the total element count across all rows in the same column; fixed-length arrays by the expanded element count; strings by the total expanded UTF-8 byte count. Compression ratio does not affect the limit.

`decode_with_limit(raw, max_len)` and `Buffer::decode_with_limit(raw, max_len)` affect only the current call. On 64-bit platforms, you may specify `0..=2^30-1`; on 32-bit platforms, the maximum is `2^27-1`. Out-of-range values return `Error::Len`. Encoding does not apply the default decode limit. When processing large volumes of data, set a sufficient limit on the reading side or encode in batches. The limit constrains only the columns actually decoded within the frame. Default values for missing fields are constructed by local code; callers must separately control their overhead and the total memory usage of the result.

## Core Design

- Deterministic little-endian: All integers and floating-point values are encoded with a fixed little-endian byte order and bit-width layout, producing byte streams independent of platform endianness and pointer width.
- Columnar storage with byte-plane splitting: Fields with the same name are stored contiguously; integers (after frame-based subtraction) and floating-point values are split by significant byte planes, improving local correlation for `zlib` and `zstd`.
- Adaptive column encoding: Byte planes select among constant, bit-width packing, `PFOR` exception patching, or raw channels based on value distribution; string columns switch among constant, tiered-dictionary, and raw-slice channels based on cardinality.
- Vector primitive isolation: Architecture-specific vector implementations are consolidated behind an internal unified core trait; little-endian architectures dispatch to SIMD paths, while other architectures and tail lengths fall back to scalar implementations.
- Decoding completeness checks: validate the frame footer, canonical LEB128, bijectivity of node non-zero flags, column boundaries, unused padding bits at the tail of compressed columns, enum discriminant values, and UTF-8 validity, all according to deterministic rules.

## Performance Benchmark Details

${ ./bench/detail.md }
