# anydb_valkey_proto

Paquete central de codificación e decodificación do protocolo de liña de AnyDB Valkey (Redis), que ofrece análise de fluxos de fotogramas RESP2/RESP3 sen copias, unha estrutura de metadatos con 451 comandos e un gravador de respostas multi-versión.

## Negociación do protocolo e compatibilidade predeterminada con RESP2

- As novas conexións de cliente e as chamadas internas a scripts usan RESP2 como protocolo inicial predeterminado, e alternan a versión da conexión mediante `HELLO 2` / `HELLO 3` e `RESET`.
- `ScriptReply` e o codificador de respostas incorporan regras completas de redución a RESP2: os valores baleiros, booleanos, flotantes de dobre precisión, mapeos, conxuntos, envíos e cadeas verbatim de RESP3 escríbense automaticamente nunha sesión RESP2 segundo as regras de Valkey 9.2 como `$ -1`, `:1 / :0`, cadeas en bloque e arrays planos.
- Tanto os comandos como as cargas útiles dos parámetros manteñen sempre a seguridade binaria (fatixas orixinais `&[u8]`), sen conversións forzadas a UTF-8 nin recortes de caracteres.
