# CodeRabbit review instructions

These instructions shape how CodeRabbit reviews pull requests in this repo.

> **Where CodeRabbit reads them (2026):** the version-controlled config is
> `.coderabbit.yaml` at the repo root — that is the file CodeRabbit actually
> loads for hosted reviews. This `coderabbit-ai.md` is the legacy filename the
> task references; keep the two in sync. If they ever disagree, `.coderabbit.yaml`
> wins (see https://docs.coderabbit.ai/configuration/file).

## Rules

- **This is a redirect-stub site.** Every page (`index.html`, `privacy.html`,
  `compare.html`) 301-redirects to `https://hellodelorus.com/point-translate/...`.
  The real content lives on the hellodelorus.com domain, not in this repo.
- **Keep the three redirect mechanisms in lockstep** on each page: the
  `<meta http-equiv="refresh">` URL, the `<script>location.replace(...)</script>`
  URL, and the `<link rel="canonical">` URL must all point to the SAME
  destination. A mismatch is a bug.
- **Flag drift:** any redirect target that leaves the
  `hellodelorus.com/point-translate/` path, or any stub that renders real content
  instead of redirecting, is a regression.
- **Do not break the SEO/verification files:** `robots.txt`, `sitemap.xml`, and
  `google4669d4a278617438.html` (Google Search Console verification) must keep
  their exact paths and content.
- **Keep comments concise:** one short line per finding, point at the exact line,
  no filler, no restating the diff.
