# anydb_frame

Fremu za ukombozi zinazozegemea hali, zinazotoa enekode ya LZ4 yenye uthibitishaji wa ukamilifu wa CRC32 kwa rekodi, kurasa na faili za ziada.

Mzigo mfupi na mzigo usioweza kugandikizwa huhifadhiwa kama yalivyo; fremu huongezwa tu ukombozi unapotoa faida halisi. Kichwa cha fremu hurekodi urefu halisi na IEEE CRC-32; wakati wa kuchora, inathibitisha kwa namna moja namba ya utambulisho, toleo, urefu na jumla ya ukaguzi, ikigundua kukatwa na kuharibika. Kikomo cha chaguo-msingi cha matokeo ya kutandaza ni 64 MiB.

## Matumizi

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Kupakia");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Kuchora") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Mzigo unaoweza kugandikizwa hupewa fremu"),
}
```

Kwa maitamio ya mara nyingi, sehemu ileile ya kumbukumbu inaweza kutumika tena:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Kupakia");
```

## Mwingiliano

- `Frame::pack_adaptive`: Mzigo mfupi na mzigo usioweza kugandikizwa hurejeshwa kama yalivyo; mzigo halisi unaouanza kwa namba ya utambulisho wa fremu hupewa fremu daima, kuhakikisha aina mbili zinaweza kutofautishwa.
- `Frame::pack_adaptive_into`: Huandika katika sehemu ya kumbukumbu ya mkitamio, na kutumia `scratch` tofauti kurejesha sehemu ya kumbukumbu ya ukombozi; wakati wa kugandikiza tena mzigo wa ukubwa uleule, sehemu hiyo haifutwi tena.
- `Frame::unpack`: Ingizo lisilo na fremu huchukuliwa moja kwa moja; ingizo lenye fremu hurejeshwa kama byte zake mwenyewe baada ya kutandazwa.
