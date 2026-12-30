## Evaluación de rendimiento

El entorno de evaluación es Apple M2 Max, con pruebas reales mediante el archivo de configuración `bench` (optimización al activar el enlace completo), una tasa de carga de 0.9042; no se perdió ningún elemento durante las inserciones y eliminaciones, y los resultados vectoriales y escalares coincidieron.

- Uso de espacio de `Vf8`: 1.106 B/key (aproximadamente 8.85 bits/key)
- Rendimiento de inserción de `Vf8`: 57.27 M op/s; rendimiento de eliminación: 99.28 M op/s
- Consulta puntual de `Vf8`: vectorial 533.10 M op/s, escalar 186.83 M op/s (aceleración de 2.85 veces)
- Consulta por lotes de `Vf8`: vectorial 593.25 M op/s, escalar 209.03 M op/s (aceleración de 2.84 veces)
- Uso de espacio de `Vf16`: 2.212 B/key
- Rendimiento de inserción de `Vf16`: 55.94 M op/s; rendimiento de eliminación: 99.08 M op/s
- Consulta puntual de `Vf16`: vectorial 488.95 M op/s, escalar 144.43 M op/s (aceleración de 3.39 veces)
- Consulta por lotes de `Vf16`: vectorial 530.92 M op/s, escalar 171.24 M op/s (aceleración de 3.10 veces)
