The one-canvas email report
=============================

This documentation is written for one primary reader: a marketer who runs
email for a small brand and has no data team. Every page states what the
reader will get from it in its first lines; jargon is defined once, in the
glossary, and reused consistently everywhere else. A secondary reader, the
person adapting this template to their own data or rebuilding it in Power
BI, is served by the how-to and reference sections.

This project is not a tool. It is a documentation paradigm, in the spirit
of `Diátaxis <https://diataxis.fr/>`_, applied to a domain where
documentation for the end reader is rare: a working Power BI report
pattern, taught the way a well-documented piece of software is taught. See
:doc:`explanation/documentation-paradigm` for why that gap exists and what
this project does about it.

Suggested reading order for a first visit: the explanation piece for the
why (:doc:`explanation/one-canvas-philosophy`), then the tutorial to learn
by doing, then how-to guides when there is a job to finish, then reference
when something needs to be looked up.

.. toctree::
   :maxdepth: 1

   explanation/documentation-paradigm
   explanation/one-canvas-philosophy
   tutorials/using-the-demo
   tutorials/recreate-in-power-bi
   how-to/read-your-email-report
   how-to/swap-in-your-own-data
   how-to/deploy-to-vercel
   reference/glossary
   reference/data-model
   reference/bookmark-shape
   reference/routes-and-components
   explanation/deliverability-and-send-quality
   explanation/ctr-vs-ctor
   explanation/list-health-and-erosion
   explanation/campaigns-and-revenue

Live demo: `try the one-canvas email report
<https://bi-report-template-site.vercel.app/>`_. The interactive tutorial
lives at `bi-report-template-site.vercel.app/tutorial
<https://bi-report-template-site.vercel.app/tutorial>`_; the written,
prose form of the same walkthrough is :doc:`tutorials/using-the-demo`.
