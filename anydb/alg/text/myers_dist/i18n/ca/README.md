# myers_dist

Biblioteca de distància d'edició bit a bit de Myers i distància de Levenshtein ponderada en franja d'Ukkonen compatible amb `no_std`, amb separació compartida de prefixos i sufixos integrada mitjançant [fearless_simd](https://crates.io/crates/fearless_simd).

En els escenaris de cost unitari s'utilitza la via bit a bit de Myers; en els escenaris amb pesos personalitzats no negatius i truncament per llindar, s'utilitza la programació dinàmica asimètrica en franja d'Ukkonen. La semàntica coincideix amb `levenshtein` i `levenshtein_less_equal` de PostgreSQL.

## Avaluació de rendiment

L'entorn d'avaluació és un Apple M2 Max. S'han dut a terme proves reals amb el fitxer de configuració `bench` (amb optimitzacions activades quan s'habilita l'enllaç complet); totes les vies han passat la verificació de coherència d'empremtes.

- Longitud ASCII 16: Myers, 63,12 ns; programació dinàmica escalar, 250,68 ns (acceleració de 3,97 vegades)
- Longitud ASCII 64: Myers, 277,41 ns; programació dinàmica escalar, 3581,13 ns (acceleració de 12,
- Longitud ASCII 128: Myers 857.79 ns, programació dinàmica escalar 18604.90 ns (acceleració de 21.69 vegades)
- Longitud ASCII 255: Myers 2176.60 ns, programació dinàmica escalar 69448.55 ns (acceleració de 31.91 vegades)
- Longitud Unicode 16: tall de caràcters 80.02 ns, cadena 122.71 ns, programació dinàmica escalar 337.07 ns (acceleració de 4.21 vegades)
- Longitud Unicode 64: tall de caràcters 369.12 ns, cadena 650.58 ns, programació dinàmica escalar 4393.22 ns (acceleració de 11.90 vegades)
- Longitud Unicode 128: tall de caràcters 1620.96 ns, cadena 1163.87 ns, programació dinàmica escalar 18795.30 ns (acceleració de 11.60 vegades)
- Longitud Unicode 255: tall de caràcters 3309.11 ns, cadena 4949.59 ns, programació dinàmica escalar 72872.69 ns (acceleració de 22.02 vegades)
- Prefix compartit de 256 bytes (desajust a la posició 240): camí vectorial 6.69 ns, camí escalar 95.93 ns (acceleració de 14.33 vegades)

## Característiques

- El prefix i el sufix compartits es separen prèviament mitjançant SIMD; les cadenes UTF-8 convergeixen segons els límits de caràcters, reduint la longitud del càlcul central
- Per a costos unitaris s'utilitza l'algorisme bit-paral·lel de Myers: les entrades curtes segueixen el camí d'una sola paraula, les entrades mitjanes utilitzen blocs de diverses paraules a la pila, i les entrades molt llargues fan servir assignació en heap quan s'activa `alloc`
- Admet pesos arbitraris no negatius per a insercions, supressions i substitucions amb truncament per llindar; limita l'amplada de banda segons el desplaçament real de la diagonal i gestiona correctament els costos nuls i els pesos asimètrics
- Implementació Rust purament segura, sense cap `unsafe`; fins i tot amb `alloc` desactivat, pot executar-se sense assignacions dins la capacitat de la pila

## Exemple d'ús

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Distància d'edició de bytes amb cost unitari (Myers bit-paral·lel).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Longituds del prefix i el sufix compartits mitjançant SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Distància d'edició Unicode de cadenes UTF-8.
  let d_uni = try_edit_str("prefix de prova_甲乙丙_sufix", "prefix de prova_甲丁丙戊_sufix").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Distància de Levenshtein ponderada, alineada amb la semàntica de PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Rebutja pesos negatius.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Documentació de la interfície

- `Cost`: estructura de pesos d'operació no negatius, que inclou els camps `ins`, `del` i `sub`, així com `UNIT`, `new`, `try_new` i `is_unit`
- `Error`: enumeració d'errors que abasta `NegativeCost`, `InputTooLong` i `Overflow`; implementa `Display` i `core::error::Error`
- `edit_bytes`: distància d'edició de talls de bytes amb cost unitari (requereix activar la característica `alloc`)
- `try_edit_bytes`, `try_edit_chars` i `try_edit_str`: distàncies d'edició amb cost unitari que poden retornar errors; admeten crides `no_std` sense assignacions
- `try_distance_bytes`, `try_distance_chars` i `try_distance_str`: distàncies d'edició ponderades exactes amb pesos arbitraris no negatius
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal` i `try_distance_str_less_equal`: distàncies d'edició ponderades amb truncament per llindar; retornen `min(distance, max_d + 1)`
- `common_prefix_len` i `common_suffix_len`: calculen, mitjançant instruccions vectorials, la longitud del prefixe i del sufix compartits de bytes més llargs
