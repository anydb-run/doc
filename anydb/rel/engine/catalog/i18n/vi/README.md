# anydb_catalog

Thư mục `u64` vô hạn, bố cục vật lý một làn `phys_table_id` và cơ chế hết hạn ở cấp mili giây của anydb.

Không gian tên bốn cấp `OrgId -> DatabaseId -> SchemaId -> TableId` không có giới hạn trên; siêu dữ liệu được lưu trong các bảng hệ thống dự phòng có `phys_table_id` từ `1..=1023`, cho phép tra cứu theo điểm từng đối tượng riêng lẻ khi cần, bộ nhớ giữ thường trực chỉ phụ thuộc vào số lượng bảng nóng.


## Sử dụng

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Định danh toàn cục được cấp phát thống nhất bởi `anydb_autoid::SysIdAllocator`, lớp thư mục không còn giữ bộ cấp phát cục bộ.

## Giao diện

### Không gian tên và bảng hệ thống

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: tổ chức các hàng tra cứu theo điểm theo `(org, database, schema, table)`.
- `SYS_META_OID`: tra cứu ngược `(org, database, oid) -> obj_key`; khoảng `1..=16383` được dành riêng cố định cho các đối tượng khởi tạo tích hợp, đối tượng người dùng bắt đầu từ `16384`.
- Khoảng siêu dữ liệu CDC là `[SYS_META_DB, 64)`, bao gồm cơ sở dữ liệu, lược đồ, đối tượng, tra cứu ngược OID, bảng vai trò và bảng hệ thống tổ chức; `meta_stream_range` sử dụng tiền tố bảng chín byte làm ranh giới, đồng thời bao phủ cả không gian hàng `_r` và không gian chỉ mục `_i`.
- Các bảng điều phối nằm trong `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; `SYS_SSI_EPOCH=72` có tần suất cao. Tất cả đều không đi vào luồng siêu dữ liệu CDC.
- Vùng hệ thống không thuộc CDC là `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` bao phủ toàn bộ đoạn, việc mã hóa/giải mã khóa kết thúc bằng `org_id_be || db_id_be || ... || node_id`, hỗ trợ cập nhật không khóa theo từng nút.
- `SYS_AUTOID`: mực nước của cửa sổ tự tăng, khóa có dạng `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` xác định khoảng chính xác cần dọn dẹp theo tổ chức.
- `SYS_GC_LEASE`: hợp đồng thuê của từng điều phối viên GC cho mỗi Keyspace. Người giữ hợp đồng là định danh duy nhất của tiến trình 128 bit, thời gian hết hạn lấy theo mili giây vật lý của PD TSO; `Catalog::acquire_gc_lease` sử dụng cùng một `start_ts` để hoàn tất việc đọc, xác định hết hạn và ghi CAS; nếu thiếu hàng thì trả về `Assertion::NotExist`.
- `SYS_NODE_LEASE`: nhịp tim của nút, ghi lại số hiệu nút, người giữ hợp đồng thuê, phiên bản lược đồ đã áp dụng và `start_ts` của giao dịch hoạt động cũ nhất.

Tất cả các bảng hệ thống đều tuân theo `b't' || encode_i64(id) || b"_r"`, có thể trực tiếp sử dụng giao dịch TiKV, Row v2 và CDC. Lớp thư mục và lớp tự tăng dùng chung một nhân gửi: khi chỉ có một vùng và số khóa không vượt quá giới hạn, hệ thống thử gửi một giai đoạn; nếu gặp `already_committed_ts` thì thành công ngay; khi giai đoạn một chưa được quyết định, chỉ thăm dò khóa chính ở chế độ đọc; sau khi vào giai đoạn hai, không còn gửi lệnh hoàn tác cho các khóa phụ.

### Bố cục vật lý một làn `phys_table_id`

- Bảng vật lý, lược đồ, chế độ xem, chuỗi, OID, số hàng, số tài liệu GIN, số tác vụ GC và số nghiệp vụ DDL đều được cấp phát thống nhất bởi cửa sổ đơn điệu không trạng thái của `anydb_autoid`, tất cả các nút tính toán chia sẻ cùng một hàng mực nước.

### Bộ nhớ đệm và cơ chế hết hạn

- `BoundedLru`: các khe của `hio_slab::Slab` kết hợp với danh sách liên kết hai chiều xâm nhập, thao tác trúng, chèn và loại bỏ đều có độ phức tạp O(1); bảng khe và chỉ mục tăng trưởng theo nhu cầu, khi thu hồi khoảng trống sẽ cắt bớt và giải phóng container.
- `CatalogCache` lưu trữ `Rc<TableMeta>` và các phần mở rộng phương ngữ, khi trúng thì không tốn chi phí sao chép; `get_cached` trả về trực tiếp mục được chia sẻ.
- `CatalogInvalidation`: thông điệp `Copy` chỉ chứa năm `u64`, có thể được phát sóng liên nhân qua mesh `hio`; `table_id == 0` có nghĩa là xóa toàn bộ bộ nhớ đệm, các trường hợp khác chỉ loại bỏ bảng mục tiêu. `apply_invalidation` chỉ mượn `&self`.
- `MetaStream::invalidation`: ánh xạ các sự kiện CDC trong khoảng siêu dữ liệu chín byte thành thông điệp hết hạn, các khóa không thuộc siêu dữ liệu được bỏ qua mà không cấp phát bộ nhớ.

### Mô hình siêu dữ liệu

- `ColumnMeta`: `col_id >= 1`, `default_val` hỗ trợ bổ sung cột mà không cần ghi đè trong Row v2, `attgenerated` phân biệt giữa cột thông thường, cột sinh và lưu trữ, và cột sinh ảo.
- `ConstraintMeta`: hỗ trợ ràng buộc `NOT NULL` hạng nhất của PostgreSQL 17+ (`contype = 'n'`) cùng `conenforced`, `conperiod`.
- `IndexMeta`: lưu byte biểu thức index, `nulls_not_distinct`, cột `INCLUDE` và trạng thái online.
- `OrgMeta`: `timeout_ceiling` là giá trị trần cấp tổ chức, `max_conn` giới hạn số kết nối của tổ chức (`0` là không giới hạn), `require_tls` bắt buộc TLS theo tổ chức.
- `DatabaseMeta`: ngoài tên CSDL, chủ sở hữu và thông tin sắp xếp, bổ sung `timeout_ceiling` và `max_conn`, khi ghi không được rộng hơn tổ chức sở hữu.
- `RoleMeta`: lưu trữ theo `(org_id, role_id)`, lập chỉ mục tên theo `(org_id, name)`; bao gồm `scope`, `allowed_db_id`, cờ đăng nhập và cờ tạo CSDL/tạo vai/kiểm toán/đồng bộ, `conn_limit`, `rolvaliduntil`, tham số xác thực SCRAM và `timeout_ceiling`. Các tổ chức khác nhau có thể tự có các vai cùng tên như `app`, `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: khi ghi, kiểm tra lớp con không vượt phạm vi tổ chức, vượt giới hạn trả về SQLSTATE `42501`, vai cùng tên trong cùng tổ chức trả về `42710`; thao tác tạo và đổi tên dùng assertion không tồn tại để đảm bảo duy nhất chỉ mục tên, thao tác xóa và đổi tên đồng bộ bảo trì chỉ mục tên.
- `TableMeta.tier_policy`: chiến lược phân tầng nóng/lạnh và ghi, mặc định `HOT_ONLY`.
- `DatabaseMeta`: bổ sung đầy đủ `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- Mã hóa chỉ có một định dạng gọn chuẩn duy nhất: các trường lõi cố định tiếp theo là đuôi TLV biến thể tùy chọn. Cột mảng đồng thời giữ hai dạng biểu diễn `*Array` cụ thể và `AnyArray + elem_type`; `elem_type` bảo toàn không suy hao qua chu trình đi-đến.
- Tất cả thao tác ghi tổ hợp hoàn thành đọc-kiểm tra và ghi dự trong cùng `start_ts`; `register_table` ghi nhận mức nước vô hiệu hóa quan sát được trước khi ghi, sau commit thì cập nhật lại cache theo độ tươi.
