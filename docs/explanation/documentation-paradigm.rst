A documentation paradigm for an undocumented domain
======================================================

Open-source software gets documented as a matter of course: a README, a
tutorial, a reference, an explanation of why the design is the way it is.
A Power BI report almost never does. A report ships to the people who
have to read it and act on it with nothing beyond the report itself: no
glossary stating what the dimensions and metrics showcased describe or why and how 
they are to be used with each other; no guide on what order to read the visuals in; 
no explanation of the best practice-commanded processes that make up their digital marketing
discipline. The reader is left reverse-engineering the tool's mechanics, with no
equivalent of a tutorial or a glossary to shorten the climb. At the same time, especially
for junior practitioners, they might be struggling with finding out which of their tasks
can be benefited from consuming reports. 

This project treats a report the way a well-run software project treats
its code: as something that deserves a tutorial, how-to guides, a
reference, and an explanation, organized with the same
`Diátaxis <https://diataxis.fr/>`_ discipline this documentation itself
follows. The report and its documentation are one artifact, not two: the
glossary here is the single source of truth for every metric definition
of the example discussed.

Bridging domain expertise and technical fluency
-------------------------------------------------

The intended reader should have real domain expertise but they could also lack it, `as 
a recent study suggests <https://www.adweek.com/brand-marketing/two-thirds-of-american-marketers-would-fail-a-basic-marketing-test/>`_
They need to understand email marketing, deliverability, and what a subject line problem looks like.
In any case, it is supposed that they lack BI fluency: using field parameters, bookmarks, or 
navigating the output of different visuals is not familiar practice to them.

Most BI documentation, on the rare occasions it exists, is written backwards from that: for the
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
  shows and how it can help them with their tasks. See
  :doc:`../how-to/read-your-email-report`.
- A governed reference: one canonical definition per metric and dimension. See
  :doc:`../reference/glossary`.
- An explanation for each built-in bookmark, stating the marketing thinking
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
