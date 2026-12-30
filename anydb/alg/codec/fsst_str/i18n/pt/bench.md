## Avaliação de desempenho

O ambiente de avaliação é o Apple M2 Max, com medições reais usando o perfil de configuração `bench` (otimização com linkagem completa); todos os caminhos tiveram a consistência do fingerprint dos resultados determinísticos verificada.

- Bytes da amostra original: 338583 B
- Bytes após codificação: 78088 B (razão de compressão 0,231, redução de ~4,33×)
- Tamanho da tabela de símbolos serializada: 1885 B
- Tempo de treinamento da tabela de símbolos: 1,574 ms
- Taxa de compressão: 573,0 MB/s
- Rota vetorial de descompressão: 1532,9 MB/s
- Rota escalar de descompressão: 1210,6 MB/s (aceleração vetorial de 1,27×)
