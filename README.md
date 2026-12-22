# My website

[eyayaw.github.io](https://eyayaw.github.io), built with [Quarto](https://quarto.org/).

```sh
uv run scripts/new.py post "<TITLE>" # kinds: post,package,til; --help for flags
uv run scripts/check_posts.py # frontmatter + categories
uv run python -m unittest tests/test_*.py
```

`new.py` drops a `draft: true` skeleton at `<section>/<slug>/index.qmd`, flip it for publish.

## Where to change things

- `date-format` in `_quarto.yml` controls dates in listings and bylines.
- `index.qmd` sets how many recent posts to show. `_templates/recent-posts.ejs` lays out each row.
- `blog.qmd` and `til.qmd` each define an archive with its own category filters and RSS feed.
- `posts/_metadata.yml` and `til/_metadata.yml` set each section's defaults. Both use
  `_templates/title-block.html` to link hashtags to their own archive. Add
  `date-modified: "YYYY-MM-DD"` to a post to show both dates.
- `assets/` holds the site's images and styles. A post's own files go in `<slug>/assets/`.
- To update the CV, overwrite `assets/cv.pdf`. It's public, so leave out the phone number and
  references.
- `juniper.scss` and `sage.scss` in `assets/styles/` set the light and dark colors. Quarto follows
  the system setting until the reader switches modes in the navbar.
- `styles.css` there styles both modes. `layout.scss` sets the shared defaults, grid, and
  breakpoints.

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

`scripts/categories.yml` is read only by `check_posts.py`, to catch a category typo before it becomes a real category.

`check_posts.py` ignores drafts. Errors set the exit code, warnings don't.

Published posts without a preview image get a warning. A specified image must exist.
