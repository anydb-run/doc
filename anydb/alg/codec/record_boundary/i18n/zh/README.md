# 跨块记录边界扫描

从任意切分的字节流中定位完整记录。扫描器保留字段起始、引用和转义状态，不保存输入，不分配内存。适合逐块读取分隔文本或按行发送已编码记录。

## 用法

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` 依次接收分隔符、引号和转义符。仅字段开头的引号开启引用。引号与转义符相同时，连续两个引号表示字面引号。即使这两个字节分属不同数据块也能正确判断。`Scanner::text` 跳过转义符后的一个字节。

`feed` 只接收尚未扫描的部分。返回长度从当前切片起点计算，含结束换行。读到边界时状态自动复位，剩余切片可继续传入。返回 `None` 表示当前块已用完，保留状态后传下一块。放弃当前记录时调用 `reset`。

`split` 直接借用完整缓冲区里的记录，保留行尾和没有换行的最后一段。它只划分边界。输入结束时是否接受残缺引号、如何报告字段错误，由上层解析器决定。
