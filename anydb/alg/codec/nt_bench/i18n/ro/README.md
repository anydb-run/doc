# nt_bench

La evaluarea parserului și a bibliotecii de serializare, măsurarea exclusiv a timpului de execuție nu reflectă presiunea de memorie generată de alocările din heap.

`nt_bench` furnizează un benchmark comparativ pentru [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) și [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Având [`nested-text`](https://docs.rs/nested-text) ca linie de bază, se măsoară simultan timpul mediu de execuție și numărul de alocări din heap pe operație.

Înainte de finalizarea benchmark-ului, se validează încrucișat rezultatele de deserializare și ale round-trip-ului de serializare, asigurând coerența semantică a ambelor părți comparate.

## Utilizare

```bash
cargo run --profile bench -p nt_bench
```

Eșantioanele sunt generate în memorie: 200 de dicționare imbricate, fiecare conținând două șiruri de caractere, o listă cu trei elemente și un sub-dicționar cu două chei (în care `desc` este o valoare multi-linieră cu trei linii).

Fiecare operație este preîncălzită de 10 ori, apoi cronometrată în 200 de runde, afișându-se timpul mediu de execuție și numărul de alocări pe operație.

## Comparație de performanță

Testat pe `aarch64`, cu `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operație                    | Implementarea curentă          | [`nested-text`](https://docs.rs/nested-text) | Număr alocări   |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Validare sintaxă            | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849     |
| Parsare în arbore de valori | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849   |
| Deserializare (proprietate) | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682 |
| Deserializare (împrumut)    | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682   |
| Serializare                 | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415     |

Timpul absolut variază în funcție de hardware și de parametrii de compilare; compararea factorilor relativ este mai informativă.

## Descriere

- Liniile de bază folosesc `loads`, `from_str` și `to_string` din `nested-text`, în aceeași configurație de build optimizat ca repository-ul curent.
- Numărul de alocări este contorizat printr-un wrapper `GlobalAlloc`; atât `alloc`, cât și `realloc` sunt numărate ca o alocare.
- Eșantioanele sunt generate în memorie, fără citire/scriere pe disc, eliminând interferența operațiilor de fișiere.
- Înainte de finalizare, se verifică că rezultatele de deserializare ale celor două implementări sunt identice, că varianta cu împrumut și cea cu ownership sunt identice câmp cu câmp, și că ieșirea de serializare poate fi reparsată în round-trip.
