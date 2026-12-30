# Bloke arteko erregistro-muga eskaneatzea

Erregistro osoak bilatzen ditu edozein zatitutako byte-fluxutik. Eskaneatzaileak eremuaren hasiera, aipamena eta ihes-egoera gordetzen ditu; ez du sarrerarik gordetzen eta ez du memoria esleitzen. Egokia da bereizlekin bereiztutako testua blokeka irakurteko edo kodeatutako erregistroak lerroka bidaltzeko.

## Erabilera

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

`Scanner::csv`-k bereizlea, aipu-zeinua eta ihes-zeinua hartzen ditu, hurrenez hurren. Eremuaren hasieran dagoen aipu-zeinua bakarrik aktibatzen du aipamena. Aipu-zeinua eta ihes-zeinua berdinak badira, bi aipu-zeinu jarraikiek aipu-zeinu literala adierazten dute. Bi byte horiek datu-bloke desberdinetan badaude ere, behar bezala hautematen da. `Scanner::text`-ek ihes-zeinuaren ondorengo byte bat saltatzen du.

`feed`-ek oraindik eskaneatu gabeko zatia baino ez du jasotzen. Itzultzen den luzera uneko zatiketaren hasieratik kalkulatzen da, amaierako itxaldia barne. Mugara iristean, egoera automatikoki berreskuratzen da, eta gainerako zatiketa iragarkian igorri daiteke. `None` itzultzeak adierazten du uneko blokea agortu dela; egoera gordeta, hurrengo blokea igorri daiteke. Uneko erregistroa baztertu nahi bada, `reset` deitu.

`split`-ek zuzenean maileguan hartzen ditu bufer osoan dauden erregistroak, lerro-amaiera eta itxaldirik gabeko azken zatia gordetzera. Mugak bakarrik bereizten ditu. Sarrera amaitzean aipu-zeinu osorik gabekoak onartuko diren eta eremu-akatsak nola jakinaraziko diren, goi-mailako analisatzaileak erabakitzen du.
