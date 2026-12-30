# Kodning och avkodning av text för binära fält

Läs hexadecimal text och äldre textformat med eskapement för binära fält i PostgreSQL. Normal indata lånar direkt den ursprungliga slice:n, medan eskapad indata återanvänder anroparens buffert. När du skickar binära protokollvärden kan de ursprungliga bytarna skickas direkt.

## Användning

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

`write` lägger till hexadecimal text i gemener med ett `\x`-prefix till en befintlig buffert. `encode` returnerar en ny sträng. Använd `write_hex` eller `encode_hex` om inget prefix behövs. Använd `append_hex` för att lägga till siffror utan prefix till en befintlig sträng.

`decode` accepterar prefixet `\x` eller `\X`, kräver att varje byte motsvaras av två på varandra följande hexadecimala siffror, och hoppar inte över mellanslag. Utan prefix betyder dubbel backslash en ensam backslash, och tresiffriga oktala eskapement får enbart vara mellan `\000` och `\377`. Vid ett fel raderas det tillfälliga innehållet medan buffertens kapacitet bevaras.

Använd `decode_owned` när resultatet ska hanteras oberoende. Använd `decode_hex` för att separat hantera hexadecimala siffror utan prefix. Array och importerade filer kan redan ha behandlat ytterligare eskapement, varför anroparen först bör fastställa vilken kodningsnivå fältet tillhör.

När du skriver ut hexadecimal text utan prefix till en fil eller terminal kodar `write_hex_to` i partier på stacken, skriver högst 512 byte åt gången och returnerar omedelbart vid skrivefel. När du parsar eskapement som endast tillåter en eller två hexadecimala siffror, läser du enskilda tecken med `hex_digit`, vilket accepterar både stora och små bokstäver.
