# UI 组件索引库 — 给编码 AI 的调用规则

你（Codex / Claude Code / Cursor 等编码 AI）正在读一个 UI 组件索引库。
目的：做 React 界面时**先查索引选现成组件，不要从零手搓**；
交付的界面要达到参考视频的质感，不要 AI 味。

## 先读什么（按顺序）

1. `llms.txt` — 一页入口：文件清单 + 使用规则摘要。
2. `README.md` — 主索引：场景选型表 → 每个组件的
   「效果长什么样 / 安装命令 / 最小调用代码 / 关键 API / 坑」；
   后半是 10 个去 AI 味设计 skill 的用途与安装命令。
3. `components.json` — 结构化版，程序化选型时读：
   `components[]`（11 个组件）、`design_skills[]`（10 个）、
   `sources[]`（参考帖子来源）。
4. `reference/ANALYSIS.md` — 设计语言规格（颜色/圆角/阴影/字体/
   胶囊控件/动效时长）和两组效果的逐卡描述。写样式前必读。

## 怎么选组件（效果 → 组件）

| 想要的效果 | 用这个 | 不要自己写 |
|---|---|---|
| 消息弹窗/toast 堆叠 | sonner | 定时器+动画队列 |
| ⌘K 搜索/命令面板 | cmdk | 键盘导航+过滤 |
| 验证码格子输入 | input-otp | 多 input 焦点跳转 |
| 数字逐位滚动 | @number-flow/react | 手写 digit 动画 |
| 轮播图滑动吸附 | embla-carousel-react | scroll-snap 魔改 |
| 拖拽排序 | @dnd-kit/core+sortable | HTML5 drag 事件 |
| 日历/日期区间 | @daypicker/react | 手写月历 |
| 文件拖拽上传区 | react-dropzone | dragenter 计数 |
| 表格排序/筛选/分页 | @tanstack/react-table | 手写 sort 状态 |
| tooltip/popover 定位 | @floating-ui/react | getBoundingClientRect |
| 地图/路线/标记 | mapcn（shadcn 式源码） | 裸 maplibre 封装 |

每个组件的安装命令和最小调用代码在 README.md 对应小节，照抄改参数。

## 怎么选设计 skill（做界面前装一个）

| 场景 | skill | 安装 |
|---|---|---|
| 落地页/营销页 | Leonxlnx/taste-skill | `npx skills add Leonxlnx/taste-skill --skill design-taste-frontend` |
| 仪表盘/后台 | LeoStehlik/no-slop-ui | `npx skills add LeoStehlik/no-slop-ui` |
| 品牌页 | Nutlope/hallmark | `npx skills add nutlope/hallmark -g` |
| 动效打磨 | emilkowalski/skills | `npx skills@latest add emilkowalski/skills` |
| 通用审查/自查 | pbakaus/impeccable | `npx impeccable install`，交付前 `npx impeccable detect src/` |
| UX 规则 | ui-ux-pro-max | `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill` |
| 布局结构 | design-anti-slop | `npx skills add prathameshagrawal/design-anti-slop` |
| Agent 界面组件 | flohoeller/affectui | `npx shadcn@latest add @affectui/<name>` |
| 官方 skill 集 | anthropics/skills | `/plugin install example-skills@anthropic-agent-skills` |
| 调研+情绪板+tokens | no-slop-design | `npx skills add agshinrajabov/no-slop-design` |

## 质感规则（违反任何一条都会变 low）

- 画布近白浅灰（#f1f5f4~#f8f8f8），卡片纯白、大圆角（16–28px）、
  几乎无边框，阴影极柔（0 8px 30px rgba(0,0,0,.06) 量级）。
- 颜色克制：单一蓝主色（#1f7aff 系），绿只给开关开/成功，
  红只给角标/危险，彩色只进小图标圆底和真实照片。
- 一切控件胶囊化：按钮、搜索框、步进器、开关（iOS 绿）、分段控件。
- 字体系统无衬线，标题 600–700 紧字距，次要文字中灰，
  数字 tabular，价格大号粗体。
- 动效 200–350ms 弹性缓动；状态变化都要有过渡，不许跳变。
- 风景/产品图用真实照片大圆角裁切，标题白字压左下带底部渐变；
  不要用平涂渐变色块冒充照片，不要用 emoji 当图标（用 SVG 线性图标）。
- headless 库（cmdk/TanStack Table/floating-ui/dnd-kit）只给行为，
  样式按上面规则自己写，不要套默认浏览器控件外观。

## 版本坑（已核实，2026-12-25）

- react-day-picker v10 新包名 `@daypicker/react`，
  样式 `@daypicker/react/style.css`，不要用 v8 的 dist/style.css。
- embla-carousel v9 方法改名 `goToPrev/goToNext`（v8 是
  `scrollPrev/scrollNext`），装完先看大版本号。
- mapcn 不是 npm 包：`npx shadcn@latest add @mapcn/map`，
  坐标顺序 [经度, 纬度]，父容器必须有明确高度。
- Next.js App Router：交互组件加 `'use client'`；
  sonner 的 `<Toaster />` 可放服务端 layout。
- shadcn/ui 项目优先用其封装：sonner、command、input-otp、calendar。

## 效果参考

展示面板（效果长什么样）与参考来源卡片在 Muse Space
「UI 组件索引库」；逐卡效果描述见 `reference/ANALYSIS.md`
第三节（旅行预订拼贴）和第四节（iOS Liquid Glass 拼贴）。

## 自定义模块：足迹地图模块（朝夕定版，2026-12-28 收录）
场景：中国省市两级足迹点亮、全屏大屏、情侣/旅行打卡。不要从零做地图，
直接复用定版：参考实现 `../chaoxi-cycle-footprint/demo-v3.html`（足迹页），
接入规格 `../chaoxi-cycle-footprint/INTEGRATION.md`。
要点：452 市级边界全国直接可见（不下钻）、四色状态、省份进度比例、
缩放/平移/双击放大/搜索定位、左右玻璃面板各自独立收起、省份标签区
内部滚动、回忆卡、全屏；五版主题 CSS 变量切换，默认「海报·初春」
（旅行海报骨架+初春清新：晴空蓝奶油白渐变、嫩芽绿陆地、嫩草绿/
樱花粉/杏桃粉/晴空蓝、线描新芽）；省名淡化、点亮微光；无南海诸岛
放大框但九段线完整；拖拽禁用文本选中。边界数据阿里 DataV 下载本地托管。

## 日期选择 date-picker / 时间选择 time-picker（2026-12-28 收录）
- date-picker：触发器点开月历浮层，切月、单日/范围、今天/明天/下周一快捷、
  区间高亮回填。实现 = @daypicker/react（v10 新包名）+ @floating-ui/react 浮层，
  mode single/range、selected/onSelect、disabled、中文 locale。
- time-picker：触发器点开时/分双列滚轮（居中高亮、上下渐隐）+ 步进器微调 +
  现在/09:00/18:30 快捷，24 小时制；value/onChange、minuteStep、min/max。
  移动端优先原生 input type=time 兜底。
两者的真交互展示在组件库 Space「输入与选择」组，服务器版 https://113.45.43.119/ui/
