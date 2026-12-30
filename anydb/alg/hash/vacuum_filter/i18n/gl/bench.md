## Avaliación do rendemento

O entorno de avaliación é Apple M2 Max; medicións reais co perfil `bench` (optimizado ao activar a ligazón completa); taxa de carga 0.9042; non se perdeu ningunha inserción nin eliminación, e os resultados vectoriais e escalares coinciden.

- Ocupación de espazo de `Vf8`: 1.106 B/key (aprox. 8.85 bits/key)
- Rendemento de inserción de `Vf8`: 57.27 M op/s; rendemento de eliminación: 99.28 M op/s
- Consulta puntual con `Vf8`: vectorial 533.10 M op/s, escalar 186.83 M op/s (aceleración de 2.85 veces)
- Consulta por lotes con `Vf8`: vectorial 593.25 M op/s, escalar 209.03 M op/s (aceleración de 2.84 veces)
- Ocupación de espazo de `Vf16`: 2.212 B/key
- Rendemento de inserción de `Vf16`: 55.94 M op/s; rendemento de eliminación: 99.08 M op/s
- Consulta puntual con `Vf16`: vectorial 488.95 M op/s, escalar 144.43 M op/s (aceleración de 3.39 veces)
- Consulta por lotes con `Vf16`: vectorial 530.92 M op/s, escalar 171.24 M op/s (aceleración de 3.10 veces)
