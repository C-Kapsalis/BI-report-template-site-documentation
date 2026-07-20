The one-canvas marketing report
===============================

This guide is written for marketing practitioners, even though it can be easily
expanded to cover the needs of all business functions that identify with the
situation showcased below.

The shallow evangelization of data-driven decision-making
-----------------------------------------------------------

Marketing teams are probably the most deprived inside an organization in terms
of their data expertise and the related support they receive from their
businesses' data or systems teams. This is rather problematic, as marketing
bears the burden of retaining a business's paying clients and attracting new
ones to expand it.

They will often ask their data teams or specialists to build reports for them
according to their needs, and they are then expected to use them to guide
their workflows, spanning tasks across their job description, from daily
chores to high-level, strategic decision-making.

In the favorable scenario, they receive guidance through training, good
documentation, and continuous support as they navigate the data sphere of
their activities. In the bad scenario, they are called to make sense of
reports hosted on Power BI, Looker Studio, or other tools they might have
never touched. Even worse than their possible deficiencies on the technical
level, there are no resources to support them on the domain expertise level,
without which no insight can lead to any impactful decision.

The result is frustrated marketers continuing to make decisions based on
shallow, weak signals that stand out to them. Their efforts are far from
optimal, and their departments get treated as financial black holes, while
their managers remain unable to establish accountability for the budget they
spend.

The solution
---------------

Getting marketing practitioners out of that difficult and often toxic
situation has two parts, not one. The first is implementing a simple,
standardized report template built entirely from ordinary Power BI
structures, a combo chart, a matrix, and a handful of slicers, so that any BI
engineer can build it without inventing anything, and any marketer can learn
it once and reuse that knowledge across every recurring question. The second
is the documentation that carries both of them through it: guides that ease
report consumers into the principles of data visualization and remind them
of the theoretical underpinnings of their position, and a tutorial that
walks an engineer through building the same pattern for real.

The stage for this guide
----------------------------

This guide showcases a battle-hardened, standardized Power BI report template
that can make information easily digestible by non-technical people. The
subject of this adventure is a marketer who runs the email marketing efforts
for a small brand and is called to consume reports built on the output of the
platforms they use.

Goals and outlook
---------------------

The goal is to establish a documentation paradigm in the spirit of
`Diátaxis <https://diataxis.fr/>`_ that makes reading and interpreting
marketing reports a pleasurable, helpful, and impactful practice. This
project is not a tool; it is that documentation paradigm, applied to a
domain where documentation for the end reader is rare: a working Power BI
report pattern, taught the way a well-documented piece of software is
taught. See :doc:`explanation/documentation-paradigm` for why that gap
exists and what this project does about it.

Audience
-----------

This documentation serves two distinct readers, with very different
amounts of it meant for each: :doc:`for-bi-engineers`, who build the
report, and :doc:`for-marketers`, who read it. Each of those pages
gathers everything meant for that reader; see the roadmap below for
the full breakdown.

.. toctree::
   :maxdepth: 1

   explanation/documentation-paradigm
   explanation/one-canvas-philosophy
   for-marketers
   for-bi-engineers
   how-to/swap-in-your-own-data
   how-to/deploy-to-vercel

Reading roadmap
-------------------

If you build the report, read two pages, in order:

#. :doc:`explanation/one-canvas-philosophy`
#. :doc:`tutorials/recreate-in-power-bi`

If you read the report, start at :doc:`for-marketers` and go through it
in order:

#. :doc:`explanation/documentation-paradigm`, for why a report gets
   this kind of documentation at all.
#. :doc:`tutorials/using-the-demo`, to learn the interaction model by
   using it.
#. :doc:`how-to/read-your-email-report`, for the reading order that
   fits what your own data shows.
#. The reference, to look things up in as they come up:
   :doc:`reference/glossary`, :doc:`reference/data-model`,
   :doc:`reference/bookmark-shape`, and
   :doc:`reference/routes-and-components`.
#. The explanation guides behind each built-in view, in any order:
   :doc:`explanation/deliverability-and-send-quality`,
   :doc:`explanation/ctr-vs-ctor`,
   :doc:`explanation/list-health-and-erosion`, and
   :doc:`explanation/campaigns-and-revenue`.

If you are forking this repository to run your own copy of the demo
itself, rather than either reading or building the report it teaches:
:doc:`how-to/swap-in-your-own-data` and :doc:`how-to/deploy-to-vercel`.

Live demo: `try the one-canvas email report
<https://bi-report-template-site.vercel.app/>`_, or take `the coached,
interactive tutorial <https://bi-report-template-site.vercel.app/tutorial>`_
first. The written, prose form of the same tutorial, with screenshots, is
:doc:`tutorials/using-the-demo`.

Source: this documentation lives in `BI-report-template-site-documentation
<https://github.com/C-Kapsalis/BI-report-template-site-documentation>`_,
and the demo application itself lives in `BI-report-template-site
<https://github.com/C-Kapsalis/BI-report-template-site>`_.
