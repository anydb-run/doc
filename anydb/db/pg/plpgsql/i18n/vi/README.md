# anydb_plpgsql

Bộ biên dịch, bộ giải thích lệnh và engine giao dịch con cho ngoại lệ của PL/pgSQL PostgreSQL 19.

Nó biên dịch `CREATE FUNCTION`, `CREATE PROCEDURE` và các khối `DO` ẩn danh thành IR có chỉ số, được thực thi trên bộ phản ứng `hio` sở hữu; các ô biến được đánh số thời điểm biên dịch và được đọc trực tiếp theo chỉ số qua `Vec<OwnedDatum>` tại thời điểm chạy, không cần tra cứu tên.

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

  // Một cache mỗi lõi; khi có hit, IR đã biên dịch được tái sử dụng trực tiếp.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Trình thực thi thực sự kết nối prepare/execute với các giao dịch TiKV và catalog.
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

## Tính năng

- Tham số và giá trị trả về: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, các kiểu vô hướng, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Luồng điều khiển: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, động `EXECUTE ... USING`.
- Ngoại lệ: khi vào một khối có `EXCEPTION`, một savepoint ngầm được đẩy lên; sau khi bắt ngoại lệ, chỉ các ghi và khóa bi quan mới thực hiện trong khối đó được hoàn tác, các biến cục bộ được giữ lại, giao dịch vẫn sử dụng được (không rơi vào `25P02`), và `GET STACKED DIAGNOSTICS` được điền đầy.
- Kiểm soát giao dịch: chỉ `CALL procedure()` không giao dịch (non-atomic) ở cấp trên cùng mới cho phép `COMMIT`/`ROLLBACK`; giao dịch hiển thị, hàm thông thường, trigger và khối `EXCEPTION` sẽ trả về `2D000`. Con trỏ `FOR rec IN SELECT` bao trùm một lệnh `COMMIT` sẽ được vật hóa khi vòng lặp bắt đầu.
- Phân tích inline `LANGUAGE sql`: `InlineEligibility` kiểm tra tính bay (volatility), đánh giá lặp lại, đồng nhất `STRICT`, `SECURITY DEFINER`, `SET` ở cấp hàm, và các chu kỳ gọi đệ quy.

## Ngữ nghĩa

- `DECLARE ... CONSTANT` phải có giá trị ban đầu; gán giá trị cho hằng sẽ bị từ chối ở thời điểm biên dịch; gán `NULL` cho biến `NOT NULL` sẽ gây ra mã lỗi `22004`.
- `GET CURRENT DIAGNOSTICS` chỉ chấp nhận `ROW_COUNT`; `GET STACKED DIAGNOSTICS` chấp nhận các trường ngoại lệ và gây ra mã lỗi `0Z002` khi không có bộ xử lý ngoại lệ nào đang hoạt động.
- `AND` / `OR` ngắt mạch (short-circuit) theo logic ba giá trị của SQL, do đó `false AND expr` sẽ không đánh giá `expr`.
- Khi vào một khối, các slot do khối đó khai báo sẽ được đặt lại; một khối `DECLARE` bên trong vòng lặp sẽ bắt đầu với các biến trống ở mỗi lần lặp.
- Nhãn `END` phải khớp với nhãn của khối hoặc vòng lặp tương ứng; các khối lồng nhau phải kết thúc bằng dấu chấm phẩy.
- Hàm `RETURNS SETOF record` với tham số `OUT` sẽ trả về các dòng thông qua `RETURN NEXT;`; hàm vô hướng với tham số `OUT` sẽ trả về dòng đầu ra khi việc thực thi đến điểm kết thúc.

## Thiết kế

`PlSqlHost` là một trait `!Send` không phát sinh chi phí; người gọi truyền nó qua định tuyến tĩnh (static dispatch) trong một lõi duy nhất. Trình thông dịch chỉ chuyển văn bản SQL và các tham số đến host, đồng thời các lời gọi hàm và chuyển đổi kiểu trong biểu thức cũng đi qua host, nên lớp này không phụ thuộc vào danh mục (catalogs) hay I/O kiểu.

`LoweredRoutine` là điểm vào cố định sau khi hạ (lower) kết quả biên dịch vào `anydb_sql_vm`: nó lưu trữ tên thủ tục và khối điểm vào của máy ảo dùng chung, và `run` thực thi trên lõi gọi với ngữ nghĩa biểu thức PostgreSQL. Đại diện biên dịch có thể tiếp tục phát triển, trong khi người gọi chỉ phụ thuộc vào duy nhất chữ ký này.

Độ sâu savepoint cho `EXCEPTION` được tiếp xúc qua `PlSqlHost::savepoint_depth`; khi độ sâu lớn hơn zero, `TableStore` sẽ trì hoãn `kv_flush` theo cơ chế lạc quan (optimistic) để tránh việc các key đã được lưu trữ không thể bị xóa (pop) ở phạm vi cục bộ.

Bộ đệm hàm được lập chỉ mục theo OID hoặc băm (hash) văn bản nguồn và duy trì danh sách LRU thông qua danh sách liên kết xâm nhập (intrusive linked list); việc tra cứu, thăng cấp và loại bỏ đều đạt độ phức tạp `O(1)`.
