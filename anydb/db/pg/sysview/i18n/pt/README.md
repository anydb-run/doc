# anydb_sysview

Catálogo de sistema virtual do PostgreSQL 19: síntese em tempo real de `pg_catalog` e `information_schema`, sem gravação em disco, sem cópia, sem espera de sincronização.

Resolve o problema de inflação das tabelas do sistema em cenários com múltiplas organizações: um milhão de tabelas não gera um milhão de linhas no catálogo físico, e os objetos visíveis para o cliente permanecem sempre consistentes com o catálogo atual.

## Varredura

`VirtualSysTableScan` emite linhas em fluxo, bloco a bloco. A memória permanece constante durante a enumeração; os predicados `oid = X`, `attrelid = X` ou `(relnamespace, relname)` são resolvidos como uma única consulta pontual a `SYS_META_OID`, sem varrer o namespace inteiro.

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

O `RoleScope` do `SessionAuth` determina o domínio de visibilidade física: papéis em nível de banco de dados são somente leitura no banco atual, administradores de organização leem a organização inteira e superusuários de cluster atuam entre organizações. O isolamento entre organizações não depende de `WHERE` em SQL.

Dicionários estáticos são gerados em tempo de compilação: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` etc.; as consultas não alocam memória no heap.

## Cobertura do catálogo

- O catálogo principal inclui a evolução de colunas do PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (reflete a opção de segurança de linha da tabela), `pg_attribute.attgenerated`, além dos implícitos `tableoid` e `xmin`.
- Os OIDs de sequências, restrições, valores padrão, políticas e gatilhos são gerados pela mesma tabela de alocação em nível de snapshot, em ordem fixa: semente FNV-1a com sondagem linear, preservando primeiro os OIDs já armazenados; múltiplos objetos nunca recebem número duplicado.
- `pg_roles`, `pg_user`, `pg_authid` e `pg_db_role_setting` são sintetizados a partir do catálogo de papéis da organização: o limite de conexões, o período de validade e as bandeiras de permissão são extraídos dos metadados do papel; os limites de tempo de expiração do banco de dados e do papel são projetados, respectivamente, como linhas de configuração. Quando a origem não fornece metadados do papel, recorre-se ao próprio papel da sessão.
- `pg_database.datconnlimit` reflete o limite de conexões do banco de dados; `0` (herdado/ilimitado) é mapeado para `-1`.
- As visões de monitoramento cobrem o painel e a árvore de objetos do pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` etc. `rolbypassrls` reflete o atributo real `BYPASSRLS` da função; superusuários retornam verdadeiro como fallback.
- Conjunto completo do `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` etc.
- `pg_trigger` gera linhas de gatilho internos a partir de chaves estrangeiras; `pg_policy`/`pg_policies` projetam comandos de política, modo relaxado ou restritivo e listas de funções; `pg_policies.schemaname` é resolvido a partir do esquema ao qual a tabela pertence; `information_schema.triggers` e `information_schema.sequences` são sintetizados em tempo real a partir dos catálogos de tabelas e sequências.

## Visões de faturamento

`pg_stat_org_usage` (9001) a `pg_billing_current` (9005) são visões virtuais somente leitura, com armazenamento zero por organização.

`storage_byte_sec` usa `u128` e carreamento diferido: bancos ociosos não gravam buckets vazios; na leitura, o tamanho lógico atual é multiplicado pelos segundos decorridos. `pg_stat_org_usage` agrega todos os bancos visíveis da mesma organização em uma única linha; `storage_gb_month` e `storage_gib_month` de `pg_billing_current` também são calculados com base nos bytes-segundos após o carreamento.

## Funções de sistema

`SysFuncEval` avalia `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, funções de permissão e descrição entre outras. Gatilhos, regras e descritores de partição são consultados por OID por meio dos métodos opcionais de `MetaSource`; a busca por índices e restrições cobre o escopo visível da sessão (administradores de organização e superusuários de cluster podem acessar entre bancos), e, na ausência, retorna um erro de não encontrado. `pg_get_viewdef` também aceita OID de visão; `pg_database_size` busca no banco visível atual e inclui os bytes dos índices. Alterações feitas por `set_config` são visíveis na mesma sessão.
