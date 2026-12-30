# ordkey

Biltegaratze-motorreren, indize-geruzeren eta objektuen metadaterentzako ordena gordetzeko bijektibo tupla-klabeen kodeketa-liburutegia; `no_std` eta Rust huts eta segurua onartzen ditu, eta [fearless_simd](https://crates.io/crates/fearless_simd) erabiltzen du zero-byteen eskaneatzea eta bit-inbertsioa azkartzeko.

Injekzioa, aurrezkaririk ez izatea eta ordena gordeko isomorfismo zorrotza betetzen ditu; edozein tupla-konbinazio bereizita eta alderantziz deskodetu daiteke, banatzaile heuristikorik edo mozketaren ukitu zehatzik gabe.

## Ezaugarriak

- Zabalera finkoko zenbakiak ordena zuzenean mapatzea: osatuek zenbaki osoak, zeinu-bit-a biraulituko zenbaki osoak, IEEE-754 ordena zuzeneko zenbaki etengabeak eta balio booleoak hartzen ditu barne; bit-inbertsioa duen beheranzko bariantzak ere onartzen ditu.
- Luzera aldatzeko byteen zero-ihes kodeketa: goranzko ordenan `0x00` bytea `0x00 0xFF` bihurtzen da eta `0x00 0x00` bidez amaitzen da; zero-bayerik ez duten sarrera arruntek 2 byterako gehiegizko karga bakarrik eragiten dute, eta beheranzko ordenan bere bit-osagarri zehatza da.
- Aurrezkariren goi-muga zehatza: `prefix_end` eta `bytes_prefix_bounds` funtzioek gutxieneko elkarrekiko goi-muga kalkulatzen dute; guztiz `0xFF`-z osatutako sarrerak espresuki `None` itzultzen du, isiltasunezko itzulera saihesteko.
- Deskodeketa arau zorrotza: `KeyCursor` eta byte deskodetzaileak mozketak, ihes baliogabeak, booleo baliogabeak eta amaierako byte zikinak baztertzen dituzte.
- `unsafe` erabilera zeroko inplementazioa; `no_std` eta `alloc` inguruneetan exekuta daiteke.

## Erabilera-adibidea

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Objektu konposatuaren bertsio-tupla kodetzen da: (dominio-eta, ontzi-zenbakia, objektu-klabea, beheranzko uneko-marka).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Aurrezkariren tarte zuzen eta irekia kalkulatzen da, banatzaileen bidezko jauzketa-eskaneatzea ahalbidetuz.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Interfazeen azalpena

- `KeyEncoder`: Tupla kodetzaile kateatua; oinarrizko moten goranzko eta beheranzko bariantzak, amaiera-byte-kateak eta amaitu gabe utzita dauden aurrezkarien idazketa onartzen ditu.
- `KeySink`: enkodatzailearen irteera-abstrakzioa, `Vec<u8>` inplementazio lehenetsia
- `KeyCursor`: kopiatu gabeen sekuentziazko dekoder; `finish`-ek zehazki egiaztatzen du ez duela atalako geratutako byte-ik
- `encode_bytes`、`encode_bytes_prefix`、`encode_bytes_desc`、`encode_bytes_desc_prefix`、`decode_bytes`、`decode_bytes_desc`: byte-eremu independenteentzako kodetze- eta deskodetze-funtzioak
- `prefix_end`、`prefix_end_into`、`prefix_end_in_place`、`next_key`、`bytes_prefix_bounds`: aurreko goiko muga erdiazabala, kokapenean handitzea, zuzeneko hurrengoa eta tarte-kalkulu funtzioak
- `encode_*_arr`、`encode_*_desc_arr`、`decode_*_arr`、`decode_*_desc_arr`: luzera finkoko pila-errenkadetarako zeru-esleipeneko kodetze- eta deskodetze-funtzioak
- `first_byte`、`first_zero`、`last_non_byte`、`invert_copy`: bektoretzako byte-eskaneatze eta bitzeka konbinazio-laguntza funtzioak
- `Error`: kodetze- eta deskodetze-erroeen enumsa; `Display` eta `core::error::Error` inplementatzen ditu
