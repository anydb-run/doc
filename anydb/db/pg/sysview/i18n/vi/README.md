# anydb_sysview

Thư mục hệ thống ảo của PostgreSQL 19: tổng hợp thời gian thực `pg_catalog` và `information_schema`, không ghi đĩa, không sao chép, không chờ đồng bộ.

Nó giải quyết vấn đề phình to bảng hệ thống trong môi trường đa người thuê: một triệu bảng sẽ không tạo ra một triệu hàng trong thư mục vật lý, các đối tượng mà client thấy luôn khớp với thư mục hiện tại.

## Quét

`VirtualSysTableScan` xuất các hàng theo luồng khối. Bộ nhớ giữ không đổi khi liệt kê; vị từ `oid = X`, `attrelid = X` hoặc `(relnamespace, relname)` được phân tích thành một lần tra cứu điểm `SYS_META_OID`, không duyệt toàn bộ không gian tên.

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`RoleScope` của `SessionAuth` quyết định phạm vi nhìn thấy vật lý: vai trò cấp CSDL chỉ đọc CSDL hiện tại, quản trị viên người thuê đọc toàn bộ người thuê, siêu người dùng cụm truy cập liên người thuê. Cô lập liên người thuê không phụ thuộc `WHERE` trong SQL.

Từ điển tĩnh được tạo tại thời điểm biên dịch: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` v.v., truy vấn không cấp phát bộ nhớ heap.

## Che phủ thư mục

- Thư mục cốt lõi bao gồm diễn tiến cột qua PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` phản ánh công tắc bảo mật hàng của bảng, `pg_attribute.attgenerated`, cùng `tableoid` và `xmin` ngầm.
- OID của chuỗi, ràng buộc, giá trị mặc định, chính sách và trình kích hoạt được tạo bởi cùng một bảng cấp phát cấp bản chụp theo thứ tự cố định: hạt giống FNV-1a kết hợp dò tìm tuyến tính, ưu tiên giữ lại OID đã lưu, nhiều đối tượng không bao giờ trùng số.
- `pg_roles`, `pg_user`, `pg_authid` và `pg_db_role_setting` được tổng hợp từ thư mục vai trò người thuê: giới hạn kết nối, thời hạn hiệu lực và cờ quyền lấy từ siêu dữ liệu vai trò, giới hạn thời gian chờ của CSDL và vai trò lần lượt được chiếu thành hàng cài đặt; khi nguồn không cung cấp siêu dữ liệu vai trò thì quay về vai trò của chính phiên.
- `pg_database.datconnlimit` phản ánh giới hạn kết nối CSDL, `0` (kế thừa/không giới hạn) được ánh xạ thành `-1`.
- Các chế độ xem giám sát che phủ bảng điều khiển và cây đối tượng của pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` v.v. `rolbypassrls` phản ánh thuộc tính `BYPASSRLS` thực của vai trò, siêu người dùng trả về true.
- Toàn bộ `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` v.v.
- `pg_trigger` tạo các hàng trình kích hoạt nội bộ từ khóa ngoại, `pg_policy`/`pg_policies` chiếu lệnh chính sách, chế độ lỏng lẻo hoặc hạn chế cùng danh sách vai trò, `pg_policies.schemaname` được phân giải từ schema sở hữu bảng; `information_schema.triggers` và `information_schema.sequences` được tổng hợp thời gian thực từ thư mục bảng và chuỗi.

## Chế độ xem tính phí

`pg_stat_tenant_usage` (9001) đến `pg_billing_current` (9005) là chế độ xem ảo chỉ đọc, lưu trữ bằng không cho mỗi người thuê.

`storage_byte_sec` dùng `u128` và chuyển giao trễ: CSDL nhàn rỗi không ghi thùng rỗng, khi đọc lấy kích thước logic hiện tại nhân với số giây đã trôi qua. `pg_stat_tenant_usage` gộp toàn bộ CSDL nhìn thấy được của cùng một người thuê thành một hàng; `storage_gb_month` và `storage_gib_month` của `pg_billing_current` cũng tính dựa trên byte-giây sau chuyển giao.

## Hàm hệ thống

`SysFuncEval` đánh giá `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, các hàm quyền và mô tả v.v. Trình kích hoạt, quy tắc và mô tả phân vùng được tra cứu theo OID qua các phương thức tùy chọn của `MetaSource`, tìm kiếm chỉ mục và ràng buộc bao phủ phạm vi nhìn thấy của phiên (quản trị viên người thuê và siêu người dùng cụm có thể truy cập liên CSDL), khi không tìm thấy sẽ trả về lỗi không tìm thấy. `pg_get_viewdef` cũng chấp nhận OID của chế độ xem; `pg_database_size` tìm trong CSDL nhìn thấy hiện tại và tính cả byte chỉ mục. Thay đổi của `set_config` có hiệu lực trong cùng phiên.
