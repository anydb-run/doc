# ordkey

Baile chódaithe eochairí túplaí idirleathacha oirdiúla, dírithe ar innearra stórála, ar ionad seoltáire agus ar mheiteashonraí earraí; tugann sé tacaíocht do `no_std` agus do Rust slán iomlán, agus déanann sé luaschur ar shcanadh nialas-bhite agus ar athrú bit trí [fearless_simd](https://crates.io/crates/fearless_simd).

Comhlíonn sé aon-leachtacht, neamh-réamhrafhacht agus isomarfacht oirdiúil leathnaithe; is féidir aon chomhcheangal túplaí a dhíchódú go uathúil agus go hin-athghabhálach, gan aon scarthach heuristiciúil ná tuairim ghearrtha.

## Gnéithe

- Léaráidh oirdiúil iomlán do uimhreacha le fíréid chingilte: ag glacadh slánuimhreacha neamhshínteacha, slánuimhreacha sinteacha le filleadh brat an chomhartha, líonra slataí IEEE-754 le hordú iomlán, agus luachanna Búileáin, in éineacht le hathró dísceimeacha leathnaithe le hathrú bit
- Códú nialas-scaoilte do bhithí le fad éasca: in ordú éagsa, caitheann `0x00` mar `0x00 0xFF` agus deireann le `0x00 0x00`; ní bhíonn tógáil nialas-bhite isteach ag cur ach 2 bhiadán breise chun tógála, agus is é ordú dísceimeach an comhcheangal bit cruinn atá comhionann leis
- Teibh phreifhise cruinn: ríomhann `prefix_end` agus `bytes_prefix_bounds` an teibh céimnigh uathúil íosta; nuair a bhíonn an t-ábhar isteach `0xFF` slán, fhilleann `None` go soiléir, chun iompú ciúnach a sheachaint
- Díchódú leathnaithe comhlánaithe: díbháilíonn `KeyCursor` agus an díchódúir bití ghearradh, scaoileadh neamhshoighbhialta, luachanna Búileáin neamhshoighbhialta agus bhiadáin chéannaithe ag an deireadh
- Cur i gcrích gan aon `unsafe`, is féidir léi a rith i n-éifeachtacht `no_std` a ghabhann le `alloc`

## Taispeántas úsáide

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Códú túpla veríon earra comhshonaigh: (leideal an dhaimh, uimhir an bhicéid, eochair an earra, dearcphointe ama dísceimeach).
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

  // Ríomh cearnóige phreifhise leathoscailte, a thacaíonn le léim-scan a dhéanann filleadh ar scarthacha.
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

## Míniú idirlinn

- `KeyEncoder`: Cóiditheir túplaí slabhrach, a thacaíonn le hathróí éagsa agus athróí dísceimeach do chineálacha bunúsacha, le stríochtaí bití deirteacha agus le scríobhú preifhise gan deireadh
- `KeySink`: Abstracht aschur an chóiditheir, cur i gcrích réamhshuite `Vec<u8>`
- `KeyCursor`: Díchódúir seicheamhach gan cóipeáil, deimhneoidh `finish` go dian nach bhfuil aon bhiadán fágtha ag an deireadh
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: Feachtóin neamhspleách chun réimsí bití a chódú agus a dhíchódú
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: Feachtóin ríomha chun teibh phreifhise leathoscailte cruinn, méadaíon in áit, leantach dírigh agus cearnóig a ríomh
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: Feachtóin chódú agus díchódú do aireachtaí slabhra le fíréid chingilte gan alótáil
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: Feachtóin taca do shcanadh bití vectaraithe agus do athrú bit
- `Error`: Eanach earráide cónaithe agus díchónaithe, a chur i gcrích `Display` agus `core::error::Error`
