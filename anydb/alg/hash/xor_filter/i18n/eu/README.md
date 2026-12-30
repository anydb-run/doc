# xor_filter

Binary Fuse iragazkila statikoa, LSMren SST eskualdeko iragazki-geruzarako.

Idatzizko fasean gakoak `u64` bihurtzen dira taula eraikitzen; irakurketak soilik «beretzat ez dago» edo «ager liteke» erantzuten du, ez da bazter faltsurik egongo. 8 bitezko azpimugimendu bat 1 milioi gakorekin 9 bits/gako ingurukoa da, %0,4 inguruko faltsu-alerta tasa, eta kontsulta bakoitzak 3 bisita memorian egiten ditu.

Ez dago `std`-en menpean, `alloc`-a bakarrik erabiltzen du. Iragazkia ez da bere burua deskribatzen: deskribatzailea, gako kopurua eta azpimugimendu masak eduki guztiak dira; magia zenbakiak, buruak, byte ordena eta checksum-a kanpo SST orrialde-tokiek zaintzen dituzte. Irakurketa-alderdiak cache blokearen azpimugimenduak zuzenean aprobetxa ditzake, iragazki osoa deskodifikatzen eman beharrik gabe.

## Eraginkortasuna

1 milioi gako, 100.000 kontsulta, Apple M2 Max, release eraikuntza. Abiadura-taulak throughput-arekin adierazten da, unitatea segundoko milioi eragikeetan delarik, eta zenbat eta handiagoa hobeto; memoria-taula berriz, zenbat eta txitikagoa hobeto. Aurre-hash bideak goi-mailak aldez aurretik kalkulatutako `u64` jasotzen ditu, ihash key bidea berriz gako originaletatik hasten da hasheatzen.

<!-- BENCH:BEGIN -->

![Eraginkortasunaren arteko konparaketa](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementazioa | Konstruktzioa M keys/s | Lorpena M query/s | Lorpen-eza M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（aurrez hash） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（cache ikuspegia） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementazioa | bits/key | Faltsu-alerta tasa | Memoria |
| --- | ---: | ---: | ---: |
| xor_filter（aurrez hash） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Plataforma anitzeko bektore-azelerazioaren konparazioa

`cargo +nightly bench -p xor_filter --bench simd` erabiliz Apple M2 Max-en neurtu zen (262144 giltza, 100.000 bilaketa; bektore- eta eskalar-bide guztien emaitzak guztiz berdinak):

- `FastLocalBloom` ukitua: eskalarra 197.35 M query/s, bektorekoa 368.69 M query/s, parteka 405.07 M query/s
- `FastLocalBloom` ukatua: eskalarra 72.76 M query/s, bektorekoa 379.43 M query/s, parteka 429.46 M query/s
- `Ribbon` 7 bit-ko ukitua: eskalarra 22.09 M query/s, bektorekoa 93.79 M query/s, parteka 110.89 M query/s
- `Ribbon` 7 bit-ko ukatua: eskalarra 22.57 M query/s, bektorekoa 93.92 M query/s, parteka 112.53 M query/s
- `Ribbon` 8 bit-ko ukitua: eskalarra 26.56 M query/s, bektorekoa 175.78 M query/s, parteka 247.82 M query/s
- `Ribbon` 8 bit-ko ukatua: eskalarra 26.70 M query/s, bektorekoa 175.50 M query/s, parteka 253.93 M query/s
- `Bf8` partekako detekzioa: ukitua 1046.87 M query/s, ukatua 982.24 M query/s

«Aurre-hashea» esan nahi du sarrerak jada `ihash::hash64`-ren `u64` dela, iragazkiak soilik seed-aren araberako biraketa bitar bat egiten du, eta ez du hash osoa berriz kalkulatzen. `xorf` eta `xorfilter-rs`-ekin konparatzeko, begiratu zuzenean honi lerro honi: hirurek iragazki bera soilik probatzen dute. «ihash key»ek gako bakoitzaren hash-kostua biltzen du, eta byte gako originalak iragazkira sartzetik hasi eta amaierarainoko denbora adierazten du.

Kontsulta-bideak, gako bakoitzeko, 3 azpimugimendu-irakurketa, 3 XOR eta bat konparazio finko ditu, adarkirizerik gabe. 4 bideko kontsulta-bloke batek 12 irakurketa elkarartekatu ditu, eta eskualde txikiak L1-n daudenean, kontsulta idazkizko baino %10 inguru azkarragoa da.

Eraikuntzan azpimugimendu masak zerorekin hasten dira, esleigarri utzi gabeko tokien balioa 0 izanik, eta masaren betetze osoa ekiditen da. Eraikuntzak huts egiten badu, gehienez 1000 aldiz berriro saiatzen da, bakoitzean kontaketa masaren, tokia betetzearen seinalea eta azpimugimendu masaren berrabiarazten ditu, eta ez du berriz esleitzen.

Eskualde eraikuntzan, 4K gakoek 11 bits/gako inguru, 32K gakoek 9.75 bits/gako inguru, 64K gakoek 9.5 bits/gako inguru eta 1M gakoek 9.0 bits/gako inguru izaten dituzte; 4K-tik 64K-rako kontsulta-throughput ia aldatzen ez da. Gordetegi jarraituaren 64K gako hartu daitezke; 4 KiB-ko tokian gordetzean 32K gako hartu, 3 KiB-ko leiho esploratzaileak gehienez 2 tokia ukitu, eta 64K-k beti 2 tokia ukitu.

Konparazioko objektuak [xorf 0.13](https://crates.io/crates/xorf) eta [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs) dira. `Xorfilter` 0.2.2 eta `xorfilter-rs` liburutegi beraren izena erabiltzen dute, `fusefilter` 0.1.0 ezin da gaur egungo nightly-an konpilatu, eta biak ez dira proba automatikorako sartu.

`./bench.sh` Criterionen exekutatzen du, `target/criterion` irakurtzen du, SVG sortzen du eta goiko taula eta irudia ordezkatzen ditu. Igoera huts egiten badu, `i18n/zh/bench.svg` tokiko fitxategia gordetzen du.

## Erabilera

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

Gako berbera idatziz eta irakurtzeko erabiltzen den hazte-funtzio bera erabili behar da. Gako-interfazeak `ihash::hash64` finkotzen du. Goi-mailak hash hau jada kalkulatu badu, aurre-hash interfazea erabiltzen du berrerabiltzeko, bigarren hash-a ekiditeko.

## Interfazea

### Eraikuntza

- `Bf8::from_keys(&keys)`: Gako originalak jasotzen ditu, eta barruan `ihash::hash64` bidez hasheatzen, antolatu eta bateratu egiten ditu.
- `Bf8::try_from_hashes(&hash_li)`: Norabideko hash-ak jasotzen ditu, eta barruan antolatzen eta bateratu egiten ditu, goi-mailak jada hash-ak kalkulatu dituen kasuetarako aproposa.
- `Bf8::from_sorted_hashes(&hashes)`: Haztea zorrotz hazten du exijitzen du, antolaketa eta kopia ekidinez, SST eraikuntza fasean jada antolatuta dauden hash-ak direnean aproposa.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: Deskargatzailearen jabetzako deskribatzaile eta azpimugimenduetatik owned iragazkia berreraikitzen du. Deskargatzaileak kanpo crc32 eta luzera baina lehen egiaztatu behar ditu.
- `Scratch::with_capacity(key_n)` erabilgarri berrerabilgarri bat gordetzeko probak egiten ditu. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` erabilgarri bera berrerabiltzen dute, eta eskualde bakoitzeko peeling-masa berriz esleitzea ekiditen dute. Erabilgarria ez da sekretutzen, eraikuntza-masa garbiak 26 B/key ingurukoa da, eta hash buffer-arekin 34 B/key ingurukoa.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (edo `with_key_count_and_bits`): fluxu bidezko pasaldi bakarreko eraikuntzarako 64 bайтеzko lerrokatutako bloke-formako Bloom iragazkiaren eraikitzailea; `push_hash` deitzeak zuzenean bitak aktibatzen ditu eta ez du hash-array osoa cachetan gordetzen; `finish()`-ek `None` itzultzen du sarrerarik ez dagoenean, eta `byte_len_for_keys` erabil daiteke esleituko den byte kopurua aldez aurretik kalkulatzeko.

### Kontsulta

- `contains(hash)`: Jada hasheatutako `u64` baten kontsulta egiten du, eta ez du berriz hasheatzen.
- `contains_key(key)`: Gako original bat kontsultatzen du, eta barruan `ihash::hash64` bidez hasheatzen du.
- `contains_keys(keys, out)`: Gako originalen kontsulta-bloke bat egiten du, gako bakoitza soilik behin hasheatzen da, 4 bide elkarartekatuta.
- `contains_batch(hashes, out)`: Aurre-hash balioen kontsulta-bloke bat egiten du, eta emaitza `out`-an idatziz.
- `contains_batch_vec(hashes)`: Aurre-hash balioen kontulta-bloke bat egiten du, eta berriz esleitutako `Vec<bool>` itzultzen du.

Kontulta-bloke interfazeak soilik `keys` eta `out`-ren aurretikologo komuna prozesatzen du, gainditutako lerrokadurak balio jatorrian mantenduz.

### Aprobetxamendua eta berreraikuntza

- `as_ref()`: Iragazkiaren kopia-kopiarik gabeko aprobetxamendua.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: Cache blokeko deskribatzaile eta azpimugimendu-mozketatik ikuspegia berreraikitzen du, eta soilik egituraketa eta luzera egiaztatzen ditu.
- `Filter::from_parts` `Vec` jasotzen du, eta `Ref::from_parts` mozketa; lehenak azpimugimenduen jabetza du, bigarrenek aprobetxatzen dituzte.
- `desc()` `Desc` itzultzen du, eta `fingerprint_li()` azpimugimendu masa jatorria itzultzen du.

`Bf8`, `Bf16`, `Bf32`, `Bf64` azpimugimendu lodieraren lau alias dira. Defaultok `Bf8` erabiltzen du; faltsu-alerta tasa baxuagoa behar bada, `Bf16` erabiltzen da, 18 bits/gako inguru, faltsu-alerta tasa %0,0015 inguru izanik.

### Tokiko esploratzea

SST-ren azpimugimendu masa jarraitu gabeko 4 KiB-ko tokietan irregularretan gorde daiteke. Kasu honetan `Ref` ez da eraikitzen, eta zuzenean `Desc` erabiliz esploratzen da:

- `Desc::probe::<T>(hash)` `Probe { fingerprint, index_li }` itzultzen du, eta hiru azpisuntzu hiru segmentu jarraian daude, eta leiho `3 * seg_len`-koa da.
- Gordetegi-geruzak `index * size_of::<T>()` erabiliz byte-desbideratzea bihurtzen du, eta gero `slot_bytes`-ez zatitzen du tokia-zenbakia eta tokianiko desbideratzea lortzeko, eta leihoa ukitutzen duten tokien bakarrik kargatzen ditu (32K-rako 1etik 2ra izaten da ohi, 64K-rako gehienez 3), tokien crc egiaztatu ondoren hiru azpimugimendu irakurtzen ditu eta XOR egiten du.
- `Desc::fingerprint_len()` azpimugimendu guztien kopurua itzultzen du, tokien ukapenak egiaztatzeko.

Bf8 kontuan hartuta, 32K gakoen eskualdea `seg_len` 1024 da, leiho 3 KiB, gehienez 4 KiB-ko 2 tokia ukituz; 64K gakoen eskualdearen leihoa 6 KiB da, eta beti 2 tokia ukitutzen du (Bf16-rako leiho 12 KiB, 3 tokia ukituz).

### Meta-informazioa

- `len()`: Txertatutako hash kopurua.
- `is_empty()`: Iragazki hutsa den ala ez.
- `bits_per_key()`: Gako bakoitzean erabiltzen diren azpimugimendu bit kopurua.
- `bytes()`: Azpimugimendu masaren byte kopurua, kanpo burua eta checksum-a barik.

## Formatu esponeatua

Iragazkiak ez du burua idazten, eta ez du magia-zenbakia idazten. Kanpo SST orrialde-tokiek kind, eskualde-zenbakia, luzera eta crc32 arduratzen dira, eta horrenbestez azpimugimendu masa bera SST orrialde, cache edo mmap-ean gorde daiteke, berriro deskodifikatu beharrik gabe.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: Txertatutako hash kopurua
- Azpimugimendu masa: `seg_count_len + 2 * seg_len` elementu, 8, 16, 32 edo 64 bit-eko lodierarekin
- Byte-ordena eta osotasuna: kanpo alderdiak erabaktzen ditu, eta idazketa eta irakurketa bat etorri behar dute

Azpimugimendu masa luzera deskribatzaileak bakarrik zehazten du. `seg_len` 4 baino txikiagoa ez den 2ren bat da, gehienez 1048576; `seg_count_len` `seg_len`-ren zenbaki osoa da.

Iragazki huts baten `n` 0 da, eta azpimugimendu masa hutsa dago, baina oraindik kontsulta daiteke.

## Eraikuntza-hutsuneak eta kalteak

Binary Fuse eraikuntza sarrera muturretan huts egin dezake, `Error::BuildFailed` itzuliz, eta ez du panic-a ematen. Eskualde eraikuntzak huts egiten badu, eskualdeak erdi-erdian banatzen dira eta berreraikitzen dira; huts egiten badu berriro, eskualde horri ez zaio iragazkirik eraikitzen, eta irakurketa-bideak zuzenean datu-orrialdeak kontsultatzen ditu. Ez da Bloom-era itzultzen.

Azpimugimenduen edukiak kalteak egituraketa-egiaztapenean identifikatu ezin dira. Irakurketa-alderdiak kanpo crc32 egiaztatu behar du lehenik, eta gero `Ref::from_parts` deitu; egiaztapena gainditzeak dauden gakoak ezegotzera bideratu ditzake. Egituraketa ez badator bat, `Error::InvalidLayout` edo `Error::LengthMismatch` itzultzen da.

Implementazioak [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) eta [ihash](https://crates.io/crates/ihash) ditu mendekotasun; guztiak `no_std`-en erabil daitezke. `std` ezaugarria aktibatuta dagoenean, `FastLocalBloom`, `FastBloom` eta `Ribbon`-ek bektore-azelerazio plataforma anitzekoak automatikoki aktibatzen dituzte `fearless_simd` bidez; aktibatuta ez badago, eskalar-errealizazioetara itzultzen dira.
