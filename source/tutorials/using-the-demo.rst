Tutorial: using the demo
===========================

Learn the slicer-to-bookmark workflow by doing it. The in-app version of
this tutorial lives at `/tutorial
<https://bi-report-template-site.vercel.app/tutorial>`_ and coaches a
reader control by control with an animated, spotlight-driven overlay.
This page is the same walkthrough in prose: for reading ahead, for
catching up, and for anyone who cannot or would rather not use a
pointer-driven, animated overlay, including a keyboard or screen-reader
user. It will keep working exactly as written even where the interactive
version's spotlight cannot help.

You will need: nothing installed. Open the live site; there is nothing to
run or deploy for this tutorial. No data knowledge is assumed.

You will learn: how one canvas plus a few slicers replaces a stack of
report pages, and how to save a view of your own as a bookmark.

1. Start blank
------------------

Open ``/tutorial``. Nothing is selected, so the canvas politely says so.
That blankness is the point: everything about to appear is produced by
selections, not hard-coded.

2. Set Bars, the columns
----------------------------

The chart is a combo: clustered columns on the left axis, a line on the
right. Start with the columns. Open the Set Bars slicer at the top left
(it opens with a search box and a list) and pick Emails Sent #, the
volume sent each month.

3. Set Lines, the line
---------------------------

Now the line, drawn on its own right-hand axis so a different scale
reads cleanly against the columns. Open Set Lines and pick Emails
Delivered #, what actually reached an inbox. The chart now shows reach
against delivery, month by month.

4. Plot By and the Timeframe
---------------------------------

Plot By, in the right-hand panel, decides what one point on the chart
means: Email Sent Month for the program view, or Individual Send,
Mailing List, or Campaign Type to slice it differently. When plotting by
month, the Timeframe toggle at the top right (Year, Quarter, Month,
Week, Date) sets how time is bucketed. Try switching Plot By, then set
it back to Email Sent Month.

5. Filter with the slicers
-------------------------------

Below Plot By are two more slicers: Email Sent Date and Mailing List.
They behave like real Power BI slicers: tick and untick values and the
whole page refilters, chart and matrix together. Untick a mailing list
and watch both redraw; tick Select all to clear the filter again. (These
two dimensions come straight off the data: a send's date and its list.)

6. The matrix follows along
--------------------------------

Below the chart is the matrix: every month of email, with sent,
delivered, delivery rate, bounces, bounce rate, and complaints. Click
the plus sign on any month to drill into its individual sends, and use
Set Additional Matrix Measures to add columns like Open Rate % or CTR %.
The Total row always recomputes from the parts, and respects the
slicers.

7. Save it as a bookmark
------------------------------

The view just built answers a question that will come up again next
month. In the bookmark bar, click "Save current view", name it something
that states the question ("Reach vs delivery"), and save. The bookmark
appears as a dashed chip, stored in the browser (``localStorage``); no
account is needed.

8. Click a built-in bookmark
---------------------------------

Now click a built-in view; Engagement is a good one. Watch every slicer
snap to that view's saved selection: Set Bars, Set Lines, Plot By, the
filters, and the matrix all redraw. Nothing navigated; the canvas
changed its mind.

9. Come back to the saved one
-----------------------------------

Click the saved bookmark. Its bars, its line, its Plot By, and its
filters return exactly as they were left.

The lesson
-------------

A bookmark is just a saved pre-selection of the slicers that answers one
recurring marketing question. That is the whole trick: one canvas plus
slicers plus bookmarks replaces a stack of static pages, and every view
stays consistent because they all draw from the same slicers and the
same data.

Next: open the four built-in bookmarks on the report page and read each
one's guide. Then, when ready, :doc:`swap in your own data
<../how-to/swap-in-your-own-data>` or
:doc:`rebuild the template in Power BI <recreate-in-power-bi>`.
