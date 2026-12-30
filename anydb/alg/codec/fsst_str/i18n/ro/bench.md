## Evaluarea performanței

Mediul de testare este Apple M2 Max; măsurători reale efectuate cu fișierul de configurare `bench` (optimizare la activarea legării complete). Toate căile au fost validate prin amprentarea rezultatelor deterministe, confirmând consistența.

- Dimensiunea originală a eșantionului: 338583 B
- Dimensiunea după codificare: 78088 B (raport de compresie 0,231, reducere de aproximativ 4,33 ori)
- Dimensiunea tabelului de simboluri serializat: 1885 B
- Timpul de antrenare a tabelului de simboluri: 1,574 ms
- Debit la compresie: 573,0 MB/s
- Debit pe calea vectorială de decompresie: 1532,9 MB/s
- Debit pe calea scalară de decompresie: 1210,6 MB/s (accelerare vectorială de 1,27 ori)
