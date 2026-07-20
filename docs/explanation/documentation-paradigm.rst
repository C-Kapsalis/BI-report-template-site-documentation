A documentation paradigm for an undocumented domain
======================================================

Open-source software gets documented as a matter of course: a README, a
tutorial, a reference, an explanation of why the design is the way it is.
A Power BI report almost never does. A report ships to the people who
have to read it and act on it with nothing beyond the report itself: no
glossary stating what CTOR means or why it exists alongside CTR, no guide
on what order to read the visuals in, no explanation of why a benchmark
that holds for one send says nothing about a month of sends. The reader
is left reverse-engineering the tool's mechanics and the domain's
judgment calls at the same time, with no equivalent of a tutorial or a
glossary to shorten the climb.

This project treats a report the way a well-run software project treats
its code: as something that deserves a tutorial, how-to guides, a
reference, and an explanation, organized with the same
`Diátaxis <https://diataxis.fr/>`_ discipline this documentation itself
follows. The report and its documentation are one artifact, not two: the
glossary here is the single source of truth for every metric definition,
and the in-app glossary and selector hints restate it rather than
maintaining a second, competing definition.

Bridging domain expertise and technical fluency
-------------------------------------------------

The intended reader has real domain expertise: they understand email
marketing, deliverability, and what a subject line problem looks like.
What they do not have is BI fluency: field parameters, bookmarks, or why
a particular control exists on the canvas at all. Most BI documentation,
on the rare occasions it exists, is written backwards from that: for the
analyst building the report, not the person reading it. This project
inverts the order deliberately. The primary reader is the marketer with
no data team; the person adapting the template or rebuilding it in Power
BI is served, but second.

The report layout carries the same discipline as the documentation
around it. One canvas, three selectors, and bookmarks replace what would
otherwise be a growing stack of static pages, each one drifting slightly
out of step with the others. Adding a new recurring question costs one
bookmark; it does not cost a page that someone now has to keep in sync
forever. See :doc:`one-canvas-philosophy` for the full case.

What this looks like applied to a report
-------------------------------------------

- A tutorial that teaches the interaction model by using it: `an
  interactive, coached walkthrough
  <https://bi-report-template-site.vercel.app/tutorial>`_ in the app,
  and a written companion page with a screenshot at every step,
  :doc:`../tutorials/using-the-demo`, for a reader using a keyboard or
  screen reader, or returning later to check one step.
- How-to guides written to branch on what a reader's own data actually
  shows, not as one linear checklist, because two readers looking at two
  different reports are rarely solving the same problem. See
  :doc:`../how-to/read-your-email-report`.
- A governed reference: one canonical definition per metric, each stated
  with the unit of judgment it is valid for, so a per-send benchmark can
  never quietly get applied to a monthly aggregate. See
  :doc:`../reference/glossary`.
- An explanation for each built-in view, stating the marketing thinking
  behind it, not just the mechanics of the chart. See
  :doc:`deliverability-and-send-quality`,
  :doc:`ctr-vs-ctor`, :doc:`list-health-and-erosion`, and
  :doc:`campaigns-and-revenue`.

A future direction
--------------------

The same principle, that a report's state should be legible to a
reader who cannot parse a chart visually, points past documentation
and into the report itself. A planned companion tool would
connect to a reader's own Power BI workspace, fetch a report's current
state, and read it aloud: the natural extension of treating the matrix
table in this project as the accessible alternative to the chart, applied
to a live tenant rather than a demo. It does not exist yet; it is worth
naming here because it is the same idea carried one step further.
