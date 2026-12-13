# anydb_valkey_lua

AnyDB Valkey(Redis) は Lua 5.1 スクリプトおよび Valkey 9 Function ランタイムに互換性を持ち、協調型スタックレス/レジスタ非同期仮想マシンによりストレージコマンドを駆動し、スレッドプールもコア間ブロッキングも一切ありません。

## デフォルトは RESP2、`setresp(3)` で RESP3 を有効化

- 上流 Valkey の仕様に対応し、`EVAL`、`EVALSHA`、`EVAL_RO`、`EVALSHA_RO`、`FCALL`、`FCALL_RO` の各呼び出しはすべて RESP2 でスクリプト実行環境を独立して初期化し、クライアント接続レベルのプロトコルバージョンを継承・汚染しません。
- スクリプトと Function の内部には `redis` と `server` のグローバルインターフェーステーブルが同時にマウントされており、`redis.setresp(3)` または `server.setresp(3)` で明示的に RESP3 を有効にできます（`setresp(2)` を呼び出していつでも切り戻せます）。その後の `call` / `pcall` および返り値は、最新のプロトコルバージョンに従って双方向の型変換が行われます。
- RESP3 モードでは `{ ok = ... }`、`{ err = ... }`、`{ double = ... }`、`{ big_number = ... }`、`{ verbatim_string = { format = ..., string = ... } }`、`{ map = ... }`、`{ set = ... }` の全特殊型マッピングがサポートされます。クライアントに返す際は、接続セッションで交渉されたバージョンに応じて自動的にエンコードするか、ダウングレードして出力します。
