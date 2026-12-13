# 主题集成与性能

本指南覆盖两个相关主题：`suntory-theme` Astro 集成（站点 YAML 配置校验与 Page Bundle 附件发布）和构建性能机制（内容哈希预检、CI 缓存与冻结的性能预算）。

## suntory.config.yaml

使用主题压缩包和标准起始项目时，请保留项目根目录下的 `suntory.config.yaml`。站点标题不能为空，必须指定默认语言和至少一种支持的语言。未知配置项会导致构建失败。

```yaml
site:
  title: 我的站点          # 必填，非空
  description: 关于我      # 可选
  timeZone: UTC           # 可选，默认 UTC

locales:
  default: zh-cn          # 小写 BCP-47 标签（正则校验）
  supported: [zh-cn]      # 至少一个；每个标签都校验

content:                  # 可选，以下为默认值
  root: content
  posts: content/posts
  pages: content/pages

archive:
  pageSize: 10            # 1–100

feeds:
  limit: 20               # 1–100

taxonomies:
  tags:                   # 标签词条的多语言 label/slug
    some-tag:
      label: { zh-cn: "某个标签" }
      slug: { zh-cn: "some-tag" }

build:
  instant: "2026-01-01T00:00:00Z"   # 可选，固定发布时刻
```

请删除 `devPrivatePreview` 和 `legacyComments`。这两项只触发 `CONFIG_REMOVED_KEY` 警告，不影响运行。要在开发时预览未发布的文章，请在文章头部设置 `draft: true`。

## 文章目录与附件

将文章和附件放在 `content/posts/` 下的同一个目录中。每个文章目录只能有一个入口，文件名必须是 **`index.md` 或 `index.mdx`**，大小写必须完全匹配。`Index.MD` 和 `index.markdown` 等变体不会被加载为文章，但仍会阻止外层文章发布该目录内的文件。

例如，将 `note.bin` 放在 `content/posts/group/chapter/index.md` 旁边，在正文中使用 `[笔记](note.bin)`。站点部署在根路径时，下面两种情况都可以使用同一个相对链接。

| 文章头部字段 | 页面地址 | 附件地址 |
| --- | --- | --- |
| 未指定 slug | `/posts/group/chapter/` | `/posts/group/chapter/note.bin` |
| `slug: hello` | `/posts/hello/` | `/posts/hello/note.bin` |
| `slug: hello` 和 `lang: zh-CN`，站点默认 `en` | `/zh-CN/posts/hello/` | `/posts/hello/note.bin` |

附件输出路径为 `posts/<routeSlug>/<相对路径>`。指定 `slug` 后，页面与附件的路径一起改变。订阅条目的 `id` 不决定路由。文章的语言由其 `lang` 字段决定；未设置时使用站点默认语言。默认语言的路由不带前缀，`locales.supported` 中列出的其他每种语言均在 `/<locale>/` 前缀下提供服务，因此 `slug: hello` 在默认语言下为 `/posts/hello/`，在 `zh-CN` 下为 `/zh-CN/posts/hello/`；非默认语言的文章不会发布在无前缀的路由上。附件路径从不包含语言段——附件始终在站点根下的 `posts/<routeSlug>/<相对路径>`——因此在非默认语言页面上应从站点根链接附件，而不是使用相对路径。链接要保留子目录结构，文件名大小写必须与原文件一致。在区分大小写的主机上，`Note.bin` 和 `note.bin` 是不同的文件。

Markdown 文件不会作为附件复制。嵌套文章的附件只按自己的路由发布。生产构建不输出草稿及其附件。顶层 `private` 无论取何值都会阻止构建。布尔值为 `false` 时删除该字段，其他情况改为 `draft: true`。

遇到 `ATTACHMENT_PROTECTED_SOURCE` 时，请将受保护的文章移出公开文章目录，或删除指向受保护目录的符号链接。如果两个入口文件同时存在，请只保留一个，或把两篇文章分放在不同目录中。

## 构建性能与 CI 缓存

### 内容哈希预检

Suntory 仓库的 Node 22 CI 任务根据源码、内容、配置、工具链版本、`BASE_URL` 和构建时刻等输入计算 SHA-256 指纹。指纹与上次构建清单一致时，预检会标记为可跳过构建。清单缺失或指纹变化时需要重新构建。CI 记录判断结果后仍会执行完整的静态构建。

### 双 Astro 缓存

CI 恢复 Astro 7 的两个原生缓存 — Content Layer 数据存储（`node_modules/.astro/`）与生成的类型/同步元数据（`.astro/`）— 按 OS/Node/SHA 作为键。恢复任一缓存**本身永远不会跳过构建**；只有内容哈希预检决定跳过还是重建，缓存只是缩短随后的重建。

### 性能预算

`Performance_Budget = B` 门禁（`scripts/perf-budget-gate.mjs`）对每次完成的生产构建按冻结上限测量：

| 指标 | 上限 |
| --- | --- |
| Router JS（发布包） | `0 B` |
| Router CSS 增量（`@view-transition` 块，gz） | `≤ 1.0 KB` |
| 关键 CSS（渲染阻塞样式表，gz 并集） | `≤ 35 KB` |
| Scale-300 构建墙钟 | `≤ 30 s` |
| 文章 HTML 中位数 / 最大值（原始字节） | `≤ 50 KB` / `≤ 150 KB` |
| 确定性差异 / 时钟泄漏 | `0` / `0` |

缺失的测量直接失败 — 对缺失数据静默放行的门禁等于放宽预算。在注册的基线债务关闭之前，CI 中门禁以**遥测模式**运行（计数在每次判定中可见，但不阻塞无关 PR）；移除 `--telemetry` 旗标即开启强制模式，`--strict-determinism` 会额外把确定性行变成硬失败。

对贡献者的直接影响：

- 新增 router JavaScript 会触发 `0 B` 不变量失败 — 页面过渡是纯 CSS（`@view-transition`），见[页面过渡与特效](./effects)。
- 确定性行的存在是因为两次相同输入的构建必须产出字节一致的输出；避免在 SSR 路径使用 `Math.random()` 和墙钟读取（发布时刻戳使用固定的 `SUNTORY_BUILD_INSTANT`）。
