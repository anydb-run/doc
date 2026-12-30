# ec_simd

Objektingo saugojimo sisteminis Reed–Solmono klaidų taisymo kodas. Rašant išlaikomi pirminiai duomenų segmentai, sukuriami kontroliniai segmentai. Kai skaitymo užklausoje aptinkamas atjungtas diskas, galima atkurti tik reikiamą baitų diapazoną. Foninis taisymas vienu veiksmu papildo visus trūkstamus segmentus.

## Naudojimas

Segmentai perduodami duomenų segmentų pirmiausia, kontrolinių po to tvarka. Pavyzdžiame duomenų segmentas `b` ir kontrolinis segmentas `q` negalimi.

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

  // Degraduotas skaitymas atkuria tik prašomą diapazoną, praleidžia trūkstamus kontrolinius segmentus.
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

  // Foninis taisymas papildo du trūkstamus segmentus.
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

## Rašymas ir skaitymas

- `Codec::new(k, p)` nurodo duomenų segmentų ir kontrolinių segmentų skaičius; abu turi būti teigiami skaičiai, o jų suma negali viršyti 255. Pavyzdį galima daug kartų naudoti skirtingose juostose.
- `encode` reikalauja, kad visi segmentai būtų to paties ilgio. Kai pabaigoje lieka nepilna juosta, šaukiantis užpildo laisvą vietą ir įrašo pirminį ilgį.
- `reconstruct_data` skirtas degraduotam skaitymui. Visi galimi segmentai ir tikslinis buferis turi dengti tą patį segmentų vidinį diapazoną. Segmentams, kurių nepavyko perskaityti arba kurių patikra nepavyko, žymima `false`. Trūkstamiems segmentams, kurių atkurti nereikia, perduodama tuščia sekcija; kontroliniai segmentai lieka nepakitę.
- `reconstruct` skirtas taisymui: visiems trūkstamiems segmentams turi būti pateikti to paties ilgio rašomi buferiai. Kai trūkstamų segmentų skaičius viršija `p`, abi atkūrimo sąsajos grąžina `TooManyMissing`.

Ištrynimo kodas negali atpažinti sugadintų fragmentų, klaidingai pažymėtų kaip tinkami. Skaitymo metu pirmiausia tikrinama fragmentų kontrolinė suma; intervaliniam skaitymui reikia apimti atitinkamą tikrinimo vienetą.

## Saugojimo formatas

Naudojamas GF(2⁸), primityvusis daugianaris yra `0x11d`. Duomenų stulpelio `j` koordinatė yra `z = p + j`, patikros eilutės `i` koeficientas yra `z / (i XOR z)`; dalyba atliekama baigtiniame lauke, eilutės ir stulpeliai numeruojami nuo nulio.

Pirmasis patikros fragmentas yra visų duomenų fragmentų XOR. Šis formatas nesuderinamas su nenormalizuotais senaisiais patikros fragmentais. Objekto metaduomenyse turi būti įrašytas kodavimo formatas, fragmentų išdėstymas ir juostos dydis. Migracijos metu patikros fragmentus reikia iš naujo sugeneruoti naudojant visus duomenis.

## Skaičiavimo sąnaudos

Konstravimas, kodavimas ir atkūrimas nevykdo krūvos alokacijų. Bendrasis atkūrimo kelias naudoja fiksuoto dydžio steko masyvą koordinatėms ir svoriams saugoti, o atkūrimo koeficientus apskaičiuoja tiesiogiai pagal trūkstamų fragmentų pozicijas.

Vienam fragmentui apdorojama `L` baitų; trūksta `d` duomenų fragmentų; išvedama `r` fragmentų.

- Kodavimo laikas O(k + p + kpL).
- Atkūrimo laikas O(k + p + kd + krL). Kai trūksta tik vieno duomenų fragmento ir pirmasis patikros fragmentas yra prieinamas, šiam fragmentui atkurti pakanka XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) teikia vektorines operacijas. Žemo lygio sąsajos `mul_slice`, `mul_add_slice` ir `xor_slice` apdoroja tik prefiksą, neviršijantį įvesties ir išvesties persidengimo ilgio.
