# Nanxi Yi — Academic Website

Personal academic website for Nanxi Yi, built with [al-folio](https://github.com/alshedivat/al-folio).

Intended GitHub Pages address: https://yinanxi.github.io

## Update content

- Biography: `_pages/about.md`
- Papers: `_bibliography/papers.bib`
- Research: `_projects/`
- CV webpage: `_pages/cv.md`
- Photo: `assets/img/nanxi-yi.jpg`
- Contact links: `_data/socials.yml`
- Site settings: `_config.yml`

## Publishing a blog post

[Start a post with the template](https://github.com/yinanxi/yinanxi.github.io/new/main?filename=_posts%2FYYYY-MM-DD-post-title.md&value=---%0Alayout%3A%20post%0Atitle%3A%20%22Your%20post%20title%22%0Adescription%3A%20%22A%20short%20summary%20for%20the%20blog%20index.%22%0A---%0A%0AWrite%20your%20post%20here%20in%20Markdown.%0A) or copy [the Markdown template](docs/blog-template.md) into a new file under `_posts/`.

1. Name the file `YYYY-MM-DD-short-title.md`. Use the publication date and a unique, hyphenated slug, for example `2026-12-19-first-post.md`.
2. Keep the opening and closing `---` lines. Replace the title, description, and body. English and Chinese text are both supported. Omit the description line to use the opening excerpt.
3. Commit to `main` to publish. GitHub Actions rebuilds [the blog](https://yinanxi.github.io/blog/) and its [RSS feed](https://yinanxi.github.io/feed.xml). The newest posts appear first.

For a draft, add `published: false` inside the front matter. Remove that line to publish. This repo is public, so keep private drafts off GitHub. Use a current or past date when publishing. The site builds on a push, not on a schedule.

## Build locally

Requires Ruby 3.3 or later and Bundler.

```sh
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000. The GitHub Pages deployment workflow builds the same Jekyll source.

See `DEPLOYMENT.md` for publication steps and `CONTENT_SOURCES.md` for source notes. The al-folio MIT license is preserved in `LICENSE`.
