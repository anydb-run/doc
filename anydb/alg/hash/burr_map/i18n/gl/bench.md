## Avaliación do rendemento

O entorno de avaliación é o Apple M2 Max; as probas reais fanse co perfil de configuración `bench` (optimización ao activar a ligazón completa) e, cunha mostra de cen mil claves, todos os resultados vectoriais e escalares son coincidentes.

- Valores de 8 bits (`bits=8`): 8.2557 bits/key, sobrecarga adicional 0.03196, construción 15.92 ms
- Consulta puntual con valores de 8 bits: vector 162.65 M op/s, escalar 21.64 M op/s (aceleración de 7.52 veces)
- Consulta por lotes con valores de 8 bits: vector 184.05 M op/s, escalar 21.96 M op/s (aceleración de 8.38 veces)
- Valores de 32 bits (`bits=32`): 32.6283 bits/key, sobrecarga adicional 0.01964, construción 10.83 ms
- Consulta puntual con valores de 32 bits: vector 67.66 M op/s, escalar 20.95 M op/s (aceleración de 3.23 veces)
- Consulta por lotes con valores de 32 bits: vector 85.45 M op/s, escalar 20.69 M op/s (aceleración de 4.13 veces)
