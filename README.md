# Personal-Website

My personal academic website, built with [Jekyll](https://jekyllrb.com/) and hosted on GitHub Pages.

## Where to edit things

| What | File |
|---|---|
| Name, affiliation, emails, profile links, nav | `_config.yml` |
| Bio and research interests | `index.md` |
| News items | `_data/news.yml` |
| Publications | `_data/publications.yml` (`type`: journal / conference / review / preprint; `selected: true` shows it on the home page) |
| Talks | `_data/talks.yml` |
| Awards | `_data/awards.yml` |
| Teaching | `_data/teaching.yml` |
| Profile photo | `assets/img/profile.jpg` (set by `author.avatar` in `_config.yml`) |
| Other pictures | `assets/img/` (web-sized copies, reference as `/assets/img/name.jpg`) |
| Full-resolution originals | `assets/img/originals/` (local only: ignored by git, never uploaded) |
| CV | `assets/files/cv.pdf`, then set `author.cv` in `_config.yml` |
| Colors and fonts | `assets/css/style.css` (the `:root` and `[data-theme="dark"]` variables) |

## Preview locally

```bash
jekyll serve --livereload
# then open http://localhost:4000
```

## Deploy to GitHub Pages

1. Push this repo to GitHub. Name it `<username>.github.io` if you want the site at that address.
2. In the repo, go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
3. Set `url` in `_config.yml` to your site's address.

## Image credits

- `assets/img/logos/umich-urop.png`: UROP, University of Michigan (provided by site owner).
- `assets/img/logos/umich-blockm.svg`: University of Michigan Block M, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Michigan_Wolverines_logo.svg) (public domain).
- `assets/img/logos/ergonosis.svg`: Ergonosis Inc. tile, drawn for this site in the style of ergonosis.tech (site owner's company).

Logos are trademarks of their institutions and are used here only to identify affiliations.
