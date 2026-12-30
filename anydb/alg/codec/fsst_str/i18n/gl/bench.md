## Avaliación de rendemento

O entorno de avaliación é un Apple M2 Max, probado en condicións reais co ficheiro de configuración `bench` (optimizado cando se activa a ligazón completa); todos os camiños superan a verificación de coincidencia das pegadas de resultados determinísticos.

- Bytes da mostra orixinal: 338583 B
- Bytes despois de codificar: 78088 B (razón de compresión 0.231, reduce aproximadamente 4.33 veces)
- Tamaño da táboa de símbolos serializada: 1885 B
- Tempo de adestramento da táboa de símbolos: 1.574 ms
- Débito de compresión: 573.0 MB/s
- Camiño vectorial de descompresión: 1532.9 MB/s
- Camiño escalar de descompresión: 1210.6 MB/s (aceleración vectorial de 1.27 veces)
