# Skanning av poster over blokkgrenser

Localiser komplette poster i en vilkårlig oppdelt byteflyt. Skanneren beholder status for feltstart, sitat og escape, men lagrer ikke inndata og allokerer ikke minne. Egner seg for blokkvis lesing av avgrenset tekst eller for å sende kodede poster per linje.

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

`Scanner::csv` tar imot avgrenser, sitat og escape-tegn i denne rekkefølgen. Bare sitat ved starten av et felt aktiverer sitatmodus. Når sitat- og escape-tegnet er det samme, betyr to påfølgende sitat-tegn et bokstavlig sitat. Dette avgjøres korrekt selv om de to byteene tilhører ulike datablokker. `Scanner::text` hopper over én byte etter et escape-tegn.

`feed` tar bare imot den delen som ennå ikke er skannet. Den returnerte lengden beregnes fra starten av det aktuelle utsnittet og inkluderer avsluttende linjeskift. Når en grense nås, tilbakestilles statusen automatisk, og resten av utsnittet kan sendes inn senere. `None` betyr at den aktuelle blokken er brukt opp; behold statusen og send inn neste blokk. Kall `reset` for å forkaste den aktuelle posten.

`split` låner direkte poster fra den komplette bufferen og beholder linjeskiftet på slutten samt det siste segmentet uten linjeskift. Den deler bare opp ved grenser. Om ufullstendige sitat skal godtas ved slutten av inndataen, og hvordan feltfeil skal rapporteres, avgjøres av parseren på et høyere nivå.
