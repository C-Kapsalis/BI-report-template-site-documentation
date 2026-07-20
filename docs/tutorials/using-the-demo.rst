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
   :alt: The report canvas immediately after opening the tutorial, with no chart or matrix yet, showing an empty-state message because no slicer has a value selected.

3. Set Bars, the columns
----------------------------

The chart is a combo: clustered columns on the left axis, a line on
the right. Start with the columns. Open the Set Bars slicer at the top
left (it opens with a search box and a list) and pick Emails Sent #,
the volume sent each month.

4. Set Lines, the line
---------------------------

Now the line, drawn on its own right-hand axis so a different scale
reads cleanly against the columns. Open Set Lines and pick Emails
Delivered #, what actually reached an inbox. The chart now shows reach
against delivery, month by month.

.. Screenshot to take: after both Set Bars (Emails Sent #) and Set
   Lines (Emails Delivered #) are chosen, showing the combo chart with
   both the columns and the line plotted together. Save as
   docs/_static/screenshots/02-bars-and-lines-set.png.

.. image:: /_static/screenshots/02-bars-and-lines-set.png
   :alt: The combo chart after Set Bars is Emails Sent # and Set Lines is Emails Delivered #, showing monthly columns for sent volume with a line for delivered volume drawn over them.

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
whole page refilters, chart and matrix together. Untick a mailing list
and watch both redraw; tick Select all to clear the filter again.
(These two dimensions come straight off the data: a send's date and
its list.)

.. Screenshot to take: with one Mailing List value unticked (for
   example, unticking "Legacy blog signups"), showing both the chart
   and the matrix redrawn with fewer rows or a visibly smaller total
   than before the filter was applied. Save as
   docs/_static/screenshots/03-slicers-filtered.png.

.. image:: /_static/screenshots/03-slicers-filtered.png
   :alt: The chart and matrix after unticking one mailing list in the Mailing List slicer, both redrawn to reflect only the remaining lists.

7. The matrix follows along
--------------------------------

Below the chart is the matrix: every month of email, with sent,
delivered, delivery rate, bounces, bounce rate, and complaints. Click
the plus sign on any month to drill into its individual sends, and use
Set Additional Matrix Measures to add columns like Open Rate % or
CTR %. The Total row always recomputes from the parts, and respects
the slicers.

.. Screenshot to take: one month expanded (the plus sign clicked) to
   show its individual sends as sub-rows, with Open Rate % or CTR %
   added as an extra column through Set Additional Matrix Measures.
   Save as docs/_static/screenshots/04-matrix-drilldown.png.

.. image:: /_static/screenshots/04-matrix-drilldown.png
   :alt: The matrix with one month drilled down into its individual sends, with an extra measure column (Open Rate % or CTR %) added through Set Additional Matrix Measures.

8. Save it as a bookmark
------------------------------

The view just built answers a question that will come up again next
month. In the bookmark bar, click "Save current view", name it
something that states the question ("Reach vs delivery"), and save.
The bookmark appears as a dashed chip, stored in the browser
(``localStorage``); no account is needed.

.. Screenshot to take: the "Save current view" panel open, with a name
   typed in (for example "Reach vs delivery"), just before clicking
   Save. Save as docs/_static/screenshots/05-save-bookmark.png.

.. image:: /_static/screenshots/05-save-bookmark.png
   :alt: The save-current-view panel with the name "Reach vs delivery" typed in, ready to be saved as a custom bookmark.

9. Click a built-in bookmark
---------------------------------

Now click a built-in view; Engagement is a good one. Watch every
slicer snap to that view's saved selection: Set Bars, Set Lines, Plot
By, the filters, and the matrix all redraw. Nothing navigated; the
canvas changed its mind.

.. Screenshot to take: the full canvas immediately after clicking the
   Engagement bookmark, showing its chart, matrix, and slicer values
   all snapped to that saved view. Save as
   docs/_static/screenshots/06-builtin-bookmark-applied.png.

.. image:: /_static/screenshots/06-builtin-bookmark-applied.png
   :alt: The canvas after clicking the Engagement bookmark, with the chart, matrix, and every slicer snapped to that bookmark's saved selection.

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
