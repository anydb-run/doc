# Grenseskanning av postgrenser på tvers av blokker

Localiser komplette postar i ein bytestraum som er delt opp på vilkårleg vis. Skannaren held ved lag status for feltstart, sitjasjon og skifting, men lagrar ikkje inndata og allokerer ikkje minne. Han eignar seg for å lese avskild tekst blokk for blokk eller sende koderte postar linje for linje.

## Bruk

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` tek imot skiljeteikn, sitat og skiftingsteikn i denne rekkjefølgja. Berre sitat i byrjinga av eit felt opnar sitjasjon. Når sitatet og skiftingsteiknet er det same, tyder to sitat etter kvarandre eit bokstavleg sitat. Dette blir avgjort korrekt sjølv om dei to bytea høyrer til ulike datablokker. `Scanner::text` hoppar over éin byte etter skiftingsteiknet.

`feed` tek berre imot den delen som enno ikkje er skanna. Lengda som blir returnert, blir rekna frå starten av den gjeldande skiva og omfattar den avsluttande radbrytinga. Når grensa blir nådd, blir statusen nullstilt automatisk, og resten av skiva kan sendast inn vidare. Returverdien `None` tyder på at den gjeldande blokka er brukt opp; statusen blir halden ved lag før neste blokk blir send inn. Kall `reset` når du vil forkaste den gjeldande posten.

`split` låner postane direkte frå den komplette bufferen og tek vare på radsluttane og den siste delen som ikkje har noka radbryting. Han deler berre opp ved grensene. Om ufullstendige sitat blir godtekne ved slutten av inndataen, og korleis feltfeil blir rapporterte, blir avgjort av parseren på høgare nivå.
