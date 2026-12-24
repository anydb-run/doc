# anydb_plugin_spi

用 `PgPlugin` 和 `PluginManifest` 声明扩展，通过 `PluginRegistry` 安装、查询与撤销。

从 `anydb_engine_spi` 直接引入函数、运算符和类型描述符，以及 `PluginHost`、`PluginScope`、`Result` 和 `plugin_err`。只使用这些接口的调用方无需依赖插件注册表。

## 组成

- `PgPlugin`：每个内置或自定义扩展实现的核心接口，通过单一 `PluginSpec` 描述符一次性声明 manifest、函数、运算符、类型、GUC、访问方法与可选的安装/卸载回调。描述符在插件加入工作核时捕获一次，内置扩展从只读的 `'static` 表克隆，持有核内状态的动态插件可直接构造，无需泄漏内存。
- `PluginFuncDef`、`PluginOpDef`、`PluginTypeDef`、`PluginGucDef`、`PluginIndexAmDef`：文本与切片元数据用 `Cow<'static, ...>` 表达，内置扩展借用静态字面量，动态扩展使用 `Cow::Owned`。
- `PluginCatalogView`：只读目录视图，供 `sql/plan` 与 `sql/exec` 解析函数、类型、GUC 与已安装扩展；规划与执行层无法接触安装、卸载与撤销状态。
- `PluginSet`：跨核传递的插件配方，按工作核实例化插件；无状态插件直接注册，持有核内状态的插件用工厂闭包重建。
- `PluginRegistry`：单核注册表，负责 `CREATE EXTENSION`/`DROP EXTENSION`、函数与运算符解析、GUC 读写；核级预装扩展与单库显式安装的扩展分字段保存，查找不再依赖哨兵作用域。
- `PluginDelta<T>`：唯一的保存点容器，按 `(org, database)` 作用域维护一条逆操作日志；`app/embed` 用 `DbUndoOp` 作为 `T` 复用同一实现，注册表与数据库视图的撤销不再各写一套栈。
- `PluginHost`：安装期与执行期统一的 SQL、GUC 宿主接口。

内置扩展由 `anydb_plugin` 按特性聚合，自定义插件通常在 `main.rs` 中通过 `ServerApp` 叠加。
