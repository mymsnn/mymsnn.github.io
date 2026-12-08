# mymsnn 项目档案（PROJECT-RECORD）

> 本文档是 `mymsnn/mymsnn.github.io` 的项目记录。  
> 最后核对：2026-11-26  
> 当前档案状态：初始版；部分部署、主题来源及运行状态仍待核实。  
> 记录原则：只记录已由用户明确说明或通过 GitHub 实际读取确认的信息；不把推测写成事实。

---

## 1. 项目与仓库信息

### 1.1 主仓库

| 项目 | 记录 |
|---|---|
| 仓库全名 | `mymsnn/mymsnn.github.io` |
| GitHub 地址 | https://github.com/mymsnn/mymsnn.github.io |
| 仓库所有者 | `mymsnn` |
| 可见性 | Public（已核实） |
| 默认分支 | `master`（已核实） |
| 当前存在的分支 | 本次分支查询返回 `master` |
| 是否归档 | 否（已核实） |
| 仓库大小 | 最近一次查询约 10,933 KB；可能随仓库变化 |
| 项目用途 | 个人博客 |

**仓库操作边界：**本项目的所有 GitHub 操作只针对 `mymsnn/mymsnn.github.io`。不得将 `myogg` 名下的其他仓库当作本项目目标。

### 1.2 备份仓库

用户已建立私有备份仓库：

- `mymsnn/mymsnn.github.io-backup`

**待核实：**备份仓库当前是否存在、是否仍为私有、最近同步时间、与主仓库的文件及提交差异。本次没有验证同步状态。不得假定备份已经同步。

### 1.3 其他仓库的区分

此前对话中出现过 `myogg/moon`、`myogg/astro` 等其他项目仓库。它们不是本项目的主仓库。除非用户明确提出跨仓库参考或操作，否则不得对它们执行本项目的写入操作。

---

## 2. 技术与主题结构

### 2.1 已确认的技术基础

从主仓库 `_config.yml` 读取确认：

- 静态站点生成器：Jekyll
- 主题：Minima（配置项为 `theme: "minima"`）
- 插件：`jekyll-feed`、`jekyll-sitemap`
- RSS 配置：`rss: rss`
- Kramdown 的语法高亮选项中设置了 `disable: true`
- 文章默认标签：`Other`

因此，本项目是 Jekyll + Minima，不是 Astro 项目。

**待核实：**Minima 的准确版本、依赖锁定方式、主题代码实际来源，以及 GitHub Pages 构建环境使用的 Jekyll 版本。本次未找到 `Gemfile`，不能据此推断依赖版本。

### 2.2 已读取确认的文件

| 文件路径 | 已确认用途或内容 |
|---|---|
| `_config.yml` | 网站标题、作者、描述、社交账号配置、Minima 主题、插件及文章默认值 |
| `_includes/head.html` | 页面 head；加载 Minima 的 `/assets/main.css`、自定义 CSS、feed 元信息和 highlight.js |
| `css/override.css` | 仓库自定义字体、颜色、文章排版、首页列表、导航等样式 |
| `_layouts/post.html` | 仓库自定义文章布局；输出标题、日期、作者、分享区域、正文及前后篇导航 |
| `_includes/navlinks.html` | 文章上一篇/下一篇导航；无前后篇时链接到 `archive.html` |
| `_includes/sharelinks.html` | 文章分享区域及相关图标、分享链接 |
| `README.md` | 英文项目说明页面，使用 `layout: page`，固定路径 `/readme.html` |
| `link.md` | 已于 2026-11-24 删除；不再作为站点页面 |
| `_posts/2026-11-21-zuoge-youyisi-de-ren.md` | 当前已核实的开篇文章 |

### 2.3 主题加载关系（已知部分）

1. `_config.yml` 声明使用 Minima。
2. `_includes/head.html` 加载 `/assets/main.css`，这是 Minima 样式入口；同时加载 `/css/override.css`。
3. `_layouts/post.html` 是仓库自定义文章布局，并包含分享区域和文章导航。
4. `_includes/sharelinks.html` 与 `_includes/navlinks.html` 分别负责分享和前后篇导航。
5. Minima 主题自身提供的默认布局、页眉、页脚等具体文件，尚未在本仓库路径中完整核实。

**结构保护原则：**基础主题与仓库自定义样式/布局分开看待。保留 Minima 及现有页面、导航和自定义功能；未经用户确认，不替换主题、不整体重建主题，也不删除已有结构。

### 2.4 尚未核实或发现路径差异的文件

以下路径的 GitHub 文件读取请求返回 404；这只说明这些确切路径未找到，不代表相应功能一定不存在：

- `_layouts/default.html`
- `_layouts/page.html`
- `index.html`
- `archive.html`
- `.github/workflows/jekyll.yml`
- `Gemfile`
- `CNAME`

特别注意：`_includes/navlinks.html` 中确实引用了 `archive.html`，但本次在仓库根目录读取 `archive.html` 返回 404。需要检查完整目录树，确认是否有其他归档页面路径、主题提供的页面或链接失效情况。不要在核实前自行创建、删除或改写页面。

另外，`_includes/head.html` 引用了 `/js/highlightjs/` 下的样式和脚本；目录具体文件清单尚未完整检查。

---

## 3. 已完成修改记录

以下记录来自 GitHub 主仓库提交历史。时间同时列出 GitHub 返回的 UTC 时间及对应北京时间（UTC+8）。

| 北京时间 | 提交说明 | Commit SHA |
|---|---|---|
| 2026-11-21 16:02:35 | Clear repository contents and start fresh（清空仓库内容，重新开始） | `939d9dc41e7c7b7d366d1200ceb0bf04ed87cd10` |
| 2026-11-21 16:07:32 | Restore site files without old posts（恢复网站文件，不恢复旧文章） | `b5dd65435edcccbab8ee028e992e8898cab89717` |
| 2026-11-21 16:18:34 | Add opening post: 做个有意思的人（添加开篇文章） | `1a18908893f2c53b4a79c6e548fa929074a3ccdb` |
| 2026-11-21 16:29:06 | Improve typography and reading layout（改进字体与阅读排版） | `620e1896c9f3f89732af3056356b948d2800cce8` |
| 2026-11-21 16:29:12 | Load site-wide typography styles（加载全站字体样式） | `4c53c5f71ef5f44d1503a95a455fd21cae743f20` |

相关提交链接：

- https://github.com/mymsnn/mymsnn.github.io/commit/939d9dc41e7c7b7d366d1200ceb0bf04ed87cd10
- https://github.com/mymsnn/mymsnn.github.io/commit/b5dd65435edcccbab8ee028e992e8898cab89717
- https://github.com/mymsnn/mymsnn.github.io/commit/1a18908893f2c53b4a79c6e548fa929074a3ccdb
- https://github.com/mymsnn/mymsnn.github.io/commit/620e1896c9f3f89732af3056356b948d2800cce8
- https://github.com/mymsnn/mymsnn.github.io/commit/4c53c5f71ef5f44d1503a95a455fd21cae743f20

### 3.1 清理与恢复

提交记录显示，项目经历了清空仓库内容、恢复网站文件（不恢复旧文章）的过程。当前已核实网站配置、布局、样式及 README 项目说明页面等文件存在。About 页面文件此前已不存在；友情链接页面已于 2026-11-24 删除。

用户明确的目标是清理旧文章内容、保留网站主题和结构。不得把“清理文章”扩大解释为“删除主题、图片、导航或页面”。

### 3.2 字体和排版修改

已核实修改涉及：

- `css/override.css`
- `_includes/head.html`

当前 `css/override.css` 中可直接读取到的设置：

| 项目 | 当前代码值 |
|---|---|
| 中文/系统字体优先级 | `MiSans`、`MiSans L3`、系统字体及 sans-serif 回退 |
| 正文字色 | `#292929`（body）；文章正文为 `#303030` |
| 全站基础行距 | `1.75` |
| 桌面文章正文 | `18px` |
| 手机文章正文（宽度不超过 600px） | `17px` |
| 文章正文行距 | `1.9` |
| 文章最大宽度 | `720px` |
| 桌面文章标题 | `2.35rem` |
| 手机文章标题 | `1.85rem` |
| 首页文章列表 | 去掉圆点，增加底部分隔线 |
| 正文图片 | 最大宽度 100%，高度自适应 |

**待核实：**CSS 已将 MiSans 列为优先字体，但是否实际下载、安装或由浏览器加载成功，尚未验证。不能仅凭 CSS 声明认定字体已经在所有设备生效。

### 3.3 主题与设计方向

用户已明确：

- 保持当前主题，不换成另一套主题。
- 希望借鉴上游主题值得参考的风格和设计。
- 当前阶段重点是重新写内容，而不是反复更换主题。
- 代码修改尽量克制，优先借鉴字体、排版等细节。
- 不因为“可以改”就随意改动。


### 3.4 网站名称与副标题（2026-11-22）

用户确认网站采用以下名称：

- 网站主标题：**好柿花生**
- 网站副标题：**做一个有意思的人**

已修改文件：`_config.yml`

- `title` 曾于 2026-11-22 先调整为“江山易改”，随后通过提交 `c70e7ead6800383d6f64cae2fa3e17e2375d0d48` 正式更名为“好柿花生”。
- `description` 从原有描述调整为“做一个有意思的人”，作为 Minima 主题的站点描述/副标题。
- 未修改主题、文章、图片、导航、页面结构或其他配置项。

配置修改提交：`72cbfe31d7b8337be2f12ae6231ae73a08f55b40`。

**部署状态：待核实。** 已将修改推送到 `master`；GitHub Pages 是否已完成本次构建及网站是否已显示新名称，需要检查 Actions 和实际网站后确认。

---

## 4. 文章记录与写作约定

### 4.1 文章目录和格式

当前已核实的文章路径：

`_posts/2026-11-21-zuoge-youyisi-de-ren.md`

从该文章确认的 Front Matter 格式：

```yaml
---
title: "文章标题"
date: 2026-11-21
---
```

文章正文使用 Markdown。

配置文件为所有 post 设置了默认标签 `Other`。目前没有证据表明摘要或 tags 是每篇文章必须手动填写的字段，因此不将其列为强制要求。

**待核实：**是否存在其他文章命名规范、时区约定、摘要要求或额外 Front Matter 字段。

### 4.2 写作方向

博客是个人记录空间，内容方向包括：

- 日常生活与心境；
- 个人经历和回忆；
- 读书、音乐及兴趣；
- 生活见闻和观察；
- 那些值得记录、不愿遗忘的事情。

不必追热点，不必迎合他人，也不为了更新而更新。

### 4.3 文章编辑约定

1. 保留作者原意和完整原文。
2. 未经允许，不擅自删段、删句或缩写。
3. 未经允许，不改变文章立意和叙述视角。
4. 润色必须尊重原文，不擅自添加作者没有提供的经历或事实。
5. 用户要求整理成文档时，保留其确认过的内容。
6. 修改已发布文章前，先说明修改方案；重要改动必须征得用户确认。
7. 任何文章修改都要保留可追溯的原文记录。

### 4.4 当前开篇文章原文

**标题：做个有意思的人**

**文件：** `_posts/2026-11-21-zuoge-youyisi-de-ren.md`

**GitHub 文件链接：**  
https://github.com/mymsnn/mymsnn.github.io/blob/master/_posts/2026-11-21-zuoge-youyisi-de-ren.md

以下为从 GitHub 当前文件读取的正文原文，作为档案保存：

> 有些事情，做着做着就放下了；有些地方，走着走着又想回来。
>
> 这个博客其实已经存在很久了。以前写过一些东西，也折腾过不少页面和功能。后来文章越来越少，网站也渐渐安静下来。偶尔想起，才发现自己已经很久没有认真坐下来写点什么了。
>
> 前些日子，我把这里的旧文章清理了一遍。
>
> 不是觉得过去写得不好，也不是想把曾经的自己抹去。只是觉得，一个地方如果很久没有打理，不如收拾干净，重新开始。
>
> 人到了一定年纪，慢慢会发现，生活其实没有那么多惊天动地的大事。每天上班、下班，吃饭、睡觉，偶尔遇到一点开心的事，也会碰上一些不顺心的事。日子就这样一天天过去。
>
> 但我还是觉得，生活应该有点意思。
>
> 所谓有意思，不一定是做出什么了不起的事情，也不一定要活得多么精彩。可能是读到一本喜欢的书，听见一首熟悉的歌，想起一段很久以前的往事；也可能只是某个普通的下午，突然有了一个想法，想把它记下来。
>
> 网络上的地方很多，热闹的地方也很多。但我还是想留一个属于自己的小角落。
>
> 不必追赶热点，不必迎合谁，也不必为了更新而更新。想写的时候就写几句，想记录的时候就留下一点文字。写生活，写见闻，写那些说不清楚却又不愿意忘记的东西。
>
> 至于以后这里会变成什么样子，现在还不知道。
>
> 至少，从今天开始，它又有了新的内容。
>
> 做个有意思的人，过点有意思的日子。
>
> 这就够了。

文章顶部还包含一张图片，Markdown 图片地址为：

`https://i.134688.xyz/file/1795248988860_Screenshot_20261119_103646_com_android_chrome_CustomTabActivity.webp`

**待核实：**该图片链接目前是否可访问，以及是否已纳入主仓库自身的图片备份。不要擅自替换图片。

---

## 5. 页面、导航及功能保护清单

以下项目已在仓库文件中看到，修改时应保护：

- Minima 基础主题配置；
- 自定义文章布局 `_layouts/post.html`；
- 分享区域 `_includes/sharelinks.html`；
- 上一篇/下一篇导航 `_includes/navlinks.html`；
- 英文项目说明页面 `README.md`（固定路径 `/readme.html`）；
- 自定义样式 `css/override.css`；
- highlight.js 资源引用；
- 文章图片及其他静态资源。

用户明确要求：不得擅自删除文章、图片、导航、页面或主题结构。

**待核实：**完整静态资源目录、图片数量、所有页面及导航入口、移动端菜单行为、主题默认页眉页脚的实际来源。

---

## 6. 部署状态

### 6.1 当前结论

**部署状态：待核实。**

对最新提交 `4c53c5f71ef5f44d1503a95a455fd21cae743f20` 查询 GitHub Combined Status，返回的 status checks 列表为空。

这只说明本次查询没有取得状态检查记录，不代表部署失败，也不代表部署成功。

### 6.2 尚需核实

- GitHub Pages 是否启用；
- Pages 的发布来源（分支/目录或 Actions）；
- 实际部署工作流名称和文件路径；
- 最近一次 Pages 部署记录及结果；
- 网站实际访问域名；
- 最新提交是否已经上线；
- 自定义域名及 DNS 配置；
- 备份仓库同步情况。

本档案不记录未经核实的部署成功/失败结论，也不推测网站域名。

---

## 7. 操作约定

### 7.1 仓库安全（最高优先级）

1. 所有仓库操作前，先确认完整仓库名。
2. 本项目唯一指定主仓库为 `mymsnn/mymsnn.github.io`。
3. 确认当前目标分支；目前已核实为 `master`，后续操作仍需重新检查实际状态。
4. 备份仓库与主仓库严格区分。
5. 不得误操作其他用户或其他项目的仓库。
6. 不得因仓库名称相似而自行判断目标。

### 7.2 修改前确认

1. 修改代码前先检查 GitHub 实际状态。
2. 先向用户说明修改方案、原因、涉及文件及影响范围。
3. 重要修改必须征得用户确认。
4. 用户明确要求直接执行的具体操作，可按其授权范围执行；不得扩大操作范围。
5. 不确定的文件、依赖、部署配置先核实，不靠猜测。
6. 优先小范围、可回退的修改。

### 7.3 内容和结构保护

- 不擅自删除文章、图片、导航、页面或主题文件。
- 不擅自替换 Minima 主题。
- 不擅自改变网站整体结构。
- 不擅自改写用户文章。
- 不把其他仓库的配置或代码直接覆盖到本仓库。
- 不因测试而清理用户未授权删除的分支或文件。

### 7.4 面向 Android 用户的协作方式

用户主要使用 Android 手机，不熟悉代码。操作时应：

- 在授权范围内尽量直接完成 GitHub 操作；
- 避免要求用户手动编辑复杂代码；
- 减少让用户在 GitHub 页面中寻找文件的步骤；
- 需要用户操作时，给出清晰、简短、按步骤的说明；
- 完成后说明修改文件、提交记录和后续状态。

### 7.5 每次重要工作后的记录

每次完成重要修改、文章发布、主题调整或部署工作后，都更新本文件。

每次更新至少记录：

| 档案字段 | 应记录内容 |
|---|---|
| 仓库 | 完整仓库名称 |
| 分支 | 实际操作分支 |
| 修改文件 | 文件路径及具体变化 |
| 提交记录 | Commit SHA、时间、提交说明 |
| 部署状态 | 成功、失败或待核实，并记录证据 |
| 文章记录 | 标题、路径、完整原文或原文变更说明 |
| 主题结构 | 结构、依赖或样式变化 |
| 下一步任务 | 未完成事项及阻塞原因 |

### 7.6 新聊天接续

新聊天开始时，先核对 GitHub 实际状态，再继续工作：

1. 核对主仓库名称和默认分支；
2. 获取最新提交；
3. 检查上次修改的文件；
4. 对照本档案中的文章原文和提交记录；
5. 检查部署状态；
6. 更新本档案中的待办和已完成事项。

接近上下文上限时，主动生成完整交接记录，至少包含仓库、分支、文件修改、提交记录、部署状态、文章原文和下一步任务。

---

## 8. 当前待办事项

### 8.1 已确定的工作方向

- [ ] 完整核对仓库目录树。
- [ ] 核实上游主题的来源、仓库地址及版本。
- [ ] 区分 Minima 提供的文件与仓库自定义文件。
- [ ] 核实 MiSans 字体是否实际加载。
- [ ] 检查手机端和电脑端的实际显示效果。
- [ ] 检查文章分享、上一篇/下一篇导航是否正常。
- [ ] 检查旧文章清理后的页面状态。
- [ ] 确认开篇文章及其图片可正常访问。
- [ ] 检查归档链接与归档页面路径是否一致。

### 8.2 必须核实的信息

| 项目 | 状态 |
|---|---|
| 实际网站域名 | 待核实 |
| GitHub Pages 是否启用 | 待核实 |
| Pages 发布来源及工作流 | 待核实 |
| 最新提交是否部署成功 | 待核实 |
| 上游主题仓库地址 | 待核实 |
| Minima 准确版本 | 待核实 |
| Jekyll 构建环境版本 | 待核实 |
| 完整目录树 | 待核实 |
| 图片和静态资源完整性 | 待核实 |
| MiSans 字体实际加载情况 | 待核实 |
| 手机端/电脑端实际效果 | 待核实 |
| 备份仓库同步状态 | 待核实 |
| 归档页面实际位置及可访问性 | 待核实 |

---

## 9. 档案维护记录

| 日期 | 变更 |
|---|---|
| 2026-11-22 | 先将网站主标题调整为“江山易改”，副标题为“做一个有意思的人”；随后用户将站点更名为“好柿花生”，见提交 `c70e7ead6800383d6f64cae2fa3e17e2375d0d48`。 |
| 2026-11-21 | 建立初始项目档案；记录仓库、分支、主题配置、已读取文件、提交历史、开篇文章原文、写作及操作约定；部署、上游版本和备份同步状态标记为待核实。 |
| 2026-11-22 | 按用户确认，将档案从仓库根目录移动至 `.github/PROJECT-RECORD.md`，完整保留原有档案内容及文章原文；从网站发布根目录移走，避免作为普通 Markdown 页面发布。迁移提交：`e89235f7b42c1b6a47db961ead91f9c83e179a80`。 |

**维护规则：**本文件是项目事实记录，不是愿望清单。只有实际完成并有证据的工作才能从“待办/待核实”更新为“已完成/已确认”。更新本档案本身也必须产生可追溯的 Git 提交。


---

## 10. 新文章记录：四十年，不过一场酒的距离（2026-11-22）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 文章标题：四十年，不过一场酒的距离
- 文章路径：`_posts/2026-11-21-sishi-nian-buguo-yichang-jiu-de-juli.md`
- 图片：沿用用户提供的外部图片地址 `https://i.134688.xyz/file/1795340763073_file_00000000b6e481f6af3daea986c04e45.webp`
- 文章提交 SHA：`3896cb0fd6db402efa5d4a15720728998e40b5ea`
- 文章提交说明：`Add post: 四十年，不过一场酒的距离`
- 本次只新增文章文件，没有修改主题、配置、图片文件、导航或页面结构。
- 日期按用户所述“昨天”记为 2026-11-21。
- 部署状态：待核实；尚未检查本次提交对应的 GitHub Pages 构建和线上显示情况。

### 10.1 用户提交的文章原文（完整保留）

以下保留用户润色前提供的完整正文，作为原文记录；发布版本见上述文章文件。

昨天，和三个初中同学坐在一起，喝了点酒。

本来就是一次再普通不过的聚会，几个人见面，聊聊天，喝几杯酒，说说各自这些年的生活。

聊着聊着，忽然算了一笔时间账。

这一算，竟然整整四十年了。

四十年。

这个数字说出来，自己都有些不敢相信。

当年坐在同一间教室里的几个少年，如今都已经过了知天命的年纪。曾经稚嫩的脸庞，早已被岁月悄悄改了模样。各自走过不同的路，经历不同的生活，有过顺心的时候，也有过不容易的日子。

这四十年里，我们有过多少次擦肩而过，又有多少年没有坐下来好好聊过，恐怕谁也说不清楚。

可真坐到一起，倒也没有多少生分。

聊起当年的学校，聊起那些熟悉的名字，聊起年轻时候的一些事情，仿佛时间一下子退回了从前。

只是酒杯里的我们，早已不是当年的少年。

人这一辈子，大概就是这样。

年轻的时候，总觉得日子很长，以为毕业后的分别不过是暂时的，以为以后还有很多机会见面。等到走过半生才发现，有些同学，有些往事，有些一起度过的时光，早已经成了生命里不可复制的一部分。

昨天没有什么特别的仪式，也没有刻意安排什么感人的话。

就是几个老同学，坐在一起，喝了几杯酒。

但我觉得，这样就很好。

四十年过去了，大家还能坐在一起，认得彼此，说得上话，还能为当年的一些小事笑出声来。

这本身就是一件值得高兴的事。

酒会喝完，聚会也会散场。明天依然要回到各自的生活里，继续忙着那些琐碎而平常的事情。

只是这一晚，值得记下来。

敬曾经的少年，也敬走过四十年岁月的我们。

四十年，不过一场酒的距离。

图片 Markdown 原文：

`![file_00000000b6e481f6af3daea986c04e45.png](https://i.134688.xyz/file/1795340763073_file_00000000b6e481f6af3daea986c04e45.webp)`

### 10.2 发布版本说明

发布版本仅作轻微文字润色，保留原文的叙述顺序、段落脉络和核心表达；图片地址不变。最后一句按用户要求加粗：

**四十年，不过一场酒的距离。**

### 10.3 本次工作后的下一步

- [ ] 检查文章提交后的 GitHub Pages 构建结果。
- [ ] 检查网站是否已显示新文章及图片。
- [ ] 确认部署完成后更新本档案中的部署状态。


### 10.4 部署结果补记（2026-11-22）

文章提交 `3896cb0fd6db402efa5d4a15720728998e40b5ea` 对应的 GitHub Actions 工作流：

- 工作流：Deploy Jekyll with GitHub Pages dependencies preinstalled
- 运行编号：307
- 运行记录：https://github.com/mymsnn/mymsnn.github.io/actions/runs/45009519314
- 最终状态：`completed`
- 结论：`success`

因此，文章提交对应的 Jekyll / GitHub Pages 构建与部署工作流已成功完成。此结论只针对上述文章提交；网站实际页面的外部访问显示尚未单独验证。

档案更新提交 `8c185733fcc0d656d5cebc45cc469c7969a1838a` 触发的工作流运行编号为 308，核对时仍为 pending；该提交只更新本档案，不改变文章内容。


---

## 11. 文章页标题间距调整（2026-11-22）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 用户需求：文章详情页的网站标题与文章标题距离较近，希望增加留白；不需要隐藏网站标题。
- 修改文件：`css/override.css`
- 修改内容：仅为文章容器 `.post` 增加 `margin-top: 24px`，让文章标题整体与上方网站标题/导航区域拉开距离。
- 影响范围：文章详情页；首页、导航、网站标题、文章内容和主题结构均未修改。
- 未修改：`_layouts/post.html`、文章文件、图片及导航文件。
- CSS 提交 SHA：`6f5220177897a327c817b1c1fb72b310067fc4da`
- 部署状态：待核实；需检查该提交对应的 GitHub Actions 工作流。
- 下一步：用户在手机上刷新文章页，确认间距是否合适；如仍显得紧凑，再小幅调整数值。


---

## 12. 文章页网站标题字号与字重调整（2026-11-22）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 用户需求：文章页顶部网站标题缩小字号并取消加粗；首页不变。
- 修改文件：`css/override.css`
- 修改内容：增加文章页专属选择器 `body:has(.post) .site-title`，字号设为 `1.25rem`（约 20px），字重设为 `400`，字间距设为 `0`。
- 影响范围：仅文章详情页顶部网站标题；首页标题、导航结构、文章标题、正文及此前增加的 24px 文章页上边距均保留。
- 本次未修改：文章文件、图片、导航文件和主题结构。
- 样式提交 SHA：`2f2b21de2a52de20487952644d011d68981ec089`
- 部署状态：待核实；需检查本次提交对应的 GitHub Actions 工作流。
- 下一步：部署完成后在手机刷新文章页，确认字号和字重观感。


---

## 13. 现状复核与维护整理（2026-11-24）

本节以 2026-11-24 从 GitHub `master` 实际读取的文件为准；若与旧记录冲突，以当前文件和可核对的提交历史为准。

### 13.1 当前站点名称

- 当前 `_config.yml` 的 `title`：`好柿花生`。
- 当前 `description`：`做一个有意思的人`。
- 更名提交：`c70e7ead6800383d6f64cae2fa3e17e2375d0d48`（Rename site to 好柿花生）。
- 本次仅核对配置，没有修改站点名称或副标题。

### 13.2 当前自定义 CSS 的真实状态

当前 `css/override.css` 仅包含：
- `hr` 的上下边距；
- `.post_navi` 文章前后导航布局及其标签、箭头样式。

需要特别保留以下历史事实：
- 2026-11-21 的提交 `620e1896c9f3f89732af3056356b948d2800cce8` 曾加入 MiSans 字体栈、正文宽度/字号/行距、首页文章列表、标题、引用、图片、表格和代码块样式。
- 2026-11-22 的提交 `6f5220177897a327c817b1c1fb72b310067fc4da` 曾增加文章页顶部留白。
- 2026-11-22 的提交 `2f2b21de2a52de20487952644d011d68981ec089` 曾调整文章页网站标题字号和字重。
- 2026-11-23 的提交 `ce1ac6488903e30756cc5b5da003e3ac54571aa2` 明确执行“恢复原有字体与 CSS 样式”，将上述大段自定义排版规则移除。
- 因此，当前没有 MiSans 自定义字体声明，也没有上述文章排版规则。不得把已移除的样式误记为当前生效配置；未经用户明确要求，不要重新添加。

### 13.3 当前代码高亮配置

当前 `_includes/head.html` 同时加载：
- `/js/highlightjs/styles/github.css`
- `/js/highlightjs/styles/ssms.css`

当前显式加载语言包：
- `plaintext`
- `powershell`
- `tsql`

当前仓库 `js/highlightjs/styles/` 目录可见 `default.css`、`github.css`、`ssms.css`；未发现上游使用的 `mono.css`。本次没有更改代码高亮配置。后续如需调整，先检查实际文章代码块效果并选择单一主题，不能直接引用仓库中不存在的文件。

### 13.4 维护文件整理

- `README.md` 已从遗留的 MkDocs Material 项目徽章改为当前博客项目说明。
- `.gitignore` 保留原有 `_config.yml` 规则，并补充 Jekyll 构建输出和本地缓存忽略规则：`_site/`、`.sass-cache/`、`.jekyll-cache/`、`.jekyll-metadata`、`.bundle/`、`vendor/`。
- 上述维护性修改不改变网站主题、文章、页面、导航或站点配置。

### 13.5 当前待办与风险

- `_includes/navlinks.html` 引用 `archive.html`；仓库中存在 `archive.md`（`layout: page`、标题为 Blog Archive），Jekyll 会将 Markdown 页面构建为 HTML 页面，因此该引用有对应源文件。仍需在部署后点击验证线上归档页。
- `_includes/head.html` 同时加载 `github.css` 和 `ssms.css`。复核两份 CSS 后确认：`github.css` 提供通用代码高亮，`ssms.css` 的选择器限定在 `.language-tsql`，用于 SQL Server T-SQL 专属配色；两者是通用主题加语言专属覆盖，不应误删其中一份。
- 当前 `.gitignore` 仍忽略 `_config.yml`，但该文件已被 Git 跟踪；此规则会影响未来新建/重新跟踪时的行为，暂时保留，后续确认是否仍有必要。
- 当前分支 `master` 未启用保护规则；写入前继续核对分支最新 SHA，避免覆盖他人或并发提交。
- 本次未检查 GitHub Actions 最近一次运行，也未验证网站线上显示，部署状态仍为待核实。


### 13.6 文章日期位置复核（2026-11-24）

- 已重新读取当前 `_layouts/post.html`。
- 日期由 `<time class="dt-published">` 输出，位置紧跟文章 `h1.post-title` 之后，位于作者信息和分享链接之前。
- 当前文章页顺序为：文章标题 → 日期 → 作者（有设置时）→ 分享链接 → 正文。
- 本次没有修改 `_layouts/post.html`，今后进行样式优化时必须保留日期在文章标题正下方的顺序。


# Project Record — mymsnn.github.io

> Last reviewed: 2026-11-24  
> Repository: `mymsnn/mymsnn.github.io`  
> Default branch: `master`

## Latest update — 2026-11-24

### Navigation and README page

- Replaced the repository's Chinese README with an English, visitor-facing site guide.
- Added Jekyll front matter to `README.md` and assigned the page URL `/readme.html`.
- Configured Minima navigation to show `README` and `link` only.
- Removed `about.md`; the old About page is no longer part of the site.
- Kept the existing theme, post layouts, styles, links page, posts, and images unchanged.

**Deployment:** Pending verification. The changes were committed to `master`; the corresponding Pages build and live page have not yet been checked.

## Project facts

- Site title: 好柿花生
- Tagline: 做一个有意思的人
- Repository: https://github.com/mymsnn/mymsnn.github.io
- Generator: Jekyll
- Theme: Minima
- Main content: personal writing about everyday life, memories, observations, technology, and interesting things found online.
- Posts: `_posts/`
- Images: `assets/images/`
- Custom styles: `css/override.css`
- Custom templates and includes: `_layouts/`, `_includes/`

## Working principles

- Keep the Minima theme and the existing visual identity.
- Prefer small, reversible changes over broad redesigns.
- Do not sync or merge the upstream repository wholesale.
- Do not overwrite or delete posts, images, or site features without explicit permission.
- Preserve the post layout, date placement, sharing links, and previous/next navigation.
- Verify deployment before describing a change as live.

## Recent project history

- Site title and tagline were set to 好柿花生 / 做一个有意思的人.
- The original Minima-based design and custom post layout were retained.
- Custom CSS remains in `css/override.css`.
- The About page was already absent when checked.
- The Links page (`link.md`) is deleted.
- The original archive source (`archive.md`) is retained and its navigation entry has been restored alongside README.


---

## 11. 页面导航与英文 README 更新（2026-11-24）

用户要求删除 About 和 Links 页面，并以英文 README 说明博客要点，参考 baotiao 博客的 `CLAUDE.md` 项目说明页。

### 11.1 已完成修改

| 文件 | 修改 |
|---|---|
| `README.md` | 扩充为完整英文项目说明页，保留 Jekyll page front matter 和固定路径 `/readme.html` |
| `_config.yml` | `header_pages` 显示 `archive.md` 和 `README.md`；恢复归档入口，移除 Links |
| `link.md` | 已删除友情链接页面（本次复核仍为 404） |
| `about.md` | 核实仓库中此前已不存在（GitHub 文件读取返回 404），无需再次删除 |

README 当前说明内容包括博客定位、内容范围、站点技术栈、仓库目录、文章写作格式、代码高亮、文章布局与维护原则。原有 `archive.md` 页面一直保留，本次已恢复其顶部导航入口。

### 11.2 提交记录

| 修改 | Commit SHA |
|---|---|
| 扩充英文 README | `8329a79c32e3edb80a703ad7a61ef7ddf816a5da` |
| 导航仅保留 README | `8e47cc689dcaee86309f844d686d5081a35ce847` |
| 删除 Links 页面 | `73690be34f70615f225f26e42d17378ef566caaa` |

### 11.3 部署状态

修改已推送到 `master`。本次尚未检查 GitHub Pages 构建记录或线上页面，因此部署状态：**待核实**。


### 11.4 归档导航恢复（2026-11-24）

- 用户要求删除 Links 页面并恢复原来的归档入口。
- 复核确认：`link.md` 已不存在（GitHub 返回 404）；`archive.md` 原文件仍存在，内容未改动。
- 修改文件：`_config.yml`。
- 将 Minima 的 `header_pages` 恢复为 `archive.md`、`README.md`，顶部导航显示 Archive 与 README，不显示 Links。
- 配置提交 SHA：`ead5044fc12859abf2ea8ad6b4a91c64834513f0`。
- 未修改：归档页面正文、文章、主题、文章布局及其他页面。
- 部署状态：待核实；尚未检查本次提交对应的 Pages 构建和线上导航。

---

## 14. 手机端文章标题字号微调（2026-11-24）

- 用户确认：手机文章页标题略微缩小字号。
- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 修改文件：`css/override.css`
- 修改内容：新增移动端媒体查询（最大宽度 800px），将文章标题 `.post-title` 字号设为 `2rem`，行高设为 `1.2`。
- 影响范围：仅文章详情页标题在移动端的显示；桌面端字号、首页文章列表、日期位置、作者信息、分享区域、正文和主题结构均未修改。
- 未修改：`_layouts/post.html`、文章文件、图片、导航及分享链接。
- CSS 提交 SHA：`050fd6788893fd593eff435cf73b41f4314626c1`。
- 本档案更新提交：待本次写入返回 SHA 后补记。
- 部署状态：待核实；尚未检查对应 GitHub Pages 构建及手机端线上显示。


---

## 15. 深色居中博客头部（2026-11-25）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 用户参考：手机截图中的 Kostya's Lair 头部布局。
- 用户确认采用的方向：深炭黑背景；品牌标识与网站名称居中；左侧三横线菜单；副标题单独居中显示。
- 新增文件：`_includes/header.html`，覆盖 Minima 默认页眉 include，保留 `site.header_pages` 导航循环及复选框式移动菜单交互。
- 修改文件：`css/override.css`，新增深色头部、居中品牌行、橙色菱形/绿色圆点/白色竖条品牌标记、左侧菜单按钮及移动端字号规则。
- 网站名称与副标题继续读取 `_config.yml` 中现有的“好柿花生”和“做一个有意思的人”，没有改动配置。
- 未修改：文章、文章日期顺序、正文、图片、分享链接、前后篇导航、归档和 README 页面内容。
- 提交记录：
  - 新增页眉：`f8be5205898eec378995fe3b5aa07e7eda644de3`
  - CSS 样式：`478169784317ab0bc092702bcd2b82a97597122f`
  - 清理页眉 include 文件头：`e5b45d1bee6e04d8bdc9108a4b690aacfde09fbe`
- 部署状态：待核实；尚未检查 GitHub Pages 构建结果及手机端线上显示。
- 下一步：检查 Pages Actions；构建成功后用手机刷新首页与文章页，重点检查菜单展开、品牌居中和副标题留白。


### 15.1 手机端头部问题修正（2026-11-25）

- 用户提供线上手机截图，发现 Minima 默认 label 样式覆盖菜单按钮，出现白色长条，菜单图标偏右；头部纵向留白也偏大。
- 修改文件：`css/override.css`。
- 修正菜单 label 的浮动、宽高、内边距、边框、圆角和背景，避免继承 Minima 白色按钮外观；菜单定位保持左侧。
- 收紧手机端头部上下 padding、品牌行高度和副标题间距；微调品牌标记尺寸。
- 未修改文章内容、首页列表、文章布局、导航配置和网站名称。
- CSS 修正提交：`d9ae420925da8d6ab4f69f2516bcd774eb35362f`。
- 部署状态：本次修正对应的 Pages 构建待检查。


### 15.2 Minima 导航容器样式冲突修正（2026-11-25）

- 用户反馈上一轮部署后手机端白色长条仍未消失。
- 根因：Minima 移动端默认样式作用于整个 `.site-nav` 容器，设置了白色背景、边框、圆角、右侧定位等；上一轮只重置了内部 label，没有清除容器样式。
- 修改文件：`css/override.css`。
- 对 `.custom-site-header .site-nav` 明确重置左右定位、宽度、内外边距、背景、边框、圆角、阴影和文本对齐，确保菜单容器只按左侧三横线按钮的实际宽度显示。
- CSS 修正提交：`273213ae12ef5454802f7fb0604d78b148620de6`。
- 部署状态：待检查对应 GitHub Pages Actions。


### 15.3 手机端头部字号与图标微调（2026-11-25）

- 用户确认白色导航条问题已解决，并反馈网站标题字体、品牌标记和菜单图标相对原版偏大。
- 修改文件：`css/override.css`。
- 手机端网站标题由 1.65rem 调整为 1.5rem，字重由 600 降为 500。
- 品牌标记整体缩小：白色竖条、橙色菱形和绿色圆点均收窄/缩小。
- 菜单三横线由 28px × 3px 调整为 24px × 2px，按钮点击区域仍保留。
- 副标题由 1.05rem 调整为 1rem。
- 未修改布局结构、导航交互、文章列表或文章内容。
- CSS 提交：`9a693f2cc1b03b2d38609cdfa894083c60808c87`。
- 部署状态：待核实对应 GitHub Pages Actions。


### 15.4 参考图比例二次校准（2026-11-25）

- 重新查看本轮最初上传的 Kostya's Lair 手机截图（692 × 1536）及用户博客截图，按参考图的品牌区比例继续缩小。
- 修改文件：`css/override.css`，仅调整手机端（max-width: 600px）：
  - 网站标题 1.5rem 调整为 1.3rem，字重 400。
  - 品牌标记高度 44px 调整为 37px，竖条/菱形/圆点同步缩小。
  - 菜单三横线宽度 24px 调整为 21px，间距略收窄。
  - 副标题 1rem 调整为 0.9rem。
- 保留菜单点击区域、居中品牌行、左侧菜单位置、深色背景和导航交互。
- CSS 提交：`4cb3e50a520e3ab3afd7cc5e0b56a865733f9882`。
- 部署状态：待核实 GitHub Pages Actions。


### 15.5 副标题改为英文（2026-11-25）

- 用户确认将网站副标题由“做一个有意思的人”改为英文表达。
- 网站标题保持“好柿花生”不变。
- 修改文件：`_config.yml`。
- 新副标题：`Be an Interesting Person.`
- 未修改页眉布局、头部样式、文章内容、导航或其他配置。
- 配置提交：`d10d644fda70f81bc144c00690c84fd13af68c1d`。
- 部署状态：待核实；需检查本次提交对应的 GitHub Pages Actions 结果及线上显示。


### 15.6 网站标题旁增加柿子图标（2026-11-25）

- 用户澄清：希望后续讨论的是首页文章列表标题字号；本次先只添加网站名称旁的柿子图标供预览，暂不调整首页文章标题字号。
- 修改文件：`_includes/header.html`、`css/override.css`。
- 在网站名称“好柿花生”右侧添加原创内嵌 SVG 柿子图案，橙色果实、绿色叶片；桌面端 28px，手机端 21px。
- 不修改网站标题、副标题、首页文章标题字号、文章内容、导航或其他页面。
- 页眉提交：`c630223e9dc6197108cf130e7cd6e7bb5e4a60b0`。
- CSS 提交：`4b03c7b6046ba1219d66e9eeeea764dc51e89ddf`。
- 项目记录提交：待本次写入返回 SHA 后补记。
- 部署状态：待核实；需检查对应 GitHub Pages Actions，并由用户查看线上效果。

### 3.5 页眉柿子图标调整（2026-11-25）

用户认为首次添加的柿子图标效果不理想，要求更换。已在 `_includes/header.html` 中替换 SVG 图形：改为更简洁的圆润橙色果实、单片绿色叶子和简化果蒂；保留原有图标尺寸、颜色样式类、标题位置及页眉布局。未修改首页文章标题字号，也未改动其他页面或文章。

- 修改文件：`_includes/header.html`
- 代码提交：`1d246ed22cf13d1c1cb80d3fa33d909b668d3498`
- 部署状态：待核实。

### 3.6 页眉图标改为图钉与书本（2026-11-25）

用户明确要求不要保留原来的柿子图片/图形，改用其提供的两个图标：📌 📚，放在站点主标题「好柿花生」后面。已删除页眉中的柿子 SVG，并清理对应柿子 CSS，改为直接使用图钉与书本符号；保留标题、字号、位置、英文副标题和其他页眉布局。

- 修改文件：`_includes/header.html`、`css/override.css`
- 页眉 HTML 提交：`06929d930e60224c85fe6a2ff13fea4e6a41c83e`
- 图标样式提交：`82b669d82d2d4006c133b46ecf443d5dd6efd2e7`
- 部署状态：待核实。

### 3.7 手机端网站标题字号微调（2026-11-25）

用户要求将页眉主标题“好柿花生”字体再放大一号。当前手机端标题为 1.3rem，桌面端为 2rem，本次仅将手机端网站标题字号从 1.3rem 调整为 1.4rem；不改变图钉/书本图标、副标题、品牌标记、菜单或首页文章标题字号。

- 修改文件：`css/override.css`
- CSS 提交：`8d5e0a03d1119c36f9d9630acf50cdd0e0f1525b`
- 部署状态：待核实。

### 3.8 首页文章列表标题字号微调（2026-11-25）

用户要求将首页文章列表中的文章标题字体缩小一号。本次仅针对首页 `.home .post-list .post-link` 设置字号为 1.4rem，覆盖 Minima 默认文章列表标题字号；不影响文章详情页标题、页眉主标题、日期、摘要及其他页面。

- 修改文件：`css/override.css`
- CSS 提交：`ba83a7ff60b3c14df920240fe4b8f17ed78257d8`
- 部署状态：待核实。


---

## 16. 首页标签链接与文章分享按钮整理（2026-11-25）

### 16.1 首页标签显示与跳转

- 用户希望首页文章列表中的标签不再带井号，外观更轻、更简洁，并且每个标签都可以点击。
- 新增 _layouts/home.html，基于 Minima 2.5.1 首页布局，仅在文章日期与标题之间增加标签链接；保留原有文章列表、标题链接、RSS 入口及摘要逻辑。
- 标签显示使用文章 Front Matter 中的原始 tag 名称，不显示井号；点击后跳转至归档页对应标签分组。
- 修改 archive.md：为每个标签分组标题添加与 Jekyll slugify 一致的锚点，确保首页标签链接可以定位到该标签下的文章列表。
- 修改 css/override.css：标签使用小号浅灰文字、轻微间距，悬停时显示下划线；不使用醒目的彩色胶囊样式。
- 不修改文章的 Front Matter、正文标签文字、文章内容、文章日期和主题配置。
- 相关提交：
  - 新增首页布局：b941c34d5f6f0a00d2e40e9a01f64bb468a884d2
  - 归档标签锚点：d3e10ccd305eacfacec54107d528fec633288d99
  - 修正首页标签链接地址：53eab9b77a9c8659c8aa3e2dce88db48fd1910fd
  - 标签样式：4d026550dc1deaef72e43e9c2ac2ea1a8787a64f

### 16.2 文章页分享按钮整理

- 用户指出文章页分享区域仍包含已停用的 Google+。
- 修改 _includes/sharelinks.html：删除 Google+ 按钮及对应样式；将原 Twitter 鸟图标替换为 X 图标，并更新按钮标题为 “Share this on X”。
- 保留 Facebook、LinkedIn 和邮件分享；分享区域仍位于文章日期/作者信息之后、正文之前。
- 分享按钮提交：249ac25ec3678e799433c0b88d8fd85aff1c7b0e。

### 16.3 部署状态

- 上述修改均已提交到 master。
- GitHub Pages 构建与线上首页标签点击、归档锚点及文章页分享按钮尚待核实；在 Actions 成功并检查线上页面前，不标记为已部署。


---

## 17. 标签位置纠正：仅显示在文章页（2026-11-25）

上一节 16.1 将标签错误地放到了首页文章列表。用户明确指出标签应显示在文章详情页，而不是首页。现已纠正：

- `_layouts/home.html`：移除首页文章列表中的标签输出，恢复为日期后直接显示文章标题；首页不显示标签。
- `_layouts/post.html`：在文章页标题及日期/作者信息之后、分享按钮之前显示该篇文章的标签。
- 标签不带井号，采用小号浅灰文字；每个标签可点击，跳转至 `archive.html` 对应标签锚点。
- `css/override.css`：删除首页标签样式，改为仅作用于文章页 `.post-header .post-tags` 的样式。
- 保留 `archive.md` 中的标签锚点，供文章页标签链接使用。
- 未修改文章内容、Front Matter、首页文章标题字号、文章日期顺序、分享按钮及导航。

### 修改提交

- 移除首页标签：`5b390fa9d95d92a1d1fe4fcfd3dda9cd633ef553`
- 文章页显示标签：`362a026cf3d300c44116639ecd00d3884b82cde3`
- 标签样式限定文章页：`72ef783cf0a53ff4033130d92d7288643c455847`

部署状态：待检查 GitHub Pages 构建及线上首页/文章页效果。此前第 16.1 节关于“首页显示标签”的记录已被本节纠正；实际目标是文章页显示标签。


---

## 18. 修正文章底部井号标签（2026-11-25）

用户明确指出，目标是文章正文最末尾、分隔线下方原有的 `#Telegram #BotAPI #机器人 #更新` 这类文字标签；不是在文章顶部新增或移动一组 Tags。

- `_layouts/post.html`：删除标题/日期区域误加的顶部标签展示；保留文章标题、日期、作者、分享区域和正文顺序。增加轻量脚本，只识别正文最后一个由井号标签组成的段落，将每个原标签转换为保留井号的独立链接。
- `css/override.css`：移除此前误加的顶部标签样式；为正文末尾标签链接增加 flex 换行布局，横向间距 16px、纵向间距 10px，避免标签挤在一起。
- `_posts/2026-11-24-telegram-bot-api-10-5.md`：将 Front Matter 中的 `Bot API` 统一为 `BotAPI`，使截图中的 `#BotAPI` 对应归档标签锚点。
- `_layouts/home.html` 当前已无首页标签输出，本次未改动首页文章列表。
- 未改动文章正文的标签文字、分享按钮、文章导航和其他文章内容。

提交记录：
- 文章布局：`6ec6a0fa5ba73a6e62896cab892321c61648519f`
- 标签间距样式：`4128cb943a75207a0a068faf82ae18fb3ec843e6`
- Telegram Bot API 10.5 标签名：`c59eb5c81f77acf9a479718ed67ff755e55a9503`

部署状态：待核实 GitHub Pages 构建及线上文章效果；需确认标签链接显示、点击目标和窄屏换行表现。


### 18.1 文章模板修改未生效后的再次修正（2026-11-25）

- 用户反馈线上“没变”后，重新读取 `master` 发现上一轮对 `_layouts/post.html` 的更新实际未写入：顶部标签块仍存在，正文末尾标签处理脚本也不存在。
- 本次重新完整覆盖 `_layouts/post.html` 并立即回读核实：已删除文章顶部 `page.tags` 展示块；在共享文章正文模板中加入末尾井号标签识别与链接转换脚本。
- 新提交：`7783fe6b0c2228441ee9b9a0366f92d257a84252`。
- 本次回读确认源文件内容正确；GitHub Pages Actions run `45624445245` 已排队，尚未构建完成，线上效果仍待核实。


---

## 19. 新文章：全球珊瑚礁正在衰退，海洋升溫讓復原時間愈來愈短（2026-11-25）

- 倉庫：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 文章標題：全球珊瑚礁正在衰退，海洋升溫讓復原時間愈來愈短
- 文章路徑：`_posts/2026-11-25-global-coral-reef-decline.md`
- 文章提交 SHA：`411f04e32fb825bd7c6e520c6a6c58195a994563`
- 日期：2026-11-25。
- 語言：保留使用者提供的繁體中文原文；僅整理 Markdown 標題、段落與刪除重複圖說及頁面廣告殘留字樣，沒有翻譯成簡體中文。
- 圖片使用使用者提供的兩個原始外部連結，按文章內容放置：
  1. `https://i.134688.xyz/file/1795613858483_2026092146835965.webp`
  2. `https://i.134688.xyz/file/1795613864848_2026092147743849.webp`
- Front Matter 標籤：珊瑚礁、海洋暖化、氣候變遷、生物多樣性；文末保留井號標籤。
- 發布正文完整內容保存在上述文章檔案中；本記錄以文章檔案作為完整發布版本的唯一準據。
- 本次沒有新增圖片到倉庫，也沒有修改主題、頁面、導航、CSS 或其他文章。
- 部署狀態：待核實；文章已提交至 `master`，尚待檢查 GitHub Pages Actions 與線上文章、圖片顯示。

- 後續校正：回讀文章時發現兩個 Markdown 圖片連結的結尾括號誤用了全形字元，已修正為標準 Markdown 括號；修正提交：`3fa24f8529d1c74eeb4b5c963cb86a966988822d`。回讀確認兩個圖片語法均正確。
- 最新文章提交對應 Pages Actions run `45625856877`，核對時為 `pending`；文章與圖片尚未確認部署到線上。


---

## 20. 新文章：1Password 确认安全事件（2026-11-26）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 文章标题：1Password 确认安全事件：部分客户账户信息遭窃，保险库未受影响
- 文章路径：`_posts/2026-11-26-1password-security-incident.md`
- 文章提交 SHA：`b8d90b11a1cc1627ea3c675138bc97178bb0466d`
- 日期：2026-11-26。
- 内容依据：1Password 官方 2026-11-25 安全事件公告（https://1password.com/blog/update-on-nov-2026-security-incident）。
- 文章整理：简体中文，按事件经过、受影响信息、未受影响内容、公司措施和用户建议分节；明确补充官方公告列出的公开密钥、SRP 参数及部分邮件链接令牌，并说明这些信息不能单独用于登录或账户恢复。
- 图片：本次用户未提供图片，文章未添加未经确认的配图。
- 未修改：主题、布局、CSS、导航、配置、首页及其他文章。
- 完整发布正文保存在上述文章文件中，作为发布版本的唯一准据。
- 部署状态：文章已提交到 master；尚待核实 GitHub Pages 构建及线上页面。


---

## 21. 新文章：古城慢行（2026-11-26）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 文章标题：古城慢行
- 文章路径：`_posts/2026-11-26-gucheng-manxing.md`
- 文章提交 SHA：`53bafaa47c2568c6920becd57dab33b2b61a0fd6`
- 日期：2026-11-26。
- 内容：简短的古城漫步随笔，记录老街、青石板路、临水木屋、鲜花与蓝天；不添加未经确认的具体地名或行程信息。
- 媒体校正（2026-11-26）：用户指出此前提供的视频链接有误，已从文章中删除整段 MP4 视频嵌入；保留原有 23 张 WebP 图片及其 CDN 地址。未删除或修改 CDN 上的视频文件本身，也未将媒体文件复制进仓库或重新上传。
- 标签：日常、旅行、随拍；文末保留井号标签，沿用当前文章页标签链接处理方式。
- 完整发布正文及保留的 23 张图片地址保存在上述文章文件中，作为本次发布版本的唯一准据。
- 未修改：主题、布局、CSS、导航、配置、首页及其他文章。
- 视频删除修正提交 SHA：10d5b2d5fa13481c354d325fb90e79f94c6b1451。
- 部署状态：视频删除修正已提交到 master；尚待核实 GitHub Pages 构建及线上文章、图片显示。
- 撤稿记录（2026-11-26）：用户要求删除《古城慢行》，已从 `_posts/2026-11-26-gucheng-manxing.md` 删除该文章；删除提交 SHA：`26056c9daf7a8a23989eefeffff8eadfe2d5b416`。本条保留发布历史记录，不代表文章仍在线。


---

## 22. 新文章：Cloudflare Workers 免费计划开放邮件发送（2026-11-26）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 文章标题：Cloudflare Workers 免费计划开放邮件发送
- 文章路径：`_posts/2026-11-26-cloudflare-workers-email-sending-free.md`
- 文章提交 SHA：`ef1737ed5d0680a264150a5d4e9d973207d8c5bf`
- 日期：2026-11-26。
- 内容依据：用户提供的 Cloudflare 官方更新说明（https://developers.cloudflare.com/changelog/post/2026-11-24-email-sending-workers-free/）。
- 文章内容：介绍 Email Sending 在 Workers Free 计划上线、可通过 Workers 绑定/REST API/SMTP 向已验证地址发送邮件，以及向任意收件人发送邮件需要 Workers Paid 计划。
- 标签：Cloudflare、Workers、邮件服务、开发工具；文末保留井号标签。
- 图片：用户提供了一张 Cloudflare Email Sending 公告配图；本次文章未嵌入该图片，因为当前 GitHub 文件写入流程未能将上传图片作为二进制文件提交。文章正文和官方文档链接已发布。
- 未修改：主题、布局、CSS、导航、配置、首页及其他文章。
- 部署状态：文章已提交到 master；GitHub Pages 构建及线上页面仍待核实。


### 22.1 补充文章配图（2026-11-26）

- 用户提供的 Cloudflare Email Sending 公告配图已转换为 WebP 并上传至仓库：`assets/images/cloudflare-workers-email-sending.webp`。
- 图片尺寸：900 × 473；文件大小约 9.3 KB。
- 已更新文章 `_posts/2026-11-26-cloudflare-workers-email-sending-free.md`，在正文开头插入仓库内图片引用：`/assets/images/cloudflare-workers-email-sending.webp`。
- 图片与文章更新提交 SHA：`9dab6aabaedf0ae0f99ece08e9bf3c105ee73b75`。
- 本次仅新增图片文件并更新该文章；未修改主题、布局、CSS、导航、配置或其他文章。
- 更正第 22 节此前“文章未嵌入图片”的记录：该状态已由本次提交修正。
- 部署状态：已推送到 `master`；GitHub Pages 构建及线上图片显示待核实。


---

## 23. 新文章：VERA20K（2026-11-26）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 文章标题：VERA20K
- 文章路径：`_posts/2026-11-26-vera20k.md`
- 文章提交 SHA：`44ec0d8baac91369a1779777cfd1badc07ef0099`
- 日期：2026-11-26。
- 用户提供的正文按原文完整保留，未改写，仅添加 Front Matter、Markdown 结构及文末井号标签。
- 项目链接：`https://github.com/YuriPlanet/vera20k`
- 图片：已在文章开头插入用户提供的图床图片：`https://i.134688.xyz/file/1795693982774_vera20k-screenshots.webp`（原文件名 vera20k-screenshots.png）。配图更新提交 SHA：`a2a926fe843a2cdb4b461dc15250c05dd5dfb5f0`。
- 未修改：主题、布局、CSS、导航、配置、首页及其他文章。
- 部署状态：文章及配图引用已提交到 master；GitHub Pages 构建及线上页面待核实。

### 发布正文原文

对于很多老玩家来说，《红色警戒2》不只是一款游戏，更是一段青春。那些熟悉的地图、坦克集结的轰鸣声，还有和朋友熬夜对战的日子，至今仍然让人怀念。

如今，VERA20K 想让这份经典拥有更大的战场。

这是一个用 Rust 开发的《红色警戒2：尤里的复仇》开源引擎，支持单张地图最多 20,000 个单位，最多 120 名玩家参与离线遭遇战，并支持 Windows、macOS 和 Linux。

想象一下，当年只能摆满半张地图的坦克集群，如今可以铺满整个战场。熟悉的还是那个红警，只是这一次，战争的规模可以远超记忆。

也许老玩家期待的从来不只是更好的画面，而是有一天，还能重新找回当年那种热血沸腾的感觉。

🔗 https://github.com/YuriPlanet/vera20k


---

## 24. 网站标题与文章正文各放大 1px（2026-11-26）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 用户确认：网站标题及文章页内容文字各放大 1 号（1px）。
- 修改文件：`css/override.css`
- 网站标题：桌面端原 `2rem`，调整为 `calc(2rem + 1px)`；手机端原 `1.4rem`，调整为 `calc(1.4rem + 1px)`。
- 文章正文：新增 `.post-content { font-size: calc(1rem + 1px); }`，只调整正文容器，不改变文章标题、首页文章列表、网站副标题。
- 保留原有字体、颜色、行距、导航、图片、布局、主题及其他 CSS。
- 样式提交 SHA：`97365a41947767727b51d763abc4d2abad27b4be`。
- 部署状态：已推送至 master；对应 GitHub Pages 构建和线上显示待核实。
- 下一步：检查对应 Actions 工作流；用户在 Android 手机上刷新网站，确认字号观感。


---

## 25. 新文章：中文，为什么总能四两拨千斤？（2026-11-27）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 文章标题：中文，为什么总能四两拨千斤？
- 文章路径：`_posts/2026-11-27-zhongwen-de-liliang.md`
- 文章提交 SHA：`390b6bfd660e6c6149380e50ce90d8dbaba4ac56`
- 日期：2026-11-27。
- 内容依据：用户提供的中文原稿。
- 整理方式：按主题分为四个小节及结尾短评，增加段落和小标题；保留原稿的叙述顺序、主要例子和观点。
- 文字校正：将明显误写的“看 Poe 不说 Poe”修正为“看破不说破”；将“从 Poe 防到凡尔赛”整理为“再到凡尔赛”，避免保留无法判断含义的错字。
- 未进行外部事实核查；文中关于联合国文件中文版篇幅及语言结构比较的说法，作为用户原稿中的叙述保留，不代表本次已独立验证。
- 标签：中文、语言、文字、互联网文化；文末保留井号标签。
- 图片：用户未提供配图，本次未添加图片。
- 未修改：主题、布局、CSS、导航、配置、首页及其他文章。
- 部署状态：文章已提交到 master；GitHub Pages 构建及线上页面待核实。



---

## 26. 新文章：iPhone users are being hacked on a massive scale（2026-11-28）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 文章标题：iPhone users are being hacked on a massive scale
- 文章路径：`_posts/2026-11-28-iphone-users-being-hacked-ios-warning.md`
- 文章提交 SHA：`ad671eb6be6dd84b88d6e58c7bb651e70d59e5e2`
- 日期：2026-11-28。
- 内容依据：用户提供的英文原文和 Telegram 截图。
- 正文：用户提供的四行英文警告按原文保留，未翻译、未改写。
- 标签：iPhone、iOS、Security、Cybersecurity。
- 图片：已检查用户上传的 Telegram 截图（1536 × 1364 JPEG），但尚未写入仓库或嵌入文章；配图上传仍待完成，不应将文章标记为图文完整。
- 修改范围：只新增文章；未修改主题、布局、CSS、导航、配置、首页或其他文章。
- 部署状态：文章已提交至 master；GitHub Pages 构建及线上页面待核实。
- 后续任务：将截图上传至 `assets/images/` 并在文章中添加本地图片引用，再核实 Pages 构建及图片显示。


---

## 27. 新文章：微软推进以 Windows 内置驱动取代部分第三方驱动（2026-11-28）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 文章路径：`_posts/2026-11-28-microsoft-windows-inbox-drivers.md`
- 文章提交 SHA：`c72c1bcb02fda73a95d64bf192bcea6117d829ef`
- 日期：2026-11-28。
- 内容依据：用户提供的中文稿及 TechSpot 报道（2026-11-27）：https://www.techspot.com/news/114721-microsoft-wants-replace-most-third-party-device-drivers.html
- 正文：介绍微软推进 Windows 内置驱动的方向，涉及 Windows Ready Print、SoundWire、SDCA、I3C、USB 以太网、MIPI 摄像头及 Driver Quality Initiative（DQI）。补充说明第三方驱动并非立即消失。
- 标签：Windows、Microsoft、驱动、系统安全；文末保留井号标签。
- 图片：用户未提供配图，本次未添加图片。
- 未修改：主题、布局、CSS、导航、配置、首页及其他文章。
- 完整发布正文保存在上述文章文件中，作为发布版本的唯一准据。
- 部署状态：文章已提交到 master；GitHub Pages 构建及线上页面待核实。


---

## 28. 新文章：过场动画已达 30FPS！民间移植 PC 版《GTA6》游戏突飞猛进（2026-11-28）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 文章路径：`_posts/2026-11-28-gta6-unofficial-pc-port-30fps.md`
- 文章提交 SHA：`cea302e126f3c8bad9b583b9c8704696834a5f01`
- 内容依据：用户提供的中文稿，并核对 IT之家、PortWatch VI、Notebookcheck、GitHub 官方 DMCA 通知及 PC Gamer 报道。
- 正文：介绍 CGBJ、NotNozy 等民间移植项目的阶段性帧率报告；区分过场动画约 30 FPS 与实际游戏约 20 FPS 的报告；说明 Boyoo 私人版本成绩尚未独立验证；补充 PS5 游戏文件疑似泄露、Take-Two 对 3,007 个关联仓库发起 DMCA 下架，以及 GitHub 官方宣传 AnyPS5 后删除 X 帖子的事件。
- 重要限定：所有民间项目完成度和帧率均为特定时间点、特定测试条件下的报告，不代表稳定、完整或官方 PC 版本。
- 来源链接保留在文章末尾，包括 IT之家、PortWatch VI、Notebookcheck、GitHub DMCA 通知和 PC Gamer。
- 图片：用户未提供配图，本次未添加图片。
- 未修改：主题、布局、CSS、导航、配置、首页及其他文章。
- 部署状态：文章已提交至 master；GitHub Pages 构建及线上页面待核实。


### 28.1 文章版式调整（2026-11-28）
- 按用户要求，删除《过场动画已达 30FPS！民间移植 PC 版〈GTA6〉游戏突飞猛进》正文中的所有二级标题，改为连续自然段；保留原有正文、引用和来源链接。
- 更新提交 SHA：`ef400489a6d61da18519193e225ffbe7efd3a7db`。
- 仅修改该文章文件；部署状态待核实。


---

## 29. 新文章：Chrome 开源 Modern Web Guidance（2026-11-30）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 文章标题：Chrome 开源 Modern Web Guidance，帮助 AI 编程工具采用现代前端实践
- 文章路径：`_posts/2026-11-30-chrome-modern-web-guidance.md`
- 文章提交 SHA：`7bdceaa52cfa921687b6667794c1a72c0bfb7053`
- 内容依据：Chrome for Developers 官方文档 https://developer.chrome.com/docs/modern-web-guidance?hl=zh-cn 及官方 GitHub 仓库 https://github.com/GoogleChrome/modern-web-guidance。
- 正文：介绍 Modern Web Guidance 技能包如何引导 AI 编码工具采用现代 HTML、CSS、JavaScript 和浏览器能力；补充 200 多项专家审核指南、浏览器兼容目标，以及 legacy-scan 对旧项目的扫描和现代化改造能力。
- 版式：按用户要求使用连续自然段，不添加大小标题；保留官方文档及 GitHub 仓库链接。
- 标签：前端、Chrome、Google、AI、Web开发；文末保留井号标签。
- 图片：用户未提供配图，本次未添加图片。
- 未修改：主题、布局、CSS、导航、配置、首页及其他文章。
- 部署状态：文章已提交到 master；GitHub Pages 构建及线上页面待核实。


---

## 30. 首页文章标题交互样式调整（2026-12-01）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 修改文件：`css/override.css`、`.github/PROJECT-RECORD.md`
- 首页文章标题默认使用深色文字，取消默认下划线；已访问链接同样保持深色。
- 鼠标悬停、键盘聚焦及按下链接时，在标题文字下方显示主题红棕色横线；键盘聚焦另有清晰轮廓提示。
- 点击行为保持原样：标题链接仍直接进入对应文章详情页。
- 修改范围仅限首页文章列表标题，不修改首页模板、日期、摘要、分隔线、文章详情页或其他页面。
- CSS 与本条记录首次提交 SHA：`28bd4761d8bc93bfdff4947b4039bd31b78282cd`。
- 本次记录补充提交：待提交。
- 部署状态：GitHub Pages 工作流已触发，当前仍在运行；构建结果及手机端实际显示待核实。


---

## 31. 文章详情页标题点击反馈（2026-12-01）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 修改文件：`_layouts/post.html`、`css/override.css`、`.github/PROJECT-RECORD.md`
- 文章详情页标题点击后增加红棕色横线；通过标题伪元素绘制单条横线，不使用文字下划线，避免多行标题每行重复出现。
- 点击状态通过标题的 `is-title-active` class 保留；不改变标题文字、日期、作者、分享区、正文、导航或首页已有交互。
- 首页文章标题样式保持上一轮不变。
- 本次代码提交 SHA：`8f2b722c1e19f45dd65d6ed59a3b7ece4941a1ce`。
- 本条项目记录补充提交：待提交。
- 部署状态：提交后待核实 GitHub Pages 构建及手机端多行标题显示。


### 31.1 文章详情页标题横线点击其他区域后自动消失（2026-12-01）

- 仓库：`mymsnn/mymsnn.github.io`
- 分支：`master`
- 修改文件：`_layouts/post.html`、`.github/PROJECT-RECORD.md`
- 保留标题点击后显示红棕色横线的效果；新增页面级点击监听。
- 当用户点击文章标题以外的页面区域时，移除标题的 `is-title-active` 状态，横线随即消失；点击标题本身仍显示横线。
- 不修改横线颜色、粗细、多行标题显示方式、首页标题交互或其他页面样式。
- 代码提交 SHA：`bb5a7e5ffb4f69802ad7de0fbc06dd3a5950256e`。
- 本条项目记录提交：待核实。
- 部署状态：已推送到 `master`；GitHub Pages 构建及线上交互待核实。


---

## 32. 新文章：英伟达发布太空数据中心，与 SpaceX 合作设计轨道计算系统（2026-12-01）

- 发布目标：My MSnN（Jekyll）与 134688.xyz（Astro）两个博客。
- My MSnN 仓库：`mymsnn/mymsnn.github.io`，分支：`master`。
- My MSnN 文章路径：`_posts/2026-12-01-nvidia-spacex-space-computing.md`。
- My MSnN 文章提交 SHA：`218555f8fd02b4c8a3ea9b811ad3ae0779d3612c`。
- Astro 仓库：`myogg/astro`，分支：`main`。
- Astro 文章路径：`src/content/post/2026-12-01-nvidia-spacex-space-computing.md`。
- Astro 文章提交 SHA：`7dab405bcdfe5c9d3eb28e9bfc2b09fd27861c82`。
- 图片：使用用户提供的图床地址 `https://i.134688.xyz/file/1796133334477_IMG_20261201_215424_347.webp`，已在两个版本的正文开头嵌入；Astro Front Matter 的 image 字段也指向该图片。
- 官方来源：NVIDIA Newsroom，https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex 。
- 内容依据：用户提供的中文稿；发布时核对了 NVIDIA 2026-12-01 官方公告。正文保留用户提供的主要信息和表述，未扩写未提供的技术细节。
- 未修改：My MSnN 的主题、布局、CSS、导航、配置及其他文章；Astro 的主题、布局、组件和其他文章。
- 部署状态：两篇文章已分别提交到指定分支；GitHub Pages / Cloudflare Pages 构建结果及两个网站的线上显示均待核实。

### 发布正文

英伟达发布面向太空数据中心的计算平台。平台的核心是英伟达与 SpaceX 共同设计的 Kyber Galaxy 系统，基于 Vera Rubin NVL72，体积为地面版本的三分之一。

英伟达称，该系统计划搭载 SpaceX 的太阳能卫星进入近地轨道，用于处理卫星观测数据，并承接来自地面的 AI 推理任务。

🔗 [NVIDIA Newsroom](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex)

图片：`https://i.134688.xyz/file/1796133334477_IMG_20261201_215424_347.webp`


---

## 33. 新文章：Apple Music 发布 2026 年度中国大陆最热歌曲榜（2026-12-02）

- 发布目标：My MSnN（Jekyll）与 134688.xyz（Astro）两个博客。
- My MSnN 仓库：`mymsnn/mymsnn.github.io`，分支：`master`。
- My MSnN 文章路径：`_posts/2026-12-02-apple-music-china-mainland-top-songs.md`。
- My MSnN 首次文章提交 SHA：`0b6fdadb34a271f8eb5c1db3754271f60b83c06a`；修正 Apple Music 链接后的文章提交 SHA：`855fa211d3137554829230a525da436c816b3ebf`。
- Astro 仓库：`myogg/astro`，分支：`main`。
- Astro 文章路径：`src/content/post/2026-12-02-apple-music-china-mainland-top-songs.md`。
- Astro 首次文章提交 SHA：`64b414e7d84c31a13f36a508c9e4075c2388c457`；修正 Apple Music 链接后的文章提交 SHA：`c81365932c1018efefa0d0d66f1ca41dea9fb016`。
- 图片：使用用户提供的 WebP 图床地址 `https://i.134688.xyz/file/1796176424173_IMG_20261202_095225_899.webp`，已嵌入两篇文章正文开头；Astro Front Matter 的 `image` 字段也指向该图片。
- 内容依据：用户提供的新闻稿和 Apple Music 中国大陆歌单链接。正文保留用户提供的信息，未额外添加未经提供的榜单内容。
- 标签：Apple Music、音乐、年度榜单、周杰伦。
- 本次另发现两个博客已有 2026-12-01 的 Apple Music Replay 全球年度榜单文章；本篇为中国大陆 100 首歌单，另建独立文章，没有覆盖或修改旧文。
- 未修改：两个博客的主题、布局、组件、CSS、导航、配置及其他文章。
- 部署状态：文章已提交到指定分支；GitHub Pages / Cloudflare Pages 构建结果及两个网站的线上文章、图片显示均待核实。

### 发布正文

Apple Music 公布“2026 年度最热歌曲：中国大陆”歌单，共 100 首。歌单介绍称，中国大陆播放量最高的 100 首歌曲中，超过八成来自华语流行音乐“黄金时代”，周杰伦《晴天》《搁浅》《七里香》位列前三。

🔗 [Apple Music 年度最热歌曲：中国大陆](https://music.apple.com/cn/playlist/2026-%E5%B9%B4%E5%BA%A6%E6%9C%80%E7%83%AD%E6%AD%8C%E6%9B%B2-%E4%B8%AD%E5%9B%BD%E5%A4%A7%E9%99%86/pl.2116f242f1b4424486cc60274bd50776)

图片：`https://i.134688.xyz/file/1796176424173_IMG_20261202_095225_899.webp`


---

## 34. 新文章：到了这个年纪，渐渐成了送别的人（2026-12-02）

- 发布目标：My MSnN（Jekyll）与 134688.xyz（Astro）两个博客。
- My MSnN 仓库：`mymsnn/mymsnn.github.io`，分支：`master`。
- My MSnN 文章路径：`_posts/2026-12-02-songbie-de-ren.md`。
- My MSnN 文章提交 SHA：`62b29f01fb29c395d92e933d0156fa6cbed6dbea`。
- Astro 仓库：`myogg/astro`，分支：`main`。
- Astro 文章路径：`src/content/post/2026-12-02-songbie-de-ren.md`。
- Astro 文章提交 SHA：`9782114d75ef3a48c84c419e83e3ca8cf9d79a44`。
- 标题：到了这个年纪，渐渐成了送别的人。
- 内容依据：用户提供的原文；保留原文四段文字及结尾爱心表情，仅添加标题、Front Matter 和标签，未擅自扩写或改写。
- 图片：用户未提供配图，本次未添加图片。
- 未修改：两个博客的主题、布局、组件、CSS、导航、配置及其他文章。
- 部署状态：两篇文章均已提交至指定分支；GitHub Pages / Cloudflare Pages 构建结果及两个网站的线上显示待核实。

### 发布正文

到了这个年纪，渐渐发现，人生最难过的不是相聚时的离别，而是身边熟悉的人，一个接一个地老去、离开。

小时候觉得老人离我们很远，后来才明白，不知不觉间，我们也成了送别他们的那一代人。

每一次送别，都像是在提醒我们：岁月真的不等人。

愿老人们一路走好，也愿还在身边的人，都能平安健康。❤️


---

## 35. 新文章：超新星遗骸 Pa 30 的最新影像揭示“珍珠串”般的气体结块（2026-12-05）

- 发布目标：My MSnN（Jekyll）与 134688.xyz（Astro）两个博客。
- My MSnN 仓库：`mymsnn/mymsnn.github.io`，分支：`master`。
- My MSnN 文章路径：`_posts/2026-12-05-pa30-supernova-remnant-pearl-like-knots.md`。
- My MSnN 文章提交 SHA：`2b060c06b0880ce4975bdb4a66e6be8c412de4c5`。
- Astro 仓库：`myogg/astro`，分支：`main`。
- Astro 文章路径：`src/content/post/2026-12-05-pa30-supernova-remnant-pearl-like-knots.md`。
- Astro 文章提交 SHA：`ca89f2831677601b0ae0b583b8dea142cefef0ce`。
- 标题：超新星遗骸 Pa 30 的最新影像，揭示“珍珠串”般的气体结块。
- 图片：使用用户提供的 WebP 图床地址 `https://i.134688.xyz/file/1796435994629_IMG_20261205_095822_512.webp`，已嵌入两篇文章正文开头；Astro Front Matter 的 `image` 字段也指向该图片。
- 来源：Phys.org，https://phys.org/news/2026-10-images-unique-supernova-remnant-reveal.html 。已核对原文及论文摘要；文章采用自然分段，不添加大小标题。
- 内容要点：Pa 30 距地球约 7,500 光年；与公元 1181 年历史“客星”记录相关；可能属于 Iax 型超新星遗骸；硫/氧窄带观测辨认出的丝状结构约为此前的 10 倍，呈串珠状气体结块；中央恒星残骸横向速度上限约为每秒 100 公里。
- 未修改：两个博客的主题、布局、组件、CSS、导航、配置及其他文章。
- 部署状态：文章已提交至指定分支；GitHub Pages / Cloudflare Pages 构建结果及两个网站的线上文章、图片显示待核实。

### 发布正文

天文学家利用位于夏威夷莫纳克亚的双子座北望远镜（Gemini North），拍摄到迄今最清晰的超新星遗骸 Pa 30 影像。过去看起来像烟花一样向外放射、平滑延伸的丝状结构，如今被发现并非连续的气体条纹，而是由一连串紧密排列的气体结块组成，远远看去就像串在一起的珍珠。

Pa 30 距离地球约 7,500 光年，是银河系目前唯一已知的这类超新星遗骸。它最特别的地方，是中心还留有一颗没有在爆炸中完全摧毁的恒星残骸，因此被称为“僵尸星”。

Pa 30 于 2013 年由一位公民科学家发现。后续研究将它与公元 1181 年中国、日本和阿拉伯历史文献中记载的“客星”联系起来，认为它很可能就是当年那次超新星爆发留下的遗迹。这也让 Pa 30 成为少数能够与望远镜时代以前的历史超新星记录相对应的天体之一。

研究人员推测，Pa 30 可能源自一种罕见的 Iax 型超新星爆发。一种可能的起源是两颗白矮星发生碰撞或合并。这类爆发并不会像典型超新星那样彻底摧毁前身天体，而可能留下部分恒星残骸，中央这颗“僵尸星”正是重要线索。

这次观测使用窄带滤镜，重点分析了硫和氧的发射线。研究团队辨认出的丝状结构数量约为此前的 10 倍，并首次清楚显示，这些结构实际上是由尺度相近的气体结块串联而成，而不是平滑连续的放射状条纹。

研究人员还发现，Pa 30 星云的几何中心与中央恒星残骸的位置几乎重合。这意味着爆炸后留下的恒星没有受到明显的横向推移，其横向速度上限约为每秒 100 公里。这一结果也为研究爆炸过程是否对称，以及 Iax 型超新星如何形成，提供了新的观测依据。

目前，Pa 30 仍是银河系中唯一已知的此类遗骸。这些像珍珠串一样排列的气体结块，为科学家理解这场发生在近九百年前的恒星爆炸提供了新的线索，也将成为检验 Iax 型超新星模型的重要依据。

🔗 [Phys.org：Striking new images of unique supernova remnant reveal pearl-like chains](https://phys.org/news/2026-10-images-unique-supernova-remnant-reveal.html)


---

## 36. 新文章：Google 发布 Android 18 首个测试版（2026-12-05）

- 发布目标：My MSnN（Jekyll）与 134688.xyz（Astro）两个博客。
- My MSnN 仓库：`mymsnn/mymsnn.github.io`，分支：`master`。
- My MSnN 文章路径：`_posts/2026-12-05-android-18-first-beta.md`。
- My MSnN 文章提交 SHA：`b6f23400df372f34486bb1671714ec1fda00f113`。
- Astro 仓库：`myogg/astro`，分支：`main`。
- Astro 文章路径：`src/content/post/2026-12-05-android-18-first-beta.md`。
- Astro 文章提交 SHA：`d61c7e42546de44783b084e8ebd5363153bf22cc`。
- 标题：Google 发布 Android 18 首个测试版，计划约每两周更新一次。
- 内容依据：用户提供的中文新闻稿；保留其主要信息和时间安排，未额外扩写。
- 视频：使用用户提供的 MP4 地址 `https://i.134688.xyz/file/1796450871964_s1m1.mp4`，在两个版本的正文中均使用原生 HTML5 `<video controls playsinline>` 播放器直接嵌入，未改成普通下载链接。
- 来源：Android Developers，https://developer.android.com/blog/posts/the-first-beta-of-android-18 。
- 图片：用户未提供图片，本次未添加图片。
- 未修改：两个博客的主题、布局、组件、CSS、导航、配置及其他文章。
- 部署状态：两篇文章已提交到指定分支；GitHub Pages / Cloudflare Pages 构建结果及两个网站的线上文章、视频播放情况待核实。

### 发布正文

Google 发布 Android 18 首个测试版，为后台服务引入按进程设置的内存软上限，将无锁消息队列扩展到所有应用，并在照片选择器中加入相机入口。

Google 计划约每两周推送一次测试版更新，目标是在 2027 年 2 月达到平台稳定阶段，届时将敲定 SDK 和 NDK 接口。路线图显示，正式版计划于 2027 年第二季度发布。

视频：`https://i.134688.xyz/file/1796450871964_s1m1.mp4`

🔗 [Android Developers：The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18)


### 第 36 条后续修订：将 Android 18 文章视频替换为图片（2026-12-05）

- 用户反馈原 MP4 文件较大、加载较慢，要求改用其提供的截图。
- 新图片：`https://i.134688.xyz/file/1796451115306_Screenshot_20261205_141131_com_hihonor_photos_SlotAlbumActivity.webp`。
- Astro（`myogg/astro`，`main`）：更新 `src/content/post/2026-12-05-android-18-first-beta.md`，移除 HTML5 视频播放器，改为 Markdown 图片，并设置 Front Matter 的 `image` 字段。提交 SHA：`3531ea4279a95b398f53f79b1d1602fe8bd119d7`。
- My MSnN（`mymsnn/mymsnn.github.io`，`master`）：更新 `_posts/2026-12-05-android-18-first-beta.md`，移除 HTML5 视频播放器，改为 Markdown 图片。提交 SHA：`6cdcd3aa485484eb7df572480bd89b99ac557d14`。
- 原 MP4 不再由这两篇文章加载；文章文字及 Android Developers 来源链接保持不变。
- 未修改主题、布局、CSS、导航或其他文章。
- 部署状态：替换已推送到两个指定分支；两个站点的构建及图片线上显示待核实。


---

## 37. 新文章：天问二号首次成功采样：从地球准卫星到主带彗星（2026-12-06）

- 发布目标：My MSnN（Jekyll）与 134688.xyz（Astro）两个博客。
- My MSnN 仓库：`mymsnn/mymsnn.github.io`，分支：`master`。
- My MSnN 文章路径：`_posts/2026-12-06-tianwen-2-asteroid-sampling.md`。
- My MSnN 文章提交 SHA：`f1c7006d39410a6a3f18451ffac0efb3c56fcc5c`。
- Astro 仓库：`myogg/astro`，分支：`main`。
- Astro 文章路径：`src/content/post/2026-12-06-tianwen-2-asteroid-sampling.md`。
- Astro 文章提交 SHA：`b9bb494ac0dc49d5c89a477d2c4cd2d16613f4c2`。
- 标题：天问二号首次成功采样：从地球准卫星到主带彗星。
- 图片：使用用户提供的 WebP 地址 `https://i.134688.xyz/file/1796548124839_10760429.webp`，已嵌入两篇文章正文开头；Astro Front Matter 的 `image` 字段也指向该图片。
- 内容依据：用户提供的原稿，并核对国家航天局、国家空间科学数据中心及 2026 年天问二号任务设计论文。调整了小行星带形成机制、土星环结构等科普表述；未改变文章主题。
- 内容要点：2026 年 12 月 5 日首次成功采集 2016 HO3 样品；准卫星并非地球天然卫星；2027 年 4 月前继续采样和探测；返回舱带样品返回，主探测器借助地球引力辅助继续前往 311P；说明主带彗星、小行星带与土星环的区别。
- 来源链接保留在文章末尾：国家航天局、国家空间科学数据中心、Springer 任务设计论文。
- 未修改：两个博客的主题、布局、组件、CSS、导航、配置及其他文章。
- 部署状态：文章已提交到指定分支；GitHub Pages / Cloudflare Pages 构建结果及两个网站的线上文章、图片显示待核实。

### 发布正文

中国天问二号探测器在 2026 年 12 月 5 日完成了对小行星 2016 HO3 的首次采样，并成功获取样品。这是中国首次实施小行星采样返回任务中的重要一步。探测器并没有像着陆器那样停留在小行星表面，而是采用短暂接触采样的方式：它在距离目标约 30 米的高度自主完成速度、姿态匹配和采样区对准，随后垂直下降、接触采样，完成操作后迅速复飞。

2016 HO3 又称 Kamo'oalewa，是一颗地球准卫星。它并不真正绕地球运行，而是和地球一样绕太阳公转，只是在轨道上长期伴随地球，因此从地球上看，像是一直跟在我们身边。它与地球的距离会随轨道变化，通常相隔一千多万至数千万公里，远远不是月球那样的地球天然卫星。

选择这颗小行星，既考虑了探测器能够抵达的轨道条件，也看重它的科学价值。它可能保留着太阳系早期形成阶段的物质信息。通过带回样品，科学家可以在地面实验室中进一步分析其物理性质、化学和矿物组成，帮助理解近地小天体的来源与演化，也为小行星风险评估和防御研究积累数据。

首次采样成功并不意味着任务结束。在 2027 年 4 月启程返回地球前，天问二号还计划在确保探测器安全的前提下，继续开展科学观测，并视情况尝试再次采样。返回途中，探测器会释放一个小型返回舱，让它携带样品返回地面；主探测器则不会随返回舱一起着陆。完成分离后，主探测器将借助地球引力辅助改变飞行轨道，继续前往下一个目标——主带彗星 311P。

311P 位于火星与木星之间的小行星带。它被称为“主带彗星”，是因为它的轨道位于小行星带，却又表现出类似彗星的活动特征。探测它，有助于研究小行星与彗星之间的联系，以及太阳系小天体的物质组成和演化过程。天问二号采用化学推进与离子电推进相结合的方式，为这段漫长的深空旅程提供动力支持。

说到小行星带，它并不是一片天体密密麻麻挤在一起的区域。它大致分布在火星和木星轨道之间，整体像一个环绕太阳的宽阔圆环。木星引力扰动和轨道共振等因素影响了这一区域物质的聚集与演化，使大量天体没有形成一颗大型行星，而是以众多小行星的形式存在。不过，小行星带内部其实十分空旷，天体之间往往相隔很远，探测器穿越其中并不会像电影里那样需要躲避密集的石块。

土星环则是另一种景象。环中的冰块、岩石碎屑和尘埃受到土星引力束缚，沿着不同轨道围绕土星运行。它们并不是一整块连续、坚硬的圆盘，而是由无数颗粒组成。远远望去，颗粒反射阳光，才形成明亮连贯的环状光带。与空旷的小行星带相比，土星环的颗粒分布要密集得多，但它同样不是实心结构。

天问二号的特别之处，在于一次发射将两个相距遥远、性质不同的探测目标串联起来：先对近地小行星 2016 HO3 采样并把样品送回地球，再让主探测器继续奔赴主带彗星 311P。一次任务跨越小行星采样返回和彗星近距离探测两个阶段，也让我们有机会从不同类型的小天体中，寻找太阳系早期演化留下的线索。

🔗 [国家航天局：天问二号探测器首次成功开展小行星采样](https://www.cnsa.gov.cn/english/n6465652/n6465653/c10820726/content.html)

🔗 [国家空间科学数据中心：天问二号任务介绍](https://www.nssdc.ac.cn/nssdc_zh/html/task/tianwen2.html)

🔗 [Tianwen-2 Mission of China's Planetary Exploration Program（任务设计论文）](https://link.springer.com/article/10.1007/s11214-026-01268-9)


### 第 37 条补充修订：加入天问二号任务飞行流程图（2026-12-06）

- 用户提供图片：`https://i.134688.xyz/file/1796548454168_11214_2026_1268_Fig2_HTML.webp`。
- 图片放置位置：首次采样、返回舱分离及地球引力辅助的任务流程段落之后，311P 介绍段落之前。
- 图注说明其为天问二号整体飞行流程示意图，涵盖发射、2016 HO3 交会与探测、采样、返回舱分离、地球引力辅助、后续小天体飞掠及抵达 311P；注明来源为 Zhang 等发表于 *Space Science Reviews*（2026）的任务论文 Fig. 2。
- Astro（`myogg/astro`，`main`）：`src/content/post/2026-12-06-tianwen-2-asteroid-sampling.md`，提交 SHA：`4efcc92879a9798be4f540b464914b87bdcaf6aa`。
- My MSnN（`mymsnn/mymsnn.github.io`，`master`）：`_posts/2026-12-06-tianwen-2-asteroid-sampling.md`，提交 SHA：`6a0327d343be2607626325dc60a671e659d602ea`。
- 未修改文章其他段落、博客主题或布局。
- 部署状态：文件已提交；线上图片显示及部署状态待核实。


---

## 38. 新文章：Telegram 上线账号恢复申诉页面（2026-12-07）

- 发布目标：My MSnN（Jekyll）与 134688.xyz（Astro）两个博客。
- My MSnN 仓库：`mymsnn/mymsnn.github.io`，分支：`master`。
- My MSnN 文章路径：`_posts/2026-12-07-telegram-account-recovery-page.md`。
- My MSnN 文章提交 SHA：`3232062c9644967d6ac4976101331d0648c12682`。
- Astro 仓库：`myogg/astro`，分支：`main`。
- Astro 文章路径：`src/content/post/2026-12-07-telegram-account-recovery-page.md`。
- Astro 文章提交 SHA：`be5480b10c27b43b94073045218e72d88e1c473f`。
- 标题：Telegram 上线账号恢复申诉页面。
- 内容依据：用户提供的消息稿；按两个博客各自的 Front Matter 格式发布，未添加图片。
- 官方恢复页面：https://telegram.org/restore
- 消息来源：Telegram Info，https://t.me/tginfo/4465
- 未修改：两个博客的主题、布局、组件、CSS、导航、配置及其他文章。
- 部署状态：文章已提交至指定分支；GitHub Pages / Cloudflare Pages 构建结果及两个网站的线上文章显示待核实。

### 发布正文

Telegram 官网近日上线了账号恢复页面，供账号被他人盗用、或因其他原因失去账号访问权限的用户提交申诉。

用户打开恢复页面后，系统会逐步询问相关情况，并引导用户将申诉提交给 Telegram 管理团队。

Telegram 建议，用户尽量使用平时登录该账号时常用的设备和网络连接填写申诉信息，以便平台更准确地核实情况，并加快处理。

**官方恢复页面：**  
https://telegram.org/restore

**消息来源：** Telegram Info  
https://t.me/tginfo/4465


---

## 39. 新文章：十位哲学家的箴言，读懂世界与自己（2026-12-07）

- 发布目标：My MSnN（Jekyll）与 134688.xyz（Astro）两个博客。
- My MSnN 仓库：`mymsnn/mymsnn.github.io`，分支：`master`。
- My MSnN 文章路径：`_posts/2026-12-07-ten-philosophers-wisdom.md`。
- My MSnN 文章提交 SHA：`4ea17c31f9b4b1bde1ff9b22555e5bfc8185bd5b`。
- Astro 仓库：`myogg/astro`，分支：`main`。
- Astro 文章路径：`src/content/post/2026-12-07-ten-philosophers-wisdom.md`。
- Astro 文章提交 SHA：`46cd2751fece3955df8c478624f2b14e134b7faa`。
- 标题：十位哲学家的箴言，读懂世界与自己。
- 内容依据：用户提供的十位哲学家箴言稿；仅调整为清晰自然的段落，统一序号格式，并补充简短收尾；未添加图片或外部来源。
- 标签：哲学、思考、人生。
- 未修改：两个博客的主题、布局、组件、CSS、导航、配置及其他文章。
- 部署状态：文章已提交至指定分支；GitHub Pages / Cloudflare Pages 构建结果及两个网站的线上文章显示待核实。

### 发布正文

你感受过哲学带来的降维打击吗？短短几句话，就能打破固有的认知，推翻长久以来困住自己的执念。这十位哲学家的箴言，每一句读完都让人有所触动。最后一位，仅用一句话就把语言与思想的边界说得透彻。

**1. 柏拉图：** 你是什么样的人，就会看见什么样的世界。世界本身是中性的，所有偏见、好恶与评判都来自你的内心。心里装着什么，目光就会捕捉到什么。

**2. 叔本华：** 除了生病以外，你所感受到的痛苦都是你的价值观带来的，而非真实存在。很多烦恼不是事情本身伤人，是你对这件事的期待、执念和评判不断折磨你。换一套认知，痛苦或许会自行消散。

**3. 萨特：** 别人眼中的你不是你，你眼中的自己也不是你，你眼中的别人才是你。你看待他人的方式，藏着你全部的认知、欲望与底色。

你对世界所有的解读，都是自我的投射。

**4. 伊壁鸠鲁：** 幸福不是拥有的越多越好，而是欲望越少越自由。物质的追逐永无止境，当需求简化，不再被贪婪裹挟，内心才有余地容纳安宁与喜悦。

**5. 亚里士多德：** 理性的人寻求的不是快乐，而只是没有痛苦。极致的欢愉短暂又容易反噬，成熟的智慧是避开煎熬与内耗，守住平稳自洽的状态。

**6. 蒙田：** 我们的人生由自己的思想塑造，心态就是命运。外界境遇很难全盘掌控，但思想和心态是你唯一可以牢牢握住、重塑人生走向的力量。

**7. 罗素：** 你能在浪费时间中获得乐趣，就不是浪费时间。不必把人生填满功利的目标，发呆、看云、放空，只要是发自内心的享受，就具备它的意义。

**8. 黑格尔：** 一个民族有一群仰望星空的人，他们才有希望。总有人不困于柴米眼前，愿意去思考真理，追寻理想。正是这份仰望，托举着文明向前。

**9. 海德格尔：** 人安静地生活，哪怕只是静静地听着风声，亦能感受到诗意。诗意从不在远方宏大的风景里，学会沉静下来，平凡日常一样可以生出浪漫。

**10. 维特根斯坦：** 语言的边界就是你思想的边界。凡是能够说的事情都能够说清楚，凡不能说的事情就应该保持沉默。我们的思考受限于表达的能力，面对不可言说的奥秘，强行争辩只会徒增误解，沉默本身也是一种智慧。

这十句跨越千年的哲思，字字戳中人心。它们提醒我们，认识世界之前，不妨先看看自己的内心；想要活得自在，也许不必急着改变世界，而是先学会调整看待世界的方式。


---

## 40. 新文章：歌曲《灯花落》（2026-12-07）

- 发布目标：My MSnN（Jekyll）与 134688.xyz（Astro）两个博客。
- My MSnN 仓库：`mymsnn/mymsnn.github.io`，分支：`master`。
- My MSnN 文章路径：`_posts/2026-12-07-deng-hua-luo.md`。
- My MSnN 文章提交 SHA：`9219af391d9d4b0a536999ab1d99ad6801a6bb4c`。
- Astro 仓库：`myogg/astro`，分支：`main`。
- Astro 文章路径：`src/content/post/2026-12-07-deng-hua-luo.md`。
- Astro 文章提交 SHA：`d89d820628466498885f806c1c1ac6cfe07e669b`。
- 标题：灯花落。
- 音频：用户提供的 MP3，`https://i.134688.xyz/file/1796654085874_灯花落.mp3`；两篇文章均加入原生 HTML5 audio 播放器（controls），可在文章页面直接播放，未将音频改为下载附件。
- 歌词：按用户提供的原文分段排版，未擅自改写歌词。
- 未修改：两个博客的主题、布局、组件、CSS、导航、配置及其他文章。
- 部署状态：文章已提交至指定分支；GitHub Pages / Cloudflare Pages 构建结果、线上播放器显示及 MP3 实际播放情况待核实。

### 歌词原文

檐角月，斜照旧窗棂
一壶浊酒，温到三更
你折过的柳，还系在门庭
风一吹，拂落满襟星

往事轻，像薄纸留印
字里行间，写尽别离
我数过更漏，等不到回音
空把相思，熬成了冰心

缘字薄，恨相逢太晚
情字短，难抵岁月寒
一盏残灯，晃乱了从前
照不见，你回眸那一眼

你走之后，灯花无声落
我独坐长夜，把心事抚摩
劳燕分飞，隔了山河辽阔
旧梦一场，醒来只剩寂寞

你走之后，灯花随风落
相思成灰，又被寒风勾勒
满腹离愁，无处向人诉说
我爱不悔，可孤影难成双

镜中颜，渐染了风霜
几段回忆，锁进旧箱
当年离别，渡口水茫茫
一声珍重，各自向远方

缘字薄，恨相逢太晚
情字短，难抵岁月寒
一盏残灯，晃乱了从前
照不见，你回眸那一眼

你走之后，灯花无声落
我独坐长夜，把心事抚摩
劳燕分飞，隔了山河辽阔
旧梦一场，醒来只剩寂寞

你走之后，灯花随风落
相思成灰，又被寒风勾勒
满腹离愁，无处向人诉说
我爱不悔，可孤影难成双

灯花落，人成各
秋水寒，忆成河
莫道相思，断人肠
一盏残灯，照我独酌


### 第 40 条后续修订：为《灯花落》添加头图并优化歌词排版（2026-12-07）

- 用户提供图片：`https://i.134688.xyz/file/1796654730182_1796654677678_edit_381251729407323.webp`，已放在两篇文章正文最前部，位于音频播放器之前；图片采用自适应宽度、居中显示及轻微圆角。
- 歌词原文和段落顺序保持不变；每段居中排版，增加行距、字距和段间留白，提升阅读观感。
- Astro（`myogg/astro`，`main`）：`src/content/post/2026-12-07-deng-hua-luo.md`，本次提交 SHA：`0bfd7d9743ca462e8b93aa1382e3428938901a0d`。
- My MSnN（`mymsnn/mymsnn.github.io`，`master`）：`_posts/2026-12-07-deng-hua-luo.md`，本次提交 SHA：`112209bf6bca7fb62ad5a2b30f16858e0f8b800f`。
- 原 MP3 地址及 HTML5 播放器保持不变；未修改其他文章、主题、布局、CSS、导航或站点配置。
- 部署状态：修改已提交到两个指定分支；两个站点的构建、线上图片显示及播放器实际播放情况待核实。


---

## 41. 新文章：那时候的冬天，真冷（2026-12-08）

- 发布目标：My MSnN（Jekyll）与 134688.xyz（Astro）两个博客。
- My MSnN 仓库：`mymsnn/mymsnn.github.io`，分支：`master`。
- My MSnN 文章路径：`_posts/2026-12-08-na-shi-hou-de-dong-tian-zhen-leng.md`。
- My MSnN 文章提交 SHA：`181a49fff8d3aa382800458ac5dedda7f6ff4ff4`。
- Astro 仓库：`myogg/astro`，分支：`main`。
- Astro 文章路径：`src/content/post/2026-12-08-na-shi-hou-de-dong-tian-zhen-leng.md`。
- Astro 文章提交 SHA：`681bd3d406f758525b0414c4fe668732106e7685`。
- 标题：那时候的冬天，真冷。
- 内容依据：用户与助手共同润色的短文；保留同事说儿子穿单裤子、小时候穿棉衣棉裤、屋檐下尺余长冰溜子、雪一个月化不完等回忆。
- 标签：生活、回忆、冬天。
- 图片：无。
- 本次仅新增两篇文章及更新本项目档案；未修改主题、布局、组件、CSS、导航、站点配置或其他文章。
- 部署状态：文章已提交到两个指定分支；GitHub Pages / Cloudflare Pages 构建结果和线上文章显示待核实。

### 发布正文

同事说，他儿子现在还穿着单裤子。

听他这么一说，我突然想起了我们小时候的冬天。那时候的冬天，可比现在冷多了。

小时候一到冬天，就得穿上厚厚的棉衣棉裤。棉裤穿在身上，走路都不太方便，可还是觉得冷。尤其是下雪的时候，寒风一吹，冻得人直打哆嗦。

那时候，屋檐下经常挂着一尺多长的冰溜子，粗粗细细，一排排垂下来。地上结着冰，路边堆着雪。下一场大雪，好长时间都化不了，有时候一个月过去了，墙角和背阴处还是白茫茫的一片。

再看看现在，冬天好像没那么冷了。孩子们穿着单裤子也能在外面跑来跑去，想想我们小时候，真是没法比。

不知道是天气真的变暖了，还是我们记忆里的冬天格外寒冷。只是每当看到这样的情景，总会想起小时候那些冷得出奇的日子。

那时候觉得冬天太难熬，如今想起来，却又有些怀念。


---

## 42. 新诗：故人心头过（2026-12-08）

- 发布目标：My MSnN（Jekyll）与 134688.xyz（Astro）两个博客。
- My MSnN 仓库：`mymsnn/mymsnn.github.io`，分支：`master`。
- My MSnN 文章路径：`_posts/2026-12-08-gu-ren-xin-tou-guo.md`。
- My MSnN 文章提交 SHA：`f4a197e40a674b8f286593b02391ac8c349ec782`。
- Astro 仓库：`myogg/astro`，分支：`main`。
- Astro 文章路径：`src/content/post/2026-12-08-gu-ren-xin-tou-guo.md`。
- Astro 文章提交 SHA：`7f535882b534b7de2ed7d4ceabfb916cad538183`。
- 标题：故人心头过。
- 内容：用户提供的四句诗，原文照录，居中排版。
- 标签：诗词、故人、时光。
- 配图：为本诗生成一张秋日古镇、临水石桥、暮色灯笼与茶桌的怀旧意境图；图片已生成并提供给用户。当前 GitHub 文本文件写入工具不支持上传二进制图片，因此本次两篇博客文章暂未嵌入该图。
- 未修改：博客主题、布局、组件、CSS、导航、站点配置及其他文章。
- 部署状态：文章已提交到两个指定分支；线上部署状态待核实。

### 发布正文

忽有故人心头过，
半生往事上心头。
曾经把酒言欢处，
如今独自忆春秋。
