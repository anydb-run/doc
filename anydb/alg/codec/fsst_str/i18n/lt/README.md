# fsst_str

FSST statinių simbolių lentelės algoritmu grindžiama trumpų eilučių suspaudimo biblioteka, palaikanti atskirų eilučių nepriklausomą išspaudimą ir veikimą be standartinės bibliotekos.

Tinka dažnai besikartojančioms trumpoms tekstinėms reikšmėms, pavyzdžiui, URL, failų keliams, nuomotojų raktams ir žurnalo laukams.

Naudodama [fearless_simd](https://crates.io/crates/fearless_simd) skenuoja escape bajtus ir duomenų bloke be escape baitų vykdo šakojimo neturinčią simbolių kopijavimo procedūrą.

${ ./bench.md }

## Savybės

- Atskirų trumpų eilučių laisvas išspaudimas, nereikia išspausti viso duomenų bloko
- Kelių pakartojimų statinių simbolių lentelių iteracinis mokymas, dažnai besikartojančių trumpų eilių atranka pagal naudingumą
- Deterministinis kompaktiškas simbolių lentelių serializavimas ir griežtas formato tikrinimas; sugadinti duomenys grąžina klaidą, o ne sukelia žlugimą
- Escape baitų skenavimas atliekamas perkeliamu saugiu SIMD, numatytai įgalintas paleidimo metu naudojamas instrukcijų rinkinio nustatymas; išjungus numatytasias savybes galima naudoti be standartinės bibliotekos
- Nėra nesaugaus kodo ir papildomų paleidimo metu naudojamų priklausomybių

## Naudojimo pavyzdys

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

  // Statinių simbolių lentelės mokymas iš pavyzdžių
  let compressor = Compressor::train(&sample_li);
  // Simbolių lentelės serializavimas ir griežtas deserializavimo tikrinimas
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Išvesties buferio pakartotinis naudojimas suspaudimui ir išspaudimui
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

## Sąsajos aprašymas

### Compressor

- `train`: priima pavyzdžių sritį, atlieka kelių pakartojimų iteracinį mokymą ir sukuria suspaudiklį
- `compress`: išvalo išvesties buferį, tada įrašo suspaustą bajtų srautą, kad jį būtų galima pakartotinai naudoti
- `compress_vec`: suspaudžia duomenis ir grąžina naujai priskirtą bajtų masyvą
- `decompressor`: sukuria nepriklausomą išspaustuvą, naudojantį tą pačią simbolių lentelę
- `symbol_count`: grąžina dabartinėje simbolių lentelėje įtrauktų simbolių skaičių

### Decompressor

- `to_bytes`: eksportuoja simbolių lentelę kaip deterministinę bajtų seką
- `from_bytes`: patikrina magiškąjį skaičių, versiją, ilgį ir naudingųjų duomenų ribas, tada įkelia simbolių lentelę
- `decompress`: išvalo išvesties buferį, tada atlieka atskiro įrašo nepriklausomą išspaudimą
- `decompress_vec`: išspaudžia duomenis ir grąžina naujai priskirtą bajtų masyvą
- `symbol_count`: grąžina dabartinėje simbolių lentelėje įtrauktų simbolių skaičių

### Error

- `InvalidFormat`: magiškasis skaičius, versija arba galinių bajtų išdėstymas netinkamas
- `Truncated`: lentelės metaduomenys, lentelės naudingieji duomenys arba escape bajtų srautas apkarpyti
- `InvalidSymbolCode`: suspaustas srautas nurodo kodą, viršijantį dabartinės simbolių lentelės ribas
- `InvalidTable`: serializuotoje simbolių lentelėje nurodytas netinkamas simbolio ilgis
