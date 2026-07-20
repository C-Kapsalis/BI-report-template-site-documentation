How to deploy to Vercel
==========================

The site is a static single-page app; nothing here needs a server.

Prerequisites
----------------

- The project builds locally: ``npm run build`` produces ``dist/``.
- A free Vercel account.

Option A: git integration (recommended)
-------------------------------------------

1. Push the project to a git repository (GitHub, GitLab, or Bitbucket).
2. In Vercel: Add New, then Project, and import the repository.
3. Vercel auto-detects Vite. Confirm the defaults: build command
   ``npm run build``, output directory ``dist``.
4. Deploy. Every push to the default branch redeploys automatically.

Option B: CLI, no repository
--------------------------------

::

    npm install -g vercel
    vercel
    vercel --prod

The first ``vercel`` run links or creates the project and accepts the
Vite defaults; ``vercel --prod`` promotes it to production.

The SPA fallback
--------------------

Client-side routing means ``/tutorial`` must serve ``index.html``. The
repository's ``vercel.json`` handles it:

::

    {
      "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
    }

Keep this file at the project root. Without it, deep links and refreshes
on ``/tutorial`` return a 404 error.

Verify the deployment
-------------------------

- The report renders at ``https://<your-app>.vercel.app/``, opening on
  Email Overview.
- ``https://<your-app>.vercel.app/tutorial`` loads directly (this proves
  the fallback works), starting blank with the coach card visible.
- Save a bookmark, then refresh; it persists (``localStorage`` is
  per-browser, and there is no account).

Other static hosts
----------------------

Anything that serves ``dist/`` with an SPA fallback works the same way.
Netlify, for example, expects a ``_redirects`` file containing
``/* /index.html 200``.
