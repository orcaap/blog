# 6F 72 63 61

A light personal blog built with [Hugo](https://gohugo.io/). Articles are Markdown files, and the
finished site is plain HTML with an RSS feed and dark and light themes.

## Usage

Requires Hugo (tested with 0.173.2).

```sh
hugo new my-article.md   # create an article
hugo server -D                 # preview at http://localhost:1313/blog/, drafts included
hugo --cleanDestinationDir     # build the site into public/
```

New articles start as drafts. Set `draft = false` in the article to publish it with the next build.

Pushing to `main` publishes the blog to https://orcaap.github.io/blog/ through GitHub Actions
(`.github/workflows/pages.yml`).

## Structure

| Path | Purpose |
|---|---|
| `articles/` | Articles |
| `layouts/` | Page templates |
| `assets/style.css` | Colors and styling |
| `hugo.toml` | Settings |
| `.github/workflows/pages.yml` | Publishes to GitHub Pages |

## Documentation

See [Blog Documentation](articles/blog-documentation.md) for the full guide.
