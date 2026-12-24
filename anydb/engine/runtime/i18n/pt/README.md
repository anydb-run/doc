# anydb_runtime

Runtime em cluster independente de protocolo, compartilhado por núcleo. Os front-ends PostgreSQL, MariaDB, Oracle e Valkey compartilham essa camada, evitando que qualquer front-end dependa inversamente de outro pacote de protocolo.

## Que problema ele resolve

Cada núcleo de um nó de computação precisa analisar o Keyspace, abrir diretórios, ler organização e uso, assinar alterações de diretório e avançar os pontos de segurança do GC. Essas capacidades são independentes do protocolo de linha; colocá-las dentro do pacote de protocolo forçaria dependências mútuas entre os motores.

Este crate mantém apenas as partes independentes do protocolo:

- Análise do Keyspace em cinco visões (`<prefix>_sys` e quatro `<prefix>_<engine>`)
- Diretórios, plano organizacional e resumo de uso entre motores
- Assinatura ordenada de alterações de diretório e projeção de invalidação entre núcleos
- Registro de pontos de segurança do PD e avanço da fila de GC de diretórios

## Modo de uso

```rust
use anydb_runtime::{AnyDbConfig, CoreClusterRuntime};
use anydb_base::EngineKind;

let cfg = AnyDbConfig::default();
let runtime = CoreClusterRuntime::new_mock(&cfg, &EngineKind::ALL).await?;
let catalog = runtime.catalog();
```

Clusters reais devem usar `CoreClusterRuntime::connect_real`; as demais interfaces permanecem inalteradas.

## Recursos

- Sem recursos: apenas o caminho real do TiKV/PD
- `mock`: ativa o simulador TiKV/PD em processo, para testes e depuração em máquina única
- `sql`: inclui o ambiente de execução SQL independente de protocolo `SqlRuntimeEnv`, para reutilização por front-ends de dialetos SQL

`mock` não é incluído em builds de lançamento; `sql` introduz apenas contexto de execução, dialetos, tokenização, particionamento e chaves de tupla, sem introduzir qualquer analisador de protocolo.
