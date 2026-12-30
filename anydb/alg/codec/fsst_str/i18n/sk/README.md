# fsst_str

Knihovna kompresie krátkych reťazcov postavená na algoritme FSST so statickou tabuľkou symbolov, podporujúca nezávislú dekompresiu jednotlivých reťazcov aj prostredie bez štandardnej knižnice.

Vhodné pre krátky text s vysokým stupňom opakovania, napr. URL, cesty k súborom, kľúče nájomníkov a polia v logových záznamoch.

Využíva [fearless_simd](https://crates.io/crates/fearless_simd) na skenovanie eskapačných bajtov; na bloky dát bez eskápov aplikuje bezvetvový spôsob kopírovania symbolov.

${ ./bench.md }

## Vlastnosti

- Náhodná dekompresia jednotlivých krátkych reťazcov bez nutnosti dekodovať celý dátový blok
- Viackolíska iteratívny tréning statickej tabuľky symbolov, vyberanie vysoko frekventovaných krátkych reťazcov podľa prínosu
- Deterministická kompaktná sérializácia tabuľky symbolov s prísnou validáciou formátu; poškodený vstup vráta chybu bez spustenia pádu
- Skenovanie eskápov používa portovateľné bezpečné SIMD; detekcia súboru inštrukcií v čase výkonu je povolená predvolene; po vypnutí predvolaných vlastností je možné použiť v prostredí bez štandardnej knižnice
- Nulový nebezpečný kód, nulové dodatočné závislosti v čase výkonu

## Ukážka použitia

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // Tréning statickej tabuľky symbolov zo vzoriek
  let compressor = Compressor::train(&sample_li);
  // Sérializácia tabuľky symbolov s prísnou validáciou des
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Opakovane použijeme výstupný bufor pre kompresiu a dekompresiu
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## Popis rozhrania

### Compressor

- `train`：Prijme rez vzoriek, vykoná viaciterácičné trénovanie a vytvorí kompresor
- `compress`：Po vyčistení výstupného buffra zapíše kompresovaný tok bajtov pre opakované využitie v smyčke
- `compress_vec`：Zakomprimuje a vráti novo alokované pole bajtov
- `decompressor`：Vytvorí nezávislý dekompresor zdieľajúci tú istú tabuľku symbolov
- `symbol_count`：Vráti počet symbolov v aktuálnej tabuľke symbolov

### Decompressor

- `to_bytes`：Exportuje tabuľku symbolov do deterministického poradia bajtov
- `from_bytes`：Po overení magic čísla, verzie, dĺžky a hraníc záťaže načíta tabuľku symbolov
- `decompress`：Po vyčistení výstupného buffra vykoná jednu nezávislú dekompresiu
- `decompress_vec`：Dekomprimuje a vráti novo alokované pole bajtov
- `symbol_count`：Vráti počet symbolov v aktuálnej tabuľke symbolov

### Error

- `InvalidFormat`：Magic číslo, verzia alebo rozloženie záverečných bajtov je neplatné
- `Truncated`：Metadáta tabuľky, záťaž tabuľky alebo tok escape bajtov bol odstrihnutý
- `InvalidSymbolCode`：Kompresný tok odkazuje na kód mimo rozsahu aktuálnej tabuľky symbolov
- `InvalidTable`：Serializovaná tabuľka symbolov deklaruje neplatnú dĺžku symbolu
