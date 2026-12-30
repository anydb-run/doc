# Ukaguzi wa Mipaka ya Rekodi Kati ya Vibloko

Tambua rekodi kamili kutoka mtiririko wa baiti uliofungwa kwa njia yoyote. Skana huhifadhi hali ya mwanzo wa uga, hali ya quote, na hali ya escape; haifadhi ingizo na haigawi kumbukumbu. Inaendana na kusoma maandishi ya kawaida kwa bloko kwa bloko au kutuma rekodi zilizoelekezwa kwa mstari kwa mstari.

## Matumizi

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

`Scanner::csv` hupokea alama ya kugawanyia, alama ya quote, na alama ya escape kwa mpanga. Tu quote iliyo kwenye mwanzo wa uga hufungua quote. Tukiwa na quote na alama ya escape zikifanana, quote mbili zikifuatana zinawakilisha quote ya kweli. Hata ikiwa baiti hizi mbili ziko katika vibloko tofauti vya data, inajibiwa kwa usahihi. `Scanner::text` hukita baiti moja baada ya alama ya escape.

`feed` hupokea sehemu tu ambayo bado haijakaguzwa. Urefu unarudishwa unakokotolewa kutoka mwanzo wa slaisi ya sasa, ikiwa ni pamoja na mstari wa mwisho. Wapotea mipaka, hali huwepotezwa kiotomatiki, na slaisi iliyo baki inaweza kuendelea kupitishwa. Kurudisha `None` inamaanisha bloko ya sasa imetiwa na, hali huhifadhiwa na bloko ijayo ipitishwe. Piga `reset` wakati wa kupuuza rekodi ya sasa.

`split` hutumia moja kwa moja rekodi zilizopo kwenye buffa kamili, inakiuka mwisho wa mistari na sehemu ya mwisho isiyo na mstari mpya. Inagawanya mipaka tu. Ikiwa quote isiyo kamili inakubaliwa mwishoni mwa ingizo, na jinsi ya kuripoti makosa ya uga, yanajibiwa na parser ya kiwango cha juu.
