# Kóðun og afkóðun texta tvíundarsviða

Lesa sexdeimatexta og forna flýtingartexta tvíundarsviða PostgreSQL. Venjuleg inntök beita upprunalegri sker beint; flýtingarinntök endurnýta buffert kallaandans. Við sendingu gilda tvíundarsamskiptaráttar má senda upprunalega bitana beint.

## Notkun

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

`write` bætir sexdeimatexti með smástöfum og `\x`-forskeyti við til staðar buffert. `encode` skilar nýrri streng. Þegar forskeyti er óþarfi má nota `write_hex` eða `encode_hex`. Til að bæta tölum án forskeytis við til staðar streng notaðu `append_hex`.

`decode` tekur við `\x`- eða `\X`-forskeyti, krefst þess að hvert biti svari tveimur samfelldum sexdeimatölum og sleppur ekki hvíldum. Án forskeytis tákna tvö afturlökin einu afturlökinu, og þrístafa áttaflýtingar má aðeins vera á bilinu `\000` til `\377`. Við villu er tímabundið efni eytt en rýmið varðveitt.

Þegar þarf að halda árangri sjálfstætt notaðu `decode_owned`. Til að meðhöndla aðeins sexdeimatölur án forskeytis notaðu `decode_hex`. Fylki og innfluttar skrár kunna að hafa þegar fjarlægt ytri flýtingar; kalli ætti því fyrst að ákvarða hvaða kóðunarlaga sviðið tilheyrir.

Þegar sexdeimatexti án forskeytis er skrifaður í skrá eða línurit notar `write_hex_to` stafla til að kóða í lotum og skrifar að hámarki 512 bita í hvert sinn; ef skrif mistekst er strax skilað aftur. Þegar greining leyfir aðeins eina eða tvær sexdeimatölur í flýtingum notar `hex_digit` til að lesa eitt tákn; bæði stór og litlir stafir eru leyfðir.
