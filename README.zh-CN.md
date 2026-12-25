<div align="center">

# Snippet Palette Next

面向 Obsidian 1.8.7+ 的紧凑、可停靠文本片段调色板插件：纯文字彩色标签、单击保持焦点插入、支持拖动与键盘排序。

[![Release][badge-release]][releases]
[![CI][badge-ci]][workflow-verify]
[![Obsidian][badge-obsidian]][obsidian]
[![Platform][badge-platform]][manifest]
[![License][badge-license]](./LICENSE)

[English](./README.md) | **简体中文**

[核心特性](#核心特性) · [界面预览](#界面预览) · [安装与上手](#安装与上手) · [AI Agent 安装](./docs/agent-setup.md) · [隐私与数据](#隐私与数据透明度) · [常见问题](#常见问题) · [许可证](#许可证)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/screenshots/zh/palette-dark.png">
  <img src="./docs/screenshots/zh/palette-light.png" alt="Snippet Palette Next 停靠在 Obsidian Markdown 笔记旁，展示自动换行布局下的纯文字彩色片段标签" width="920">
</picture>

<p align="center"><em>停靠在 Markdown 笔记侧边的片段面板（在浏览器中使用仓库真实的 <code>styles.css</code>、UI 组件、Obsidian 标准主题变量与合成示例片段渲染）。</em></p>

> [!IMPORTANT]
> **社区插件目录状态与实现来源声明：** Snippet Palette Next **尚未被 Obsidian 社区插件目录收录**，也不宣称获得原作者认可或构成严格意义上的“洁净室（clean-room）”实现。与 [Ribbon Snippets](https://github.com/mriechers/obsidian-ribbon-snippets) 及早期项目的关系与边界详见 [PROVENANCE.md](./PROVENANCE.md)。

---

## 核心特性

- **纯文字标签与稳定底色** — 可选 `灰色`、`蓝色`、`绿色`、`橙色`、`粉色`、`紫色` 或 `自动`。自动底色由片段的固定 ID（`key`）哈希生成，重新排序或筛选都不会导致按钮变色。
- **三种可停靠布局** — 支持在 **自动换行标签**（`tiles`）、**单列**（`stack`）与 **横向单行**（`strip`）之间切换，可将面板标签拖入任意侧栏或分栏。
- **默认收起的搜索框** — 平时保持界面紧凑；点击搜索图标展开并按标题不区分大小写筛选，按 `Esc` 收起、清空筛选词并把焦点还给搜索按钮。
- **单击插入且保留编辑焦点** — 通过 `WeakRef` 记录最近活动的 Markdown 编辑器（不会复活已关闭分栏），鼠标单击即可插入并恢复输入焦点。触控按住保留滚动手势，仅在触发 `click` 时插入。
- **三种插入位置与换行控制** — 支持插入到 **光标或选区**、**开头，属性之后**（跳过开头的完整 YAML Frontmatter `---`…`---`/`...`，兼容可选 UTF-8 BOM）或 **笔记末尾**；自动匹配 `\r\n` / `\n`，不额外追加末尾空行。开启 **跳过重复片段** 后，若笔记中已出现片段非空第一行则跳过插入。
- **紧凑设置页与事务式保存** — 点击标题或编辑按钮打开独立的 **保存 / 取消** 弹窗，仅在保存时串行写入磁盘，写入失败自动回滚并保留草稿。**拖动手柄**支持鼠标与触控、边缘自动滚动及 `Esc` 取消；行尾上/下按钮和键盘（`↑` / `↓`、`Home`、`End`）在筛选状态下同样基于完整列表锚点排序。
- **中英双语与动态命令** — 随 Obsidian 语言自动选择 **简体中文**（`zh`、`zh-cn`、`zh-sg`、`zh-hans`）或 **English**；设置页显示当前安装版本，并为每个片段动态注册可搜索的命令面板指令。

### 实测构建体积与检查结果

在 `main` 分支（`ab97a83`，Node.js `v26.7.0`，macOS）上运行 `npm run verify` 的实测数据：

| 指标 | 实测值 | 说明 |
| --- | ---: | --- |
| `dist/main.js` | `33,371` 字节（约 32.6 KB） | 单文件 CommonJS 产物，`obsidian` 设为外部依赖 |
| `dist/styles.css` | `4,755` 字节（约 4.6 KB） | 所有样式均限定在 `.spn-*` 作用域内 |
| `dist/manifest.json` | `322` 字节 | 插件 ID：`snippet-palette-next`，`minAppVersion`：`1.8.7` |
| 运行时总计（`main.js` + `manifest.json` + `styles.css`） | `38,448` 字节（约 37.5 KB） | Release 另含 `LICENSE`（`1,063` 字节，总计 `39,511` 字节） |
| 运行时 npm 依赖 | `0` | 运行时 API 由 Obsidian 提供 |
| 自动化验证 | `33 / 33` 通过 | `tsc --noEmit`、`eslint src`（0 错误，1 条建议）、`node --test`、`esbuild` |

---

## 界面预览

<table>
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./docs/screenshots/zh/layouts-dark.png">
        <img src="./docs/screenshots/zh/layouts-light.png" alt="Snippet Palette Next 展示展开搜索的自动换行标签、单列布局和横向单行布局">
      </picture>
      <p align="center"><em>三种布局对比（<code>tiles</code> 展开搜索、<code>stack</code> 单列与 <code>strip</code> 横向单行）。</em></p>
    </td>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./docs/screenshots/zh/settings-dark.png">
        <img src="./docs/screenshots/zh/settings-light.png" alt="Snippet Palette Next 紧凑设置列表与独立的保存/取消编辑弹窗">
      </picture>
      <p align="center"><em>紧凑设置列表（带拖动手柄）与独立的「保存 / 取消」编辑弹窗。</em></p>
    </td>
  </tr>
</table>

<p align="center"><em>以上预览图均在浏览器中使用仓库真实的 <code>styles.css</code>、UI 组件类、Obsidian 标准浅色/深色主题变量与纯合成示例片段渲染，并非截取自运行中的 Obsidian 实机窗口。</em></p>

---

## 安装与上手

> [!NOTE]
> **Release `1.0.0` 与当前 `main` 分支差异：** 最新标签版本 `1.0.0`（提交 `c715dde`）发布于以下三项 `main` 提交之前：移除图标选项改为纯文字标签（`29de9c4`）、保留编辑焦点并支持首击插入（`246c1c7`）、避免插入时追加多余换行（`ab97a83`）。在下一版本标签发布前，如需这些更新，可从 `main` 自行构建（见下方 **从源码构建与验证** 折叠栏）。

### 使用 AI Agent 安装（推荐）

将下面这段话复制给你的 AI Agent（如 Antigravity、Codex、Cursor），并把 `<vault-path>` 替换为你的笔记库目录：

```text
请按 https://github.com/Jaaayden/obsidian-snippet-palette-next 的 docs/agent-setup.md 将 Snippet Palette Next 安装到我的 Obsidian 笔记库 "<vault-path>"。若存在旧目录请先备份，不要读取或覆盖其他插件的 data.json，并在完成后只读核对安装文件。
```

完整步骤、前提条件与安全边界详见 [docs/agent-setup.md](./docs/agent-setup.md)（英文版）。

### 手动安装

| 环境 | 要求 / 文件 | 说明 |
| --- | --- | --- |
| Obsidian（桌面端与移动端） | `1.8.7` 及以上（`isDesktopOnly: false`） | 自动化测试基于 `jsdom` 模拟环境，移动端触控体验仍需在实机上验证 |
| Release 产物 | `main.js`、`manifest.json`、`styles.css` | 从 [GitHub Releases][releases] 下载（可选：`LICENSE`） |
| 插件安装目录 | `<vault>/.obsidian/plugins/snippet-palette-next/` | 使用全新插件 ID `snippet-palette-next` |

1. 从 [GitHub Releases][releases] 下载 `main.js`、`manifest.json`、`styles.css`（或从 `main` 构建后取 `dist/` 中的这三个文件）。
2. 将它们放入 `<vault>/.obsidian/plugins/snippet-palette-next/`。
3. 重载 Obsidian，打开 **设置 → 第三方插件（Community plugins）**，启用 **Snippet Palette Next**。
4. 点击左侧边栏图标或在命令面板运行 **Snippet Palette Next: 打开调色板**，将面板标签拖动到任意侧栏或分栏。
5. 先打开一篇处于**编辑模式**的 Markdown 笔记，再点击片段标签插入（也可在命令面板运行 **Snippet Palette Next: 插入 \<标题\>**）。

> [!WARNING]
> **从旧版插件迁移提醒：** 插件启动时**不会**自动读取或导入旧版 `data.json`。替换旧版前，请先备份旧插件目录与 Obsidian 配置，再显式转换数据；**不要**直接把旧版 `data.json` 覆盖到 `snippet-palette-next/` 目录（遇到不支持的格式时插件会弹出错误提示并拒绝覆盖原有数据）。

<details>
<summary><strong>从源码构建与验证</strong></summary>

需要 Node.js `^22.22.2 || ^24.15.0 || >=26.0.0`。CI（`.github/workflows/verify.yml`）覆盖 `ubuntu-latest`（Node 22、24、26）、`windows-latest`（Node 24）与 `macos-15-intel`（Node 24）。

```bash
git clone https://github.com/Jaaayden/obsidian-snippet-palette-next.git
cd obsidian-snippet-palette-next
npm ci
npm run verify
```

构建产物输出在 `dist/`（含 `main.js`、`manifest.json`、`styles.css`、`LICENSE`）。将前三个文件复制到 `<vault>/.obsidian/plugins/snippet-palette-next/` 即可。

维护者发版方式：同步更新 `manifest.json`、`package.json`、`versions.json` 中的版本号后，推送**不带 `v` 前缀**的同名 Git tag（例如 `1.0.1`）。`.github/workflows/release.yml` 会带 `RELEASE_VERSION` 校对运行 `npm run verify`，并将 `dist/` 中的四个产物发布到 GitHub Release。

</details>

<details>
<summary><strong>键盘与指针操作一览</strong></summary>

| 场景 | 操作 | 效果 |
| --- | --- | --- |
| 面板搜索 | 点击搜索图标 | 展开筛选框并自动聚焦 |
| 面板搜索 | <kbd>Esc</kbd> | 收起搜索框、清空筛选词，并将焦点还给搜索图标 |
| 设置行手柄 | 鼠标/触控拖动 | 显示插入线并在容器边缘 35px 内自动滚动（超过 5px 阈值触发拖动） |
| 设置行手柄 | 拖动时按 <kbd>Esc</kbd> | 取消本次排序，不写入磁盘 |
| 设置行手柄（已聚焦） | <kbd>↑</kbd> / <kbd>↓</kbd>、<kbd>Home</kbd>、<kbd>End</kbd> | 上移、下移、置顶或置底（即使正在筛选也按完整列表锚点移动） |
| 设置行按钮 | 上 / 下箭头按钮 | 向上或向下移动一位 |

</details>

---

## 隐私与数据透明度

- **仅写本地插件配置：** 片段与布局偏好只保存在 `<vault>/.obsidian/plugins/snippet-palette-next/data.json`（结构为 `format: 1`、`entries[]`、`preferences.flow`）。首次加载不写入默认文件，仅在你主动保存、删除、排序或切换布局时落盘。
- **按需修改当前笔记：** 只有当你点击片段标签或执行对应插入命令时，插件才会修改当前处于编辑模式的 Markdown 笔记。
- **零联网、零遥测：** 不发起任何网络请求，不含统计上报，不连接外部服务，也无需任何账号或 API Key。

---

## 常见问题

<details>
<summary><strong>点击片段标签后笔记没有变化？</strong></summary>

请确认目标 Markdown 笔记当前处于**编辑模式**（而非阅读视图）。若片段正文为空，或开启了 **跳过重复片段** 且笔记中已包含片段第一行，Obsidian 会弹出提示而不会修改笔记。

</details>

<details>
<summary><strong>还能给片段配置图标吗？</strong></summary>

当前 `main` 分支已不再支持。提交 `29de9c4` 移除了图标选项，统一改为纯文字标签搭配底色。若你转换后的 `data.json` 中仍残留旧版图标字段，加载时会自动忽略该字段并保留其余片段数据与布局设置。

</details>

<details>
<summary><strong><code>npm run verify</code> 中的 1 条 ESLint 警告是什么？</strong></summary>

`eslint-plugin-obsidianmd` 会提示一条建议性警告（`obsidianmd/settings-tab/prefer-setting-definitions`），说明 `PalettePreferences` 未实现 `getSettingDefinitions()`（该 API 仅用于 Obsidian 1.13.0+ 的设置搜索，而本插件 `minAppVersion` 为 `1.8.7`）。整体检查为 **0 错误**。

</details>

<details>
<summary><strong>移动端是否已做真机测试？</strong></summary>

`manifest.json` 已设置 `"isDesktopOnly": false`，自动化测试也在 `jsdom` 模拟环境中覆盖了触控滚动保留、指针捕获拖动与取消逻辑。但自动化测试不能替代在真实 iOS / Android 设备上的交互验证。

</details>

---

## 参与贡献

欢迎通过 Issue 反馈 Bug 或提出建议；也欢迎提交 PR，较大改动建议先开 Issue 对齐方向。

提交前请在本地运行完整验证：

```bash
npm ci
npm run verify
```

请勿在测试夹具或截图中带入任何私人笔记库内容。实现背景与独立性说明请参阅 [PROVENANCE.md](./PROVENANCE.md)。

---

## 致谢

- **[Ribbon Snippets](https://github.com/mriechers/obsidian-ribbon-snippets)** — 最初的功能灵感与使用场景来源（详见 [PROVENANCE.md](./PROVENANCE.md)）。
- **[Obsidian](https://obsidian.md)** 与 **[`obsidian` API](https://github.com/obsidianmd/obsidian-api)**（`1.8.7`，MIT） — 运行时插件 API、视图与设置组件，以及内置的 [Lucide](https://lucide.dev) 图标库（ISC）。
- **开发构建工具链（不打包进产物）：** [TypeScript](https://www.typescriptlang.org)（`5.9.3`，Apache-2.0）、[esbuild](https://esbuild.github.io)（`0.28.2`，MIT）、[ESLint](https://eslint.org)（`9.39.5`，MIT）、[`eslint-plugin-obsidianmd`](https://github.com/obsidianmd/eslint-plugin-obsidianmd)（`0.4.2`，MIT）与 [jsdom](https://github.com/jsdom/jsdom)（`30.1.3`，MIT）。

---

## 许可证

本项目采用 [**MIT + No Capture License（`MITNC-1.1`）**](./LICENSE)（`SPDX-License-Identifier: LicenseRef-MITNC-1.1`，源码可见协议，非 OSI 认证开源协议）。除被排除方外，个人与商业用户均可自由使用、复制、修改、分发和商用，只需保留版权声明、完整许可条款与第 2 条；在公开作品上训练通用模型同时实施不对称科研限制或 VIP 门控的 AI 实验室及其抓取/训练用途不在授权范围内。软件按“原样”提供，不附带任何担保。

[badge-release]: https://img.shields.io/github/v/release/Jaaayden/obsidian-snippet-palette-next?label=release
[badge-ci]: https://github.com/Jaaayden/obsidian-snippet-palette-next/actions/workflows/verify.yml/badge.svg
[badge-obsidian]: https://img.shields.io/badge/Obsidian-1.8.7%2B-7c3aed
[badge-platform]: https://img.shields.io/badge/platform-desktop%20%26%20mobile-0f766e
[badge-license]: https://img.shields.io/badge/License-MITNC--1.1-red.svg
[releases]: https://github.com/Jaaayden/obsidian-snippet-palette-next/releases
[workflow-verify]: https://github.com/Jaaayden/obsidian-snippet-palette-next/actions/workflows/verify.yml
[obsidian]: https://obsidian.md
[manifest]: ./manifest.json
