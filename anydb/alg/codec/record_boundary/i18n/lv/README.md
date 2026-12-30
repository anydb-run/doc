# Pierakstu robežu skenēšana pāri blokiem

Atrod pilnus pierakstus jebkurā sadalītā baitu plūsmā. Skenētājs saglabā lauka sākuma, citēšanas un ekšēna statusu, neuzglabā ievadi un nealocē atmiņu. Piemērots atdalīta teksta lasīšanai pa blokiem vai kodētu pierakstu nosūtīšanai pa rindām.

## Lietošana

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

`Scanner::csv` secīgi pieņem atdalītāju, pēdiņu un ekšēna simbolu. Citēšana tiek aktivizēta tikai tad, ja pēdiņa atrodas lauka sākumā. Ja pēdiņa un ekšēna simbols sakrīt, divas pēc kārtas esošas pēdiņas apzīmē burtisku pēdiņu. Tās var pareizi atpazīt pat tad, ja abi šie baiti pieder dažādiem datu blokiem. `Scanner::text` izlaiž vienu baitu pēc ekšēna simbola.

`feed` pieņem tikai vēl neskenēto daļu. Atgrieztais garums tiek aprēķināts no pašreizējā šķēluma sākuma un ietver noslēguma jauno rindu. Sasniedzot robežu, statuss tiek automātiski atiestatīts un atlikušo šķēlumu var turpināt pārsūtīt. `None` norāda, ka pašreizējais bloks ir izmantots; saglabājot statusu, pārsūta nākamo bloku. Lai atmestu pašreizējo pierakstu, izsauc `reset`.

`split` tieši emenu pilna bufera pierakstus, saglabājot rindas beigu simbolus un pēdējo daļu bez jaunās rindas. Tas tikai nosaka robežas. To, vai ievades beigās tiek pieņemta nepabeigta pēdiņa un kā tiek ziņots par lauka kļūdām, nosaka augstākā līmeņa parsētājs.
