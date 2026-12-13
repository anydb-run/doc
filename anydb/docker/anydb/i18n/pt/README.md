# Implantação em Container e Publicação de Imagens do AnyDB

Fornece imagens de container multiarquitetura para o AnyDB, um cluster de orquestração de demonstração local e ferramentas de publicação em repositórios públicos.

As imagens são encapsuladas em um runtime dinâmico mínimo, equilibrando tamanho compacto com capacidade de extensão externa, e permitem conectar-se a um cluster TiKV para experimentar os serviços de protocolo PostgreSQL, MariaDB e Valkey sem configuração adicional.

## Descrição dos Diretórios

- `.dockerignore`: lista de permissão do contexto de build, permitindo apenas artefatos de compilação e o diretório de configuração padrão
- `.env`: variáveis de ambiente com as tags de imagem padrão e as portas mapeadas no host usadas na orquestração de demonstração
- `Dockerfile`: definição de imagem de runtime leve para empacotamento de artefatos multiarquitetura
- `Dockerfile.source`: definição de build multiestágio independente a partir do código-fonte para ambientes sem cross-compilador
- `dist.js`: script baseado no Bun para compilação multiarquitetura e push em repositórios públicos
- `docker-compose.yml`: arquivo de orquestração de cluster de demonstração em nó único, com montagem explícita de diretórios de dados persistentes
- `conf/anydb.nt`: modelo de configuração do serviço principal dentro do container, com conexão padrão ao nó PD na mesma rede
- `conf/pd.toml`: configuração do serviço PD em réplica única
- `conf/tikv.toml`: configuração de armazenamento TiKV com interface de segunda geração e TTL habilitados

## Seleção de Imagem e Estratégia de Build

- O runtime base utiliza a variante não privilegiada [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), mantendo apenas as bibliotecas dinâmicas mínimas de runtime e certificados, removendo interpretadores de comandos e gerenciadores de pacotes, o que reduz o tamanho sem perder a capacidade de carregar dinamicamente extensões externas do PostgreSQL
- Em tempo de compilação são habilitadas otimização completa de tempo de link, unidade de compilação única, política de abortação direta de exceções e poda de símbolos; os executáveis de dupla arquitetura são produzidos por cross-compilação no host e instalados diretamente na imagem base
- Quanto ao baseline de instruções de processador, plataformas desktop e servidor exigem suporte aos conjuntos de instruções AVX2 e AES, enquanto plataformas embarcadas e servidores de alta densidade exigem suporte a instruções estendidas de criptografia e vetoriais

## Iniciar o Cluster de Demonstração

A orquestração a seguir inicia simultaneamente o nó de agendamento de metadados, o nó de armazenamento chave-valor distribuído e o serviço principal, montando os diretórios de dados persistentes diretamente no diretório de trabalho do host, o que facilita observar gravações em disco e preservar o estado após a reconstrução dos containers.

1. Crie os diretórios de montagem persistente no host e inicie o cluster em segundo plano:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. O mapeamento de volumes entre host e container é o seguinte:

- `./data/pd` montado no nó de agendamento em `/pd-data`, para preservar persistentemente a topologia do cluster e o estado de atribuição de timestamps
- `./data/tikv` montado no nó de armazenamento em `/tikv-data`, para preservar persistentemente os dados de chave-valor em nível inferior e os logs

3. Verifique o estado de saúde do cluster e os probes embutidos:

```bash
# Verificar o estado de execução dos containers e os health checks
docker compose ps

# Executar a ferramenta de diagnóstico embutida, validando a conectividade dos nós de metadados, do motor de armazenamento e dos listeners de protocolo
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Acessar os probes de saúde e liveness da interface de administração
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Conecte-se às portas de escuta de cada protocolo para experimentar leitura e escrita:

```bash
# Conectar à porta do protocolo PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Conectar à porta do protocolo MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Conectar à porta do protocolo Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Verifique o diretório persistente, pare e redefina os dados:

```bash
# Inspecionar os arquivos de dados persistentes no diretório montado no host
ls -lh data/tikv data/pd

# Parar e desmontar apenas os containers, preservando os dados em disco no host para restauração futura
docker compose down

# Limpar o diretório de dados local ao inicializar um cluster totalmente novo
rm -rf data/pd data/tikv
```

Se o host tiver um contexto de daemon nomeado individualmente ativo, adicione o parâmetro `--context` ou exporte a variável de ambiente correspondente antes de executar o comando de orquestração.

## Compilar e Publicar em Repositório Público

### Requisitos de Ambiente

- Runtime Bun necessário para executar o script de publicação
- Ferramenta de compilação com o compilador Rust nightly e os componentes de fonte da biblioteca padrão na versão especificada
- Zig e builder encapsulador para cross-compilação multiarquitetura
- Ambiente de engine de container com autenticação prévia realizada no repositório público de imagens de destino

### Fluxo de Publicação em Um Comando

Ao entrar no diretório do container, é possível executar, conforme a necessidade, uma visualização, um push formal em repositório público ou uma validação local de arquitetura única:

```bash
cd anydb/docker/anydb

# Visualizar o contexto identificado, o nome do repositório, a versão e a sequência de comandos a serem executados
./dist.js --dry-run

# Compilar em cross os artefatos de dupla arquitetura, criar uma imagem de manifest misto e fazer push no repositório público
./dist.js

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
- `--dry-run`: imprime apenas os resultados de análise e o plano de comandos, sem acionar compilação real ou push de imagem

### Build Multiestágio Independente a partir do Código-Fonte

Em ambientes de CI sem cross-compilador pré-instalado, é possível executar o arquivo de descrição multiestágio padrão na raiz do workspace para concluir o empacotamento e o push:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
