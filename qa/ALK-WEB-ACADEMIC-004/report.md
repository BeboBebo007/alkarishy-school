# ALK–WEB–ACADEMIC–004 — QA report

- Branch: `development/alk-web-academic-001`
- Base commit: `68eb3f776336829f944aa4d8f96bedc8a3fc44a4`
- Scope: 19 HTML pages × 3 languages (57 page-language variants requested).
- Static/local checks: 271 passed, 0 failed.

## Scope results

The 19 HTML routes match the sitemap. Static HTML, link, localization-block, asset, JavaScript-syntax, font-reference, radar-markup, founder-image-reference, navigation-language handling, metadata-source and Zenodo-loader checks are recorded in `audit.json`. Local HTTP responses were checked for each page.

## Not completed

Cloud Browser access to the environment-local server was blocked. The browser policy disallowed bypassing that block through a different browser surface. Therefore no rendered visual QA or actual screenshots were captured. The following remain unverified:
- Rendered visual inspection in Cloud Browser
- 57 page-language UI render pairs
- desktop/mobile viewport inspection
- Amiri computed-font/render confirmation
- radar animation and contrast in rendered page
- navigation clicks and footer display
- live Zenodo API response/fallback behavior
- actual desktop/mobile screenshots

## Confirmed fixes in the development working tree

- Internal `.html` links now retain the selected language when the source href includes `./` or an existing query string.
- Every localized page with `data-alk-lang` now sets the document `lang` and text direction, including pages whose language sections are not direct children of `<main>`.
- Added source description metadata to 13 pages; the shared script now localizes title and description for Arabic, English and German.
- Removed an HTML element embedded in the license page title.

The Zenodo links and cached-loader source are present, but live Zenodo availability was not tested. No site deployment or merge was performed.
