# anydb_plugin

内置纯 Rust PostgreSQL 扩展的单一入口，按 Cargo 特性裁剪编译。

包含 `pg_trgm`、`pgcrypto`、`uuid-ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore` 与 `pgext`。启用对应特性后，SQL `CREATE EXTENSION` 直接绑定纯 Rust 提供者，无需安装 `.so`。`pg_abi` 特性只向 `builtin_plugin_set` 声明原生发现能力，C-ABI 宿主位于 `anydb_pg_abi`。

## 使用

```rust
use anydb_plugin::builtin_plugin_set;

let set = builtin_plugin_set();
assert!(set.native_abi_enabled());
```

## 特性

- `pg_trgm`：三元组相似度与索引支持。
- `pgcrypto`：摘要、HMAC、对称加解密、口令散列与 OpenPGP 对称加密。
- `uuid_ossp`：UUID 生成函数。
- `citext`：大小写不敏感文本类型。
- `unaccent`：重音符号去除。
- `fuzzystrmatch`：Soundex、Levenshtein、Metaphone 等字符串匹配函数。
- `pgvector`：向量类型、距离函数、近邻索引访问方法与扩展参数。
- `hstore`：键值对类型及其运算。
- `pgext`：定宽整数类型及其运算符。
- `builtin_all`：一次启用上述全部扩展。
- `pg_abi`：声明原生 C-ABI 扩展发现。

## pgcrypto 密码函数

摘要与 HMAC：`digest` 与 `hmac` 支持 `md5`、`sha1`、`sha224`、`sha256`、`sha384` 与 `sha512`，其中 `hmac` 提供 text 与 bytea 两组签名。

原生密码族：`encrypt`、`decrypt`、`encrypt_iv` 与 `decrypt_iv` 覆盖 `aes`（`aes128`）、`aes192`、`aes256`、`bf`（Blowfish）、`des` 与 `3des`，支持 CBC 与 ECB，其中 `aes` 与 `bf` 另有 CFB 模式。解密时校验 PKCS#7 填充的每一个字节，任一字节不符即按解密失败报错；`encrypt_iv` 与 `decrypt_iv` 的错误前缀与上游一致。

口令族：`gen_salt` 支持 `des`、`md5`、`xdes`、`bf`、`sha256crypt` 与 `sha512crypt` 六种算法，带轮数的重载按上游默认值与范围生成盐串，`crypt` 复用同一套 crypt(3) 实现。bcrypt 代价、SHA 与 DES 轮数以及 OpenPGP S2K 迭代次数受节点级 pgcrypto 预算约束，超出预算返回 `22023`；该预算由节点配置决定，租户会话不能修改。

OpenPGP 对称加密：`pgp_sym_encrypt`、`pgp_sym_decrypt` 及其 `_bytea` 重载产出标准 RFC 4880 报文，即 v4 对称密钥会话包与完整性保护数据包（可用 `disable-mdc=1` 退回旧式加密数据包），可与 gpg 等实现互通。算法覆盖 `aes`（`aes128`）、`aes192`、`aes256`、`bf` 与 `3des`，压缩覆盖 zip 与 zlib。选项串沿用上游语法与默认值，包括 `cipher-algo`、`s2k-cipher-algo`、`s2k-digest-algo`、`s2k-mode`、`s2k-count`、`compress-algo`、`compress-level`、`disable-mdc`、`sess-key`、`convert-crlf` 与 `unicode-mode`；`convert-crlf` 只作用于文本重载。

解压防护与取消：解压按 8 KiB 分块进行，明文总量上限 16 MiB，超限、尾随垃圾字节或格式损坏都按损坏数据报 `39000`；解压循环与 S2K 迭代循环会检查查询取消，被取消时返回 `57014`。

辅助函数：`armor`、`dearmor`、`pgp_key_id`，以及返回 `(key, value)` 两列的集合函数 `pgp_armor_headers`。

一期边界：`pgp_pub_encrypt`、`pgp_pub_decrypt` 等公钥族函数当前未提供，扩展清单中不声明这些签名，调用会按未定义函数失败。

## citext 大小写不敏感文本

`citext` 登记为独立的逻辑类型 `SqlType::Citext`，物理载荷仍是文本，不改变行格式。`citextin` 与 `citextout` 原样保留输入大小写，字面量转型与类型转换都经过类型输入函数。比较、排序与哈希先把两操作数折叠为小写：`=`、`<>`、`<`、`<=`、`>`、`>=` 与 `~<~`、`~<=~`、`~>=~`、`~>~` 按折叠后的字节比较，`~~` 与 `~~*` 执行大小写不敏感的 LIKE。

索引操作符类为 `btree` 的 `citext_ops`、`citext_pattern_ops` 与 `hash` 的 `citext_ops`。上游 `citext` 不提供 GIN 或 GiST 操作符类。

## hstore 键值对类型

`hstore` 登记为独立的逻辑类型 `SqlType::Hstore`，数组对应 `SqlType::HstoreArray`，物理载荷是规范化文本。`hstore_in` 负责输入校验与规范化：按 `(键长度, 键字节)` 排序，同名键后写覆盖，语法错误报 `42601`，空输入得到空 hstore；`hstore_out` 原样输出已存储的规范文本。

因为存储值本身已规范有序，读路径改用零分配的 `HstoreView` 游标按需扫描，`->`、`?`、`?|`、`?&`、`@>`、`<@`、`defined`、`akeys`、`avals`、`each` 等运算不再重解析整串文本，也不重新排序；只有 `||`、`delete`、`slice` 等构造新值的运算解析两侧后做线性归并，包含类双目判断由两路归并一次扫描完成。

运算符覆盖 `->`（`hstore -> text` 与 `hstore -> text[]`）、`?`、`?|`、`?&`、`-`（`hstore - text` 与 `hstore - text[]`）、`||`、`@>`、`<@`、`%%`、`%#`，以及 `=`、`<>`、`#<#`、`#<=#`、`#>#`、`#>=#` 比较族。函数覆盖 `fetchval`、`slice`、`slice_array`、`exist` 与 `isexists`、`exists_any`、`exists_all`、`defined` 与 `isdefined`、`delete(hstore, text)`、`delete(hstore, text[])`、`delete(hstore, hstore)`、`hs_concat`、`hs_contains`、`hs_contained`、`tconvert`、`hstore(...)` 构造族、`hstore_to_json` 与 `hstore_to_jsonb` 的精确与宽松变体、`hstore_to_array`、`hstore_to_matrix`、`akeys`、`avals`、`skeys`、`svals`、`each` 与 `hstore_eq` 等比较函数。

一期边界：`gin` 的 `gin_hstore_ops` 与 `gist` 的 `gist_hstore_ops` 当前只在目录中登记，尚未实现对应的扩展索引检索；`hstore_recv`、`hstore_send` 二进制收发、`hstore(record)`、`populate_record` 以及哈希操作符类的支撑函数依赖引擎钩子，当前未提供。

## vector 向量类型

`vector` 存储 1 到 16000 个有限 `float4`，文本写作 `[1,2.5,-3]`，`vector_in` 与 `vector_out` 互为逆转。空向量、`NaN` 与无穷报 `22000`，文本语法错误报 `22P02`，维度不同的两个向量参与距离运算报 `22000`。函数覆盖 `l2_distance`、`cosine_distance`、`inner_product`、`vector_negative_inner_product`、`l1_distance`、`vector_dims`、`vector_norm`、`l2_normalize`、`binary_quantize`、`subvector`、`vector_spherical_distance`、`vector_add`、`vector_sub`、`vector_mul`、`vector_concat` 与比较函数，运算符为 `<->`、`<=>`、`<#>`、`<+>`、`+`、`-`、`*`、`||` 以及 `=`、`<>`、`<`、`<=`、`>`、`>=`。

扩展参数在赋值时立即校验，非法值返回 `22023`：`hnsw.ef_search`（默认 40，范围 1 到 1000）、`hnsw.iterative_scan`（默认 `strict_order`，允许 `off`、`relaxed_order` 与 `strict_order`）、`hnsw.max_scan_tuples`（默认 20000）、`hnsw.scan_mem_multiplier`（默认 1，范围 1 到 1000）、`ivfflat.probes`（默认 -1，禁止 0）、`ivfflat.iterative_scan`（默认 `off`，允许 `off` 与 `relaxed_order`）与 `ivfflat.max_probes`（默认 32768，范围 1 到 32768）。

索引访问方法：`hnsw` 登记 `vector_l2_ops`、`vector_cosine_ops`、`vector_ip_ops` 与 `vector_l1_ops` 操作符类；`ivfflat` 登记 `vector_l2_ops`、`vector_cosine_ops` 与 `vector_ip_ops`。执行期边界由 `anydb_pg_engine` 把关：`CREATE INDEX ... USING ivfflat` 与 `hnsw` 的 `vector_l1_ops` 当前返回 `0A000`，只有 `hnsw` 的 L2、余弦与内积度量能用于近邻检索。

一期边界：`halfvec` 等半精度向量类型与 pgvector 的其余辅助函数当前未提供。
