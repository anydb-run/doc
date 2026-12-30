# ihash

AESラウンド関数ベースのクロスプラットフォーム非暗号化ハッシュライブラリ、拡張出力とアドレス指定可能なストリーム暗号をサポート。

6 台の `x86_64` および `aarch64` ホストでの実測において、全長スライスのスループットは参加 16 アルゴリズム中で首位、`HashMap` は品質検査に合格したアルゴリズム中で首位となり、さらに 32 / 64 / 128 / 256 ビットのすべてが失敗ゼロで [smhasher3](https://crates.io/crates/smhasher3) の 20 セットの統計品質検査に合格しています（非暗号用途であり、暗号学的な衝突耐性は保証しません）。

汎用非暗号ハッシュでは、一般的に2種類のエンジニアリング上のトレードオフが生じます。

- ハッシュテーブルの速度のみを追求する実装は、アーキテクチャ間での結果の一致を保証しません。
- ハードウェア命令セットのみを対象とする実装は、WebAssembly や AES 拡張のない環境ではコンパイルできません。

`ihash` は 32 / 64 / 128 / 256 ビットのプレフィックス整合ダイジェスト、任意長のストリーミング鍵ストリーム、8バイトのハッシュテーブル状態を提供します。

`x86_64`、`x86`、`aarch64`、組み込みスカラー T-table バックエンド（[soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)）および純粋 CPU ソフトウェア SIMD（[fearless_simd](https://docs.rs/fearless_simd)）間でビット単位で一致しており、`#![no_std]` と C ABI エクスポートに対応します。

${ ./bench/overview.md }

## 使用

完全なサンプルコードは [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs) を参照してください。実行コマンド：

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

  // シードなしデフォルト API（x86_64、aarch64、純 CPU 間で決定論的かつビット単位一致）
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // 拡張可能出力ハッシュ（XOF）。
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Explicit seed API lives under `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // シーク可能なストリームサイファ（デフォルトのシードなしキーまたはシード付き鍵ストリーム）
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

### コンパイル設定

プロジェクトまたはワークスペースのルートディレクトリにある `.cargo/config.toml` でハードウェア AES および基本 SIMD 機能を有効にすることを推奨：

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

なぜ有効化が必要なのか？

- Rustはデフォルトで最低共通命令ベースラインのみでコンパイルされるため、`+aes`が有効でない場合、ハードウェアAESは実行時の関数ポインタテーブル経由でディスパッチされ、コンパイラはそれを`HashMap`のプローブループや`<= 128 B`短キー呼び出し箇所にインライン化できません。
- 有効化後、`0..=128 B`はクロスcrateでネイティブAES命令として直接インライン化可能です。`std`有効時、`x86_64`は`> 128 B`についても実行時検出により`AVX + AES`、`AVX2 + VAES`または`AVX-512F + VAES`へ自動アップグレードします。
- ハードウェアの普及度：Intel Westmere（2010）、AMD Bulldozer（2011）以降の `x86_64`、および主要なサーバーとデスクトップ/モバイル端の `aarch64` プロセッサはすべてハードウェア AES をネイティブに搭載。
- ハードウェアAESがない環境：`rustflags`を省略すれば自動で内蔵スカラーT-tableフォールバックを使用し、`RISC-V`と`WebAssembly`は追加設定不要です。純CPUソフトウェアベクトルによる高速化が必要な場合は、フィーチャー`cpu`を有効化して`ihash::cpu`を呼び出せます。

## インターフェース

### シードなしデフォルトインターフェース

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`：`Stream::new(data)`、`Stream::from_root(root)`、`root()`、`position()`、`seek(pos)`、`fill(out)`、`xor_keystream(buf)`、`std` 有効時に `std::io::Read` を実装
- `IHasher`：`new()`、`finish_u128()`、`core::hash::Hasher` を実装
- `IBuildHasher`：`new()`、`default()`（`std`下ではスレッドごとにランダムな独立シード、`no_std`下ではシード`0`にフォールバック）
- `HashMap<K, V>`、`HashSet<T>`、`Entry`、`OccupiedEntry`、`VacantEntry`、`HashMapExt`、`HashSetExt`（`std` 有効時は `hashbrown` ベースで提供され、`new()` および `with_capacity(cap)` をサポート）

### 明示的シードモジュール

固定`u64`シードを渡す場合は、`ihash::seed`以下の対応する関数を呼び出します：

- `seed::hash32(data, seed)`、`seed::hash64(data, seed)`、`seed::hash128(data, seed)`、`seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`、`seed::keystream(seed)`（`hash256(&[], seed)` から導出）
- `seed::hasher(seed)`、`seed::build_hasher(seed)`、`seed::hash_map(seed)`、`seed::hash_set(seed)`（後者の 2 つは `std` が必要）

### 純ソフトウェアフォールバックと C インターフェース

- `ihash::cpu`（フィーチャー`cpu`が必要）：ルートモジュールの全関数、`Stream`、`IHasher`、`IBuildHasher`、`HashMap` / `HashSet`（`std`が必要で、ルートモジュールの`HashMapExt` / `HashSetExt`を共用）および`cpu::seed`サブモジュールをミラーし、自由関数、`Stream`、`IHasher`、`IBuildHasher`とシード付きコレクション構築に対して、指定した`fearless_simd::Level`の`*_with_level`、`with_level`および`from_root_with_level`エントリを提供します。
- `ihash::c`（`c` 機能が必要）：ヘッダーファイル [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) と一致する C ABI シンボル（`ihash_hash32`、`ihash_hash64`、`ihash_hash128`、`ihash_hash128_out`、`ihash_hash256`、`ihash_hash_xof`、`ihash_xor_stream` および対応する `*_seed` エントリ）をエクスポートします。`cargo rustc -p ihash --release --features c --crate-type staticlib` を実行して静的ライブラリをビルドできます。

## フィーチャーフラグ

- `std`（デフォルト有効）：`HashMap` / `HashSet`、実行時命令セットディスパッチ、`std::io::Read`およびスレッドごとのランダムハッシュテーブルシードを有効化します。無効化すると`#![no_std]`環境になります。
- `cpu`：`ihash::cpu` の純ソフトウェア AES + SIMD フォールバック実装を有効にします。
- `c`：`ihash::c` の安定した C ABI シンボルをエクスポートします。

## 拡張出力とアドレス指定可能なストリーム

### プレフィックス一致とランダム位置指定

従来のハッシュは固定長整数のみを返すため、より多くの疑似ランダムバイトが必要な場合はソルトを加えて再計算することが多いです。`ihash`は出力を任意長のバイトストリームへ拡張します：

- プレフィックスのビット単位一致：`hash32`、`hash64`、`hash128`、`hash256`はそれぞれ`hash_xof`および`Stream`出力の先頭4、8、16、32バイトとビット単位で一致し、同一入力の複数ビット幅ダイジェストは一度の切り出しで取得でき、再計算は不要です。
- 定数時間位置指定：`Stream::seek(pos)`はブロック番号から任意バイトオフセットのキーストリームを直接計算、またはその場でXOR復号でき、先行バイトの逐次生成は不要です。

### 適用シーン

- 単一ダイジェストからの複数パラメータ群の派生：一度`hash256`を計算または`hash_xof`を読み取り、ブルームフィルタの複数インデックス、重みテーブルまたは初期化ベクトルへ切り分けます。
- シャーディングストリーミング難読化と並行読み取り：複数スレッドが同一の256ビットルートノードで`seek`して各自のオフセットへ移動し、並行に`xor_keystream`を実行します。
- 決定論的負荷テストとコーパス生成：`Stream`でGB級の再現可能な疑似ランダムペイロードをストリーミング生成し、全体ブロックのメモリ事前割り当てを不要にします。

`Stream`は高速な非暗号学ストリーム難読化シーン向けです。暗号学的機密性と耐攻撃保証が必要な場合は、標準暗号スイートを選ぶべきです。

## 選定比較

選定にあたっては、スループットに加えて、出力ビット幅、プラットフォーム間の一貫性、構造体サイズも評価する必要があります。

### 出力ビット幅とストリーム拡張

| アルゴリズム | 出力ビット幅        | 拡張出力 | 出力ストリームランダムアクセス |
| -------- | ------------------- | -------- | -------------- |
| ihash        | 32 / 64 / 128 / 256 | 対応     | 対応                           |
| gxhash       | 32 / 64 / 128       | 非対応   | 非対応                         |
| lanehash     | 64 / 128            | 非対応   | 非対応                         |
| xxh3         | 64 / 128            | 非対応   | 非対応                         |
| foldhash     | 64                  | 非対応   | 非対応                         |
| ahash        | 64                  | 非対応   | 非対応                         |
| fxhash       | 32 / 64             | 非対応   | 非対応                         |

32 / 64ビットはメモリハッシュテーブルとシャーディングの剰余演算に適しています。永続化コンテンツアドレッシング、コンテンツチャンク重複排除または十億規模のオブジェクトキャッシュには128 / 256ビットを推奨します。

`ihash`はコンパイル時定数ジェネリクスで上位半区のラウンド数を切り詰め、短ダイジェスト呼び出しは追加ラウンドのオーバーヘッドがゼロです。

### クロスプラットフォーム一致と実行環境

| アルゴリズム | クロスプラットフォーム一致                   | ハードウェア AES フォールバックなし | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash        | ハードウェア / ソフト実装 / スカラー         | 対応                                | 対応         |
| gxhash       | 同一メジャーバージョンのハードウェア間で一致 | コンパイル失敗                      | 対応         |
| lanehash     | クロスプラットフォーム一致                   | 対応                                | 対応         |
| xxh3         | クロスプラットフォーム一致                   | 対応                                | 対応         |
| foldhash     | 保証なし                                     | 対応                                | 対応         |
| ahash        | 保証なし                                     | 対応                                | 対応         |
| fxhash       | 保証なし                                     | 対応                                | 対応         |

`foldhash`、`ahash`と`fxhash`は単一プロセスのメモリハッシュテーブル向けで、クロスアーキテクチャのダイジェスト一致を保証しません。永続化インデックス検証とクロス端末キャッシュシャーディングにはクロスプラットフォームのビット単位一致が必要です。

### 状態サイズとハッシュテーブルオーバーヘッド

以下は各ライブラリのストリーミングハッシュ器とテーブルシード状態の 64 ビットターゲットにおける構造体サイズである（単位：バイト。`ahash` はソフトウェアフォールバック下でストリーミング状態が 32 バイト、`x86_64` ハードウェア AES を有効にした場合は 48 バイト。`xxh3` がカスタムシード/キーを使用する場合、コンストラクタとストリーミング状態はそれぞれ 216 および 576 バイトに増加）：

| アルゴリズム | ストリーミング状態 | テーブルシード状態 |
| -------- | -------: | ---------: |
| ihash        |                  8 |                  8 |
| gxhash       |                 16 |                 16 |
| lanehash     |                 48 |                 24 |
| xxh3         |                384 |                  0 |
| foldhash     |                 48 |                  8 |
| ahash        |                 32 |                 32 |
| fxhash       |                  8 |                  0 |
| std          |                 72 |                 16 |

`IBuildHasher`と`IHasher`はいずれも8バイトしか占有せず、大量の小テーブルを管理する際のメタデータメモリ使用量が低く、ホットパスでは単一の64ビット汎用レジスタに直接保持できます。

${ ./bench/quality.md }

## 設計原理

`ihash`は[gxhash](https://docs.rs/gxhash)の単一命令AESラウンド関数拡散、[lanehash](https://crates.io/crates/lanehash)のマルチウェイ並列ストライプと[foldhash](https://docs.rs/foldhash)のシングルレジスタ状態フォールディングを統合し、16バイトごとの入力が少なくとも1ラウンドのAES状態変換を経ることを保証します。

コンパイル時に固定メインシードから`SplitMix64`経由で全ラウンド定数と16ウェイ初期キーを生成し、64バイトアラインの読み取り専用定数テーブル`TBL`にパックします。シードなしファストパス向けに、`TBL`は`sv0 = F(fin_li[6])`を事前展開し、事前XORキー`lane_sv0_li[i] = lane_li[i] ^ sv0`を用意することで、呼び出しごとのシード展開を省きます。

以下では、`F(x) = MixColumns(ShiftRows(SubBytes(x)))`で完全なキーなしAESラウンドを表し、`FL(x) = ShiftRows(SubBytes(x))`で列混合を省いた最終ラウンドAESを表します。`+`は2本の64ビットレーンのラップアラウンドベクトル加算`u64x2::wrapping_add`を表し、4列へのブロードキャスト長キーは`lk = [len32; 4]`と記します（`> 2048 B`では上位32ビットを`(len as u32) ^ ((len >> 32) as u32)`にフォールドします）。

### 段階的吸収

| 長さ区分       | 並列レーン数 | 吸収と混合構造                                                                                                                                                                                                                                                                                                                                  |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |            1 | `16 B` 一括ロード、`8..=15 B` 先頭・末尾 8B 二重、`4..=7 B` 先頭・末尾 4B 二重、`1..=3 B` サンプリング `[0, len >> 1, len - 1]`、`0 B` 零ベクトル取得；シードありの場合はまず `sv = F([seed, seed] ^ c)` を展開し、`u = F(F(b ^ sv) ^ lk)` を計算し、さらにフィードフォワード出力 `lo = F(u) + u`                                               |
| `17..=32 B`    |            2 | 2 レーン並列で先頭・末尾 16B を吸収し `a = F(b0 ^ k0)` と `c = F(b1 ^ k1)` を得る、第 0 レーンがまず `lk` を混入し 1 ラウンドの `F` を経て第 1 レーンと結合：`u = F(F(a ^ lk) ^ c)`、フィードフォワード出力 `lo = F(u) + u`                                                                                                                     |
| `33..=64 B`    |            4 | 4 レーン並列で先頭・末尾各 32B（`[ptr, ptr+16, end-32, end-16]`）を吸収し `l_i = F(b_i ^ key_i)` を得る、4 レーン非対称ファイナライザーに入る                                                                                                                                                                                                   |
| `65..=128 B`   |            4 | 初ラウンド 4 レーンで先頭 64B `head[0..4]` を吸収、次ラウンド第 `i` レーンが対称スロット `tail[i ^ 2] + head[i ^ 2]`（`tail = end - 64`）を入力として 1 ラウンド `F` を吸収、追加 AES ラウンドゼロでスパースキーと重複バイト差分の打ち消しを解消                                                                                                |
| `129..=512 B`  |            4 | `129..=192 B` は 3 ストライプ高速パス；残りは 64B ストライプで正順と半幅スロット交換 `i ^ 2` を交互に吸収、末尾処理 `end - 128` と `end - 64` を行いその後結合                                                                                                                                                                                  |
| `513..=2048 B` |            8 | 128B 歩幅、64B 交互半グループ吸収、末尾は `end - 128` で 32B スロット交換 `i ^ 2`、`p_i = F(A_i) ^ A_{i+4}`（`A_i` は各レーンの吸収後状態）で 4 レーンに結合                                                                                                                                                                                    |
| `> 2048 B`     |           16 | 256B ストライプでグループ間（`lo`/`hi` 半グループ交換）と正順吸収を交互に行い、常にアドレス増加順に読み込み；`x86` / `x86_64` では `> 32 KiB` の場合に 768..1152 B 先読みで L1 キャッシュをプリアフェッチ；末尾 `end - 256` でグループ交換吸収後 2 段フォールディング（`m_i = F(A_i) ^ A_{i+8}`、さらに `p_i = F(m_i) ^ m_{i+4}`）で 4 レーンに |

### 非対称終端と上位派生

4ウェイ状態`[l0, l1, l2, l3]`は非対称ターミネーターに入り、同型列の線形消去と切り詰めディスティンギュイッシャーを排除します：

1. レーン0は列混合なしの最終ラウンドを実行しレーン2とXORします：`q0 = FL(l0 ^ lk) ^ l2`（`aarch64`は単一命令`aese`で`aesmc`を省略、`x86`は単一命令`aesenclast`）。
2. レーン1は1ラウンドの`F`を経た後、レーン3と64ビットベクトル加算を行い、さらにバイト単位で高低半区をインターリーブします：`q1 = zip_u8(F(l1) + l3)`、列アライメントとXOR相殺を打散します。
3. 両支をマージし、算術Davies-Meyerフィードフォワードを経て下位128ビットを出力します：`s = F(q0) ^ q1`、`u = F(s)`、`lo = F(u) + u`。

256ビット上位半区`hi`はコンパイル時定数ジェネリクス`const HI: bool`で必要時に有効化されます（`hash32` / `hash64` / `hash128`はコンパイル時ゼロコストで切り詰め）。`lo`、混合状態`mix`（4ウェイ終端は`q1`、`0..=16 B`は`sv`、`17..=32 B`は第1ウェイ出力`c`）、長さキー`lk`と終端定数から3ラウンド連鎖AESで派生します：`hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`。

### 拡張出力とストリーム暗号

`hash_xof`と`Stream`は`hash256`出力の32バイトをルートノード`root`とします：

- オフセット`0..32`は`root`の対応するスライスを直接コピーまたはXORし、これにより`hash32` / `hash64` / `hash128` / `hash256`とのビット単位プレフィックス一致を保証します。
- 第 32 バイト以降は 16 バイトブロックごとに 3 ラウンドの簡略化 AES-CTR を実行します：ブロック番号 `blk = (pos - 32) / 16` でカウンタ `(blk, blk.wrapping_mul(M_CTR))` を構築し、`root` とストリーム定数から 3 組のラウンド鍵 `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`、`rk1 = root[16..32] ^ STREAM_FIN`、`rk2 = root[0..16] ^ STREAM_KEY` を導出します。2 ラウンドの `F` と 1 ラウンドの `FL` を経た後、最後に `rk0` と XOR して出力します。
- ハードウェアパスは 8 ウェイ 128 ビット（`aarch64` NEON / `x86_64` AES-NI）、4 ウェイ 128 ビット（32 ビット `x86`）、または 4 ウェイのワイドベクタ（`VAES256` は毎回 8 ブロック、`VAES512` は毎回 16 ブロック）で並列計算し、任意のオフセットへのジャンプを直接サポートします。

### ハードウェア適応とソフトウェアフォールバック

- 双意味AES融合：コンパイル時に`AesMode`で`PreXor`（`aarch64`ネイティブ`aese + aesmc`のマクロ融合とスカラーT-table）と`PostXor`（`x86` / `x86_64`ネイティブ`aesenc` / `aesenclast`）のXOR融合順序を区別し、ホットループに追加のXOR命令を導入しません。
- 静的インラインと実行時ディスパッチ：`std`下では必要に応じて`AVX-512F + VAES`、`AVX2 + VAES`、`AVX + AES`、`SSE2 + AES`、`ARMv8 AES + NEON`またはスカラーT-tableへディスパッチします。`x86` / `x86_64`でコンパイル時に`+aes,+sse2`を有効にすると、`0..=128 B`は直接インライン化され、`> 128 B`も実行時検出によりより広いバックエンドへ自動アップグレードされます。
- 純粋ソフトウェア SIMD（[ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)）：`<= 128 B` は 64 バイトアライメントの 4×1 KiB スカラー T-table（[soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)）を使用。`129..=2048 B` は 4 / 8 ウェイストライプ分割を使用。`> 2048 B` はバッチごとに 32 組のダブルストライプで 4 組の 64B 状態スライスをインプレースローテーションし 16 ウェーステートを推進してレジスタオーバーフローを解消。`>= 64 B` のストリーミング出力は 4 ブロック並列 3 ラウンド SIMD CTR を使用。[fearless_simd](https://docs.rs/fearless_simd) によるプラットフォーム条件付きコンパイルゼロのディスパッチで、ワイドバイトテーブルルックアップバックエンド（NEON `TBL4`、AVX-512、WASM）はフルテーブル S-box を使用し、AVX2 / SSE4.2 は `GF((2^4)^2)` 複合体の階層テーブルルックアップを使用。ハードウェアのバイトシャッフルがない場合は自動的にスカラー T-table にフォールバックし、結果はビット単位で一致します。

### ハッシュテーブル状態とシード分離

`IHasher`はストリーミング状態を単一の8バイト`u64`に圧縮します：固定長整数と`0..=64 B`スライス書き込みは64×64->128ビットフォールディング乗算のファストパスを使用し、`> 64 B`スライス書き込みはメインAES 64ビットパスへフォールバックします（128ビット出力`finish_u128`は状態に対してもう一度フォールディング乗算を行い上位64ビットを生成します）。

`std` 有効時、`IBuildHasher::default()` はスレッドローカルの `RandomState` で初期化されたシードスロットからロックフリーの黄金比ステップを実行し、折り畳みによって各テーブル固有のシードを派生します。8 バイトの状態サイズを維持したままキー間／テーブル間のハッシュフラッドに耐性を持たせます（対照テストは [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs) 参照）。

${ ./bench/detail.md }
