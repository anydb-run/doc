# myers_dist

`no_std`-ийг дэмждэг Myers-ийн битээр параллельчилсан редакторын зай болон Ukkonen-ийн зурвасан жигдтэй Levenshtein зайн сан; дотроо [fearless_simd](https://crates.io/crates/fearless_simd)-д суурилсан хамтын өмнөх, дараах префиксийг салгах аргыг агуулна.

Нэгж зардлын тохиолдолд Myers-ийн битээр параллельчилсан замыг ашиглаж, сөрөг бус хэрэглэгчийн тодорхойлсон жин болон босго утгаар таслах тохиолдолд Ukkonen-ийн тэгш хэмгүй зурвасан динамик программчлалын замыг ашиглана; утга зүй нь PostgreSQL-ийн `levenshtein` болон `levenshtein_less_equal` функцүүдтэй нийцнэ.

## Гүйцэтгэлийн үнэлгээ

Үнэлгээний орчин нь Apple M2 Max бөгөөд `bench` тохиргооны файлыг ашиглан (бүрэн холболтыг идэвхжүүлэхэд оновчлолтой) бодитоор хэмжсэн; бүх замын шалгах гарын үсэг ижил байна.

- ASCII урт 16: Myers 63.12 ns, скаляр динамик программчлал 250.68 ns (3.97 дахин хурдассан)
- ASCII урт 64: Myers 277.41 ns, скаляр динамик программчлал 3581.13 ns (12.91 дахин хурдассан)
- ASCII урт 128: Myers 857.79 ns, скаляр динамик программчлал 18604.90 ns (21.69 дахин хурдассан)
- ASCII урт 255: Myers 2176.60 ns, скаляр динамик программчлал 69448.55 ns (31.91 дахин хурдассан)
- Unicode урт 16: тэмдэгт хуваалт 80.02 ns, мөр 122.71 ns, скаляр динамик программчлал 337.07 ns (4.21 дахин хурдассан)
- Unicode урт 64: тэмдэгт хуваалт 369.12 ns, мөр 650.58 ns, скаляр динамик программчлал 4393.22 ns (11.90 дахин хурдассан)
- Unicode урт 128: тэмдэгт хуваалт 1620.96 ns, мөр 1163.87 ns, скаляр динамик программчлал 18795.30 ns (11.60 дахин хурдассан)
- Unicode урт 255: тэмдэгтийн хэсэг 3309.11 ns, мөр 4949.59 ns, скаляр динамик програмчлал 72872.69 ns (22.02 дахин хурдассан)
- Хамтарсан урд хэсэг 256 байт (240-р байрлалд нийцэхгүй): вектор зам 6.69 ns, скаляр зам 95.93 ns (14.33 дахин хурдассан)

## Онцлогууд

- Хамтарсан урд болон арын хэсгийг эхлээд SIMD-ээр салгаж, UTF-8 мөрийг тэмдэгтийн заагаар нэгтгэснээр гол тооцооллын уртыг багасгана
- Нэгжийн зардлын хувьд Myers-ийн битийн параллел алгоритмыг ашиглана: богино оролтод нэг үгийн зам, дунд оролтод стек дээрх олон үгийн блок, хэт урт оролтод `alloc` идэвхжүүлсэн үед хайрцагт хуваарилалтад буцна
- Ямар ч сөрөг бус оруулалт, устгал, солилто жин болон босго утгын таслалтыг дэмжиж, бодит диагоналын шилжилтээр зурвасын хэмжээг хязгаарлан, тэг зардал болон тэгш бус жинг зөв боловсруулна
- Цэвэр аюулгүй Rust хэрэгжилт, `unsafe` ашиглаагүй, `alloc`-ыг хориулсан ч стекний багтаамжийн хүрээнд хуваарилалтгүй ажиллана

## Хэрэглээний жишээ

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Нэгжийн зардлын байт засварын зай (Myers-ийн битийн параллел).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD-ээр хамтарсан урд болон арын хэсгийн уртыг тооцоолно.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 мөрний Unicode засварын зай.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL-ийн утга зүйтэй нийцсэн жинтэй Levenshtein-ийн зай.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Сөрөг жинг хориглоно.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Интерфейсийн тайлбар

- `Cost`: сөрөг бус үйлдлийн жинтэй бүтэц бөгөөд `ins`, `del`, `sub` талбар болон `UNIT`, `new`, `try_new`, `is_unit`-ийг агуулна
- `Error`: алдааны тодорхойлолт бөгөөд `NegativeCost`, `InputTooLong`, `Overflow`-ыг хамарч, `Display` болон `core::error::Error`-ийг хэрэгжүүлнэ
- `edit_bytes`: нэгжийн зардлын байт хэсгийн засварын зай (`alloc` онцлогийг идэвхжүүлэх шаардлагатай)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: алдаа буцааж болох нэгжийн зардлын засварын зай бөгөөд хуваарилалтгүй `no_std` дуудлагыг дэмжинэ
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: ямар ч сөрөг бус жинд нарийвчлалтай жинтэй засварын зай
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: босго утгын таслалттай жинтэй засварын зай бөгөөд `min(distance, max_d + 1)`-ийг буцаана
- `common_prefix_len`, `common_suffix_len`: вектор командд тулгуурлан хамгийн урт хамтарсан байтын урд болон арын хэсгийн уртыг тооцоолно
