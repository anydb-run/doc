# Tekstkoding og -dekoding av binære felt

Les seksartalsbaserte tekstre og eldre unngangstekst for binære felt i PostgreSQL. Vanleg inndata låner rett ut frå opphavssnittet, medan unngangsinndata gjenbrukar kallarotas puffar. Når ein sender verdiar i binærprotokoll kan dei originale bytjene sendast direkte.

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

`write` legg til småskriftlege seksartalsbaserte tekste med `\x`-prefiks til ein eksisterande puffar. `encode` gjev attende ein ny streng. Trengst det ikkje prefiks, kan ein bruke `write_hex` eller `encode_hex`. For å leggje tal utan prefiks til ein eksisterande streng, bruk `append_hex`.

`decode` godtek `\x` eller `\X`-prefiks, og krev at kvar byte svarar til to samanhengjande seksartalsbaserte siffer utan å hoplei over blankstakar. Utan prefiks betyr to skråstrengar éin skråstreng, og tresifra oktal unngang må ligge mellom `\000` og `\377`. Ved feil vert det midlertidige innhaldet fjerna og kapasiteten bevart.

Bruk `decode_owned` når ein treng å halde resultatet for seg sjålv. `decode_hex` er for å handtere seksartalsbaserte siffer utan prefiks. Listar og importerte filar kan allereie ha behandla ytre unngang, så kallarotas bør først fastsette kva kodingsnivå feltet ligg på.

Ved utskrift av seksartalsbaserte tekste utan prefiks til fil eller terminal, koder `write_hex_to` i partar på hopen, med inntil 512 byte per skrift. Feil ved skrift gjev umiddelbar attendesending. Når ein tolkar unngang der berre eitt eller to seksartalsbaserte siffer er tillaten, bruk `hex_digit` for å lese éin karakter, versal eller småskrift.
