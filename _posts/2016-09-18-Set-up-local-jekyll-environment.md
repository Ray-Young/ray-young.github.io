---
layout: post
title: "Setting Up a Local Jekyll Environment"
date: 2016-09-18
comments: true
tags: [GitHub Pages, Jekyll]
---

Building the site locally made it faster to preview changes and reduced the number of commits I needed just to check how a page looked. This note records two setup issues I encountered at the time.

GitHub Pages has a [guide to testing a site locally][1]. Install Ruby and the required gems first, then use the commands and dependency versions recommended for your project.

## Specify the repository name

My local build reported:

```text
No repo name found. Specify using PAGES_REPO_NWO environment variables
```

The workaround I used was to add the repository owner and name to `_config.yml`:

```yaml
repository: ray-young/ray-young.github.com
```

This issue was discussed in a [Jekyll issue][2].

## Provide GitHub metadata

At the time, adding the following to the configuration supplied GitHub metadata needed by my local build:

```yaml
github: [metadata]
```

Then I started the local server with:

```bash
bundle exec jekyll serve
```

By default, Jekyll serves the site at `http://localhost:4000/`. These notes reflect the setup I used in 2016; check the current GitHub Pages and Jekyll guides for up-to-date requirements.

References: [GitHub Pages local setup][1] · [Jekyll issue][2] · [GitHub metadata configuration][3]

[1]: https://help.github.com/articles/setting-up-your-github-pages-site-locally-with-jekyll/
[2]: https://github.com/jekyll/jekyll/issues/4705
[3]: https://help.github.com/articles/configuring-jekyll/
