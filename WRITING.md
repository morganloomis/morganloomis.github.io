# Writing on morganloomis.com

## In the browser (Pages CMS)

1. Go to app.pagescms.org and sign in with GitHub.
2. Open `morganloomis/morganloomis.github.io`.
3. **Writing** lists the blog posts. Press **Add an entry**, write, and **Save**.
   Saving commits the post, and GitHub Pages rebuilds the site in a minute or two.
4. **Projects** holds the cards on the home page. Each card has its own page: card text,
   one video (a YouTube or Vimeo ID, or an uploaded file) and page text below it.
   Turn off **Show on the site** to hide a card without deleting it.

## By hand

A post is a Markdown file in `_posts/` named `YYYY-MM-DD-title.md`:

```
---
title: My post title
---

The text, in Markdown.
```

A project is a Markdown file in `_projects/`, with `title`, `order`, `summary` and one of
`youtube`, `vimeo` or `video` in the front matter.
