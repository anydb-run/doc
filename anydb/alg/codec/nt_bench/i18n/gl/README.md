# nt_bench

Cando se avalían bibliotecas de análise e serialización, contar só o tempo empregado non reflicte a presión de memoria que supón a asignación no heap.

`nt_bench` proporciona unha base de comparación para [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) e [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Usando [`nested-text`](https://docs.rs/nested-text) como liña base, mídese de forma simultánea o tempo medio e o número de asignacións no heap por operación.

Antes de rematar a proba, verifícanse de forma cruzada os resultados da deserialización e da serialización de ida e volta, para asegurar que ambas as partes comparadas teñen a mesma semántica.

## Uso

```bash
cargo run --profile bench -p nt_bench
```

As mostras xéranse na memoria: 200 dicionarios aniñados, cada elemento contén dúas cadeas, unha lista de tres elementos e un subdicionario de dúas claves (onde `desc` é un valor multilínea de tres liñas).

Cada operación precálientase 10 veces e despois mídese o tempo durante 200 roldas, imprimindo o tempo medio e o número de asignacións por operación.

## Comparación de rendemento

Medición real en `aarch64`, con `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operación                    | Implementación actual          | [`nested-text`](https://docs.rs/nested-text) | Número de asignacións |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Validación de sintaxe        | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849           |
| Análise en árbore de valores | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849         |
| Deserialización (propia)     | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682       |
| Deserialización (prestada)   | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682         |
| Serialización                | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415           |

O tempo absoluto varía co hardware e cos parámetros de compilación; a comparación de múltiplos é máis orientativa.

## Descrición

- A liña base usa `loads`, `from_str` e `to_string` de `nested-text`, coa mesma configuración de compilación optimizada que este repositorio.
- O número de asignacións cóntase mediante un envoltorio de `GlobalAlloc`; tanto `alloc` como `realloc` contan unha vez.
- As mostras xéranse na memoria, sen ler nin escribir no disco, o que elimina a interferencia da lectura e escritura de ficheiros.
- Antes de rematar, verifícase que os resultados da deserialización das dúas implementacións coinciden, que a versión prestada e a versión con propiedade son idénticas campo por campo, e que a saída serializada se pode analizar de ida e volta.
