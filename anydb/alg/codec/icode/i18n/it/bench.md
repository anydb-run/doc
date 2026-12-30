Basandosi sui quattro set di dati di [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`; il codice di valutazione è disponibile in [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), i risultati della media geometrica ottenuti su due piattaforme, Apple M2 Max e AMD EPYC, e confrontati con `bitcode 0.6.9` sono i seguenti: il volume della codifica originale si riduce del 33,2% (`zlib` riduce del 13,4%, `zstd` del 9,2%); la deserializzazione accelera di 1,25x, mentre la seconda compressione con `zstd` accelera di 2,15x. Per i dettagli completi suddivisi per scenario, si veda la sezione «Dettagli della valutazione delle prestazioni» in fondo al documento.

![Confronto delle velocità di serializzazione, deserializzazione e compressione zstd su più piattaforme](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Confronto tra il volume di codifica e il volume di compressione secondaria](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Rapporti di accelerazione medi geometrici su entrambe le piattaforme (`bitcode / icode`; valori superiori a `1,00x` indicano che `icode` è più veloce):

| Piattaforma | Serializzazione | Deserializzazione | Decodifica con prestito | Compressione zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13x | 1,35x | 1,14x | 2,12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87x | 1,17x | 1,02x | 2,19x |
