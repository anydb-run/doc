# anydb_store

Lưu trữ hàng và định tuyến giao dịch của anydb.

Dữ liệu hàng được mã hóa theo TiKV Row Format v2 kèm kiểm tra CRC32; bên trong `values` là tải v2 đã bỏ nhãn (số nguyên theo byte tối thiểu endianness nhỏ, số thực dùng mã hóa so sánh được 8 byte, văn bản và vector là byte thô), đồng bộ với `write_v2_as_datum` của TiKV, byte kiểm tra được tính theo quy ước `i64_le`、`u64_le`、`u32_le(len) || raw` của `encode_for_checksum`. Kiểm tra được tính lại trực tiếp trên lát tải thô, chiếu phần cột không giải mã hay sao chép các cột chưa yêu cầu. Khi đọc, chiếu theo mặt nạ cột, cột thiếu tự động lấy `ColumnMeta::default_val`, do đó `ADD COLUMN DEFAULT <hằng_số>` không cần ghi lại các hàng hiện có.

Mỗi khóa đọc/ghi trong bảng chia sẻ Mode A đều mang `_scope_id`, khoảng quét bị kẹp trong `[0x04 || scope, 0x04 || (scope + 1))`, các tổ chức không đọc lẫn nhau.

Lớp giao dịch thống nhất điều khiển ba hình thái: bi quan, lạc quan và đường ống; khóa điểm đơn khóa dùng `WakeUpModeForceLock`, khóa lô đa khóa dùng `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` ánh xạ thành khóa dùng chung TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` ánh xạ thành khóa độc quyền, cả hai đều hỗ trợ `NOWAIT`、`SKIP LOCKED`.

`READ COMMITTED` bật `RcCheckTs` theo mặc định: xung đột được thử lại có giới hạn trong `TimeoutBudget`; quét phân trang mở lại toàn bộ quét khi làm mới dấu thời gian, tránh cùng một lệnh nhìn thấy snapshot khác nhau qua các trang.

`SAVEPOINT` lưu theo chiều sâu tại lớp chồng cục bộ: ghi, `NOTIFY` và cường độ khóa của từng khóa; hoàn tác giao dịch con chỉ giải phóng khóa hàng mới thêm tại tầng này; khi tầng này nâng khóa dùng chung bên ngoài lên khóa độc quyền, hoàn tác sẽ hạ về khóa dùng chung, khóa bên ngoài giữ nguyên. Khóa chờ giải phóng được khử trùng qua tập hach, chi phí hoàn tác tỷ lệ với số khóa tại tầng này.

`SERIALIZABLE` kiểm tra thông qua `Mutation::Lock` của khóa đọc điểm và hàng phiên bản `SYS_SSI_EPOCH` cấp bảng, từ chối lệch ghi đồng phát tại thời điểm commit và trả về `40001`. Khóa tập đọc và viết trước hàng epoch đều mang `DoConstraintCheck`, tránh TiKV 9 bỏ qua kiểm tra xung đột phiên bản. Khi gọi trực tiếp `SqlTxn::scan*`, đăng ký epoch theo tiền tố khoảng: khóa chính không ký hiệu hoặc public handle không phân biệt được theo byte với phạm vi Mode A, do đó đồng thời đăng ký hai epoch: không phạm vi và phạm vi ứng viên, tránh quét Mode B bỏ sót ảo đọc cấp bảng. Epoch của cùng một bảng hoặc phạm vi chỉ đọc một lần.

## Sử dụng

Các ví dụ dưới đây bật đặc tính `mock`, điều khiển trực tiếp cụm mô phỏng trong tiến trình:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Ghi được giữ ở lớp chồng cục bộ, chỉ vào TiKV khi commit.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Giao diện

### Lưu trữ hàng

- `TableStore::new`: gắn bảng mô tả và cột khóa chính, kiểm tra số bảng vật lý và phạm vi Mode A.
- `TableStore::row_key`、`row_range`: khóa hàng và khoảng có phạm vi.
- `TableStore::get`、`batch_get`、`scan`: đọc theo mặt nạ cột, cột thiếu được bổ sung giá trị mặc định từ catalog; `batch_get` tra lớp chồng giao dịch trước, các khóa còn lại gộp thành một đọc lô snapshot, phục vụ `BatchPointGet` và `IndexLookUp` tra ngược bảng.
- `TableStore::scan_index`: quét chỉ mục phụ; dưới `SERIALIZABLE` đồng thời đăng ký phiên bản định ngữ cấp bảng. Khoảng khóa chuyển đổi đầu `Included` / `Excluded` thành ranh giới quét nửa mở.
- `TableStore::put_row`、`insert`、`update`、`delete`: ghi và bảo trì chỉ mục phụ; `put_row` không bảo trì chỉ mục; khi `tier_policy` từ chối ghi thì trả về `Error::ReadOnlyTier` (`25006`). `insert` gắn `Assertion::NotExist` cho khóa hàng chính và khóa chỉ mục duy nhất không hạ cấp `NULL`, chèn trùng bị viết trước từ chối. Xóa và cập nhật tái dùng chiều dài hàng gốc đã đọc, xóa chỉ giải mã khóa và các cột cần cho định ngữ; xóa chỉ mục phủ hợp chỉ dùng `IndexSpec::key_of` để xây khóa, do đó cột `INCLUDE` không cần vào chiếu xóa.
- `TableStore::prepare_backfill`: tạo quy cách chỉ mục tái sử dụng được cho việc xây chỉ mục trực tuyến, phục vụ DDL điền ngược dùng lại theo từng hàng.
- `encode_row`、`decode_row`: mã hóa/giải mã Row v2; tải đã bỏ nhãn, `decode_row` tính lại CRC32 trên tải thô theo quy ước TiKV.

### Giao dịch

- `SqlTxn::begin_mock`、`begin_tikv`: tạo giao dịch, `SqlTxnCfg` chỉ định cấp độ cách ly, chế độ đồng phát, `txn_source` và ngân sách thời gian chờ. `begin_mock` chỉ biên dịch khi bật đặc tính `mock`; build sản xuất mặc định không đưa vào cụm mô phỏng trong tiến trình.
- `SqlTxn::get`、`batch_get`、`scan`、`put`、`delete`: đọc điểm tra lớp chồng trước rồi đọc snapshot TiKV; `batch_get` chỉ đưa các khóa chưa khớp lớp chồng vào một lần đọc snapshot lô; quét phân trang đọc và gộp ghi cục bộ, xóa cục bộ không làm kết quả ít hơn `limit`; quét khoảng sau khi đường ống ghi xuống đĩa trả về không hỗ trợ.
- `SqlTxn::lock_key_li`、`get_for_update`: khóa theo `LockStrength` và `LockWait`; `NoWait` trả về `55P03`, `SkipLocked` bỏ qua khóa xung đột.
- `SqlTxn::savepoint`、`release_savepoint`、`rollback_to_savepoint`、`notify`: ghi và đệm thông báo của giao dịch con; tầng gốc không ghi nhật ký hoàn tác của lớp chồng trên, `RELEASE` và `ROLLBACK TO` trực tiếp tách log giao dịch con ra và gộp vào tầng cha, không nhân bản cho từng khóa.
- `SqlTxn::flush_chunk`: chỉ kích hoạt ghi luồng khi không có khóa bi quan và không có điểm lưu; sau khi ghi, từ chối `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: thực hiện kiểm tra SSI trước khi commit, rollback giải phóng ngay toàn bộ khóa. TiKV thực tế dùng tập đọc điểm `RcCheckTs` trên `start_ts` để phát hiện các commit đồng thời trong một lần, không còn xin thêm dấu thời gian PD; trình mô phỏng truy vấn bảng phiên bản cục bộ.
- `SqlTxn::attach_schema_validator`: gắn chứng minh thuê bao cục bộ của nút; khi thuê bao hợp lệ và phiên bản khớp, commit bỏ qua đọc thư mục, khi hết hạn hoặc phiên bản không khớp thì quay về kiểm tra hàng rào thư mục có thẩm quyền.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: ghi nhận `UsageDelta` (byte hàng, byte chỉ mục, số hàng đã ghi) theo độ sâu điểm lưu; `RELEASE` hợp nhất, `ROLLBACK TO` loại bỏ, chỉ gộp vào `TxnOutcome.usage` của `COMMIT`.

### Trạng thái và lỗi

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; sau khi thất bại chỉ cho phép rollback, mã lỗi `25P02`.
- `Error::sqlstate`: `40001` thất bại tuần tự hóa, `55P03` khóa không khả dụng, `57014` câu lệnh hết thời gian chờ, `25P04` giao dịch hết thời gian chờ, `25P03` hết thời gian chờ rảnh rỗi trong giao dịch, `25006` phân lớp chỉ đọc, `0A000` không hỗ trợ; lỗi thư mục và chỉ mục được bao bọc giữ nguyên SQLSTATE của chính chúng, nhất quán với `to_pg_diag().sqlstate`.
