# ihash

Biblioteka haszująca niekryptograficzna, wieloplatformowa, oparta na funkcji rundy AES, z obsługą rozszerzonego wyjścia i adresowalnego strumieniowego szyfrowania.

W testach na 6 hostach `x86_64` i `aarch64` przepustowość pełnych przekrojów zajęła pierwsze miejsce wśród 16 testowanych algorytmów, `HashMap` zajął pierwsze miejsce wśród algorytmów, które przeszły testy jakości, a wersje 32-/64-/128-/256-bitowe wszystkie z zerową liczbą porażek przeszły 20 zestawów statystycznych testów jakości [smhasher3](https://crates.io/crates/smhasher3) (zastosowanie niekryptograficzne; nie zapewnia odporności na kolizje w kryptografii).

Uniwersalne niekryptograficzne funkcje skrótu często wiążą się z dwoma rodzajami kompromisów inżynieryjnych:

- Implementacje dążące wyłącznie do szybkości tablicy haszującej nie gwarantują identycznych wyników między architekturami.
- Implementacje przeznaczone wyłącznie dla sprzętowych zestawów instrukcji nie da się skompilować w WebAssembly ani w środowiskach bez rozszerzenia AES.

`ihash` zapewnia spójne skróty z prefiksem o szerokości 32 / 64 / 128 / 256 bitów, strumieniowy strumień kluczy o dowolnej długości oraz stan tablicy skrótów o rozmiarze 8 bajtów.

Wyniki są identyczne bit po bicie między `x86_64`, `x86`, `aarch64`, wbudowanym skalarnym zapasem T-table (zob. [soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) a czysto programowymi wektorami CPU ([fearless_simd](https://docs.rs/fearless_simd)); obsługuje `#![no_std]` oraz eksportowanie symboli zgodne z ABI języka C.

${ ./bench/overview.md }

## Użycie

Pełny przykładowy kod znajduje się w [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); polecenie uruchomienia:

```bash
cargo run -p ihash --example basic --all-features
```

```rust
use std::hash::Hasher;

#[cfg(feature = "cpu")]
use ihash::cpu;
use ihash::{
  HashMap, HashMapExt, HashSet, HashSetExt, IHasher, Stream, hash_xof, hash32, hash64, hash128,
  hash256, seed,
};

fn main() {
  let msg = b"Hello World";

  // Seedless default API (deterministic & bit-exact across x86_64, aarch64, and pure CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Explicit seed API lives under `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Seekable stream cipher (default unseeded key or seeded keystream).
  let mut buf_li = *b"fast non-cryptographic stream cipher";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("stream  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Stateful Hasher and standard-style HashMap / HashSet.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hasher  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "map/set = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Optional pure-CPU SIMD fallback (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Konfiguracja kompilacji

Zaleca się włączenie sprzętowego AES i podstawowych funkcji SIMD w `.cargo/config.toml` w katalogu głównym projektu lub obszaru roboczego:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Dlaczego trzeba to włączać?

- Rust domyślnie kompiluje pod najniższy wspólny zestaw instrukcji; bez włączenia `+aes` sprzętowe AES wymaga dysponowania przez tablicę wskaźników funkcji w czasie wykonania, a kompilator nie może go wstawić inline w pętli sondowania `HashMap` ani w punktach wywołań dla krótkich kluczy `<= 128 B`.
- Po włączeniu `0..=128 B` może być wstawiane inline jako natywne instrukcje AES, przekraczając granice crate; przy włączonym `std` na `x86_64` dla `> 128 B` nadal w czasie wykonania automatycznie eskaluje do `AVX + AES`, `AVX2 + VAES` lub `AVX-512F + VAES`.
- Rozpowszechnienie sprzętowe: wszystkie procesory `x86_64` po Intel Westmere (2010) i AMD Bulldozer (2011), a także główne procesory serwerowe oraz deskowe/przenośne `aarch64` mają wbudowany sprzętowy AES.
- Środowisko bez sprzętowego AES: wystarczy pominąć `rustflags`, by automatycznie przejść na wbudowany skalarowy zapas T-table; `RISC-V` i `WebAssembly` nie wymagają dodatkowej konfiguracji; dla czysto programowego wektorowania CPU wystarczy włączyć feature `cpu` i wywołać `ihash::cpu`.

## Interfejs

### Domyślne interfejsy bez seeda

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; przy włączonej `std` implementuje `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, implementuje `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (przy `std` — losowy, niezależny seed na wątek; przy `no_std` — seed zastępczy `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (po włączeniu `std` bazują na `hashbrown`; obsługują `new()` oraz `with_capacity(cap)`)

### Moduł z jawnym ziarnem

Przy przekazywaniu stałego seeda `u64` wywołaj odpowiadającą funkcję z modułu `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (wyprowadzone z `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (te ostatnie dwa wymagają `std`)

### Czysto programowy wariant zapasowy i interfejs C

- `ihash::cpu` (wymaga feature `cpu`): lustrzane odbicie wszystkich funkcji modułu głównego, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (wymaga `std`, współdzieli `HashMapExt` / `HashSetExt` z modułem głównym) oraz podmoduł `cpu::seed`; dostarcza wejścia `*_with_level`, `with_level` i `from_root_with_level` z jawnym `fearless_simd::Level` dla funkcji wolnych, `Stream`, `IHasher`, `IBuildHasher` oraz konstrukcji zbiorów z seedem.
- `ihash::c` (wymaga cechy `c`): eksportuje symbole ABI języka C zgodne z plikiem nagłówkowym [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` oraz odpowiadające im punkty wejściowe `*_seed`); można zbudować bibliotekę statyczną za pomocą polecenia `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Przełączniki funkcji

- `std` (włączone domyślnie): uruchamia `HashMap` / `HashSet`, dysponowanie zestawem instrukcji w czasie wykonania, `std::io::Read` oraz losowe seedy tabeli haszowej na wątek. Po wyłączeniu działa w środowisku `#![no_std]`.
- `cpu`: włącza czysto programowy AES w `ihash::cpu` + implementację zapasową SIMD
- `c`: eksportuje stabilne symbole ABI C w `ihash::c`

## Rozszerzone wyjście i adresowalny strumień

### Spójność przedrostkowa i dostęp losowy

Tradycyjne haszowanie zwraca wyłącznie liczbę całkowitą o stałej długości; gdy potrzebne są dodatkowe pseudo-losowe bajty, zazwyczaj trzeba dodać sól i policzyć od nowa. `ihash` rozszerza wyjście do strumienia bajtów dowolnej długości:

- Spójność przedrostkowa bit po bicie: `hash32`, `hash64`, `hash128`, `hash256` są odpowiednio identyczne bit po bicie z pierwszymi 4, 8, 16, 32 bajtami wyjścia `hash_xof` i `Stream`; skróty o różnych szerokościach tego samego wejścia można wyciąć jednorazowo, bez ponownego obliczania.
- Lokalizacja w czasie stałym: `Stream::seek(pos)` liczy bezpośrednio numer bloku dla dowolnego przesunięcia bajtowego i wykonuje XOR klucza strumieniowego lub dekodowanie in-place, bez kolejnego generowania poprzedzających bajtów.

### Zastosowania

- Jeden skróty wyprowadza wiele zestawów parametrów: jedno wyliczenie `hash256` lub odczyt `hash_xof`, z którego wycina się wiele indeksów filtru Bloom, tablic wag lub wektorów inicjacyjnych.
- Strumieniowe miksowanie w częściach i równoległe odczyty: wiele wątków z tym samym 256-bitowym węzłem korzeniowym wykonuje `seek` do własnych przesunięć i równolegle uruchamia `xor_keystream`.
- Deterministyczne testy obciążeniowe i generowanie korpusu: strumieniowe generowanie pseudo-losowych danych o rozmiarze GB przez `Stream`, bez konieczności prealokacji całego bloku pamięci.

`Stream` jest przeznaczony do szybkich, niekryptograficznych scenariuszy miksowania strumieniowego; gdy wymagana jest poufność kryptograficzna i gwarancja odporności na ataki, należy sięgnąć po standardowy zestaw kryptograficzny.

## Porównanie algorytmów

Przy wyborze, oprócz przepustowości, należy również ocenić szerokość bitową wyjścia, spójność między platformami oraz rozmiar struktury.

### Szerokość wyjścia i rozszerzanie strumieniowe

| Algorytm | Szerokość bitowa wyjścia | Rozszerzone wyjście | Losowe pozycjonowanie strumienia wyjściowego |
| -------- | ------------------- | -------- | -------------- |
| ihash    | 32 / 64 / 128 / 256      | Obsługiwane         | Obsługiwane                                  |
| gxhash   | 32 / 64 / 128            | Nieobsługiwane      | Nieobsługiwane                               |
| lanehash | 64 / 128                 | Nieobsługiwane      | Nieobsługiwane                               |
| xxh3     | 64 / 128                 | Nieobsługiwane      | Nieobsługiwane                               |
| foldhash | 64                       | Nieobsługiwane      | Nieobsługiwane                               |
| ahash    | 64                       | Nieobsługiwane      | Nieobsługiwane                               |
| fxhash   | 32 / 64                  | Nieobsługiwane      | Nieobsługiwane                               |

32 / 64 bitów nadaje się do tabel haszowych w pamięci i operacji modulo dla partycji; do trwałego adresowania treści, deduplikacji bloków lub cache o miliardach obiektów zaleca się 128 / 256 bitów.

`ihash` przycina rundy górnej połówki za pomocą generycznych stałych w czasie kompilacji; wywołania krótkich skrótów nie ponoszą żadnego dodatkowego kosztu rund.

### Międzyplatformowa zgodność i środowisko uruchomieniowe

| Algorytm | Spójność międzyplatformowa                      | Brak sprzętowego zapasu AES | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash    | Sprzęt / implementacja programowa / skalarna    | Obsługiwane                 | Obsługiwane  |
| gxhash   | Spójny między sprzętem tej samej wersji głównej | Błąd kompilacji             | Obsługiwane  |
| lanehash | Spójność międzyplatformowa                      | Obsługiwane                 | Obsługiwane  |
| xxh3     | Spójność międzyplatformowa                      | Obsługiwane                 | Obsługiwane  |
| foldhash | Niegwarantowana                                 | Obsługiwane                 | Obsługiwane  |
| ahash    | Niegwarantowana                                 | Obsługiwane                 | Obsługiwane  |
| fxhash   | Niegwarantowana                                 | Obsługiwane                 | Obsługiwane  |

`foldhash`, `ahash` i `fxhash` są projektowane do tabel haszowych w pamięci pojedynczego procesu i nie gwarantują identyczności skrótów między architekturami; weryfikacja trwałych indeksów i partycjonowanie cache między platformami wymaga spójności bit po bicie na wszystkich platformach.

### Rozmiar stanu i koszt tablicy haszującej

Poniżej przedstawiono rozmiary struktur strumieniowych hasherów oraz stanu ziarna tabel poszczególnych bibliotek dla celów 64-bitowych (w bajtach; `ahash` ma stan strumieniowy 32 bajty przy programowym fallbacku i 48 bajtów przy włączonym sprzętowym AES `x86_64`; `xxh3` przy własnym ziarnie/kluczu zwiększa konstruktor i stan strumieniowy odpowiednio do 216 i 576 bajtów):

| Algorytm | Stan strumieniowy | Stan ziarna tablicowego |
| -------- | -------: | ---------: |
| ihash    |                 8 |                       8 |
| gxhash   |                16 |                      16 |
| lanehash |                48 |                      24 |
| xxh3     |               384 |                       0 |
| foldhash |                48 |                       8 |
| ahash    |                32 |                      32 |
| fxhash   |                 8 |                       0 |
| std      |                72 |                      16 |

`IBuildHasher` i `IHasher` zajmują łącznie po 8 bajtów, co przy dużej liczbie małych tabel obniża zużycie pamięci na metadane; ścieżka gorąca może być trzymana bezpośrednio w pojedynczym 64-bitowym rejestrze ogólnym.

${ ./bench/quality.md }

## Zasady projektowania

`ihash` łączy rozpraszanie pojedynczej instrukcji rundy AES z [gxhash](https://docs.rs/gxhash), wielotorowe pasma równoległe z [lanehash](https://crates.io/crates/lanehash) i składanie stanu do jednego rejestru z [foldhash](https://docs.rs/foldhash), gwarantując, że co 16 bajtów wejścia przechodzi co najmniej jedną transformację stanu AES.

W czasie kompilacji stały master-seed generuje przez `SplitMix64` wszystkie stałe rund i 16 początkowych kluczy, spakowane do 64-bajto-wyrównanej, tylko-do-odczytu tablicy stałej `TBL`; dla szybkiej ścieżki bez seeda `TBL` rozwija z góry `sv0 = F(fin_li[6])` i pre-XOR klucze `lane_sv0_li[i] = lane_li[i] ^ sv0`, eliminując rozwijanie seeda przy każdym wywołaniu.

W dalszej części `F(x) = MixColumns(ShiftRows(SubBytes(x)))` oznacza pełną rundę AES bez klucza, `FL(x) = ShiftRows(SubBytes(x))` — ostatnią rundę AES bez mieszania kolumn; `+` oznacza zawijające się dodawanie wektorowe dwóch kanałów 64-bitowych `u64x2::wrapping_add`, a czterokolumnowy klucz długości zapisano jako `lk = [len32; 4]` (przy `> 2048 B` górne 32 bity są składane do `(len as u32) ^ ((len >> 32) as u32)`).

### Wielopoziomowe pochłanianie

| Zakres długości | Liczba pasm równoległych | Struktura wchłaniania i mieszania                                                                                                                                                                                                                                                                                                                                                         |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`      |                        1 | Ładowanie całego bloku `16 B`, podwójne 8B na początku i końcu dla `8..=15 B`, podwójne 4B na początku i końcu dla `4..=7 B`, próbkowanie `[0, len >> 1, len - 1]` dla `1..=3 B`, wektor zerowy dla `0 B`; przy ziarnie najpierw rozwiń `sv = F([seed, seed] ^ c)`, oblicz `u = F(F(b ^ sv) ^ lk)`, następnie wyjście przodozwrotne `lo = F(u) + u`                                       |
| `17..=32 B`     |                        2 | Dwa pasma równoległe wchłaniają początek i koniec 16B, dając `a = F(b0 ^ k0)` oraz `c = F(b1 ^ k1)`; pasmo 0 najpierw miesza `lk`, po jednej rundzie `F` łączy się z pasmem 1: `u = F(F(a ^ lk) ^ c)`, wyjście przodozwrotne `lo = F(u) + u`                                                                                                                                              |
| `33..=64 B`     |                        4 | Cztery pasma równoległe wchłaniają po 32B z początku i końca (`[ptr, ptr+16, end-32, end-16]`), dając `l_i = F(b_i ^ key_i)`, wejście do 4-pasmowego asymetrycznego finalizatora                                                                                                                                                                                                          |
| `65..=128 B`    |                        4 | Pierwsza runda: cztery pasma wchłaniają pierwsze 64B `head[0..4]`; następna runda: pasmo `i` przyjmuje jako wejście symetryczny slot `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) i wchłania jedną rundę `F`; zero dodatkowych rund AES eliminuje różniczkową anihilację rzadkich kluczy i nakładających się bajtów                                                                    |
| `129..=512 B`   |                        4 | `129..=192 B` → szybka ścieżka 3 pasm; pozostałość wchłania wg pasm 64B na przemian w sekwencji normalnej i ze zmianą slotu półszerokości `i ^ 2`; po obsłudze ogona `end - 128` oraz `end - 64` scalenie                                                                                                                                                                                 |
| `513..=2048 B`  |                        8 | Krok 128B, wchłanianie 64B na przemian półgrup; w ogonie w `end - 128` zmiana slotu 32B `i ^ 2`, scalenie do 4 pasm wg `p_i = F(A_i) ^ A_{i+4}` (`A_i` to stan po wchłonięciu w każdym paśmie)                                                                                                                                                                                            |
| `> 2048 B`      |                       16 | Wg pasm 256B na przemian wchłanianie międzygrupowe (zamiana półgrup `lo`/`hi`) i w sekwencji normalnej, zawsze w kolejności rosnących adresów; dla `x86` / `x86_64` przy `> 32 KiB` wyprzedzające pobieranie 768..1152 B do cache L1; w ogonie `end - 256` po wchłonięciu z zamianą grupy dwustopniowe składanie (`m_i = F(A_i) ^ A_{i+8}`, następnie `p_i = F(m_i) ^ m_{i+4}`) do 4 pasm |

### Asymetryczna finalizacja i wyprowadzenie wysokich bitów

Stan 4 torów `[l0, l1, l2, l3]` wchodzi do asymetrycznego finalizatora, który eliminuje liniową eliminację izomorficznych kolumn i rozróżniacz skracania:

1. Tor 0 wykonuje ostatnią rundę bez mieszania kolumn i XOR z torem 2: `q0 = FL(l0 ^ lk) ^ l2` (na `aarch64` jedna instrukcja `aese` zastępuje `aesmc`, na `x86` jedna instrukcja `aesenclast`).
2. Tor 1 po rundzie `F` wykonuje wektorowe dodawanie 64-bitowe z torem 3 i przeplata bajty wysokich i niskich połówek: `q1 = zip_u8(F(l1) + l3)`, rozbijając liniowe zniesienie kolumn i anihilację XOR.
3. Łączenie obu gałęzi i wyjście niskich 128 bitów przez sprzężenie zwrotne Daviesa–Meyera: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Wysoka połowa 256 bitów `hi` jest włączana warunkowo przez generyczną stałą w czasie kompilacji `const HI: bool` (`hash32` / `hash64` / `hash128` przycina ją w czasie kompilacji bez żadnej ceny); wyprowadzane z `lo`, stanu mieszanego `mix` (przy 4 torach finalizator bierze `q1`, `0..=16 B` bierze `sv`, `17..=32 B` bierze wyjście toru 1 — `c`), klucza długości `lk` i stałych finalizatora przez 3 rundy AES łańcuchowo: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Rozszerzone wyjście i strumieniowe szyfrowanie

`hash_xof` i `Stream` biorą 32 bajty wyjścia `hash256` jako węzeł korzeniowy `root`:

- Przesunięcie `0..32` to bezpośrednio kopia lub XOR odpowiadającego wycinka `root`, co gwarantuje spójność przedrostkową bit po bicie z `hash32` / `hash64` / `hash128` / `hash256`.
- Od 32. bajtu, w blokach po 16 bajtów, uruchamiane są 3 rundy uproszczonego AES-CTR: numer bloku `blk = (pos - 32) / 16` buduje licznik `(blk, blk.wrapping_mul(M_CTR))`, z `root` i stałej strumieniowej wywołuje się 3 grupy kluczy rund `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, po 2 rundach `F` i 1 rundzie `FL` końcowym XOR z `rk0` generowany jest wynik.
- Droga sprzętowa wykonuje obliczenia równoległe w 8 strumieniach 128-bitowych (`aarch64` NEON / `x86_64` AES-NI), 4 strumieniach 128-bitowych (32-bitowy `x86`) albo 4 szerokich wektorach (`VAES256` – 8 bloków naraz, `VAES512` – 16 bloków naraz), bezpośrednio wspierając przejścia na dowolny odchyłek.

### Adaptacja sprzętowa i zapas programowy

- Podwójna semantyka fuzji AES: w czasie kompilacji `AesMode` rozróżnia `PreXor` (natywna fuzja makro `aese + aesmc` na `aarch64` oraz skalarowa T-table) od `PostXor` (natywne `aesenc` / `aesenclast` na `x86` / `x86_64`) — kolejność fuzji XOR; pętla gorąca nie wprowadza dodatkowej instrukcji XOR.
- Statyczne wstawianie inline i dysponowanie w czasie wykonania: przy `std` dynamicznie dobiera `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` lub skalarową T-table; na `x86` / `x86_64` z włączonym w kompilacji `+aes,+sse2` zakres `0..=128 B` jest wstawiany inline, a `> 128 B` nadal w czasie wykonania automatycznie eskaluje do szerszego backendu.
- Czysto programowe wektory ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): dla `<= 128 B` stosowane są skalarnie tablice T-table 4×1 KiB wyrównane do 64 bajtów (zob. [soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); dla `129..=2048 B` — blokowanie w pasma 4- lub 8-drogowe; dla `> 2048 B` co 32 grupy w parach pasm rotuje się in-place 16 stanów, obracając 4 grupy po 64 B, aby uniknąć przepełnienia rejestrów; dla strumieniowego wyjścia `>= 64 B` — 3 rundy równoległego SIMD CTR na 4 blokach; na podstawie [fearless_simd](https://docs.rs/fearless_simd) dystrybucja kodu odbywa się bez żadnych warunków kompilacyjnych zależnych od platformy: backendy z tablicami wyszukiwania dla szerokich bajtów (NEON `TBL4`, AVX-512, WASM) wykorzystują pełne tablice S-box; AVX2 / SSE4.2 stosują wieżowe tablice wyszukiwania dla złożonych ciał `GF((2^4)^2)`; w przypadku braku sprzętowej mieszanki bajtów następuje automatyczny powrót do skalarnych tablic T-table, a wyniki są identyczne bit po bicie.

### Stan tabeli haszowej i izolacja seeda

`IHasher` spresowuje stan strumieniowy do pojedynczego 8-bajtowego `u64`: wpisywanie liczb o stałej długości i wycinków `0..=64 B` używa szybkiej ścieżki składanej mnożenia 64×64→128 bit, a wpisywanie wycinków `> 64 B` cofa się do głównej ścieżki AES 64-bitowej (wyjście 128-bitowe `finish_u128` wykonuje dodatkowe składowanie mnożeniowe, by wygenerować wyższe 64 bity).

Po włączeniu `std` metoda `IBuildHasher::default()` wykonuje bezblokową iterację ze złotą proporcją w slotach z nasionami zainicjowanymi przez `RandomState` w kontekście wątkowym, a następnie składa i wyprowadza niezależne nasiona dla każdej tablicy. Dzięki temu, przy zachowaniu 8-bajtowej objętości stanu, chroni przed atakami typu hash flooding obejmującymi wiele kluczy i tablic (testy porównawcze: [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
