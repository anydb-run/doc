Com base em quatro conjuntos de dados do [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`; código de avaliação em [icode_bench](https://atomgit.com/anydb/alg-codec/tree/main/icode_bench)), nas duas plataformas (Apple M2 Max e AMD EPYC), os resultados de média geométrica em comparação com `bitcode 0.6.9` são: redução de 33,2% no volume de codificação bruta (13,4% com `zlib` e 9,2% com `zstd`), aceleração de 1,25x na desserialização e aceleração de 2,15x na recompressão com `zstd`. Para os detalhes completos por cenário, consulte a seção "Detalhes de avaliação de desempenho" no final do documento.

![Comparação da velocidade de serialização, desserialização e compressão com zstd entre plataformas](https://x-0.kdns.fr/_HzA_3SDXkCmo2iYVX_q_OiBzm4fO-yg-Th5AUQfGHU)

![Comparação entre o tamanho da codificação e o tamanho da compressão secundária](https://x-0.kdns.fr/xRaFJZROtt5qwj3Pprayl1um9Fc2f3rRx3X9b5PfLKM)

Razão de aceleração da média geométrica nas duas plataformas (`bitcode / icode`; valores acima de `1.00x` indicam que o `icode` é mais rápido):

| Plataforma | Serialização | Desserialização | Decodificação por empréstimo | Compressão zstd |
| --- | ---: | ---: | ---: | ---: |
| Apple M2 Max (`darwin · aarch64 · NEON`) | 1,13x | 1,35x | 1,14x | 2,12x |
| AMD EPYC (`linux · x86_64 · AVX2`) | 0,87x | 1,17x | 1,02x | 2,19x |
