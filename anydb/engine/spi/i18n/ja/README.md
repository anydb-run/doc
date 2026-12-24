# anydb_engine_spi

マルチプロトコルエンジン向けの静的ディスパッチ SPI 契約層（全工程 `!Send` と RPITIT を用い、`dyn` 仮想テーブルおよびスレッド間ロックはゼロ）。

## 契約の区分

- 認証と接続アクセス制御 (`auth`)：`EngineLoginReq` が TLS SNI、`org` 起動パラメータ、`user@org` を一元的に抽出。`EngineAuthSpi` とリニアな `ConnLease` が、組織/データベース/役割の 3 層接続クォータを管理。
- セッションライフサイクルと接続の非活性化 (`session`)：`IdleSessionSpi` と `EngineSessionSpi` が、接続の非活性化一時停止、復帰、4 段階タイムアウトによる中断、およびシングルコアでの `UsageSlice` サンプル採取を規定。
- 共有変更ストリームとループ防止 (`cdc`)：`CdcOrigin`、`LogicalMutation`、`LogicalBatch`、および `ReplSourceSpi` / `ReplSinkSpi` が、4 エンジンのロジカルレプリケーションにおける受信側と送信側の境界を一元的に定義。
- SaaS メトリクス集約 (`metering`)：`UsageSinkSpi` が、各ワーカーコアから出力されるエンジン別・組織別・データベース別・役割別の増分課金スライスを集約。
- エンジンアセンブリ (`module`)：`EngineModuleSpi` は、コンパイル時関連付け型により、異なるプロトコルポートと Keyspace ビューをランタイムトポロジーへ静的にアセンブリ。
