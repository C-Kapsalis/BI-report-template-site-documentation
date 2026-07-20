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

This documentation serves two distinct readers, with different needs from
it.

Marketers, who read the report
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The primary reader needs to understand how to read and act on the report,
not how to build it. Every page states what this reader will get from it in
its first lines; jargon is defined once, in the glossary, and reused
consistently everywhere else. This reader is served by the tutorial
(learning the interaction model by using it), the how-to guides (a reading
order that branches on what their own data shows), the reference glossary
(one definition per metric, each stated with its unit of judgment), and the
four explanation guides (the marketing thinking behind each built-in view).

Engineers, who build it
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The secondary reader is a data or BI engineer implementing this pattern for
real, in their own Power BI tenant. This reader does not need a restatement
of what a line and clustered column chart, a matrix, or a slicer is;
`Microsoft's own documentation
<https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-combo-chart>`_
already covers those precisely. What they need is a worked walkthrough of
assembling those ordinary building blocks into this specific pattern: three
field parameters, one canvas, bookmarks, a hamburger menu. That is exactly
what :doc:`tutorials/recreate-in-power-bi` provides, with the live demo as a
working reference to build against and check the result.

Building the report correctly is necessary but not sufficient. Every
judgment call that makes the report actually useful, the metric definitions,
the benchmarks, which unit belongs on which axis, belongs to the domain
expert, not the engineer. An engineer implementing this pattern should treat
the glossary and the reading-order how-to guide as the brief to build to,
and go back to their marketing team, or whichever business function they are
serving, to fill any gap those pages do not cover, rather than guessing.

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
