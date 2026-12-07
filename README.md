# Smart Line Delete

**Delete the current line. Continue editing at the end of the previous one.**

Smart Line Delete removes the entire line under your cursor and moves the cursor to the end of the previous line in VS Code.

[日本語](https://github.com/tikusieg/smart-line-delete/blob/main/README.ja.md)

## Example

`|` marks the cursor position.

Before:

```text
const first = 1;
const un|used = 2;
const last = 3;
```

After:

```text
const first = 1;|
const last = 3;
```

The command works from anywhere on the line. With word wrap enabled, it deletes the entire logical line, even when it spans multiple screen lines.

## Usage

1. Open a file and place the cursor on the line you want to delete.
2. Open the Command Palette (`Ctrl+Shift+P` on Windows / Linux, `Cmd+Shift+P` on macOS).
3. Run **Smart Line Delete: 現在行を削除して前の行末へ移動**.

The command currently has a Japanese title. Search for **Smart Line Delete** to find it.

Use the standard Undo command to undo a deletion.

## Keyboard shortcut

No keyboard shortcut is assigned by default. Open **Keyboard Shortcuts**, search for **Smart Line Delete**, and assign your preferred key.

Alternatively, add this entry to the array in `keybindings.json`:

```json
{
  "key": "ctrl+alt+backspace",
  "mac": "cmd+alt+backspace",
  "command": "smartLineDelete.execute",
  "when": "editorTextFocus && !editorReadonly && !editorHasMultipleSelections"
}
```

This example assigns `Ctrl+Alt+Backspace` on Windows / Linux and `Cmd+Alt+Backspace` on macOS. Choose a different key if it conflicts with an existing shortcut.

## Behavior

| Situation | Result |
| --- | --- |
| Middle line or blank line | Deletes the line and moves to the end of the previous line, preserving its trailing whitespace. |
| First line | Deletes the line and moves to the start of the new first line. |
| Final line | Deletes the line and its preceding newline, then moves to the end of the previous line. |
| Single-line document | Clears the line, leaving an empty document. |
| Text selected | Deletes only the line at the active end of the selection (the cursor end). |
| Multiple cursors or selections | Shows an informational message and leaves the document unchanged. |

## Requirements

VS Code 1.85.0 or later. No additional packages or configuration are required to use the extension.

## Privacy

The extension makes no network requests and sends no telemetry or source code to external services.

## Support

Report bugs or suggest improvements through [GitHub Issues](https://github.com/tikusieg/smart-line-delete/issues). For bug reports, include your VS Code version, OS, and steps to reproduce the issue. Remove confidential information from examples.

For source code and build instructions, see the [GitHub repository](https://github.com/tikusieg/smart-line-delete) and [development guide (Japanese)](https://github.com/tikusieg/smart-line-delete/blob/main/CONTRIBUTING.md).

## License

[MIT License](https://github.com/tikusieg/smart-line-delete/blob/main/LICENSE)
