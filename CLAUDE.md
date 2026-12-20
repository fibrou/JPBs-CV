# JPBs-CV: notes for Claude

John maintains his CV and website only by asking Claude. Make every change
yourself, end to end; don't send him to the Shiny editors. Read
`JPBs-CV_Maintenance_Guide.md` for how the project fits together.

## Routine for any change

1. Change the content where it lives. CV entries live in
   `cv-app-test/cv.db` (SQLite); edit it with `sqlite3`. Page text that is
   not in the database lives in the `.qmd` files.
2. Entries print in stored (rowid) order, newest first. To put a new entry
   at the top of a table, rebuild the table in the order you want inside a
   transaction.
3. Keep names consistent across tables. Search every table before adding an
   institution, and use the full name (for example "SUNY Empire State
   University").
4. Rebuild locally with `./publish.sh --local`. Check the PDF with
   `pdftotext -layout jpbDataDrivenCV.pdf -` and the affected pages in
   `_site/`. Screenshot with headless Chrome when layout changed.
5. Publish with `./publish.sh "Short description"`. That commits, pushes
   `main` and publishes `gh-pages`. If John asked for a preview first, stop
   after step 4 and show him.
6. Report what changed, where it appears, and the commit.

## Conventions

- Appointments: `lt_work` (long-term) and `st_work` (short-term/visiting).
  One row per bullet; every row repeats institution, dates and location.
- Teaching page (`teaching.qmd`): lines beginning "Developed", "Redeveloped"
  or "Taught" appear under Recent Course Development. "COURSES TAUGHT ---"
  lines appear under Courses Taught; add "(YYYY - YYYY)" after "COURSES
  TAUGHT" when teaching ended before the appointment did.
- Pedagogical presentations: `pedagogy_presentations` (title, detail, year).
- Google Scholar numbers come from John and go in `scholar_metrics.yml`.
- Don't invent facts. Ask John, or look in `~/jpbs-filing-cabinet`, for
  titles, dates and course details.
- Follow John's writing rules in `~/.claude/CLAUDE.md` for any text on the
  site or in the CV.
