# Strujna procena učestanosti

`freq_sketch` u fiksnom prostoru procenjuje učestanost bajt ključeva. Originalni ključevi ne moraju da se čuvaju, podržan je jedнократni upis višestruke učestanosti, kao i spajanje različitih shardova pod istom konfiguracijom.

## Upotreba

U primeru se procenjuje učestanost istog artikla u dva sharda.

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

## Odabir parametara

- `Sketch<W, D>` se sastoji od D redova sa W bezznakovnih brojača po redu i zauzima 4 × W × D bajtova prostora za brojanje. Širina reda mora biti stepen dvojke veći od 1, broj redova mora biti pozitivan. Zbir svih indeksa redova koristi najviše 64 bita, dimenzije se proveravaju u fazi kompajliranja.
- `add` i `estimate` računaju heš ključa samo jednom. Svaki red koristi međusobno nepreklapajuće bitne segmente za izbor slotova, upit uzima najmanji broj brojača među redovima. Heš sudari mogu dati previsok rezultat. Pri fiksnom broju redova, povećanje širine reda obično smanjuje sudare.
- `add_hash` i `estimate_hash` ponovo koriste postojeći ravnomerni heš. Uzastopni brojevi ne mogu se direktno koristiti kao heš. Svi shardovi, upiti i ažuriranja moraju koristiti isto kodiranje, heš algoritam i seme.
- `merge` akumulira po slotovima, težine istog ključa u shardovima se sabiraju. Višekratno spajanje dovodi do višestrukog brojanja. Pojedinačni slot prestaje da raste kada dostigne `u32::MAX`, učestanost iznad te vrednosti može biti procenjena nisko. `total` nezavisno akumulira ukupnu težinu i prestaje da raste kada dostigne `u64::MAX`.

Ažuriranje i upit pristupaju po D slotova, spajanje prolazi kroz celu tabelu brojača.

## Čuvanje i oporavak

`write` dodaje u bajtni buffer ukupnu težinu, širinu brojača i grupne brojače. Na svakih osam slotova jedan bajt označava pozicije koje nisu nula, pišu se samo vrednosti različite od nule, cela tabela koristi malo-endijansko kodiranje od jednog do četiri bajta u zavisnosti od maksimalne vrednosti.

`read` učitava jedan kompletan kadar i validira dužinu i težinu po redu. Nakon zasićenja brojača, zbir po redu može biti manji od ukupne težine. Pozivač je zadužen za beleženje granica kadra i održavanje doslednosti broja redova, širine reda, kodiranja ključeva i heš algoritma. Posle oporavka mogu se nastaviti ažuriranja i spajanje.
