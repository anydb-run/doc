# Stroomfrekwensieskatting

`freq_sketch` skat die voorkomsfrekwensie van bytesleutels met 'n vaste hoeveelheid geheue. Die oorspronklike sleutels hoef nie gestoor te word nie; dit ondersteun die eenmalige invoer van herhalingsgetalle en kan ook verskillende skyfies onder dieselfde konfigurasie saamvoeg.

## Gebruik

Die voorbeeld bereken die voorkomsgetal van dieselfde artikel in twee skyfies.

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

## Parameterkeuse

- `Sketch<W, D>` bestaan uit D rye, waar elke ry W ongetekende tellers bevat, en beslaan 4 × W × D grepe se tellingsruimte. Die rybreedte moet 'n potens van twee groter as een wees; die aantal rye moet positief wees. Die indeks van alle rye saam gebruik hoogstens 64 bitte; die afmetings word by kompilasietyd gecontroleer.
- `add` en `estimate` bereken slegs een hash per sleutel. Elke ry gebruik nie-oorvleënde bitsegmente om 'n gleuf te kies; die opvraag neem die kleinste telling oor alle rye. Hashbotsings kan die resultaat te hoog laat uitkom. By 'n vaste aantal rye verlaag 'n groter rybreedte gewoonlik die botsingstempo.
- `add_hash` en `estimate_hash` hergebruik 'n bestaande uniforme hash. Aaneenlopende nommers kan nie direk as hashes gebruik word nie. Alle skyfies, opvraagings en opdaterings moet dieselfde kodering, hashalgoritme en saad gebruik.
- `merge` telf per gleuf op; die gewigte van dieselfde sleutel in verskillende skyfies word bymekaar opgetel. Herhalende samesmeltings lei tot dubbele telling. Nadat 'n enkele gleuf `u32::MAX` bereik het, hou dit op met toename, en frekwensies wat hierdie waarde oorskry, kan onderskat word. `total` tel die totale gewig onafhanklik by; nadat dit `u64::MAX` bereik het, hou dit ook op met toename.

Opdaterings en opvraagings besoek elk D gleuwe; samesmelting loop die hele tellingstabel deur.

## Bewaring en herstel

`write` voeg die totale gewig, telbreedte en groepstelling by 'n grepebuffer. Elke agt gleuwe word met een greep gemerk om nie-nulposisies aan te dui; slegs nie-nulwaardes word geskryf, en die hele tabel word met klein-einde-kodering van een tot vier grepe gekodeer, afhangend van die maksimumwaarde.

`read` lees 'n volledige oomblikbeeld en verifieer die lengte sowel as die gewig van elke ry. Nadat tellings versadig is, kan die som van die rye laer as die totale gewig wees. Die aanroeper is verantwoordelik om die oomblikbeeldgrense aan te teken en die aantal rye, rybreedte, sleutelkodering en hashalgoritme konsekwent te hou. Na herstel kan opdaterings en samesmeltings voortgesit word.
