How to swap in your own data
===============================

Replace the fictional demo data with your own exports. No backend is
involved; the "database" is two TypeScript modules.

Where the data lives
------------------------

.. list-table::
   :header-rows: 1

   * - File
     - What it holds
   * - ``src/data/campaigns.ts``
     - One row per campaign send
   * - ``src/data/listHealth.ts``
     - One row per mailing list per month
   * - ``src/data/types.ts``
     - The schema both files must satisfy

The full field-by-field contract is in :doc:`../reference/data-model`.

1. Export your sends
------------------------

From your sending tool (most export CSV per campaign), collect per send:
name, subject, send date, type, list, sent, bounces, opens, clicks,
unsubscribes, complaints, and revenue.

2. Fill in campaigns.ts
---------------------------

Edit the ``raw`` array. You author inputs (``sent``, ``bounces``,
``openRate`` as opens divided by delivered, ``ctor`` as clicks divided by
opens, ``unsubscribes``, ``complaints``, ``revenue``), and the module
expands them into consistent totals, so the funnel arithmetic always
holds. If your export gives raw opens and clicks instead of rates,
either compute the two rates once per row, or replace the expansion at
the bottom of the file with your literal values.

Vendor quirks to respect:

- Complaints are vendor-limited. Some tools report them, some do not. If
  yours does not, leave the field at ``0`` and ignore complaint flags,
  or remove the measure from ``src/data/measures.ts``.
- Opens are inflated by privacy proxies. Import them as-is; the template
  already treats open rate as directional.

3. Fill in listHealth.ts
----------------------------

Per list per month: ``subscribes``, ``unsubscribes``, ``cleaned``, plus
a starting member count per list in ``startMembers``. End-of-month
membership is accumulated automatically. Update ``MONTHS`` if your
window is not August 2025 through July 2026, and the ``TIMEFRAMES``
start months in ``src/data/measures.ts`` to match.

4. Update the dimension catalogs
--------------------------------------

In ``src/data/measures.ts``, make the ``LEGENDS`` values match your
reality: your campaign types and your list names (they must equal the
strings used in the data files, or legend splits will come up empty).
Assign each value a palette ``slot``; keep slots stable so colors follow
entities.

5. Add your brand
---------------------

The template ships unbranded. To put a name on it, edit the report title
in ``src/components/Header.tsx`` (the ``brand-name`` element) and the
page title in ``index.html``.

6. Check the result
-----------------------

::

    npm run dev

Open each built-in bookmark. If a bookmark references a measure or
legend that was removed, edit ``src/state/bookmarks.ts`` accordingly.
Then run ``npm run build``; TypeScript will catch any row that does not
satisfy the schema.
