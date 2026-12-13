# anydb_pg_repl

Sao chép logic hai chiều giữa PostgreSQL 19 tiêu chuẩn và TiKV.

Chiều xuất chuyển đổi TiKV CDC sang `pgoutput` v1–v4; bản sao PostgreSQL 19 không thay đổi có thể trực tiếp thực hiện `CREATE SUBSCRIPTION` trên `anydb`.

Chiều nhập tiêu thụ bản chính tiêu chuẩn, giữ lại các cột TOAST không thay đổi và gắn thẻ cho mỗi thao tác ghi, tránh để CDC chiều xuất đẩy ngược bản ghi vào lại bản chính.

## Chiều xuất

`LsnTsoCodec` ánh xạ một dấu thời gian cam kết của TiKV thành ba vị trí PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Phép ánh xạ này tạo ra một thứ tự toàn phần trên 59 bit thấp của TSO. Khi khởi động, `assert_commit_ts` sẽ từ chối các dấu thời gian vượt ngoài cửa sổ.

`PrimaryKeepalive.wal_end` không vượt quá `(min_unflushed_commit_ts - 1) << 1`; heartbeat sẽ không xác nhận các giao dịch chưa được gửi đến bản sao.

`ReplHandlerSpi` xử lý `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` và `START_REPLICATION ... LOGICAL`. `systemid` lấy `hash64(pd_cluster_id, keyspace_id)`, không tiết lộ định danh PD.

Các tùy chọn `streaming`, `two_phase` và `messages` của `START_REPLICATION` được truyền nguyên vẹn vào `StreamSetup` và luồng phát hành. `streaming` yêu cầu `proto_version` ít nhất là 2; `two_phase` ít nhất là 3 và phải được bật khi tạo slot, nếu không sẽ trả về lỗi giao thức.

Trạng thái slot được ghi vào `SYS_REPL_SLOT`, epoch thuê bao tăng đơn điệu. Việc lấy, xác nhận và giải phóng đều là thao tác ghi compare-and-put trên các hàng đã đọc; hai worker không thể cùng thắng một epoch; worker cũ sẽ nhận được `LeaseFenced` và không ghi đè lên vị trí đã xác nhận. Mỗi `StandbyStatusUpdate` đều gọi `SetGCBarrier` của PD với `confirmed_commit_ts - 1` để cài đặt GC Barrier, định danh bằng tiền tố keyspace là `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` lưu trữ bản ghi `SNAPSHOT 'export' | 'use' | 'nothing'` ở cấp cụm; bất kỳ `tablesync` worker nào trên bất kỳ nhân nào cũng có thể đọc được cùng một `snapshot_ts`. Khi xuất snapshot, dịch vụ PD cũng được đăng ký làm điểm an toàn để tránh bị GC thu hồi trước khi lệnh `COPY` ban đầu hoàn tất.

## Khung

`ResolvedHeap` hợp nhất luồng dữ liệu và các sự kiện `SYS_META_OBJ` / `SYS_DDL_JOB` thành một chuỗi tuần tự theo `(commit_ts, start_ts)`.

- `TRUNCATE` của chế độ A phát ra `Truncate ('T')` tại dấu thời gian cam kết của chính nó, kèm theo các cờ tùy chọn `CASCADE` và `RESTART IDENTITY` của câu lệnh, đăng ký các phạm vi cũ đã ngừng hoạt động và chặn các khóa xóa trễ của `old_scope_id`.
- Các kiểu mở rộng (`i8..u128`, `vector`) được gửi dưới dạng `Type ('Y')` trước khi có bất kỳ `Relation ('R')` nào tham chiếu đến chúng.
- `Relation` chỉ đặt cờ khóa chính `0x01`; `NOT NULL` và giá trị mặc định do thư mục của bản sao cung cấp.
- `OldValue` bị thiếu khi tải lạnh sẽ được tra cứu lại tại `commit_ts - 1`; nếu vẫn thiếu sẽ báo lỗi, không bao giờ coi bản cập nhật là một bản chèn.
- Bản ghi hủy bỏ v4 mang theo 24 byte `abort_lsn` / `abort_time`.
- Giao dịch được tạo theo từng hàng; giữa các hàng, hàng đợi gửi được làm trống, và một luồng duy nhất có thể đệm tối đa 64 MiB (`ReplConfig::max_buffer_len`).

## Chiều nhập

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` chấp nhận `disable`, `allow`, `prefer`, `require`, `verify-ca` và `verify-full`.

`PgReplSubscriber` lần lượt thực hiện `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, lệnh `COPY` ban đầu và `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` cho biết vị trí cam kết cuối cùng đã được ghi xuống đĩa; bên gọi có thể lưu trữ bền vững và truyền nó tới `resume_from` sau khi kết nối lại.

`InboundState` áp dụng các thông điệp nhận được vào `InboundSink`. `Origin` ghi lại vị trí nguồn upstream mới nhất và tiêu thụ nó; `Message` được tiêu thụ nhưng không thay đổi trạng thái; `BeginPrepare` bắt đầu giao dịch hai giai đoạn, sau đó `Prepare` chuyển giao cho `InboundSink::prepare`. Khi gặp cột `'u'`, trước tiên đọc hàng hiện tại của TiKV rồi ghi lại giá trị gốc, tuyệt đối không ghi thành `NULL`.

Hook ghi xuống đĩa đồng thời nhận được `session_replication_role = replica`; engine gắn cờ `REPL_INBOUND_SOURCE = 1` cho mỗi giao dịch, phối hợp với `filter_loop` chiều xuất để tạo thành vòng lặp hai chiều không lặp lại.

## Ranh giới backend

`ReplBackend` là hợp đồng lưu trữ duy nhất. Lớp triển khai hiện thực hóa nó bằng client keyspace, bộ đệm thư mục và client PD; `pg/repl` nằm dưới `pg/server` và chỉ phụ thuộc vào `pg/spi`.

`PgReplService` hiện thực hóa `ReplHandlerSpi`; kết nối vẫn do phía server nắm giữ, và server chịu trách nhiệm kết hợp định tuyến SQL và các chỉ thị sao chép theo yêu cầu của `tablesync` trong PostgreSQL 19.

## Giới hạn

- Từ chối các lệnh sao chép vật lý (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Lệnh `DELETE` trên bảng có `REPLICA IDENTITY NOTHING` sẽ bị từ chối: `pgoutput` không thể cung cấp tupl khóa.
- `prefer` ưu tiên dùng TLS trước, chỉ hạ cấp về văn bản thuần khi máy chủ từ chối nâng cấp; `allow` ưu tiên dùng văn bản thuần trước, khi máy chủ từ chối sẽ thử lại bằng TLS. Xác thực thất bại sẽ không thử lại.
- Engine và backend được tách rời; trình điều hợp TiKV và bài kiểm tra đầu cuối với container PostgreSQL 19 thuộc lớp triển khai và tích hợp.
