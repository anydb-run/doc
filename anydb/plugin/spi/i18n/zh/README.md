# anydb_plugin_spi

无环依赖的扩展插件接口层，定义 `PgPlugin`、`PluginManifest`、运算符与函数注册表以及 GUC/SPI 宿主接口。

## 组成

- `PgPlugin`：每个内置或自定义扩展实现的核心接口，声明 manifest、函数、运算符、类型、GUC 与访问方法，并提供安装与卸载生命周期回调。
- `PluginSet`：跨核传递的插件配方，按工作核实例化插件；无状态插件直接注册，持有核内状态的插件用工厂闭包重建。
- `PluginRegistry`：单核注册表，负责 `CREATE EXTENSION`/`DROP EXTENSION`、函数与运算符解析、GUC 读写。
- `PluginSqlHost` 与 `PluginCallCtx`：安装期与执行期的 SQL、GUC 宿主接口。

内置扩展由 `anydb_plugin` 按特性聚合，自定义插件通常在 `main.rs` 中通过 `ServerApp` 叠加。
