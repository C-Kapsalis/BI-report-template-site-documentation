How to find which mailing lists to clean
============================================

A dirty list costs more than a bad send; it damages the sender
reputation every list shares. This walks through finding which segment
needs cleaning before it drags down deliverability for every list.

1. Check the Email Overview bookmark for a bounce or complaint spike
--------------------------------------------------------------------

Look at the Email Complaints # column in the matrix for any month. A flagged send
usually points at one list. Use the Mailing List slicer to isolate it
and confirm: a hard bounce rate climbing while volume holds steady is
list hygiene lapsing, and a complaint rate at or above 0.1% of
delivered is urgent on its own.

2. Check the List Health bookmark for erosion on the same segment
-----------------------------------------------------------------

Open the List Health bookmark and read Net Change by list. A segment
that loses members every month, especially one where the loss
concentrates rather than spreading evenly, is a sourcing problem: that
audience never wanted this mail, and no amount of resending fixes it.

3. Tell the two failure modes apart
-----------------------------------

- Bounces and complaints climbing with no unsubscribe pattern: a
  hygiene problem. Remove hard bounces and any address flagged by a
  spam-trap hit, then resume normal sending to what remains.
- Steady erosion with unsubscribes concentrated in one segment, and no
  bounce spike: a sourcing problem. Retire the segment, or run exactly
  one clearly labeled winback and let it go either way; do not keep
  resending to it.
- Both at once, as in a purchased or scraped list: retire the segment.
  A list growing faster than acquisition explains predicts this same
  pattern before it even shows up as a bounce problem.

4. Act, then verify
-------------------

After cleaning or retiring a segment, confirm the fix on the next
send: delivery rate should return above ninety-five percent and the
complaint rate should drop toward zero. If it does not, the list was
not the only cause; check authentication (SPF, DKIM, DMARC) next.

The full reasoning behind each signal is in
:doc:`../explanation/deliverability-and-send-quality` and
:doc:`../explanation/list-health-and-erosion`. Definitions for every
term used here are in the :doc:`../reference/glossary`.
