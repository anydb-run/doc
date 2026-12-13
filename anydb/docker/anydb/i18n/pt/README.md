# Construção e publicação pública de imagens de contêiner do AnyDB

Fornece definições de imagens de contêiner multiarquitetura para o AnyDB, configurações de serviços básicos e ferramentas de compilação e envio automatizadas.

A imagem é encapsulada sobre uma base de runtime dinâmico minimalista, reduzindo o tamanho e preservando a capacidade de carregar dinamicamente módulos de extensão externos. Pronta para uso, ela se conecta a clusters de armazenamento chave-valor distribuídos e oferece serviços com protocolos compatíveis.

## Descrição dos Diretórios

- `.dockerignore`: lista de permissões do contexto de construção, permitindo apenas artefatos de compilação cruzada e o diretório de configurações padrão
- `Dockerfile`: definição de imagem de runtime leve para empacotamento de artefatos multiarquitetura
- `Dockerfile.source`: definição de build multiestágio independente a partir do código-fonte para ambientes sem cross-compilador
- `dist.js`: script baseado em Bun para compilação multiarquitetura, envio para repositórios públicos e sincronização da página de resumo
- `conf/anydb.nt`: modelo de configuração padrão do servidor incluído na imagem

## Inicialização rápida de um cluster de contêineres

O ambiente de experiência diária, a orquestração de demonstrações e o ambiente de desenvolvimento local com um clique (com console de administração) foram separados em um repositório filho independente. Clone diretamente esse repositório de implantação para iniciar:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Iniciar um cluster de demonstração leve (monta automaticamente ./data/pd e ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# Ou usar o script de desenvolvimento e depuração com um clique para iniciar o ambiente local completo com console integrado
cd dev && ./up.js
```

Se o GitHub não estiver acessível, use o endereço do AtomGit para clonar: `https://atomgit.com/anydb/docker.git`. Para mais informações sobre diretórios e opções, consulte o [repositório de implantação de contêineres](https://github.com/anydb-run/docker).

## Seleção de Imagem e Estratégia de Build

- A base de execução utiliza a variante sem privilégios do [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), mantendo apenas as bibliotecas dinâmicas mínimas do runtime e os certificados, removendo o interpretador de comandos e o gerenciador de pacotes, mas preservando a capacidade de carregar dinamicamente extensões externas
- Em tempo de compilação são habilitadas otimização completa de tempo de link, unidade de compilação única, política de abortação direta de exceções e poda de símbolos; os executáveis de dupla arquitetura são produzidos por cross-compilação no host e instalados diretamente na imagem base
- Quanto ao baseline de instruções de processador, plataformas desktop e servidor exigem suporte aos conjuntos de instruções AVX2 e AES, enquanto plataformas embarcadas e servidores de alta densidade exigem suporte a instruções estendidas de criptografia e vetoriais

## Compilar e Publicar em Repositório Público

### Requisitos de Ambiente

- Runtime Bun necessário para executar o script de publicação
- Ferramenta de compilação com o compilador Rust nightly e os componentes de fonte da biblioteca padrão na versão especificada
- Zig e builder encapsulador para cross-compilação multiarquitetura
- Ambiente de engine de container com autenticação prévia realizada no repositório público de imagens de destino

### Fluxo de Publicação em Um Comando

Após entrar no diretório de empacotamento da imagem, é possível executar, conforme a necessidade: pré-visualização, envio oficial para o repositório público, atualização apenas da página de resumo ou verificação local de arquitetura única:

```bash
cd anydb/docker/anydb

# Visualizar o contexto identificado, o nome do repositório, a versão e a sequência de comandos a serem executados
./dist.js --dry-run

# Compilar cruzadamente artefatos para duas arquiteturas, criar uma imagem com manifesto misto, enviar para o repositório público e sincronizar a página de resumo em inglês
./dist.js

# Sincronizar apenas a página de resumo em inglês do repositório no Docker Hub, sem acionar a compilação e o envio da imagem
./dist.js --readme-only

# Construir localmente apenas a imagem da arquitetura atual para validação, sem push em repositório público
./dist.js --no-push --platforms linux/arm64
```

Descrição das opções comuns do script:

- `--image`: sobrescreve o nome do repositório de imagem de destino; quando não informado, dá prioridade à variável de ambiente ou ao repositório padrão da conta atualmente autenticada
- `--tag`: adiciona a tag de imagem da publicação especificada; por padrão, publica simultaneamente a tag de versão, a tag de versão com resumo do commit e a tag latest padrão
- `--platforms`: sobrescreve a lista de plataformas de build de destino; por padrão, abrange as arquiteturas de processador mais comuns em PCs pessoais e hosts de nuvem
- `--glibc`: sobrescreve o sufixo da versão mínima compatível da biblioteca base de destino
- `--context`: especifica explicitamente o nome do contexto da engine de container; quando não informado, detecta automaticamente cada nó ativo
- `--builder`: sobrescreve o nome da instância do builder multiarquitetura
- `--skip-build`: pula a etapa de build do compilador e reutiliza diretamente os artefatos de liberação já existentes no diretório de destino local para re-empacotar
- `--no-push`: desativa a ação de push em repositório público; em build de plataforma única, instala diretamente no repositório local de imagens
- `--readme`: especifica explicitamente o caminho do documento usado para atualizar a página de resumo do repositório no Docker Hub (por padrão, prioriza-se o documento raiz do repositório de implantação; em caso de estouro do limite, recorre-se ao documento-fonte embutido, inteiramente em inglês)
- `--readme-only`: sincroniza e atualiza apenas a página de resumo do repositório no Docker Hub, pulando a compilação e o envio da imagem
- `--no-readme`: após o envio da imagem, pula a sincronização da página de resumo do repositório no Docker Hub
- `--dry-run`: imprime apenas os resultados de análise e o plano de comandos, sem acionar compilação real ou push de imagem

### Build Multiestágio Independente a partir do Código-Fonte

Em ambientes de integração contínua sem compilador cruzado pré-instalado, é possível executar o arquivo de descrição padrão de múltiplas etapas no diretório raiz do workspace do código principal para concluir o empacotamento e o envio:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
