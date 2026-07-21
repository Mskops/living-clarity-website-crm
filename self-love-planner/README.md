# Self-Love Planner — 11-Page Etsy Set

A warm, painterly-styled printable planner (US Letter, 8.5×11in) built to match the
"Self-Love" reference mood: golden-hour palette (gold, amber, blush rose, sage,
dusty lavender), soft rounded serif titles (Young Serif) paired with clean
sans-serif labels (Outfit), thin rounded-rect borders (8px radius) on every
content block, and a small colored-dot label treatment on every section header.

## Pages (in order)

1. `cover.html` — title page, illustration placeholder frame
2. `welcome.html` — how-to-use intro + what's inside + closing affirmation
3. `yearly.html` — 12 mini month-at-a-glance calendars, muted color per month
4. `monthly.html` — full month grid + monthly goals + monthly gratitude
5. `weekly.html` — 7-day columns + top-3 priorities + habit check-in row
6. `daily.html` — priority, 6 AM–10 PM schedule, to-do, water, meals, mood, notes, gratitude
7. `habit-tracker.html` — 10 habits × 31 days
8. `goals.html` — one main goal, why it matters, action steps, progress bar
9. `gratitude-log.html` — 31 numbered lines, two columns
10. `notes.html` — dot-grid blank page
11. `back-cover.html` — closing illustration placeholder + affirmation

Bundled output: `Self-Love-Planner-Full-Set.pdf` (all 11 pages in order), plus one
standalone PDF per page (`Self-Love-Planner-01-Cover.pdf`, etc.) for anyone who
wants to print a single page.

## About the illustrations

The brief calls for a painterly, hand-illustrated woman in a wildflower field on
the cover, back cover, and as a recurring accent on every page. That kind of
raster illustration is outside what this build environment can generate and
save to disk in one pass (image-gen tool output lives on a CDN this sandbox
can't fetch from, and chat-attached images aren't saved to a local path either).

Two things stand in for it right now:

- **Interior pages** use an original vector botanical motif (sunflower, rose,
  lavender sprig — see the shared `<defs>` block in every file) as the corner
  accent instead of the human figure, so nothing looks like a placeholder.
- **Cover and back cover** use a labeled dashed-frame placeholder showing
  exactly where the illustration goes, at what size and bleed.

To finish the set with the real illustration: drop the final PNG(s) into this
folder (e.g. `self-love/cover-art.png`) and swap the `.hero-frame` background
rule in `cover.html` / `back-cover.html` from the gradient placeholder to
`background:url('cover-art.png') center/cover no-repeat;`, then re-render.
