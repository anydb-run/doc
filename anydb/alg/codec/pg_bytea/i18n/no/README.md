# Tekst-koding/dekoding av binære felter

Lese hex-tekst og eldre escape-tekst for binære felter i PostgreSQL. Vanlig inndata låner den opprinnelige slice-en direkte, mens escape-inndata gjenbruker kallerens buffer. Ved sending av binære protokollverdier kan de opprinnelige byttene sendes direkte.

## Bruk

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

`write` legger til hex-tekst i lav skrift med `\x`-prefiks i en eksisterende buffer. `encode` returnerer en ny streng. Når prefiks ikke trengs, kan man bruke `write_hex` eller `encode_hex`. Bruk `append_hex` når du legger til tall uten prefiks i en eksisterende streng.

`decode` godtar `\x`- eller `\X`-prefiks, krever at hver byte svarer til to sammenhengende hex-sifre, og hopper ikke over hvite rom. Uten prefiks betyr to omvendte skråstreker én omvendt skråstrek, og tre-sifrede oktale escape-sekvenser må ligge mellom `\000` og `\377`. Ved feil ryddes midlertidig innhold, men kapasiteten beholdes.

Bruk `decode_owned` når resultatet skal eies uavhengig. Bruk `decode_hex` for å håndtere hex-tall uten prefiks alene. Matriser og importerte filer kan allerede ha behyttet ytre escape, så kalleren bør først bestemme hvilket kodingslag feltet befinner seg i.

Ved å skrive ut hex-tekst uten prefiks til fil eller terminal, koder `write_hex_to` i partier på staden, og skriver inntil 512 bytes pr. part. Ved skrivefeil returneres det umiddelbart. Når parsing tillater kun én- eller to-sifrede hex-sifre som escape, les et enkelt tegn med `hex_digit`, store eller små bokstaver tillatt.
