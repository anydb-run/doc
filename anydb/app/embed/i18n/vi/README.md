# anydb

`anydb` là crate engine nhúng của anydb: lắp ráp trong tiến trình「một lõi Infra/CDC/GC + N lõi làm việc SQL», gọi trực tiếp catalog, bộ thực thi và client TiKV, bỏ qua mã hóa/giải mã PostgreSQL Wire.

Nó giải quyết hai loại vấn đề:

- Ứng dụng hoặc kiểm thử cần chạy engine SQL đa người thuê thực trong cùng một tiến trình, không phát sinh chi phí mạng và giao thức;
- Tiến trình nền `anydbd` cần một nền runtime có thể tái sử dụng: chọn lõi, ràng buộc, phát tín hiệu lỗi liên lõi, tổng hợp định phí và tắt máy êm đều tập trung tại đây.

## Bắt đầu nhanh

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Thêm 1 lõi Infra nữa, tổng 3 lõi
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` chỉ có một khe thực thể trên luồng hiện tại. Tạo lặp lại sẽ trả về `Error::DuplicateInstance`; sau khi thực thể đầu giải cấu trúc, có thể tạo lại.

## Các kiểu cốt lõi

- `AnyDbInstance`: sở hữu lõi Infra và `worker_core_cnt` lõi làm việc; chịu trách nhiệm chọn lõi, phát tín hiệu lỗi CDC có thứ tự, định phí và hàng đợi điều khiển.
- `SessionHandle`: handle SQL nhúng `!Send`, ràng buộc với reactor hiện tại. Câu lệnh thực thi qua `anydb_parser -> anydb_plan -> anydb_exec`, bảng ảo do `anydb_sysview` tổng hợp, `EXPLAIN` do `anydb_gen` render; hỗ trợ JOIN nhiều bảng, `WHERE`, hàm tổng hợp, hàm cửa sổ, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, giao dịch tường minh và tham số giao thức mở rộng.
- `PgTenantAuth`: phân tích đăng nhập và kiểm soát truy cập kết nối dựa trên `TenantPlane`, định tuyến theo thứ tự TLS SNI, tham số `tenant`, `user@tenant`, người thuê mặc định, và thực thi giới hạn số kết nối ở ba tầng người thuê/cơ sở dữ liệu/vai trò qua `SYS_CONN_LEASE`.
- `EmbedSqlSession`: triển khai `SqlSessionSpi`, để `pg/server` điều khiển trực tiếp trên kết nối PG Wire.
- `EmbedReplBackend`: triển khai `ReplBackend` của `pg/repl`; khe và mực snapshot được atomic compare-and-put qua giao dịch Percolator lạc quan, luồng thay đổi đến từ CDC cùng keyspace.
- `UsageFlushMsg`: lát cắt định phí `Copy`, gửi từ lõi làm việc đến lõi Infra qua `hio::chan`.

## Kiểm soát tính năng

Feature `pg` kích hoạt toàn bộ chuỗi thực thi SQL, Tier-2, tìm kiếm toàn văn và phân vùng, đồng thời kéo phụ thuộc `sql/*`, `anydb_fts`, `anydb_partition`; `mariadb`, `oracle`, `valkey` hiện chỉ đăng ký descriptor `EngineModuleSpi` tương ứng, không đưa vào ngăn xếp SQL.

Nếu chỉ cần engine không phải PostgreSQL, có thể dùng `--no-default-features --features valkey` (hoặc `mariadb`, `oracle`): tầng nhúng chỉ expose cấu hình, mô tả module, chỉ số runtime và lát cắt định phí, các kiểu SQL như `AnyDbInstance`, `EmbedSqlSession` không tham gia biên dịch.

## Cấu hình

`AnyDbConfig` ghi đè keyspace, chọn lõi, work_mem, tinh chỉnh TiKV 9, nén gRPC, bộ đệm AutoID, TLS, ghi định phí và placeholder tầng lạnh. Khi `pd_endpoint_li` rỗng, dùng cụm mock xác định trong tiến trình; khác rỗng thì kết nối PD, phân tích hoặc tạo keyspace, phát hiện store và thiết lập client TiKV thực.

`tls_mode_explicit` ghi nhận liệu chế độ do người vận hành chỉ định tường minh hay không: chỉ chế độ suy luận mới được nâng lên `allow` khi chứng chỉ đầy đủ, `disabled` tường minh giữ nguyên. `auto_create_keyspace` kiểm soát việc có tạo keyspace khi không tồn tại hay không.

Ràng buộc chính:

- `default_tenant_timeout` chỉ là mẫu giai đoạn tạo của `CREATE TENANT`, mặc định `0` nghĩa là không giới hạn; runtime không có giới hạn cứng toàn cục nào về thời gian chờ.
- Thời gian chờ phiên lấy giá trị nhỏ nhất khác không ở bốn tầng người thuê, cơ sở dữ liệu, vai trò và phiên; `SET ... = 0` hoặc giá trị quá lớn đều không vượt qua giới hạn khác không của tầng trên.
- `autoid` mặc định `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` mặc định `None`.

## Ngữ nghĩa thực thi câu lệnh

- Một `SimpleQuery` có thể chứa nhiều câu lệnh: `execute_simple` thực thi từng câu theo ranh giới do bộ phân tích cú pháp cung cấp, trả về kết quả từng câu và dừng tại câu thất bại đầu tiên. Thất bại trong giao dịch tường minh sẽ rollback giao dịch hiện tại và chuyển sang trạng thái `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` duy trì độ sâu điểm lưu trong giao dịch hiện tại; dùng ngoài giao dịch trả về `25P01`; `BEGIN ISOLATION LEVEL ...` mở giao dịch theo mức cô lập yêu cầu, độ lệch ghi của giao dịch tuần tự hóa bị từ chối khi commit bằng kiểm tra vị ngữ và trả về `40001`.
- Portal đang treo sẽ vật chất hóa toàn bộ hàng và cache khi `Execute` lần đầu; các lần `Execute` sau chỉ lấy lát theo offset, không phát lại DML. Thời gian chờ được kiểm tra trước khi ràng buộc.
- CTE dạng thay đổi dữ liệu trước tiên thực thi `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, vật chất hóa hàng trả về thành quan hệ `VALUES` rồi mới thực thi câu lệnh chính; không hỗ trợ CTE thay đổi không có `RETURNING`. Trong giao dịch ngầm định, toàn bộ câu lệnh commit trong cùng một giao dịch.
- Con trỏ SQL được vật chất hóa trong giao dịch bằng `DECLARE ... CURSOR FOR`, `FETCH`/`MOVE` hỗ trợ `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` và `BACKWARD`, `CLOSE` đóng một hoặc tất cả con trỏ; khi commit hoặc rollback sẽ đóng các con trỏ không được giữ, `WITH HOLD` trả về `0A000`.
- Thời gian câu lệnh như `now()`, `current_timestamp` được giữ nhất quán giữa tất cả các hàng và biểu thức trong cùng một câu lệnh.
- Các câu DML không có `RETURNING` vẫn tạo ra `INSERT 0 N`, `UPDATE N`, `DELETE N` theo số hàng bị ảnh hưởng thực tế.
- `ON CONFLICT DO UPDATE` xuất phát từ hàng xung đột và chỉ ghi đè các cột trong `SET`, `EXCLUDED` và các cột của bảng mục tiêu có thể cùng tham gia biểu thức; khi bật `anydb.on_conflict_defer_autoid`, hệ thống dò xung đột khóa chính và chỉ mục duy nhất trước, sau đó phân bổ AutoID, nếu ghi thất bại sẽ hoàn tác lần phân bổ cuối. Trong cùng một lệnh, lần chạm thứ hai đến cùng một mục tiêu xung đột sẽ trả về `21000`, `DO UPDATE`, `DO SELECT` và `MERGE` mỗi bên mang theo thông báo gốc của PostgreSQL.

## Năng lực Tier-2

`SessionHandle` xử lý một nhóm câu lệnh mở rộng trước bộ planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` và `SELECT func()` không tham số được `anydb_plpgsql` biên dịch và thực thi. Host hiện tại chỉ thực thi điều khiển luồng, gán giá trị, `RAISE` và biểu thức; SQL nhúng trong thân hàm sẽ trả về `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` đăng ký bộ mô tả `anydb_trigger`, trước và sau `INSERT`/`UPDATE`/`DELETE` sẽ kích hoạt mỗi sự kiện một lần trigger cấp câu lệnh `BEFORE`/`AFTER`; truy vấn đơn giản và giao thức truy vấn mở rộng đi chung một đường dẫn kích hoạt trigger, trigger cấp hàng và bảng transition vẫn cần pipeline hàng của bộ thực thi.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` tạo thư mục `anydb_partition`, `partition_for(table, key)` trả về phân vùng vật lý được chọn.
- `to_tsvector(...) @@ to_tsquery(...)` được `anydb_fts` tính toán trực tiếp, tham số tách theo dấu phẩy cấp cao nhất, dấu phẩy trong chuỗi sẽ không bị tách; `LISTEN`/`UNLISTEN`/`NOTIFY` được phân phối qua bảng lắng nghe phiên trong engine, `take_notification_li()` lấy và chuyển phát. `NOTIFY` chỉ chuyển phát khi giao dịch commit, rollback hoặc câu lệnh thất bại sẽ loại bỏ mục đang tạm lưu. `rls_visible(table, cmd, ...)` dùng `RlsPolicy`/`RlsPlan` để xác định tính hiển thị của hàng.

## Topology và shutdown

`new()` chọn core qua `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; khi `pin_cpu_li` khác null thì dùng `Placement::PinList`. Khi container bị hạn chế từ chối bind CPU, hệ thống giữ lại core đã chọn và ghi một cảnh báo rõ ràng.

`run_topology()` dùng `hio::run_each` để khởi động `N + 1` luồng bind thực tế: bên trong mỗi luồng gọi `pin_verify`, core Infra thu thập `CoreState` của từng core làm việc, giao endpoint nhận được tách từ `ChangeWatcher` cho core làm việc tương ứng, nén slice tính phí và đẩy điểm an toàn GC trên cụm thực. Mỗi core làm việc tự dựng engine và chạy vòng lặp công việc do bên gọi cung cấp.

Core Infra độc quyền pipeline CDC catalog có thứ tự, điều phối GC và nén tính phí; các core làm việc không chia sẻ trạng thái nghiệp vụ có thể ghi giữa nhau. `CdcPipeline` chiếu các thay đổi đã commit thành `InvalidationKey` cô đọng, `ChangeWatcher` chuyển phát theo thứ tự commit đến bộ xử lý invalidation catalog, tenant, AutoID và phân vùng của mỗi core làm việc; khi hàng đợi vòng của core làm việc đầy, các thông báo được hợp nhất thành một lần invalidation toàn bộ, sau khi phục hồi thì tiếp tục chuyển phát, không âm thầm mất gói. Lắp ráp đơn luồng nhúng và `run_topology` dùng cùng một bộ endpoint `ChangeWatcher`.

Slot singleton là cờ nguyên tử cấp tiến trình: thực thể thứ hai trong cùng tiến trình trả về `Error::DuplicateInstance`, sau khi thực thể đầu tiên hủy xong sẽ giải phóng. `shutdown()` dừng nhận công việc và giải phóng cờ; không để lại handle tồn dư.
