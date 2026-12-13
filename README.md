# westerling.nu

The personal site of Kalle Westerling, built with [Hugo](https://gohugo.io) and served from
GitHub Pages at [westerling.nu](https://westerling.nu).

## Running it locally

Use the Hugo version the deploy workflow pins (currently 0.170.1):

```sh
hugo server                      # http://localhost:1313, rebuilds on save
hugo --minify --gc               # a production build into public/
```

## Deploying

Every push to `main` runs `.github/workflows/deploy.yml`, which builds the site and publishes
`public/` to the `gh-pages` branch, with `westerling.nu` as the custom domain.

Other repositories with their own GitHub Pages sites are served under the same domain, at
their repository's name: for example [/the-werkroom/](https://westerling.nu/the-werkroom/) and
[/session-pacer/](https://westerling.nu/session-pacer/). They are not part of this repository.
When one of them is renamed, add a redirect from the old path in `static/` (see
`static/drag-race-scraper/index.html`).

## Where things live

Most of the professional content is YAML in `data/`; the templates in `layouts/` render it.

| file | what it holds | where it shows |
|---|---|---|
| `data/profile.yaml` | name, role, intro, bios, headshot, email, social links | homepage hero and contact, site metadata |
| `data/courses.yaml` | the featured course catalog | homepage |
| `data/projects.yaml` | the tools I build | homepage |
| `data/opensource.yaml` | research software, and papers about it | homepage; papers on `/publications/` |
| `data/talks.yaml` | every talk, demo and workshop | latest five on the homepage, all on `/talks/` |
| `data/topics.yaml` | talk topics, used as filters | `/talks/` |
| `data/events.yaml` | conferences worked this year | `/talks/` |
| `data/transcripts/` | YouTube transcripts, one JSON file per video | the talk player |
| `data/ctf.yaml` | capture-the-flag and game formats | compact on the homepage, in full on `/games/` |
| `data/experience.yaml` | career chapters, roles, stats, education, certifications, languages | compact on the homepage, in full on `/cv/` |
| `data/publications.yaml` | academic publications and datasets | `/publications/` |

Each data file has comments at the top on its fields.

Pages written as Markdown are in `content/`:

- `now.md` and `uses.md`, both with an `updated` date in the front matter. Update it when you
  edit the page.
- `talks.md`, `games.md` and `cv.md` hold only front matter. Their layouts
  (`layouts/talks.html`, `games.html`, `cv.html`) render them from `data/`.
- `posts/`: the old blog, served under `/blog/`. `portfolio/`: the research projects.
- `archive.md`, `publications.md`, `teaching.md` and `teaching-statement.md`: the academic
  archive.

`assets/css/site.css` and `assets/js/site.js` are the only stylesheet and script. Hugo minifies
and fingerprints both. `assets/img/` holds the headshot, which Hugo crops and resizes. Plain
static files, including the portfolio images, `robots.txt` and `CNAME`, are in `static/`.

## Output for language models

The homepage is also built as `/llms.txt` (a short index) and `/llms-full.txt` (everything in
one plain-text file), from `layouts/home.llms.txt` and `layouts/home.llmsfull.txt`. Pages that
set `outputs: [html, markdown]`, such as `/now/` and `/uses/`, also have an `index.md`
version. When you add a page or a section, add it to the `llms` templates too.

## Talk transcripts

YouTube talks in `data/talks.yaml` open in a player with a synced transcript. To fetch
transcripts for new videos (needs [uv](https://docs.astral.sh/uv/)):

```sh
bin/fetch-transcripts            # fetches only the missing ones
bin/fetch-transcripts --force    # refetches all of them
```

The script fixes common mishearings in the auto-captions, such as names and product names. Add new
ones to `FIXES` at the top of the script.

## Other files

`_old_notes/` holds personal research notes. Hugo does not build them.
