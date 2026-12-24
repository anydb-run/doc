# anydb_plpgsql

Trình biên dịch, trình thông dịch và cơ chế giao dịch con ngoại lệ của PL/pgSQL trong PostgreSQL 19.

Nó biên dịch `CREATE FUNCTION`, `CREATE PROCEDURE` và các khối `DO` ẩn danh thành biểu diễn trung gian (IR) được lập chỉ mục; IR này chạy trên bộ phản ứng `hio` tương ứng; các khe biến được gán số hiệu tại thời điểm biên dịch và khi chạy được đọc trực tiếp theo chỉ mục thông qua `Vec<OwnedDatum>`, không cần tra cứu theo tên.

## Cách sử dụng

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // Mỗi lõi có một bộ đệm; khi trúng, IR đã biên dịch sẽ được tái sử dụng trực tiếp.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Bộ thực thi thực tế sẽ kết nối prepare/execute với giao dịch và thư mục của TiKV.
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## Các tính năng

- Tham số và giá trị trả về: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, kiểu vô hướng, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Luồng điều khiển: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, động `EXECUTE ... USING`.
- Xử lý ngoại lệ: Khi vào khối có `EXCEPTION`, một điểm lưu ẩn sẽ được đẩy vào; sau khi bắt ngoại lệ, chỉ các thao tác ghi và khóa bi quan mới được thực hiện trong khối đó bị hoàn tác, các biến cục bộ vẫn được giữ lại, giao dịch vẫn ở trạng thái khả dụng (không chuyển sang trạng thái `25P02`), và `GET STACKED DIAGNOSTICS` sẽ được điền vào.
- Kiểm soát giao dịch: Chỉ `CALL procedure()` không nguyên tử ở tầng cao nhất mới cho phép `COMMIT`/`ROLLBACK`; giao dịch tường minh, hàm thông thường, trình kích hoạt và khối `EXCEPTION` đều trả về `2D000`. Con trỏ `FOR rec IN SELECT` kéo dài qua `COMMIT` sẽ được vật chất hóa khi bắt đầu vòng lặp.
- Phân tích nội tuyến `LANGUAGE sql`: `InlineEligibility` kiểm tra tính biến đổi, khả năng tính toán lặp, sự tương hợp `STRICT`, `SECURITY DEFINER`, `SET` ở cấp hàm và vòng lặp gọi đệ quy.

## Ngữ nghĩa

- `DECLARE ... CONSTANT` phải có giá trị khởi tạo; việc gán giá trị cho hằng số sẽ bị từ chối tại thời điểm biên dịch; ghi `NULL` vào biến `NOT NULL` sẽ kích hoạt `22004`.
- `GET CURRENT DIAGNOSTICS` chỉ chấp nhận `ROW_COUNT`; `GET STACKED DIAGNOSTICS` chấp nhận các trường ngoại lệ và sẽ ném ra `0Z002` khi không có trình xử lý nào đang hoạt động.
- `AND` / `OR` tuân theo logic ba giá trị của SQL để thực hiện rút ngắn, do đó `false AND expr` sẽ không tính toán `expr`.
- Khi vào khối, các khe biến được khai báo trong khối sẽ được đặt lại; các khối `DECLARE` bên trong vòng lặp sẽ có các biến trống vào đầu mỗi lần lặp.
- Thẻ `END` phải khớp với thẻ của khối hoặc vòng lặp chứa nó; các khối lồng nhau phải kết thúc bằng dấu chấm phẩy.
- Hàm `RETURNS SETOF record` có tham số `OUT` trả về các hàng thông qua `RETURN NEXT;`; hàm vô hướng có tham số `OUT` trả về hàng đầu ra khi thực thi đến cuối hàm.

## Thiết kế

`PlSqlHost` là một trait `!Send` không tốn chi phí; bên gọi truyền nó thông qua phân phát tĩnh trong cùng một lõi. Trình thông dịch chỉ truyền văn bản SQL và tham số cho máy chủ, các cuộc gọi hàm và chuyển đổi kiểu trong biểu thức cũng được thực hiện qua máy chủ, do đó tầng này không phụ thuộc vào thư mục hay I/O kiểu.

`LoweredRoutine` là điểm vào đóng băng sau khi giảm đầu ra biên dịch xuống `anydb_sql_vm`: nó lưu trữ tên thủ tục và khối vào của máy ảo dùng chung, `run` thực thi trên lõi được gọi theo ngữ nghĩa biểu thức của PostgreSQL. Biểu diễn biên dịch có thể tiếp tục phát triển, trong khi bên gọi chỉ phụ thuộc vào chữ ký duy nhất này.

Độ sâu của điểm lưu `EXCEPTION` được phơi bày qua `PlSqlHost::savepoint_depth`; khi độ sâu lớn hơn không, `TableStore` sẽ trì hoãn `kv_flush` lạc quan để tránh khiến các khóa đã được lưu vĩnh viễn không thể được loại bỏ cục bộ.

Bộ đệm hàm được lập chỉ mục theo OID hoặc băm văn bản nguồn, và duy trì danh sách LRU bằng danh sách liên kết xâm nhập; việc tìm kiếm, nâng hạng và loại bỏ đều có độ phức tạp `O(1)`.
