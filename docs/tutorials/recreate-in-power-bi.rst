Tutorial: recreate this template in Power BI Desktop
========================================================

This demo is a web replica of a report pattern built natively in Power
BI. This tutorial builds the same interaction model there: one canvas,
field-parameter selectors, bookmarks, and a hamburger menu. Allow about
an hour the first time.

You will need: Power BI Desktop (free), a table of campaign sends, and a
date table. Field parameters are created through Modeling, then New
parameter, then Fields.

1. Model the data
---------------------

Import two tables mirroring the demo's :doc:`data model
<../reference/data-model>`:

- Campaigns: one row per send, with name, subject, sent date, type,
  list, sent, delivered, bounces, opens, clicks, unsubscribes,
  complaints, and revenue.
- Calendar: a standard date table, related to ``Campaigns[Sent Date]``.

Create explicit measures for every number to be reported, including the
rates, computed from sums (``DIVIDE(SUM(clicks), SUM(delivered))``),
never averaged. One measure, one definition, defined once: the Power BI
equivalent of this project's :doc:`glossary rule <../reference/glossary>`.

2. Create the three field parameters
------------------------------------------

The selector model is three field parameters. Name them so they sort
together in the field list; a common convention is an x/y prefix:

- ``x-Plot Specific 1``, the plot axis: the date fields (Month, Quarter,
  Date) plus any other dimension wanted on the x axis.
- ``x-Plot Specific 2``, the legend: Campaign Type, Mailing List, the
  dimensions a chart can split by. Include a blank entry (a placeholder
  measure) so "no legend" is a selectable state.
- ``y-Plot Specific``, the measures: every reporting measure, with a
  display name and sort order per entry. The parameter's generated table
  has three columns (display name, field reference, order); add a
  grouping column (for example "funnel", "rates", "list") so the slicer
  can group entries.

3. Build the single canvas
--------------------------------

One report page, using three ordinary Power BI visuals; if you have not
built these before, Microsoft's own documentation covers each one
precisely and is worth reading alongside this step:

- A `line and clustered column chart
  <https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-combo-chart>`_:
  x-axis from ``x-Plot Specific 1``, legend from ``x-Plot Specific 2``,
  values from ``y-Plot Specific``. (Power BI will happily put counts and
  rates on two y-axes; to avoid a dual axis, as this web demo does,
  build two stacked visuals instead, one per unit family, sharing the x
  axis.)
- A `matrix
  <https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-matrix-visual>`_:
  rows from campaign name, values from the same ``y-Plot Specific``
  parameter.
- Three `slicers
  <https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-slicers>`_,
  one per field parameter (the measures slicer set to multi-select),
  plus a relative-date slicer.

Changing a slicer now redraws both visuals. That is the whole engine.

4. Add bookmarks
--------------------

Set the slicers to a view worth returning to (say, delivered versus
revenue by month), then use View, then Bookmarks, then Add. In the
bookmark's options keep Data checked (it captures slicer state) and give
it a question-shaped name ("Monthly Report"). Repeat per recurring
question. Add a Bookmark navigator (Insert, then Buttons, then
Navigator) for a clickable bookmark bar.

5. Build the hamburger menu
---------------------------------

The menu is the selection-pane show and hide trick:

1. Insert a rectangle panel plus a button list of the channels and views
   along the left edge; group them in the Selection pane.
2. Create a bookmark named "menu open" with the group visible, and
   "menu closed" with it hidden. In both, untick Data (these bookmarks
   control visibility only, never slicers).
3. Insert a menu button whose action applies "menu open", and a close
   button inside the panel that applies "menu closed".
4. Each menu entry's action applies one of the data bookmarks; submenu
   entries can live in their own group with its own open and close pair.

6. Check it against the demo
----------------------------------

Open the `live demo <https://bi-report-template-site.vercel.app/>`_ side
by side and verify the behaviors match: selectors drive both visuals,
bookmarks snap all selectors at once, and the menu opens, applies a
view, and closes. If a bookmark unexpectedly changes filters that were
not intended, revisit which bookmarks capture Data and which only
capture Display.

Before you ship it
----------------------

Getting the mechanism right is not the same as getting the report
right. The three field parameters, the axis assignments, the
benchmarks drawn on the chart, all of that content belongs to the
domain, not the tool. Before handing the report back, sit down with the
marketing team (or whichever function you built it for) and walk the
glossary and the built-in views together; a mechanically correct report
still fails its reader if the wrong measure sits on the wrong axis.

That hand-off is the whole job. The rest of this site, the glossary,
the reading-order guide, the explanation pages, is written for the
person reading the report, not the person who built it.
