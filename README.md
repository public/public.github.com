# The blog

<https://public.github.io>, built by GitHub Pages itself from the files here (Jekyll).

**Write a post:** add a file to `_posts` named `2026-12-27-a-short-name.md`. On GitHub, on a phone too: open
[`_posts`](_posts), *Add file*, *Create new file*. It starts with

    ---
    title: The title
    mark: title
    description: What it is about, for the front page and the feed.
    ---

and the rest is Markdown. `mark` is optional: those words of the title get the highlighter, and have to be written as they
are in the title. After *Commit changes* it is online in about a minute. Pictures go in `images/` and
are written `![what it shows](/images/name.png)`. A file in `_drafts` isn't published.

`theme/` is a copy of [ma](https://github.com/public/ma)'s styles at `theme/COMMIT`, with the blog's own typefaces; `blog.css` is the rest.
