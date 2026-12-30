# myers_dist

Palaiko `no_std` Myers bitų lygiagraus redagavimo atstumo ir Ukkonen juostinio svertinio Levenshtein atstumo biblioteką su įmontuotu bendrų priešdėlių ir priesagų nuėmimu, pagrįstu [fearless_simd](https://crates.io/crates/fearless_simd).

Vienetinės kainos atveju naudojamas Myers bitų lygiagretus kelias, neneigiamų pasirinktinių svorių ir slenksčio apkarpymo atveju – Ukkonen asimetrinis juostinis dinaminis programavimas; semantika atitinka PostgreSQL `levenshtein` ir `levenshtein_less_equal`.

## Našumo vertinimas

Vertinimo aplinka – Apple M2 Max; matuota naudojant `bench` konfigūracijos profilį (įjungus visišką optimizavimą susiejimo metu); visų kelių patikros kontroliniai kodai sutampa.

- ASCII ilgis 16: Myers 63.12 ns, skaliarinis dinaminis programavimas 250.68 ns (pagreitėjimas 3.97 karto)
- ASCII ilgis 64: Myers 277.41 ns, skaliarinis dinaminis programavimas 3581.13 ns (pagreitėjimas 12.91 karto)
- ASCII ilgis 128: Myers 857.79 ns, skaliarinis dinaminis programavimas 18604.90 ns (pagreitėjimas 21.69 karto)
- ASCII ilgis 255: Myers 2176.60 ns, skaliarinis dinaminis programavimas 69448.55 ns (pagreitėjimas 31.91 karto)
- Unicode ilgis 16: simbolių pjūvis 80,02 ns, eilutė 122,71 ns, skaliarinis dinaminis programavimas 337,07 ns (pagreitinta 4,21 karto)
- Unicode ilgis 64: simbolių pjūvis 369,12 ns, eilutė 650,58 ns, skaliarinis dinaminis programavimas 4393,22 ns (pagreitinta 11,90 karto)
- Unicode ilgis 128: simbolių pjūvis 1620,96 ns, eilutė 1163,87 ns, skaliarinis dinaminis programavimas 18795,30 ns (pagreitinta 11,60 karto)
- Unicode ilgis 255: simbolių pjūvis 3309,11 ns, eilutė 4949,59 ns, skaliarinis dinaminis programavimas 72872,69 ns (pagreitinta 22,02 karto)
- Bendras priešdėlis 256 baitai (nesutapimas 240 pozicijoje): vektorinis kelias 6,69 ns, skaliarinis kelias 95,93 ns (pagreitinta 14,33 karto)

## Savybės

- Bendras priešdėlis ir bendras priesaga pirmiausia nuvalomi naudojant SIMD, UTF-8 eilutės sutraukiamos iki simbolių ribų, sumažinant pagrindinės skaičiavimo dalies ilgį
- Vienetinė kaina apskaičiuojama Myers bitų lygiagrečiu algoritmu: trumpiems įvedimams naudojamas vieno žodžio kelias, vidutinio ilgio įvedimams – kelių žodžių blokai ant dėklo, o labai ilgiems įvedimams, kai įjungtas `alloc`, pereinama prie krūvos atminties paskirstymo
- Palaiko bet kokius neneigiamus įterpimo, trynimo ir pakeitimo svorius bei slenksčio ribojimą, apriboja juostos plotį pagal tikrąjį įstrižainės poslinkį, tinkamai apdoroja nulinę kainą ir asimetrinius svorius
- Grynai saugi Rust implementacija, nulis `unsafe`, išjungus `alloc` vis tiek veikia be alokacijos, neviršijant steko talpos

## Naudojimo demonstracija

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Vienetinės kainos baitų redagavimo atstumas (Myers bitų lygiagretusis).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD bendro priešdėlio ir bendros priesagos ilgis.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 eilutės Unicode redagavimo atstumas.
  let d_uni = try_edit_str("Kinų testavimo priešdėlis_A B C_priesaga", "Kinų testavimo priešdėlis_A D C E_priesaga").expect("galioja");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Svorinis Levenshtein atstumas, suderintas su PostgreSQL semantika.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Atmesti neigiamus svorius.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Sąsajos aprašymas

- `Cost`: neneigiamų operacijų svorių struktūra, turinti `ins`, `del`, `sub` laukus ir `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: klaidų išvardijimas, apimantis `NegativeCost`, `InputTooLong`, `Overflow`, įgyvendinantis `Display` ir `core::error::Error`
- `edit_bytes`: vienetinės kainos baitų pjūvio redagavimo atstumas (reikia įjungti `alloc` savybę)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: vienetinės kainos redagavimo atstumas, galintis grąžinti klaidą, palaiko be alokacijos `no_std` kvietimus
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: tikslus svertinis redagavimo atstumas su bet kokiais neneigiamais svoriais
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: svertinis redagavimo atstumas su slenksčio apkirpimu, grąžina `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: ilgiausio bendro baitų prefikso ir sufikso ilgio skaičiavimas naudojant vektorines instrukcijas
