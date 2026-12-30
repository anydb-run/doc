# Bināro lauku teksta kodēšana un dekodēšana

Lasiet PostgreSQL bināro lauku heksadecimālo tekstu un vecmodīgo ekscapes tekstu. Parastu ievadē sākotnējā šķele tiek tieši izmantota, bet ekscapes ievadē tiek atkal izmantots izsaukēja buferis. Sūtot binārā protokola vērtības, var tieši pārraidīt sākotnējos baitus.

## Lietošana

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

`write` pievieno jau esošam buferim mazos burtos rakstītu heksadecimālo tekstu ar `\x` prefiksu. `encode` atgriež jaunu virkni. Ja prefikss nav nepieciešams, var izmantot `write_hex` vai `encode_hex`. Lai jau esošai virknei pievienotu skaitli bez prefiksa, izmantojiet `append_hex`.

`decode` pieņem `\x` vai `\X` prefiksu; katram baitam jāatbilst diviem secīgiem heksadecimāliem cipariem, un tukšos simbolus neizlaiž. Bez prefiksa divi atpakaļslīpumi apzīmē vienu atpakaļslīpumu, bet trīsciparu oktālās ekscapes vērtībām jābūt diapazonā no `\000` līdz `\377`. Kļūdas gadījumā pagaidu saturs tiek iztīrīts, taču bufera ietilpība tiek saglabāta.

Ja rezultāts jāglabā neatkarīgi, izmantojiet `decode_owned`. Lai atsevišķi apstrādātu heksadecimālos skaitļus bez prefiksa, izmantojiet `decode_hex`. Masīvi un importētie faili var būt jau apstrādāti ar ārējo ekscapes slāni, tāpēc izsaukējam vispirms jānosaka, kurā kodēšanas slānī atrodas lauks.

Ja failā vai terminālī tiek izvadīts heksadecimālais teksts bez prefiksa, `write_hex_to` kodē pa daļām, izmantojot steku, un vienā reizē ieraksta ne vairāk kā 512 baitus; ierakstīšanas kļūdas gadījumā funkcija nekavējoties atgriežas. Ja parsēšanai pieļaujamas tikai viena vai divu heksadecimālo ciparu ekscapes, izmantojiet `hex_digit`, lai nolasītu vienu simbolu; lielie un mazie burti ir pieļaujami.
