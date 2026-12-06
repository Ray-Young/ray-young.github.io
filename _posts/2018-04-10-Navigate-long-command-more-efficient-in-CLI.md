---
layout: post
title: "Editing Long Commands in the Terminal"
date: 2018-04-10
comments: true
tags: [CLI, Terminal]
---

Editing a long command one character at a time is slow. These keyboard shortcuts can move the cursor or remove part of the command in shells that use Readline-style, Emacs key bindings.

| Shortcut | Action |
| --- | --- |
| `Ctrl+A` | Move to the beginning of the command line |
| `Ctrl+E` | Move to the end of the command line |
| `Alt+B` | Move back one word |
| `Alt+F` | Move forward one word |
| `Ctrl+K` | Delete from the cursor to the end of the line |
| `Ctrl+U` | Delete from the cursor to the beginning of the line |

The exact behavior can vary with your shell, key-binding mode, and terminal. On macOS, the `Option` key may send an `Alt`/Meta key combination when configured that way.

## Configure the Option key on macOS

In iTerm2, open **Preferences → Profiles → Keys** and configure the Option key as a Meta key.

![iTerm2 key settings][1]

In Terminal, open **Settings → Profiles → Keyboard** and configure the Option key for the selected profile.

![Terminal key settings][2]

[1]: {{ '/assets/LongCommand/iTerm.png' | relative_url }}
[2]: {{ '/assets/LongCommand/Terminal.png' | relative_url }}
