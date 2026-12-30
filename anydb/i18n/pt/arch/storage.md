# Camada de Armazenamento de Objetos

A camada de armazenamento de objetos é a base de persistência de todo o sistema, com design de nós par a par que estabelece consenso sem dependência de serviços externos. Os dados são armazenados com codificação de correção de erros (erasure coding) e compressão transparente em camadas, suportando expansão online a quente sem interrupção do serviço.

## Compatível com o protocolo S3

- Interface padrão pronta para uso:

  Compatível nativamente com o protocolo S3, suportando autenticação por assinatura, upload em partes, controle de versões, criptografia no lado do servidor, políticas de acesso, configuração de CORS e limpeza automática por ciclo de vida.

  Clientes e ferramentas S3 existentes em diversas linguagens podem se conectar diretamente, sem necessidade de modificações.

- Otimização integrada para objetos grandes e pequenos:

  Objetos pequenos são agrupados automaticamente antes da escrita, evitando que um volume massivo de arquivos pequenos sobrecarregue o índice; objetos grandes usam leitura e escrita em fluxo, sem manter o arquivo inteiro em memória.

  Metadados de buckets e objetos reutilizam a camada de chave-valor distribuída; os blocos de dados reais são gravados diretamente na camada de armazenamento de objetos.

## Armazenamento com codificação de correção de erros

- Configuração flexível conforme o tamanho do cluster:

  A codificação de correção de erros divide os dados em `K` blocos de dados e calcula `M` blocos de verificação, totalizando `K+M` fragments distribuídos em diferentes nós ou discos.

  Independentemente de serem blocos de dados ou de verificação, desde que o número de fragments corrompidos simultaneamente não ultrapasse `M`, qualquer conjunto de `K` fragments restantes é suficiente para reconstruir os dados originais por completo.

  Por exemplo, em `2+1` (total de 3 fragments), a falha de qualquer um permite recuperação com os 2 restantes; em `4+2` (total de 6 fragments), a falha simultânea de quaisquer 2 ainda permite recuperação completa.

  Em máquina única, a configuração padrão é gravação direta (`1+0`), sem redundância adicional.

  Quanto mais nós no cluster, mais os blocos de verificação podem ser distribuídos entre blocos de dados, reduzindo o custo efetivo de armazenamento por unidade.

  Um cluster de 3 nós pode usar `2+1`, exigindo apenas 1,5× o espaço e economizando 50% de discos em relação a três réplicas; com 6+ discos, é possível usar `4+2`, tolerando simultaneamente a falha de dois discos com o mesmo fator de 1,5×; clusters com 10+ discos podem usar `8+2` ou `16+4`, exigindo apenas 1,25× o espaço e economizando mais de 58% de discos em relação a três réplicas.

- Pulo de discos lentos e leitura em paralelo:

  O sistema monitora em tempo real a saúde de cada disco, pulando automaticamente discos lentos ou com falha.

  Na leitura, múltiplos discos são consultados em paralelo; assim que `K` fragments forem reunidos, os dados completos são montados imediatamente, sem que um disco lento atrase a resposta global.

- Autorreparo em segundo plano e desvio automático:

  Inspeções periódicas em segundo plano reparam fragments de dados corrompidos ou ausentes.

  Ao detectar tráfego intenso de leitura/escrita online, as tarefas de autorreparo reduzem automaticamente a velocidade para não competir com a largura de banda dos serviços.

## Compressão transparente em camadas

- Compressão por temperatura (quente/fria):

  A base integra `mzstd` (Zstandard) e LZ4, ambos implementados em Rust puro.

  Dados quentes usam compressão ultrarrápida para manter a latência baixa; dados mornos e frios usam `mzstd` de alta taxa de compressão com suporte a dicionário compartilhado; para dados comuns como registros de banco de dados, JSON, logs e texto, é possível economizar adicionalmente 50% a 75% do espaço.

- Pulo automático de dados incompressíveis:

  Identifica automaticamente formatos já comprimidos como JPEG, PNG, WebP, MP4, GZIP, além de dados criptografados de alta entropia; quando a compressão não é viável, o dado é gravado como está sem desperdiçar CPU; quando o ganho de compressão é mínimo, o original também é salvo automaticamente.

- Redução de custo acumulada:

  A combinação de codificação de correção de erros com compressão transparente reduz o uso de discos para textos e dados estruturados comuns a um quarto a um oitavo do espaço exigido pelo esquema tradicional de três réplicas não comprimidas.

## Expansão online a quente e desativação graciosa

- Upgrade online de pool existente (ex.: de `2+1` para `8+2`):

  O layout `K+M` dos pools de armazenamento existentes é imutável em disco; a expansão não exige reescrita ou recálculo dos dados nos discos antigos.

  Após a expansão do cluster, basta organizar as novas máquinas em um novo pool com proporção mais larga e eficiente em espaço (ex.: `8+2`). O sistema executa uma pré-verificação de que todos os novos nós estão online, o número de discos corresponde e não há conflito de endereços, e então ativa o pool atomicamente, sem nenhuma interrupção do serviço.

  Cada nó monitora continuamente em segundo plano as mudanças na topologia do cluster; ao adicionar, remover nós ou alterar endereços, as conexões são atualizadas a quente automaticamente, sem necessidade de reiniciar o serviço.

- Direcionamento de dados novos por peso:

  O peso de escrita de cada pool pode ser ajustado independentemente. Após a ativação do novo pool, ao aumentar seu peso, os dados novos fluem automaticamente para o pool mais eficiente em espaço, enquanto os dados antigos permanecem no pool original e continuam a ser lidos normalmente.

- Esvaziamento com limite de velocidade e aposentação segura de pools antigos:

  Para aposentar um pool antigo `2+1` ou excluir máquinas obsoletas, defina o peso do pool para 0, entrando no estado de esvaziamento.

  Em segundo plano, os dados antigos são migrados para o novo pool com limite de velocidade, com suporte a retomar de ponto de interrupção e verificação de conteúdo; após a troca do índice, os dados antigos são removidos. Em caso de escrita concorrente, o processo se desvia automaticamente; uma vez esvaziado, o pool antigo pode ser aposentado com segurança ou as máquinas podem ser recuperadas.

## Protocolo de consenso e roteamento consistente

- Consenso de testemunho QuePaxa:

  Baseado no [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) desenvolvido internamente, gerencia a membresia do cluster, a atribuição de fragments e a transição entre primário e secundário, sem depender de um cluster de metadados separado.

  Em condições normais, um único ida-e-volta de rede confirma o commit; em caso de instabilidade de rede ou falha de nó, a convergência é automaticamente restabelecida para evitar split-brain.

- Roteamento consistente MementoHash:

  Baseado no [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash), mapeia fragments uniformemente para os nós, sem necessidade de manter um anel de nós virtuais pesado.

  Ao adicionar ou remover nós, apenas a pequena porção de dados afetada é migrada, evitando que a expansão cause uma migração em massa de dados em todo o cluster.

## Diretório local e gravação direta em disco cru (Linux)

Para desenvolvimento e implantação leve, leitura e gravação diretas em diretório local, prontas para uso imediato.

Em clusters de produção Linux, é possível assumir discos crus diretamente, contornando o sistema de arquivos para reduzir sobrecarga adicional.

## Próximos passos

- [Camada de banco de dados relacional](./db.md): conheça o motor de chave-valor distribuído construído sobre o armazenamento de objetos, o cache de dois níveis e a implementação compatível com PostgreSQL.
- [Provisionamento e implantação do armazenamento de objetos](../storage/provision.md): configure pools de armazenamento e chaves de acesso.
- [Leitura/escrita e integração de clientes](../storage/usage.md): use AWS CLI e SDKs para ler e gravar objetos.
- [Expansão online e operações](../storage/ops.md): pré-verificação, montagem de pool novo, direcionamento por peso e esvaziamento de pool antigo.
- [Referência de configuração](../deploy/config.md): consulte a descrição completa das opções de configuração de `obj.nt` e `s3.nt`.
