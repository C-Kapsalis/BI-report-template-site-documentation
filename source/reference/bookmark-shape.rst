Bookmark definition shape
============================

A bookmark is a saved pre-selection of the slicers, nothing else.
Defined in ``src/state/bookmarks.ts``.

::

    interface BookmarkDef {
      id: string;
      name: string;
      menuLabel: string;
      description: string;
      selection: Selection;
      showAnnotation?: boolean;
      annotation?: string;
      guideId?: "funnel" | "click" | "list-health" | "revenue";
      builtin: boolean;
    }

    interface Selection {
      barMeasure: MeasureId | null;
      lineMeasure: MeasureId | null;
      grain: "year" | "quarter" | "month" | "week" | "date";
      plotBy: "month" | "send" | "list" | "type";
      matrixMeasures: MeasureId[];
      months: string[] | null;
      lists: ListName[] | null;
      timeframe: "3m" | "6m" | "12m";
    }

In ``BookmarkDef``: ``id`` is unique (custom bookmarks use
``"custom-<timestamp>"``); ``name`` is the display name shown as the
canvas title; ``menuLabel`` is the short label in the hamburger menu, for
example "1, Reach and Delivery"; ``description`` is the one-line promise
shown under the canvas title; ``selection`` is the whole point, detailed
below; ``showAnnotation`` opens the annotation panel when applied;
``annotation`` is the annotation text; ``guideId`` names the paired
topic guide.

In ``Selection``: ``barMeasure`` is Set Bars, the measure drawn as
columns on the left axis; ``lineMeasure`` is Set Lines, the measure
drawn as a line on the right axis; ``grain`` is the Timeframe toggle;
``plotBy`` is the chart dimension; ``matrixMeasures`` are extra columns
appended to the matrix; ``months`` is the Email Sent Date filter, where
``null`` means every month in the timeframe; ``lists`` is the Mailing
List filter, where ``null`` means every list.

Semantics
------------

- Applying a bookmark replaces the entire ``Selection`` and records the
  id as ``activeBookmarkId``. Any subsequent manual slicer change
  detaches the view (``activeBookmarkId`` becomes ``null``); the
  bookmark itself is never mutated.
- Built-in bookmarks are constants (``BUILTIN_BOOKMARKS``); they surface
  in the bookmark bar and the hamburger menu.
- Custom bookmarks are created from the current selection
  (``saveBookmark(name)``) and persisted to ``localStorage`` under the
  key ``report-template.bookmarks.v2``. They are per-browser; there are
  no accounts.
- ``showAnnotation`` and ``annotation`` replicate the "info note"
  pattern: a bookmark can open the canvas with a written observation
  attached (the built-in List Health bookmark does).
- Every slicer is a page filter, so ``months`` and ``lists`` travel in
  the bookmark too: a saved view restores its filters, not just its
  measures and dimension. ``null`` means the filter is wide open (all
  months or all lists).

The four built-in bookmarks
-------------------------------

.. list-table::
   :header-rows: 1

   * - id
     - Name
     - Set Bars
     - Set Lines
     - Plot By
     - grain
     - additional matrix measures
     - timeframe
   * - ``email-overview``
     - Email Overview
     - sent
     - delivered
     - month
     - month
     - none
     - 12m
   * - ``campaign-funnel``
     - Monthly Report
     - delivered
     - revenue
     - month
     - month
     - opens, clicks, revenue
     - 12m
   * - ``the-click``
     - Engagement
     - opens
     - ctor
     - month
     - month
     - openRate, ctr, ctor
     - 12m
   * - ``list-health``
     - List Health
     - listNetChange
     - listMembers
     - list
     - month
     - none
     - 12m

All four leave ``months`` and ``lists`` at ``null`` (no filter). List
Health also sets ``showAnnotation``, with a note about the eroding
legacy segment.
