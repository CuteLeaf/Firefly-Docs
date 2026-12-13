# Install and configure the Suntory theme package

Use this guide to build a separate site with the packed `suntory-theme` package. You need the contents of `starter/` from the theme repository and a matching tarball produced there with `npm pack`. The starter is separate from the tarball.

## Prepare a clean site

Copy the contents of `starter/` into a new directory. Work from that directory for the rest of this guide. Keep the starter's dependencies, including Astro, `@astrojs/svelte`, Svelte and `yaml`.

1. In `astro.config.mjs`, replace `https://example.test` with your site's absolute URL. Keep the starter's integrations.
2. In the root `suntory.config.yaml`, give the site a nonempty title and specify a default locale and at least one supported locale. Use lowercase locale tags. A minimal configuration follows.

```yaml
site:
  title: Suntory Starter
locales:
  default: en
  supported:
    - en
```

A post's locale is its `lang` frontmatter field, or the site's default locale when the field is absent. The default locale is served without a URL prefix; every other locale listed under `locales.supported` is served under `/<locale>/`. With `default: en` and `zh-CN` in `supported`, a post with `lang: zh-CN` is published at `/zh-CN/posts/<slug>/`, not at the unprefixed route.

Unknown YAML keys fail the build. Remove the obsolete `devPrivatePreview` and `legacyComments` settings if present. They only produce warnings. Use `draft: true` in post frontmatter for development previews.

### Hosting under a subpath

The starter sets Astro's `base` to `process.env.BASE_URL ?? "/"`. Leave `BASE_URL` unset for a site at the domain root. For a site under `/blog/`, set `BASE_URL` to `/blog/` in the build environment. A post with `slug: hello` then appears at `/blog/posts/hello/`.

## Install and build

Choose one package manager. Replace the example path with the path to your local tarball.

### npm

```sh
npm install /path/to/suntory-theme-6.17.0.tgz
npm run build
```

### pnpm

```sh
pnpm add /path/to/suntory-theme-6.17.0.tgz
pnpm run build
```

## Keep one content tree

Keep `src/content.config.ts` from the starter. It points the collections at the site's top-level `content/` directory. The `src/content/` paths in source-template guides belong to a different setup.

| Site path | What goes here |
| --- | --- |
| `content/posts/` | Markdown and MDX posts. For a bundle, place attachments beside a single `index.md` or `index.mdx` with that exact spelling. |
| `content/pages/` | Standalone pages such as `about.md`. |
| `data/` and `public/` | Site data and public static files, respectively. |

The theme package never overwrites these directories or your site's `suntory.config.yaml`, `astro.config.mjs` or `src/content.config.ts`.
