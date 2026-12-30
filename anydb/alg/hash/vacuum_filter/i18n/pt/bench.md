## Avaliação de desempenho

O ambiente de avaliação é o Apple M2 Max, com medições reais usando o perfil de configuração `bench` (otimização para link completo ativado), taxa de carga de 0,9042. Todas as inserções e exclusões ocorreram sem perdas, e os resultados vetoriais e escalares foram consistentes.

- Ocupação de espaço do `Vf8`: 1,106 B/chave (cerca de 8,85 bits/chave)
- Vazão de inserção do `Vf8`: 57,27 M op/s; vazão de exclusão: 99,28 M op/s
- Consulta pontual do `Vf8`: vetor 533,10 M op/s, escalar 186,83 M op/s (aceleração de 2,85×)
- Consulta em lote do `Vf8`: vetor 593,25 M op/s, escalar 209,03 M op/s (aceleração de 2,84×)
- Ocupação de espaço do `Vf16`: 2,212 B/chave
- Vazão de inserção do `Vf16`: 55,94 M op/s; vazão de exclusão: 99,08 M op/s
- Consulta pontual do `Vf16`: vetor 488,95 M op/s, escalar 144,43 M op/s (aceleração de 3,39×)
- Consulta em lote do `Vf16`: vetor 530,92 M op/s, escalar 171,24 M op/s (aceleração de 3,10×)
