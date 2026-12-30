# ec_simd

Objektorientētas glabāšanas sistēmas tipa Reed–Solomon izdzēšanas kodi. Rakstīšanas laikā saglabā sākotnējos datu fragmentus un ģenerē paritātes fragmentus. Ja lasīšanas pieprasījuma laikā disks ir nederīgs, var atjaunot tikai vajadzīgo baitu diapazonu. Fona remonts var vienā reizē aizpildīt visus trūkstošos fragmentus.

## Lietošana

Ievadiet fragmentus šādā secībā: vispirms datu fragmenti, tad paritātes fragmenti. Piemērā datu fragments `b` un paritātes fragments `q` nav pieejami.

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

  // Samazinātas pakāpes lasīšana atjauno tikai pieprasīto diapazonu un izlaiž trūkstošos paritātes fragmentus.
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

  // Fona remonts aizpilda abus fragmentus.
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

## Rakstīšana un lasīšana

- `Codec::new(k, p)` norāda datu fragmentu un paritātes fragmentu skaitu; abi ir pozitīvi skaitļi, un to summa nedrīkst pārsniegt 255. Eksemplāru var atkārtoti izmantot dažādās joslās.
- `encode` pieprasa, lai visi fragmenti būtu vienāda garuma. Ja beigās nepietiek veselas joslas, izsaukējs pats piepilda un reģistrē sākotnējo garumu.
- `reconstruct_data` tiek izmantots samazinātas pakāpes lasīšanai. Visiem pieejamajiem fragmentiem un mērķa buferim jāaptver tas pats diapazons fragmenta iekšienē. Neizlasītos vai paritātes pārbaudē neizturējušos fragmentus atzīmējiet kā `false`. Trūkstošus fragmentus, kurus nav nepieciešams atjaunot, ievadiet kā tukšu šķēlumu; paritātes fragmentus atstājiet nemainītus.
- `reconstruct` tiek izmantots remontam; visiem trūkstošajiem fragmentiem jānodrošina vienāda garuma rakstāmi buferi. Ja trūkstošo fragmentu kopskaits pārsniedz `p`, abas atjaunošanas saskarnes atgriež `TooManyMissing`.

Izdzēšanas kodi nespēj atpazīt bojātus fragmentus, kas kļūdaini atzīmēti kā pieejami. Lasīšanas laikā vispirms pārbaudiet fragmentu paritātes summas; diapazona lasīšanai jāaptver attiecīgā paritātes vienība.

## Glabāšanas formāts

Tiek izmantots GF(2⁸) ar primitīvo polinomu `0x11d`. Datu kolonnas `j` koordināta ir `z = p + j`, bet paritātes rindas `i` koeficients ir `z / (i XOR z)`; dalījums tiek veikts galīgajā laukā, un rindas ar kolonnas tiek numurētas no nulles.

Pirmais paritātes fragments ir visu datu fragmentu XOR rezultāts. Šis formāts nav saderīgs ar agrākajiem nenormētajiem paritātes fragmentiem. Objekta metadatos jāreģistrē kodēšanas formāts, fragmentu izkārtojums un joslas izmērs. Migrēšanas laikā paritātes fragmenti jāpārģenerē, izmantojot pilnus datus.

## Aprēķinu izmaksas

Konstrukcija, kodēšana un atjaunošana neveic nekādas kaudzes allokācijas. Vispārīgajā atjaunošanas ceļā koordinātas un svarus glabā fiksēta izmēra steka masīvā, un atjaunošanas koeficientus aprēķina tieši pēc trūkstošo fragmentu pozīcijām.

Katrs fragments apstrādā `L` baitus; trūkst `d` datu fragmentu, un tiek iegūti `r` fragmenti.

- Kodēšanas laiks ir O(k + p + kpL).
- Atjaunošanas laiks ir O(k + p + kd + krL). Ja trūkst tikai viena datu fragmenta un pirmais paritātes fragments ir pieejams, tā atjaunošanai nepieciešams tikai XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) nodrošina vektoru operācijas. Zemākā līmeņa saskarnes `mul_slice`, `mul_add_slice` un `xor_slice` apstrādā tikai tos prefiksus, kuru garums atbilst ieejas un izejas pārklāšanās garumam.
