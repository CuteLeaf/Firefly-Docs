# Theme Integration & Performance

This guide covers two related topics: the `suntory-theme` Astro integration (site YAML config validation and page-bundle attachment publication) and the build performance machinery (content-hash pre-check, CI caching, and the frozen performance budget).

## suntory.config.yaml

For a site using the packed theme and the standard starter, keep `suntory.config.yaml` in the project root. The integration requires a nonempty title, a default locale and at least one supported locale. Unknown keys fail the build.

```yaml
site:
  title: My Site          # required, non-empty
  description: About me   # optional
  timeZone: UTC           # optional, default UTC

locales:
  default: en             # lowercase BCP-47 tag (regex-validated)
  supported: [en]         # at least one; each tag validated

content:                  # optional, all defaults shown
  root: content
  posts: content/posts
  pages: content/pages

archive:
  pageSize: 10            # 1–100

feeds:
  limit: 20               # 1–100

taxonomies:
  tags:                   # per-locale labels/slugs for tag terms
    some-tag:
      label: { en: "Some Tag" }
      slug: { en: "some-tag" }

build:
  instant: "2026-01-01T00:00:00Z"   # optional pinned publish instant
```

Remove `devPrivatePreview` and `legacyComments`. They only trigger `CONFIG_REMOVED_KEY` warnings. Preview unpublished posts with `draft: true` in the post frontmatter.

## Page bundle attachments

Keep the post and its assets together under `content/posts/`. A bundle has exactly one entry named **`index.md` or `index.mdx`**. The loader checks case exactly. Variants such as `Index.MD` and `index.markdown` do not create a post, but they still prevent an outer bundle from publishing files in that directory.

For example, place `note.bin` beside `content/posts/group/chapter/index.md` and link to it with `[Notes](note.bin)`. On a site served at the root, the same relative link works in both cases below.

| Post frontmatter | Page URL | Attachment URL |
| --- | --- | --- |
| No explicit slug | `/posts/group/chapter/` | `/posts/group/chapter/note.bin` |
| `slug: hello` | `/posts/hello/` | `/posts/hello/note.bin` |
| `slug: hello` and `lang: zh-CN`, site default `en` | `/zh-CN/posts/hello/` | `/posts/hello/note.bin` |

The output path is `posts/<routeSlug>/<relative-path>`. An explicit `slug` changes the page and attachment paths together. The feed `id` does not set the route. A post's locale is its `lang` field, or the site's default locale when the field is absent. The default locale is served without a prefix and every other locale listed under `locales.supported` is served under `/<locale>/`, so `slug: hello` gives `/posts/hello/` in the default locale and `/zh-CN/posts/hello/` in `zh-CN`; a non-default-locale post is not published at the unprefixed route. Attachment paths never carry the locale segment — an attachment is always `posts/<routeSlug>/<relative-path>` under the site root — so link an attachment from the site root on a non-default-locale page rather than relatively. Preserve subdirectories and match each filename's case in links. On a case-sensitive host, `Note.bin` and `note.bin` are different files.

Markdown files are never copied as attachments. A nested bundle publishes its own files only under its own route. Production builds omit drafts and their attachments. A top-level `private` key always fails the build. Delete boolean `private: false` and replace other values with `draft: true`.

If you see `ATTACHMENT_PROTECTED_SOURCE`, move protected posts outside public bundles or remove symlinks into protected directories. If both index files exist, keep just one or split the posts into separate directories.

## Build performance and CI caching

### Content-hash pre-check

The Suntory repository's Node 22 CI job computes a SHA-256 fingerprint from inputs including source files, content, configuration, toolchain versions, `BASE_URL` and the build instant. A match with the previous manifest makes the build eligible to skip. A missing manifest or changed fingerprint calls for a rebuild. CI records the decision and still runs the full static build.

### Dual Astro caches

CI restores Astro 7's two native caches — the Content Layer data store (`node_modules/.astro/`) and the generated types/sync metadata (`.astro/`) — keyed per OS/Node/SHA. Restoring either cache **never** skips a build by itself; only the content-hash pre-check decides skip vs rebuild, and the caches shorten the rebuild that follows.

### The performance budget

The `Performance_Budget = B` gate (`scripts/perf-budget-gate.mjs`) measures every completed production build against frozen ceilings:

| Metric | Ceiling |
| --- | --- |
| Router JS (shipped bundles) | `0 B` |
| Router CSS delta (`@view-transition` block, gz) | `≤ 1.0 KB` |
| Critical CSS (render-blocking stylesheets, gz union) | `≤ 35 KB` |
| Scale-300 build wall clock | `≤ 30 s` |
| Post HTML median / max (raw bytes) | `≤ 50 KB` / `≤ 150 KB` |
| Determinism diffs / clock leaks | `0` / `0` |

Missing measurements fail closed — a gate that silently passes on absent data would relax the budget. The gate runs in **telemetry mode** in CI while registered baseline debts are open (the counts stay visible in every verdict without blocking unrelated PRs); removing the `--telemetry` flag turns on enforcement, and `--strict-determinism` additionally makes the determinism rows hard failures.

Contributor-facing implications:

- Adding router JavaScript will fail the `0 B` invariant — page transitions are CSS-only (`@view-transition`), see [Page Transitions & Effects](./effects).
- The determinism rows exist because two identical builds must produce byte-identical output; avoid `Math.random()` and wall-clock reads in SSR paths (use the pinned `SUNTORY_BUILD_INSTANT` for publish stamps).
