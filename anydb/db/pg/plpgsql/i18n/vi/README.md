# anydb_plpgsql

Trình biên dịch, trình thông dịch và cơ chế giao dịch con ngoại lệ của PL/pgSQL trong PostgreSQL 19.

Nó biên dịch `CREATE FUNCTION`, `CREATE PROCEDURE` và các khối `DO` ẩn danh thành IR có chỉ mục, thực thi trên reactor `hio` tương ứng; các khe biến được gán số hiệu tại thời điểm biên dịch, khi chạy chỉ đọc trực tiếp bằng chỉ mục của `Vec<OwnedDatum>`, không tra cứu tên.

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

  // Mỗi lõi một bộ đệm; sau khi khớp, tái sử dụng trực tiếp IR đã biên dịch.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Trình thực thi thực kết nối prepare/execute với giao dịch và thư mục của TiKV.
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

## Khả năng

- Tham số và giá trị trả về: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, kiểu vô hướng, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Lưu điều khiển: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, `EXECUTE ... USING` động.
- Ngoại lệ: khi vào khối có `EXCEPTION`, một điểm lưu ẩn được đẩy vào; sau khi bắt, chỉ hoàn tác các ghi và khóa bi quan mới trong khối này, biến cục bộ được giữ, giao dịch có thể tiếp tục (không chuyển sang `25P02`), đồng thời điền thông tin vào `GET STACKED DIAGNOSTICS`.
- Kiểm soát giao dịch: chỉ `CALL procedure()` không nguyên tử ở tầng cao nhất được phép `COMMIT`/`ROLLBACK`; trong giao dịch tường minh, hàm thông thường, trình kích hoạt và khối `EXCEPTION`, việc trả về sẽ báo `2D000`. Con trỏ `FOR rec IN SELECT` trải qua `COMMIT` đã được vật chất hóa khi vào vòng lặp.
- Phân tích nội tuyến `LANGUAGE sql`: `InlineEligibility` kiểm tra tính biến đổi, đánh giá lặp, tương thích `STRICT`, `SECURITY DEFINER`, `SET` ở cấp hàm và vòng lặp gọi đệ quy.

## Ngữ nghĩa

- `DECLARE ... CONSTANT` phải có giá trị khởi tạo; gán giá trị cho hằng số bị từ chối tại thời điểm biên dịch; ghi `NULL` vào biến `NOT NULL` sẽ báo `22004`.
- `GET CURRENT DIAGNOSTICS` chỉ chấp nhận `ROW_COUNT`; `GET STACKED DIAGNOSTICS` chấp nhận các trường ngoại lệ và báo `0Z002` khi không có trình xử lý nào đang hoạt động.
- `AND` / `OR` rút ngắn theo logic ba giá trị của SQL, do đó `false AND expr` sẽ không đánh giá `expr`.
- Khi vào khối, các khe được khai báo trong khối đó bị đặt lại; khối `DECLARE` bên trong vòng lặp bắt đầu với biến trống sau mỗi lần lặp.
- Nhãn `END` phải khớp với nhãn của khối hoặc vòng lặp, và các khối lồng nhau phải kết thúc bằng dấu chấm phẩy.
- Hàm `RETURNS SETOF record` có tham số `OUT` trả về hàng bằng `RETURN NEXT;`; hàm vô hướng có tham số `OUT` trả về hàng đầu ra khi thực thi đến cuối.

## Thiết kế

`PlSqlHost` là trait `!Send` không tốn chi phí, bên gọi truyền vào qua phân phát tĩnh trong cùng một lõi. Trình thông dịch chỉ chuyển văn bản SQL và tham số cho máy chủ; các lời gọi hàm và chuyển đổi kiểu trong biểu thức cũng xử lý qua máy chủ, do đó ở đây không phụ thuộc vào thư mục và I/O kiểu.

`LoweredRoutine` là điểm vào đóng băng của sản phẩm biên dịch sau khi giảm chiều xuống `anydb_sql_vm`: nó lưu tên thủ tục và khối vào của máy ảo dùng chung, còn `run` thực thi trên lõi gọi theo ngữ nghĩa biểu thức của PostgreSQL. Biểu diễn biên dịch có thể tiếp tục phát triển, bên gọi chỉ phụ thuộc vào chữ ký duy nhất này.

Độ sâu điểm lưu của `EXCEPTION` được phơi bày qua `PlSqlHost::savepoint_depth`; `TableStore` trì hoãn `kv_flush` lạc quan khi độ sâu lớn hơn không, nhằm tránh các khóa đã ghi xuống đĩa không thể loại bỏ cục bộ.

Bộ đệm hàm được lập chỉ mục theo OID hoặc băm của văn bản nguồn, dùng danh sách liên kết xâm nhập để duy trì LRU; tìm kiếm, nâng cấp và loại bỏ đều có độ phức tạp `O(1)`.
