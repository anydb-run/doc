<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Clique para experimentar o banco de dados distribuído AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

Na era da inteligência artificial, os principais utilizadores de bancos de dados estão passando de humanos para agentes inteligentes.

Uma conversa, uma tarefa, uma geração de aplicativo — bancos de dados são criados a qualquer momento, em qualquer lugar, e crescem continuamente.

Esse novo modelo de bancos de dados ilimitados rompe diretamente a arquitetura tradicional de bancos de dados:

- Volume massivo de micromundos que não se sustenta:

  Bancos de dados tradicionais alocam processos, memória compartilhada e pools de conexões por instância, ocupando grande quantidade de memória mesmo quando ociosos.

  Diante de microbases de dados ilimitadas — criadas a qualquer momento e muitas vezes em dormência prolongada —, os recursos de hardware ficam exíguos, e a tarefa parece inatingível.

- Alta complexidade de operação e manutenção:

  Com o custo de desenvolvimento em constante queda, "criar um site com uma frase" tornou-se o padrão.

  Provisionar ambientes e configurar chaves para agentes inteligentes está se tornando um novo custo operacional.

  Bancos de dados, armazenamento de objetos, domínios, certificados, e-mails, tarefas agendadas e por aí vai.

  Múltiplos serviços operam de forma isolada, com alto custo de manutenção.

- Escalabilidade limitada:

  As soluções representadas pelo [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/), baseadas em SQLite e armazenamento de objetos, embora leves para começar, têm um limite de capacidade de apenas 10 GB por banco de dados, e as gravações também são restringidas pela serialização em um único ponto.

  Assim que o tráfego e o volume de dados de um aplicativo criado rapidamente explodem, ele logo atinge o teto arquitetural de capacidade e vazão.

Uma nova era exige uma nova arquitetura.

O AnyDB nasceu para isso: construído do zero em Rust, é a base full-stack criada especificamente para a era da inteligência artificial, com suporte a bancos de dados ilimitados.

AnyDB = armazenamento de objetos + banco de dados + runtime de funções serverless + tarefas agendadas + servidor de e-mail + solicitação automatizada de certificados + resolução de nomes de domínio + …

## Vantagens da arquitetura

### Suporte a bancos de dados ilimitados e tabelas ilimitadas

Em bancos de dados tradicionais, cada novo banco ou tabela exige a criação de diretórios e múltiplos arquivos físicos no sistema de arquivos, além de cópias dos diretórios do sistema, consumindo alguns MB de disco e quantidades consideráveis de memória e handles de arquivo; ao chegar a dezenas de milhares, o nó acaba sobrecarregado.

No AnyDB, cada organização, banco de dados e tabela é apenas um prefixo numérico leve em um espaço de chaves unificado, sem criação de arquivos físicos nem alocação de processos independentes ou pools de memória fixos.

Criar uma organização ou banco de dados vazio adiciona apenas cerca de 1 KB de metadados no disco; criar uma tabela vazia adiciona apenas algumas centenas de bytes de metadados.

Dados e metadados são carregados sob demanda e descartados automaticamente quando ociosos: mesmo que existam milhões de bancos de dados e tabelas criados por agentes e em dormência prolongada no cluster, o custo de memória é praticamente nulo sem requisições, e a resposta é imediata quando uma requisição chega.

### Uma única base cobre o stack completo, reduzindo custos operacionais

Uma única imagem carrega todas as capacidades necessárias para o backend completo de um site, ativas conforme a necessidade:

- Banco de dados relacional distribuído (compatível com PostgreSQL, com busca vetorial e em texto completo integradas)
- Leitura e escrita de valores-chave no Valkey, scripts Lua e réplicas somente leitura (ativação sob demanda)
- Armazenamento de objetos compatível com S3
- Runtime de funções serverless
- Agendamento de tarefas distribuídas
- Servidor de e-mail
- Solicitação automatizada de certificados
- Resolução autoritativa de domínios

Não é mais necessário configurar credenciais repetidamente entre dezenas de serviços de nuvem externos; autorização, cota e revogação com um clique são unificados em torno de uma única organização.

Ao integrar o runtime de funções serverless, o mecanismo de banco de dados e o armazenamento de objetos no mesmo processo, elimina-se diretamente a sobrecarga de comunicação entre serviços, resultando em ganhos de desempenho consideráveis:

- Eliminação da sobrecarga de rede multi-hop e de gateways:

  Em arquiteturas de nuvem tradicionais, uma função que consulta o banco de dados precisa passar pela rede, handshake TLS e proxy de pool de conexões (geralmente 1 a 5 ms no mesmo data center, 10 a 30 ms entre zonas ou via gateway HTTP); leituras e escritas de armazenamento de objetos em nuvem pela função ou pelo banco exigem ainda HTTPS, autenticação por assinatura e encaminhamento via gateway (10 a 50 ms por operação, com cauda longa frequentemente de 50 a 150 ms).

  Uma única requisição de negócio que envolva apenas algumas consultas ao banco e uma ou duas operações de leitura/escrita de arquivos já pode consumir de dezenas a centenas de milissegundos apenas com os idas e vindas de rede entre serviços.

- Conexão direta dentro do processo, com ganho significativo de ponta a ponta:

  O AnyDB integra o runtime de funções `workerd` embutido, o mecanismo de banco de dados e o armazenamento de objetos no mesmo processo, compartilhando o mesmo loop de eventos `hio`; quando uma função acessa o banco de dados, o armazenamento de objetos ou os event triggers do próprio nó, a comunicação ocorre diretamente por canais intra-processo, sem HTTP, sem handshake de criptografia adicional e sem encaminhamento por gateway externo.

  A latência de uma única consulta ao banco e de leitura/escrita de objetos no próprio nó cai para a faixa de 0,1 a 0,5 ms (em consultas entre nós do cluster via QUIC na rede interna, ainda 0,5 a 2 ms).

  Em comparação com arquiteturas tradicionais de múltiplos serviços, a latência de comunicação com armazenamento e banco de dados pode ser reduzida de 10 a 50 vezes; para interfaces típicas e tarefas de agentes que envolvem consultas sequenciais ao banco, leitura/escrita de arquivos e disparo de callbacks em uma única requisição, a velocidade de resposta de ponta a ponta geralmente melhora de 5 a 20 vezes, e a latência de cauda longa sob alta concorrência é significativamente reduzida.

### Redução drástica do custo de armazenamento

- Armazenamento de objetos: código de correção de erros com compressão transparente em camadas

  Em comparação com a ocupação de 3× o espaço de disco exigida pela abordagem tradicional de três réplicas, o código de correção de erros exige apenas 1,5× (em clusters pequenos: `2+1`, `4+2`) ou 1,25× (em clusters grandes: `8+2`, `16+4`), economizando de 50% a 58% ou mais de espaço apenas pela mudança de esquema de redundância.

  Com a adição de compressão transparente em camadas usando `mzstd` (implementado em Rust puro) e LZ4, objetos de logs, JSON e texto podem economizar adicionalmente de 50% a 75% (áudio, vídeo e imagens já comprimidos são automaticamente ignorados, evitando desperdício de CPU).

- Banco de dados relacional: redução drástica de custos em comparação às três réplicas tradicionais do PostgreSQL

  Um PostgreSQL de alta disponibilidade tradicional é tipicamente implantado com um nó primário e dois réplicas (três cópias no total), em que dados das tabelas, índices e logs são armazenados em triplicado.

  Além disso, por padrão o PostgreSQL só aciona compressão de valor único (TOAST, usando `pglz` ou `lz4`) para campos com mais de 2 KB; na maioria das tabelas de negócio, pequenas linhas, textos curtos e páginas de índice permanecem essencialmente sem compressão.

  O AnyDB aplica compressão em camadas sobre blocos de dados inteiros de tabelas e índices (camada quente com LZ4, camadas morno/fria com `mzstd`, de maior razão de compressão e suporte a dicionário compartilhado) e grava no disco com código de correção de erros (1,5× ou 1,25×), exigindo apenas uma consolidação em background.

  Combinando compressão e código de correção de erros: mesmo quando a carga de trabalho é predominantemente de texto longo (caso em que o PostgreSQL já teria ativado a compressão TOAST), a ocupação total de disco costuma ficar entre um terço e um quinto da abordagem tradicional de três réplicas; se predominam linhas pequenas e múltiplos índices, a ocupação pode cair para um quinto ou até um décimo.

### Superação do limite de banco único e escala horizontal suave

- Início leve, picos de volume sem migração de banco:

  O AnyDB é intrinsecamente baseado em armazenamento distribuído por sharding na camada de baixo.

  Microlibros criados de forma simples expandem automaticamente entre shards e nós quando o tráfego explode, sem necessidade de split com downtime nem migração entre engines.

- Camada de computação stateless:

  Todos os dados persistentes residem na camada de armazenamento de objetos; nos nós de computação, permanece apenas um cache de aceleração que pode ser descartado a qualquer momento.

  Nós de computação podem ser escalados dinamicamente conforme o tráfego; mesmo em caso de queda acidental, não é necessário recuperar o disco local — ao expirar o lease (15 s por padrão, configurável), outros nós assumem automaticamente, com zero perda de transações já commitadas.

- Suporte a expansão online:

  Nós de armazenamento e pools de storage suportam expansão online sem interrupção, sem necessidade de downtime para migração ou reconstrução de dados.

  Por exemplo, ao iniciar com 3 máquinas em um pool de storage `2+1`, à medida que os dados crescem e novas máquinas são adicionadas, é possível montar diretamente um novo pool com a proporção mais eficiente `8+2`; basta ajustar o peso do novo pool para que os dados novos comecem a fluir automaticamente para ele.

  Para retirar máquinas antigas do ar, basta reduzir o peso do pool antigo a 0; em background, a migração dos dados antigos para o novo pool é feita com limite de velocidade, cedendo prioridade às leituras e escritas online — ao esvaziar, o pool antigo pode ser descomissionado com segurança.

- Mesclagem em segundo plano desacoplada de consultas online:

  Operações intensivas de disco, como consolidação de dados e coleta de lixo, podem ser extraídas para máquinas de baixo custo dedicadas e executadas de forma assíncrona, sem disputar CPU ou banda de disco com consultas online, garantindo latência estável sob alta concorrência.

### Runtime de baixo nível e hibernação de conexões desenvolvidos internamente

- Runtime assíncrono e biblioteca de rede próprios:

  A camada de baixo é baseada no [hio](https://atomgit.com/anydb/hio), desenvolvido internamente, que cobre integralmente agendamento assíncrono, E/S de arquivos e as pilhas de rede TCP, UDP, TLS, HTTP e QUIC; no Linux, o `io_uring` é ativado por padrão, com compatibilidade automática com `epoll`.

  Adota uma arquitetura de um thread por núcleo, com threads de trabalho vinculadas aos núcleos de CPU em 1:1; cada núcleo possui seu próprio loop de eventos e pool de memória exclusivos, eliminando contensão de locks entre núcleos e comutações de contexto nos caminhos quentes.

  Em comparação em 11 máquinas físicas multiplataforma, com 103 cenários de benchmark, a média de aceleração é de ×1,4 em relação a runtimes assíncronos Rust amplamente adotados.

- Volume massivo de conexões ociosas com consumo de memória praticamente nulo:

  Em testes no Linux, 20.000 conexões TCP ociosas ocupam apenas 311,2 KiB de heap, equivalente a 15 bytes por conexão.

  Quando uma conexão fica ociosa, o sistema libera seus buffers de leitura/escrita e o contexto de execução, mantendo apenas um marcador de tamanho mínimo no ponto de escuta, sem desperdiçar memória.

  Conexões sem atividade por longos períodos têm seu estado de sessão consolidado em pacotes compactos; a memória física liberada é periodicamente defragmentada e devolvida ao sistema operacional.

  Quando um cliente envia um novo pedido, o sistema o desperta instantaneamente e restaura o estado, sem impacto perceptível para a aplicação.

## Comece rapidamente

Suba uma instância de nó único com volume persistente com um único comando Docker (substitua a senha padrão pela sua):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Para mais detalhes sobre desenvolvimento local, health checks e orquestração com Compose, consulte [Ambiente de desenvolvimento](./deploy/dev.md); para instalação binária em bare metal em produção e cluster de alta disponibilidade, consulte [Cluster em produção](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` é usado apenas para definir a senha padrão do PostgreSQL; se precisar inicializar simultaneamente as chaves de acesso ao armazenamento de objetos S3, consulte [Inicialização e gerenciamento de credenciais](./deploy/init.md).

## Navegação da documentação

- [Visão geral da arquitetura](./arch/overview.md): posicionamento em camadas da pilha completa, governança multilocatária e mecanismos de integração entre processos em cada camada.
- [Camada de armazenamento de objetos](./arch/storage.md): compatibilidade com o protocolo S3, código de apagamento, compactação em camadas, expansão a quente, roteamento por consenso e gravação direta em disco bruto.
- [Camada de banco de dados relacional](./arch/db.md): compatibilidade com PostgreSQL, mecanismo de chave-valor para armazenamento orientado a objetos, cache de dois níveis, computação sem estado e transações distribuídas.
- [Tempo de execução de funções e serviços de extensão](./arch/runtime.md): tempo de execução de funções `workerd` incorporado, tarefas agendadas distribuídas, e-mail, certificados e resolução de nomes de domínio.
- [Ambiente de desenvolvimento](./deploy/dev.md): inicialização rápida em um único nó com Docker, verificação da persistência, gerenciamento de múltiplas organizações e orquestração com Compose.
- [Cluster em produção](./deploy/cluster.md): pacote de instalação binário para Linux e implantação com systemd, alta disponibilidade em três nós e cluster com separação de armazenamento e computação.
- [Inicialização e gerenciamento de credenciais](./deploy/init.md): senha para uma única máquina, inicialização de todos os motores (PostgreSQL e chaves S3) e recuperação do administrador raiz.
- [Divisão do plano de controle e tokens](./deploy/control.md): divisão entre banco de dados e interface HTTP, autorização por papéis nativos e modelo de token unificado.
- [Provisionamento e permissões do PostgreSQL](./pg/provision.md): gerenciamento de múltiplas organizações e bancos de dados, autorização de funções e extensões integradas.
- [Provisionamento e autorização do Valkey](./valkey/provision.md), incluindo [conexão e leitura/escrita](./valkey/usage.md), [execução de scripts Lua](./valkey/lua.md), [réplicas somente leitura](./valkey/replica.md) e [consulta de uso](./valkey/metering.md).
- [Provisionamento e implantação do armazenamento de objetos](./storage/provision.md): pools de armazenamento, chaves de acesso, conexão de clientes e expansão online.
- [Provisionamento e implantação do tempo de execução de funções](./fn/provision.md): publicação de funções, chamadas de gatilhos e vinculação dentro do processo.
- [Referência de arquivos de configuração](./deploy/config.md): descrição completa do arquivo `node.nt`, dos arquivos `.nt` de cada função opcional e das variáveis de ambiente.
- [Resolução de nomes de domínio](./dns/provision.md): zonas e registros autoritativos, e geração dinâmica de registros de e-mail.
- [Automação de certificados](./cert/provision.md): emissão e renovação automáticas via ACME, carregamento a quente e distribuição para múltiplos endpoints.
- [Serviço de e-mail](./mail/provision.md): provisionamento de domínios de e-mail, DKIM, roteamento de encaminhamento e contas de envio.

## Compilação a partir do código-fonte

Se precisar reduzir o tamanho do binário por função ou participar do desenvolvimento do kernel, você pode clonar diretamente o repositório de código aberto `anydb` para compilar (instale antecipadamente a toolchain do Rust e o [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Baixar uma versão fixa do workerd independente (necessário para resolver as dependências do espaço de trabalho do aplicativo)
./sync.js

# Compilar o servidor (anydbd) e a ferramenta de linha de comando (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

A compilação padrão já inclui PostgreSQL, S3, armazenamento de objetos, chave-valor distribuído, consenso, tarefas agendadas, resolução de nomes de domínio e funcionalidades de e-mail, sem necessidade de instalar o Bazel. Se desejar incorporar também o tempo de execução de funções sem servidor (`workerd`), instale o Bazel e habilite a feature `worker_workerd`.

Exemplos de compilação independente combinada por função:

```sh
# Compilar apenas a base de armazenamento (objetos, chave-valor, consenso e compactação)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Compilar apenas o gateway PostgreSQL e S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Se quiser participar do desenvolvimento e executar a suíte de testes, execute `./init.sh` para instalar os scripts de desenvolvimento compartilhados e, em seguida, execute `./test.sh`; antes da compilação, você também pode usar `./sync.js --dry-run` para verificar antecipadamente o diretório do espaço de trabalho. Para mais informações sobre validação do espaço de trabalho, testes por módulo e compilação offline, consulte [Compilação e testes em repositório único](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repositórios relacionados e leituras complementares

- [Imagem oficial do Docker Hub](https://hub.docker.com/r/anydb/anydb): imagens pré-compiladas para as arquiteturas Linux AMD64 e ARM64.
- [Orquestração de contêineres e ambiente de desenvolvimento com um clique](https://github.com/anydb-run/docker): orquestração de desenvolvimento em máquina única e com dois bancos de dados, ambiente de comparação com PostgreSQL nativo e console web.
- [Suíte de testes de compatibilidade](https://atomgit.com/anydb/compat): validação de compatibilidade ponta a ponta para drivers reais e aplicações de código aberto.
- [Espaço de trabalho de avaliação de desempenho](https://atomgit.com/anydb/bench): testes de benchmark com cargas mistas de YCSB, TPC-H e armazenamento de objetos.
