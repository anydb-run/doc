# Skanîna sînorên tomaran di navbera blokan de

Tomarên temam di her herikîna byteyên parçebûyî de bibîne. Skaner rewşa destpêka qadan, rewşa referansê û rewşa veşartinê diparêze; tu daneke têketinê nayê hilanîn û tu bîr nayê veqetandin. Ji bo xwendina metnên veqetandî blok bi blok an şandina tomarên kodkirî rêz bi rêz guncaw e.

## Awayê bikaranînê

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

`Scanner::csv` bi rêz veqetîner, nîşana referansê û nîşana veşartinê werdigire. Tenê nîşana referansê ya li destpêka qadê referansê destpê dike. Dema nîşana referansê û nîşana veşartinê wek hev bin, du nîşanên referansê yên li pey hev nîşana referansê ya rastîn nîşan didin. Heta heke her du byte di blokeke daneyê ya cuda de bin jî, ev bi rastî tê diyarkirin. `Scanner::text` byteyekê piştî nîşana veşartinê derbas dike.

`feed` tenê beşa ku hîn nehatiye skankirin werdigire. Dirêjahiya veghartinê ji destpêka parçeya heyî tê hesabkirin û nîşana dawiya rêzê jî dihewîne. Dema sînor tê xwendin, rewş bixweber tê sifirkirin; parçeya mayî dikare dîsa were şandin. Veguhastina `None` tê wê wateyê ku bloka heyî qediye; rewş tê parastin da ku bloka din were şandin. Dema destûr li tomarê heyî bê dayîn, `reset` tê bangkirin.

`split` tomaran rasterast ji nav tampona temam deyn dike; nîşana dawiya rêzê û beşa dawî ya bê nîşana nûkirina rêzê têne parastin. Ew tenê sînoran veqetîne. Ka di dawiya têketinê de nîşanên referansê yên nîvqedî werin pejirandin û xeletiyên qadan çawa bên ragihandin, ji aliyê şîrovekarê asta jorîn ve tê diyarkirin.
