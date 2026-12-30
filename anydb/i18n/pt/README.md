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

  Diante de micromundos ilimitados, criados a qualquer momento e que permanecem inativos por longos períodos, nem o hardware nem as faturas dão conta.

- Alta complexidade de operação e manutenção:

  Com o custo de desenvolvimento em constante queda, "criar um site com uma frase" tornou-se o padrão.

  Provisionar ambientes e configurar chaves para agentes inteligentes está se tornando um novo custo operacional.

  Bancos de dados, armazenamento de objetos, domínios, certificados, e-mails, tarefas agendadas e por aí vai.

  Múltiplos serviços operam de forma isolada, com alto custo de manutenção.

- Escalabilidade limitada:

  As soluções representadas pelo [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/), baseadas em SQLite e armazenamento de objetos, embora leves para começar, têm um limite de capacidade de apenas 10 GB por banco de dados, e as gravações também são restringidas pela serialização em um único ponto.

  Assim que o tráfego e o volume de dados de um aplicativo criado rapidamente explodem, ele logo atinge o teto arquitetural de capacidade e vazão.

Uma nova era exige uma nova arquitetura.

O AnyDB nasceu para isso, construído do zero em Rust.

## Arquitetura técnica

AnyDB = armazenamento de objetos + banco de dados + runtime de funções serverless + tarefas agendadas + servidor de e-mail + solicitação automatizada de certificados + resolução de nomes de domínio + …

### Camada de armazenamento de objetos

A camada de armazenamento de objetos é a base de persistência de todo o sistema. Adota um design de nós peer-to-peer, capaz de estabelecer consenso sem depender de serviços externos, e armazena dados com base em códigos de apagamento e compressão transparente em camadas, suportando expansão a quente online sem interrupção do serviço.

#### Compatibilidade com o protocolo S3

- Interface padrão pronta para uso imediato:

  Compatibilidade nativa com o protocolo S3, suportando autenticação por assinatura, upload por partes, controle de versão, criptografia no servidor, políticas de acesso, configuração de CORS e expiração automática por ciclo de vida.

  Clientes e ferramentas S3 existentes em qualquer linguagem podem ser conectados diretamente, sem alterações.

- Otimização unificada para objetos de qualquer tamanho:

  Objetos pequenos são empacotados e mesclados automaticamente antes da gravação, evitando que um grande número de arquivos pequenos sobrecarregue o índice; objetos grandes são lidos e gravados em fluxo, sem carregar o arquivo inteiro para a memória.

  Metadados de buckets e objetos reutilizam a camada distribuída de chave-valor, enquanto os blocos de dados reais são gravados diretamente na camada de armazenamento de objetos.

#### Armazenamento com códigos de apagamento

- Configuração flexível conforme a escala do cluster:

  Os códigos de apagamento dividem uma unidade de dados em `K` blocos de dados e calculam `M` blocos de verificação, totalizando `K+M` fragmentos, distribuídos em diferentes nós ou discos.

  Independentemente de serem danificados blocos de dados ou blocos de verificação, desde que não mais de `M` fragmentos sejam danificados simultaneamente, os dados originais podem ser reconstruídos a partir de quaisquer `K` fragmentos restantes.

  Por exemplo, na configuração `2+1` (3 fragmentos no total), a falha de qualquer 1 fragmento permite a recuperação com os 2 restantes; na configuração `4+2` (6 fragmentos), a falha simultânea de quaisquer 2 fragmentos também permite a recuperação completa.

  Em máquina única, a gravação direta é o padrão (`1+0`), sem redundância adicional.

  Quanto maior o número de nós no cluster, mais blocos de dados podem compartilhar os blocos de verificação, reduzindo o custo por unidade de armazenamento efetivo.

  Um pequeno cluster de 3 nós pode ser configurado com `2+1`, exigindo apenas 1,5 vez o espaço e economizando 50% de disco em relação a três réplicas; com 6 ou mais discos, é possível usar `4+2`, tolerando simultaneamente falhas em dois discos com o mesmo acréscimo de 1,5 vez no espaço; em clusters grandes com 10 ou mais discos, pode-se usar `8+2` ou `16+4`, exigindo apenas 1,25 vez o espaço e economizando mais de 58% de disco em relação a três réplicas.

- Ignorar discos lentos e leitura concorrente:

  O sistema monitora em tempo real a saúde de cada disco e ignora automaticamente discos lentos ou com falha.

  Durante a leitura, múltiplos discos fornecem dados em paralelo; assim que `K` fragmentos são reunidos, os dados completos são reconstruídos imediatamente, sem que um único disco lento atrase a resposta global.

- Autocura em segundo plano e priorização automática:

  Em segundo plano, o sistema inspeciona periodicamente e repara fragmentos de dados danificados ou ausentes.

  Ao detectar alta atividade de leitura e gravação online, a tarefa de autocura reduz automaticamente sua velocidade para não competir pela largura de banda do serviço.

#### Compressão transparente em camadas

- Compressão por nível de temperatura:

  A camada inferior integra `mzstd` (Zstandard) e LZ4, ambos implementados puramente em Rust.

  Dados quentes passam por compressão ultrarrápida para manter baixa latência; dados mornos e frios usam o `mzstd` de alta taxa de compressão, com suporte a dicionários compartilhados; para dados comuns como registros de banco de dados, JSON, logs e textos, geralmente é possível economizar de 50% a 75% de espaço adicional.

- Pular automaticamente dados não compressíveis:

  O sistema identifica automaticamente formatos já comprimidos, como JPEG, PNG, WebP, MP4 e GZIP, bem como dados criptografados de alta entropia; se a compressão não traz ganho, os dados são gravados como estão, sem desperdiçar CPU; quando o benefício da compressão é mínimo, o texto original também é armazenado.

- Redução cumulativa de custos:

  A combinação de códigos de apagamento com compressão transparente reduz o uso de disco para textos comuns e dados estruturados a um quarto ou até um oitavo do que seria com a solução tradicional de três réplicas não comprimidas.

#### Expansão a quente online e desativação elegante

- Atualização online de pools (por exemplo, de `2+1` para `8+2`):

  Os dados já gravados nos pools existentes com `K+M` permanecem bloqueados no disco; a expansão não exige reconstruir dados a partir dos discos antigos.

  Após ampliar o cluster a partir de uma pequena escala, basta incorporar as novas máquinas a um novo pool com uma proporção mais econômica em espaço (como `8+2`). O sistema verifica se todos os novos nós estão online, se a quantidade de discos corresponde e se não há conflitos de endereço, e então os coloca online atomicamente, sem interromper o serviço em nenhum momento.

  Cada nó monitora continuamente em segundo plano as mudanças na topologia do cluster; quando nós são adicionados, removidos ou têm seus endereços alterados, as conexões são atualizadas a quente automaticamente, sem necessidade de reiniciar o serviço.

- Direcionamento de novos dados por peso:

  Cada pool pode ter seu peso de gravação ajustado de forma independente. Após um novo pool entrar em produção, seu peso é aumentado, fazendo com que os novos dados fluam automaticamente para o pool mais econômico em espaço, enquanto os dados antigos permanecem no pool original, disponíveis para leitura normalmente.

- Esvaziamento com limitação de velocidade e desativação segura de pools antigos:

  Quando for necessário desativar um pool antigo `2+1` ou retirar máquinas obsoletas, defina o peso do pool como 0, entrando em estado de esvaziamento.

  Em segundo plano, os dados antigos são migrados para o novo pool com velocidade limitada, com suporte a retomada de transferências interrompidas e verificação de conteúdo; após a troca do índice, os dados antigos são excluídos. Em caso de gravações concorrentes, o sistema desvia automaticamente; após a conclusão da migração, o pool antigo pode ser desativado com segurança ou as máquinas antigas podem ser recuperadas.

#### Protocolo de consenso e roteamento consistente

- Consenso de testemunhas QuePaxa:

  Baseado no sistema próprio [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io), gerencia os membros do cluster, a propriedade dos fragmentos e a alternância entre primário e secundário, sem depender de um cluster de metadados independente.

  Em condições normais, uma única ida e volta pela rede é suficiente para confirmar a submissão; em caso de instabilidade de rede ou falha de nós, o sistema alterna e converge automaticamente, evitando partições.

- Roteamento consistente MementoHash:

  Baseado no [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), mapeia os fragmentos de forma uniforme entre os nós, sem necessidade de manter um anel de nós virtuais pesado.

  Ao adicionar ou remover nós, apenas a pequena parte dos dados afetados é migrada, evitando uma grande movimentação de dados em toda a rede durante a expansão.

#### Diretório local e gravação direta em disco bruto do Linux

Para desenvolvimento e implantações leves, a leitura e gravação diretas em diretórios locais estão prontas para uso imediato.

Clusters de produção no Linux podem assumir diretamente discos crus, eliminando o sistema de arquivos para reduzir overhead adicional.

### Camada de banco de dados relacional

Sobre a camada de armazenamento de objetos, um banco de dados relacional distribuído com compatibilidade nativa com PostgreSQL é construído, combinando leveza em máquina única com capacidade de escalabilidade horizontal.

#### Compatível com PostgreSQL

- Compatibilidade nativa de protocolo e ecossistema:

  Compatibilidade direta com o protocolo de linha do PostgreSQL; conecte-se perfeitamente com `psql` e drivers existentes em todas as linguagens, sem necessidade de reescrever código de negócios.

  Suporta transações completas, otimização de consultas, alteração online de tabelas e réplica lógica; além de operar como banco principal independente, também pode assinar fluxos de réplica lógica PostgreSQL existentes para backup, distribuição de leituras ou migração gradual.

- Plugins embutidos prontos para uso:

  Reescrevemos em Rust os seguintes plugins PostgreSQL amplamente utilizados, embutidos diretamente no mecanismo, sem necessidade de instalar bibliotecas dinâmicas externas; basta executar `CREATE EXTENSION` para habilitar:

  - [pgvector](https://github.com/pgvector/pgvector): armazenamento de vetores e busca por similaridade, para memória de agentes e busca semântica.
  - [pg_cron](https://github.com/citusdata/pg_cron): agendador de tarefas embutido no banco de dados, executa SQL periodicamente com sintaxe Cron padrão.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): correspondência fuzzy de texto e busca por similaridade com base em trigramas.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): funções comuns de criptografia e hash, incluindo resumo de senhas.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): geração de UUIDs em vários formatos padrão.
  - [citext](https://www.postgresql.org/docs/current/citext.html): tipo de string que ignora maiúsculas e minúsculas, comumente usado para e-mails e nomes de usuário.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): remove diacríticos de caracteres em múltiplos idiomas para facilitar a busca unificada.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): calcula distância de edição de strings e similaridade fonética.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): armazena conjuntos de pares chave-valor leves em uma única coluna.

  Além disso, o mecanismo oferece suporte nativo a busca full-text em chinês e multilíngue, bem como uma camada de compatibilidade para extensões C, permitindo carregar plugins PostgreSQL externos sob demanda.

#### Mecanismo de chave-valor sobre armazenamento de objetos

- Mecanismo distribuído para armazenamento de objetos (referência: [SlateDB](https://github.com/slatedb/slatedb)):

  Bancos de dados tradicionais gravam tabelas e índices como uma pilha de arquivos locais, limitados pela capacidade de uma única máquina e pelo número de handles de arquivo.

  O AnyDB se inspira na abordagem do [SlateDB](https://github.com/slatedb/slatedb), construindo um mecanismo de LSM distribuído diretamente sobre a camada de armazenamento de objetos: as gravações são primeiro gravadas em um log de pré-gravação, e após a consolidação dos dados, formam arquivos de dados ordenados imutáveis e um manifesto de versões, todos armazenados na camada de armazenamento de objetos.

  Em comparação com bancos de dados distribuídos tradicionais de três réplicas (dados armazenados em três cópias, cada uma com fusão redundante), gravar diretamente na camada de armazenamento de objetos herda naturalmente as vantagens de código de correção de erros e compressão transparente, reduzindo o uso de disco em mais da metade e eliminando o desperdício de gravação e poder computacional causado pela fusão redundante de múltiplas réplicas.

  A fusão de arquivos de dados em segundo plano e a coleta de lixo precisam ser executadas apenas uma vez e podem ser delegadas a um processo independente `anydb-compactd`, implantado em máquinas de baixo custo para operação assíncrona, sem competir por CPU e largura de banda de disco das consultas online.

- Fusão do armazenamento de objetos e do mecanismo de banco de dados, eliminando o overhead de chamadas remotas:

  Os esquemas comuns de "banco de dados + armazenamento de objetos em nuvem" no mercado exigem, a cada gravação de log ou recuperação de dados frios, uma chamada HTTPS a um serviço S3 externo, passando por resolução de nome de domínio, handshake de criptografia, autenticação por assinatura e encaminhamento de gateway. Uma única requisição tipicamente leva de 10 a 50 ms, com caudas longas frequentemente superiores a 50–150 ms, e gravações de alta frequência geram faturas significativas de chamadas de API.

  O AnyDB integra o armazenamento de objetos e o mecanismo de banco de dados em um único sistema, eliminando completamente o link de gateway S3 externo:

  Em uma máquina única ou em nós com computação e armazenamento combinados, o mecanismo de banco de dados invoca diretamente a camada de armazenamento de objetos dentro do mesmo processo, com zero overhead de serialização de rede, lendo e gravando diretamente no NVMe local. O tempo de ida-e-volta é da ordem de 0,1 a 0,5 ms.

  Em um cluster de múltiplos nós, mesmo para leituras e gravações entre máquinas, os nós se comunicam por conexões longas binárias leves via QUIC (dentro da rede interna, por padrão sem criptografia com verificação CRC32C; na Internet, com autenticação TLS mútua opcional). O tempo de ida-e-volta em LAN é tipicamente de 0,5 a 2 ms.

  Estima-se que, em comparação com a arquitetura que utiliza armazenamento de objetos em nuvem externo, o AnyDB reduz a latência em 10 a 50 vezes nos dois principais caminhos: gravação síncrona do log de transações e recuperação de consultas frias (de dezenas de ms para sub-ms ou 1 a 2 ms), além de eliminar completamente as tarifas por requisição do armazenamento de objetos externo.

  Em um benchmark YCSB com 8 núcleos, a latência mediana de ponto de consulta SQL ponta a ponta é de aproximadamente 0,13 ms, e a latência mediana de carga mista de leitura/escrita é de aproximadamente 0,86 ms, com resposta geral próxima ao nível de um banco de dados local.

#### Cache híbrido em dois níveis e leitura de dados frios sob demanda

- Cache híbrido em dois níveis: memória + disco local (referência: [foyer](https://github.com/foyer-rs/foyer)):

  Para ter tanto o baixo custo e a capacidade ilimitada do armazenamento de objetos quanto a baixa latência de um banco de dados local, o mecanismo se inspira no [foyer](https://github.com/foyer-rs/foyer) e implementa um cache híbrido em dois níveis sem locks por núcleo.

  O primeiro nível usa um cache `S3-FIFO` em memória, e o segundo nível usa um cache em discos NVMe locais por região. Um filtro de frequência garante que apenas blocos de dados frequentemente acessados sejam gravados em disco, evitando que varreduras ocasionais de tabelas grandes esvaziem o cache quente.

  Requisitos concorrentes de recuperação de um mesmo bloco de dados são automaticamente consolidados e deduplicados, prevenindo a quebra de cache causada por expiração de itens quentes.

- Leitura de dados frios sob demanda em granularidade fina:

  Quando uma consulta fria não acerta o cache, não é necessário baixar o arquivo de dados inteiro.

  Consultas pontuais recuperam faixas exatas de 16 KB por padrão (ajustável de 4 KB a 64 KB). Na primeira leitura da parte final de um arquivo frio, índice e filtros são recuperados em um único lote de 64 KB.

  A varredura de intervalo mescla automaticamente blocos adjacentes em leituras contínuas de até 1 MB, equilibrando a latência de inicialização a frio e o throughput sequencial.

#### Garantia de computação sem estado e persistência

- A camada de computação é sem estado, permitindo expansão e redução a qualquer momento, sem sobrecarga em caso de falha:

  O gateway SQL responsável pela conexão e execução de consultas é totalmente sem estado, não armazena nenhum dado persistente localmente e pode adicionar ou remover nós conforme o tráfego.

  Os nós de computação chave-valor que gerenciam leituras e gravações fragmentadas também não dependem de disco local para armazenar dados de autoridade: o buffer de gravação em memória e os caches de dois níveis são apenas camadas de aceleração descartáveis a qualquer momento; os nós servem fragmentos apenas por meio de exclusividade com aluguel.

  Se qualquer nó de computação sofrer queda de energia inesperada, for encerrado ou retirado de linha, não é necessário resgate manual nem cópia do disco local.

  Após o vencimento do aluguel do nó antigo (padrão de 15 s, configurável conforme necessidade) ou seu desligamento planejado para transferência, os demais nós do cluster assumem automaticamente o fragmento: primeiro, incrementam atomicamente o número de época na camada de armazenamento de objetos para erguer uma barreira, rejeitando diretamente gravações atrasadas remanescentes do nó antigo e prevenindo split-brain; em seguida, leem a lista mais recente do armazenamento de objetos e reproduzem os logs não persistidos no disco, restaurando o serviço rapidamente.

- Garantia de persistência (zero perda em transações já confirmadas):

  Todas as confirmações de transações no banco de dados relacional — seja em um único fragmento ou entre fragmentos — são obrigadas a seguir o caminho de confirmação em grupo síncrono: os logs de pré-escrita de várias transações concorrentes são agrupados em lotes e, somente após serem persistidos no armazenamento de objetos e receberem confirmação, o sucesso da confirmação é retornado ao cliente.

  Em um cluster com múltiplos nós, os logs são gravados com redundância em várias máquinas na camada inferior; desde que o cliente receba sucesso do `COMMIT`, mesmo que o nó de computação sofra queda de energia no milissegundo seguinte, os dados já confirmados jamais serão perdidos (zero perda de dados), enquanto as transações não confirmadas são revertidas automaticamente após a recuperação da falha.

  O mecanismo de chave-valor subjacente também mantém um modo opcional de gravação em lote assíncrono, destinado a cenários de cache que toleram perda de dados em janelas muito curtas e buscam throughput máximo, podendo ser escolhido conforme a necessidade; as transações SQL padrão garantem estritamente a gravação síncrona por padrão.

#### Implementação de transações distribuídas

- Distribuição de tempo sem centro e snapshots de múltiplas versões:

  O AnyDB não depende de um servidor centralizado de distribuição de tempo, evitando o gargalo de ponto único central e as viagens de ida e volta adicionais para obter carimbos de data/hora entre nós.

  Cada nó utiliza um relógio lógico híbrido (HLC) para gerar carimbos de data/hora de versão globalmente monotônicos; todos os dados são armazenados em múltiplas versões pela chave mais o carimbo de data/hora, e as solicitações de leitura acessam diretamente a versão de snapshot correspondente, sem bloqueio mútuo entre leitura e escrita.

- Buffer de gravação local e pontos de salvamento leves:

  As modificações durante a execução da transação são primeiro bufferizadas na camada de sobreposição local, sem contaminar o armazenamento subjacente antes da confirmação.

  `SAVEPOINT` aninhados e reversões locais desfazem apenas as chaves modificadas pela própria subtransação; o custo é proporcional à quantidade de alterações da subtransação, o que é adequado para lógicas de negócio complexas e tratamento de exceções.

- Caminho rápido sem coordenação para fragmentos únicos:

  A grande maioria das transações em um único banco de dados ou fragmento não precisa iniciar o complexo commit em duas fases.

  Na confirmação, se todas as modificações estiverem no mesmo fragmento, o mecanismo verifica sequencialmente conflitos de gravação e pré-condições dentro do fragmento e, por meio de uma única gravação em grupo síncrono no log, torna-as efetivas atomicamente, sem registros adicionais de estado de transação nem sobrecarga de coordenação entre nós.

- Commit em duas fases sob demanda para múltiplos fragmentos:

  Quando uma transação modifica simultaneamente vários fragmentos, ela é automaticamente elevada a um commit em duas fases que usa a chave primária como ponto único de confirmação atômica:

  Primeira fase (preparação): gravação concorrente de bloqueios de intenção persistentes (registrando a posição da chave primária e o tempo de expiração) e registros pendentes em todos os fragmentos participantes, com gravação síncrona no disco; se qualquer fragmento detectar um conflito, a operação é imediatamente abortada e os bloqueios de intenção são limpos.

  Segunda fase (confirmação atômica pela chave primária): gravação do estado confirmado e do carimbo de data/hora da confirmação no fragmento que contém a chave primária, com gravação síncrona no disco. Uma vez concluída com sucesso esta etapa, toda a transação distribuída é declarada efetiva atomicamente; mesmo que o nó de coordenação falhe nesse momento, solicitações posteriores que encontrarem bloqueios de intenção remanescentes consultarão automaticamente o estado da chave primária para prosseguir com a confirmação ou limpar os bloqueios expirados.

  Terceira fase (efetivação nos fragmentos secundários): conversão concorrente dos bloqueios de intenção nos demais fragmentos participantes em versões de dados oficiais e limpeza dos registros de bloqueio.

- Níveis de isolamento completos e bloqueio pessimista de linhas:

  Suporte nativo aos padrões do PostgreSQL `READ COMMITTED` (padrão, cada instrução lê o snapshot mais recente já confirmado), `REPEATABLE READ` (isolamento por snapshot em nível de transação) e `SERIALIZABLE` distribuído (verificação do conjunto lido e da época do predicado na confirmação, para prevenir desvios de escrita).

  Suje também a bloqueio pessimista de linhas com `SELECT ... FOR UPDATE` e `FOR SHARE`; atualizações em linhas quentes com alta contenção entram diretamente na fila de bloqueio, evitando ciclos inúteis de reexperimentação otimista.

#### Bancos de dados e tabelas ilimitados

No PostgreSQL nativo, cada criação de banco de dados ou tabela exige a criação de um novo diretório no sistema de arquivos, vários arquivos físicos e a cópia de diretórios do sistema, consumindo vários MB de disco, além de memória residente e descritores de arquivo consideráveis; criar dezenas de milhares deles pode sobrecarregar o nó.

No AnyDB, cada organização, banco de dados e tabela é apenas um prefixo numerado leve dentro de um espaço de chaves unificado e ordenado; todos os dados de linhas, índices e diretórios do sistema são armazenados por meio de codificação unificada de chave-valor.

A criação de bancos de dados e tabelas não gera arquivos físicos, nem aloca processos independentes ou pools de memória fixos: criar uma organização ou banco de dados vazio adiciona apenas cerca de 1 KB de metadados ao disco; criar uma tabela vazia adiciona apenas algumas centenas de bytes de metadados de estrutura de tabela.

Metadados e blocos de dados em execução são carregados sob demanda e removidos automaticamente quando ociosos. Mesmo que milhões de bancos de dados e tabelas criados por agentes inteligentes permaneçam inativos por longos períodos no cluster, o consumo de memória sem solicitações é praticamente nulo; quando há solicitações, a resposta é imediata, e, em caso de pico de carga, o mesmo mecanismo de fragmentação subjacente realiza expansão horizontal automaticamente.

#### Planejamento a longo prazo

Posteriormente, serão estendidos os suportes aos protocolos Valkey, MariaDB e Oracle sobre a mesma base.

Isso não se trata simplesmente de agrupar vários bancos de dados no mesmo processo, mas deriva do projeto desacoplado da camada inferior:

- Desacoplamento entre protocolo e execução de armazenamento:

  O armazenamento de objetos, o mecanismo de chave-valor para transações distribuídas, os índices, a busca em texto completo, bem como os planejadores e executores de consulta SQL genéricos, são todos desacoplados do protocolo de linha específico de cada banco de dados.

  Para integrar um novo protocolo de banco de dados, basta implementar a adaptação correspondente ao protocolo de rede e ao dialeto sintático, reutilizando diretamente o núcleo de armazenamento e execução já validado.

- Isolamento unificado de multilocatários e do espaço de chaves:

  A escuta de rede, o isolamento por organização, a verificação de permissões e a medição de uso em tempo real foram abstraídos desde o projeto inicial conforme o tipo de mecanismo; protocolos diferentes armazenam dados em prefixos de espaço de chaves independentes, sem interferência mútua.

  Ao habilitar múltiplos protocolos de banco de dados no futuro, ainda será necessário manter apenas um único cluster de armazenamento e um único sistema de operações e manutenção, sem necessidade de implantar e fazer backup separadamente para cada banco de dados.

### Camada de tempo de execução de funções sem servidor

Integração do mecanismo de código aberto da Cloudflare [workerd](https://github.com/cloudflare/workerd) como tempo de execução de funções sem servidor, permitindo executar diretamente código JavaScript e WebAssembly, para que agentes inteligentes e desenvolvedores possam implantar a lógica de negócio ao lado dos dados.

- Conexão direta no mesmo processo com banco de dados, armazenamento de objetos e e-mail:

  As funções são executadas dentro do mesmo sistema de serviços do AnyDB e, por meio de bindings integrados, podem acessar diretamente o banco de dados (somente leitura ou leitura/escrita), os buckets de armazenamento de objetos e a capacidade de envio de e-mails da própria organização.

  O código de negócio não precisa mais montar strings de conexão externas e um conjunto de chaves de API de terceiros, nem enfrentar a latência adicional de gateways de rede externa.

  Oferece também gerenciamento de chaves de criptografia, requisições `fetch` padrão e controle de políticas de rede de saída.

- Publicação atômica e gatilhos de eventos transacionais:

  Os pacotes de código são publicados e alternados atomicamente por meio de uma lista de versões; durante a implantação, as configurações de tarefas agendadas associadas são sincronizadas automaticamente.

  Mecanismo integrado de gatilho de eventos baseado na caixa de saída de transações do banco de dados: ao mesmo tempo em que o negócio grava no banco de dados, registra o evento de gatilho dentro da mesma transação, garantindo consistência estrita entre a confirmação dos dados e a ativação da função; falhas de entrega são reexperimentadas automaticamente com backoff exponencial.

- Isolamento de multilocatários e barreiras de recursos:

  Executado em sandbox isolado do V8, com controle de instâncias concorrentes por núcleo e limites de memória por instância (padrão 64 MB) e de tempo de execução por chamada (padrão 30 s), evitando que scripts anômalos sobrecarreguem o nó.

### Camada de tarefas agendadas

Camada de agendamento unificada sobre uma base distribuída de chave-valor; um único motor atende tanto às tarefas periódicas do banco de dados quanto ao disparo agendado de funções serverless, eliminando a necessidade de um sistema de agendamento externo.

- Compatível com `pg_cron` e agendamento entre serviços:

  Compatibilidade nativa com `pg_cron` 1.6 no banco de dados; tarefas periódicas e de execução única podem ser gerenciadas com SQL padrão, e o histórico de execuções é consultável.

  O mesmo motor de agendamento também pode disparar funções serverless ou fluxos de eventos de forma programada, sendo ideal para limpeza periódica de dados, relatórios agendados e disparo programado de agentes.

- Execução antirrepetição distribuída e recuperação automática de falhas:

  O estado de agendamento é persistido em shards de chave-valor distribuídos; a reivindicação de execução usa barreiras de época de shard e locação de tarefa (padrão 30 s).

  Cada tarefa vencida é reivindicada apenas uma vez, no mesmo instante, exclusivamente pelo nó primário legítimo; se o nó executor cair no meio da execução, a locação expira e outro nó assume automaticamente, sem repetições nem omissões.

- Despertar dirigido por eventos e controle de concorrência:

  O loop de agendamento entra em dormência e acorda precisamente no próximo vencimento; a escrita de novas tarefas ou a troca de shard dispara resposta imediata, evitando polling vazio de alta frequência que consome CPU; simultaneamente, o limite de concorrência máxima por máquina impede que disparos concentrados sobrecarreguem serviços a jusante.

### E-mail, certificados e resolução de domínios

Para o cenário de "publicar um site completo com uma única instrução", basta ativar os módulos sob demanda para suprir a infraestrutura de rede e comunicação tipicamente usada no back-end, compartilhando o mesmo sistema de armazenamento e permissões multi-tenant:

- Serviço de e-mail: ative sob demanda as capacidades de recebimento e envio de mensagens, com suporte a integração com funções serverless para processamento de e-mails.
- Solicitação automatizada de certificados: validação, armazenamento e distribuição centralizados de certificados TLS de domínios, simplificando a operação de HTTPS em múltiplos domínios.
- Resolução autoritativa de domínios: serviço de DNS autoritativo UDP/TCP integrado, que em conjunto com o banco de dados e o armazenamento de objetos completa a hospedagem do site em um único local.

### Camada de governança multi-tenant

Um mecanismo multi-tenant unificado permeia todos os protocolos, permitindo que um volume massivo de organizações compartilhe o mesmo cluster com segurança.

- Isolamento leve:

  Espaço de dados e permissões são isolados por organização e por banco de dados; organizações ociosas consomem praticamente zero threads e memória residentes.

- Timeout e cota:

  Suporta quatro níveis de limite de timeout (organização, banco de dados, papel e sessão), aplicando cotas de recursos uniformes ao PostgreSQL e ao S3.

- Medição em tempo real:

  Estatísticas contínuas de uso de computação, leitura/escrita e armazenamento por organização, facilitando a integração direta com faturamento e rateio de custos.

### Como as camadas se integram

A divisão em camadas não implica que múltiplos microserviços façam reenvios entre si. O AnyDB integra todas as capacidades em um todo por meio de dois mecanismos.

- Conexão direta no mesmo processo e comutação transparente entre nós:

  Em deploy de máquina única, as camadas se invocam diretamente no mesmo processo, sem overhead de serialização de rede.

  Ao distribuir em múltiplas máquinas, a mesma interface comuta automaticamente para chamadas QUIC entre nós (intranet: sem criptografia por padrão + verificação CRC32C para reduzir overhead; internet: TLS mútuo com autenticação criptográfica), mantendo a lógica de alto nível inalterada.

- Recorte sob demanda e orquestração de papéis por diretório:

  O servidor permite recorte de módulos em tempo de compilação; em tempo de execução, basta colocar o arquivo `.nt` correspondente no diretório de configuração para definir o papel da máquina.

  A mesma imagem pode iniciar um nó único all-in-one ou ser distribuída em nó de armazenamento puro, nó de testemunho de consenso, nó de mesclagem em segundo plano ou gateway de protocolo stateless.

## Vantagens da arquitetura

### Microlibros de alta densidade e custo ocioso mínimo

- Ruído de piso mínimo por núcleo:

  Baseado em runtime de thread única por núcleo desenvolvido internamente [hio](https://atomgit.com/anydb/hio), com memória residente inferior a 64 KB por núcleo e agendamento sem locks no interior do núcleo.

  Em comparação em 11 máquinas físicas multiplataforma, com 103 cenários de benchmark, a média de aceleração é de ×1,4 em relação a runtimes assíncronos Rust amplamente adotados.

- Volume massivo de conexões ociosas com consumo de memória praticamente nulo:

  Em testes no Linux, 20.000 conexões TCP ociosas ocupam apenas 311,2 KiB de memória de heap, equivalentes a 15 bytes por conexão (ver [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Sessões ociosas por longo período são automaticamente desidratadas e suspensas, devolvendo a memória física ociosa ao sistema operacional.

- Microlibros ociosos com zero processo residente:

  Organizações e bancos de dados são isolados de forma leve em um espaço de chaves unificado; nenhum processo independente nem pool de memória fixo é alocado para bancos ociosos, permitindo que uma única máquina hospede um volume massivo de bancos em dormência.

### Redução drástica do custo de armazenamento

- Codificação de eliminação combinada com compressão transparente:

  A codificação de eliminação economiza de 50% a mais de 58% do espaço em disco em comparação com a replicação tradicional de três cópias; ao sobrepor compressão transparente por camadas com `mzstd` e LZ4, a ocupação real em disco para dados estruturados e textuais pode cair para um quarto a um oitavo do espaço usado pela replicação não comprimida de três cópias.

- Eliminação de faturas de armazenamento de objetos externo:

  Os dados são gravados diretamente em discos próprios, eliminando taxas de requisição e de tráfego de saída dos serviços de armazenamento de objetos em nuvem.

### Superação do limite de banco único e escala horizontal suave

- Início leve, picos de volume sem migração de banco:

  Diferente de soluções com banco único limitado a 10 GB e escrita em ponto único, o AnyDB é nativamente baseado em armazenamento distribuído por shards.

  Microlibros criados de forma simples expandem automaticamente entre shards e nós quando o tráfego explode, sem necessidade de split com downtime nem migração entre engines.

- Mesclagem em segundo plano desacoplada de consultas online:

  A mesclagem e a reutilização de dados intensivos em disco podem ser deslocadas para máquinas independentes de baixo custo, garantindo latência estável de consulta mesmo sob alta concorrência.

### Uma única base cobre o stack completo, reduzindo custos operacionais

- Adeus à montagem de múltiplos serviços externos:

  Uma única imagem hospeda o banco de dados (incluindo busca vetorial e de texto completo), o armazenamento de objetos S3 e, sob demanda, resolução de domínios, solicitação automatizada de certificados, e-mail, tarefas agendadas e runtime de funções serverless.

  Não é mais necessário configurar credenciais repetidamente entre dezenas de serviços de nuvem externos; autorização, cota e revogação com um clique são unificados em torno de uma única organização.

- Proteção nativa e medição por uso:

  Controles de timeout em quatro níveis, cotas de recursos e medição de uso em tempo real cobrem todos os protocolos, bloqueando tarefas descontroladas e facilitando a cobrança baseada no consumo efetivo.

## Tutorial de desenvolvimento em máquina única

A imagem oficial é publicada no [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), disponível em arquiteturas Linux AMD64 e ARM64, construída sobre `distroless` não privilegiado.

A imagem inclui o servidor `anydbd`, o cliente `anydb` e a configuração padrão de nó único; ao iniciar, o armazenamento de objetos, o PostgreSQL, o gateway S3 e a interface de gerenciamento e monitoração já ficam ativos.

### Início com um único comando

Faça o pull da imagem e inicie a instância de nó único com volume persistente, substituindo a senha pela sua:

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

As portas locais expostas por padrão são:

- `127.0.0.1:5432`: entrada do protocolo PostgreSQL, com nome de usuário e banco padrão ambos `anydb`.
- `127.0.0.1:9000`: entrada do armazenamento de objetos S3, com verificação de assinatura SigV4 habilitada por padrão.
- `127.0.0.1:9187`: entrada de gestão operacional, com `/livez` (verificação de liveness), `/healthz` (verificação de readiness) e `/metrics` (métricas de monitoramento).

Se desejar montar os dados diretamente em um diretório do host, recomenda-se passar `--user` compatível com o usuário atual para evitar falta de permissão de escrita no container não privilegiado (UID padrão `65532`):

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Verificar o estado de saúde do nó

Confirme que os nós estão prontos e verifique a saída das métricas:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Também é possível executar diretamente o comando de diagnóstico integrado à imagem para testar a pilha de protocolos do PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Conecte-se ao banco de dados e verifique a persistência

A imagem inclui o cliente `anydb`, que permite criar tabelas e realizar consultas diretamente, mesmo que o `psql` não esteja instalado na máquina hospedeira:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Se o `psql` ou um driver PostgreSQL para qualquer linguagem estiver instalado localmente, conecte-se pelo método padrão:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Reinicie o contêiner e confirme que os dados foram persistidos no armazenamento de objetos subjacente:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Explore o gerenciamento multi-organização e o gateway S3

Crie uma organização usando o cliente integrado e visualize a lista de organizações:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Verifique a porta do gateway S3 no mesmo nó. O acesso anônimo ao caminho raiz retornará `403 AccessDenied` conforme o padrão S3, indicando que o fluxo de autenticação está em vigor:

```sh
curl -i http://127.0.0.1:9000/
```

Após emitir as chaves de acesso para a organização, aponte o endpoint de qualquer SDK ou ferramenta de linha de comando compatível com S3 para `http://127.0.0.1:9000` e leia/grave objetos dentro da mesma instância.

### Orquestre o ambiente de desenvolvimento local com Compose

Para desenvolvimento local de longo prazo, recomenda-se usar o `compose.yaml` para gerenciar senhas, volumes de dados e verificações de integridade:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Inicie e aguarde a aprovação da verificação de integridade:

```sh
docker compose up -d --wait
docker compose ps
```

Se precisar de uma orquestração de um clique com console web sem senha (pgAdmin 4, DbGate etc.) ou ambiente de referência PostgreSQL nativo, use diretamente o repositório independente de implantação em contêiner [Repositório de Implantação em Contêiner](https://github.com/anydb-run/docker) (espelho doméstico: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Tutorial de implantação em cluster

Para passar de uma implantação de nó único para um cluster, não é necessário trocar a imagem nem introduzir componentes de coordenação externos.

Basta preparar um diretório de configuração [NestedText](https://nestedtext.org/) para cada máquina hospedeira e montá-lo em `/etc/anydb` para iniciar um cluster de alta disponibilidade com três nós ou, posteriormente, dividi-lo em uma arquitetura de computação e armazenamento separados.

### Planejamento de portas e rede

Além das portas externas (`5432`, `9000`, `9187`), a comunicação QUIC entre os nós ocupará três portas UDP consecutivas a partir de `peer_listen` (padrão: `9200` a `9202`).

Antes da implantação, libere esse conjunto de portas UDP no firewall da rede interna do cluster.

### Cenário 1: Cluster simétrico de alta disponibilidade com três nós

Suponha que as três máquinas internas sejam `10.0.0.1` (nó 1), `10.0.0.2` (nó 2) e `10.0.0.3` (nó 3), formando juntas um pool de objetos com três réplicas para consenso de testemunha e código de erasure `2+1`, tolerante à falha de um único nó sem perda de dados nem interrupção do serviço.

No nó 1, crie o diretório de configuração `./conf` e escreva os quatro arquivos a seguir:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Nos nós 2 e 3, use o mesmo diretório, alterando apenas o `node_id` e o `peer_listen` em `node.nt` para `2` / `10.0.0.2:9200` e `3` / `10.0.0.3:9200`, respectivamente.

Monte os diretórios de configuração e dados locais em cada uma das três máquinas e inicie os contêineres no modo de rede da máquina hospedeira:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Após iniciar os três nós, verifique o status de prontidão dos nós e os membros do consenso de testemunha:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Nesse momento, qualquer gravação de dados nas portas `5432` ou `9000` de um nó será roteada por fragmentação e persistida automaticamente entre os nós pela camada de objetos; o lado do negócio pode conectar um balanceador de carga de camada 4 convencional ao front-end para fornecer um ponto de entrada unificado.

### Cenário 2: Separação de armazenamento e computação por função

Quando o throughput do negócio continuar a crescer, é possível implantar separadamente o armazenamento com estado e os pontos de entrada de computação sem estado, permitindo que cada camada seja escalada de forma independente.

- Gateway de protocolo sem estado independente (por exemplo, nó 4 `10.0.0.4`):

  Em `node.nt`, desative o armazenamento local e o consenso, mantendo apenas a lista de roteamento para o cluster de back-end, e coloque apenas `pg.nt` ou `s3.nt` no diretório de configuração.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Nó de compactação assíncrona independente:

  Em uma máquina de baixo custo, configure o `compact.nt` e execute `anydbd --roles compact` ou o daemon independente `anydb-compactd`.

  Mova a fusão LSM e a coleta de lixo para fora dos nós de consulta online.

- Reforço com TLS bidirecional entre data centers:

  Ao se comunicar pela internet pública, os nós devem configurar no segmento `tls` de `node.nt` os campos completos `peer_ca_cert`, `peer_cert` e `peer_key` para habilitar a autenticação e criptografia bidirecionais QUIC entre os nós.

- Gravação direta em NVMe bare-metal no Linux:

  Nos nós de armazenamento de produção, declare o caminho do dispositivo de bloco nu no campo `nvme_li` de `obj.nt`.

  Na inicialização de um disco nu em branco, é necessário aprovar explicitamente a identidade do dispositivo com `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` para evitar gravações acidentais em discos do sistema.

### Consulta rápida de itens de configuração

Explicação dos campos comuns em `node.nt`:

- `node_id`: Número exclusivo do nó dentro do cluster.
- `worker_core_cnt`: Número de núcleos de trabalho. O sistema vinculará um loop de eventos independente a cada núcleo de trabalho e reservará núcleos adicionais para infraestrutura, lidando com recuperação em segundo plano e fluxos de alteração.
- `pin_cpu_li`: Lista opcional de núcleos de CPU para vinculação (por exemplo, `1,2,3,4`), usada para isolamento entre núcleos em ambientes de produção.
- `keyspace_prefix`: Prefixo lógico compartilhado pelo espaço de chaves de todos os motores.
- `data_dir`: Caminho local para gravação dos segmentos de objetos e metadados de diretório.
- `admin_listen`: Endereço de escuta para verificações de integridade, métricas de monitoramento e interface de gerenciamento.
- `peer_listen`: Endereço de escuta do canal interno QUIC entre os nós.
- `consensus`: Identificador do cluster `cluster_id`, lista de membros do consenso `consensus_peer_li`, lista de seeds `seed_li`, lista de testemunhas `witness_li` e número inicial de fragmentos `shard_count`.
- `tls`: Configurações de segurança para transmissão entre clientes e nós, incluindo `mode` (`disabled`, `allow`, `require`), `cert`, `key` e, para autenticação bidirecional entre nós, `peer_ca_cert`, `peer_cert` e `peer_key`.
- Arquivos de função opcionais: no mesmo diretório, podem ser adicionados ou removidos conforme necessário os arquivos `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` e `mail.nt`.

## Compilação a partir do código-fonte

Se precisar reduzir o tamanho do binário por função ou participar do desenvolvimento do kernel, inicialize e compile a partir do diretório raiz do repositório principal:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Exemplos de compilação independente combinada por função:

```sh
# Compilar apenas a base de armazenamento (objetos, chave-valor, consenso e compactação)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Compilar apenas o gateway PostgreSQL e S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Verificação do workspace de repositório único, execução de testes por módulo e instruções de compilação offline; consulte [Compilação e Teste de Repositório Único](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Repositórios relacionados e leituras complementares

- [Imagem oficial do Docker Hub](https://hub.docker.com/r/anydb/anydb): imagens pré-compiladas para as arquiteturas Linux AMD64 e ARM64.
- [Orquestração de contêineres e ambiente de desenvolvimento com um clique](https://github.com/anydb-run/docker): orquestração de desenvolvimento em máquina única e com dois bancos de dados, ambiente de comparação com PostgreSQL nativo e console web.
- [Suíte de testes de compatibilidade](https://atomgit.com/anydb/compat): validação de compatibilidade ponta a ponta para drivers reais e aplicações de código aberto.
- [Espaço de trabalho de avaliação de desempenho](https://atomgit.com/anydb/bench): testes de benchmark com cargas mistas de YCSB, TPC-H e armazenamento de objetos.
