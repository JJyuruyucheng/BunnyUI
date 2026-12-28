# 原视频逐帧分析与复刻规格（2026-12-25 扒原视频分析）

原视频文件：`reference/awe0.mp4`（1920×1296, 60fps, 38s, 13MB）、
`reference/maxinspo.mp4`（1064×718, 30fps, 35.7s, 3.4MB）。
抽帧：`reference/frames-awe0/f01–f19.jpg`、`reference/frames-max/f01–f18.jpg`（每 2 秒一帧），
拼图 `sheet-awe0.jpg` / `sheet-max.jpg`。复刻时逐卡对照这些帧。

## 一、两篇帖子

### 帖子 1：@awe0_io（阿零）2026-12-24
「别再让 AI 从零手搓组件了」10 个 React 组件仓库（sonner/cmdk/input-otp/
number-flow/embla-carousel/dnd-kit/react-day-picker/react-dropzone/TanStack Table/
floating-ui）+ 评论区补充 mapcn。链接 https://x.com/awe0_io/status/2135953856253284813
视频：旅行预订主题组件拼贴画布，镜头平移缩放+光标演示。

### 帖子 2：@maxinspo
「Stop AI slop with these」10 个去 AI 味设计 skill/组件库：
1. flohoeller/affectui（Components）React 组件库，单文件 tsx 自带样式，
   `npx shadcn@latest add @affectui/<name>` 或 https://www.affectui.com/r/<name>.json
2. prathameshagrawal/design-anti-slop（Layout structure）Claude skill，skills/ 目录
3. pbakaus/impeccable（Self review）`npx impeccable install`，`npx impeccable detect src/`
4. nextlevelbuilder/ui-ux-pro-max-skill（UX rules）
   `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill` 或
   `gh skill install nextlevelbuilder/ui-ux-pro-max-skill .claude/skills/ui-ux-pro-max`
5. Leonxlnx/taste-skill（Landing pages）
   `npx skills add Leonxlnx/taste-skill --skill design-taste-frontend`
6. LeoStehlik/no-slop-ui（Dashboards）SKILL.md 型 skill，查埋藏操作/难扫表格
7. anthropics/skills（Official）`/plugin install example-skills@anthropic-agent-skills`
8. agshinrajabov/no-slop-design 设计 skill：调研+情绪板+design tokens+平台规则
链接 https://x.com/maxinspo/status/2136057735317733417
视频：iOS Liquid Glass 风组件拼贴（英文 UI），镜头平移缩放+光标演示。

## 二、共同设计语言（为什么看起来高级，复刻必须照做）

1. **画布**：近白浅灰底（实测 #f1f5f4 ~ #f8f8f8），无渐变无纹理，卡片浮在上面。
2. **卡片**：纯白 #fff，圆角大（小卡 ~16px、大卡 ~24–28px 按比例），
   几乎无边框，阴影极柔极淡（大范围低透明度，如 0 8px 30px rgba(0,0,0,.06)），
   靠阴影和留白分层，不靠描边。
3. **字体**：系统无衬线（SF/Inter 感），标题 600–700 紧字距，正文 400–500，
   次要文字中灰 #8a8f98，弱文字 #b6bcc4；数字 tabular、价格大号粗体。
4. **颜色克制**：主色单一蓝 #1f7aff 系（按钮/选中/区间端点），区间浅蓝 #e3efff，
   绿色只给开关开/成功/「比上周低」浅绿胶囊，红色只给角标/退票/静音，
   彩色只出现在小图标圆底（橙/青/紫/粉）和真实照片里。
5. **控件形态**：一切胶囊化——按钮全圆角或大圆角、步进器是白色胶囊条内嵌
   浅灰方圆按钮、开关 iOS 式绿色、搜索框白色胶囊+⌘K 键帽、分页数字小圆点高亮、
   分段控件浅灰底+白色滑块。
6. **照片**：真实风景照片（雪山/海岛/沙漠/海浪/三角梅）大圆角裁切，
   标题白字压左下带底部渐变；这是质感的一半，CSS 渐变替代会立刻变 low，
   复刻要用精细 SVG 插画或多层渐变+噪点尽量逼近照片感。
7. **微动效**：所有状态变化 200–350ms 弹性缓动；数字逐位滚动带上下遮罩；
   拖拽条目浮起放大+深阴影；tooltip 黑色小胶囊淡入上浮；
   toast/灵动岛展开是形变动画（宽高+圆角一起变）。
8. **标注层**（视频特有）：镜头推近某组件时，卡片四角出现蓝色直角括号，
   上方浮白色小胶囊标签「● 数字滚动 number-flow」（蓝点+中文+英文名）。
   复刻展示页时把这个做成卡片的组件名标签样式，hover/聚焦时出现四角括号。
9. **光标**：黑色箭头光标带白边，在画面里移动点击——展示页不需要光标
   （用户自己的鼠标就是），但 hover 态要做到视频里光标悬停时的样子。

## 三、帖子 1 逐卡规格（效果展示页照此排拼贴）

拼贴布局（f01 全景）：左列窄卡（验证码/分段+开关/预算滑杆/天气/汇率/菜单），
中列宽卡（搜索+雪山轮播/第2天行程/地图），右列（日历+价格/选座/海岛缩略图组）。
卡片大小不一、错落但边缘对齐，间距 ~16–20px。

- 验证码：6 格白底圆角 ~12，数字大号居中，当前格蓝边框+光标，下方小灰字
  「短信验证码已发送」，已填 7 2 8。
- 分段控件：往返/单程/多程，浅灰胶囊底，选中白色滑块+深色字+轻阴影。
- 只看直飞开关行：白卡，飞机图标+文字，绿色 iOS 开关，旁铃铛白圆按钮红角标 3。
- 预算滑杆：标签「预算」右「¥6,600」，轨道浅灰、填充蓝、白色圆钮带阴影。
- 天气卡：太阳云图标橙，9° 大号，「东京 · 多云」小灰，下排周四11°/周五8°/
  周六3°/周日7° 各带小天气图标。
- 汇率卡：人民币 500 ⇄ 日元 10,000，两侧标签小灰、数字粗体，中间双向箭头蓝。
- 菜单卡：改签/分享行程/加到日历/退票（红），行图标+文字，细分隔。
- 预订号卡：预订号 K7Q2MX + 复制图标。
- 搜索+轮播：白色胶囊搜索框「想去哪儿」⌘K 键帽；下方雪山照片卡圆角 ~20，
  左下「雪山 6天5晚」，左右白色小圆箭头，下方圆点指示（当前拉长）。
  轮播三张：雪山 6天5晚 / 海岛 5天4晚 / 沙漠（搜索输入「沙漠」过滤）。
- 日历+价格：日历白卡圆角 ~24，标题「2026 年 12 月」粗体，右上 < > 浅灰
  方圆按钮，星期一~日小灰，日期居中，19 与 26 深蓝圆白字、中间浅蓝带，
  23 蓝字（今天）。右侧价格卡：小灰「往返总价」，¥4,964 大粗，
  浅绿胶囊「↘ 比上周低」，右「7 晚」；下方步进胶囊（人图标 − 2 +），
  蓝色大按钮「锁定价格」圆角 ~14。切到 2027年1月：2–12 区间，¥9,120，
  10 晚，3 人，点按钮变加载转圈。
- 第2天行程：标题「第 2 天」右「4 个安排」小灰；行：时间等宽灰字、
  彩色图标圆角方（橙早餐/青骑车/紫美术馆/粉日出）、名称粗体+小灰副行
  （走路 6 分钟/租车点在码头/地铁 3 站/缆车 5:40 首班）、右拖拽点阵。
  拖起行白卡浮起阴影，松手重排（山顶看日出拖到第一行，时间列不变）。
- 选座：行标 F E D C B A 在左，列号 11–18 在下，座位浅灰圆角方，
  已选蓝底白勾，不可选更浅灰，悬停座位蓝边框+黑胶囊 tooltip
  「13C 过道 ¥30」/「13B 中间 免费」/「12D 过道 ¥30」；
  底部小灰「已选座位/选座费」+ 粗体「16E ¥0」，右蓝按钮「就坐这里」。
- 地图卡：浅色地图（米白底+白色路网+浅蓝水域），蓝色路线折线，
  起点蓝点、终点红圈白芯。
- 航班表+验证码+上传（f04/f05）：表格白卡，表头小灰（航班/起飞/时长/价格↓），
  行：彩色小圆图标+QT 902、13:30、2h 45m、¥2,060（LK 207 ¥1,680/
  LK 211 ¥1,420/NV 318 ¥1,240），行间极细分隔；
  上传卡：虚线浅灰边框大圆角，上传图标蓝，「把护照照片拖进来」粗体，
  小灰「JPG 或 PNG · 10MB 以内」，文件条「护照首页.jpg」+蓝色进度条+百分比。
- 手机（sonner）：iPhone 黑边框大圆角，紫红日落壁纸，锁屏「12月23日 星期三」
  +大号 18:42；灵动岛展开黑色胶囊「开始登机」+航班信息；
  通知卡白色毛玻璃圆角 ~20 三条堆叠（离港提醒/行李已装机 1件18公斤/
  登机口 B7）；底部深色毛玻璃卡「LK 207 PVG → HND，B12 · 15A · 19:20」。

## 四、帖子 2 逐卡规格（新增进展示页的第二组效果）

英文 iOS Liquid Glass 风，同一套画布/卡片语言，新增效果：
- 按钮组：Get started →（白胶囊）+ Publish（蓝胶囊），点 Publish 变加载星芒。
- 步进器 − 3 +（白胶囊），铃铛白圆红角标 3→4，绿色开关拨动。
- 分页：< 1 2 3 4 5 6 >，当前页浅蓝圆底蓝字。
- iPhone 深色小组件：黑底，Lisbon 21° Mostly sunny / Tuesday 22
  Design review 10:30 to 11:00 两张深灰圆角卡，下排图标宫格（邮件/地图/相机/照片…）。
- 灵动岛音乐：展开黑胶囊，雪山封面小图，Above the Clouds / Northline，
  右蓝色波形，进度 1:14—3:42，上一首/暂停/下一首白图标；
  灵动岛计时：彩虹描边黑胶囊「Set a timer for」。
- Silent / Focus 胶囊：白胶囊左红铃/紫月亮圆图标，「Silent Ringer off」/
  「Focus Do Not Disturb」，从手机侧滑出。
- 邮箱输入：白胶囊输入框 label Email、值 hi@lumen.app，聚焦蓝边框；
  下方三角梅照片卡圆角 ~20，右下小圆按钮，底部圆点。
- 日历小卡 December 2026，22 蓝圆。
- Share project 卡：Invite people…，邮箱输入，成员行 Nadia Rahman/Arlo Okafor
  头像+权限下拉。
- 问答卡：How do the springs feel? / Can I theme the glass? /
  Does it reduce motion? 手风琴行。
- 头像组：彩色头像叠排 +2，Remember me 勾选。
- 底部玻璃标签栏（压在海浪照片上）：毛玻璃胶囊 Home/Saved（蓝心选中白底）/
  Trips/Alerts，旁独立毛玻璃圆搜索按钮；点搜索展开成搜索胶囊「sunset waves」。

## 五、复刻验收标准

- 展示页打开第一眼：浅灰画布+白卡拼贴+真实照片感风景卡+克制蓝，
  与 sheet-awe0.jpg 第一帧同气质；第二组与 sheet-max.jpg 同气质。
- 每张卡对照对应帧：文字、数字、颜色、圆角、间距、图标形态一致；
  不许出现默认浏览器控件、粗边框、生硬色块、emoji 图标（用 SVG 线性图标）。
- 交互动效与视频一致：数字滚动、拖拽浮起、tooltip、toast 堆叠、
  灵动岛形变、开关/分段滑块、轮播吸附、表格排序重排。
