+++
title = 'Blog Documentation'
date = 2026-12-30T23:02:47+01:00
draft = true
description = 'How this blog works and how to use it.'
+++

A light personal blog. Articles are Markdown files, and [Hugo](https://gohugo.io/) turns them
into plain HTML pages. The title is the word "orca" in hexadecimal.

- [Quick start](#quick-start)
- [What is included](#what-is-included)
- [How it works](#how-it-works)
- [Writing articles](#writing-articles)
- [Publishing](#publishing)
- [Changing the blog](#changing-the-blog)
- [Troubleshooting](#troubleshooting)

## Quick start

The only requirement is Hugo (built and tested with 0.173.2). On Arch: `sudo pacman -S hugo`.

Run all commands from the project folder:

```sh
hugo new my-article.md   # create an article
hugo server -D                 # preview at http://localhost:1313, drafts included
hugo --cleanDestinationDir     # build the finished site into public/
```

## What is included

- Home page listing all articles, newest first
- Article pages and a "Page not found" page
- RSS feed at `/index.xml`, linked in the header of every page
- Drafts, which stay off the site until you publish them
- Dark theme by default, with a button in the header for a paper-colored light theme
- Iosevka monospace font, loaded from Google Fonts
- Layout that works on phones

Left out to keep it light: database, login, admin page, comments, search, tags, analytics and
colored code highlighting.

**Size:** the home page is about 20 KB, of which about 14 KB is the font. Bold and italic add about
15 KB each on pages that use them.

## How it works

```
articles/*.md +  layouts/*.html  +  assets/style.css  ->  hugo  ->  public/
 (your text)       (page shape)        (appearance)                 (finished site)
```

Everything is built ahead of time. The web host only sends files, so no program runs on a server.

| Path | Purpose |
|---|---|
| `articles/` | Your articles |
| `hugo.toml` | Settings: address, title, language, features |
| `archetypes/default.md` | Starting text for `hugo new` |
| `layouts/baseof.html` | Shared page frame: head, header, RSS link, theme button |
| `layouts/home.html` | Home page list |
| `layouts/page.html` | Article page |
| `layouts/404.html` | "Page not found" page |
| `assets/style.css` | Colors, fonts and spacing |
| `.github/workflows/pages.yml` | Builds and publishes the blog on GitHub |
| `public/` | Generated site. Don't edit it: the next build overwrites it |

`public/`, `resources/` and `.hugo_build.lock` are generated and listed in `.gitignore`.

**Styles** are placed directly inside each page. The only separate stylesheet is a small one from Google
that loads the font.

**Theme:** pages start dark. The button switches theme and saves the choice in the reader's browser
(`localStorage`). A short script applies it before the page is drawn, which avoids a flash of the
wrong color. Without JavaScript the blog stays dark and the button is hidden.

**Fonts:** the whole blog uses one monospace font, Iosevka Charon Mono, loaded from Google Fonts. Readers'
browsers contact Google to get it, which lets Google see their IP address. Only the letters and styles a
page uses are downloaded. If Google can't be reached, the blog uses the reader's own monospace font.
The font link is in `layouts/baseof.html`.

**RSS** uses Hugo's built-in template. It lists every published article with the beginning of its
text, not the full text of long articles.

## Writing articles

### Create

```sh
hugo new my-article.md
```

The file name becomes the address: `/my-article/`. Use lowercase words joined by hyphens, and
don't rename the file after publishing, or existing links will break.

The file starts with settings between `+++` lines. Write your text below them:

```toml
+++
title = 'My Article'
date = 2026-12-30T20:00:00+01:00
draft = true
+++
```

| Setting | Meaning |
|---|---|
| `title` | Title on the page and in the list |
| `date` | Date shown, and the order in the list |
| `draft` | `true` hides the article from the normal build |
| `description` | Optional short summary for search engines |

### Format

```markdown
## Heading

**bold**, *italic*, [a link](https://example.org/), `code`

- list item

> quote
```

Start with `##`, because the article title is already the main heading. For a code block, put three
backticks on the line before and after it. HTML tags inside Markdown are removed.

**Line breaks:** Markdown joins lines that follow each other into one paragraph. Leave an empty line to
start a new paragraph, or end a line with `\` to break it without the extra space:

```markdown
First line\
Second line right below it

New paragraph
```

### Bring in existing text

1. Create an article with `hugo new` and paste the text below the second `+++`.
2. Move the title from the text into `title`, so it isn't shown twice. If the title contains an
   apostrophe, use double quotes: `title = "What's new"`.
3. Set `date` to the day it was written, if you want it listed under that day.
4. Add line breaks, lists and quotes as shown above.

### Add images

Create the article as a folder, and put its images inside:

```sh
hugo new my-trip/index.md
```

```
articles/my-trip/
  index.md
  photo.jpg
```

```markdown
![Description of the photo](photo.jpg)
```

Images are published exactly as they are, so shrink large photos first.

### Finish, edit or remove

- **Finish:** set `draft = false`.
- **Edit:** change the file.
- **Remove:** delete the file or folder.

Then push the change to publish it. `hugo list drafts` shows unfinished articles.

## Publishing

The blog is hosted for free on GitHub Pages at https://orcaap.github.io/blog/. Pushing to the `main`
branch starts `.github/workflows/pages.yml`, which builds the blog with Hugo and publishes it. You don't
need to build or upload anything yourself. The **Actions** tab on GitHub shows progress and errors.

**One-time setup:** on GitHub, open **Settings → Pages** and set **Source** to **GitHub Actions**.

Drafts are not published, but in a public repository anyone can still read their files on GitHub.

GitHub fills in the blog's full address when it publishes, including the `/blog/` part, so renaming the
repository needs no change here. To use another host, set `baseURL` in `hugo.toml` to the real address,
ending with `/`, run `hugo --cleanDestinationDir` and upload
everything inside `public/`.

## Changing the blog

| Change | Where |
|---|---|
| Title | `title` in `hugo.toml` |
| Language | `locale` in `hugo.toml`, for example `"bs"`. This tells browsers and RSS readers the language, but translates nothing |
| Fixed words | "Light", "Dark" and "RSS" in `layouts/baseof.html`; error text in `layouts/404.html` |
| Date format | `.Date.Format` in `layouts/home.html` and `layouts/page.html` |
| Dark colors | `:root` in `assets/style.css` |
| Light colors | `:root[data-theme="light"]` in `assets/style.css` |
| Font | Google Fonts link in `layouts/baseof.html`, and the font name under `body` in `assets/style.css` |
| Text size | `1.125rem` under `body` in `assets/style.css` |
| Column width | `max-width` under `body` in `assets/style.css` |

Color names: `--bg` background, `--text` text, `--muted` dates and quotes, `--link` links, `--line`
divider lines, `--code` code background.

Every page in `articles/` appears in the article list and RSS. A separate page, such as "About", needs a small change to the templates first.

## Troubleshooting

| Problem | Solution |
|---|---|
| Article is missing | Check for `draft = true`, or a date in the future. Future articles appear only when the blog is published again after that date: push a change, or use **Run workflow** in the **Actions** tab; `hugo list future` shows them |
| Deleted article is still there | Check that the deletion was pushed and that the workflow in the **Actions** tab finished |
| Links or RSS go to the wrong address | On GitHub Pages, publish again. On another host, set `baseURL` in `hugo.toml` to the real address and rebuild |
| Push doesn't publish | Check that **Source** in **Settings → Pages** is **GitHub Actions**, then look for errors in the **Actions** tab |
| Links fail when opening `public/index.html` directly | Use `hugo server`; the pages need a web server |
| Lines run together | Add an empty line between them, or end the first one with `\` |
| Font looks different | Google Fonts is blocked or unreachable, so the reader's own monospace font is used |
| Image is missing | It must be in the same folder as the article's `index.md`, with exactly the same file name |
| "Raw HTML omitted" warning | An article contains HTML tags. Use Markdown instead |
