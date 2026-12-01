# borlaugg.github.io

Personal academic website of Rishabh Ravi, built with Jekyll on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template and served by GitHub Pages at https://borlaugg.github.io.

## Where things live

| What | Where |
| --- | --- |
| Home / About page | `_pages/about.md` |
| Publications | `_publications/*.md` (one file per paper; needs a valid `date`) |
| Teaching | `_teaching/*.md` |
| Header links | `_data/navigation.yml` |
| Sidebar profile, site settings | `_config.yml` |
| PDFs (CV, reports) | `assets/` |

## Running locally

```bash
bundle install
bundle exec jekyll serve -l -H localhost   # http://localhost:4000
```

Or with Docker: `docker compose up`.

## License

Template code is MIT-licensed; see `LICENSE`.
