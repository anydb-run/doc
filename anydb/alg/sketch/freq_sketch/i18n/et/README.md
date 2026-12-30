# Vooguv sageduse hindamine

`freq_sketch` hindab baasivõtmete esinemissagedust fikseeritud mäluruumis. Algvõtmeid pole vaja salvestada; toetab korduste ühekordset kirjutamist ning samas konfiguratsioonis erinevate fragmentide liitmist.

## Kasutamine

Näites arvutatakse sama toote esinemissagedus kahes fragmendis.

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

## Parameetrite valik

- `Sketch<W, D>` koosneb D reast, millest igaüks sisaldab W allkirjastamata loendurit, ning hõivab 4 × W × D baiti suurusel loendusruumi. Rea laius peab olema suurem kui üks ja kahe astme, rea arv peab olema positiivne. Kõigi ridade indeksite summa kasutab kokku maksimaalselt 64 biti; mõõtmed kontrollitakse kompilatsiooni ajal.
- `add` ja `estimate` arvutavad võtme jaoks ainult ühe hasši. Iga rida kasutab teistega mitte kattuvaid bitipiirkondi pesade valimiseks; päringul võetakse kõigi ridade väikseim loendur. Hasšipõrked võivad tulemust ülehindada. Fikseeritud rea arvu korral vähendab laiemad read tavaliselt põrkeid.
- `add_hash` ja `estimate_hash` taaskasutavad juba olemasolevat ühtlast hasšimist. Järjepidevaid järjenumbreid ei saa otse hasšina kasutada. Kõik fragmendid, päringud ja uuendused peavad kasutama sama kodeeringut, hasšialgoritmi ja seemet.
- `merge` liidab väärtusi pesade kaupa; samale võtmele omad kaalud fragmentides liidetakse. Korduv liitmine põhjustab kordusarvestust. Kui üks pesa jõuab väärtuseni `u32::MAX`, lakkab ta kasvamas ning sellest suuremat sagedust võidakse alahinnata. `total` kogub eraldi kaalude kogusumma ja lakkab kasvamas väärtusel `u64::MAX`.

Uuendamine ja päring külastavad igaüks D pessa; liitmine käib läbi kogu loendustabeli.

## Salvestamine ja taastamine

`write` lisab baitpuhvrisse kaalude kogusumma, loenduri laiuse ja rühmaarvu. Iga kaheksa pessa kohta märgitakse ühe baidiga nullist erinevad positsioonid ning kirjutatakse ainult nullist erinevad väärtused; kogu tabel kodeeritakse väikese lõpuga, valides suurima väärtuse põhjal ühe kuni nelja baiti.

`read` loeb täieliku hetktõmmise ning kontrollib selle pikkust ja iga rea kaalu. Loendurite küllastumise järel võib ridade summa olla väiksem kui kaalude kogusumma. Kutsuja vastutab hetktõmmise piiride salvestamise eest ning peab säilitama sama rea arvu, rea laiuse, võtmete kodeeringu ja hasšialgoritmi. Pärast taastamist saab uuendamist ja liitmist jätkata.
