# 混合块缓存

同一块并发未命中时，`BlockCache::get_or_load` 只让一个请求调用加载器，其他请求等待这一轮的结果。

加载失败时，参与本轮请求的调用方收到相同的错误类型和载荷。例如，收到 `CacheErr::Throttled` 时可直接读取 `retry_ms`。失败结果不写入缓存，下一次读取可以重新加载。

如果加载期间该键失效，新请求可以独立加载。旧加载稍后返回的错误只发给原先等待的请求，不影响新数据。

`singleflight_join_cnt` 统计加入等待的请求。只有成功共享数据的等待者才计入 `hits`。写入准入结果由 `AdmitDecision` 表达。

从仓库根目录运行真实缓存和替身的对照测试。

```sh
./test.sh --module cache -p anydb_cache_hybrid --test spi_conformance -- if247
```
