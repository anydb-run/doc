# Pag-scan ng mga hangganan ng record sa pagitan ng mga block

Matukoy ang kumpletong record mula sa anumang hinatining na byte stream. Pinapanatili ng scanner ang estado ng simula ng field, quoting, at escaping; hindi ito nag-iimbak ng input o naglalaan ng memorya. Angkop ito para sa pagbasa ng text na may separator nang bawat block o para sa pagpapadala ng mga naka-encode na record nang bawat linya.

## Paggamit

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

Sunud-sunod na tinatanggap ng `Scanner::csv` ang separator, quotation mark, at escape character. Ang quotation mark sa simula lang ng field ang nagbubukas ng quoting. Kapag magkapareho ang quotation mark at escape character, ang dalawang magkasunod na quotation mark ay kumakatawan sa literal na quotation mark. Tama pa rin itong matutukoy kahit na ang dalawang byte na ito ay nasa magkaibang data block. Nilalaktawan naman ng `Scanner::text` ang isang byte pagkatapos ng escape character.

Tumatanggap lamang ang `feed` ng bahaging hindi pa na-scan. Ang ibinabalik na haba ay kinakalkula mula sa simula ng kasalukuyang slice at kasama ang nagtatapos na newline. Kapag naabot na ang hangganan, awtomatikong nire-reset ang estado, at maaaring ipagpatuloy ang pagpasa sa natitirang slice. Ang pagbalik ng `None` ay nangangahulugang naubos na ang kasalukuyang block; mapapanatili ang estado para sa susunod na block. Tawagin ang `reset` kung isusuko ang kasalukuyang record.

Direktang hinuhiram ng `split` ang mga record mula sa buong buffer, habang pinapanatili ang dulo ng linya at ang huling segment na walang newline. Hangganan lang ang hinahati nito. Kung tatanggapin ba ang hindi kumpletong quotation mark sa pagtatapos ng input, at kung paano iuulat ang mga error sa field, ay pagpapasyahan ng upper-level parser.
