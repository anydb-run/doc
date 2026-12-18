# anydb_plugin_spi

A dependency-free extension plugin interface layer, defining `PgPlugin`, `PluginManifest`, operator and function registries, and GUC/SPI host interfaces.

## Composition

- `PgPlugin`: the core interface implemented by every built-in or custom extension. A single `PluginSpec` descriptor declares the manifest, functions, operators, types, GUCs, access methods, and optional install/unload callbacks in one shot. The descriptor is captured once when the plugin joins the work core; built-in extensions clone from a read-only `'static` table, while dynamic plugins that hold in-core state can be constructed directly without leaking memory.
- `PluginFuncDef`, `PluginOpDef`, `PluginTypeDef`, `PluginGucDef`, `PluginIndexAmDef`: text and slice metadata are expressed with `Cow<'static, ...>`; built-in extensions borrow static literals, dynamic extensions use `Cow::Owned`.
- `PluginCatalogView`: a read-only catalog view for `sql/plan` and `sql/exec` to resolve functions, types, GUCs, and installed extensions; the planning and execution layers cannot touch install, uninstall, or undo state.
- `PluginSet`: a plugin recipe passed across cores, instantiating plugins per work core; stateless plugins register directly, while plugins holding in-core state are rebuilt via factory closures.
- `PluginRegistry`: a per-core registry responsible for `CREATE EXTENSION`/`DROP EXTENSION`, function and operator resolution, and GUC read/write; core-level preinstalled extensions and per-database explicitly installed extensions are stored in separate fields, so lookups no longer depend on sentinel scopes.
- `PluginDelta<T>`: the sole save-point container, maintaining a single inverse-operation log scoped by `(org, database)`; `app/embed` reuses the same implementation with `DbUndoOp` as `T`, so the registry and database views no longer each maintain their own undo stack.
- `PluginHost`: a unified SQL and GUC host interface for both the install and execution phases.

Built-in extensions are aggregated by feature in `anydb_plugin`; custom plugins are typically layered on via `ServerApp` in `main.rs`.
