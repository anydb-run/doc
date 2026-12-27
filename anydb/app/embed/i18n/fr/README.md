# anydb

`anydb` est le paquet d'assemblage du moteur embarqué AnyDB et de point d'entrée des protocoles : au-dessus de `anydb_runtime`, `anydb_pg_engine` et `anydb_pg_server`, il fournit l'enregistrement de modules `PgModule` et l'assemblage de services de protocole `PgProtocolServer` à distribution purement statique, partagés entre le démon `anydb_srv` et les appelants intra-processus.

L'espace de clés à cinq vues indépendant du protocole, le catalogue du plan de contrôle, les abonnements à l'invalidation CDC, la facturation et la coordination des points de sécurité du GC sont pris en charge par `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`) ; le contexte du moteur PostgreSQL 19, les sessions SQL et les backends de réplication logique sont pris en charge par `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`), tandis que l'accès au stockage passe uniformément par l'interface statique `anydb_spi_kv::KvStore`.

## Assemblage des modules et des protocoles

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

## Exportations principales

- `PgModule` : description du module de protocole PostgreSQL issue de `anydb_pg_engine`, avec un port par défaut de `5432` et un suffixe d'espace de clés égal à `"pg"`.
- `EngineModuleDesc` : contient `engine: EngineId`, `default_port: u16` et `keyspace_suffix: &'static str` ; il est projeté par `module_desc::<M>()` et énuméré dans `module_li()` pour lister les modules activés à la compilation courante.
- `module_addr` : génère l'adresse d'écoute du module à partir de l'IP de l'adresse d'écoute donnée `base` et de `EngineModuleDesc::default_port`.
- `PgProtocolServer<B, C = BackgroundCdcFeed>` : type de service de protocole à distribution statique basé sur `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`, implémentant `anydb_spi_net::ProtocolServerSpi`.
- `open_protocol_server` : assemble `PgProtocolServer<B, C>` à partir de `Rc<EngineCtx<B>>`, d'un locataire par défaut optionnel `default_org`, de `ServerCfg` et de `NetCfg`.
- `server_module_set` : construit un `ServerModuleSet` statique à la compilation contenant `PgModule`.

## Options de fonctionnalités

Le paquet actuel n'expose que les extensions intégrées de PostgreSQL et les options ABI (activées par défaut : `default = ["builtin_all", "pg_abi"]`) :

- `builtin_all` : active simultanément `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, `pgext`.
- `pg_abi` : active par transparence `anydb_pg_engine/pg_abi`.

## Architecture de configuration et de stockage

La configuration embarquée et d'exécution `AnyDbConfig` est définie par `anydb_runtime` (et réexportée par `anydb_pg_engine`) ; elle couvre le répertoire de données local `data_dir`, les points de terminaison pairs multi-nœuds `peer_endpoint_li`, le préfixe d'espace de clés `keyspace`, la planification centrale `worker_core_cnt` / `pin_cpu_li`, la mémoire des opérateurs `work_mem` et les fenêtres de pagination `paging_min` / `paging_max`, le modèle de délai d'expiration par défaut `default_org_timeout`, le cache AutoID `autoid`, `on_conflict_defer_autoid`, la stratégie d'écoute TLS (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`), ainsi que les paramètres de vidage des métriques `usage_flush_interval_ms` / `usage_hourly_retention_day`.

Toutes les vues d'espace de clés et les opérations transactionnelles de lecture/écriture sont raccordées via la généralisation statique de `anydb_spi_kv::KvStore` :

- Dans le démon de production, `anydb_srv` réalise l'adaptation de `KvStore` au moyen des baux de partitionnement et de la chaîne de stockage d'objets (`ShardMgr` + `KvRpcClient` + `ObjStore`) ;
- Dans les tests et la validation embarquée, on peut transmettre directement une instance de stockage implémentant `KvStore` (telle que `anydb_mock_kv::spi::ScopedMemKvStore`), puis construire une topologie monocœur ou multicœur avec `EngineCtx::from_backend`, `SessionHandle` ou `AnyDbBuilder`.

Contraintes clés de configuration :

- `default_org_timeout` ne sert que de modèle par défaut lors de la création d'un locataire via `CREATE ORG` ; la valeur par défaut `0` signifie aucune limite ; le délai d'expiration effectif d'une session correspond à la valeur minimale parmi les configurations non nulles des quatre niveaux : locataire, base de données, rôle et session.
- `tls_mode` vaut `TlsMode::Disabled` par défaut ; la simple configuration de la paire de certificats `tls_cert` / `tls_key` n'active pas automatiquement TLS, et `TlsMode::Require` exige la fourniture simultanée du certificat et de la clé privée.
- `worker_core_cnt` doit être supérieur ou égal à `1`, et `paging_min` ne doit pas dépasser `paging_max`.
