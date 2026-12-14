# Enhanced Publisher 本地改动记录

本文件记录在官方插件 `main.js` 上做的本地补丁，便于升级覆盖后重新打补丁。升级插件会覆盖 `main.js`，届时按下面条目重做即可。

> 2026-12-10 起插件 ID 已改为 `enhanced-publisher-nikola`，Obsidian 不再把它当作社区插件，插件列表不会再出现「更新」按钮（见第 3 条）。

## 2026-12-14

### 1. 青黛（Lapis）代码块改成浅色代码卡片

- 位置：`getLapisCSS()` 中 `.wechat-content pre` / `pre code`；新增 `.wechat-code-card`、`.wechat-code-head`、`.wechat-code-dot`、`.wechat-code-lang`
- 原因：原样式是 `#282c34` 近黑底 + 灰字 + One Dark 高亮，配在青黛的蓝白正文里像贴了一块黑板；手机上比正文更抢眼，也更闷
- 改法：
  - 卡片：`#f8fafe` 浅蓝白底、`1px #dfe6f0` 描边、10px 圆角、极浅投影，上下留 24px 间距
  - 字体：13.5px / 1.7 行高，保留横向滚动；不再用 2 倍行高，代码块更紧凑
  - 有语言标记的代码块：顶部加一条 `#eef3fa` 语言栏，左侧 5px 蓝色小圆点 + 小写语言名（javascript / bash / sql…），只用真实 DOM，不用伪元素（微信只保留行内样式）
  - 没有语言标记的块（如字符画图示）和 `text` / `plaintext` 块：只保留卡片，不加语言栏
  - `text` / `plaintext` 块按正文排版：`white-space: pre-wrap`，长句自动换行，不再横向滚动；字符画 / 图示仍保留 `pre` 对齐
- 备份：`main.js.backup-codecard-20261214`

### 2. 青黛专用浅色语法高亮

- 位置：新增 `getLapisHighlightCSS()`，仅在 `themeConfig.style === "lapis"` 时追加在 `getHighlightJSCSS()` 之后
- 原因：原高亮是 One Dark 深色配色（紫 / 绿 / 橙都偏亮），落在浅色卡片上会发灰发脏；其他深色主题继续用原配色
- 改法：注释灰蓝、关键字低饱和紫、字符串深绿、数字赭橙、函数名钢蓝，整体压低饱和度，和青黛的 `#4870ac` 同一气质
- 影响范围：只改青黛；其他主题的高亮完全不动

### 3. 代码高亮与语言标签逻辑

- 位置：`applyCodeHighlighting()`、新增 `decorateLapisCodeBlocks()`、模块级 `CODE_LANGUAGE_LABELS` / `getDeclaredCodeLanguage()` / `formatCodeLanguageLabel()`
- 改法：
  - 有 `language-xxx` 时按声明语言高亮，不再用 `highlightAuto` 猜语言；声明 `text` / `plaintext` 或含框线、箭头字符的图示块跳过高亮，避免字符画被染成花花绿绿
  - 代码块外包一层 `.wechat-code-card`，语言栏写在卡片顶部；`mermaid` / `plantuml` / 含 SVG 的块自动跳过
  - 语言类名同时从 `code` 和 `pre` 上读取，兼容不同渲染器把 `language-xxx` 放在外层的情况
  - 语言别名收敛：`js→javascript`、`py→python`、`sh→bash`、`yml→yaml` 等
- 影响范围：青黛的预览、复制正文、发布草稿共用这条链路；其他主题只受益于「按声明语言高亮」，不会出现代码卡片
- 验证：
  - `node --check` 通过
  - jsdom 跑 `decorateLapisCodeBlocks()`：3 个普通块生成 3 张卡片、1 个语言标签（javascript），`text` 块和字符画块不加标签，mermaid 块跳过，非青黛主题原样返回
  - 用插件真实的 `getLapisCSS()` / `getHighlightJSCSS()` / `getLapisHighlightCSS()` 交给 juice 内联，在 420px 宽度下截图核对，卡片、语言栏、浅色高亮均正常
- 需重启 Obsidian 生效

## 2026-12-10

### 1. 青黛（Lapis）主题加粗不再用渐变底

- 位置：`getLapisCSS()` 中 `.wechat-content strong`
- 原因：公众号合规检测把「文字背景使用渐变」判为风险（`darkmode-no-gradient`），正文加粗的记号笔色带用的是 `background-image: linear-gradient(...)`，导致整段被标记
- 改法：改为纯色块 `background-color: #eef2f8`，去掉 `background-image`；标题、表格、代码块内的 `strong` 显式设为 `background-color: transparent`
- 字号、行距、表格样式未动
- 备份：`main.js.backup-nogradient-20261209`（改动前）

### 2. 复制到 X Articles 时表格转成图片

- 位置：`prepareXArticle()`、`xArticleTableToPng()`、`replaceXTableWithText()`
- 原因：X 的编辑器没有 `table` 元素，原实现把表格压成制表符文本，粘贴后行列全散
- 改法：
  - 顶层表格栅格化为 2 倍分辨率 PNG（宽 700px、白底深字、表头浅灰底），原位替换成 `<img>`，走与正文图片相同的上传/复制链路
  - 只处理顶层表，嵌套表随外层一起画进图片
  - 表格内含图片/图表时降级为文本（栅格化会丢图）
  - 单元格内颜色、底色、链接、列表、引用、标题、删除线、高亮全部写死为白底深字，避免主题里未限定作用域的 CSS 泄漏
  - PNG 超过约 4 MB 或画布边长超过 16000px 时自动降倍率（2 → 1.5 → 1），避免中转把它压成 JPEG 糊掉文字
  - 复选框在清理阶段改成 `☑` / `☐` 文字，勾选状态不再丢失
  - 降级文本的分隔符由制表符改为 ` | `（HTML 会折叠制表符）
  - 新增提示：表格内链接转图后不可点击、列数超过 5 列字偏小、表格高度超过 1600px 手机上要滑动、图片数超 25 张时标明含表格图片几张
- 备份：`main.js.backup-xtable-20261210`（改动后）；改动前状态未单独快照，最接近的是 `main.js.backup-nogradient-20261209`
- 验证：`node --check` 通过；用无头 Edge 跑回归页（常规表、嵌套表、含图表、8 列宽表、200 行高表、空表），全部按预期转图或降级，宿主页面深色未限定样式未泄漏进图片

### 3. 插件 ID 改名，彻底断开官方更新

- 原因：插件 id `enhanced-publisher` 与官方社区插件（chararch）同名，且登记在 `.obsidian/community-plugins.json` 里，Obsidian 会把它当社区插件；官方发布新版后插件列表会出现「更新」按钮，一点就覆盖 `main.js` / `manifest.json` / `styles.css`，上面两条补丁全部丢失
- 改法：
  - 文件夹 `.obsidian/plugins/enhanced-publisher` → `.obsidian/plugins/enhanced-publisher-nikola`
  - `manifest.json` 的 `id` → `enhanced-publisher-nikola`（文件夹名必须与 id 一致：X 整篇导入的中转模块按 `plugin.manifest.id` 拼路径找 `x-articles-bridge.cjs`）
  - `.obsidian/community-plugins.json` 中对应条目同步改名
  - `main.js` 未改动，Git blob 仍是 `8cdf2913415f9368e28577e6914841431aebfc0f`，与 GitHub 一致
- 不受影响：`workspace.json` 里的 `enhanced-publisher-html-preview` 是预览视图类型，不是插件 id；`hotkeys.json` 未绑定本插件命令；`data.json`（含公众号凭证）随文件夹一起移动，未上传
- 效果：Obsidian 不再匹配社区仓库，插件列表不会再出现「更新」按钮；需重启 Obsidian 生效（改动时 Obsidian 未运行）
- 代价：以后要装回官方版需手动下载安装；本仓库同步把插件目录改名为 `enhanced-publisher-nikola`，README 安装路径一并更新

### 4. 青黛（Lapis）主题 H3 标题显式加粗

- 位置：`getLapisCSS()` 中 `.wechat-content h3`
- 原因：H2 是 `#4870ac` 蓝底白字的色块，H3 只声明了 `font-size: 18px` 和继承的蓝色文字，没有任何 `font-weight`；导出时 juice 只内联已声明的属性，粘贴到公众号后台后标题字重被重置为常规，H3 只剩一个偏浅的蓝色，和 16px 正文拉不开层级
- 改法：`.wechat-content h3 { font-size: 18px; font-weight: bold; }`（H4–H6 仍保持 `font-weight: normal`，未动）
- 影响范围：预览与「复制正文」共用同一份 `getWechatCSS()`，两条路径同时生效；其余主题不受影响
- 备份：`main.js.backup-h3bold-20261210`（改动前）
- 验证：`node --check` 通过；内联后 h3 元素带 `font-weight: bold`
- 需重启 Obsidian 生效（`main.js` 只在启动时加载）

### 5. 图注 / 表注统一成 13px 灰色小字

- 位置：新增 `getWechatCaptionCSS()`（样式）与 `applyWechatCaptions()`（识别），在 `getThemeCSS()` 末尾追加，`applyWechatStyle()` 里于 `wrapAppendix()` 之后调用
- 原因：主题里没有 `figcaption` / `caption` 样式，图片 alt 也不会输出，图注、表注实际都是普通段落，和正文一样是 16px `#40464f`，跟正文拉不开
- 识别规则（命中任一即标记为 `.wechat-caption`）：
  - 图片 alt 是有意义的描述（排除「图片」「图像」「截图」「图」等占位词、含 `|` 尺寸参数的、超过 80 字的），自动在图片后生成一行图注
  - 图片下方、表格上方或下方紧邻的独立段落，以「图 1」「表 2」「注：」「说明：」「数据来源：」「资料来源：」「图片来源：」「来源：」「（注：…）」开头
  - 图片 / 表格后面紧跟的整段斜体（`*实测截图*`），且不超过 60 字
  - 表格单元格内、代码块内的图片不参与
- 样式：`font-size: 13px; color: #8a8f99; text-align: center; margin: 6px 0 14px`；图注里的 `strong` / `em` 强制继承颜色、去底纹、不加粗，避免主题的加粗高亮漏进来
- 影响范围：所有主题共用（青黛、Pie、Kami 等都生效）；预览与「复制正文」共用同一条渲染链路，两处同时生效
- 备份：`main.js.backup-h3bold-20261210` 是本次改动前的状态（含第 4 条 H3 加粗）
- 验证：`node --check` 通过；判定正则用 Node 跑了 9 条样例（图注 / 表注 / 数据来源 / 正文误伤）全部符合预期；用真主题 CSS 渲染对比图确认字号灰度
- 想关掉：删掉 `applyWechatStyle()` 里的 `this.applyWechatCaptions(...)` 那行调用即可，样式留着不影响

### 6. 复制到 X Articles 时多行引用不再被拆成多段

- 位置：`normalizeXArticleMarkup()` 末尾新增 blockquote 合并逻辑
- 原因：X 的编辑器没有真正的引用块，一个 `blockquote` 里只要有多个 `<p>`（引用中间空行分段）或裸换行，粘过去就被拆成几段独立段落，引用散掉；插件原来把引用原样交给 X
- 改法：
  - 把引用块内部的多个 `<p>` / `<div>` / 文本节点合并成**单个段落**，行与行之间用 `<br>` 连接
  - 文本节点里的裸 `\n` 一并转成 `<br>`，避免被 HTML 折叠成空格
  - 连续空行折叠成一个 `<br>`，首尾多余 `<br>` 去掉
  - 合并前只对「纯文本引用」生效：引用里含 `ul/ol/img/pre/blockquote/table` 的直接跳过，不动结构
  - 代码块本来就先被转成「逐行一个 `<p>` 的引用块」（X 没有 pre），现在同样合并成一整块，代码不会被拆段
- 影响范围：只影响 X Articles 链路（`prepareXArticle`），微信和 HTML 预览的引用样式不变（微信本身支持 blockquote）
- 备份：`main.js.backup-h3bold-20261210` 仍是本轮所有改动前的初始状态
- 验证：`node --check` 通过；用无头 Edge 跑 `normalizeXArticleMarkup()`，6 个用例结果符合预期（空行分段引用合并成一段、软换行保持一段、行内加粗链接保留、含列表的引用不合并、代码块合并成一块、普通段落不动）

### 已知限制

- X 单篇最多 25 张图片，一个表格算一张，表格多的长文会顶到上限
- 表格转成图片后内部链接不可点击，关键链接应移到表格外
- 表格图在「复制正文」路径下同样可能被 X 忽略，需要在弹窗里逐张复制后 Ctrl+V
