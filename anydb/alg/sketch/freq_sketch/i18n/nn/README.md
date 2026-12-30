# Strøymessig frekvensestimering

`freq_sketch` nyttar fast plass til å estimere kor ofte byte-nøklar førekjem. Treng ikkje lagre opphavlege nøklar, støttar å skrive inn frekvensar i éin passering, og kan òg slå saman ulike fragment med same konfigurasjon.

## Bruk

Dømet tel kor ofte same vare førekjem i to fragment.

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

## Val av parametrar

- `Sketch<W, D>` består av D rekker med W teiknlause teljarar kvar og tek opp 4 × W × D byte med teljeplass. Rekkebreidda må vere ein potens av to som er større enn éin, og talet på rekker må vere positivt. Summen av alle rekkedeksar kan maksimalt bruke 64 bitar, og storleiken blir kontrollert ved kompilering.
- `add` og `estimate` reknar berre eitt hashverdi for kvar nøkkel. Kvar rad nyttar ikkje-overlappande bitsegment for å velje luke, og ved oppslag blir den minste teljaren frå alle radene teken. Hashkollisjonar kan gje eit for høgt resultat. Når talet på rekker er fast, reduserer ei større rekkebreidd vanlegvis kollisjonane.
- `add_hash` og `estimate_hash` nyttar ein eksisterande uniform hash. Kontinuerleg nummerering kan ikkje brukast direkte som hash. Alle fragment, oppslag og oppdateringar må bruke same kodering, hashalgoritme og frø.
- `merge` summerer etter luke, og vekta til same nøkkel i fragmenta blir lagd saman. Gjenteken samanslåing fører til dobbeltteljing. Når ei luke når `u32::MAX`, sluttar ho å vekse, og frekvensar over denne verdien kan bli undervurderte. `total` summerer den samla vekta uavhengig og sluttar å vekse når han når `u64::MAX`.

Oppdatering og oppslag besøker D luke kvar, medan samanslåing går gjennom heile teljartabellen.

## Lagring og gjenoppretting

`write` legg den samla vekta, teljarbreidda og gruppetalet til bytebufferten. Kvar åttande luke blir markert med ein byte som viser kvar ikkje-nullverdane ligg, og berre ikkje-nullverdane blir skrivne. Heile tabellen blir kodet i liten-endian med éin til fire byte, avhengig av den største verdien.

`read` les eit fullstendig øyeblikksbilete og verifiserer lengda og vekta i kvar rad. Når teljarane er metta, kan radsummen vere lågare enn den samla vekta. Kallaren må registrere grensene mellom øyeblikksbileta og halde talet på rekker, rekkebreidda, nøkkolkoderinga og hashalgoritmen uendra. Etter gjenoppretting kan ein framleis oppdatere og slå saman.
