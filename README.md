# Personal-Website

My personal academic website, built with [Jekyll](https://jekyllrb.com/) and hosted on GitHub Pages.

## Where to edit things

| What | File |
|---|---|
| Name, affiliation, email, social links, nav | `_config.yml` |
| Bio and research interests | `index.md` |
| News items | `_data/news.yml` |
| Publications | `_data/publications.yml` (`selected: true` also shows a paper on the home page) |
| Teaching and service | `teaching.md` |
| Profile photo | `assets/img/profile.jpg` (set by `author.avatar` in `_config.yml`) |
| Other pictures | `assets/img/` (web-sized copies, reference as `/assets/img/name.jpg`) |
| Full-resolution originals | `assets/img/originals/` (kept in the repo, but not published on the site) |
| CV | `assets/files/cv.pdf` |
| Colors and fonts | `assets/css/style.css` (the `:root` variables) |

## Preview locally

```bash
jekyll serve --livereload
# then open http://localhost:4000
```

## Deploy to GitHub Pages

1. Push this repo to GitHub. Name it `<username>.github.io` if you want the site at that address.
2. In the repo, go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
3. Set `url` in `_config.yml` to your site's address.
