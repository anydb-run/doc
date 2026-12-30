# burr_map

BuRR (Bumped Ribbon Retrieval) implementazioa, giltza-balio mapatze estatiko eta irakurketa-bakarretarako; edozein bit-zabalerako balioen biltegiratzea (1etik 64 bitera), informazio-teoriaren muga beherako hurbileko espazio-kostua, alineamendu-eskaerarik gabeko zero-kopia ikuspegiak, eta `fearless_simd`-n oinarritutako banda-formako GF(2) bektoreen produktu puntualaren kontsultak.

${ ./bench.md }

## Ezaugarriak

- `no_std` + `alloc` erabiltzen dituen implementazio hutsa, `unsafe` kode gabea
- Geruza anitzeko banda-formako sistema lineala eta binaka gaindibordatzeko atalasea (bump threshold) erabiltzen ditu; azken elementuak ordenatu eta zehatzeko atal itzulerakoan sartzen dira, giltza-zenbaki bakarra duten bildumaren eraikuntza arrakastatsua bermatzeko
- Idaztutako balioak berez maskaratzen eta mozten dira bit-zabaleraren arabera; bildumetan sartu gabeko giltza baten bila egiten denean, bit-zabaleraren berdineko edozein balio itzultzen da
- Bertsio-zuzena duen formatu serializatu zorrotza; deskodetzean, egiaztapen osoak egiten dira identifikatzaile (magia)ari, bertsioari, bit-zabalerari, antolamenduari, betetze-bitei eta amaierako soberakinari; alineamendu edonoko byte-zatiek zero-kopia maileguak onartzen dituzte
- Byte-alineamenduko bit-zabalerarik ohikoenetarako (8, 16, 32 eta 64 bit), adarrik gabeko SIMD produktu puntualak eta lau bideko kontsulta multzokatuak eskaintzen ditu; `no_std` inguruneetan, berriz, konpilazio-denborako bektore-erreferentzia mailara itzultzen da

## Erabilera-adibidea

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Eraiki irakurketa-bakarreko mapatze estatikoa 8 bit-ko balio-zabalerarekin
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Serializatu ondoren, zuzenean zero-kopia maileguko ikuspegiarekin kontsultak egin
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Interfazeen deskribapena

### BurrMap

- `from_pairs`: `(hash, val)` bikote aurre-hashatuetatik mapatzea eraikitzen du; uko egiten die hash bikoitzeei eta bit-zabaleraz kanpoko balioei
- `from_key_vals`: byte-giltzak `ihash::hash64`-rekin hashatuta, mapatzea eraikitzen du
- `get_hash` / `get_key`: giltza bakarreko kontsultak
- `get_batch`: hashen kontsulta multzokatuak; sarrera- eta irteera-zatiek partekatutako aurrizkia idazten du
- `len` / `is_empty` / `bits`: giltzen kopurua, hutsik dagoen ala ez eta balioen bit-zabalerak itzultzen ditu
- `bytes` / `overhead_ratio`: serializazio osoaren byte kopurua eta muga idealarekiko espazio gehigarriaren proportzioa itzultzen dituzte
- `to_bytes` / `from_bytes`: formatu binarioa, kodeketa- eta deskodekatze-egiaztapen zorrotzekin
- `as_ref`: zero-kopia ikuspegi gisa mailegua ematen du, `BurrMapRef` gisa

### BurrMapRef

- `from_bytes`: pila-erreserbarik gabe egiaztatzen du eta byte-zatia mailegukoan hartzen du; alineamendu-eskaerarik gabea
- `get_hash` / `get_key` / `get_batch`: `BurrMap`-ekoen berdinak diren kontsulta-interfazeak
- `len` / `is_empty` / `bits`: giltzen kopurua, hutsik dagoen ala ez eta balioen bit-zabalerak itzultzen ditu

### Error

- `DuplicateKey`: sarreran giltza-hashi bikoitzak daude
- `InvalidBits`: balioaren bit-zabalerak ez du `1..=64` tartea betetzen
- `InvalidFormat`: magia, bertsioa, erreserbatutako markak, betetze-bit
- `Truncated`: sarrera-buferra aurretik amaitu da
- `InvalidLayout`: burua, geruzen parametroak edo itzulera-eremuko murrizketak haunduta

## Mendekotasun erlatzoak

- [ihash](https://crates.io/crates/ihash): deterministiko, abiada handiko 64 bit-eko kriptografiarik gabeko hash
- [fearless_simd](https://crates.io/crates/fearless_simd): `unsafe` zeroa, plataforma arteko SIMD abstrakzioa
