---
layout: post
title: "Adding Disqus Comments to a Jekyll Blog"
date: 2016-09-09
comments: true
tags: [GitHub Pages, Disqus]
---

When I set up this blog, I wanted readers to be able to leave comments without requiring me to build and maintain a separate comment backend. I used Disqus, which hosted the comment system and its management tools.

## 1. Create a Disqus account

Register your site with Disqus. The site name you choose may appear in the embedded comment area.

## 2. Follow the Jekyll installation guide

Use Disqus's [Jekyll installation instructions][1] to configure the site identifier and page metadata.

## 3. Add the embed code

Copy the Disqus universal embed code into an include file in the Jekyll site's `_includes` directory. In my original setup, the file was named `disqus.html`.

## 4. Include it in the post layout

Add this Liquid include where the comment area should appear in the post layout:

```liquid
{% raw %}{% include disqus.html %}{% endraw %}
```

That was the basic setup I used to add a hosted comment section to each post. The setup screens and integration details may have changed since this note was written; consult the current Disqus documentation before using it.

References: [Disqus Jekyll instructions][1] · [Stack Overflow discussion][2]

[1]: https://help.disqus.com/customer/portal/articles/472138-jekyll-installation-instructions
[2]: http://stackoverflow.com/questions/21446165/how-do-i-use-disqus-comments-in-github-page-blog-markdown
