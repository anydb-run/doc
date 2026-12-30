## Evaluación de rendimiento

El entorno de evaluación es Apple M2 Max. Se realizaron pruebas reales con el archivo de configuración `bench` (optimización al activar el enlace completo); todas las rutas superaron la verificación de huellas de resultados deterministas, mostrando consistencia.

- Bytes de la muestra original: 338583 B
- Bytes tras la codificación: 78088 B (relación de compresión 0.231, reducción de aprox. 4.33 veces)
- Tamaño de la tabla de símbolos serializada: 1885 B
- Tiempo de entrenamiento de la tabla de símbolos: 1.574 ms
- Throughput de compresión: 573.0 MB/s
- Ruta de descompresión vectorial: 1532.9 MB/s
- Ruta de descompresión escalar: 1210.6 MB/s (aceleración vectorial de 1.27 veces)
