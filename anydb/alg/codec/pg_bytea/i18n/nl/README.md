# Tekstcodering en -decodering voor binaire velden

Lees de hexadecimale tekst en de verouderde escape-tekst van binaire velden in PostgreSQL. Voor gewone invoer wordt de oorspronkelijke slice direct overgenomen; voor invoer met escapes wordt de buffer van de aanroeper hergebruikt. Bij het verzenden van binaire protocolwaarden kunnen de oorspronkelijke bytes rechtstreeks worden doorgegeven.

## Gebruik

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

`write` voegt kleine-hexadecimale tekst met een `\x`-prefix toe aan een bestaande buffer. `encode` geeft een nieuwe string terug. Als er geen prefix nodig is, kunnen `write_hex` of `encode_hex` worden gebruikt. Gebruik `append_hex` om getallen zonder prefix aan een bestaande string toe te voegen.

`decode` accepteert een `\x`- of `\X`-prefix en vereist dat elke byte wordt vertegenwoordigd door twee opeenvolgende hexadecimale cijfers; witruimte wordt niet overgeslagen. Zonder prefix duidt een dubbele backslash op een enkele backslash, en drie-octale escapes mogen alleen tussen `\000` en `\377` liggen. Bij een fout wordt de tijdelijke inhoud gewist, maar blijft de capaciteit behouden.

Gebruik `decode_owned` als het resultaat onafhankelijk moet worden beheerd. Gebruik `decode_hex` voor het afzonderlijk verwerken van hexadecimale getallen zonder prefix. Arrays en geïmporteerde bestanden kunnen de externe escaping al hebben verwerkt; de aanroeper moet eerst bepalen op welk coderingsniveau het veld zich bevindt.

Wanneer hexadecimale tekst zonder prefix naar een bestand of terminal wordt geschreven, codeert `write_hex_to` deze in batches op de stack, waarbij telkens maximaal 512 bytes worden geschreven. Bij een schrijffout wordt onmiddellijk een fout geretourneerd. Als bij het parsen alleen escapes met één of twee hexadecimale cijfers zijn toegestaan, gebruik dan `hex_digit` om één teken te lezen; hoofdlettergevoeligheid is niet van belang.
