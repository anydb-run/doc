# Cluster em produção

Da máquina única ao cluster em produção, sem necessidade de trocar imagens nem introduzir componentes de coordenação externos.

Basta preparar um diretório de configuração [NestedText](https://nestedtext.org/) para cada host e colocá-lo em `/etc/anydb` para implantar um cluster de alta disponibilidade simétrico de três nós, ou ir além e dividir por papéis em uma arquitetura de separação de armazenamento e computação.

O ambiente em produção suporta simultaneamente dois métodos de instalação: baixar o pacote binário Linux via GitHub Releases e delegar ao systemd, ou executar diretamente um container com a imagem Docker oficial.

## Instalação do binário (recomendado para bare metal em produção)

O exemplo a seguir baixa o arquivo compactado da arquitetura correspondente a partir do GitHub Releases e verifica o resumo SHA-256. Substitua `VERSION` pelo número da versão de lançamento desejado (por exemplo, `v0.1.0`) e `ARCH` por `x86_64` ou `aarch64`:

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

O arquivo compactado é extraído uniformemente para o subdiretório `anydb/`, evitando poluir o diretório de trabalho atual. A estrutura interna é a seguinte:

- `anydb/anydbd`: programa principal do servidor
- `anydb/anydb`: cliente de linha de comando e ferramentas de operações
- `anydb/conf/`: diretório de configuração padrão para máquina única (contém `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service`: modelo de unidade de serviço do systemd
- `anydb/LICENSE`: licença de código aberto

Instale o binário, o diretório de configuração e a unidade de serviço do systemd nos caminhos do sistema, e crie o diretório de dados:

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

Em ambientes de produção, defina `ANYDB_POSTGRESQL_PASSWORD` por meio de `/etc/default/anydb` ou do arquivo de sobrescrita do systemd (`sudo systemctl edit anydb`), evitando codificar a senha diretamente na unidade; o token de administração do tenant raiz `adb1` deve ser obtido via `anydb init` após a primeira implantação.

Para a descrição dos campos e valores padrão de cada arquivo de configuração, consulte a [Referência de arquivos de configuração](./config.md).

## Planejamento de portas e rede

Além das portas públicas (`5432`, `9000`, `9187`), a comunicação QUIC entre nós ocupa três portas UDP consecutivas a partir de `peer_listen` (padrão: de `9200` a `9202`).

Antes da implantação, libere este conjunto de portas UDP no firewall da rede interna do cluster.

`admin_listen` fornece verificações de saúde, métricas de monitoramento e interfaces administrativas; em produção, vincule-o a um endereço de rede interna ou local, evitando exposição direta à internet.

## Cenário 1: cluster de alta disponibilidade simétrico de três nós

Considere três hosts de rede interna, respectivamente `10.0.0.1` (nó 1), `10.0.0.2` (nó 2) e `10.0.0.3` (nó 3), que juntos formam um consenso de testemunha com três réplicas e um pool de objetos com código de correção de erros `2+1`, tolerando a falha de um único nó sem perda de dados nem interrupção do serviço.

No nó 1, crie o diretório de configuração `./conf` e escreva os quatro arquivos a seguir:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 10.0.0.1:9187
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

Nos nós 2 e 3, use o mesmo diretório, alterando apenas `node_id`, `admin_listen` e `peer_listen` em `node.nt` para os valores do nó 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) e do nó 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`), respectivamente.

Inicie o serviço nos três hosts usando qualquer um dos métodos a seguir.

Método A: inicialização via systemd em bare metal

Copie a configuração para `/etc/anydb`, defina a senha do banco em `/etc/default/anydb` e inicie:

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Também é possível verificar o comando de inicialização diretamente em primeiro plano:

```sh
anydbd --conf-dir /etc/anydb
```

Método B: inicialização via container Docker

Em cada um dos três hosts, monte os diretórios locais de configuração e dados e inicie o container em modo de rede do host:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Com os três nós em execução, verifique o estado de prontidão dos nós e o estado do consenso de testemunha:

Primeiro, obtenha as credenciais administrativas a partir do token de uso único do tenant raiz `adb1` retornado pela resposta do nó, em seguida execute as consultas de administração a seguir.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

Ao gravar dados na porta `5432` ou `9000` de qualquer nó, a persistência entre nós é automaticamente concluída por meio do roteamento de sharding e da camada de objetos; no lado de negócios, basta acoplar um balanceador de carga de camada 4 convencional na frente para fornecer uma entrada unificada.

## Cenário 2: cluster com separação de armazenamento e computação por papéis

Quando o throughput de negócios continua a crescer, é possível separar a implantação do armazenamento com estado e a entrada de computação sem estado, permitindo o dimensionamento independente de cada camada.

- Gateway de protocolo sem estado independente (por exemplo, nó 4 `10.0.0.4`):

  Em `node.nt`, desative o armazenamento local e o consenso, mantendo apenas a lista de roteamento apontando para o cluster de backend, e coloque no diretório de configuração somente `pg.nt` ou `s3.nt`.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 10.0.0.4:9187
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

  Em máquinas de baixo custo, configure `compact.nt` e execute `anydbd --roles compact` ou o daemon independente `anydb-compactd`.

  Mova a fusão LSM e a coleta de lixo para fora dos nós de consulta online.

- Reforço com TLS mútuo entre data centers:

  Quando os nós se comunicam pela internet, é obrigatório configurar `peer_ca_cert`, `peer_cert` e `peer_key` completos na seção `tls` de `node.nt`, habilitando autenticação mútua e criptografia QUIC entre nós.

- Escrita direta em NVMe bruto no Linux:

  Os nós de armazenamento em produção podem declarar o caminho do dispositivo de bloco bruto em `nvme_li` de `obj.nt`.

  Na primeira inicialização de um disco bruto em branco, é necessário aprovar explicitamente a identidade do dispositivo via `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>`, evitando gravação acidental na partição do sistema.

## Próximos passos

- [Inicialização e gerenciamento de credenciais](./init.md): complete a inicialização unificada de todos os motores nos nós do cluster por meio de `admin_uds` e `anydb init`.
- [Provisionamento e permissões do PostgreSQL](../pg/provision.md): conecte-se ao banco de dados, gerencie recursos multiorganização, utilize extensões integradas e consulte o consumo.
- [Provisionamento e implantação de armazenamento de objetos](../storage/provision.md): obtenha as chaves de acesso e leia/grave objetos por meio de AWS CLI ou SDK.
- [Dimensionamento online e operações de armazenamento de objetos](../storage/ops.md): pré-checagem, dimensionamento a quente, direcionamento por peso e esvaziamento gracioso.
- [Provisionamento e implantação de runtime de funções](../fn/provision.md): implante funções, gerencie chaves e configure gatilhos.
- [Referência de arquivos de configuração](./config.md): consulte a documentação completa de todos os arquivos de configuração `.nt` e variáveis de ambiente.
- [Visão Geral da Arquitetura](../arch/overview.md): compreender o design em camadas, a governança multiinquilino e a integração entre as camadas (consulte [Camada de Armazenamento de Objetos](../arch/storage.md) e [Camada de Banco de Dados Relacional](../arch/db.md)).
