# Tekstkodning og -afkodning af binære felter

Læs hexadecimal tekst og gammeldags escaped tekst fra binære felter i PostgreSQL. Ved almindelig input genbruges den oprindelige slice direkte, mens escaped input genbruger kaldende parts buffer. Ved afsendelse af værdier i den binære protokol kan de oprindelige bytes overføres direkte.

## Brug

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

`write` føjer lowercase hexadecimal tekst med `\x`-præfiks til en eksisterende buffer. `encode` returnerer en ny streng. Hvis der ikke kræves noget præfiks, kan `write_hex` eller `encode_hex` bruges. Brug `append_hex` til at føje tal uden præfiks til en eksisterende streng.

`decode` accepterer `\x`- eller `\X`-præfiks og kræver, at hver byte svarer til to sammenhængende hexadecimalcifre, uden at der springes over mellemrum. Uden præfiks betyder to backslashes ét backslash, og tre octale escape-sekvenser må kun ligge mellem `\000` og `\377`. Ved fejl tømmes det midlertidige indhold, mens kapaciteten bevares.

Brug `decode_owned`, hvis resultatet skal holdes separat. Brug `decode_hex` til alene at behandle hexadecimaltal uden præfiks. Tabeller og importerede filer kan allerede have behandlet det ydre escaping, så den kaldende part bør først fastslå, hvilket kodningsniveau feltet befinder sig på.

Når hexadecimal tekst uden præfiks skal skrives til en fil eller terminal, koder `write_hex_to` dataene i partier på stakken og skriver højst 512 bytes ad gangen. Hvis skrivningen fejler, returneres der øjeblikkeligt. Når parsing kun tillader escape-sekvenser med ét eller to hexadecimalcifre, bruges `hex_digit` til at læse ét tegn ad gangen; både store og små bogstaver er tilladt.
