# nt_bench

En avaluar biblioteques d'anàlisi sintàctica i serialització, comptar només el temps no reflecteix la pressió de memòria causada per les assignacions al heap.

`nt_bench` proporciona una línia base de contrast per a [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) i [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Amb [`nested-text`](https://docs.rs/nested-text) com a línia base, es mesuren simultàniament el temps mitjà i el nombre d'assignacions al heap per operació.

Abans d'acabar el benchmark, es validen creuadament els resultats del cicle de deserialització i serialització per assegurar la consistència semàntica de les dues parts comparades.

## Ús

```bash
cargo run --profile bench -p nt_bench
```

La mostra es genera en memòria: 200 diccionaris imbricats, cada element conté dues cadenes, una llista de tres elements i un subdiccionari de dues claus (on `desc` és un valor multilínia de tres línies).

Cada operació es preescalfa 10 vegades i després es cronometra durant 200 rondes, imprimint el temps mitjà i el nombre d'assignacions per operació.

## Comparació de rendiment

Mesurat en `aarch64`, amb `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operació                     | Aquesta implementació         | [`nested-text`](https://docs.rs/nested-text) | Nombre d'assignacions |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Validació sintàctica         | 78 µs (`nt_syntax::validate`) | 317 µs (`loads`)                             | 5 vs 13,849           |
| Anàlisi a arbre de valors    | 92 µs (`nt_syntax::parse`)    | 317 µs (`loads`)                             | 812 vs 13,849         |
| Deserialització (possessió)  | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 2,438 vs 17,682       |
| Deserialització (prestament) | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 638 vs 17,682         |
| Serialització                | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                         | 2 vs 10,415           |

El temps absolut varia segons el maquinari i els paràmetres de compilació; la comparació de les proporcions és més útil com a referència.

## Descripció

- La línia base utilitza `loads`, `from_str` i `to_string` de `nested-text`, en la mateixa configuració de compilació optimitzada que aquest repositori.
- El nombre d'assignacions es comptabilitza mitjançant un embolcall de `GlobalAlloc`; tant `alloc` com `realloc` compten una vegada.
- La mostra es genera en memòria, sense llegir ni escriure al disc, per excloure la interferència de les operacions de fitxer.
- Abans d'acabar, es verifica que els resultats de deserialització de les dues implementacions coincideixin, que la versió prestada i la versió amb propietat siguin idèntiques camp per camp, i que la sortida serialitzada es pugui tornar a analitzar en un cicle complet.
