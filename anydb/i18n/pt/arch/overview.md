# Visão Geral da Arquitetura

O AnyDB integra o acesso a protocolos, o runtime de funções, o banco de dados relacional e o armazenamento de objetos com codificação de apagamento em uma mesma base de processo, podendo ser dividido sob demanda em nós de papel com escala independente.

```mermaid
flowchart TD
  subgraph app["Runtime de funções e serviços de extensão"]
    direction LR
    WEB["DNS / Certificados / E-mail<br>Ativados sob demanda"]
    WK["Runtime de funções<br>workerd embutido"]
    CRON["Tarefas agendadas<br>pg_cron / gatilhos"]
  end

  subgraph db["Camada de banco de dados e interfaces"]
    direction LR
    PG["Protocolo PostgreSQL<br>pgvector / busca de texto completo"]
    KV["Chave-valor distribuído e transações<br>LSM / cache híbrido em dois níveis"]
    S3["Gateway de objetos S3<br>9000"]
  end

  subgraph obj["Camada de armazenamento de objetos"]
    direction LR
    OBJ[("Armazenamento de objetos com codificação de apagamento<br>Compressão hierárquica / expansão a quente online")]
    CON["Consenso QuePaxa<br>Rotreamento MementoHash"]
  end

  subgraph base["Motor de baixo nível"]
    direction LR
    HIO["Runtime assíncrono hio<br>io_uring / fixação em núcleo / hibernação de conexões"]
    DISK["Mídia de armazenamento<br>Directório local / NVMe em bruto no Linux"]
  end

  WEB --> WK
  CRON -. Ativação .-> WK
  WK ==>|Leitura/escrita SQL| PG
  WK ==>|Leitura/escrita de objetos| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Membros topológicos .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Navegação da documentação por camadas

- [Camada de armazenamento de objetos](./storage.md): compatibilidade com o protocolo S3, codificação de apagamento, compressão hierárquica, expansão a quente, roteamento por consenso e gravação direta em disco cru.
- [Camada de banco de dados relacional](./db.md): compatibilidade com PostgreSQL, motor de chave-valor orientado a armazenamento de objetos, cache em dois níveis, computação sem estado e transações distribuídas.
- [Runtime de funções e serviços de extensão](./runtime.md): runtime de funções `workerd` embutido, tarefas agendadas distribuídas, e-mail, certificados e resolução de nomes de domínio.

## Como as camadas se integram

A separação em camadas não implica múltiplos conjuntos de microsserviços fazendo encaminhamentos mútuos. O AnyDB integra todas as capacidades em um todo coeso por meio de dois mecanismos.

- Conexão direta no mesmo processo e comutação transparente entre nós:

  Em implantação em um único host, as camadas fazem chamadas diretas dentro do mesmo processo, sem sobrecarga de serialização de rede.

  Após a divisão em múltiplas máquinas, o mesmo conjunto de interfaces comuta automaticamente para chamadas de rede QUIC entre nós (na rede interna, criptografia desativada por padrão + verificação CRC32C para reduzir sobrecarga; ao trafegar pela rede pública, autenticação com TLS bidirecional habilitada), mantendo a lógica de camada superior inalterada.

- Recorte sob demanda e orquestração de papéis por diretório:

  O servidor suporta o recorte de módulos em tempo de compilação; em tempo de execução, basta colocar o arquivo `.nt` correspondente no diretório de configuração para definir o papel do host local.

  A mesma imagem pode iniciar um nó único omnifuncional ou ser dividida em nó de armazenamento puro, nó de testemunha de consenso, nó de compactação em segundo plano ou gateway de protocolo sem estado.

## Governança multilocatário

Um mecanismo de multilocatário unificado permeia todos os protocolos, permitindo que um grande número de organizações compartilhe com segurança o mesmo cluster.

- Isolamento leve: espaços de dados e permissões são isolados por organização e banco de dados; organizações ociosas ocupam quase nenhuma thread ou memória residente.
- Tempo limite e quotas: suporte a limites de tempo em quatro níveis — organização, banco de dados, papel e sessão — com restrição unificada de quotas de recursos para PostgreSQL e S3.
- Medição em tempo real: estatísticas contínuas de uso de computação, leitura/escrita e armazenamento por organização, facilitando a integração direta com faturamento e rateio de custos.

## Próximos passos

- [Camada de armazenamento de objetos](./storage.md): aprofunde-se no design da base de persistência.
- [Camada de banco de dados relacional](./db.md): aprofunde-se em transações distribuídas e mecanismos de cache.
- [Runtime de funções e serviços de extensão](./runtime.md): aprofunde-se no runtime de funções e em tarefas agendadas.
- [Ambiente de desenvolvimento](../deploy/dev.md): inicie rapidamente uma instância de nó único localmente com Docker.
