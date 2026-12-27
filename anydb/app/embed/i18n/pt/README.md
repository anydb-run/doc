# anydb

O `anydb` é o pacote de montagem do motor embarcado AnyDB e de entrada de protocolo: sobre `anydb_runtime`, `anydb_pg_engine` e `anydb_pg_server`, oferece o registro de módulos `PgModule` com despacho puramente estático e a montagem de serviços de protocolo `PgProtocolServer`, para uso compartilhado pelo daemon `anydb_srv` e pelos chamadores no próprio processo.

O espaço de chaves de cinco visões independente de protocolo, o diretório do plano de controle, a assinatura de invalidação CDC, o faturamento e a coordenação de pontos de segurança de GC ficam a cargo de `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`); o contexto do motor PostgreSQL 19, as sessões SQL e o backend de replicação lógica ficam a cargo de `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`), com o acesso ao armazenamento unificado por meio da interface estática `anydb_spi_kv::KvStore`.

## Montagem de módulos e protocolos

```rust
use std::{net::SocketAddr, rc::Rc};

use anydb::{
  PgModule, PgProtocolServer, module_addr, module_desc, open_protocol_server, server_module_set,
};
use anydb_pg_engine::{AnyDbConfig, EngineCtx, cdc_feed::BackgroundCdcFeed};
use anydb_pg_net::NetCfg;
use anydb_pg_server::ServerCfg;
use anydb_spi_kv::KvStore;

fn build_pg_server<B: KvStore + Clone + 'static>(
  store: B,
  base_addr: SocketAddr,
) -> Result<(SocketAddr, PgProtocolServer<B, BackgroundCdcFeed>), Box<dyn core::error::Error>> {
  let desc = module_desc::<PgModule>();
  let listen_addr = module_addr(base_addr, desc);
  let _modules = server_module_set();

  let engine = Rc::new(EngineCtx::from_backend(store, &AnyDbConfig::default())?);
  let srv = open_protocol_server::<B, BackgroundCdcFeed>(
    engine,
    None,
    ServerCfg::default(),
    NetCfg::default(),
  )?;
  Ok((listen_addr, srv))
}
```

## Exportações principais

- `PgModule`: descrição do módulo de protocolo PostgreSQL proveniente de `anydb_pg_engine`, com porta padrão `5432` e sufixo de espaço de chaves `"pg"`.
- `EngineModuleDesc`: contém `engine: EngineId`, `default_port: u16` e `keyspace_suffix: &'static str`, projetado por `module_desc::<M>()` e enumerado em `module_li()` para listar os módulos habilitados na compilação atual.
- `module_addr`: gera o endereço de escuta do módulo com base no IP do endereço de escuta fornecido `base` e em `EngineModuleDesc::default_port`.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: tipo de serviço de protocolo com despacho estático baseado em `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`, que implementa `anydb_spi_net::ProtocolServerSpi`.
- `open_protocol_server`: monta `PgProtocolServer<B, C>` a partir de `Rc<EngineCtx<B>>`, do locatário padrão opcional `default_org`, de `ServerCfg` e de `NetCfg`.
- `server_module_set`: constrói um `ServerModuleSet` estático em tempo de compilação contendo `PgModule`.

## Chaves de recursos

O pacote atual expõe apenas as extensões nativas do PostgreSQL e as chaves de ABI (habilitadas por padrão como `default = ["builtin_all", "pg_abi"]`):

- `builtin_all`: habilita simultaneamente `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` e `pgext`.
- `pg_abi`: habilita por repasse `anydb_pg_engine/pg_abi`.

## Configuração e arquitetura de armazenamento

A configuração embarcada e de tempo de execução `AnyDbConfig` é definida por `anydb_runtime` (e reexportada por `anydb_pg_engine`), abrangendo o diretório de dados local `data_dir`, os endpoints ponto a ponto entre vários nós `peer_endpoint_li`, o prefixo de espaço de chaves `keyspace`, o planejamento de núcleos `worker_core_cnt` / `pin_cpu_li`, a memória de operador `work_mem` e as janelas de paginação `paging_min` / `paging_max`, o modelo de tempo limite padrão `default_org_timeout`, o cache de AutoID `autoid`, `on_conflict_defer_autoid`, a política de escuta TLS (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`) e os parâmetros de gravação de métricas `usage_flush_interval_ms` / `usage_hourly_retention_day`.

Todas as visões de espaço de chaves e as leituras e gravações transacionais são acessadas por meio da generalização estática `anydb_spi_kv::KvStore`:

- no daemon de produção, o `anydb_srv` implementa a adaptação de `KvStore` por meio da cadeia de arrendamentos de fragmentos e de armazenamento de objetos (`ShardMgr` + `KvRpcClient` + `ObjStore`);
- em testes e validações embarcadas, é possível passar diretamente uma instância de armazenamento que implemente `KvStore` (como `anydb_mock_kv::spi::ScopedMemKvStore`), combinando-a com `EngineCtx::from_backend`, `SessionHandle` ou `AnyDbBuilder` para construir topologias de um ou vários núcleos.

Restrições importantes de configuração:

- `default_org_timeout` serve apenas como modelo padrão ao criar locatários com `CREATE ORG`; o valor padrão `0` indica ausência de limite; o tempo limite efetivo da sessão é o menor valor entre as configurações não nulas nos quatro níveis — locatário, banco de dados, função e sessão.
- `tls_mode` assume por padrão `TlsMode::Disabled`; apenas configurar o par de certificados `tls_cert` / `tls_key` não habilita automaticamente o TLS; `TlsMode::Require` exige o fornecimento simultâneo de certificado e chave privada.
- `worker_core_cnt` deve ser maior ou igual a `1`, e `paging_min` não pode exceder `paging_max`.
