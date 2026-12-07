# 開発・貢献ガイド

[日本語 README](README.ja.md) に戻る。

## 開発

このフォルダーを VS Code で開き、F5 で拡張機能の開発用ウィンドウを起動します。ビルドや依存パッケージのインストールは不要です。Node.js 22 以降で `npm test` を実行すると、行削除ロジックをテストできます。

```sh
git clone https://github.com/tikusieg/smart-line-delete.git
cd smart-line-delete
npm test
```

### VSIX の作成

Node.js 22 以降で、次のコマンドを実行します。

```sh
npx @vscode/vsce package --no-dependencies
```

生成した VSIX は Git 管理から除外しています。配布する場合は GitHub Releases などに添付してください。

### 手動確認

F5 で起動した開発用ウィンドウで、ショートカットを手動で設定します。折り返しを有効にした長い行の途中から実行し、行全体の削除と前の行末への移動を確認します。先頭行・最終行・空行・選択範囲がある場合と、元に戻す操作も確認してください。

### Marketplace への公開

`package.json` の `publisher` は `tikusieg` に設定しています。Marketplace に公開する前に、この Publisher ID を自分のアカウントで登録していることを確認してください。登録済みの ID が異なる場合は、その ID に変更してから VSIX を作り直してください。GitHub のユーザー名とは別の設定です。

## 不具合報告・貢献

不具合は GitHub Issues に、VS Code のバージョン、OS、再現手順、期待した動作と実際の動作を添えて報告してください。再現用のテキストには機密情報を含めないでください。

変更を提案する場合は Pull Request を作成してください。行削除の動作を変更する際は、対応するテストを追加し、`npm test` と上記の手動確認を実行してください。

