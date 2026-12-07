# Smart Line Delete

**今の行を削除して、前の行末へ。**

カーソルがある行を丸ごと削除し、直前の行末へ移動する VS Code 拡張機能です。不要な行を消したあと、そのまま前の行の編集を続けられます。

[English](https://github.com/tikusieg/smart-line-delete/blob/main/README.md)

## 動作例

`|` はカーソル位置です。

実行前：

```text
const first = 1;
const un|used = 2;
const last = 3;
```

実行後：

```text
const first = 1;|
const last = 3;
```

カーソルが行の先頭・途中・末尾のどこにあっても、同じように動作します。折り返し表示された長い行も、改行で区切られた行全体を削除します。

## 使い方

1. 編集するファイルを開き、削除したい行にカーソルを置きます。
2. コマンドパレットを開きます（Windows / Linux: `Ctrl+Shift+P`、macOS: `Cmd+Shift+P`）。
3. **Smart Line Delete: 現在行を削除して前の行末へ移動** を実行します。

削除は通常の「元に戻す」で取り消せます。

## キーボードショートカット

デフォルトのショートカットはありません。VS Code の「キーボード ショートカット」で `Smart Line Delete` を検索し、好きなキーを割り当ててください。

`keybindings.json` で設定する場合は、次の例を配列の要素として追加できます。

```json
{
  "key": "ctrl+alt+backspace",
  "mac": "cmd+alt+backspace",
  "command": "smartLineDelete.execute",
  "when": "editorTextFocus && !editorReadonly && !editorHasMultipleSelections"
}
```

この例では Windows / Linux に `Ctrl+Alt+Backspace`、macOS に `Cmd+Alt+Backspace` を割り当てます。既存のショートカットと競合する場合は変更してください。

## 行・選択範囲ごとの動作

| 状態 | 動作 |
| --- | --- |
| 途中の行・空行 | 行を削除し、直前の行末へ移動します。移動先の末尾の空白は残ります。 |
| 先頭行 | 行を削除し、新しい先頭行の先頭へ移動します。 |
| 最終行 | 直前の改行も含めて削除し、前の行末へ移動します。 |
| 1行だけの文書 | 行の内容を削除し、空の文書にします。 |
| 選択範囲あり | 選択範囲のアクティブな端（カーソル側）がある行だけを削除します。 |
| 複数カーソル・複数選択 | 非対応です。案内メッセージを表示し、文書は変更しません。 |

## 対応環境

VS Code 1.85.0 以降。利用にあたって、追加のパッケージや設定は不要です。

## プライバシー

ネットワーク通信、テレメトリーの送信、外部サービスへのコード送信は行いません。

## サポート

不具合や改善の提案は [GitHub Issues](https://github.com/tikusieg/smart-line-delete/issues) へお願いします。不具合の報告には、VS Code のバージョン、OS、再現手順を添えてください。

ソースコードと開発手順は [GitHub リポジトリ](https://github.com/tikusieg/smart-line-delete) を参照してください。

## ライセンス

[MIT License](https://github.com/tikusieg/smart-line-delete/blob/main/LICENSE)
