# Ristplokkide rekordipiiride skaneerimine

Leidke täielikud rekordid mis tahes jaotatud baitivoo seast. Skanner säilitab väljade alguse, tsiteerimise ja escape oleku, kuid ei salvesta sisendit ega eralda mälu. Sobib eraldistega teksti plokkide kaupa lugemiseks või kodeeritud rekordite ridade kaupa saatmiseks.

## Kasutamine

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

`Scanner::csv` võtab järjekorras vastu eraldaja, tsiteerimismärgi ja escape märgi. Ainult välja alguses olev tsiteerimismärk aktiveerib tsiteerimise. Kui tsiteerimismärk ja escape märk on samad, tähendavad kaks järjestikust tsiteerimismärki sõna-sõna tsiteerimismärki. Seda tuvastatakse õigesti isegi siis, kui need kaks baiti kuuluvad erinevatesse andmeplokkidesse. `Scanner::text` jätab escape märgi järgneva baidi vahele.

`feed` võtab vastu ainult veel skaneerimata osa. Tagastatud pikkus arvutatakse praeguse lõike algusest ja sisaldab lõpuserindit. Piiri jõudmisel lähtestatakse olek automaatselt ning ülejäänud lõike saab edasi anda. `None` tagastamine tähendab, et praegune plokk on otsa saanud; olek säilitatakse järgmise ploki edasisaatmiseks. Praeguse rekordi loobumiseks kutsuge `reset`.

`split` laenab otse täielikust puhvrist rekordi, säilitades rea lõpuseadme ja viimase lõigu, millel puudub erind. See jaotab ainult piire. Kas sisendi lõpus on ebatäielikud tsiteerimismärgid lubatud ja kuidas väljavigu teatatakse, otsustab kõrgemataseme analüsaator.
