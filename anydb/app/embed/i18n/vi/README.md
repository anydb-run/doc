# anydb

`anydb` là gói lắp ráp công cụ nhúng AnyDB và điểm vào giao thức: trên nền `anydb_runtime`, `anydb_pg_engine` và `anydb_pg_server`, gói này cung cấp đăng ký mô-đun `PgModule` và lắp ráp dịch vụ giao thức `PgProtocolServer` với cơ chế phân bổ hoàn toàn tĩnh, để tiến trình nền `anydb_srv` và các bên gọi trong cùng tiến trình cùng sử dụng.

Không gian khóa năm chế độ xem độc lập với giao thức, thư mục mặt phẳng điều khiển, hủy đăng ký CDC, tính phí và điều phối điểm an toàn GC được đảm nhận bởi `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`); ngữ cảnh công cụ PostgreSQL 19, phiên SQL và hậu trường sao chép logic được đảm nhận bởi `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`), còn truy cập lưu trữ thống nhất được kết nối qua giao diện tĩnh `anydb_spi_kv::KvStore`.

## Lắp ráp mô-đun và giao thức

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

## Các xuất cốt lõi

- `PgModule`: mô tả mô-đun giao thức PostgreSQL từ `anydb_pg_engine`, cổng mặc định là `5432`, hậu tố không gian khóa là `"pg"`.
- `EngineModuleDesc`: chứa `engine: EngineId`, `default_port: u16` và `keyspace_suffix: &'static str`, được chiếu từ `module_desc::<M>()` và liệt kê trong `module_li()` các mô-đun được bật trong lần biên dịch hiện tại.
- `module_addr`: tạo địa chỉ lắng nghe của mô-đun dựa trên IP của địa chỉ lắng nghe cơ sở `base` đã cho và `EngineModuleDesc::default_port`.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: kiểu dịch vụ giao thức phân bổ tĩnh dựa trên `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`, triển khai `anydb_spi_net::ProtocolServerSpi`.
- `open_protocol_server`: lắp ráp `PgProtocolServer<B, C>` từ `Rc<EngineCtx<B>>`, tenant mặc định tùy chọn `default_org`, `ServerCfg` và `NetCfg`.
- `server_module_set`: xây dựng `ServerModuleSet` tĩnh tại thời điểm biên dịch chứa `PgModule`.

## Các công tắc tính năng

Gói hiện tại chỉ cung cấp các công tắc mở rộng tích hợp sẵn và ABI của PostgreSQL (mặc định bật `default = ["builtin_all", "pg_abi"]`):

- `builtin_all`: đồng thời bật `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, `pgext`.
- `pg_abi`: truyền thẳng để bật `anydb_pg_engine/pg_abi`.

## Cấu hình và kiến trúc lưu trữ

Cấu hình nhúng và thời gian chạy `AnyDbConfig` được định nghĩa bởi `anydb_runtime` (và được xuất lại từ `anydb_pg_engine`), bao gồm thư mục dữ liệu cục bộ `data_dir`, các điểm cuối ngang hàng đa nút `peer_endpoint_li`, tiền tố không gian khóa `keyspace`, quy hoạch cốt lõi `worker_core_cnt` / `pin_cpu_li`, bộ nhớ toán tử `work_mem` và cửa sổ phân trang `paging_min` / `paging_max`, mẫu thời gian chờ mặc định `default_org_timeout`, bộ đệm AutoID `autoid`, `on_conflict_defer_autoid`, chính sách lắng nghe TLS (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`) cùng các tham số ghi đo lường `usage_flush_interval_ms` / `usage_hourly_retention_day`.

Mọi chế độ xem không gian khóa và hoạt động đọc/ghi giao dịch đều được truy cập qua giao diện tổng quát tĩnh `anydb_spi_kv::KvStore`:

- Trong tiến trình nền sản xuất, `anydb_srv` triển khai bộ thích ứng `KvStore` thông qua hợp đồng thuê phân mảnh và liên kết lưu trữ đối tượng (`ShardMgr` + `KvRpcClient` + `ObjStore`);
- Trong kiểm thử và xác minh nhúng, có thể truyền trực tiếp các thực thể lưu trữ triển khai `KvStore` (chẳng hạn `anydb_mock_kv::spi::ScopedMemKvStore`), kết hợp với `EngineCtx::from_backend`, `SessionHandle` hoặc `AnyDbBuilder` để xây dựng cấu trúc đơn nhân hoặc đa nhân.

Các ràng buộc cấu hình chính:

- `default_org_timeout` chỉ đóng vai trò mẫu mặc định khi tạo tenant bằng `CREATE ORG`; giá trị mặc định `0` có nghĩa là không giới hạn. Thời gian chờ phiên hiệu dụng lấy giá trị nhỏ nhất trong các cấu hình khác không ở bốn cấp: tenant, cơ sở dữ liệu, vai trò và phiên.
- `tls_mode` mặc định là `TlsMode::Disabled`; việc chỉ cấu hình cặp chứng chỉ `tls_cert` / `tls_key` sẽ không tự động bật TLS, còn `TlsMode::Require` yêu cầu phải cung cấp cả chứng chỉ và khóa riêng.
- `worker_core_cnt` phải lớn hơn hoặc bằng `1`, và `paging_min` không được vượt quá `paging_max`.
