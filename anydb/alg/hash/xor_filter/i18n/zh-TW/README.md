# xor_filter

靜態 Binary Fuse 過濾器，給 LSM 的 SST 分區過濾層用。

寫入時把鍵雜湊成 `u64` 建表；讀取只回答"肯定不存在"或"可能存在"，沒有假陰性。8 位指紋在 100 萬鍵時約 9 bits/key，誤報率約 0.4%，每次查詢 3 次記憶體訪問。

不依賴 `std`，只用 `alloc`。過濾器不自描述：描述符、鍵數、指紋陣列就是全部內容，魔數、頭、位元組序和校驗和由外層 SST 頁槽負責。讀取端可以直接借用快取區塊中的指紋，不需要解碼整個過濾器。

## 效能

100 萬鍵，10 萬次查詢，Apple M2 Max，release 建置。速度表用吞吐量表示，單位是每秒百萬次操作，越高越好；記憶體表仍是越低越好。預雜湊路徑接收上層已經算好的 `u64`，ihash key 路徑從原始鍵開始雜湊。

<!-- BENCH:BEGIN -->

![效能對比](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| 實作 | 建置 M keys/s | 命中 M query/s | 未命中 M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（預雜湊） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（快取檢視） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| 實作 | bits/key | 誤報率 | 記憶體 |
| --- | ---: | ---: | ---: |
| xor_filter（預雜湊） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### 跨平台向量加速對比

使用 `cargo +nightly bench -p xor_filter --bench simd` 在 Apple M2 Max 上實測（262144 個鍵、10 萬次查詢，所有向量與標量路徑的結果完全一致）：

- `FastLocalBloom` 命中：標量 197.35 M query/s，向量 368.69 M query/s，批次 405.07 M query/s
- `FastLocalBloom` 未命中：標量 72.76 M query/s，向量 379.43 M query/s，批次 429.46 M query/s
- `Ribbon` 7 位命中：標量 22.09 M query/s，向量 93.79 M query/s，批次 110.89 M query/s
- `Ribbon` 7 位未命中：標量 22.57 M query/s，向量 93.92 M query/s，批次 112.53 M query/s
- `Ribbon` 8 位命中：標量 26.56 M query/s，向量 175.78 M query/s，批次 247.82 M query/s
- `Ribbon` 8 位未命中：標量 26.70 M query/s，向量 175.50 M query/s，批次 253.93 M query/s
- `Bf8` 批次探測：命中 1046.87 M query/s，未命中 982.24 M query/s

"預雜湊"表示輸入已經是 `ihash::hash64` 的 `u64`，過濾器只做一次按 seed 的位旋轉，不再計算完整雜湊。與 `xorf`、`xorfilter-rs` 對比時看這一行，三者都只測過濾器本身。"ihash key"包含每個鍵的雜湊成本，代表從原始鍵位元組進入過濾器的端到端耗時。

查詢路徑每個鍵固定 3 次指紋讀取、3 次 XOR、一次比較，沒有分支。4 路批次查詢把 12 次讀取交錯排列，小分區在 L1 中時比逐條查詢快約 10%。

建置時指紋陣列零初始化，未分配的槽保持 0，省掉一次全陣列填充。建置失敗重試最多 1000 次，每次只重置計數陣列、槽佔用標記與指紋陣列，不重新分配。

分區建置時，4K 鍵約 11 bits/key，32K 鍵約 9.75 bits/key，64K 鍵約 9.5 bits/key，1M 鍵約 9.0 bits/key；4K 到 64K 的查詢吞吐量基本不變。連續存放可取 64K 鍵；按 4 KiB 槽存放時取 32K 鍵，3 KiB 探測視窗最多跨 2 個槽，64K 恆跨 2 個槽。

對比對象是 [xorf 0.13](https://crates.io/crates/xorf) 與 [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs)。`Xorfilter` 0.2.2 與 `xorfilter-rs` 使用同一個套件名，`fusefilter` 0.1.0 無法在目前 nightly 編譯，兩者未納入自動基準。

`./bench.sh` 會跑 Criterion、讀取 `target/criterion`、產生 SVG 並替換上面的表格和圖片。上傳失敗時保留 `i18n/zh/bench.svg` 本機檔案。

## 使用

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

同一個鍵在寫入與查詢時必須使用同一個雜湊函數。鍵介面固定使用 `ihash::hash64`。如果上層已經算過這個雜湊，就走預雜湊介面複用，避免第二次雜湊。

## 介面

### 建置

- `Bf8::from_keys(&keys)`：接受原始鍵，內部用 `ihash::hash64` 雜湊、排序、去重。
- `Bf8::try_from_hashes(&hash_li)`：接受任意順序的 hash，內部排序去重，適合上層已經算好 hash 的場景。
- `Bf8::from_sorted_hashes(&hashes)`：要求嚴格遞增，省掉排序與複製，適合 SST 建置階段已經有序的 hash。
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`：從呼叫方擁有的描述符與指紋重建 owned 過濾器。呼叫方必須先校驗外層 crc32 與長度。
- `Scratch::with_capacity(key_n)` 預留可複用暫存。`from_keys_with`、`try_from_hashes_with`、`from_sorted_hashes_with` 複用同一份暫存，避免每個分區重複分配 peeling 陣列。暫存不序列化，純建置陣列約 26 B/key，含 hash 緩衝約 34 B/key。
- `FastLocalBloomBuilder::with_key_count(key_cnt)`（或 `with_key_count_and_bits`）：針對流式單遍構建的 64 位元組對齊區塊式布隆過濾器建構器；呼叫 `push_hash` 會直接置位，且不會快取完整的雜湊陣列，`finish()` 在輸入為空時會傳回 `None`，可使用 `byte_len_for_keys` 預先估算要配置的位元組數。

### 查詢

- `contains(hash)`：查詢已經雜湊好的 `u64`，不會再次雜湊。
- `contains_key(key)`：查詢原始鍵，內部用 `ihash::hash64` 雜湊。
- `contains_keys(keys, out)`：批次查詢原始鍵，每個鍵只雜湊一次，4 路交錯。
- `contains_batch(hashes, out)`：批次查詢預雜湊值，結果寫入 `out`。
- `contains_batch_vec(hashes)`：批次查詢預雜湊值，回傳新分配的 `Vec<bool>`。

批次介面只處理 `keys` 與 `out` 的公共前綴，超出的條目保持原值。

### 借用與重建

- `as_ref()`：零複製借用過濾器。
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`：從快取區塊中的描述符與指紋切片重建檢視，只校驗佈局與長度。
- `Filter::from_parts` 接收 `Vec`，`Ref::from_parts` 接收切片；前者擁有指紋，後者借用。
- `desc()` 回傳 `Desc`，`fingerprint_li()` 回傳原始指紋陣列。

`Bf8`、`Bf16`、`Bf32`、`Bf64` 是四種指紋寬度的別名。預設用 `Bf8`；需要更低誤報率時用 `Bf16`，約 18 bits/key，誤報率約 0.0015%。

### 槽式探測

SST 的指紋陣列可以存在不連續的 4 KiB 裸槽裡。此時不建構 `Ref`，直接用 `Desc` 探測：

- `Desc::probe::<T>(hash)` 回傳 `Probe { fingerprint, index_li }`，三個下標落在三個連續段內，視窗為 `3 * seg_len`。
- 儲存層用 `index * size_of::<T>()` 換算位元組偏移，再除以 `slot_bytes` 得到槽號與槽內偏移，只載入覆蓋視窗的槽（32K 通常 1 到 2 個，64K 最多 3 個），校驗槽 crc 後讀取三個指紋並 XOR。
- `Desc::fingerprint_len()` 回傳指紋總數，用於校驗槽覆蓋範圍。

按 Bf8 計，32K 鍵的分區 `seg_len` 為 1024，視窗 3 KiB，最多跨 2 個 4 KiB 槽；64K 鍵的分區視窗 6 KiB，恆跨 2 個槽（Bf16 視窗 12 KiB，跨 3 個槽）。

### 中繼資訊

- `len()`：插入的 hash 數量。
- `is_empty()`：是否為空過濾器。
- `bits_per_key()`：每鍵佔用的指紋位數。
- `bytes()`：指紋陣列的位元組數，不含外層頭與校驗和。

## 暴露格式

過濾器不寫頭，也不寫魔數。外層 SST 頁槽負責 kind、分區號、長度與 crc32，因此同一份指紋可以放進 SST 頁、快取或 mmap，不需要再次解碼。

- `Desc`：`seed`、`seg_len`、`seg_count_len`
- `n`：插入的 hash 數量
- 指紋陣列：`seg_count_len + 2 * seg_len` 個元素，寬度為 8、16、32 或 64 位
- 位元組序與完整性：由外層決定，寫入和讀取必須一致

指紋陣列長度由描述符唯一確定。`seg_len` 是不小於 4 的 2 的冪，最大 1048576；`seg_count_len` 是 `seg_len` 的整數倍。

空過濾器 `n` 為 0，指紋陣列為空，仍然可以查詢。

## 建置失敗與損毀

Binary Fuse 建置在極端輸入下可能失敗，回傳 `Error::BuildFailed`，不會 panic。分區建置失敗時，把分區對半拆開重建；仍失敗則該分區不建過濾器，讀路徑直接查資料頁。不回退到 Bloom。

指紋內容損毀無法靠佈局校驗發現。讀取端必須先校驗外層 crc32，再呼叫 `Ref::from_parts`；跳過校驗可能把存在的鍵誤判為不存在。佈局不一致回傳 `Error::InvalidLayout` 或 `Error::LengthMismatch`。

實作依賴 [fearless_simd](https://crates.io/crates/fearless_simd)、[libm](https://crates.io/crates/libm)、[thiserror](https://crates.io/crates/thiserror) 與 [ihash](https://crates.io/crates/ihash)，這些套件都可用於 `no_std`。啟用 `std` 功能時，`FastLocalBloom`、`FastBloom` 與 `Ribbon` 會透過 `fearless_simd` 自動啟用跨平台向量加速；若未啟用，則會回退到標量實作。
