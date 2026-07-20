The one-canvas philosophy
===========================

Why this template is one page with selectors and bookmarks, instead of
many report pages.

The traditional marketing report is a stack of static pages: one for the
funnel, one for trends, one for the list, one per channel. Every page is
hand-built, every page drifts out of date separately, and every new
question means a new page. Teams end up with forty pages, six of which
anyone opens.

This template inverts that. There is exactly one canvas, a combo chart
and a matrix, and everything it shows is decided by three field-parameter
slicers:

.. list-table::
   :header-rows: 1

   * - Slicer
     - Role
     - Example values
   * - Set Bars
     - The measure drawn as columns (left axis)
     - Emails Sent #, Delivered #, Opens #
   * - Set Lines
     - The measure drawn as a line (right axis)
     - Delivered #, Open Rate %, CTOR %, Revenue
   * - Plot By
     - What one point on the chart means
     - Email Sent Month, Individual Send, Mailing List, Campaign Type

A "page" in the old model becomes a bookmark in this one: a saved
pre-selection of the slicers (plus the time grain and filters) that
answers one recurring question. "Is deliverability slipping?" is answered through the 
"Email Overview" bookmark. "Is the list growing or churning?" is answered by "List
Health".

What this buys you
---------------------

**Consistency by construction.** Every view draws from the same
selectors, the same aggregation rules, the same data. There is no way for
the "funnel page" and the "trend page" to disagree, because they are the
same page.

**Questions stay cheap.** A new recurring question costs a bookmark,
thirty seconds, not a new report page. A one-off question costs nothing
at all: set the selectors, read, move on.

**Visualization guardrails live in one place.** Because all reading flows through one
canvas, the canvas can encode judgment. For example, the main plot of this this 
template utilizes a secondary axis to avoid forcing different units onto one
scale. Build a rule once and every view inherits it.

The trade-offs, honestly
---------------------------

A single canvas cannot do bespoke layouts; a cohort triangle or an
annotated executive summary still deserves its own page. And the pattern
depends on discipline in the catalogs: selectors are only trustworthy if
each measure has one canonical definition (this project keeps them in the
:doc:`../reference/glossary`) and the aggregation rules are right (for example,
rates need to be recomputed from summed parts, never averaged).

The pattern comes from professional BI practice. In Power BI it is built
with field parameters, bookmarks, and the selection pane, and a reader
can :doc:`rebuild it there themselves <../tutorials/recreate-in-power-bi>`.
But the idea is tool-agnostic: separate the questions (bookmarks) from
the machinery (one canvas), and both get better.

Whose judgment this needs
-----------------------------

Building the canvas is a BI engineer's job; deciding what belongs on it
is not. It is a marketing judgment call to list the measures that should 
lie under each selector and the dimensions they can be filtered or 
broken down by.  This template only stays trustworthy if the engineer
building it gets that judgment from the marketing team rather than
guessing. Treat the :doc:`glossary <../reference/glossary>` as the brief
to build to, and go back to marketing for anything it does not cover.
