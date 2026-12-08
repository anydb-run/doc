# anydb_plugin_spi

无环依赖的扩展插件接口层，定义 `PgPlugin`、`PluginManifest`、运算符与函数注册表以及 GUC/SPI 宿主接口。

## 组成

- `PgPlugin`：每个内置或自定义扩展实现的核心接口，声明 manifest、函数、运算符、类型、GUC 与访问方法，并提供安装与卸载生命周期回调。描述符按需返回 `Vec`，内置扩展从只读的 `'static` 表克隆，持有核内状态的动态插件可直接构造，无需泄漏内存。
- `PluginFuncDef`、`PluginOpDef`、`PluginTypeDef`、`PluginGucDef`、`PluginIndexAmDef`：文本与切片元数据用 `Cow<'static, ...>` 表达，内置扩展借用静态字面量，动态扩展使用 `Cow::Owned`。
- `PluginCatalogView`：只读目录视图，供 `sql/plan` 与 `sql/exec` 解析函数、类型、GUC 与已安装扩展；规划与执行层无法接触安装、卸载与撤销状态。
- `PluginSet`：跨核传递的插件配方，按工作核实例化插件；无状态插件直接注册，持有核内状态的插件用工厂闭包重建。
- `PluginRegistry`：单核注册表，负责 `CREATE EXTENSION`/`DROP EXTENSION`、函数与运算符解析、GUC 读写；泛型的 `PluginDelta<T>` 记录逆操作。
- `PluginDelta<T>`：唯一的保存点容器，按 `(tenant, database)` 作用域维护一条逆操作日志；`app/embed` 用 `DbUndoOp` 作为 `T` 复用同一实现，注册表与数据库视图的撤销不再各写一套栈。
- `PluginSqlHost` 与 `PluginCallCtx`：安装期与执行期的 SQL、GUC 宿主接口。

内置扩展由 `anydb_plugin` 按特性聚合，自定义插件通常在 `main.rs` 中通过 `ServerApp` 叠加。
