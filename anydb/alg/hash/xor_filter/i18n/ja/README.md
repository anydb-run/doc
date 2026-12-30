# xor_filter

静的な Binary Fuse フィルター。LSM の SST パーティションフィルタリングレイヤー向け。

書き込み時にキーを `u64` にハッシュ化してテーブルを構築；読み込みは「確実に存在しない」か「存在する可能性がある」のいずれかを返し、偽陰性は生じない。8 ビットフィンガープリントは 100 万キーで約 9 bits/key、誤陽性率約 0.4%、クエリごとにメモリアクセス 3 回。

`std` に依存せず、`alloc` のみを使用。フィルターは自己記述型ではなく、ディスクリプタ・キー数・フィンガープリント配列が全ての内容であり、マジックナンバー・ヘッダー・バイト順序・チェックサムは外層の SST ページスロットが担当する。読み込み側はキャッシュブロック内のフィンガープリントを直接借用でき、フィルター全体をデコードする必要はない。

## 性能

100 万キー、10 万回クエリ、Apple M2 Max、release ビルド。速度表はスループットで表し、単位は毎秒百万オペレーション、大きいほど良い；メモリ表は小さいほど良い。プレハッシュ経路は上層が既に算出済みの `u64` を受け取り、ihash key 経路は生キーからハッシュを開始する。

<!-- BENCH:BEGIN -->

![性能比較](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| 実装 | 構築 M keys/s | ヒット M query/s | ミス M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（プレハッシュ） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（キャッシュビュー） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| 実装 | bits/key | 誤陽性率 | メモリ |
| --- | ---: | ---: | ---: |
| xor_filter（プレハッシュ） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### クロスプラットフォームにおけるベクトル高速化の比較

`cargo +nightly bench -p xor_filter --bench simd` を使用して Apple M2 Max で実測（262144 キー、10 万回クエリ、すべてのベクトルパスとスカラーパスの結果は完全に一致）：

- `FastLocalBloom` ヒット：スカラー 197.35 M query/s、ベクトル 368.69 M query/s、バッチ 405.07 M query/s
- `FastLocalBloom` ミス：スカラー 72.76 M query/s、ベクトル 379.43 M query/s、バッチ 429.46 M query/s
- `Ribbon` 7 ビットヒット：スカラー 22.09 M query/s、ベクトル 93.79 M query/s、バッチ 110.89 M query/s
- `Ribbon` 7 ビットミス：スカラー 22.57 M query/s、ベクトル 93.92 M query/s、バッチ 112.53 M query/s
- `Ribbon` 8 ビットヒット：スカラー 26.56 M query/s、ベクトル 175.78 M query/s、バッチ 247.82 M query/s
- `Ribbon` 8 ビットミス：スカラー 26.70 M query/s、ベクトル 175.50 M query/s、バッチ 253.93 M query/s
- `Bf8` バッチプローブ：ヒット 1046.87 M query/s、ミス 982.24 M query/s

「プレハッシュ」は入力が既に `ihash::hash64` の `u64` であることを示し、フィルターは seed によるビット回転を 1 回行うだけで、完全なハッシュを計算しない。`xorf`・`xorfilter-rs` と比較するときはこの行を参照；3 者ともフィルター本体のみを測定。「ihash key」は各キーのハッシュコストを含み、生キーバイトからフィルターに入るまでのエンドツーエンド所要時間を表す。

クエリ経路では各キーごとにフィンガープリント読み取り 3 回、XOR 3 回、比較 1 回の固定処理で、分岐なし。4 路バッチクエリは 12 回の読み取りをインターリーブし、小さいパーティションが L1 に収まる場合、逐次クエリより約 10% 高速。

構築時にフィンガープリント配列はゼロ初期化し、未割り当てスロットは 0 のまま保持することで、配列全体の fill を 1 回省ける。構築失敗時のリトライは最大 1000 回；各回でリセットするのはカウント配列・スロット占有フラグ・フィンガープリント配列のみで、再アロケーションは行わない。

パーティション構築時、4K キーで約 11 bits/key、32K キーで約 9.75 bits/key、64K キーで約 9.5 bits/key、1M キーで約 9.0 bits/key；4K から 64K のクエリスループットはほぼ不変。連続配置では 64K キーまで可能；4 KiB スロット単位で格納する場合は 32K キー、3 KiB 探索ウィンドウは最大 2 スロットに跨ぎ、64K は常に 2 スロットに跨ぐ。

比較対象は [xorf 0.13](https://crates.io/crates/xorf) と [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs)。`Xorfilter` 0.2.2 と `xorfilter-rs` は同じライブラリ名を使用し、`fusefilter` 0.1.0 は現在の nightly でコンパイル不可のため、両者は自動ベンチマークの対象外。

`./bench.sh` は Criterion を実行し、`target/criterion` を読み込み、SVG を生成して上記のテーブルと画像を置き換える。アップロード失敗時は `i18n/zh/bench.svg` ローカルファイルを保持する。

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

同一キーは書き込みとクエリで必ず同一のハッシュ関数を使用すること。キーインターフェースは `ihash::hash64` を固定。上層でこのハッシュを既に計算済みの場合は、プレハッシュインターフェースを再利用して 2 回目のハッシュ計算を避ける。

## インターフェース

### 構築

- `Bf8::from_keys(&keys)`：生キーを受け取り、内部で `ihash::hash64` によりハッシュ化・ソート・重複排除を行う。
- `Bf8::try_from_hashes(&hash_li)`：順序自由なハッシュを受け取り、内部でソート・重複排除を行う。上層でハッシュを既に算出済みのシナリオ向け。
- `Bf8::from_sorted_hashes(&hashes)`：厳密に昇順であることを要求し、ソートとコピーを省略。SST 構築段階で既に順序付け済みのハッシュ向け。
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`：呼び出し側が保持するディスクリプタとフィンガープリントから owned フィルターを再構築。呼び出し側は事前に外層の crc32 と長さを検証すること。
- `Scratch::with_capacity(key_n)` で再利用可能なスクラッチを予約。`from_keys_with`・`try_from_hashes_with`・`from_sorted_hashes_with` は同一スクラッチを再利用し、各パーティションでの peeling 配列の繰り返しアロケーションを回避。スクラッチはシリアライズ対象外。純構築配列は約 26 B/key、ハッシュバッファ込みで約 34 B/key。
- `FastLocalBloomBuilder::with_key_count(key_cnt)`（または `with_key_count_and_bits`）：ストリーミング単一パス構築向けの 64 バイトアライメントのブロック式ブルームフィルタービルダー；`push_hash` を呼び出すと直接ビットを設定し完全なハッシュ配列をキャッシュしない、`finish()` は空入力時に `None` を返す、`byte_len_for_keys` で割り当てバイト数を事前に見積もることが可能。

### クエリ

- `contains(hash)`：ハッシュ済みの `u64` をクエリ。再ハッシュしない。
- `contains_key(key)`：生キーをクエリ。内部で `ihash::hash64` によりハッシュ化。
- `contains_keys(keys, out)`：生キーのバッチクエリ。各キーは 1 回のみハッシュ化し、4 路インターリーブ。
- `contains_batch(hashes, out)`：プレハッシュ値のバッチクエリ。結果を `out` に書き込み。
- `contains_batch_vec(hashes)`：プレハッシュ値のバッチクエリ。新規アロケートした `Vec<bool>` を返す。

バッチインターフェースは `keys` と `out` の共通プレフィックスのみ処理し、超過エントリは元の値を保持。

### 借用と再構築

- `as_ref()`：ゼロコピーでフィルターを借用。
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`：キャッシュブロック内のディスクリプタとフィンガープリントスライスからビューを再構築。レイアウトと長さのみ検証。
- `Filter::from_parts` は `Vec` を受け取り、`Ref::from_parts` はスライスを接受；前者はフィンガープリントを所有し、後者は借用する。
- `desc()` は `Desc` を返し、`fingerprint_li()` は生フィンガープリント配列を返す。

`Bf8`・`Bf16`・`Bf32`・`Bf64` は 4 種のフィンガープリント幅の別名。デフォルトは `Bf8`；より低い誤陽性率が求められる場合は `Bf16`（約 18 bits/key、誤陽性率約 0.0015%）。

### スロット型プロービング

SST のフィンガープリント配列は、不連続な 4 KiB 生スロットに格納できる。この場合は `Ref` を構築せず、`Desc` で直接プロービングを行う：

- `Desc::probe::<T>(hash)` は `Probe { fingerprint, index_li }` を返し、3 つのインデックスは 3 つの連続セグメント内に落ちる。ウィンドウは `3 * seg_len`。
- ストレージレイヤーは `index * size_of::<T>()` でバイトオフセットを算出し、`slot_bytes` で割ることでスロット番号とスロット内オフセットを取得。ウィンドウをカバーするスロットのみをロード（32K は通常 1〜2 個、64K は最大 3 個）、スロット crc を検証してから 3 つのフィンガープリントを読み込み XOR。
- `Desc::fingerprint_len()` はフィンガープリント総数を返し、スロットカバー範囲の検証に使用。

Bf8 で計算すると、32K キーのパーティションの `seg_len` は 1024、ウィンドウ 3 KiB、最大 2 つの 4 KiB スロットに跨ぐ；64K キーのパーティションはウィンドウ 6 KiB、常に 2 スロットに跨ぐ（Bf16 はウィンドウ 12 KiB、3 スロットに跨ぐ）。

### メタ情報

- `len()`：挿入したハッシュ数。
- `is_empty()`：空フィルターかどうか。
- `bits_per_key()`：キーごとのフィンガープリントビット数。
- `bytes()`：フィンガープリント配列のバイト数。外層ヘッダーとチェックサムは含まない。

## 公開形式

フィルターはヘッダーもマジックナンバーも書き込まない。kind・パーティション番号・長さ・crc32 は外層の SST ページスロットが担当するため、同一のフィンガープリントを SST ページ・キャッシュ・mmap のいずれに収めても再デコードは不要。

- `Desc`：`seed`、`seg_len`、`seg_count_len`
- `n`：挿入したハッシュ数
- フィンガープリント配列：`seg_count_len + 2 * seg_len` 要素、幅は 8・16・32・64 ビット
- バイト順序と完全性：外層が決定し、書き込みと読み込みで一致させること

フィンガープリント配列の長さはディスクリプタで一意に決定される。`seg_len` は 4 以上の 2 の累乗で、最大 1048576；`seg_count_len` は `seg_len` の整数倍。

空フィルターは `n` が 0、フィンガープリント配列が空だが、クエリは実行可能。

## 構築失敗と破損

Binary Fuse の構築は極端な入力下で失敗し得るが、`Error::BuildFailed` を返し、panic はしない。パーティション構築失敗時はパーティションを半分に分割して再構築；それでも失敗した場合はそのパーティションにはフィルターを構築せず、読み込み経路は直接データページを参照する。Bloom にフォールバックしない。

フィンガープリント内容の破損はレイアウト検証では検出できない。読み込み側は必ず外層 crc32 を先に検証してから `Ref::from_parts` を呼び出すこと；検証をスキップすると存在するキーが存在しないと誤判定する可能性がある。レイアウト不一致時は `Error::InvalidLayout` または `Error::LengthMismatch` を返す。

実装は [fearless_simd](https://crates.io/crates/fearless_simd)、[libm](https://crates.io/crates/libm)、[thiserror](https://crates.io/crates/thiserror)、[ihash](https://crates.io/crates/ihash) に依存しており、いずれも `no_std` で使用可能。`std` 機能を有効にすると、`FastLocalBloom`、`FastBloom`、`Ribbon` は `fearless_simd` を通じてクロスプラットフォームのベクトル高速化が自動的に有効になり、無効時はスカラー実装にフォールバックする。
