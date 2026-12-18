# My website

[eyayaw.github.io](https://eyayaw.github.io), built with [Quarto](https://quarto.org/).

```sh
uv run scripts/new.py post "<TITLE>" # kinds: post,package,talk,til; --help for flags
uv run scripts/check_posts.py # frontmatter + categories
uv run python -m unittest tests/test_*.py
```

`new.py` drops a `draft: true` skeleton at `<section>/<slug>/index.qmd`, flip it for publish.
For a talk, pass the day you gave it with `--date`.

## Where to change things

- `index.qmd` sets how many recent posts to show. `recent-posts.ejs` lays out each row.
- `blog.qmd` controls the archive, category filters, and RSS feed.
- `posts/_metadata.yml` sets the defaults for all posts. Add `date-modified: "YYYY-MM-DD"`
  to a post to show both dates. `_templates/title-block.html` links hashtags to the blog.
- `styles.css` sets the colors, type, and spacing. `layout.scss` uses Quarto’s grid and breakpoints.

Run `quarto preview` to check a change locally. Run `quarto render` to rebuild the whole site.

## Stuff I may forget

Don't rename a post directory once it's live. The slug is the URL *and* the
giscus comment key, so renaming orphans the thread. Same reason slugs are named
after the post rather than its subject.

New top-level directory only if it needs its own listing, `_metadata.yml`, or
render settings. `til/` does. "All my package posts" or "all my talks" doesn't,
that's a category and a listing that filters on it:

```yaml
listing:
  contents: posts
  include:
    categories: "package"
```

`_categories.yml` is read only by `check_posts.py`, to catch a category typo before it becomes a real category.

`check_posts.py` ignores drafts. Errors set the exit code, warnings don't.

Published posts without a preview image get a warning. A specified image must exist.
