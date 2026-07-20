Tutorial: using the demo
===========================

Learn the slicer-to-bookmark workflow by doing it. There are two ways
to take this tutorial:

- This simulated Power BI report page, reached through the Tutorial
  link on the live report, coaches you control by control with an
  animated, spotlight-driven overlay. This is the fastest way to feel
  the pattern working.
- This page is the same walkthrough in prose, with a screenshot at
  every step: for reading ahead, for catching up, and for a reader
  using a keyboard or screen reader, who cannot use the interactive
  version's pointer-driven spotlight. It keeps working exactly as
  written regardless.

You will need: nothing installed. Open the live site; there is nothing
to run or deploy for this tutorial. No data knowledge is assumed.

You will learn: how one canvas plus a few slicers replaces a stack of
report pages, and how to save a view of your own as a bookmark.

1. Open the tutorial page
-------------------------------

Open `the live report <https://bi-report-template-site.vercel.app/>`_
and click Tutorial in the top right, next to Report. That link is
what switches the same canvas into its coached, spotlight-driven mode.

.. image:: /_static/screenshots/00-click-tutorial-link.png
   :alt: The live report's top navigation bar, with Report, Tutorial, Info, and Guides links, and the Tutorial link is the one to click.

2. Start blank
------------------

Nothing is selected, so the canvas politely says so. That blankness is
the point: everything about to appear is produced by selections, not
hard-coded.

.. Screenshot to take: the tutorial page immediately after step 1,
   before touching any control, showing the canvas's "nothing
   selected" empty state. Save as
   docs/_static/screenshots/01-blank-canvas.png.

.. image:: /_static/screenshots/01-blank-canvas.png
   :alt: The report canvas immediately after opening the tutorial, with Set Bars and Set Lines both at (None), showing a "No measures selected" message in the chart and a "Nothing to show in the matrix" message below it.

3. Set Bars, the columns
----------------------------

The chart is a combo: clustered columns on the left axis, a line on
the right. Start with the columns. Open the Set Bars slicer at the top
left (it opens with a search box and a list) and pick Emails Sent #,
the volume sent each month.

4. Set Lines, the line
---------------------------

Now the line, drawn on its own right-hand axis so a genuinely different
scale, a percentage against a raw count, reads cleanly on its own. Open
Set Lines and pick Emails Delivery Rate %, the health of the
deliverability gate. The chart now shows volume against the gate,
month by month.

.. image:: /_static/screenshots/02-bars-and-lines-set.png
   :alt: The combo chart after Set Bars is Emails Sent # and Set Lines is Emails Delivery Rate %, showing monthly columns for sent volume with a line for the delivery rate drawn over them.

5. Plot By and the Timeframe
---------------------------------

Plot By, in the right-hand panel, decides what one point on the chart
means: Email Sent Month for the program view, or Individual Send,
Mailing List, or Campaign Type to slice it differently. When plotting
by month, the Timeframe toggle at the top right (Year, Quarter, Month,
Week, Date) sets how time is bucketed. Try switching Plot By, then set
it back to Email Sent Month.

6. Filter with the slicers
-------------------------------

Below Plot By are two more slicers: Email Sent Date and Mailing List.
They behave like real Power BI slicers: tick and untick values and the
whole page refilters, chart and matrix together. Untick Select all in
Email Sent Date, then tick just August 2025 and September 2025: the
chart narrows to those two months. Tick Select all again to clear the
filter. Mailing List works the same way, one tick or untick at a time.

.. image:: /_static/screenshots/03-slicers-filtered.png
   :alt: The chart narrowed to only August and September 2025 after unticking Select all and ticking just those two months in the Email Sent Date slicer.

7. The matrix follows along
--------------------------------

Below the chart is the matrix: every month of email, with sent,
delivered, delivery rate, bounces, bounce rate, and complaints. Set
Drilldown Matrix Dimensions controls whether it shows Email Sent
Month, Individual Send, both (click the plus sign on a month to expand
it), or neither, a totals-only row. Set Additional Matrix Measures adds
columns like Open Rate % or CTR %. The Total row always recomputes
from the parts, and respects the slicers.

.. image:: /_static/screenshots/04-matrix-drilldown.png
   :alt: The matrix with August 2025 expanded into its individual sends as sub-rows, with both Email Sent Month and Individual Send selected in Set Drilldown Matrix Dimensions.

8. Save it as a bookmark
------------------------------

The view just built answers a question that will come up again next
month. In the bookmark bar, click "Save current view", name it
something that states the question ("Reach vs delivery"), and save.
The bookmark appears as a dashed chip, stored in the browser
(``localStorage``); no account is needed.

.. image:: /_static/screenshots/05-save-bookmark.png
   :alt: The "Save current view" panel open next to the built-in bookmarks, with a name typed into the highlighted input field, ready to save as a custom bookmark.

9. Click a built-in bookmark
---------------------------------

Now click a built-in view; Engagement is a good one. Watch every
slicer snap to that view's saved selection: Set Bars, Set Lines, Plot
By, the filters, and the matrix all redraw. Nothing navigated; the
canvas changed its mind.

10. Come back to the saved one
------------------------------------

Click the saved bookmark. Its bars, its line, its Plot By, and its
filters return exactly as they were left.

The lesson
-------------

A bookmark is just a saved pre-selection of the slicers that answers
one recurring marketing question. That is the whole trick: one canvas
plus slicers plus bookmarks replaces a stack of static pages, and
every view stays consistent because they all draw from the same
slicers and the same data.

Next: open the four built-in bookmarks on `the live report
<https://bi-report-template-site.vercel.app/>`_ and read
:doc:`../how-to/read-your-email-report` for the reading order that
fits what each one shows, or look up any term as it comes up in the
:doc:`../reference/glossary`.
