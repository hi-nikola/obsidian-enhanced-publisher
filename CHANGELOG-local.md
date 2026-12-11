# Enhanced Publisher 本地改动记录

本文件记录在官方插件 `main.js` 上做的本地补丁，便于升级覆盖后重新打补丁。升级插件会覆盖 `main.js`，届时按下面条目重做即可。

> 2026-12-10 起插件 ID 已改为 `enhanced-publisher-nikola`，Obsidian 不再把它当作社区插件，插件列表不会再出现「更新」按钮（见第 3 条）。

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
