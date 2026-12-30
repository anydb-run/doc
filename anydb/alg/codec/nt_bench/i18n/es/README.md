# nt_bench

Al evaluar bibliotecas de analizadores y serialización, medir solo el tiempo no refleja la presión de memoria causada por las asignaciones del heap.

`nt_bench` proporciona una referencia comparativa para [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) y [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Tomando [`nested-text`](https://docs.rs/nested-text) como línea base, se miden simultáneamente el tiempo promedio y el número de asignaciones de heap por operación.

Antes de finalizar el benchmark, se validan de forma cruzada los resultados del ciclo de deserialización y serialización, asegurando que ambas partes comparadas tengan la misma semántica.

## Uso

```bash
cargo run --profile bench -p nt_bench
```

Las muestras se generan en memoria: 200 diccionarios anidados, cada elemento contiene dos cadenas, una lista de tres elementos y un subdiccionario de dos claves (donde `desc` es un valor multilínea de tres líneas).

Cada operación se precalienta 10 veces primero, luego se cronometran 200 rondas, imprimiendo el tiempo promedio y el número de asignaciones por operación.

## Comparación de rendimiento

Medición real en `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operación                   | Esta implementación            | [`nested-text`](https://docs.rs/nested-text) | Nº de asignaciones |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Validación de sintaxis      | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849        |
| Análisis a árbol de valores | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849      |
| Deserialización (propia)    | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682    |
| Deserialización (prestada)  | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682      |
| Serialización               | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415        |

El tiempo absoluto varía según el hardware y los parámetros de compilación; la comparación relativa de múltiplos es más valiosa como referencia.

## Descripción

- La línea base utiliza `loads`, `from_str` y `to_string` de `nested-text`, con la misma configuración de compilación optimizada que este repositorio.
- El número de asignaciones se contabiliza mediante un envoltorio de `GlobalAlloc`; tanto `alloc` como `realloc` cuentan una vez.
- Las muestras se generan en memoria, sin leer ni escribir en disco, excluyendo la interferencia de lectura y escritura de archivos.
- Antes de finalizar, se verifica que los resultados de deserialización de ambas implementaciones coincidan, que las versiones prestada y propia sean idénticas campo por campo, y que la salida serializada pueda analizarse en un ciclo de ida y vuelta.
