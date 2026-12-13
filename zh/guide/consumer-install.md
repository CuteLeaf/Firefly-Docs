# 安装与配置 Suntory 主题包

本指南介绍如何使用 `suntory-theme` 压缩包搭建独立站点。请准备主题仓库中的 `starter/` 目录，以及在该仓库中用 `npm pack` 生成的配套压缩包。压缩包不包含起始项目。

## 准备新站点

将 `starter/` 中的全部内容复制到一个新目录，后续操作均在新目录中进行。请保留起始项目的依赖，包括 Astro、`@astrojs/svelte`、Svelte 和 `yaml`。

1. 在 `astro.config.mjs` 中，将 `https://example.test` 替换为站点的绝对网址，保留原有集成配置。
2. 在根目录的 `suntory.config.yaml` 中填写非空的站点标题，指定默认语言和至少一种支持的语言。语言标签使用小写。下面是一份最小配置。

```yaml
site:
  title: Suntory Starter
locales:
  default: en
  supported:
    - en
```

文章的语言由其头部 `lang` 字段决定；未设置时使用站点默认语言。默认语言的路由不带 URL 前缀，`locales.supported` 中列出的其他每种语言均在 `/<locale>/` 下提供服务。当 `default` 为 `en` 且 `supported` 包含 `zh-CN` 时，设置了 `lang: zh-CN` 的文章发布在 `/zh-CN/posts/<slug>/`，而不是无前缀的路由。

未知的 YAML 配置项会导致构建失败。如有 `devPrivatePreview` 和 `legacyComments`，请删除。这两项已移除，只会触发警告。开发时要预览草稿，请在文章头部设置 `draft: true`。

### 部署到子路径

起始项目将 Astro 的 `base` 设为 `process.env.BASE_URL ?? "/"`。站点部署在域名根路径时，无需设置 `BASE_URL`。如果部署在 `/blog/` 下，请在构建环境中将 `BASE_URL` 设为 `/blog/`。此时，设置了 `slug: hello` 的文章地址为 `/blog/posts/hello/`。

## 安装与构建

任选一种包管理器，将示例路径替换为本地压缩包的实际路径。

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

## 只维护一份内容

保留起始项目的 `src/content.config.ts`。它将内容集合指向站点根目录下的 `content/`。源码模板指南中的 `src/content/` 路径不适用于主题包站点。

| 站点路径 | 用途 |
| --- | --- |
| `content/posts/` | 存放 Markdown 和 MDX 文章。带附件的文章目录只保留一个入口文件 `index.md` 或 `index.mdx`，大小写必须完全匹配。附件放在入口文件旁边。 |
| `content/pages/` | 存放 `about.md` 等独立页面。 |
| `data/` 和 `public/` | 分别存放站点数据和公开的静态文件。 |

这些目录以及站点的 `suntory.config.yaml`、`astro.config.mjs` 和 `src/content.config.ts` 均归用户所有，主题包绝不会覆盖它们。
