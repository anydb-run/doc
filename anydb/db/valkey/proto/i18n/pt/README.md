# anydb_valkey_proto

Pacote central de codificação/decodificação do protocolo de linha AnyDB Valkey (Redis), que oferece análise de frames RESP2/RESP3 com streaming e zero cópia, estrutura de metadados para 451 comandos e gravador de respostas multi-versão.

## Negociação de protocolo e compatibilidade padrão com RESP2

- Novas conexões de cliente e chamadas internas de scripts usam RESP2 como protocolo inicial padrão, alternando a versão da conexão por meio de `HELLO 2` / `HELLO 3` e `RESET`.
- O `ScriptReply` e o codificador de respostas incluem regras completas de downgrade para RESP2: valores nulos, booleanos, floats de dupla precisão, mapeamentos, conjuntos, envios e strings com prefixo de RESP3 são automaticamente convertidos em `$ -1`, `:1 / :0`, strings em lote e arrays planos em sessões RESP2, seguindo as regras do Valkey 9.2.
- Comandos e cargas úteis de parâmetros permanecem inteiramente seguros para dados binários (fatias brutas de `&[u8]`), sem conversão forçada para UTF-8 nem truncamento de caracteres.
