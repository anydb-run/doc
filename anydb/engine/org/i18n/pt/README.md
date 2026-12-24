# Diretório de organização do AnyDB

A organização é compartilhada entre motores. O diretório do sistema mapeia as fontes confiáveis e os números de vínculo dentro de cada fonte para o número de organização. Fontes diferentes podem utilizar o mesmo número de vínculo. Os sistemas de negócios mantêm seus próprios membros, projetos e relações de pagamento.

## Estado da organização

`TiKvOrgStore::set_org_suspended` atualiza apenas o registro principal da organização. O login, a admissão de conexão, a vinculação de usuário e a abertura de banco reutilizam `OrgMeta::check_engine`: primeiro verifica a disponibilidade da organização e, em seguida, as permissões do motor. Ao restaurar uma organização, os motores e logins desativados individualmente são mantidos. Novas tentativas de criação da organização não redefinem o estado.

Desativar uma organização grava um único registro; configurações repetidas não geram nova escrita. Após receber o evento de desativação, o núcleo de trabalho desconecta as conexões antigas com base no número da organização e no carimbo de data/hora da primeira admissão. Quando uma conexão em modo de espera é retomada, esse carimbo de data/hora continua a ser utilizado. Desativação e restauração são processadas separadamente, mesmo dentro do mesmo lote de notificações; notificações de desativação com atraso não devem desconectar conexões que já foram reautenticadas após a restauração. Consultas comuns não precisam reconsultar o diretório de organização para isso.

Ao retornar de um comando de gerenciamento, o estado da organização já foi confirmado. A desconexão entre nós ainda depende da entrega da notificação. Contas de leitura de políticas e uso em implantações independentes precisam ser revogadas separadamente.

## Criação de banco de dados

`TiKvOrgStore::create_db` elimina duplicatas com base em fonte, organização, namespace e número de ticket. O nome de exibição é único por organização, espaço e motor. O motor instala recursos de forma idempotente por meio de `DbEngine`; o diretório do sistema publica por último o usuário e o login dedicados. Após uma desconexão, os mesmos parâmetros e a mesma cadeia de verificação são reutilizados. A repetição não redefine senhas nem restaura permissões já revogadas.

O nome físico do banco e o nome de login padrão adotam `db_<número do banco>`. O número de banco lógico no Valkey afeta apenas o escopo de chaves desse banco; alternar entre bancos lógicos não altera a organização, o número do banco nem o usuário faturado. Consultas comuns de negócios não resolvem recursos com base no nome de exibição.

## Vincular dois logins ao mesmo usuário

O programa de gerenciamento autentica primeiro, confirmando que ambos os logins pertencem à organização atual. No exemplo a seguir, antes de abrir a conexão, o login do Valkey é associado a um login já existente no PostgreSQL. Consulte `examples/bind_user.rs` para o exemplo completo.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Quando `None` é passado, o login não vinculado recebe um novo número de usuário. Quando um login de origem é passado, a origem já deve estar vinculada. Ambos os logins devem ter permissão para fazer login. Uma vinculação repetida retorna o número original; tentar vincular a outro usuário falha.
- Passe o número da organização e `owner.get()` ao banco de dados de gerenciamento. O número da função é válido apenas dentro do motor; nomes ou números idênticos não comprovam que pertencem ao mesmo usuário. Quando um login antigo não está vinculado, apenas o grupo padrão é utilizado.
- `TiKvOrgStore::bind_user` retorna o número do usuário e, opcionalmente, um carimbo de data/hora de confirmação. Quando há escrita, o cache de logins precisa ser invalidado. Operações por meio de `EngineCtx::bind_user` no host do PostgreSQL notificam os caches de logins registrados. Sessões já autenticadas precisam se reautenticar para obter a nova identidade.
- O número do usuário é armazenado no TiKV junto com o registro de login. Por enquanto, a vinculação requer a chamada da interface Rust. Políticas e uso podem ser acessados por meio de `hivk` ou `valkey-cli`.
