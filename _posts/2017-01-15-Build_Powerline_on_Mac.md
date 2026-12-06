---
layout: post
title: "Configuring Powerline on macOS Sierra"
date: 2017-01-15
comments: true
tags: [Powerline, Environment, macOS]
---

This post records how I configured Powerline in a Python 3.5 environment on macOS Sierra. I ran into a few setup issues, including a shell not finding `powerline-config`. The commands and paths below are specific to that older setup; current Python and Powerline installations may differ.

The [official installation guide][1] has more detail. These are the steps that worked for me at the time.

## 1. Install Python and Powerline

Install a compatible Python version, then install Powerline. In 2017, I used:

```bash
sudo pip install powerline-status
```

Avoid copying old `sudo pip` instructions into a modern Python environment without checking the current installation guidance.

## 2. Configure Bash

Add the following to `~/.bash_profile`, adjusting the paths to match your installation:

```bash
export PATH="$HOME/.local/bin:$PATH"
export POWERLINE_COMMAND=powerline
export POWERLINE_CONFIG_COMMAND=powerline-config
powerline-daemon -q
POWERLINE_BASH_CONTINUATION=1
POWERLINE_BASH_SELECT=1
. "$HOME/.local/lib/python3.5/site-packages/powerline/bindings/bash/powerline.sh"
```

To find the installed package location, the original note used:

```bash
pip show powerline-status
```

Setting `POWERLINE_CONFIG_COMMAND` fixed the `powerline-config: command not found` issue I encountered. A related discussion is available in the [Powerline issue tracker][3].

## 3. Install a Powerline font

Follow the [Powerline fonts guide][4] and configure your terminal to use one of the installed fonts.

## 4. Configure Vim

Add the following to `~/.vimrc`, again adjusting the package path as needed:

```vim
set rtp+=~/.local/lib/python3.5/site-packages/powerline/bindings/vim

set nocompatible
set t_Co=256
set laststatus=2
set noshowmode
```

My [Vim configuration][5] contains other settings as well. After restarting the terminal, the shell prompt should display the Powerline status line. The original screenshot is below.

![Powerline prompt example][6]

References: [Powerline installation][1] · [short guide][2] · [font setup][4] · [Vim path discussion][7]

[1]: https://powerline.readthedocs.io/en/latest/installation/osx.html
[2]: http://www.jianshu.com/p/68ef9d2e1653
[3]: https://github.com/powerline/powerline/issues/850
[4]: https://github.com/powerline/fonts
[5]: https://github.com/Ray-Young/dotvim/blob/master/vimrc
[6]: {{ '/assets/powerline/demo.png' | relative_url }}
[7]: http://stackoverflow.com/questions/13978654/export-path-in-profile-on-mac
