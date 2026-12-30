# ihash

基於 AES 輪函數的跨平台非加密雜湊庫，支援擴展輸出與可尋址串流密碼。

在 6 台 `x86_64` 與 `aarch64` 主機實測中，全長度切片吞吐量位居 16 個參測演算法首位、`HashMap` 在通過品質檢驗的演算法中位居首位，且 32 / 64 / 128 / 256 位全部零失敗通過 [smhasher3](https://crates.io/crates/smhasher3) 20 套統計品質檢驗（非密碼學用途，不提供密碼學抗碰撞保證）。

通用非加密雜湊常面臨兩類工程取捨：

- 只追求雜湊表速度的實現，不保證跨架構結果一致。
- 僅面向硬體指令集的實現，無法在 WebAssembly 或無 AES 擴展環境下編譯。

`ihash` 提供 32 / 64 / 128 / 256 位元前綴一致摘要、任意長度串流金鑰流與 8 位元組雜湊表狀態。

在 `x86_64`、`x86`、`aarch64`、內建標量 T-table 後備（[soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)）與純 CPU 軟體向量（[fearless_simd](https://docs.rs/fearless_simd)）之間的輸出逐位相等，支援 `#![no_std]` 與 C ABI 匯出。

${ ./bench/overview.md }

## 使用

完整範例程式碼請見 [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs)，執行命令：

```bash
cargo run -p ihash --example basic --all-features
```

```rust
use std::hash::Hasher;

#[cfg(feature = "cpu")]
use ihash::cpu;
use ihash::{
  HashMap, HashMapExt, HashSet, HashSetExt, IHasher, Stream, hash_xof, hash32, hash64, hash128,
  hash256, seed,
};

fn main() {
  let msg = b"Hello World";

  // Seedless default API (deterministic & bit-exact across x86_64, aarch64, and pure CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // 可擴展輸出雜湊（XOF）。
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // 顯式種子 API 位於 `ihash::seed` 之下。
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Seekable stream cipher (default unseeded key or seeded keystream).
  let mut buf_li = *b"fast non-cryptographic stream cipher";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("stream  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Stateful Hasher and standard-style HashMap / HashSet.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hasher  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "map/set = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Optional pure-CPU SIMD fallback (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### 編譯配置

建議在專案或工作區根目錄的 `.cargo/config.toml` 中開啟硬體 AES 與基礎 SIMD 特性：

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

為什麼需要開啟？

- Rust 預設僅按最低公共指令基線編譯，未開啟 `+aes` 時硬體 AES 需經運行期函數指標表分派，編譯器無法將其內聯進 `HashMap` 探測迴圈與 `<= 128 B` 短鍵調用點。
- 開啟後 `0..=128 B` 可跨 crate 直接內聯為原生 AES 指令；啟用 `std` 時 `x86_64` 對 `> 128 B` 仍按運行期探測自動升級至 `AVX + AES`、`AVX2 + VAES` 或 `AVX-512F + VAES`。
- 硬體普及度：Intel Westmere（2010）、AMD Bulldozer（2011）及之後 `x86_64`，以及主流伺服器與桌面/行動端 `aarch64` 處理器均原生配備硬體 AES。
- 無硬體 AES 環境：省略 `rustflags` 即可自動走內建標量 T-table 後備，`RISC-V` 與 `WebAssembly` 無需額外設定；如需純 CPU 軟體向量加速，可啟用特性 `cpu` 並調用 `ihash::cpu`。

## 介面

### 無種子預設介面

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`：`Stream::new(data)`、`Stream::from_root(root)`、`root()`、`position()`、`seek(pos)`、`fill(out)`、`xor_keystream(buf)`，啟用 `std` 時實現 `std::io::Read`
- `IHasher`：`new()`、`finish_u128()`，實作 `core::hash::Hasher`
- `IBuildHasher`：`new()`、`default()`（`std` 下為每執行緒隨機獨立種子，`no_std` 下回退種子 `0`）
- `HashMap<K, V>`、`HashSet<T>`、`Entry`、`OccupiedEntry`、`VacantEntry`、`HashMapExt`、`HashSetExt`（啟用 `std` 時基於 `hashbrown` 提供，支援 `new()` 與 `with_capacity(cap)`）

### 顯式種子模組

傳入固定 `u64` 種子時調用 `ihash::seed` 下的對應函數：

- `seed::hash32(data, seed)`、`seed::hash64(data, seed)`、`seed::hash128(data, seed)`、`seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`、`seed::keystream(seed)`（由 `hash256(&[], seed)` 派生）
- `seed::hasher(seed)`、`seed::build_hasher(seed)`、`seed::hash_map(seed)`、`seed::hash_set(seed)`（後二者需 `std`）

### 純軟體後備與 C 介面

- `ihash::cpu`（需特性 `cpu`）：鏡像根模組全部函數、`Stream`、`IHasher`、`IBuildHasher`、`HashMap` / `HashSet`（需 `std`，共用根模組 `HashMapExt` / `HashSetExt`）與 `cpu::seed` 子模組，並為自由函數、`Stream`、`IHasher`、`IBuildHasher` 與帶種子集合建構提供指定 `fearless_simd::Level` 的 `*_with_level`、`with_level` 與 `from_root_with_level` 入口。
- `ihash::c`（需特性 `c`）：匯出與標頭檔案 [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) 一致的 C ABI 符號（`ihash_hash32`、`ihash_hash64`、`ihash_hash128`、`ihash_hash128_out`、`ihash_hash256`、`ihash_hash_xof`、`ihash_xor_stream` 及對應 `*_seed` 入口），可執行 `cargo rustc -p ihash --release --features c --crate-type staticlib` 建構靜態函式庫。

## 特性開關

- `std`（預設開啟）：啟用 `HashMap` / `HashSet`、運行期指令集分派、`std::io::Read` 與每執行緒隨機雜湊表種子。關閉後處於 `#![no_std]` 環境。
- `cpu`：啟用 `ihash::cpu` 純軟體 AES + SIMD 備援實現。
- `c`：匯出 `ihash::c` 穩定 C ABI 符號。

## 擴展輸出與可定址串流

### 前綴一致與隨機定位

傳統雜湊只返回固定長度整數，需要更多偽隨機位元組時往往要加鹽重算。`ihash` 將輸出擴展為任意長度位元組流：

- 前綴逐位相等：`hash32`、`hash64`、`hash128`、`hash256` 分別與 `hash_xof` 及 `Stream` 輸出的前 4、8、16、32 位元組逐位相等，同一輸入的多位寬摘要可一次截取、無需重算。
- 常數時間定位：`Stream::seek(pos)` 直接按塊號計算任意位元組偏移的密鑰流或就地異或解密，無需順序生成前置位元組。

### 適用情境

- 單摘要派生多組參數：一次計算 `hash256` 或讀取 `hash_xof`，切分出布隆過濾器多組索引、權重表或初始化向量。
- 分片串流混淆與並行讀取：多執行緒持同一 256 位根節點 `seek` 至各自偏移並行執行 `xor_keystream`。
- 確定性壓測與語料生成：透過 `Stream` 串流生成 GB 級可重現偽隨機載荷，免去整塊記憶體預分配。

`Stream` 面向高速非密碼學串流混淆情境；需要密碼學機密性與抗攻擊保證時應選用標準密碼學套件。

## 選型對比

選型除吞吐量外，還需評估輸出位元寬度、跨端一致性與結構體體積。

### 輸出位寬與串流式擴展

| 演算法   | 輸出位寬            | 擴充輸出 | 輸出串流隨機定位 |
| -------- | ------------------- | -------- | -------------- |
| ihash    | 32 / 64 / 128 / 256 | 支援     | 支援             |
| gxhash   | 32 / 64 / 128       | 不支援   | 不支援           |
| lanehash | 64 / 128            | 不支援   | 不支援           |
| xxh3     | 64 / 128            | 不支援   | 不支援           |
| foldhash | 64                  | 不支援   | 不支援           |
| ahash    | 64                  | 不支援   | 不支援           |
| fxhash   | 32 / 64             | 不支援   | 不支援           |

32 / 64 位適合記憶體雜湊表與分片取模；持久化內容尋址、內容分塊去重或十億級物件快取建議選用 128 / 256 位。

`ihash` 透過編譯期常數泛型裁減高半區輪次，短摘要調用零額外輪次開銷。

### 跨平台一致與執行環境

| 演算法   | 跨平台一致           | 無硬體 AES 備援 | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash    | 硬體 / 軟實作 / 純量 | 支援            | 支援         |
| gxhash   | 同主版本硬體間一致   | 編譯失敗        | 支援         |
| lanehash | 跨平台一致           | 支援            | 支援         |
| xxh3     | 跨平台一致           | 支援            | 支援         |
| foldhash | 不保證               | 支援            | 支援         |
| ahash    | 不保證               | 支援            | 支援         |
| fxhash   | 不保證               | 支援            | 支援         |

`foldhash`、`ahash` 與 `fxhash` 面向單程序記憶體雜湊表，不保證跨架構摘要相等；持久化索引校驗與跨端快取分片需跨平台逐位一致。

### 狀態體積與雜湊表開銷

以下為各庫串流雜湊器與表種子狀態在 64 位目標下的結構體大小（單位：位元組；`ahash` 軟回退下串流狀態為 32 位元組，啟用 `x86_64` 硬體 AES 時為 48 位元組；`xxh3` 自訂種子/金鑰時建構器與串流狀態分別升至 216 與 576 位元組）：

| 演算法   | 串流狀態 | 表種子狀態 |
| -------- | -------: | ---------: |
| ihash    |        8 |          8 |
| gxhash   |       16 |         16 |
| lanehash |       48 |         24 |
| xxh3     |      384 |          0 |
| foldhash |       48 |          8 |
| ahash    |       32 |         32 |
| fxhash   |        8 |          0 |
| std      |       72 |         16 |

`IBuildHasher` 與 `IHasher` 均只佔 8 位元組，維護海量小表中繼資料記憶體佔用更低，且熱路徑可直接保留在單個 64 位通用暫存器中。

${ ./bench/quality.md }

## 設計原理

`ihash` 綜合 [gxhash](https://docs.rs/gxhash) 的單指令 AES 輪函數擴散、[lanehash](https://crates.io/crates/lanehash) 的多路並行條帶與 [foldhash](https://docs.rs/foldhash) 的單暫存器狀態摺疊，確保每 16 位元組輸入至少經歷一輪 AES 狀態變換。

編譯期由固定主種子經 `SplitMix64` 生成全部輪常數與 16 路初始密鑰並打包於 64 位元組對齊的唯讀常數表 `TBL`；針對無種子快路徑，`TBL` 預展開 `sv0 = F(fin_li[6])` 與預異或密鑰 `lane_sv0_li[i] = lane_li[i] ^ sv0`，省去每次調用的種子展開。

下文以 `F(x) = MixColumns(ShiftRows(SubBytes(x)))` 表示完整無密鑰 AES 輪，`FL(x) = ShiftRows(SubBytes(x))` 表示省去欄混合的末輪 AES，以 `+` 表示兩條 64 位通道的回繞向量加法 `u64x2::wrapping_add`，四欄廣播長度鍵記作 `lk = [len32; 4]`（`> 2048 B` 時將高 32 位摺疊為 `(len as u32) ^ ((len >> 32) as u32)`）。

### 分級吸收

| 長度分級       | 並行路數 | 吸收與混合結構                                                                                                                                                                                                                                  |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |        1 | `16 B` 整塊載入、`8..=15 B` 首尾雙 8B、`4..=7 B` 首尾雙 4B、`1..=3 B` 取樣 `[0, len >> 1, len - 1]`、`0 B` 取零向量；有種子先展開 `sv = F([seed, seed] ^ c)`，算 `u = F(F(b ^ sv) ^ lk)`，再經前饋輸出 `lo = F(u) + u`                          |
| `17..=32 B`    |        2 | 兩路並行吸收首尾 16B 得 `a = F(b0 ^ k0)` 與 `c = F(b1 ^ k1)`，第 0 路先混入 `lk` 經一輪 `F` 後與第 1 路合併：`u = F(F(a ^ lk) ^ c)`，前饋輸出 `lo = F(u) + u`                                                                                   |
| `33..=64 B`    |        4 | 四路並行吸收首尾各 32B（`[ptr, ptr+16, end-32, end-16]`）得 `l_i = F(b_i ^ key_i)`，進入 4 路非對稱終結器                                                                                                                                       |
| `65..=128 B`   |        4 | 首輪四路吸收前 64B `head[0..4]`，次輪第 `i` 路以對稱槽位 `tail[i ^ 2] + head[i ^ 2]`（`tail = end - 64`）為輸入吸收一輪 `F`，零額外 AES 輪消除稀疏鍵與重疊位元組差分對消                                                                        |
| `129..=512 B`  |        4 | `129..=192 B` 走 3 條帶快路徑；其餘按 64B 條帶交替正序與半寬換槽 `i ^ 2` 吸收，尾段處理 `end - 128` 與 `end - 64` 後歸併                                                                                                                        |
| `513..=2048 B` |        8 | 以 128B 為步長、64B 交替半組吸收，尾段在 `end - 128` 做 32B 換槽 `i ^ 2`，按 `p_i = F(A_i) ^ A_{i+4}`（`A_i` 為各路吸收後狀態）歸併至 4 路                                                                                                      |
| `> 2048 B`     |       16 | 按 256B 條帶交替跨組（`lo`/`hi` 互換半組）與正序吸收且始終按位址遞增順序讀取；`x86` / `x86_64` 在 `> 32 KiB` 提前 768..1152 B 預取 L1 快取；尾段 `end - 256` 換組吸收後兩級摺疊（`m_i = F(A_i) ^ A_{i+8}`，再 `p_i = F(m_i) ^ m_{i+4}`）至 4 路 |

### 非對稱終結與高位派生

4 路狀態 `[l0, l1, l2, l3]` 進入非對稱終結器消除同構欄線性消元與截斷區分器：

1. 通道 0 執行無欄混合末輪並與通道 2 異或：`q0 = FL(l0 ^ lk) ^ l2`（`aarch64` 單條 `aese` 省去 `aesmc`，`x86` 單條 `aesenclast`）。
2. 通道 1 經一輪 `F` 後與通道 3 做 64 位向量加法再按位元組交織高低半區：`q1 = zip_u8(F(l1) + l3)`，打散欄對齊與異或對消。
3. 合併雙支並經算術 Davies-Meyer 前饋輸出低 128 位：`s = F(q0) ^ q1`、`u = F(s)`、`lo = F(u) + u`。

256 位高半區 `hi` 由編譯期常數泛型 `const HI: bool` 按需開啟（`hash32` / `hash64` / `hash128` 編譯期零開銷裁減），由 `lo`、混合狀態 `mix`（4 路終結取 `q1`，`0..=16 B` 取 `sv`，`17..=32 B` 取第 1 路輸出 `c`）、長度鍵 `lk` 與終結常數經 3 輪串聯 AES 派生：`hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`。

### 擴展輸出與串流密碼

`hash_xof` 與 `Stream` 以 `hash256` 輸出的 32 位元組作為根節點 `root`：

- 偏移 `0..32` 直接複製或異或 `root` 對應切片，從而保證與 `hash32` / `hash64` / `hash128` / `hash256` 逐位前綴一致。
- 第 32 位元組起按 16 位元組區塊執行 3 輪簡化 AES-CTR：區塊號 `blk = (pos - 32) / 16` 建構計數器 `(blk, blk.wrapping_mul(M_CTR))`，由 `root` 與串流常數衍生 3 組輪金鑰 `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`、`rk1 = root[16..32] ^ STREAM_FIN`、`rk2 = root[0..16] ^ STREAM_KEY`，經 2 輪 `F` 與 1 輪 `FL` 後最終互斥或 `rk0` 輸出。
- 硬體路徑按 8 路 128 位元（`aarch64` NEON / `x86_64` AES-NI）、4 路 128 位元（32 位元 `x86`）或 4 路寬向量（`VAES256` 每次 8 區塊、`VAES512` 每次 16 區塊）並行計算，直接支援任意偏移跳轉。

### 硬體適配與軟體後備

- 雙語義 AES 融合：編譯期透過 `AesMode` 區分 `PreXor`（`aarch64` 原生 `aese + aesmc` 巨集融合與標量 T-table）與 `PostXor`（`x86` / `x86_64` 原生 `aesenc` / `aesenclast`）異或融合順序，熱迴圈不引入額外異或指令。
- 靜態內聯與運行期分派：`std` 下按需分派至 `AVX-512F + VAES`、`AVX2 + VAES`、`AVX + AES`、`SSE2 + AES`、`ARMv8 AES + NEON` 或標量 T-table；`x86` / `x86_64` 編譯期開啟 `+aes,+sse2` 時，`0..=128 B` 直接內聯，`> 128 B` 仍按運行期探測自動升級至更寬後端。
- 純軟體向量（[ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)）：`<= 128 B` 走 64 位元組對齊的 4×1 KiB 標量 T-table（[soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)）；`129..=2048 B` 走 4 / 8 路條帶分塊；`> 2048 B` 按每批 32 組雙條帶對 4 組 64B 狀態切片就地輪換推進 16 路狀態，以消除暫存器溢出；`>= 64 B` 串流輸出走 4 區塊並行 3 輪 SIMD CTR；基於 [fearless_simd](https://docs.rs/fearless_simd) 進行零平台條件編譯分發，寬位元組查表後端（NEON `TBL4`、AVX-512、WASM）走全表 S-box，AVX2 / SSE4.2 走 `GF((2^4)^2)` 複合域塔式查表，無硬體位元組洗牌時自動回退標量 T-table，結果逐位一致。

### 雜湊表狀態與種子隔離

`IHasher` 將串流狀態壓縮為單個 8 位元組 `u64`：定長整數與 `0..=64 B` 切片寫入走 64×64->128 位摺疊乘法快路徑，`> 64 B` 切片寫入回退至主 AES 64 位路徑（128 位輸出 `finish_u128` 對狀態再做一次摺疊乘法生成高 64 位）。

啟用 `std` 時，`IBuildHasher::default()` 從執行緒本機 `RandomState` 初始化的種子槽位執行無鎖黃金比例步进並摺疊衍生出每張表格的獨立種子，在維持 8 位元組狀態體積的同時抵禦跨鍵／跨表的雜湊洪水（對照測試請見 [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)）。

${ ./bench/detail.md }
