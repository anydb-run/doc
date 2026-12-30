# Strømbaseret frekvensskønning

`freq_sketch` skønner forekomsttællinger for byte-nøgler i et fast pladsforbrug. De originale nøgler behøver ikke at gemmes. Understøtter skrivning af gentagelsestal i ét kald og sammenføjning af forskellige fragmenter med samme konfiguration.

## Anvendelse

Eksempel på tælling af forekomster af den samme vare i to fragmenter.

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

## Parametervalg

- `Sketch<W, D>` består af D rækker med W usignerede tællere pr. række og beslagter 4 × W × D bytes. Rækkebredden skal være en potens af to større end 1, og antallet af rækker skal være positivt. Sammenlægte rækkeindekser må højst bruge 64 bit, og størrelsen kontrolleres ved kompilering.
- `add` og `estimate` beregner kun én hash pr. nøgle. Hver række bruger et ikke-overlappende bitsegment til at vælge et slot, og forespørgsler henter den mindste tælling fra alle rækker. Hashkollisioner kan medføre for høje resultater. Ved et fast antal rækker reducerer en større rækkebredde normalt antallet af kollisioner.
- `add_hash` og `estimate_hash` genbruger en eksisterende uniform hash. Sekventielle numre kan ikke bruges direkte som hashværdi. Alle fragmenter, forespørgsler og opdateringer skal bruge samme kodning, hashalgoritme og frø.
- `merge` summerer efter slot, så vægten for den samme nøgle i fragmenterne lægges sammen. Gentagen sammenføjning medfører dobbelttælling. Når et enkelt slot når `u32::MAX`, stopper det med at vokse, og forekomster over denne værdi kan blive undervurderet. `total` akkumulerer den samlede vægt uafhængigt og stopper, når den når `u64::MAX`.

Opdatering og forespørgsel tilgår hver især D slots, mens sammenføjning gennemløber hele tællertabellen.

## Gemning og genopretning

`write` føjer den samlede vægt, tællerbredden og antallet af grupper til en bytebuffer. For hver gruppe af otte slots angives de ikke-nul-positioner med én byte, og kun ikke-nul-værdier skrives. Hele tabellen kodnes med lille-endian i 1 til 4 bytes afhængigt af den største værdi.

`read` læser et komplet øjebliksbillede og verificerer længden samt vægten for hver række. Når tællere er mættede, kan rækkesummeren være lavere end den samlede vægt. Anvenderen skal registrere grænserne mellem øjebliksbillederne og sikre, at antallet af rækker, rækkebredden, nøglekodningen og hashalgoritmen forbliver konsekvente. Efter genopretning kan opdateringer og sammenføjninger fortsætte.
