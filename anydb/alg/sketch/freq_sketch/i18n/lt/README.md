# Srautinis dažnio įvertinimas

`freq_sketch` naudojant fiksuotą atminties kiekį įvertina baitų raktų pasirodymų skaičių. Originalių raktų išsaugoti nereikia; galima vienu įrašymu nurodyti pasikartojimų skaičių ir sujungti skirtingus fragmentus, naudojančius tą pačią konfigūraciją.

## Naudojimas

Pavyzdyje dviejuose fragmentuose apskaičiuojamas to paties prekės pasirodymų skaičius.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Parametrų parinkimas

- `Sketch<W, D>` sudaro D eilučių, o kiekvienoje eilutėje – W neneigiamų skaitiklių, todėl skaičiavimo erdvė užima 4 × W × D baitų. Eilutės plotis turi būti dviems sveikajam laipsniui lygus ir didesnis už vienetą, o eilučių skaičius – teigiamas. Visų eilučių indeksų bendras dydis negali viršyti 64 bitų; matmenys tikrinami kompiliacijos metu.
- `add` ir `estimate` raktui apskaičiuoja tik vieną maišos reikšmę. Kiekvienoje eilutėje skiltims parinkti naudojami nesikertantys bitų segmentai, o atliekant užklausą parenkamas mažiausias visų eilučių skaičius. Maišos konfliktai gali rezultatą padidinti. Esant fiksuotam eilučių skaičiui, didesnis eilutės plotis paprastai sumažina konfliktų skaičių.
- `add_hash` ir `estimate_hash` naudoja jau turimą tolygiąją maišos reikšmę. Nuosekliai numeruojami reikalavimai negalima tiesiogiai naudoti kaip maišos reikšmės. Visuose fragmentuose, užklausose ir atnaujinimuose turi būti naudojamas tas pats kodavimas, maišos algoritmas ir sėkla.
- `merge` skaičius sumuoja pagal skiltis, todėl to paties rakto svoriai skirtinguose fragmentuose susumuojami. Pakartotinis sujungimas lemia pakartotinį skaičiavimą. Kai skilties reikšmė pasiekia `u32::MAX`, ji nustoja didėti, todėl dažniai, viršijantys šią reikšmę, gali būti neįvertinti. `total` atskirai kaupia bendrą svorį ir, pasiekęs `u64::MAX`, nustoja didėti.

Atnaujinant ir atliekant užklausą apsilankoma D skiltyse, o sujungiant peržiūrimas visas skaičiavimo lentelės turinys.

## Išsaugojimas ir atkūrimas

`write` į baitų buferį įrašo bendrą svorį, skaičiavimo plotį ir grupių skaičių. Kiekvienos aštuonių skiltų grupės nenulinės pozicijos pažymimos vienu baitu; įrašomos tik nenulinės reikšmės, o visa lentelė koduojama mažojo pabaigos formatu, naudojant nuo vieno iki keturių baitų, priklausomai nuo didžiausios reikšmės.

`read` nuskaito visą momentinę nuotrauką ir patikrina jos ilgį bei kiekvienos eilutės svorį. Skaičiams prisotinusioms, eilučių suma gali būti mažesnė už bendrą svorį. Kviečiantysis kodas privalo fiksuoti momentinių nuotraukų ribas ir užtikrinti, kad eilučių skaičius, eilučių plotis, raktų kodavimas bei maišos algoritmas išliktų vienodi. Atkūrus duomenis, atnaujinimus ir sujungimus galima tęsti.
