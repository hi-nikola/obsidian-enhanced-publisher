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

### 已知限制

- X 单篇最多 25 张图片，一个表格算一张，表格多的长文会顶到上限
- 表格转成图片后内部链接不可点击，关键链接应移到表格外
- 表格图在「复制正文」路径下同样可能被 X 忽略，需要在弹窗里逐张复制后 Ctrl+V
