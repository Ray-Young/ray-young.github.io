---
layout: post
title: "Git Configuration: Local and Global Settings"
date: 2017-01-23
comments: true
tags: [Git]
---

Git configuration can be set with the `git config` command or by editing a configuration file directly. The same settings are available through both approaches.

## Set an alias from the command line

For example, this command creates a `st` alias for `status` in the current repository:

```bash
git config alias.st status
```

Add `--global` to store the setting in your user-level configuration instead. Repository-local settings apply only to that repository; global settings apply to your user account unless overridden locally.

## Edit a configuration file

The repository's local configuration is stored at `.git/config`. On many systems, the global configuration is stored at `~/.gitconfig`.

The equivalent aliases can be written as:

```ini
[alias]
    co = checkout
    ci = commit
    br = branch
    st = status
```
