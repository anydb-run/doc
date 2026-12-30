# Frequentieschatting met stromende data

`freq_sketch` schat met een vaste hoeveelheid geheugen hoe vaak byte-keys voorkomen. De oorspronkelijke keys hoeven niet opgeslagen te worden; het ondersteunt het eenmalig invullen van herhalingen en kan verschillende shards met dezelfde configuratie samenvoegen.

## Gebruik

Voorbeeld: tellen hoe vaak hetzelfde product in twee shards voorkomt.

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

## Parameterkeuze

- `Sketch<W, D>` bestaat uit D rijen, elk met W unsigned tellers, en beslaat 4 × W × D bytes aan telruimte. De rijbreedte moet een macht van twee zijn groter dan één; het aantal rijen moet positief zijn. De som van alle rijindices gebruikt maximaal 64 bits; de afmetingen worden op compileermoment gecontroleerd.
- `add` en `estimate` berekenen per key slechts één hash. Elke rij selecteert een slot via onderling niet-overlappende bitsegmenten; bij een opvraging wordt de laagste telling over alle rijen genomen. Hashbotsingen kunnen het resultaat te hoog maken. Bij een vast aantal rijen reduceert een grotere rijbreedte doorgaans de botsingen.
- `add_hash` en `estimate_hash` hergebruiken een bestaande uniforme hash. Opeenvolgende nummers kunnen niet rechtstreeks als hash dienen. Alle shards, opvragingen en updates moeten dezelfde codering, hashalgoritme en seed gebruiken.
- `merge` telt per slot op; gewichten van dezelfde key in verschillende shards worden bij elkaar opgeteld. Herhaaldelijk samenvoegen leidt tot dubbele tellingen. Zodra een slot `u32::MAX` bereikt, stopt het met toenemen; frequenties boven deze waarde kunnen worden onderschat. `total` telt het totale gewicht onafhankelijk op en stopt met toenemen bij `u64::MAX`.

Updates en opvragingen bezoeken elk D slots; bij het samenvoegen wordt de volledige tellertabel doorlopen.

## Opslaan en herstellen

`write` voegt aan een bytebuffer het totale gewicht, de tellerbreedte en het aantal groepen toe. Per acht slots markeert één byte de posities van niet-nulwaarden; alleen niet-nulwaarden worden geschreven. De hele tabel wordt in little-endian-codering geschreven met een breedte van één tot vier bytes, gekozen op basis van de maximale waarde.

`read` leest een volledige snapshot en verifieert de lengte en het gewicht per rij. Nadat de tellers verzadigd zijn, kan de som van de rijen lager zijn dan het totale gewicht. De aanroeper is verantwoordelijk voor het vastleggen van snapshotgrenzen en het handhaven van consistentie in aantal rijen, rijbreedte, keycodering en hashalgoritme. Na herstel kunnen updates en samenvoegingen worden voortgezet.
