## Avaliação de desempenho

O ambiente de avaliação é o Apple M2 Max, com medições reais utilizando o perfil de configuração `bench` (com otimização ativada para linkagem completa). Para uma amostra de cem mil chaves, os resultados vetoriais e escalares são todos consistentes.

- Valores de 8 bits (`bits=8`): 8.2557 bits/chave, sobrecarga adicional de 0.03196, construção 15.92 ms
- Consulta pontual com valores de 8 bits: vetor 162.65 M op/s, escalar 21.64 M op/s (aceleração de 7.52×)
- Consulta em lote com valores de 8 bits: vetor 184.05 M op/s, escalar 21.96 M op/s (aceleração de 8.38×)
- Valores de 32 bits (`bits=32`): 32.6283 bits/chave, sobrecarga adicional de 0.01964, construção 10.83 ms
- Consulta pontual com valores de 32 bits: vetor 67.66 M op/s, escalar 20.95 M op/s (aceleração de 3.23×)
- Consulta em lote com valores de 32 bits: vetor 85.45 M op/s, escalar 20.69 M op/s (aceleração de 4.13×)
