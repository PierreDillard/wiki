# GPAC Wiki Theme Overrides

## What `overrides/` is

The wiki is built with mkdocs and the mkdocs-material theme. `mkdocs.yml` sets
`custom_dir: overrides`: a file in `overrides/` replaces the theme's file at the same path. For
example, `overrides/partials/header.html` replaces material's header. `main.html` works
differently: it starts with `{% extends "base.html" %}` and only redefines some blocks, the named
parts of a template (`{% block content %}`, `{% block scripts %}`…).

Since 2024, these overrides add a keyword cloud and glossary, a table of contents in the right
sidebar, a feedback block, a Settings menu and a custom 404 page.

One file needs care: `overrides/base.html` is not a small change but a full, frozen copy of
material's main template. That copy hardcodes the names of the theme's CSS and JS files, and these
names change with every theme release. After each upgrade, the pages therefore requested files that
no longer existed, and lost their styles, scripts and search. This is why the theme is pinned to
mkdocs-material 9.5.44 (see "What blocks a theme upgrade").

## Files

| File | What it does |
|---|---|
| `base.html` | Full copy of material 9.5.44's `base.html`, with the wiki's additions inside (zones below). |
| `main.html` | `content` block: only `{{ page.content }}`, which skips material's `content.html` (tags, feedback, page actions). `scripts`, `styles`, `config` blocks: the same as in `base.html`, with the same hardcoded asset names. |
| `partials/header.html` | "GPAC wiki" title, page title, GPAC GitHub link, Settings menu (levels, collapse all, dark mode), preload of `extra.css`. |
| `partials/keywords-cloud.html` | Glossary keyword cloud and its modal. |
| `partials/toc.html` | Material's TOC, with the title inside the icon `<span>`; two rules of `docs/stylesheets/toggle.css` make it display normally. |
| `404.html` | 404 page adapted to the glossary. |

The CSS and JS in `docs/stylesheets` and `docs/javascripts` rely on material's `md-*` classes and on
the ids below.

Six partials were removed because they had no effect: `nav.html`, `toc-item.html`, `search.html`
and `top.html` were identical to material's; `nav-items.html` was never included; `feedback.html`
was only included by material's `content.html`, which `main.html` skips. The built site is unchanged.

## The wiki's additions inside `base.html`

Found with `diff -w -B` against material 9.5.44, located by material's blocks:

1. `site_nav` block, left sidebar: navigation in `#nav-content`; a TOC copy in `#toc-content`,
   hidden on load by `domManipulation.js`; a Nav/TOC button (`#toggle-button`), hidden by
   `toggle.css` and without click handler.
2. `site_nav` block, right sidebar: keyword cloud, TOC, desktop feedback
   (`.md-nav__feedback--desktop`) with a "Contribute" link, and a mobile feedback
   (`.md-feedback--mobile`) inside a `<form hidden>`, never shown.
3. `container` block, before `content`: Edit button (`partials/actions.html`), hidden on the home
   page, `Filters/` and `MP4Box/`.
4. Outside any block, before the "Back to top" button: the mobile feedback shown on narrow screens.
5. Consent form: an `aria-label`, never rendered (`mkdocs.yml` has no `consent` key).
6. `scripts` block: `main.js` loaded as a module. The file also ends with a duplicate `</body>`.

## Known bugs

The fixes are suggestions, not tested.

| Bug | Cause | Possible fix |
|---|---|---|
| On narrow screens, a feedback smiley does nothing (it only turns green on hover). Observed at 375 px. | `main.js` sets up only the first `.md-feedback--mobile`, the hidden one of zone 2. | Remove the hidden one. Then the "Thank you" note also needs a rule in `feedback.css`: material only shows it inside a disabled `<fieldset>`, which the mobile block lacks. |
| `main.js` is loaded twice (inferred, not observed). | Module in the `scripts` block of `main.html`, and `extra_javascript` in `mkdocs.yml`. | Keep one of the two. |
| Nested `<article class="md-content__inner md-typeset">` on every page. | `base.html` wraps the `content` block in this `<article>`, and `main.html` opens another one. | Keep only `{{ page.content }}` in `main.html`. |
| Right TOC wrapped twice. | Zone 2 wraps `partials/toc.html` in `<nav class="md-nav md-nav--secondary">`, which `toc.html` already renders. | Include `partials/toc.html` alone, as material does. |
| Dead Nav/TOC button in the left sidebar. | Zone 1. | Remove the button, the `#toc-content` copy and the code hiding it in `domManipulation.js`. |

## What blocks a theme upgrade

- Hardcoded asset names: `main.0253249f.min.css`, `palette.06af60db.min.css`,
  `bundle.83f73b43.min.js`, `search.6ce7567c.min.js`, in `base.html` and in the `scripts`, `styles`
  and `config` blocks of `main.html`. Each material release renames them (9.8.2 ships `main.57a0d79d`,
  `palette.fb2fffe2`, `bundle.a5f9d56c`, `search.a7633da7`), so the pages lose their styles, scripts
  and search. The 9.5.26 → 9.5.44 upgrade (`b3bdb389`) was done by editing these names by hand. The
  version is pinned in `README.md` and `.github/workflows/.mkdocs-deploy.yml`.
- The way out: move the zones above into blocks of `main.html`, delete `base.html` and the three
  copied blocks of `main.html`, so material writes its own asset names.
- mkdocs-material reaches end of life on 2027-05-05
  ([squidfunk/mkdocs-material#8523](https://github.com/squidfunk/mkdocs-material/issues/8523)), so
  the wiki will have to change theme. Its successor, Zensical (not tested), reads `custom_dir` but
  needs overrides based on mkdocs-material 9.6.18 or later, which excludes this copy of
  `base.html`. It does not support `hooks:`, so `scripts/mkdocs_hooks.py` would not run.
