# Barucijah's Blog Tales

Personal blog, published with [GitHub Pages](https://pages.github.com/) and
[Jekyll](https://jekyllrb.com/) (minima theme).

**Live site:** https://barucijah.github.io/barucijah/

## Writing a post

Add a markdown file to `_posts/` named `YYYY-MM-DD-title.md` with front matter:

```markdown
---
layout: post
title: "My post title"
date: 2026-12-09 10:00:00 +0100
categories: kubernetes
---
```

Push to `master` — GitHub Pages builds and deploys automatically.

## Local preview (optional)

```bash
bundle install
bundle exec jekyll serve
# open http://localhost:4000/barucijah/
```
