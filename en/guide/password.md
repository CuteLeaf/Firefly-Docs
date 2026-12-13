# Post visibility and encryption removal

Suntory no longer encrypts posts, prompts for a password or decrypts content. **Move sensitive articles and their attachments outside the published content tree before editing the frontmatter.** Anyone with the URL can read a published post, even if it is missing from lists or search.

## Migrate legacy posts

The build rejects these keys and never migrates posts automatically.

| Top-level frontmatter | What to do |
| --- | --- |
| `private: false` (boolean) | Delete the key. Even this value stops the build. |
| `private` with any other value | Replace it with `draft: true` to prevent publication. |
| `password`, `passwordHint`, `encrypted` | Any of these stops the build. Keep protected files outside the site until you decide what can be shared. Remove all three keys before returning a post to the content tree. |

## Choose visibility

All three flags default to `false`. To preview a post without publishing it, set `draft: true` in its frontmatter.

| Flag | Effect |
| --- | --- |
| `draft: true` | Preview in development. Production builds omit the post and its attachments. |
| `unlisted: true` | The direct URL works. Production lists, feeds and indexes omit the post. |
| `noindex: true` | The page and on-site listings remain visible. Sitemaps, feeds, search and LLM text exports omit the post. |

See [Upgrading and rolling back](./update#suntory) for the package upgrade procedure.
