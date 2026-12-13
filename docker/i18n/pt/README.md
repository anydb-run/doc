# Orquestração de Contêineres AnyDB e Ambiente de Desenvolvimento Local

Configurações de orquestração de contêineres para iniciar rapidamente um cluster de demonstração AnyDB e um ambiente local completo para desenvolvimento e depuração, com montagens de volumes de dados persistentes prontas para uso e acesso integrado ao console de administração.

## Clonagem do Repositório de Implantação

Clone o diretório de implantação do repositório público de hospedagem de código para começar imediatamente — não é necessário baixar todo o repositório de origem:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

Em redes baseadas na China, você também pode clonar a partir da fonte AtomGit:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Visão Geral do Diretório

- `.env.example`: Arquivo de exemplo de variáveis de ambiente para o cluster de demonstração, incluindo tags de imagem padrão, portas mapeadas no loopback do host e credenciais de exemplo
- `docker-compose.yml`: Arquivo leve de orquestração para o cluster de demonstração, que inicia sequencialmente o agendador de metadados, os nós de armazenamento chave-valor e o serviço principal
- `conf/anydb.nt`: Modelo de configuração do serviço principal dentro do contêiner, configurado por padrão para se conectar ao agendador na mesma rede e expor as portas de protocolo de compatibilidade
- `conf/pd.toml`: Configuração do agendador de metadados com réplica única
- `conf/tikv.toml`: Configuração de armazenamento distribuído com interfaces de segunda geração e limpeza baseada em TTL ativada
- `conf/pgadmin/servers.json`: Lista pré-configurada de parâmetros de conexão sem senha; as senhas de login do backend são injetadas automaticamente por meio de variáveis de ambiente
- `dev/docker-compose.yml`: Arquivo de orquestração para desenvolvimento e depuração local, que adiciona um serviço de console sem necessidade de login sobre o cluster de demonstração
- `dev/up.js`: Script de um clique para inicializar chaves e o idioma do sistema, e em seguida iniciar todos os serviços de desenvolvimento
- `dev/down.js`: Script para encerrar o cluster de desenvolvimento; os diretórios locais de dados persistentes são preservados por padrão

## Ambiente de Desenvolvimento Local com um Clique

Ideal para o desenvolvimento local diário e testes de integração; inicia simultaneamente o nó de metadados, o mecanismo de armazenamento, o serviço principal e o console de administração integrado:

```bash
cd dev
./up.js
```

O script de inicialização realiza automaticamente a seguinte configuração:

- Na primeira execução, ele gera um arquivo de configuração de ambiente local legível apenas pelo usuário atual, gravando senhas aleatórias para conexão com o banco de dados e o cache do backend, a fim de manter as credenciais fora dos argumentos de linha de comando ou do histórico do repositório
- Ele detecta automaticamente o idioma da interface do sistema operacional host e o grava nas preferências do console, eliminando a necessidade de alternar manualmente entre idiomas ou inserir credenciais de login do console
- Uma entrada de conexão já está pré-configurada no console, permitindo que você abra diretamente a interface de gerenciamento de bancos de dados e tabelas sem precisar preencher manualmente endereços de host ou senhas de banco de dados
- Após a conclusão da inicialização, um navegador é aberto automaticamente em ambientes desktop para acessar o console, e todos os comandos de conexão de protocolo, juntamente com a senha de acesso ao cache, são exibidos

Descrição dos parâmetros comuns:

- `--pull`: Baixa a imagem mais recente do registro público antes de iniciar
- `--no-open`: Pula a abertura automática de uma janela de navegador após a conclusão da inicialização e da configuração de idioma
- `--context`: Especifica explicitamente o nome do contexto do motor de contêiner; se omitido, os daemons disponíveis são detectados automaticamente
- `--lang`: Substitui manualmente o código do idioma da interface; se omitido, ele se ajusta automaticamente ao idioma do sistema host

Interromper o cluster de desenvolvimento:

```bash
# Interrompe e remove apenas os contêineres; dados persistentes e configurações locais de senha são mantidos
./down.js

# Interrompe os contêineres e também limpa o diretório de dados persistentes
./down.js --clean
```

## Iniciando o Cluster de Demonstração

A orquestração a seguir é adequada para verificações mínimas ou testes em servidor, montando explicitamente diretórios persistentes no diretório de trabalho do host:

1. Crie o diretório de montagem persistente e inicie em segundo plano:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Os mapeamentos de volumes de dados entre host e contêiner são os seguintes:

- `./data/pd` é montado no diretório `/pd-data` do contêiner de agendamento, armazenando persistentemente a topologia do cluster e o estado do carimbo de data/hora
- `./data/tikv` é montado no diretório `/tikv-data` do contêiner de armazenamento, armazenando persistentemente os dados chave-valor subjacentes e os logs

A orquestração de demonstração, por padrão, vincula-se apenas ao endereço de loopback do host e permite acesso local rápido sem senha por meio de variáveis de ambiente; para expô-la publicamente ou implantá-la em produção, consulte o arquivo de ambiente de exemplo para configurar as credenciais de acesso de forma independente e remover a flag de acesso sem senha.

3. Verificar o status do cluster e sondar os endpoints:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Conecte-se a cada porta de protocolo compatível para um teste:

```bash
# Conecte-se à porta do protocolo PostgreSQL
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Conectar à porta do protocolo MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Conectar à porta do protocolo Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Verificar gravações em disco, interromper ou redefinir os dados:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Código-fonte da imagem e lançamentos públicos

As imagens de tempo de execução leves e multiarquitetura são empacotadas com base em um ambiente de tempo de execução dinâmico, não privilegiado e minimalista do Debian. Os scripts de compilação e os arquivos de descrição correspondentes são mantidos no subdiretório de empacotamento de contêineres do repositório principal de código-fonte: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) e [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
