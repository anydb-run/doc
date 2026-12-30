# Strømfrekvensestimering

`freq_sketch` estimerer antall forekomster av bytenøkler ved hjelp av et fast plassforbruk. Den trenger ikke lagre originalnøklene, støtter skriving av gjentatte forekomster i én operasjon og kan slå sammen ulike fragmenter med samme konfigurasjon.

## Bruk

Eksempellet teller antall forekomster av samme produkt i to fragmenter.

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

## Valg av parametere

- `Sketch<W, D>` består av D rader med W usignerte tellere i hver rad og bruker 4 × W × D byte til tellingsrom. Radbredden må være en potens av to som er større enn én, og antall rader må være positivt. Summen av alle radindeks kan maksimalt bruke 64 bit, og dimensjonen kontrolleres ved kompilering.
- `add` og `estimate` beregner bare én hashverdi for nøkkelen. Hver rad bruker et ikke-overlappende bitområde for å velge posisjon, og forespørselen returnerer den minste tellerverdien blant alle radene. Hashkollisjoner kan gi for høyt resultat. Ved fast antall rader reduserer større radbredde vanligvis kollisjonene.
- `add_hash` og `estimate_hash` gjenbruker en eksisterende uniform hashfunksjon. Sekvensielle nummer kan ikke brukes direkte som hashverdier. Alle fragmenter, forespørsler og oppdateringer må bruke samme kodning, hashalgoritme og frø.
- `merge` summerer per posisjon, slik at vektene for samme nøkkel i fragmentene legges sammen. Gjentatt sammenslåing fører til dobbelttelling. Når en enkelt posisjon når `u32::MAX`, slutter den å øke, og frekvenser over denne verdien kan bli undervurdert. `total` akkumulerer totalvekten uavhengig og slutter å øke når den når `u64::MAX`.

Oppdateringer og forespørsler besøker hver D posisjoner, mens sammenslåing går gjennom hele tellebordet.

## Lagring og gjenoppretting

`write` legger totalvekt, tellerbredde og antall grupper til en bytebuffer. Hver åttende posisjon markeres med én byte som angir ikke-null-posisjonene. Bare ikke-null-verdier skrives, og hele bordet kodes i little-endian med ett til fire byte avhengig av størrelsesordenen til maksimumsverdien.

`read` leser et komplett øyeblikksbilde og verifiserer lengden og vekten i hver rad. Når tellingen mettes, kan radsummen bli lavere enn totalvekten. Anropende kode må registrere grensene mellom øyeblikksbildene og sørge for at antall rader, radbredde, nøkkelkodning og hashalgoritme forblir uendret. Etter gjenoppretting kan oppdateringer og sammenslåinger fortsette.
