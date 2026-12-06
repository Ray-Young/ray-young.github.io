---
layout: post
title: "Git Notes: Saving Credentials in Git Bash on Windows"
date: 2016-08-25
comments: true
tags: [Git]
---

This is a collection of Git notes gathered while learning and working. The first note records how I used to save credentials when working in Git Bash on Windows.

## Save credentials in Git Bash on Windows

At the time, I used this command to configure Git's Windows Credential helper:

```bash
git config --global credential.helper wincred
```

After configuring the helper, Git could reuse credentials stored by Windows instead of prompting for them on every push. Credential helpers and authentication flows have changed over time, so treat this as a historical note and check the current Git documentation before applying it to a new setup.

Reference: [Remember password and username in Git Bash on Windows][1]

[1]: http://stackoverflow.com/questions/5727555/remember-password-git-bash-under-windows
