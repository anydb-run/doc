# ultra_loglog

`no_std` eta `alloc` onartzen dituen UltraLogLog kardinalitatea estimatzeko liburutegia; Otmar Ertl-ek VLDB 2024-n proposatutako 8 biteko erregistro-kodeaketa eta FGRA estimatzaile itxia gauzatzen ditu.

[fearless_simd](https://crates.io/crates/fearless_simd) erabiltzen du erregistroen bateratzea bektoreizteaz azeleratzeko; [libm](https://crates.io/crates/libm) erabiltzen du estandar-libururik gabeko kalkulu matematikoa eskaintzeko; eta [ihash](https://crates.io/crates/ihash) erabiltzen du byteen hash lehenetsia eskaintzeko.

## Errendimendu-ebaluazioa

Apple Silicon-en argitaratutako konpilazio batean egin diren erreferentzia-proben emaitza neurtuak honako hauek dira.

Bateratzearen zama-ahalmena (bektoreiztutako eta eskalarreko erreferentzia-inplementazioen arteko konparazioa):

- `p=10` (1024 byteko erregistroak): bektoreiztua `91.5 ns` (`11.19 GB/s`), eskalarra `941.9 ns`, azelerazioa `10.30x`
- `p=12` (4096 byteko erregistroak): bektoreiztua `370.9 ns` (`11.04 GB/s`), eskalarra `4150.9 ns`, azelerazioa `11.19x`
- `p=14` (16384 byteko erregistroak): bektoreiztua `1488.4 ns` (`11.01 GB/s`), eskalarra `26190.1 ns`, azelerazioa `17.60x`

Txertatze bakarreko eta lau bideko zabalkuntzako txandakatutako txertatzeen zama-ahalmena (1 milioi 64 biteko hash ausazko):

- `p=10`: bakarra `1.75 ns/op` (`570.5 M/s`), txandakatua `1.59 ns/op` (`630.5 M/s`)
- `p=12`: bakarra `2.32 ns/op` (`431.2 M/s`), txandakatua `2.16 ns/op` (`463.4 M/s`)
- `p=14`: bakarra `3.79 ns/op` (`263.6 M/s`), txandakatua `3.44 ns/op` (`290.7 M/s`)

Zehaztasun-ebaluazioa (kardinalitatea `100000`, 256 proba independente):

- `p=10` (1024 byteko memoria): batez besteko desbideratzea `-0.034%`, neurtutako errorear estandar erlatiboa `2.304%`, balio teorikoa `2.444%`, memoria bereko HyperLogLog-en balio teorikoa `3.250%`
- `p=12` (4096 byteko memoria): batez besteko desbideratzea `-0.162%`, neurtutako errorear estandar erlatiboa `1.200%`, balio teorikoa `1.222%`, memoria bereko HyperLogLog-en balio teorikoa `1.625%`

## Ezaugarriak

- Zehaztasunaren parametroen tartea `4..=20`-ra mugatuta dago; tarte horretatik kanpo edo zehaztasuna bat ez datorrenean, errorea itzultzen da esplizituki.
- Byte bakarreko erregistroak `(k << 2) | h` bidez kodeatzen dira; `0`-k ataka hutsa adierazten du, 6 bit gorenek maila nagusia erregistratzen dute, eta 2 bit beheek bigarren mailako historia-bitak.
- Txertatzeak eta bateratzeak erregistroen transferentzia-arau berak partekatzen dituzte, eta truke-legea, elkartze-legea eta idempotentzia-legea betetzen dituzte.
- Bateratze-nukleoak adarrik gabeko bektore-instrukzioen bidez gauzatzen da, eta eskalarreko erreferentzia-inplementazioaren parekoa da bytez byte.
- Formatu serializatu integratua dakar, zenbaki magiko, bertsio, erreserbatutako atal eta erregistroen baliozkotasunaren egiaztapenekin; zero-kopia bidezko prestakinak zuzenean estimatzeko aukera ematen du.
- Rust garbi eta seguruko inplementazioa, `unsafe` gabe.

## Erabilera-adibidea

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Idatzi gako-multzo gurutzatuen bi zirriborro independente.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Erabili erregistroen bateratze bektoreizatua.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serializatu eta egiaztatu eta irakurri zero-kopia bidezko prestakinen bidez.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Interfazearen deskribapena

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: zehaztasunaren mugak eta serializazio-buruaren luzera adierazten dituzten konstanteak
- `UltraLogLog`: kardinalitatea aldatzeko zirriborroa; `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes` eta `as_ref` eskaintzen ditu.
- `UltraLogLogRef`: byte serializatuetan oinarritutako irakurketa-soilik eta zero-kopiako prestakina; `from_bytes`, `precision`, `estimate`, `as_bytes` eta `is_empty` eskaintzen ditu.
- `merge_bytes`: bektore-instrukzioetan oinarritutako erregistro-byteen bertan-bertako bateratze-funtzioa
- `merge_bytes_scalar` eta `merge_reg_scalar`: eskalarreko erreferentzia-bateratze-funtzioak, parekotasuna egiaztatzeko eta konparazio-ebaluazioetarako
- `Error`: parametroen egiaztapenean, bateratzean edo desserializazioan huts egitean itzultzen den errorea-enumera; `Display` eta `core::error::Error` inplementatzen ditu.
