# fsst_str

Knjižnica za kompresiju kratkih nizova temeljena na algoritmu statičke tablice simbola FSST, s podrškom za neovisno dekodiranje pojedinačnih nizova i rad u okruženju bez standardne biblioteke.

Pogodna za kratke tekstove s visokom ponavljanošću, poput URL-ova, putanja do datoteka, ključeva najamnika i polja dnevnika.

Uz pomoć [fearless_simd](https://crates.io/crates/fearless_simd) skenira bajtove escapea te u blokovima podataka bez escapea koristi putanju kopiranja simbola bez grananja.

${ ./bench.md }

## Značajke

- Nasumično dekodiranje pojedinačnih kratkih nizova bez potrebe za dekodiranjem cijelog bloka podataka
- Višestruke iterativne faze treniranja statičke tablice simbola, s odabirom učestalih kratkih nizova prema ostvarenoj dobiti
- Deterministička kompaktna serializacija tablice simbola i stroga provjera formata; oštećen ulaz vraća pogrešku umjesto da izazove pad programa
- Skeniranje escapea koristi prijenosivi i siguran SIMD; detekcija skupa instrukcija u radnom vremenu zadano je uključena, a isključivanjem zadanih značajki knjižnicu je moguće koristiti u okruženju bez standardne biblioteke
- Nula nesigurnog koda i nula dodatnih ovisnosti u radnom vremenu

## Primjer uporabe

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

  // Treniranje statičke tablice simbola na uzorcima
  let compressor = Compressor::train(&sample_li);
  // Serializacija tablice simbola i stroga provjera deserializacije
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Ponovna uporaba izlaznog međuspremnika za kompresiju i dekompresiju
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

## Opis sučelja

### Compressor

- `train`: prima presjek uzoraka, provodi višestruke iterativne faze treniranja i izrađuje kompresor
- `compress`: briše izlazni međuspremnik i zapisuje komprimirani bajtovni tok, što omogućuje višestruku uporabu
- `compress_vec`: komprimira i vraća novododijeljeni niz bajtova
- `decompressor`: stvara neovisni dekoder koji dijeli istu tablicu simbola
- `symbol_count`: vraća broj simbola trenutačno sadržanih u tablici simbola

### Decompressor

- `to_bytes`: izvozi tablicu simbola kao deterministički niz bajtova
- `from_bytes`: učitava tablicu simbola nakon provjere magičnog broja, verzije, duljine i granica korisnog opterećenja
- `decompress`: briše izlazni međuspremnik i izvodi neovisno dekodiranje pojedinačnog niza
- `decompress_vec`: dekodira i vraća novododijeljeni niz bajtova
- `symbol_count`: vraća broj simbola trenutačno sadržanih u tablici simbola

### Error

- `InvalidFormat`: magični broj, verzija ili raspored završnih bajtova nisu valjani
- `Truncated`: metapodaci tablice, korisno opterećenje tablice ili bajtovni tok escapea su skraćeni
- `InvalidSymbolCode`: komprimirani tok poziva kod izvan raspona trenutačne tablice simbola
- `InvalidTable`: serializirana tablica simbola navodi nevaljanu duljinu simbola
