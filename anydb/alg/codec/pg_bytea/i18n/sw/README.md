# Ufichu na utambuzi wa maandishi ya viwanja vya binary

Inasoma maandishi ya heksadesimali na maandishi ya zamani ya uishaji ya viwanja vya binary vya PostgreSQL. Kwa ingizo la kawaida, inatumia moja kwa moja sehemu ya asili; kwa ingizo la uishaji, inatumia tena kiolesura cha mteja. Wakati wa kutuma thamani za itifaki ya binary, unaweza kutuma byte za asili moja kwa moja.

## Matumizi

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` huongeza maandishi ya heksadesimali ya herufi ndogo yenye kiambishi cha `\x` kwenye kiolesura kilichopo. `encode` hurejesha mstari mpya. Iwapo hakuna kiambishi kinachohitajika, unaweza kutumia `write_hex` au `encode_hex`. Ili kuongeza namba zisizo na kiambishi kwenye mstari uliopo, tumia `append_hex`.

`decode` hukubali kiambishi cha `\x` au `\X`, inahitaji kila byte iwe na tarakimu mbili za heksadesimali zinazofuatana, na haipiti nafasi zisizo na maudhui. Iwapo hakuna kiambishi, backslash wawili huwakilisha backslash moja, na uishaji wa octal wenye tarakimu tatu unaruhusiwa tu kati ya `\000` na `\377`. Kama hitilafu inapotokea, maudhui ya muda hutolewa huku uwezo ukihifadhiwa.

Ukitaka kumiliki matokeo kimshikamano, tumia `decode_owned`. Ili kushughulikia pekee namba za heksadesimali zisizo na kiambishi, tumia `decode_hex`. Orodha na faili za kuingiza huenda zimeshaondoa uishaji wa nje; mteja anapaswa kwanza kubaini tabaka la uwekaji msimbio ambalo kiwanja lipo.

Wakati wa kutoa maandishi ya heksadesimali yasiyo na kiambishi kwenye faili au terminal, `write_hex_to` huandika kwa vipande kwenye stack, huku ikitoa byte 512 tu kwa kila mara; hitilafu yoyote ya uandikaji hurejesha mara moja. Wakati wa kutambua uishaji wenye tarakimu moja au mbili tu za heksadesimali, tumia `hex_digit` kusoma herufi moja; herufi kubwa au ndogo zote zinaruhusiwa.
