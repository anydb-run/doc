# fsst_str

Knjižnica za stiskanje kratkih nizov, ki temelji na algoritmu statične tabele simbolov FSST; podpira samostojno dekodiranje posameznega niza ter delovanje brez knjižnice standardne knjižnice.

Primerna za kratka besedila z visoko ponavljalnostjo, kot so URL-ji, datotečne poti, ključi najemnikov in polja dnevnikov.

Z uporabo [fearless_simd](https://crates.io/crates/fearless_simd) pregleda izognjene bajte in pri podatkovnih blokih brez izognjenih znakov sledi poti kopiranja simbolov brez vej.

${ ./bench.md }

## Značilnosti

- Naključno dekodiranje posameznih kratkih nizov brez potrebe po dekodiranju celotnega podatkovnega bloka
- Večkratno iterativno učenje statične tabele simbolov s selekcijo pogostih kratkih nizov glede na korist
- Deterministična kompaktna serializacija tabele simbolov in stroga preverjanja oblike; poškodovan vhod vrne napako namesto da povzroči sesutje
- Pregled izognjenih znakov uporablja prenosljiv in varen SIMD; privzeto je omogočena zaznava nabora navodil v času izvajanja, ob izklopu privzetih značilnosti pa je knjižnica mogoče uporabljati brez knjižnice standardne knjižnice
- Brez nevarne kode in brez dodatnih odvisnosti v času izvajanja

## Primer uporabe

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

  // Učenje statične tabele simbolov iz vzorcev
  let compressor = Compressor::train(&sample_li);
  // Serializacija tabele simbolov in stroga preverjanja pri deserializaciji
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Ponovna uporaba izhodnega medpomnilnika za stiskanje in dekodiranje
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

## Opis vmesnika

### Compressor

- `train`: sprejme rez vzorcev, izvede več iteracij učenja in sestavi stiskalnik
- `compress`: izprazni izhodni medpomnilnik in vanj zapiše stisnjen pretok bajtov za ponovno uporabo v zanki
- `compress_vec`: stisne podatke in vrne novo dodeljeno polje bajtov
- `decompressor`: ustvari neodvisnega dekodirnika, ki deli isto tabelo simbolov
- `symbol_count`: vrne število simbolov, trenutno vključenih v tabelo simbolov

### Decompressor

- `to_bytes`: izvozi tabelo simbolov v deterministično zaporedje bajtov
- `from_bytes`: naloži tabelo simbolov po preverjanju čarobne številke, različice, dolžine in meja podatkovnega tovora
- `decompress`: izprazni izhodni medpomnilnik in izvede samostojno dekodiranje posameznega niza
- `decompress_vec`: dekodira podatke in vrne novo dodeljeno polje bajtov
- `symbol_count`: vrne število simbolov, trenutno vključenih v tabelo simbolov

### Error

- `InvalidFormat`: čarobna številka, različica ali postavitev končnih bajtov ni veljavna
- `Truncated`: metapodatki tabele, podatkovni tovor tabele ali pretok izognjenih znakov so bili okrnjeni
- `InvalidSymbolCode`: stisnjeni pretok sklicuje na kodo, ki presega obseg trenutne tabele simbolov
- `InvalidTable`: serializirana tabela simbolov navaja neveljavno dolžino simbola
