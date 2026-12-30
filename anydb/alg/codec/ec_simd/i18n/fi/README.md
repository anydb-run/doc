# ec_simd

Systemaattinen Reed–Solomon -virheenkorjauskoodi objektitallennukseen. Kirjoitettaessa alkuperäiset datafragmentit säilytetään ja luodaan tarkistusfragmentteja. Kun levy on poissa käytöstä lukuhaun yhteydessä, voidaan palauttaa vain vaadittu tavualue. Taustakorjaus voi täydentää kaikki puuttuvat fragmentit yhdellä kertaa.

## Käyttö

Fragmentit välitetään järjestyksessä, jossa datafragmentit ovat edessä ja tarkistusfragmentit perässä. Esimerkissä datafragmentti `b` ja tarkistusfragmentti `q` eivät ole käytettävissä.

```rust
use ec_simd::{Codec, Result};

fn main() -> Result<()> {
  let codec = Codec::new(3, 2)?;
  let mut a = [0x11; 4096];
  let b = [0x22; 4096];
  let mut c = [0x44; 4096];
  let mut p = [0; 4096];
  let mut q = [0; 4096];
  codec.encode(&[&a, &b, &c], &mut [&mut p, &mut q])?;

  // Alennettu luku palauttaa vain pyydetyn alueen ja ohittaa puuttuvat tarkistusfragmentit.
  let mut out = [0; 512];
  let present = [true, false, true, true, false];
  codec.reconstruct_data(
    &mut [
      &mut a[512..1024],
      &mut out,
      &mut c[512..1024],
      &mut p[512..1024],
      &mut [],
    ],
    &present,
  )?;
  assert_eq!(out, b[512..1024]);

  // Taustakorjaus täydentää molemmat fragmentit.
  let mut data = [0; 4096];
  let mut parity = [0; 4096];
  codec.reconstruct(
    &mut [&mut a, &mut data, &mut c, &mut p, &mut parity],
    &present,
  )?;
  assert_eq!(data, b);
  assert_eq!(parity, q);
  Ok(())
}
```

## Kirjoittaminen ja lukeminen

- `Codec::new(k, p)` määrittää datafragmenttien ja tarkistusfragmenttien määrät. Molempien on oltava positiivisia, ja niiden summan on oltava enintään 255. Instanssia voidaan käyttää useiden raidojen yli.
- `encode` edellyttää, että kaikki fragmentit ovat samanpituisia. Jos lopussa on vajaat raidat, soveltajan on täydennettävä ne ja kirjattava alkuperäinen pituus.
- `reconstruct_data` käytetään alennettuun lukuun. Kaikkien käytettävissä olevien fragmenttien ja kohdebuffereiden on katettava fragmentin sisällä sama alue. Lukuamattomat tai tarkistuksessa epäonnistuneet fragmentit merkitään arvolla `false`. Puuttuvista fragmenteista, joita ei tarvitse palauttaa, välitetään tyhjä viipale; tarkistusfragmentteja ei muuteta.
- `reconstruct` käytetään korjaukseen. Kaikille puuttuville fragmenteille on annettava samanpituiset kirjoitettavat buffereet. Jos puuttuvien fragmenttien määrä ylittää `p`, molemmat palautusrajapinnat palauttavat virheen `TooManyMissing`.

Virheenkorjauskoodi ei pysty tunnistamaan vahingossa käytettävissä oleviksi merkittyjä viallisia fragmentteja. Lukemisen yhteydessä fragmenttien tarkistussummat tarkistetaan ensin, ja alueen lukemisen on katettava vastaavat tarkistusyksiköt.

## Tallennusmuoto

Käytetään GF(2⁸):aa, ja alkuperäinen polynomi on `0x11d`. Datakolon `j` koordinaatti on `z = p + j`, tarkistusrivin `i` kerroin on `z / (i XOR z)`. Jakolasku suoritetaan äärellisessä algeessa, ja rivit sekä sarakkeet alkavat nollasta.

Ensimmäinen tarkistusfragmentti on kaikkien datafragmenttien XOR-tulos. Tämä muoto ei ole yhteensopiva normalisoimattomien vanhojen tarkistusfragmenttien kanssa. Kohteen metatietoihin tulee kirjata koodausmuoto, fragmenttien sijoittelu ja raidankoko. Siirrossa tarkistusfragmentit on luotava uudelleen täydellisistä datasta.

## Laskentakustannukset

Rakennuksessa, koodauksessa ja palautuksessa ei tehdä kasanalloitusta. Yleinen palautuspolku tallentaa koordinaatit ja painot kiinteäkokoiseen pino-taulukkoon ja laskee palautuskerroin suoraan puuttuvien fragmenttien sijaintien perusteella.

Jokainen fragmentti käsittelee `L` tavua, datafragmentteja puuttuu `d` kappaletta, ja tuloksena on `r` fragmenttia.

- Koodaukseen kuluu aikaa O(k + p + kpL).
- Palautukseen kuluu aikaa O(k + p + kd + krL). Kun vain yksi datafragmentti puuttuu ja ensimmäinen tarkistusfragmentti on käytettävissä, kyseisen fragmentin palauttamiseen riittää XOR-lasku.
- [fearless_simd](https://crates.io/crates/fearless_simd) tarjoaa vektorilaskentaa. Alustason rajapinnat `mul_slice`, `mul_add_slice` ja `xor_slice` käsittelevät vain etuliitteen, jonka pituus on sisään- ja ulostulon päällekkäisyys.
