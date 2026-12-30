# Voolav unikaalne loendur

`sampled_ndv` võtab vastu ühtlaselt jaotatud 64-bitiseid hashisid ja säilitab proove kuni mahu piirini. Sobib shardide kaupa külastajate, indeksiavainide või sündmustüüpide loendamiseks.

## Kasutamine

Kahel shardil on osa ühiseid avaini. Pärast ühendamist arvestatakse iga hashi ainult üks kord.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Täpsus ja ühendamine

Kuni maht esmakordselt ületatakse, on tulemus võrdne erinevate hashide arvuga. Hashi kokkupõrge ühendab erinevaid avaine. Piiriületamise järel tõstetakse samm-sammult nõudeid madalate järjestikuste nullide kohta; baasi hinnatakse, korrutades säilitatud arvu proovitusmäära pöördväärtusega. Kui maht on väga väike, võib proov olla tühi ja tulemus null. Ärge sisestage otse järjestikku kasvavaid numbreid.

Kõik shardid kasutavad sama mahu, avainide kodeerimist, hashi algoritmi ja seemet. `merge` valib rangemad proovitus tingimused ja seejärel eemaldab duplikaadid. Sama proovi korduv ühendamine ei kahekordista loendit.

Kasuta `mask()` ja `sample()` oleku salvestamiseks; iteratsiooni järjekord ei ole fikseeritud. `Sketch::restore` lükkab tagasi mittepidevad madala bitti maskid, dubleeruvad hashid, proovitus tingimusi mitte täitvad hashid ning mahust ületavad hetkepildid. Kutsuja vastutab algoritmi, seeme ja mahu kajastamise eest.
