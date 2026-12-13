# Upgrading and rolling back

## Suntory theme package {#suntory}

Use the tarball procedure for a site built from the Suntory starter. The Git and manual instructions below apply only to the Firefly source template.

### Prepare the upgrade

1. Keep the previous `suntory-theme` tarball. Record a hash for each user-owned file, keyed by relative path, across `content/**`, `data/**`, `public/**`, `suntory.config.yaml`, `astro.config.mjs` and `src/content.config.ts`. The theme package never overwrites these files.
2. Install the newer tarball with your site's package manager. Compare the paths and hashes before making any manual edits. They must be identical.
3. [Migrate legacy posts](./password) before building. Any top-level `private` stops the build. Delete boolean `private: false` and replace all other values with `draft: true`. Move sensitive content outside the site before removing `password`, `passwordHint` or `encrypted`. Each key blocks the build.
4. Remove `devPrivatePreview` and `legacyComments` from `suntory.config.yaml`. Both produce a `CONFIG_REMOVED_KEY` warning and have no effect. Unknown configuration keys fail the build.
5. Rebuild and check a published article, its feed entry and its media URLs.

### Roll back

Record the current file paths and hashes again so you can distinguish your edits from package changes. Reinstall the previous tarball, then compare the same user-owned trees against this snapshot. Stop and investigate any difference before rebuilding. Reinstalling the package leaves your manual edits in place.

## Firefly source template

This guide covers how to update the Firefly template to the latest version.

## Update Methods

### Method 1: Git Merge (Recommended)

If you obtained the project via `git clone`, you can pull upstream updates through Git.

#### 1. Add Upstream Remote

If you haven't added the upstream remote yet:

```bash
git remote add upstream https://github.com/CuteLeaf/Firefly.git
```

#### 2. Fetch Latest Code

```bash
git fetch upstream
```

#### 3. Merge Updates

```bash
git merge upstream/master
```

#### 4. Resolve Conflicts

If merge conflicts occur (usually in config files you've modified), resolve them manually:

```bash
git add .
git commit -m "merge: update Firefly theme"
```

::: tip
It's recommended to only modify files in `src/config/` (configuration) and `src/content/` (content). Avoid modifying core theme files to minimize conflicts during updates.
:::

### Method 2: Manual Override

If Git merge conflicts are too many or you've made extensive customizations:

1. Back up your files:
   - `src/config/` — all configuration files
   - `src/content/` — posts and page content
   - `public/` — static assets (images, fonts, etc.)

2. Download the latest version of Firefly

3. Restore your backed-up files to the corresponding directories

4. Reinstall dependencies:

```bash
pnpm install
```

5. Start the dev server and check for errors:

```bash
pnpm dev
```

## Post-Update Checklist

After updating, check the following:

1. **Config compatibility**: New versions may add config options. Check the repository's commit history for changes
2. **Type checking**: TypeScript errors may indicate changed type definitions — add any new required fields based on the type definitions
3. **Dependencies**: Run `pnpm install` to ensure dependencies are up to date
4. **Local preview**: Run `pnpm dev` to preview locally and confirm pages render correctly
5. **Build test**: Run `pnpm build` to confirm the build succeeds without errors
