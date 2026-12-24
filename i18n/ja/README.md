# AnyDB ドキュメントリポジトリ

AnyDB の多言語ドキュメント統一リポジトリ。メインエンジンおよび周辺リポジトリの `i18n/` ドキュメントソースと多言語翻訳を集中管理し、大量の翻訳ファイルによるコードリポジトリの肥大化を防ぐ。

## ディレクトリマッピング

各コードリポジトリのルートおよびサブ crate 配下の `i18n` ディレクトリは、すべて相対シンボリックリンクで本リポジトリの対応パスを指す：

- [anydb](https://atomgit.com/anydb/anydb)：`anydb/i18n` および `anydb/<layer>/<crate>/i18n`
- [compat](https://atomgit.com/anydb/compat)：`compat/i18n`
- [bench](https://atomgit.com/anydb/bench)：`bench/i18n`
- [ref](https://atomgit.com/anydb/ref)：`ref/i18n`

## 翻訳と生成

リポジトリのルートディレクトリで `i18n-site` を実行（ルートの `i18n.nt` を読み込み、`zh` をソース言語として `./**/i18n` を走査）、その後各コードリポジトリで `bun x mdt .` を実行し `README.mdt` から最新の `README.md` を生成する。
