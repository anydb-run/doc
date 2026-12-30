# mcut

Thư viện phân tách từ zero-copy, bộ nhớ thấp, thông lượng cao, hỗ trợ trộn nhiều ngôn ngữ (tiếng Trung giản thể, tiếng Trung phồn thể, tiếng Nhật, tiếng Thái, v.v.), hướng đến tìm kiếm toàn văn, định vị tô sáng và các kịch bản tài nguyên hạn chế.

Từ mới và từ nóng mạng xã hội đương đại có thể được phân tách tự nhiên mà không cần quy tắc thủ công (ví dụ `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Đối với các thuật ngữ chuyên ngành liên hệ chữ viết như `C++`, `Rust语言`, `GPT-4o模型`, có thể khóa nguyên từ trực tiếp thông qua từ điển người dùng `.mdict` dựng sẵn.

Chỉ tiếp xúc giao diện nhận dạng tự động đa ngữ thống nhất: cả thể toàn cục dùng ngay khỏi hộp `MCUT` lẫn `Cutter::builder()` cấu hình được đều thực hiện trait `Cut` phân phát tĩnh zero-cost. Crate logic lõi `mcut` và các gói model tùy chọn tách theo ngôn ngữ hoàn toàn độc lập (mặc định nhúng từ điển lớn, cũng có thể chọn từ điển nhỏ hoặc loại bỏ hoàn toàn để gắn ngoài); toàn bộ model được ánh xạ trang thiếu theo nhu cầu qua lát cắt chỉ đọc `&'static [u8]`, khởi động lạnh không cấp phát heap, suy luận dùng đường nhanh trên stack cho chữ Hán thuần + xác định ranh giới vector hóa bằng `fearless_simd`, `cut_each` ở trạng thái ổn định không cấp phát heap, toàn thư viện `#![forbid(unsafe_code)]`.

## Đánh giá hiệu năng

${ ./bench.md }

## Sử dụng và chế độ phân từ

Ví dụ dưới đây có logic tương đồng với [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

```rust
use mcut::{
  Cut, CutMode, CutOption, Cutter, Lang, LangCut, MCUT, Model, OwnedUserDict, Token, UserDict,
};

struct LaoCut;

impl LangCut for LaoCut {
  fn matches(&self, ch: char) -> bool {
    matches!(ch as u32, 0x0E80..=0x0EFF)
  }

  fn cut_run<'a, F: FnMut(Token<'a>)>(&self, run: &'a str, _mode: CutMode, mut emit: F) {
    emit(Token::word(run, 0, run.len()));
  }
}

fn main() {
  // 1. Thể toàn cục dùng ngay khỏi hộp MCUT mô phỏng chế độ chính xác, phân từ đầy đủ và tìm kiếm
  let text = "Cầu Trường Giang thành phố Nam Kinh";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Tự động nhận dạng ngữ liệu hỗn hợp, Trung văn phồn thể và định danh tiếng Anh/số/bản phiên bản
  let mixed = "Kiểm thử đơn vị bằng mã Qdrant, Rust 1.85 hỗ trợ UTF-8 và GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Động cơ tìm kiếm hỗn hợp tiếng Trung phồn thể và tiếng Nhật cùng Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Đầu ra dạng luồng không cấp phát heap, đồng thời bảo toàn độ lệch byte của khoảng trắng và dấu câu
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, thế giới 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Chồng từ điển người dùng zero-copy .mdict đã xây dựng trước (hỗ trợ các thuật ngữ chuyên ngành đa script như ngôn ngữ Rust / mô hình GPT-4o)
  let owned = OwnedUserDict::from_word_li(["ngôn ngữ Rust", "mô hình GPT-4o"]).expect("valid user dict");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Tôi thích dùng ngôn ngữ Rust để gọi mô hình GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Tiếp cận ngôn ngữ mới qua LangCut, tiếp tục bảo tồn định tuyến hỗn hợp đa ngữ tích hợp sẵn
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ thành phố Nam Kinh!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Xem thông tin thống kê mô hình rỗng zero-copy
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Chế độ phân từ

- `CutMode::Precise`: Phân đoạn tối ưu một lượt theo điểm ranh giới điểm, đồng thời bảo vệ cụm âm tiết TCC tiếng Thái và ranh giới cứng từ điển người dùng.
- `CutMode::Search`: Trên cơ sở từ chính xác, bổ sung từ con 2/3 chữ trúng từ điển cho các từ dài hơn 2 chữ; các từ chưa đăng ký dài không trúng từ con từ điển sẽ được tách theo ngưỡng âm tại ranh giới yếu rồi xuất từ gốc, tăng khả năng thu hồi chỉ mục đảo của công cụ tìm kiếm.
- `CutMode::Full`: Liệt kê tất cả khớp tiền tố từ điển (gồm từ điển người dùng đa script), phù hợp phân tích trúng từ điển; chữ Hán không trúng từ điển lùi về theo đơn chữ, tiếng Nhật lùi về theo đoạn script mịn, tiếng Thái lùi về theo cụm TCC.

Các họ ngôn ngữ không phân tách bằng khoảng trắng (Hàn, Anh, Nga, Ả Rập, Hy Lạp, Do Thái, Devanagari, v.v.) ở chế độ chính xác và tìm kiếm tự động bảo toàn dấu nháy, gạch nối, gạch dưới và kết nối hàng nghìn/phân số (ví dụ `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), số được đánh dấu thống nhất là `TokenKind::Number`.

### Tách gói theo phân tầng từ điển và cắt giảm tính năng

Trọng số model được chia theo "ngôn ngữ × quy mô" thành 6 crate dữ liệu `#![no_std]` không phụ thuộc, được lấy theo nhu cầu qua cổng `dep:` chặt chẽ; sau này chỉ nâng cấp crate thuật toán thì không cần tải lại dữ liệu từ điển. Khi cùng một ngôn ngữ bật đồng thời tính năng lớn/nhỏ (ví dụ `--all-features` hoặc trộn lẫn nhiều phụ thuộc), từ điển lớn được ưu tiên theo tính cộng và từ điển nhỏ bị loại bỏ bởi trình liên kết mã chết:

| Tính năng / Gói từ điển | Quy mô từ điển / ô | Kích thước gốc | Tải nén (`gz`) | `word_F1` đánh giá giữ lại |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, mặc định) | 158,000 từ / 328,032 slot | 4.15 MiB | 2.12 MiB | Giản thể `0.9804` (biên `0.9930`) · Phồn thể `0.9591` |
| `mcut_ja` (`ja`, mặc định) | 60,000 từ / 161,960 slot | 2.09 MiB | 1.03 MiB | tiếng Nhật `0.9843` (biên `0.9943`) |
| `mcut_th` (`th`, mặc định) | 35,000 từ / 158,360 slot | 1.99 MiB | 1.00 MiB | tiếng Thái `0.9214` (biên `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48,000 từ / 101,360 slot | 1.35 MiB | 0.68 MiB | Giản thể `0.9162` (biên `0.9695`) · Phồn thể `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25,000 từ / 60,328 slot | 0.82 MiB | 0.39 MiB | tiếng Nhật `0.9816` (biên `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24,000 từ / 108,576 slot | 1.37 MiB | 0.68 MiB | tiếng Thái `0.9015` (biên `0.9629`) |

- Tính năng mặc định: `default = ["global", "lg"]` (bật `MCUT` toàn cục và từ điển lớn `zh`/`ja`/`th`; tổng ba ngôn ngữ `8.23 MiB` gốc / `4.15 MiB` tải xuống `gz`).
- Bản dựng biên nhẹ: `default-features = false, features = ["global", "sm"]` (tổng từ vựng nhỏ ba ngôn ngữ `3.54 MiB` gốc / `1.76 MiB` tải `gz`).
- Cắt giảm và pha trộn theo ngôn ngữ: hỗ trợ bật riêng `zh`, hoặc pha trộn như `["global", "zh", "ja-sm"]`.
- Không nhúng ngoài: `default-features = false` hoàn toàn không nhúng model và `MCUT`, kết hợp `Model::from_slice` / `UserDict::from_slice` ánh xạ zero-copy trực tiếp lát cắt `mmap` thời kỳ chạy; khi dùng `Cutter::builder().with_model(model)` ghi đè một ngôn ngữ, trang `.rodata` tích hợp tương ứng hoàn toàn không được truy cập.

## Hiệu quả phân từ câu tiếng Trung thông dụng

Dưới đây là đầu ra thực tế của `MCUT` qua `mcut_bench -- --sample` trên các câu Trung văn hữu nghi thông dụng, câu phồn thể và câu trộn đa ngữ:

| Bản gốc | Chế độ Precise | Chế độ Search |
|---|---|---|
| Cầu Trường Giang thành phố Nam Kinh | thành phố Nam Kinh / Cầu Trường Giang | Nam Kinh / thành phố Nam Kinh / Trường Giang / cầu lớn / Cầu Trường Giang |
| Người đã kết hôn và người chưa kết hôn | kết hôn / của / và / chưa / kết hôn / của | kết hôn / của / và / chưa / kết hôn / của |
| Nghiên cứu nguồn gốc sự sống | nghiên cứu / sự sống / của / nguồn gốc | nghiên cứu / sự sống / của / nguồn gốc |
| Đấu giá bóng bàn đã kết thúc | bóng bàn / đấu giá / kết thúc | bóng / bóng bàn / đấu giá / kết thúc |
| Ngày mưa giữ khách trời giữ người không giữ | ngày mưa / giữ / khách / trời / giữ người / không giữ | mưa / trời mưa / ngày mưa / giữ / khách / trời / giữ người / không giữ |
| Cán bộ nữ phòng Công nghiệp và Thông tin hàng tháng khi đi qua các phòng ban trực thuộc đều phải trực tiếp giao việc lắp đặt các thiết bị kỹ thuật như 24 đầu switch | công / tin / nữ / cán bộ / hàng tháng / đi qua / trực thuộc / phòng ban / đều / phải / trực tiếp / giao việc / 24 / đầu / switch / như / kỹ thuật / thiết bị / của / lắp đặt / công việc | công / tin / nữ / cán bộ / hàng tháng / đi qua / trực thuộc / phòng ban / đều / phải / trực tiếp / giao việc / 24 / đầu / trao / switch / như / kỹ / kỹ thuật / thiết bị / của / lắp đặt / công việc |
| Ngân hàng Nhân dân Trung Quốc tuyên bố hạ tỷ lệ dự trữ tiền gửi | Ngân hàng Nhân dân Trung Quốc / tuyên bố / hạ / tiền gửi / dự trữ / tỷ lệ | Trung Quốc / người / nhân dân / ngân hàng / người Trung Quốc / Ngân hàng Nhân dân Trung Quốc / tuyên bố / hạ / tiền gửi / chuẩn bị / dự trữ / tỷ lệ |
| Rust 1.85 hỗ trợ UTF-8, GPT-4o và v1.20.3 tìm kiếm toàn văn hiệu suất cao | Rust / 1.85 / hỗ trợ / UTF-8 / GPT-4o / và / v1.20.3 / hiệu suất cao / toàn văn / tìm kiếm | Rust / 1.85 / hỗ trợ / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / và / v1.20.3 / v1 / 20 / 3 / hiệu suất / hiệu suất cao / toàn văn / tìm kiếm |
| Tôi dùng C++ và ngôn ngữ Rust để phát triển động cơ tìm kiếm | tôi / dùng / C / và / Rust / ngôn ngữ / phát triển / động cơ tìm kiếm | tôi / dùng / C / và / Rust / ngôn ngữ / phát triển / tìm kiếm / chỉ mục / động cơ / động cơ tìm kiếm |
| Hôm nay đi Cầu Trường Giang thành phố Nam Kinh. Ngày mai sẽ kiểm thử tại Tokyo. | hôm nay / đi / thành phố Nam Kinh / Cầu Trường Giang / ngày mai / tại / Tokyo / kiểm thử / sẽ | hôm nay / đi / Nam Kinh / thành phố Nam Kinh / Trường Giang / cầu lớn / Cầu Trường Giang / ngày mai / tại / Tokyo / kiể / m thử / kiểm thử / sẽ |
| Động cơ tìm kiếm tiếng Trung phồn thể và hệ thống kho dữ liệu trí tuệ nhân tạo | Trung phồn thể / tiếng Trung / tìm kiếm / động cơ / và / trí tuệ nhân tạo / kho dữ liệu / hệ thống | Trung phồn thể / tiếng Trung / tìm kiếm / động cơ / và / nhân tạo / trí tuệ / trí tuệ nhân tạo / dữ liệu / kho dữ liệu / hệ thống |
| Chính quyền thành phố Đài Bắc thúc đẩy đường sắt cao tốc và kỹ thuật xử lý ngôn ngữ tự nhiên | thành phố Đài Bắc / chính quyền / thúc đẩy / đường sắt cao tốc / và / ngôn ngữ tự nhiên / xử lý / kỹ thuật | Đài Bắc / thành phố Đài Bắc / chính quyền / thúc đẩy / cao tốc / đường sắt / đường sắt cao tốc / và / tự nhiên / ngôn ngữ / ngôn ngữ tự nhiên / xử lý / kỹ thuật |
| Công cụ tìm kiếm hỗn hợp tiếng Trung phồn thể, tiếng Nhật テスト và Rust 1.85 | Tiếng Trung phồn thể / Tiếng Trung / Và / Nhật / Bản / Ngữ / テスト / Và / Rust / 1.85 / Hỗn hợp / Tìm kiếm / Công cụ | Tiếng Trung phồn thể / Tiếng Trung / Và / Nhật / Bản / Ngữ / Tes / To / Test / Và / Rust / 1.85 / Hỗn hợp / Tìm kiếm / Công cụ |

Từ mới và từ nóng mạng xã hội đương đại cũng có thể phân tách tự nhiên mà không cần quy tắc thủ công (ví dụ: `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Đối với các thuật ngữ chuyên ngành đa hệ chữ như `C++`, `Rust语言`, `GPT-4o模型`, có thể khóa nguyên từ trực tiếp bằng từ điển người dùng `.mdict` được dựng sẵn (xem bước 4 ở phần trên).

## Thuật toán và thiết kế

- Phân loại tuyến tính dạng điểm vector hóa theo khối (PLC): gợi ý từ [Vaporetto](https://arxiv.org/abs/2406.17185), mô hình hóa phân từ như chấm điểm tuyến tính tại mỗi khe chữ, loại bỏ hoàn toàn lưới Viterbi và mảng động trên heap. Đường đi thông thường sử dụng vùng đệm stack liên tục 128 ô cố định kết hợp [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8` để cắt tỉa tiền tố xác định hàng loạt ranh giới; câu ngắn chữ Hán thuần BMP tiếp tục rơi vào đường đi nhanh stack tối giản, giải mã trực tiếp theo bước 3 byte, gấp trước tiên lượng sai lệch kiểu `HAN4`, và trên tiền đề đã chứng minh bằng toán học rằng không tràn `i16`, sử dụng lệnh duy nhất `wrapping_add` để cộng dồn, bộ nhớ làm việc phụ là hằng số $O(1)$. Chế độ `Search` tái sử dụng kết quả khớp từ điển 2/3 chữ đã ghi vào mặt nạ bit `u64`/`u128` ở giai đoạn chấm điểm, xóa bỏ bước tra bảng lần thứ hai cho từ dài.
- Cây tiền tố hợp nhất SwissTable SWAR 8 ô (`FusedTrie`): hợp nhất trọng lượng đơn ký tự, trọng lượng 2/3-gram và khớp tiền tố từ điển hai cấp vào cùng một cấu trúc tĩnh không sao chép, đồng thời xác thực theo lát cắt nhóm ô cố định trong giai đoạn tải, tránh chi phí phân đoạn và chia trong đường dẫn nóng. Chữ Hán BMP trong vùng nóng được ánh xạ một bước đến ID ký tự nén 14-bit qua mảng truy cập trực tiếp; bảng trọng lượng đơn ký tự 4 byte trú thường trong bộ đệm L1; các ô chuyển tiếp có độ sâu ≥ 2 sử dụng so sánh song song nhãn 7-bit SWAR không tiến hàng `u64` theo nhóm 8 ô, khoảng 95% truy vấn không khớp sẽ kết thúc ngay sau khi tải byte điều khiển đơn ký tự mà không đụng đến bảng ô chính; nút nội còn kèm bộ lọc Bloom con 20-bit và bit cấp độ mạnh/yếu bảng từ 2-bit, kết hợp pre-fetch phần mềm trước 4 chữ để che lấp độ trễ truy cập bộ nhớ.
- Quét ranh giới câu SIMD và định tuyến đa script: Tài liệu không chứa kana xác định nhanh toàn đoạn qua `fearless_simd` `u8x16`, bỏ qua trực tiếp phân đoạn theo câu; dấu câu CJK và ký tự rộng toàn dạng đi đường nhanh theo khoảng, tránh tra bảng Unicode chậm; tài liệu chứa kana kết hợp kana và 515 chữ Hán tương hỗ Trung-Nhật (bảng bit `[u64; 328]` biên dịch `O(1)`) tự động xác định định tuyến phân đoạn Trung, Nhật hoặc hỗn hợp trong câu.
- Trừu tượng trait zero-cost thống nhất: `Cut` thống nhất đầu vào `MCUT`, `Cutter`, `PlcSegmenter`, `LangCut` và `LangPack` mở rộng ngôn ngữ mới qua chuỗi generic biên dịch `LangChain<L, E>` (hoặc lát cắt/`Vec`), placeholder kích thước không `NoLang::IS_EMPTY` loại bỏ phân nhánh thừa ở thời điểm biên dịch.
- Định dạng nhị phân `.mcut` và `.mdict`: `.mcut` (đầu tệp 80 byte gồm trọng số từ điển hai tầng 30 byte + bảng kiểu + `FusedTrie`) và `.mdict` (đầu tệp 32 byte + đánh dấu script hỗn hợp + FST Daciuk không vòng nhỏ nhất) đều có magic number, kiểm tra vượt biên thời điểm nạp và tổng kiểm tra `ihash::hash32`, thông kiểm tra thì tham chiếu zero-copy được.

## Huấn luyện offline và từ điển tiền xây dựng

Từ điển dựng sẵn được cập nhật liên tục, kho ngữ liệu được cập nhật kịp thời hơn so với từ điển tĩnh truyền thống: Ngoài kho ngữ liệu cơ bản `Ultra-FineWeb-zh`, `FineWeb-2` và Universal Dependencies, còn kết nối từ nóng thời gian thực từ mạng xã hội thực [Bluesky](https://bsky.network/), giúp các từ mới đương đại như `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` được phân tách chính xác ngay khi dùng.

Toàn bộ ngữ liệu, trình thu thập và công cụ huấn luyện đã được lưu trữ độc lập tại [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Thu thập ngữ liệu xã hội dựa trên PageRank (`mcut_train crawl`): Kết hợp luồng phát trực tiếp và hạt giống chủ đề để xây dựng đồ thị quan hệ theo dõi đa ngôn ngữ, lọc tài khoản hoạt động thông qua Personalized PageRank nhạy cảm với chủ đề (mặc định `min_follower = 10`, tiếng Trung giản thể/phồn thể không đặt giới hạn, bắt được bao nhiêu lấy bấy nhiêu), lọc các tài khoản ít đăng bài và tài khoản spam theo dõi, sau đó lưu theo thư mục ngôn ngữ `data/{zh,zh-TW,ja,th}`, mỗi người một tệp [NestedText](https://nestedtext.org/) (`.nt`); trước khi ghi tự động khử trùng lặp bài đăng gốc trong cùng tác giả và SimHash, đồng thời hỗ trợ cập nhật tăng dần theo điểm dừng `last_rkey`.
- Loại trùng bằng băm ngữ nghĩa (`mcut_train dedup`): dùng SimHash Charikar 64 bit và LSH 5 đoạn (khoảng cách Hamming không quá 4 thì coi là tương tự) để loại trùng giữa các bài đăng và tách thành các câu độc lập, đồng thời xuất luồng ngữ liệu có định danh tác giả để đo phân bố giữa các tác giả.
- Khai phá từ mới không giám sát hai luồng (`mcut_train mine`): kết hợp ngữ liệu web nhiều shard và luồng ngữ liệu mạng xã hội nhiều tác giả, tổng hợp thông tin tương hỗ Min-Split (PMI), entropy nhánh trái/phải ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), số loại kề ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) và hiệu chỉnh hấp thụ xâu con C-value để phát hiện từ mới, sau đó lọc mảnh vụn và nhiễu qua `filter/*.txt` cùng kiểm tra danh sách từ thủ công.
- Tự chưng cất ranh giới từ loại AutoPhrase + EM MDL cấp từ (`mcut_train em-segment`): tham khảo [AutoPhrase](https://arxiv.org/abs/1702.04457) và Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), chỉ hợp nhất vào từ vựng những từ mới có độ gắn kết cao đã vượt qua kiểm định ranh giới từ loại và lợi ích nén MDL cấp từ, thực hiện 3 vòng phân tách lại bằng EM Viterbi và kết hợp với OpenCC (`s2twp`/`s2hk`) cùng từ mới mạng xã hội tiếng Trung phồn thể thực tế để tạo từ vựng lõi/mở rộng hai tầng.
- SVM tuyến tính L1-L2 và cắt tỉa theo mức ảnh hưởng (`mcut_train train`): giải SVM tuyến tính L2-loss chính quy L1 bằng phương pháp hạ tọa độ, sàng lọc n-gram có lợi ích cao theo mức ảnh hưởng có trọng số tần suất $\sum |w| \cdot \sqrt{f}$ và lượng tử hóa đóng gói thành `.mcut`.

Khi cần định kỳ thu thập ngữ liệu mạng xã hội mới nhất và huấn luyện lại để cập nhật từ điển, hãy thực hiện theo các bước sau:

```bash
# 1. Sao chép kho ngữ liệu và huấn luyện độc lập
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Thu thập tăng dần ngữ liệu Bluesky mới nhất vào data/{zh,zh-TW,ja,th} dựa trên PageRank
./script/crawl.sh

# 3. Loại trùng bằng băm ngữ nghĩa, khai phá từ mới hai luồng, phân tách lại bằng EM và huấn luyện lại 6 mức mô hình vào mcut_dict
./script/train_all.sh

# 4. Kiểm tra danh sách OOV mới và so sánh phân tách giữa mô hình mới/cũ (chỉ cần thêm từ nhiễu vào filter/zh.txt rồi chạy lại)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Biên dịch từ điển văn bản thành từ điển nhị phân .mdict zero-copy, hoặc xem thông tin thống kê mô hình/từ điển
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Chi tiết đánh giá hiệu năng

${ ./bench/detail.md }
