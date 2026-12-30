# ihash

Eine plattformübergreifende, kryptografisch nicht geschützte Hash-Bibliothek auf Basis der AES-Rundenfunktion mit Unterstützung für erweiterbare Ausgabe und adressierbare Stromchiffren.

In praxisnahen Tests auf 6 `x86_64`- und `aarch64`-Hosts liegt der Durchsatz bei Slices voller Länge an erster Stelle unter 16 getesteten Algorithmen, `HashMap` an erster Stelle unter den Algorithmen, die die Qualitätstests bestanden haben, und 32 / 64 / 128 / 256 Bit bestehen alle 20 statistischen Qualitätstests von [smhasher3](https://crates.io/crates/smhasher3) ohne einen einzigen Fehlschlag (nicht für kryptografische Zwecke; es wird keine kryptografische Kollisionsresistenz garantiert).

Universelle nicht-kryptografische Hashfunktionen stehen typischerweise vor zwei Arten von technischen Abwägungen:

- Implementierungen, die ausschließlich die Hash-Tabellen-Geschwindigkeit optimieren, garantieren keine plattformübergreifend konsistenten Ergebnisse.
- Implementierungen, die ausschließlich auf Hardware-Instructionsätze ausgelegt sind, lassen sich nicht unter WebAssembly oder Umgebungen ohne AES-Erweiterung kompilieren.

`ihash` bietet präfixkonsistente Digests mit 32 / 64 / 128 / 256 Bit, einen Stream-Schlüsselstrom beliebiger Länge sowie einen 8-Byte-Hashtabellen-Zustand.

Die Ausgabe ist bitweise identisch auf `x86_64`, `x86`, `aarch64`, im eingebauten skalaren T-Table-Backup ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) und bei reiner CPU-Softwarevektorisierung ([fearless_simd](https://docs.rs/fearless_simd)). Unterstützt werden `#![no_std]` und C-ABI-Exporte.

${ ./bench/overview.md }

## Verwendung

Den vollständigen Beispielcode finden Sie in [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs). Ausführungsbefehl:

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

  // Explizite Seed-API befindet sich unter `ihash::seed`.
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

  // Stateful Hasher und HashMap / HashSet im Standard-Stil.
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

  // Optionaler SIMD-Fallback auf reiner CPU (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Kompilierungskonfiguration

Es wird empfohlen, in `.cargo/config.toml` im Projekt- oder Workspace-Stammlverzeichnis die Hardware-AES- und Basis-SIMD-Features zu aktivieren:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Warum muss aktiviert werden?

- Rust wird standardmäßig nur anhand der minimalen gemeinsamen Instruktionssatz-Baseline kompiliert; ohne `+aes` muss die Hardware-AES über eine Laufzeit-Funktionszeigertabelle dispatcht werden, sodass der Compiler sie nicht in die `HashMap`-Probe-Loops und die `<= 128 B`-Kurzschlüssel-Aufrufpunkte einbetten kann.
- Nach Aktivierung können `0..=128 B` cross-crate direkt in native AES-Instruktionen inline eingebettet werden; bei aktivem `std` wird `x86_64` für `> 128 B` weiterhin durch Laufzeit-Erkennung automatisch auf `AVX + AES`, `AVX2 + VAES` oder `AVX-512F + VAES` hochgestuft.
- Hardware-Verbreitung: Intel Westmere (2010), AMD Bulldozer (2011) und spätere `x86_64`-Prozessoren sowie gängige Server- und Desktop-/Mobil-`aarch64`-Prozessoren verfügen nativ über Hardware-AES.
- Umgebungen ohne Hardware-AES: Durch Weglassen von `rustflags` wird automatisch die integrierte skalare T-Table-Fallback-Lösung verwendet; `RISC-V` und `WebAssembly` benötigen keine zusätzliche Konfiguration. Für reine CPU-Software-Vektorbeschleunigung kann das Feature `cpu` aktiviert und `ihash::cpu` aufgerufen werden.

## Schnittstellen

### Standard-Schnittstelle ohne Seed

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; implementiert `std::io::Read` bei aktiviertem `std`
- `IHasher`: `new()`, `finish_u128()`, implementiert `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (unter `std` zufälliger unabhängiger Seed pro Thread, unter `no_std` Fallback-Seed `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (bei aktiviertem `std` auf Basis von `hashbrown` bereitgestellt; unterstützt `new()` und `with_capacity(cap)`)

### Module mit explizitem Seed

Bei Übergabe eines festen `u64`-Seeds die entsprechenden Funktionen unter `ihash::seed` aufrufen:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (abgeleitet aus `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (die letzten beiden erfordern `std`)

### Reiner Software-Fallback und C-Schnittstellen

- `ihash::cpu` (Feature `cpu` erforderlich): spiegelt alle Funktionen des Root-Moduls, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (erfordert `std`, nutzt `HashMapExt` / `HashSetExt` des Root-Moduls) sowie das `cpu::seed`-Untermodul und stellt für Free-Funktionen, `Stream`, `IHasher`, `IBuildHasher` und Seed-basierte Sammelkonstruktion Einpunkte `*_with_level`, `with_level` und `from_root_with_level` mit angegebenem `fearless_simd::Level` bereit.
- `ihash::c` (erfordert das Feature `c`): Exportiert C-ABI-Symbole, die mit der Header-Datei [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) übereinstimmen (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` sowie die entsprechenden `*_seed`-Einstiegspunkte). Eine statische Bibliothek lässt sich mit `cargo rustc -p ihash --release --features c --crate-type staticlib` erstellen.

## Feature-Flags

- `std` (standardmäßig aktiviert): aktiviert `HashMap` / `HashSet`, Laufzeit-Instruktionssatz-Dispatch, `std::io::Read` und zufällige Hash-Tabellen-Seeds pro Thread. Nach Deaktivierung befindet man sich in einer `#![no_std]`-Umgebung.
- `cpu`：aktiviert die reine Software-Fallback-Implementierung `ihash::cpu` mit AES + SIMD.
- `c`：exportiert die stabilen C-ABI-Symbole von `ihash::c`.

## Erweiterter Output und adressierbare Ströme

### Prefix-Konsistenz und Zufallspositionierung

Traditionelle Hashes liefern nur Integer fester Länge; für zusätzliche Pseudozufallsbytes muss häufig mit Salz neu berechnet werden. `ihash` erweitert die Ausgabe zu einem Byte-Stream beliebiger Länge:

- Bitgenaue Prefix-Übereinstimmung: `hash32`, `hash64`, `hash128`, `hash256` sind jeweils bitgenau mit den ersten 4, 8, 16 bzw. 32 Bytes der Ausgabe von `hash_xof` und `Stream` identisch; Multi-Bitbreiten-Zusammenfassungen derselben Eingabe können in einem Schritt extrahiert werden, ohne neu berechnet zu werden.
- Konstante-Zeit-Positionierung: `Stream::seek(pos)` berechnet direkt anhand der Blocknummer den Schlüsselstrom für eine beliebige Byte-Offset oder führt eine XOR-Dekodierung an Ort und Stelle aus, ohne vorangehende Bytes sequenziell erzeugen zu müssen.

### Anwendungsfälle

- Mehrere Parametergruppen aus einer einzigen Hash-Summe ableiten: `hash256` einmal berechnen oder `hash_xof` einlesen und daraus mehrere Indexgruppen, Gewichtstabellen oder Initialisierungsvektoren für Bloom-Filter abschneiden.
- Gesplittete Streaming-Verschleierung und paralleles Lesen: Mehrere Threads halten denselben 256-Bit-Root-Knoten, `seek` zu ihren jeweiligen Offsets und führen `xor_keystream` parallel aus.
- Deterministisches Lasttesting und Korpusgenerierung: Über `Stream` wird GB-großes reproduzierbares Pseudozufalls-Lastdaten gestreamt, ohne dass eine komplette Speichervorbereitung erforderlich ist.

`Stream` ist für Hochgeschwindigkeits-Non-Crypto-Stream-Verschleierungsszenarien konzipiert; bei Bedarf an kryptografischer Vertraulichkeit und Angriffssicherheit sollten Standard-Kryptografie-Suites verwendet werden.

## Vergleich bei der Auswahl

Bei der Auswahl müssen neben dem Durchsatz auch die Ausgabebreite, die plattformübergreifende Konsistenz und die Größe der Struktur bewertet werden.

### Ausgabebreite und Streaming-Erweiterung

| Algorithmus | Ausgabe-Bitbreite   | erweiterte Ausgabe | randome Positionierung im Ausgabestream |
| -------- | ------------------- | -------- | -------------- |
| ihash       | 32 / 64 / 128 / 256 | Untersützt         | Untersützt                              |
| gxhash      | 32 / 64 / 128       | Nicht unterstützt  | Nicht unterstützt                       |
| lanehash    | 64 / 128            | Nicht unterstützt  | Nicht unterstützt                       |
| xxh3        | 64 / 128            | Nicht unterstützt  | Nicht unterstützt                       |
| foldhash    | 64                  | Nicht unterstützt  | Nicht unterstützt                       |
| ahash       | 64                  | Nicht unterstützt  | Nicht unterstützt                       |
| fxhash      | 32 / 64             | Nicht unterstützt  | Nicht unterstützt                       |

32 / 64 Bit eignen sich für In-Memory-Hash-Tabellen und Split-Modulo; für persistente Content-Adressierung, Chunk-De-duplizierung oder Objekt-Caches auf Milliarden-Skala werden 128 / 256 Bit empfohlen.

`ihash` schneidet die oberen Halbbereiche-Runden über Compile-Time-Konstanten-Generics ab, sodass Kurz-Hash-Aufrufe ohne zusätzlichen Runden-Overhead auskommen.

### Plattformübergreifende Konsistenz und Laufzeitumgebung

| Algorithmus | plattformübergreifend konsistent                              | kein hardware-AES-Fallback | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash       | Hardware / Software-Implementierung / Skalar                  | Untersützt                 | Untersützt   |
| gxhash      | konsistent zwischen Hardware innerhalb derselben Hauptversion | Kompilierungsfehler        | Untersützt   |
| lanehash    | plattformübergreifend konsistent                              | Untersützt                 | Untersützt   |
| xxh3        | plattformübergreifend konsistent                              | Untersützt                 | Untersützt   |
| foldhash    | nicht garantiert                                              | Untersützt                 | Untersützt   |
| ahash       | nicht garantiert                                              | Untersützt                 | Untersützt   |
| fxhash      | nicht garantiert                                              | Untersützt                 | Untersützt   |

`foldhash`, `ahash` und `fxhash` sind auf In-Memory-Hash-Tabellen in einem einzelnen Prozess ausgerichtet und garantieren keine architekturübergreifende Hash-Übereinstimmung; für persistente Index-Verifikation und Cross-Platform-Cache-Splits ist plattformübergreifende Bit-Identität erforderlich.

### Zustandsgröße und Hash-Tabellen-Overhead

Im Folgenden die Strukturgrößen der Streaming-Hasher und Tabellen-Seed-Zustände der einzelnen Bibliotheken auf 64-Bit-Zielen (Einheit: Bytes; bei `ahash` beträgt der Streaming-Zustand im Software-Fallback 32 Bytes, bei aktiviertem Hardware-AES auf `x86_64` 48 Bytes; bei `xxh3` steigen bei benutzerdefiniertem Seed/Schlüssel Konstruktor und Streaming-Zustand auf 216 bzw. 576 Bytes):

| Algorithmus | Streaming-Status | Seed-Status für Tabellen |
| -------- | -------: | ---------: |
| ihash       |                8 |                        8 |
| gxhash      |               16 |                       16 |
| lanehash    |               48 |                       24 |
| xxh3        |              384 |                        0 |
| foldhash    |               48 |                        8 |
| ahash       |               32 |                       32 |
| fxhash      |                8 |                        0 |
| std         |               72 |                       16 |

`IBuildHasher` und `IHasher` belegen jeweils nur 8 Bytes; bei der Pflege einer großen Anzahl kleiner Tabellen sinkt der Metadaten-Speicherbedarf, und der Hot-Path kann direkt in einem einzelnen 64-Bit-Allzweckregister gehalten werden.

${ ./bench/quality.md }

## Designprinzipien

`ihash` kombiniert die Einzel-Instruktion-AES-Rundenfunktions-Diffusion aus [gxhash](https://docs.rs/gxhash), die Multi-Lane-Parallel-Stripes aus [lanehash](https://crates.io/crates/lanehash) und die Einzel-Register-Zustandsfaltung aus [foldhash](https://docs.rs/foldhash), um sicherzustellen, dass jede 16-Byte-Eingabe mindestens eine AES-Zustandstransformation durchläuft.

Zur Kompilierungszeit werden alle Rundenkonstanten und 16 Lane-Initialschlüssel aus einem festen Hauptschluessel über `SplitMix64` generiert und in einer 64-Byte-alignierten, read-only Konstantentabelle `TBL` gepackt; für den Seed-los-Fast-Path werden in `TBL` `sv0 = F(fin_li[6])` und der vorgemischte XOR-Schlüssel `lane_sv0_li[i] = lane_li[i] ^ sv0` vorab ausgerechnet, um die Seed-Expansion bei jedem Aufruf zu eliminieren.

Im Folgenden steht `F(x) = MixColumns(ShiftRows(SubBytes(x)))` für eine vollständige keylose AES-Runde, `FL(x) = ShiftRows(SubBytes(x))` für die AES-Endrunde ohne Spaltenmischung, `+` für die umlaufende Vektoraddition `u64x2::wrapping_add` über zwei 64-Bit-Kanäle, und der vier-spaltige Längen-Schlüssel wird als `lk = [len32; 4]` bezeichnet (bei `> 2048 B` werden die oberen 32 Bits zu `(len as u32) ^ ((len >> 32) as u32)` gefaltet).

### Gestufte Absorption

| Längenbereich  | Parallelität | Absorptions- und Mischstruktur                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |            1 | `16 B` Gesamtblock wird geladen, `8..=15 B` doppelte 8-B-Blöcke am Anfang und Ende, `4..=7 B` doppelte 4-B-Blöcke am Anfang und Ende, `1..=3 B` die Werte `[0, len >> 1, len - 1]` werden genommen, `0 B` der Nullvektor wird verwendet; wenn ein Seed vorhanden ist, wird zunächst `sv = F([seed, seed] ^ c)` expandiert, dann wird `u = F(F(b ^ sv) ^ lk)` berechnet und über die Vorwärtskopplung `lo = F(u) + u` ausgegeben                                        |
| `17..=32 B`    |            2 | Zwei parallele Pfade absorbieren die ersten und letzten 16 B, um `a = F(b0 ^ k0)` und `c = F(b1 ^ k1)` zu erhalten; Pfad 0 mischt zunächst `lk` ein, durchläuft eine Runde `F` und wird dann mit Pfad 1 zusammengeführt: `u = F(F(a ^ lk) ^ c)`, Vorwärtskopplungsausgabe `lo = F(u) + u`                                                                                                                                                                              |
| `33..=64 B`    |            4 | Vier parallele Pfade absorbieren jeweils 32 B am Anfang und am Ende (`[ptr, ptr+16, end-32, end-16]`), um `l_i = F(b_i ^ key_i)` zu erhalten, und treten dann in einen 4-Pfad-asymmetrischen Terminator ein                                                                                                                                                                                                                                                            |
| `65..=128 B`   |            4 | In der ersten Runde absorbieren vier Pfade die ersten 64 B `head[0..4]`; in der zweiten Runde nimmt der `i`-te Pfad den symmetrischen Slot `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) als Eingabe und absorbiert eine Runde `F`; keine zusätzlichen AES-Runden, um die Absorption von spärlichen Schlüsseln und die Aufhebung von überlappenden Byte-Differenzen zu eliminieren                                                                                   |
| `129..=512 B`  |            4 | `129..=192 B` verwendet den 3-Streifen-Schnellpfad; der Rest wird in 64-B-Streifen abwechselnd in reiner Reihenfolge und mit Halbbreiten-Slotwechsel `i ^ 2` absorbiert, der Endabschnitt wird nach der Verarbeitung von `end - 128` und `end - 64` zusammengeführt                                                                                                                                                                                                    |
| `513..=2048 B` |            8 | Absorption in 128-B-Schritten mit abwechselnden 64-B-Halbgruppen, der Endabschnitt führt bei `end - 128` einen 32-B-Slotwechsel `i ^ 2` durch und fasst nach `p_i = F(A_i) ^ A_{i+4}` (`A_i` ist der Status nach Absorption auf jedem Pfad) zu 4 Pfaden zusammen                                                                                                                                                                                                       |
| `> 2048 B`     |           16 | Absorption in 256-B-Streifen mit abwechselnden Gruppenwechseln (`lo`/`hi` tauschen Halbgruppen) und in reiner Reihenfolge, wobei stets in aufsteigender Adressenreihenfolge gelesen wird; `x86` / `x86_64` führt bei `> 32 KiB` eine Vorab-Lesung der L1-Cache in 768..1152 B durch; der Endabschnitt wechselt bei `end - 256` die Gruppe zur Absorption und faltet dann in zwei Stufen (`m_i = F(A_i) ^ A_{i+8}`, dann `p_i = F(m_i) ^ m_{i+4}`) auf 4 Pfade herunter |

### Asymmetrische Terminierung und High-Bit-Ableitung

Die 4-Lane-Zustände `[l0, l1, l2, l3]` durchlaufen den asymmetrischen Terminator zur Eliminierung von isomorphen Spalten-Linear-Annihilation und Truncation-Diskriminierung:

1. Lane 0 führt die Endrunde ohne Spaltenmischung aus und XOR mit Lane 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64`: eine `aese`, spart `aesmc`; `x86`: eine `aesenclast`).
2. Lane 1 durchläuft eine Runde `F`, dann 64-Bit-Vektoraddition mit Lane 3 und Byte-Interleave von High-/Low-Halbbereichen: `q1 = zip_u8(F(l1) + l3)`, bricht Spalten-Ausrichtung und XOR-Annihilation auf.
3. Die beiden Zweige werden zusammengeführt und über arithmetische Davies-Meyer-Feedforward die unteren 128 Bits ausgegeben: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Der 256-Bit-oberen Halbbereich `hi` wird über den Compile-Time-Konstanten-Generics `const HI: bool` bedarfsgesteuert aktiviert (null-Overhead-Cut bei `hash32` / `hash64` / `hash128` zur Compile-Time); abgeleitet aus `lo`, dem Mix-Zustand `mix` (4-Lane-Ende nimmt `q1`, `0..=16 B` nimmt `sv`, `17..=32 B` nimmt Lane-1-Ausgabe `c`), dem Längen-Schlüssel `lk` und den Terminator-Konstanten über 3 serielle AES-Runden: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Erweiterte Ausgabe und Stromchiffre

`hash_xof` und `Stream` verwenden die 32 Bytes der `hash256`-Ausgabe als Root-Knoten `root`:

- Offsets `0..32` kopieren oder XOR die entsprechende `root`-Slice direkt und garantieren damit bitgenaue Prefix-Konsistenz mit `hash32` / `hash64` / `hash128` / `hash256`.
- Ab dem 32. Byte werden 16-Byte-Blöcke mit einem vereinfachten AES-CTR über 3 Runden verarbeitet: Die Blocknummer `blk = (pos - 32) / 16` bildet den Zähler `(blk, blk.wrapping_mul(M_CTR))`; aus `root` und den Stream-Konstanten werden 3 Rundenschlüssel abgeleitet: `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`. Nach 2 Runden `F` und 1 Runde `FL` wird die Ausgabe abschließend mit `rk0` XOR-verknüpft.
- Der Hardware-Pfad berechnet parallel mit 8 Lanes à 128 Bit (`aarch64` NEON / `x86_64` AES-NI), 4 Lanes à 128 Bit (32-Bit-`x86`) oder 4 breiten Vektoren (`VAES256` mit jeweils 8 Blöcken, `VAES512` mit jeweils 16 Blöcken) und unterstützt direkt Sprünge an beliebige Offsets.

### Hardware-Unterstützung und Software-Fallback

- Dual-Semantik-AES-Fusion: Zur Compile-Time wird über `AesMode` zwischen `PreXor` (natives `aarch64` `aese + aesmc` Macro-Fusion und skalare T-Table) und `PostXor` (natives `x86` / `x86_64` `aesenc` / `aesenclast`) in der XOR-Fusion-Reihenfolge unterschieden; der Hot-Loop führt keine zusätzlichen XOR-Instruktionen ein.
- Statische Inlining und Laufzeit-Dispatch: Unter `std` wird bedarfsweise auf `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` oder skalare T-Table dispatcht; bei `x86` / `x86_64` mit aktivierten `+aes,+sse2` zur Compile-Time wird `0..=128 B` direkt inline, während `> 128 B` weiterhin durch Laufzeit-Erkennung automatisch auf breitere Backends hochgestuft wird.
- Reine Softwarevektorisierung ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): Bei `<= 128 B` wird eine 64-Byte-ausgerichtete 4×1-KiB-skalare T-Table verwendet ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); bei `129..=2048 B` erfolgt eine 4- bzw. 8-Wege-Streifenpartitionierung; bei `> 2048 B` werden pro Batch 32 Gruppen mit zwei Streifen über 4 Gruppen von 64-B-Zustandsslices in-place rotiert, um 16 Zustandswege voranzutreiben und Registerüberlauf zu vermeiden; bei `>= 64 B` erfolgt die Streaming-Ausgabe über 4 parallele Blöcke in 3 SIMD-CTR-Runden. Die bedingte Kompilierung ohne Plattformabzweigung basiert auf [fearless_simd](https://docs.rs/fearless_simd): Backends für breite Byte-Tabellen (NEON `TBL4`, AVX-512, WASM) verwenden vollständige S-Box-Tabellen, während AVX2 / SSE4.2 eine turmartige Kompositfeld-Tabelle über `GF((2^4)^2)` nutzen. Fehlt eine Hardware-Byte-Shuffling-Einheit, wird automatisch auf die skalare T-Table zurückgegriffen; die Ergebnisse sind bitweise identisch.

### Hash-Tabellen-Zustand und Seed-Isolierung

`IHasher` komprimiert den Streaming-Zustand auf ein einzelnes 8-Byte-`u64`: Fixed-Size-Integer und `0..=64 B`-Slice-Write nutzen den 64×64→128-Bit-Faltungsmultiplikation-Fast-Path, `> 64 B`-Slice-Write fallen auf den primären AES-64-Bit-Path zurück (128-Bit-Ausgabe `finish_u128` führt eine weitere Faltungsmultiplikation auf den Zustand aus, um die oberen 64 Bits zu erzeugen).

Bei aktiviertem `std` führt `IBuildHasher::default()` einen sperrenfreien Schritt nach dem goldenen Schnitt aus einem mit thread-lokalem `RandomState` initialisierten Seed-Slot aus und leitet per Faltung einen unabhängigen Seed pro Tabelle ab. So wird bei einem Zustandsvolumen von nur 8 Byte eine Hash-Flut über Schlüssel und Tabellen hinweg unterbunden (Vergleichstest siehe [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
