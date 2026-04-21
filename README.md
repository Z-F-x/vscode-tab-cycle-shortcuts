# vscode-tab-cycle-shortcuts
Make vscode cycle tabs like browsers

## VS Code hotkey setup

Add these keybindings to make editor tab switching work like browser tabs:

```json
[
  {
    "key": "ctrl+tab",
    "command": "workbench.action.nextEditor"
  },
  {
    "key": "ctrl+shift+tab",
    "command": "workbench.action.previousEditor"
  }
]
```

### How to add in VS Code

1. Open VS Code.
2. Press `Ctrl+Shift+P` and run **Preferences: Open Keyboard Shortcuts (JSON)**.
3. Paste the keybindings above into your `keybindings.json`.
4. Save the file.

You can also copy from [`keybindings.json`](./keybindings.json) in this repository.
