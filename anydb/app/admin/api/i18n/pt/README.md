# Interface de Gerenciamento de Organização do AnyDB

Conecte-se aos bancos de dados de gerenciamento e faturamento via [hivk](https://docs.rs/hivk/). A plataforma configura grupos de computação; administradores da organização atribuem usuários de banco de dados a grupos, e programas financeiros leem apenas o uso de sua própria organização.

Para a configuração de conexão, use `hivk::Conf` diretamente. `io_uring` é habilitado por padrão no Linux. Para permitir que a aplicação escolha o backend, desative o recurso padrão desta biblioteca e habilite o backend [hio](https://docs.rs/hio/) necessário na aplicação.

O número da organização aqui vem da fonte atual do AnyDB. Sites a jusante do fornecedor de software podem atribuir números de organização locais de forma independente; o backend deve confrontar ambos com o comprovante de ativação. Usuários do site podem se juntar a múltiplas organizações; projetos pertencem a organizações, e bancos de dados pertencem a projetos. Membros de projetos consultam projetos autorizados através do base0 e não detêm credenciais no nível da organização.

## Visualizar o Uso de Cada Banco de Dados Nesta Organização

Lido por mês do calendário UTC. O exemplo abaixo fornece uma senha somente de leitura via variável de ambiente e lista os bancos de dados registrados para a organização 42 em dezembro de 2026.

```rust
use std::{
  env,
  io::{Write, stdout},
};

use anydb_admin::{
  error::{Error, Result},
  usage::{Reader, Scope},
};
use hivk::Conf;

#[hio::main]
async fn main() -> Result<()> {
  let password = env::var("ANYDB_READER_PASSWORD").map_err(|_| Error::Credential)?;
  let mut conf = Conf::new();
  conf.addr("127.0.0.1", 6379);
  let org = Reader::connect(conf, 42, password.as_bytes()).await?;

  let scope = Scope {
    month: 202612,
    user: None,
  };
  let mut cursor = 0;
  loop {
    let (next, page) = org.usage_page(scope, cursor).await?;
    for (db, usage) in page {
      writeln!(stdout(), "{db} {usage:?}")?;
    }
    if next == 0 {
      break;
    }
    cursor = next;
  }
  Ok(())
}
```

- `usage_page` inicia a partir do cursor 0 e retorna o próximo cursor junto com a página atual de dados. Os campos são o motor e o ID do banco de dados, por exemplo, `pg:1` e `valkey:1`. Os campos podem se duplicar durante a iteração; desduplicar por campo e nunca somar resultados paginados diretamente para faturamento.
- Use `let query = scope.query("pg", 1);` para especificar o motor e o número do banco de dados. Chame `org.usage(query).await?` para consultar um único banco de dados. Defina `Scope.user` como `Some(7)` para ver os detalhes publicados do usuário 7. Se o banco de dados não estiver registrado, `None` é retornado; se estiver registrado, mas pendente de sincronização, o `Database.usage` retornado é `None`.
- `org.usage_li([query, scope.query("valkey", 1)]).await?` realiza uma consulta pontual em lote; também é possível passar um iterador que gera consultas. O leitor despacha as solicitações em grupos de `BATCH`. Os resultados são retornados na ordem de entrada, preservando duplicatas e espaços vazios para bancos de dados não registrados.
- `as_of_ms` é o horário de corte dos dados, `cpu_ns` é o total acumulado de nanossegundos de computação no mês corrente, `storage_byte` é o total atual de bytes lógicos e `storage_byte_sec` é o total acumulado de bytes-segundo no mês corrente. O armazenamento é acumulado com base no uso real ao longo do tempo; a capacidade atual é apenas para exibição. A CPU aceita somente o tempo de execução; não trate a latência de ponta a ponta, incluindo a espera de rede, como CPU.

## A Plataforma Publica Snapshots

O backend se conecta ao `usage::Publisher` com uma conta dedicada restrita às chaves `usage:*` no banco de dados de faturamento. Os comandos necessários são `HGET`, `HSET`, `HSETNX`, `EVAL` e `EVALSHA`. Os privilégios de configuração da conta são concedidos separadamente ao programa de operações.

`publisher.publish(42, scope.query("pg", 1), &row).await?` aceita um valor cumulativo para um único banco de dados. `Database { name, usage: None }` apenas registra um banco de dados ausente e não substitui o uso existente. Depois, passe `Some(Usage { ... })` para publicar o valor medido.

Para o mesmo campo, somente um timestamp as-of mais recente é aceito; snapshots obsoletos e novas tentativas com conteúdo idêntico retornam `false`, e conflitos de conteúdo no mesmo timestamp geram um erro. A publicação é rejeitada quando a CPU cumulativa ou os bytes-segundo diminuem, ou quando um snapshot existente não pode ser decodificado. A capacidade atual pode diminuir com exclusões. A visão geral e o detalhe do usuário são duas perspectivas de consulta e não são cobrados em dobro.

O backend valida inteiros em Rust e usa Lua para comparar e substituir o conteúdo bruto de forma atômica, evitando perda de precisão com inteiros grandes. Esse processo é executado somente no backend. As relações com clientes e a precificação são tratadas pelo serviço do site em [base0](https://atomgit.com/net3/base0); as consultas comerciais não acessam o banco de dados de faturamento.

## Os Serviços Leem os Limites de Tempo do Grupo

A plataforma configura uma conta dedicada somente leitura por meio de `Admin::set_policy_password`. Os serviços usam `PolicyReader::local` para se conectar por meio de um socket local; outros programas podem passar a configuração de conexão para `PolicyReader::connect`.

`cpu_ms(Some((42, 7)))` utiliza um único script de somente leitura para calcular a interseção entre as autorizações da organização 42 e as seleções do usuário 7, retornando o maior valor individual de milissegundos de CPU entre eles. Quando a interseção estiver vazia ou `cpu_ms(None)` for chamado, a camada gratuita é utilizada. Configuração ausente, limites de tempo inválidos e falhas de conexão geram erros. Esta conta não pode modificar agrupamentos nem ler o uso.

## Grupos de Administrador

- Use `Admin::connect` para se conectar ao banco de dados de administração. `init` popula os grupos iniciais; `set_group` ajusta o orçamento de milissegundos por solicitação. `grant_group` e `revoke_group` ativam ou suspendem os grupos atribuíveis a uma organização.
- `set_org_password` configura a conta do grupo no banco de dados de administração; `set_reader_password` configura a conta de somente leitura no banco de dados de faturamento. Passe um `hivk::Conf` e uma senha não vazia para cada conexão, respectivamente. Conexões remotas devem configurar `Conf::tls`. Implantações que utilizam arquivos de controle de acesso devem persistir privilégios após qualquer alteração de conta.
- `Org::connect` conecta-se ao banco de dados de administração. `group_li` lista os grupos atribuíveis; `add_user_group` e `remove_user_group` modificam a seleção. `user_group_li` retorna a interseção entre a seleção e as concessões. `user_cpu_ms` obtém o valor máximo entre os grupos ativos, recorrendo ao grupo gratuito quando nenhum estiver ativo. Consulte apenas no login ou na atualização de política.
- Os chamadores devem validar primeiro os identificadores da organização, do usuário e do banco de dados. Contas de administrador nunca devem ser expostas a usuários comuns de login, e clientes downstream não devem deter a senha de somente leitura global da organização do fornecedor.
