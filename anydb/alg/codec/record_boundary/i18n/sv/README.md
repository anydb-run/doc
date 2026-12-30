# Gränsskanning av poster över block

Lokalisera kompletta poster i en godtyckligt uppdelad byte-ström. Skannern behåller fältstart, citat- och escape-status, sparar inte indata och allokerar inget minne. Lämplig för att läsa avgränsad text blockvis eller skicka kodade poster rad för rad.

## Användning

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

`Scanner::csv` tar emot avgränsare, citattecken och escape-tecken i tur och ordning. Endast citattecken i början av ett fält aktiverar citering. När citattecken och escape-tecken är desamma representerar två på varandra följande citattecken ett bokstavligt citattecken. Detta avgörs korrekt även om de två bytena tillhör olika datablock. `Scanner::text` hoppar över en byte efter escape-tecknet.

`feed` tar endast emot den del som ännu inte har skannats. Den returnerade längden beräknas från den aktuella skivans startpunkt och inkluderar avslutande radbrytning. När en gräns nås återställs statusen automatiskt, och den återstående skivan kan skickas in igen. `None` betyder att det aktuella blocket är slut; statusen bevaras och nästa block skickas in. Anropa `reset` när den aktuella posten överges.

`split` lånar direkt posterna i en komplett buffert och behåller radslut samt den sista sektionen utan radbrytning. Den delar endast upp vid gränser. Huruvida ofullständiga citattecken accepteras vid indatas slut och hur fältfel rapporteras avgörs av den överordnade parsern.
