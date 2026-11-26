# hping666.github.io

Personal homepage of Heng Ping: <https://hping666.github.io>

Built with [Academic Pages](https://github.com/academicpages/academicpages.github.io) (Jekyll, MIT license) and
deployed by GitHub Actions (`.github/workflows/jekyll.yml`) on every push to `main`.
In the repository settings, **Settings → Pages → Build and deployment → Source** must be **GitHub Actions**.

## Where things live

| What | File |
|---|---|
| Publications (title, authors, venue, links, BibTeX, `selected` for the About page) | `_data/publications.yml` |
| Publication thumbnails | `images/pubs/<key>.png` |
| News | `_data/news.yml` |
| About page (bio, education, internship, awards) | `_pages/about.md` |
| Talks, service, mentoring, hobbies | `_pages/misc.md` |
| CV (linked from the menu) | `files/Heng_Ping_CV.pdf` |
| Sidebar (photo, links) and site title | `_config.yml` (`author:` section) |
| Menu | `_data/navigation.yml` |
| Extra styles | end of `assets/css/main.scss` |

To add a paper: put its figure in `images/pubs/`, add an entry to `_data/publications.yml`, commit and push.
