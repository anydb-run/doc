# 二进制字段的文本编解码

读取 PostgreSQL 二进制字段的十六进制文本和旧式转义文本。普通输入直接借用原切片，转义输入复用调用方的缓冲区。发送二进制协议值时可以直接传原字节。

## 用法

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` 向已有缓冲区追加带 `\x` 前缀的小写十六进制文本。`encode` 返回新字符串。无需前缀时可用 `write_hex` 或 `encode_hex`。向已有字符串追加无前缀的数字时用 `append_hex`。

`decode` 接受 `\x` 或 `\X` 前缀。带前缀时，每个字节由两位十六进制数字组成，读高位数字前可跳过空格、制表、回车和换行，低位数字必须紧跟高位。无前缀时，双反斜杠表示一个反斜杠，三位八进制转义只能在 `\000` 到 `\377` 之间。遇到错误时清空暂存内容并保留容量。

需要独立持有结果时用 `decode_owned`。单独处理无前缀十六进制数字时用 `decode_hex`。数组和导入文件可能已处理外层转义，调用方应先确定字段所处的编码层。

向文件或终端输出无前缀的十六进制文本时，`write_hex_to` 在栈上分批编码，每次最多写入 512 字节，写入出错会立即返回。解析只允许一位或两位十六进制数字的转义时，用 `hex_digit` 读取单个字符，大小写均可。
