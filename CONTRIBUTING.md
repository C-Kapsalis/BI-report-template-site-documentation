# Contributing

This repository documents a report built in a separate project,
[`BI-report-template-site`](https://github.com/C-Kapsalis/BI-report-template-site). It
does not have its own design opinions to argue over, so contributions here are narrow
and mechanical by design.

## What contributions are for

- Grammar, spelling, and typo fixes.
- Broken links, whether internal (`:doc:` references) or external.
- Keeping this documentation in coordination with the application repository: a renamed
  control, a changed bookmark, a new route, a new screenshot needed, or a step that no
  longer matches what the live report actually does.

## What contributions are not for

This is not the place to propose a different explanation of the reporting pattern, a
different audience split, or a different structure for the site. Those decisions follow
from the pattern itself, as built and reasoned about in the application repository; if
something here reads as wrong on that level, open an issue there first.

## Before opening a pull request

- Check the change against the live report at
  [bi-report-template-site.vercel.app](https://bi-report-template-site.vercel.app/) and
  its [tutorial](https://bi-report-template-site.vercel.app/tutorial); a documentation
  fix that does not match current behaviour just trades one inaccuracy for another.
- Keep the writing style consistent with the rest of the site: US English, no
  contractions other than "isn't" and "aren't," no em dashes, sentence-case headings.
- Build locally (`make run`) and confirm the page renders before submitting.
