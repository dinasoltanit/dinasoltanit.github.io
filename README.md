# dinasoltanit.github.io

Personal website of Dina Soltani Tehrani. Plain Jekyll, built by GitHub Pages, with no theme.

## Where things are

| To change… | Edit |
|---|---|
| Home page text and news | `index.html` |
| Research page | `research.md` |
| Papers | one file per paper in `_publications/` |
| Talks | one file per talk in `_talks/` |
| CV page | `cv.html` (papers and talks fill in automatically) |
| Menu | `_data/navigation.yml` |
| Email and profile links | `links:` in `_config.yml` |
| Colors and fonts | top of `assets/css/site.css` |

**Add a paper:** copy a file in `_publications/`. Use `status: published` (with `venue`, `details`, `year`, `url_doi`) or `status: under-review`. Text below the front matter becomes the abstract.

**Add a talk:** copy a file in `_talks/`. `kind: "Invited talk"` or `"Seminar"` puts it under invited talks on the CV; anything else goes under contributed talks.

**PDF CV:** save it as `files/Soltani_Tehrani_CV.pdf` and a download link appears on the CV page.

## Hidden pages

These have `published: false` at the top, so they are kept but not shown. Delete that line to show one again.

- `_portfolio/DBD-Actuator_Prj.md`, `_portfolio/TDA-Movahed-Group.md` (earlier research)
- `_teaching/matlab-aut-f21.md` (MATLAB course, 2021)
- `_posts/2025-12-03-Is-Boeing-really-losing-the-game-to-Airbus.md` (blog post)

## Preview locally

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
