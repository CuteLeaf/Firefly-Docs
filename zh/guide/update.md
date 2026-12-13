# 升级与回滚

## Suntory 主题包 {#suntory}

使用 Suntory 起始项目的站点请通过安装包升级。下方的 Git 合并和手动覆盖步骤仅适用于 Firefly 源码模板。

### 升级步骤

1. 保留上一版 `suntory-theme` 压缩包。按相对路径记录 `content/**`、`data/**`、`public/**`、`suntory.config.yaml`、`astro.config.mjs` 和 `src/content.config.ts` 中每个文件的哈希值。这些文件归用户所有，主题包绝不会覆盖它们。
2. 使用站点的包管理器安装新版压缩包。手动修改文件前，对比安装前后的路径和哈希值，两者必须完全一致。
3. 构建前请[迁移旧文章](./password)。顶层 `private` 无论取何值都会阻止构建。布尔值为 `false` 时删除该字段，其他情况改为 `draft: true`。先把敏感内容移到站点之外，再删除 `password`、`passwordHint` 和 `encrypted`。保留任一字段都会阻止构建。
4. 从 `suntory.config.yaml` 删除 `devPrivatePreview` 和 `legacyComments`。这两个配置项只会触发 `CONFIG_REMOVED_KEY` 警告，不影响运行。未知配置项会导致构建失败。
5. 重新构建，检查一篇已发布文章、对应的订阅条目及其媒体链接。

### 回滚

为区分手动修改和安装包造成的变化，回滚前请再次记录上述文件的路径和哈希值。重新安装上一版压缩包，再与回滚前的记录逐项对比。如有差异，请先查明原因再重新构建。重装主题包会保留你手动做的修改。

## Firefly 源码模板

本指南介绍如何将 Firefly 模板更新到最新版本。

## 更新方式

### 方法一：Git 合并（推荐）

如果你是通过 `git clone` 获取的项目，可以通过 Git 拉取上游更新。

#### 1. 添加上游仓库

如果还没有添加过上游仓库：

```bash
git remote add upstream https://github.com/CuteLeaf/Firefly.git
```

#### 2. 拉取最新代码

```bash
git fetch upstream
```

#### 3. 合并更新

```bash
git merge upstream/master
```

#### 4. 解决冲突

如果出现合并冲突，通常发生在你修改过的配置文件上。手动解决冲突后：

```bash
git add .
git commit -m "merge: update Firefly theme"
```

::: tip
建议只修改 `src/config/` 目录下的配置文件和 `src/content/` 目录下的内容文件，尽量不要修改主题核心文件，这样更新时冲突会比较少。
:::

### 方法二：手动覆盖

如果 Git 合并冲突太多或者你做了大量自定义修改：

1. 备份你的配置文件和内容：
   - `src/config/` — 所有配置文件
   - `src/content/` — 文章和页面内容
   - `public/` — 静态资源（图片、字体等）

2. 下载最新版本的 Firefly

3. 将备份的文件还原到对应目录

4. 重新安装依赖：

```bash
pnpm install
```

5. 启动开发服务器，检查是否有报错：

```bash
pnpm dev
```

## 更新后检查

更新完成后，建议检查以下内容：

1. **配置文件兼容性**：新版本可能新增了配置项，查看仓库的 commit 记录了解变更
2. **类型检查**：如果 TypeScript 报错，说明配置文件的类型定义可能有变化，参照类型定义补充新增的必填字段
3. **依赖更新**：运行 `pnpm install` 确保依赖是最新的
4. **本地预览**：运行 `pnpm dev` 在本地预览，确认页面渲染正常
5. **构建测试**：运行 `pnpm build` 确认构建没有错误
