# fsst_str

FSST statikus szimbólumtábla-algoritmuson alapuló rövid karakterlánc-tömörítő könyvtár, amely támogatja az egyes, független visszafejtést és a standard könyvtár nélküli környezetet.

Alkalmas URL-ek, fájlutak, bérlői kulcsok és naplómezők típusú, nagy ismétlődésű rövid szövegekhez.

A [fearless_simd](https://crates.io/crates/fearless_simd) segítségével szkenneli az escape-bájtokat, és az escape nélkül tartalmazó adagokon elágazásmentes szimbólummásolási útvonalat használ.

${ ./bench.md }

## Jellemzők

- Egyetlen rövid karakterlánc véletlenszerű visszafejtése, anélkül, hogy az egész adagot vissza kellene fejteni
- Többfordulós iteratív tanítás a statikus szimbólumtáblához, a gyakori rövid karakterláncok nyereségalapú kiválasztásával
- Determinisztikus, tömör szimbólumtábla-sorozatosítás és szigorú formátum-ellenőrzés; sérült bemenet esetén hibát ad vissza összeomlás nélkül
- Az escape-bájtok szkenneléséhez hordozható, biztonságos SIMD-ot használ; alapértelmezés szerint futásidős utasításkészlet-érzékelés van engedélyezve, az alapértelmezett jellemzők letiltásával standard könyvtár nélküli környezetben is használható
- Nulla biztonságosítatlan kód, nulla további futásidős függőség

## Használati példa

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

  // Statikus szimbólumtábla tanítása minták alapján
  let compressor = Compressor::train(&sample_li);
  // A szimbólumtábla sorozatosítása és a deszerializáció szigorú ellenőrzése
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Kimeneti puffer újrahasználata tömörítéshez és visszafejtéshez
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

## Felületi ismertető

### Compressor

- `train`: Mintavágatot fogad, többfordulós iteratív tanítást végez, és létrehozza a tömörítőt
- `compress`: Kiüríti a kimeneti puffert, majd beírja a tömörített bájtfolyamot, lehetővé téve a ciklikus újrahasználatot
- `compress_vec`: Tömörít, majd visszaad egy új allokált bájttömböt
- `decompressor`: Független visszafejtőt hoz létre, amely ugyanazt a szimbólumtáblát használja
- `symbol_count`: Visszaadja a jelenlegi szimbólumtáblában szereplő szimbólumok számát

### Decompressor

- `to_bytes`: Determinisztikus bájtsorozatként exportálja a szimbólumtáblát
- `from_bytes`: A mágikus szám, a verzió, a hossz és a terhelés határainak ellenőrzése után betölti a szimbólumtáblát
- `decompress`: Kiüríti a kimeneti puffert, majd egyetlen, független visszafejtést hajt végre
- `decompress_vec`: Visszafejti, majd visszaad egy új allokált bájttömböt
- `symbol_count`: Visszaadja a jelenlegi szimbólumtáblában szereplő szimbólumok számát

### Error

- `InvalidFormat`: Érvénytelen a mágikus szám, a verzió vagy a végbájtok elrendezése
- `Truncated`: Megszakadt a tábla metaadata, a tábla terhelése vagy az escape-bájtfolyam
- `InvalidSymbolCode`: A tömörített folyam olyan kódolást hivatkozik meg, amely meghaladja a jelenlegi szimbólumtábla tartományát
- `InvalidTable`: A sorozatosított szimbólumtábla érvénytelen szimbólumhosszat deklarál
