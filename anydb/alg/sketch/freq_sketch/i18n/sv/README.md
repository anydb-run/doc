# Strömfrekvensuppskattning

`freq_sketch` uppskattar förekomsten av byte-nycklar i ett fixt minnesutrymme. De ursprungliga nycklarna behöver inte sparas. Det går att skriva ett repeteringsantal i ett enda anrop samt slå samman olika fragment med samma konfiguration.

## Användning

Exemplet visar hur man räknar förekomsten av samma produkt i två fragment.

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

## Parameterval

- `Sketch<W, D>` består av D rader med W osignerade räknare vardera och upptar 4 × W × D bytes räknarutrymme. Radbredden måste vara en potens av två större än ett, och antalet rader måste vara positivt. Summan av alla radindex får högst använda 64 bitar. Storleken kontrolleras vid kompileringstid.
- `add` och `estimate` beräknar hash för en nyckel endast en gång. Varje rad använder icke-överlappande bitsegment för att välja fack. Vid uppskattning tas den minsta räkningen från respektive rad. Hashkollisioner kan leda till för höga resultat. Vid ett fast antal rader minskar en ökad radbredd vanligtvis antalet kollisioner.
- `add_hash` och `estimate_hash` återanvänder en befintlig jämn hash. Sekventiella nummer kan inte användas direkt som hash. Alla fragment, frågor och uppdateringar måste använda samma kodning, hashalgoritm och startvärde.
- `merge` summerar per fack, så vikterna för samma nyckel i olika fragment adderas. Upprepad sammanslagning leder till dubbelräkning. När ett fack når `u32::MAX` slutar det att öka, och frekvenser som överstiger detta värde kan underskattas. `total` ackumulerar den totala vikten oberoende och slutar öka när den når `u64::MAX`.

Uppdateringar och frågor besöker D fack vardera, medan sammanslagning går igenom hela räkningstabellen.

## Spara och återställ

`write` lägger till den totala vikten, räknarbredden och gruppens räkning i en bytebuffert. Var åttonde fack markeras med en byte som anger positionerna för icke-nollvärden; endast icke-nollvärden skrivs. Hela tabellen kodas i little-endian med en till fyra bytes, beroende på det största värdet.

`read` läser en komplett ögonblicksbild och verifierar längden samt vikten för varje rad. När räknarna är mättade kan radsumman vara lägre än den totala vikten. Anroparen ansvarar för att registrera ögonblicksbildens gränser samt att bibehålla samma antal rader, radbredd, nyckelkodning och hashalgoritm. Efter återställning kan uppdateringar och sammanslagningar fortsätta.
