# JPBs-CV: Maintenance Guide

- Site: https://fibrou.github.io/JPBs-CV/
- Project folder: `~/jpbs-filing-cabinet/00-personal/vita/JPBs-CV`
- Data: `cv-app-test/cv.db`, a SQLite database that holds every entry on the CV

## How changes are made

All maintenance goes through Claude, working in this project folder. Don't
edit the database, the Shiny editors, the page files or the PDF by hand.

The reason is that one change usually touches several places at once. A new
appointment, for example, has to reach the PDF CV, the CV page, the About
page's list of current appointments and the Teaching page, and the
institution's name has to be spelled the same way in every table. Claude
makes the change in the database, rebuilds the PDF and the site on this
machine, checks both, and only then publishes. Doing it by hand skips those
checks, and that is how inconsistencies such as "SUNY - Empire" next to
"SUNY Empire State University" crept in.

The Shiny editors (`app.R`, `publications_editor.R`) are still in the folder
and still work, but they are no longer the normal route.

## How to ask for a change

1. Open Claude Code in the project folder. In Orca, that is the **main**
   workspace for JPBs-CV.
2. Say what you want in plain words, with the facts that belong on the CV.
   For example:
   - "Add a visiting professorship at X, Oulu, Finland, from July 2026 to
     present. I developed and taught AI for Business at MA level, Fall 2026."
   - "Add my new paper in the Journal of Y, 2027, with co-authors A and B."
   - "My Rutgers teaching ended in 2020."
   - "Update the Google Scholar numbers: 1,234 citations, h-index 15,
     i10-index 20."
3. Claude makes the change, rebuilds everything, checks the PDF and the
   site, publishes, and tells you what changed and the commit it was saved
   under. GitHub Pages takes a minute or two to show it; hard-refresh with
   Ctrl+Shift+R.

If you want to see a change before it goes live, say "preview first". Claude
then builds it locally and shows you screenshots before publishing.

Claude can't invent facts. Titles, dates, course levels and terms, co-authors
and Scholar figures have to come from you or from your files. When something
is unclear, Claude asks or looks in your filing cabinet before writing it.

## What is on the site

| Page | What it shows | Where the content comes from |
|------------|----------------------------------|----------------------------------|
| About | Biography, current appointments, credentials, metrics, map | Mostly written in `index.qmd`; metrics from the database and `scholar_metrics.yml` |
| Research | Publications and activity; working papers | The database |
| Teaching | Approach, recent course development, courses taught, pedagogical presentations | The database, except the Approach paragraph |
| CV | The PDF CV, plus summaries of positions, education, publications | The database |

The PDF CV (`jpbDataDrivenCV.pdf`) is built from the same database, so the
PDF and the site always agree.

## The Teaching page

Most of the Teaching page is built from the database, so adding to the CV
adds to the page as well. Its sections work like this:

- **Approach** is a fixed paragraph written in `teaching.qmd`. Ask Claude to
  change the wording.
- **Recent Course Development** lists every appointment line that begins
  with "Developed", "Redeveloped" or "Taught", for example "Developed and
  taught AI for Business, MA level (Fall 2026; offered again in 2027)".
  Current appointments come first.
- **Courses Taught** lists the `COURSES TAUGHT ---` line kept for each
  long-term appointment. When teaching ended before the appointment did, the
  line carries its own years, as in `COURSES TAUGHT (1997 - 2020) --- ...`,
  and the page shows those years instead of the appointment's.
- **Pedagogical Presentations** lists the teaching talks in the order they
  are stored, newest first, so new ones go at the top.

## Things that need your input

**Google Scholar numbers.** Scholar has no public API, so total citations,
h-index and i10-index can't be fetched. Read them off your Scholar profile
and give them to Claude; they go in `scholar_metrics.yml`.

**CrossRef citation counts.** These are fetched automatically. Ask Claude to
refresh them a few times a year.

## When something goes wrong

These are mostly for Claude, but they are worth knowing.

**The PDF fails to build with a missing `.sty` file.** A LaTeX package is
missing. The template needs `sourcesans`, which this laptop's 2023 TeX Live
lacked; it was added to `~/texmf` in November 2026. On a new machine, the
quickest fix is installing TinyTeX in R (`tinytex::install_tinytex()`),
which fetches missing packages on its own.

**Git says `index.lock` exists.** Nextcloud syncs this folder, including
git's internal files, and once kept bringing back an old lock file.
`publish.sh` clears a stale lock automatically.

**Files you deleted or moved come back.** In November 2026 the Nextcloud
server had a stale permission record for this folder that refused every
removal. A server rescan of `00-personal/vita` fixed it. If it happens again,
the same rescan should fix it (`occ files:scan --path=fibrou/files/<folder>`
on the server).

**Two machines.** The laptop and the desktop both sync this folder. Make
changes from one machine at a time, and let Nextcloud finish syncing before
switching.

**The site looks unchanged after publishing.** GitHub Pages can take a few
minutes. Hard-refresh the page (Ctrl+Shift+R).

Old CV material is kept in `../../vita-archive/`, outside this folder.

## Files

| File | What it is |
|------|-----------|
| `cv-app-test/cv.db` | The database. Everything comes from here. |
| `CLAUDE.md` | Instructions Claude reads at the start of every session here |
| `publish.sh` | Rebuilds the PDF and site and publishes them |
| `index.qmd`, `research.qmd`, `papers.qmd`, `teaching.qmd`, `cv.qmd` | The five website pages |
| `_quarto.yml`, `custom-cv.scss` | Site menu, colours and fonts |
| `jpbDataDrivenCV.Rmd` | The PDF CV's layout (vitae, awesome-cv style) |
| `awesome-cv.cls`, `fonts/` | LaTeX template and fonts for the PDF |
| `cv-app-test/scripts/data_from_db.R` | Loads the database for the PDF |
| `scholar_metrics.yml` | Google Scholar numbers |
| `fetch_citations.R` | Refreshes CrossRef citation counts |
| `app.R`, `publications_editor.R` | The old Shiny editors, kept but not used |
| `_site/` | The built website. Generated; never edit it. |

The built site is published to the `gh-pages` branch of the GitHub
repository, which is what GitHub Pages serves. The `main` branch holds the
source, the database and the PDF. Git history keeps every earlier version of
the database, so each publish doubles as a backup, and any change can be
undone.

*Last updated: December 2026*
