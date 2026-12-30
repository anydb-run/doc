# fsst_str

Knihovna pro kompresi krátkých řetězců založená na algoritmu statické tabulky symbolů FSST, podporující nezávislé dekódování jednotlivých řetězců i prostředí bez standardní knihovny.

Vhodná pro krátký text s vysokou mírou opakování, například URL, cesty k souborům, klíče tenantů a pole protokolů.

Pomocí [fearless_simd](https://crates.io/crates/fearless_simd) skenuje escape bajty a u bloků bez escape sekvencí používá bezvětvenou cestu pro kopírování symbolů.

${ ./bench.md }

## Vlastnosti

- Náhodné dekódování jednotlivých krátkých řetězců bez nutnosti dekódovat celý datový blok
- Vícekolové iterativní trénování statické tabulky symbolů a výběr vysoce frekventovaných krátkých řetězců podle dosaženého přínosu
- Deterministická komprimovaná serializace tabulky symbolů a přísná validace formátu; poškozený vstup vrací chybu, nikoli pád programu
- Skenování escape sekvencí využívá přenosný a bezpečný SIMD; výchozí detekce instrukční sady za běhu je automaticky povolena, po vypnutí výchozích vlastností lze knihovnu používat v prostředí bez standardní knihovny
- Nula nebezpečného kódu, nula dodatečných běhových závislostí

## Ukázka použití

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

  // Trénování statické tabulky symbolů na vzorových datech
  let compressor = Compressor::train(&sample_li);
  // Serializace tabulky symbolů a přísná validace při deserializaci
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Opakované použití výstupního bufferu pro kompresi i dekompresi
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

## Popis rozhraní

### Compressor

- `train`: přijímá vzorový slice, provede vícekolové iterativní trénování a vytvoří kompresor
- `compress`: vyprázdní výstupní buffer a zapíše do něj komprimovaný proud bajtů, což umožňuje opakované použití
- `compress_vec`: zkomprimuje data a vrátí nově alokované pole bajtů
- `decompressor`: vytvoří nezávislý dekompresor sdílející stejnou tabulku symbolů
- `symbol_count`: vrátí počet symbolů aktuálně obsažených v tabulce

### Decompressor

- `to_bytes`: exportuje tabulku symbolů jako deterministickou posloupnost bajtů
- `from_bytes`: načte tabulku symbolů po ověření magického čísla, verze, délky a hranic datové části
- `decompress`: vyprázdní výstupní buffer a provede nezávislé dekódování jednoho řetězce
- `decompress_vec`: dekomprimuje data a vrátí nově alokované pole bajtů
- `symbol_count`: vrátí počet symbolů aktuálně obsažených v tabulce

### Error

- `InvalidFormat`: neplatné magické číslo, verze nebo uspořádání koncových bajtů
- `Truncated`: oříznutá metadata tabulky, datová část tabulky nebo proud escape bajtů
- `InvalidSymbolCode`: komprimovaný proud odkazuje na kód, který přesahuje rozsah aktuální tabulky symbolů
- `InvalidTable`: serializovaná tabulka symbolů uvádí neplatnou délku symbolu
