# Skanimi i kufijve të regjistrimeve ndërmjet blloqeve

Vendos regjistrime të plota brenda një fluksi byte-ash të ndarë arbitrarisht. Skaneri ruan gjendjen e fillimit të fushave, citimit dhe eskapimit, pa ruajtur hyrjet dhe pa ndarë memorie. Është i përshtatshëm për leximin e tekstit të ndarë bllok pas blloku ose për dërgimin e regjistrimeve të koduara rresht pas rreshti.

## Përdorimi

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

`Scanner::csv` merr radhazi ndarësin, shenjat e citimit dhe karakterin e eskapimit. Vetëm citimet në fillim të fushave aktivizojnë citimin. Kur shenja e citimit dhe karakteri i eskapimit janë njësoj, dy shenja citimi radhazi shënojnë një shenjë citimi letterale. Kjo dallohet saktë edhe kur këto dy byte ndodhen në blloqe të ndryshme të të dhënave. `Scanner::text` anashkalon një byte pas karakterit të eskapimit.

`feed` merr vetëm pjesën që nuk është skanuar ende. Gjatësia e kthuar llogaritet nga fillimi i pjesëzimit aktual dhe përfshin rreshtin mbyllës. Kur arrihet një kufi, gjendja rivendoset automatikisht dhe pjesa e mbetur e pjesëzimit mund të dërgohet më tej. Kthimi i `None` tregon se blloku aktual është shteruar; gjendja ruhet për bllokun pasues. Për të hequr dorë nga regjistrimi aktual, thirrni `reset`.

`split` përdor drejtpërdrejt regjistrimet brenda tamponit të plotë, duke ruajtur fundin e rreshtit dhe pjesën e fundit pa rresht të ri. Ai vetëm ndan kufijtë. Në përfundim të hyrjes, a pranohen citimet e paplota dhe si raportohen gabimet e fushave, vendos parseri i nivelit të lartë.
