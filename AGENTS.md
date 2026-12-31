# 醍醐堂記 Hugo Blog — AGENTS.md

> 本文件是 `tihuke` 仓库唯一有效的长期维护说明。
> 最后更新：2026-12-31（明确主副理分工，并记录恢复与备份状态）。
>
> **协作分工：**
> - **主力管理**：由 **Antigravity（Gemini）** 主力管理本项目，负责日常文章发布、站点维护、样式调整、双语翻译与云盘备份管理。
> - **副理权限**：由 **DeepSeek（DeepSeek Harness）** 保持副理权限；当主力助手额度不够、又需要更新网站时，由 DeepSeek 接手完成文章整理、构建验证与远端仓库（`git@github.com:tihu/tihuke.git`）更新。
>
> （原 2026-12-17 的旧归档 `../_archive/2026-12-17-ai-legacy/` 及根目录旧 `X/` 等独立目录在本地文件夹失踪事件后已不在当前工作区；一切以本文件、`../AGENTS.md` 与最新 `git log` 为准。）

## 项目定位

- 项目名：`醍醐堂記_TihuBlogs`
- 仓库路径：`/Users/quintinwang/Documents/HugoBlogs/tihu-hugo-blog`
- 远程仓库：`origin = git@github.com:tihu/tihuke.git`，主分支 `main`
- 线上地址：<https://tihu.github.io/tihuke/>
- 技术栈：Hugo + PaperMod（主题为 git submodule）
- 语言：中文主站 `content/`；英文子站 `content.en/`，线上在 `/en/`
- 部署：push 到 `main` → `.github/workflows/deploy.yml` → GitHub Actions 构建并部署
- 当前 CI Hugo：`0.158.0`；本机可用 Hugo：`0.162.1`（构建成功，有弃用警告，见「已知事项」）

用户目标：通过对话把新文章交给助手，助手整理元数据、写入站点、构建检查后直接
commit 并 push，约 1–3 分钟后线上生效。**用户发来文章并要求发布，即为授权发布；
不要再问一遍是否要 push。**

## 当用户发来一篇文章：标准流程

1. 读本文件，进入仓库并检查状态：

   ```bash
   cd /Users/quintinwang/Documents/HugoBlogs/tihu-hugo-blog
   git status --short --branch
   git fetch origin main
   git log --oneline HEAD..origin/main
   ```

   - 先看是否有其他人的改动、远端是否先行。不要覆盖或回滚不在本次任务内的内容。
   - 如果工作区有与本次文章无关的未提交改动，**不要用 `git add -A`**；只按路径暂存。

2. 写入中文正文：`content/posts/<年>/<YYYY-MM-DD>-<keyword>.md`
   - 年份目录按文章年份；新文章放当前年份。没有该目录就创建。
   - `keyword` 用短英文或拼音（小写、连字符），只承担文件名/URL 作用。
   - 不覆盖已有文章。同名冲突就换一个更准确的 keyword。
   - 如果用户提供了日期，用其日期；没有就用当时 Asia/Shanghai 的日期时间。
   - 用户给的正文原样保留。不要擅自改标题、错字或正文内容；必要时最多在回复里指出。

3. 新文章使用精简 YAML front matter（不写 `typora-root-url`；`slug` 默认不写）：

   ```yaml
   ---
   title: "文章标题"
   date: 2026-04-21T00:21:00+08:00
   draft: false
   tags: ["六州杂记"]
   categories: ["四时随笔"]
   ---
   ```

   - `date` 带时区，使用 `YYYY-MM-DDTHH:MM:SS+08:00`。
   - 正式发布 `draft: false`。
   - `tags`、`categories` 必须填，不能为空。选值见下文「分类与标签」。
   - 只有用户明确要草稿或稍后再发时才用 `draft: true`，并且不要 push。
   - 旧文章大量使用 TOML（`+++` / `=`）或 YAML 多行列表；`Tags` 大小写不统一。
     **都能被 Hugo 读取，不要为了“统一格式”批量改写历史文章。**

4. 如果文章属于 `焚字塔`（英文站覆盖范围）：按现有约定同步英文译文。
   - 中文：`content/posts/<年>/<YYYY-MM-DD>-<keyword>.md`
   - 英文：`content.en/posts/<年>/<YYYY-MM-DD>-<english-keyword>.md`
   - 两边的 front matter 必须用**同一个 `translationKey`**（新文章建议用
     `YYYY-MM-DD-keyword` 形式，且不要和已有键重复）。这是中英文页面互链的键。
   - 英文页仍用 YAML front matter；英文站当前使用的标签/分类名见下文。
   - 翻译力求可读，专名可拼音加简短解释；参考仍有效的
     `FENZITA_TRANSLATION_TERMS.md`。
   - `四时随笔`、`读书笔记`、`播客手账` 默认不做英文版。当前存在 1 篇用户已发布的
     `四时随笔` 英文页（见「已知事项」），不要误删。用户明确要求时可为其文章做译文。
   - 不要改已有 `translationKey`，除非在修复明确的配对问题并且用户同意。

5. 图片（若文章带图）：
   - 文件放 `static/images/`，在 Markdown 里引用 `/images/文件名`。
   - `hugo.toml` 的 `canonifyURLs = true` 是为 GitHub Pages 子路径图片准备的，别关。
   - 不要重新写回已失效的微信图床外链（`mmbiz.qpic.cn` 已批量清理过）。
   - 新图取清晰、短、可读的名字；避免无意义的上传日期名（旧的 `_holding` 图不属于博客）。

6. 发布前本地验证（用临时输出目录，避免误把生成物当源文件）：

   ```bash
   out="$(mktemp -d /tmp/tihuke-build.XXXXXX)"
   hugo --minify --destination "$out" --cleanDestinationDir
   git diff --check
   ```

   - 构建应 exit 0。若失败，修复后再 push，不要带着构建错误提交。
   - 预览可用 `hugo server`（默认 1313，含草稿用 `-D`）。
   - 不用手工运行部署，也无需提交 `public/`。

7. 只暂存并提交与本次发布相关的文件，然后 push：

   ```bash
   git add content/posts/2026/2026-xx-xx-keyword.md \
           content.en/posts/2026/2026-xx-xx-english.md \
           static/images/相关图片.jpg
   git commit -m "新文章：文章标题"
   git push origin main
   ```

   - commit 信息示例：`新文章：…` / `更新文章：…` / `修复：…` / `优化：…`。
   - **不要 `git add -A`**：工作区可能有本地协作说明、归档、系统文件等不应发布的改动。
   - 若 push 被拒：`git fetch origin main`，查看并用 rebase/merge 合入远端；
     **绝不 force push**，也不要覆盖别人的提交。

8. 推后确认本地 HEAD 与 `git ls-remote origin refs/heads/main` 一致；GitHub Actions
   会构建。最后可访问线上地址确认 200/SHA 对应，并回报文章 URL、commit 与部署结果。
   线上有时缓存延迟，建议用户强制刷新（Cmd+Shift+R）。

### 提交边界（重要）

- 用户要求**发布博客**：只提交并 push Hugo 站点内容、配置、布局、样式、相关静态资源。
- `AGENTS.md`、工作区 `AGENTS.md`、`_archive/` 和其他本地协作记录：属于本地系统资料，
  **默认不 commit、不 push**；除非用户明确要求“把记录文档提交/推送”。
- 本次 2026-12-17 的系统清理和协作文档改写同样**留在本地，未提交、未推送**。
  `git status` 里看到的旧文档删除和新 `AGENTS.md` 是这项本地清理的结果；
  发新文章时只按路径暂存文章相关文件即可，不要顺手提交这些改动。
- 不要碰 `themes/PaperMod/` 内的普通文件提交；主题是 submodule。升级主题只在仓库根
  更新 submodule 指针。

## Git 与部署的事实

- 不需要手动提交 `public/`；`public/`、`resources/`、`.DS_Store` 在 `.gitignore` 中。
- 2026-06-08 仓库从 `tihu/tihu-hugo-blog` 改名为 `tihu/tihuke`，旧线上地址已 404；
  `hugo.toml` 的 `baseURL` 与 remote 均已更新到新地址。
- 当前 `main` 的线上基线（截至 2026-12-17 审计）：`afae46f`（2026-06-08）。
- 线上地址与 `/archives/` 当天检查均为 HTTP 200。
- 本机 git、Hugo、SSH 远程访问均可工作；没有 `gh` 命令。
- 原 `venv/` 已归档：它指向的 Python 3.14 已不存在（坏 symlink），且旧 `fetch_books.py`、
  `check_reprints.py` 并不在本工作区。不要恢复它来干活；需要 Python 时用系统 `python3`
  （3.9.6）。

## 站点结构

```text
tihu-hugo-blog/
├── content/                     # 中文正文（posts/<年>/，另有 _index.md 等页面）
├── content.en/                  # 英文正文（posts/<年>/）
├── layouts/                     # 自定义布局：首页/列表/单篇/归档/partials
├── assets/css/extended/blank.css  # 自定义样式（不要改主题内部）
├── static/images/               # 文章图片
├── static/data/                 # on-this-day*.json（见已知事项）
├── static/kh7m2q9v/             # 一个隐藏的访校看板部署目录，别删
├── i18n/                        # 中英文案
├── .github/workflows/deploy.yml # GitHub Pages 自动部署
├── themes/PaperMod/             # 主题 submodule，勿直接改
├── FENZITA_TRANSLATION_TERMS.md # 仍有效的焚字塔翻译术语/风格约定
├── hugo.toml                    # 主配置
└── AGENTS.md                    # 本文件（唯一活动维护说明）
```

关键自定义文件（改布局/样式前先看）：

- `layouts/index.html`
- `layouts/_default/list.html`
- `layouts/_default/single.html`
- `layouts/archives.html`
- `layouts/partials/sidebar.html`
- `layouts/partials/lang_switch.html`
- `layouts/partials/extend_head.html`
- `assets/css/extended/blank.css`

已确认的重要设计（不要随手回退）：

- 左侧栏是全站共享结构（sidebar partial）；导航现为「首页 / 归档」。
- 字体 `LXGW WenKai` 通过 jsDelivr CDN 加载；`extend_head.html` 放入 `<link>`，
  `assets/css/extended/blank.css` 做字体 CSS 覆盖。
- 明暗模式：白天显示月亮、夜间显示太阳，已与 PaperMod 的 `data-theme` 机制对齐。
- 语言入口在侧栏简介下：中文页显示 `EN`、英文页显示 `中文`；旁边有 X 外链图标。
  双语互链依赖 `translationKey`，不是靠文件名。
- 文章图片居中 `max-width: 60%; margin: 0 auto`（全局图片样式在
  `assets/css/extended/blank.css`）。
- 当前首页已移除「往年今日」模块；`static/data/on-this-day.json` 与
  `on-this-day.en.json` **仍保留**，不要当垃圾删。
- 侧栏还有 RSS、Apple Podcasts、小宇宙、Travellings 的 SVG 图标链接；自定义导航/
  图标做过无障碍与悬停提示，改动时保留。
- 原来「新书快讯 / 纸间新事」工作流不在本仓库（旧文档指向工作区外 `../NEWBOOKS`），
  不属于博客发布范围；不要在本仓库里重建它。

## Hugo 配置要点（`hugo.toml`）

- `baseURL = "https://tihu.github.io/tihuke/"`
- `defaultContentLanguage = "zh"`，英文在 `/en/`
- `paginate = 15`
- `canonifyURLs = true`
- `hasCJKLanguage = true`
- `enableRobotsTXT = true`
- `theme = "PaperMod"`
- `mainSections = ["posts"]`，taxonomies：`categories`、`tags`
- 首页输出：HTML / RSS / JSON
- 语言 `languageName` / `languageCode` 与部分模板 `.Language` 字段在新 Hugo 有弃用警告；
  目前构建正常。以后升级 Hugo 时要处理，但别在这之前乱改。

## 分类与标签

**每篇中文文章必须同时有 `categories` 和 `tags`，不能空。** 固定五类：

| categories | 用在哪里 |
|---|---|
| 四时随笔 | 日常随笔、生活记录 |
| 焚字塔 | 所有创作：虚构与非虚构写作（默认需同步英文） |
| 读书笔记 | 阅读记录 |
| 赛博生活 | 网络、技术、AI 相关内容 |
| 播客手账 | 播客相关（2082 / 2082ALT 等） |

常用标签（规范名）：

`醍醐堂记`、`虚构作品`、`非虚构作品`、`译异录`、`六州杂记`、`毗卢遮那`、
`瞳者菲林`、`诸仙众神`、`赛博八荒`

常见搭配：

- 四时随笔 + 六州杂记 或 赛博八荒
- 焚字塔 + 虚构作品 + 醍醐堂记 / 译异录
- 焚字塔 + 非虚构作品 + 诸仙众神
- 播客手账 + 六州杂记 或 诸仙众神
- 读书笔记 + 六州杂记

不要随意发明新分类或新英文标签。没有把握时选最接近的规范标签并可在回复里说明。
（`诸仙众神那` 是已知的标签笔误，不是规范标签，见「已知事项」。）

英文站当前实际使用的 taxonomy 标签（2026-12-17 统计）：

- categories：`Fenzita`（108 页）、`Seasonal Notes`（1 页，例外）
- tags：`Fiction`、`Tihu Notes`、`Nine Stories`、`Nonfiction`、`Rain Bell`、
  `Gods and Spirits`、`Weekly Live`、`Keystories`、`Liuzhou Notes`、
  `Records of Strange Translations`、`Vairocana`

对应关系可参考术语表：`醍醐堂记→Tihu Notes`、`诸仙众神→Gods and Spirits`、
`四时随笔→Seasonal Notes`；`焚字塔` 的英文分类固定写 `Fenzita`（不翻译）。

## 2026-12-17 接管时核验的快照（不是永久常量）

- 中文正文 `content/posts`：**409 篇**（另有 `_index.md`）。五类分布：
  四时随笔 192、焚字塔 113、播客手账 71、读书笔记 25、赛博生活 8。
  全部都有 categories 与 tags。
- 英文正文 `content.en/posts`：**109 篇**（另有 `_index.md`）；分类为
  Fenzita 108、Seasonal Notes 1。
- 中文 `translationKey`：107 个，英文唯一 key 107 个，键集合完全一致。
  其中 106 个是焚字塔配对 + 1 个四时随笔配对（`2026-04-12-co-mother-in-law`）。
  焚字塔 113 篇里还有 **7 篇中文尚无英文配对**；最新一篇是
  `content/posts/2026/2026-04-21-suhou.md`。
- 英文页实际 109 篇但唯一 key 只有 107 个：有 **2 组重复译文**（见下）。
- 最新中文文章日期：2026-06-08；没有 `draft: true` 的中文正文。
- 旧 `FENZITA_TRANSLATION_INVENTORY.md` 里 `111 / 105` 的统计已经过时，
  已于本次归档；以实际文件和上面的核验结果为准。
- 旧 `AGENTS.md` 的「仅限焚字塔英文」与站点实际有一篇 `Seasonal Notes` 英文页
  不完全一致——以实际存在为准，保留那篇，不要删。

## 已知事项（内容层面，先记录，未擅自改）

1. **标签笔误**：`content/posts/2026/2026-04-18-budai.md` 的 tag 是
   `诸仙众神那`，看起来应为 `诸仙众神`。等用户确认或明确授权再改；别批量改。
2. **重复英文页（同一 translationKey）**，两版都对应同一篇中文：
   - `2009-02-13-witch-doctor`：
     `content.en/posts/2009/2009-02-13-nine-stories-six.md`（标题 Prologue）
     与 `content.en/posts/2009/2009-02-13-witch-doctor.md`（标题 The Witch Doctor）
   - `2013-03-03-tiger-month`：
     `content.en/posts/2013/2013-03-03-keystories-tiger-month.md`
     与 `content.en/posts/2013/2013-03-03-tiger-month.md`
   它们会生成两套英文 URL，且共享 key 造成互链歧义。需要用户确认保留哪版后再删/改，
   别在没确认时删文章。
3. **7 篇焚字塔未译**（截至快照）：`2007-08-03-bankeluofu`、`2007-10-17-zhaiyaosuanfa`、
   `2007-10-29-ze`、`2007-11-01-tingfengzhe`、`2007-12-04-wufazhaohui`、
   `2007-12-20-jiugushitiao`、`2026-04-21-suhou`。若用户要求补译文，用共同
   `translationKey`，不要改原文。
4. **文案一致性**：`content/posts/2020/...` 及旧文有 314 篇 TOML、95 篇 YAML；还有
   若干 `Tags` 大写。Hugo 正常；不要全局重排。
5. **Hugo 弃用警告**：本机 0.162.1 构建时有 `languageCode`、`languageName`、
   `.Language.LanguageDirection/.LanguageCode/.LanguageName` 等弃用警告，构建 exit 0
   （799 个 HTML）。当前 CI 0.158.0；升级时再处理，别现在顺手改。
6. 环境旧残留：`venv` 已坏并归档；旧的 `_holding/` 是一张与博客无关的截图，
   不属于本站，别动；`X/`（约 205MB）是早年推文/饭否原始资料库，`static/kh7m2q9v/`
   里有一个隐藏看板；这些都保留，不要当垃圾清掉。

## 本地文件/权限注意

- `public/` 是旧构建产物（约 82MB，ignored），不是源文件，不用提交、不必依赖。
- `resources/`、`data/` 当前为空目录；无影响。
- 本机系统 Python 是 3.9.6，没有 PyYAML；用临时 Python 解析 front matter 时注意。
- 本机没有 `gh`。浏览器打不开/网络需要确认时，用 `curl -sS -o /dev/null -w '%{http_code}' URL`
  或等价方式即可。
- 本仓库以外的 `X/`、`访校记录数据看板/`、`_holding/`、`_archive/` 不是发布内容。
  不要因为 push 博客而提交或移动它们（它们也不在 git 仓库里）。
- 旧的 `CLAUDE.md`、`.claude/settings.local.json`、旧速查手册、改名脚本、
  `FENZITA` 两篇计划/清单、`backup/`、旧 `assets/jsconfig.json` 已在本次归档。
  需要查旧历史时去 `../_archive/2026-12-17-ai-legacy/README.md` 的清单找。

## 历史背景（摘要；详情看归档）

- 2005 起的老博客迁到 Hugo + PaperMod；2026-04 做全站分类/标签整理、双栏布局、
  播客批量导入、字体/CDN、图片修复等。
- 2026-04 起启用中英文双语骨架（`/en/`）；2026-06-08 仓库改名 `tihuke`。
- 历史上做过批量清除失效微信图床、从 `public/` 移出版本控制、修复主题 submodule
  误提交导致 Actions 失败等；这些都很重要，不要重犯。
- **往年今日（推文/饭否）数据**：2026-06-08（`c04066c`）移除了首页前端展示模块；2026-12-31 已将两份数据文件永久备份至 Google 云盘私有目录 `HugoBlogs_Backups/on-this-day-archive`（ID：`1wDC-9M9NaH7haGw0K2GP0b09XqPfJcNi`），并从 `static/data/` 移出，不再随站点公开部署：
  - `on-this-day.json`（`2,141,901` bytes，366 天共 **14,382 条**，2007–2026 年，含 Twitter 10,380 条 + 饭否 4,002 条，Drive ID：`1NRq-Abjp7U5-QYrBFvfELHmrRrcOV5xV`）
  - `on-this-day.en.json`（`192,309` bytes，366 天共 **1,098 条**英文译文，含 Twitter 1,063 条 + 饭否 35 条，Drive ID：`1purokimbJTHh9XMQNdLOoSq2qfYtqTW5`）
- **2026-12-31 恢复与备份**：本地文件夹失踪后已从 GitHub 恢复，并新增文章 `content/posts/2026/2026-12-31-readlist.md`（中文文章总数现为 **410 篇**）。已在 Google 云盘建立私有备份目录 `HugoBlogs_Backups`（ID：`1X7AvIxaFa7nzF8qpjFK6vrBUY-QjfjFE`），并配置每周日 22:00（`Asia/Shanghai`）自动备份，仅保留最近 4 周。
- **协作分工更新（2026-12-31）**：由 **Antigravity（Gemini）** 主力管理，**DeepSeek（DeepSeek Harness）** 保持副理权限；主力额度不足且需更新网站时，由 DeepSeek 接手更新远端仓库。
- **2026-12-31 站点全面优化**：
  - 主题与排版：启用 `Carta Stone` 墨水屏白天模式（`#EFEFE9` / `#E5E6DF` / `#2B2B2B` + 纤维纹理 + 1px 胶囊线框），并设 `defaultTheme = "light"`（仅手动点击月亮图标才切换夜间反白模式）。
  - 架构合并：将 4 个模板中重复的 578 行内联 CSS 统一收口到 `assets/css/extended/blank.css`，补充双栏 `search.html` 并在中英文侧栏加入「搜索 / Search」入口。
  - 细节与资源：补齐 `static/` 全套 Carta Stone 印章风格 Favicon（`favicon.ico` / `favicon.svg` / `favicon-16x16.png` / `favicon-32x32.png` / `apple-touch-icon.png` / `safari-pinned-tab.svg`），`theme-color` 同步为 `#EFEFE9`；字体 CDN 锁定 `lxgw-wenkai-webfont@1.7.0`；4 张封面 JPG 转为 WebP（体积减少约 39%）；修复 `sidebar.html` `counter_probe` 子路径 404（改用 `.Permalink`）。
  - 元数据与清理：修复 `2026-04-18-budai.md` 标签笔误 `诸仙众神那 → 诸仙众神`、移除 `2007-09-30-i-love-8m.md` 开头空行、去重 2 组重复英文译文并保留 alias 重定向；清理 `backup/`、已追踪 `.DS_Store`、`FENZITA_TRANSLATION_INVENTORY.md`、`FENZITA_SAMPLE_BATCH.md` 及外层空 `.git`；将 `origin/HEAD` 指向 `origin/main`。
- **待办 / 后续规划**：
  - [ ] 替换第三方 `busuanzi` 访客统计及隐藏 iframe 探测方案（考虑改用 Cloudflare Web Analytics 或 Umami；2026-12-31 用户决定暂缓，待日后有空处理）。
- **环境现状**：原根目录 `X/`、`访校记录数据看板/`、`_holding/`、`_archive/` 在 12 月底失踪事件后已不在当前工作区；但访校看板网页版仍在 `static/kh7m2q9v/amy-n4p8x6r2/index.html`，推文/饭否核心文本已归档至 Google 云盘 `HugoBlogs_Backups/on-this-day-archive`。
- 2026-12-17 历史备注：曾重写本文件并归档旧模型系统文件至 `_archive`。
