# Procjena učestalosti u struji

`freq_sketch` procjenjuje broj pojavljivanja bajtovnih ključeva uz fiksni prostor. Nije potrebno spremanje izvornih ključeva; podržava jednokratno upisivanje broja ponavljanja te spajanje različitih dijelova s istom konfiguracijom.

## Upotreba

Primjer izračunava broj pojavljivanja istog proizvoda u dva dijela.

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

- `Sketch<W, D>` sastoji se od D redaka, od kojih svaki ima W bezznakovnih brojača, te zauzima 4 × W × D bajtova prostora za brojanje. Širina retka mora biti potencija broja veća od jednog, a broj redaka mora biti pozitivan. Ukupni indeksi svih redaka ne smiju premašiti 64 bita, a dimenzije se provjeravaju u vrijeme kompilacije.
- `add` i `estimate` izračunavaju hash ključa samo jednom. Svaki redak koristi zasebne, nepreklapajuće segmente bitova za odabir utora, a upit uzima najmanju vrijednost brojanja među svim redcima. Sudari hashova mogu dovesti do previsoke procjene. Pri fiksnom broju redaka povećanje širine retka obično smanjuje sudare.
- `add_hash` i `estimate_hash` ponovno koriste postojeći uniformni hash. Uzastopno numerirane vrijednosti ne mogu se izravno upotrebljavati kao hash. Svi dijelovi, upiti i ažuriranja moraju koristiti isto kodiranje, algoritam hasha i sjeme.
- `merge` zbraja vrijednosti po utorima, pa se težine istog ključa u različitim dijelovima zbrajaju. Višestruko spajanje dovodi do višestrukog brojanja. Kad jedan utor dosegne `u32::MAX`, prestaje rasti, pa se učestalosti veće od te vrijednosti mogu podcijeniti. `total` zasebno akumulira ukupnu težinu i prestaje rasti kad dosegne `u64::MAX`.

Ažuriranje i upit pristupaju D utora, dok spajanje prolazi cijelom tablicom brojanja.

## Spremanje i vraćanje

`write` u bajtni bufer dodaje ukupnu težinu, širinu brojanja i brojanje grupa. Svaka osmica utora koristi jedan bajt za označavanje nenultih pozicija; zapisuju se samo nenulte vrijednosti, a cijela se tablica kodira u little-endian formatu od jednog do četiri bajta, ovisno o najvećoj vrijednosti.

`read` čita potpuni snimak te provjerava njegovu duljinu i težinu svakog retka. Nakon zasićenja brojanja zbroj retaka može biti manji od ukupne težine. Pozivatelj je odgovoran za bilježenje granica snimka te održavanje dosljednosti broja retaka, širine retka, kodiranja ključeva i algoritma hasiranja. Nakon vraćanja mogu se nastaviti ažuriranja i spajanja.
