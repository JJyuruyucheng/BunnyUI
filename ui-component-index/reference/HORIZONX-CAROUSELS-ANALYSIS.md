# HorizonX 四轮播复刻规格（2026-12-30 分析）

来源：horizonx.so 工具页（Premium 组件，编辑器内可调参、导出 HTML/Svelte/React）。
- https://horizonx.so/tools/tunnel-fold-slider
- https://horizonx.so/tools/spiral-flux
- https://horizonx.so/tools/twist-band
- https://horizonx.so/tools/orbit-deck

## 证据等级（重要，先读）

- 四页均为 canvas/WebGL 编辑器，文本抓取只能拿到标题/描述/目录；本子代理无 live browser，
  **未取得原站截图/录帧**，`reference/horizonx/` 目录已建但为空。构建前建议父代理用 live browser
  对四页各截静止/拖动中/切换中三态，与本规格对照校准。
- Tunnel / Spiral 的参数表来自搜索引擎索引到的带 `?c=` 配置编码 URL 解码（站点自己的分享配置，
  即真实默认参数，含背景色、图片清单、全部数值）；Twist / Orbit 无索引配置，参数为按描述与
  同站同类组件（Reel Flux 配置）推定的实现参数，标注「推定」。
- 版权：只借鉴效果与参数思路，实现全部自写；演示图不用原站图片。
- 共同画布：浅灰 `#ececec`、墨色 `#161616`，编辑感排版小标签（四角 mono 小字）是该站签名，
  复刻时保留四角标签营造同款气质。导出为付费功能，页面无免费源码可抄。

## 共用素材路线

四效果共用一组图即可：8–10 张竖版编辑感图片（aspect 见各章），内嵌压缩 data URI
（每张 ≤60KB、长边 640px）或 SVG 渐变几何生成图。推荐内嵌真实感照片/插画混合
（人像剪影、建筑、静物、抽象色块），与原站 editorial 选图气质一致；单文件安全。
四卡共用同一组图、各自取不同子集与裁切（object-position 错开），避免四份素材。

---

## 1. Tunnel Fold Slider — 隧道折叠轮播 `tunnel-fold-slider`

一句话：站在隧道内看卡片流——卡片从远处隧道深处长大、转向镜头，离开画面时被拉成带光谱色边的条纹（smear+fringe），WebGL/three.js 绘制。

### 已核实参数（?c= 配置解码，真实默认）
| 参数 | 默认 | 说明 |
|---|---|---|
| viewport | 1320×800 | 编辑器画布 |
| background | `#ececec` | |
| images | 28 张 | 竖版编辑图（人像/静物/建筑/抽象） |
| gap | 1.06 | 卡间距倍率 |
| playback | playing | 默认自动播放 |
| speed | 1 | 播放速度 |
| draggable | true | 可拖拽 |
| wheel | horizontal | 横向滚轮驱动 |
| fold | 1 | 折叠强度 |
| flare | 1 | 边缘光晕 |
| fringe | 1 | 光谱色边强度 |
| haze | 1 | 雾化（远处卡片蒙雾） |
| labels | Light / Wave / Space / Future | 四角标签，showLabels=true |

### 视觉与位姿公式（自写实现规格）
- 模型：卡片沿一条向画面深处延伸的「隧道」轨道排布，参数 t = (i - progress) 为卡片相对
  镜头的纵深位置（t<0 已离开、t≈0 在镜头前、t>0 在隧道深处）。
- 透视：scale = f/(f+t·gap·K)，t 越大卡越小、越向中心收缩（隧道消失点在画面中心偏上）；
  x 偏移随 t 增大向中心聚拢，y 略上移，营造纵深。
- 转向：rotateY 随 t 从深处的大角度（卡面斜对镜头）渐变到 t≈0 时正对镜头，再在离开段
  反向折叠（fold：卡面像被折起，rotateY 加速 + scaleX 压缩）。
- 离开段（t<0）：卡片放大冲向镜头并横向拉伸成条纹——smear（沿运动方向拉长+模糊）、
  fringe（RGB 三通道错位光谱边）、flare（亮度光晕）三者随 |t| 增强，透明度衰减至 0。
- 远处段：haze 雾化——向背景色 `#ececec` 混合、对比度下降，越远越淡。
- 循环：progress 无限递增，卡片 t 超出范围后 wrap 回隧道深处，无限循环无边界。
- 交互：自动播放匀速推进；拖拽横向 scrub progress（带惯性）；横向滚轮推进；
  速度随拖拽速度产生额外 smear/fringe（速度感）。
- 实现路线：展示卡内建议 Canvas 2D 自写（逐卡仿射+条纹绘制）或 CSS 3D transform +
  filter 模拟 fringe（drop-shadow 双色错位）；WebGL shader 最接近但单文件成本高，
  优先 Canvas 2D：离开段把图片沿 x 切片拉伸绘制即可得到条纹感。

### 自动演示脚本
进视口自动播放推进（原站默认 playing）；演示中模拟一次拖拽加速（smear 增强）再回匀速；
碰过即停交手动、离屏暂停、reduced-motion 静止展示一帧。

难度：高（四者最难）。风险：离开段条纹质感（smear/fringe/haze 三叠）是签名，
做不到位会显得只是普通缩放轮播；需逐帧对照原站截图调。

---

## 2. Spiral Flux — 螺旋流光轮播 `spiral-flux`

一句话：照片绕一根竖直螺旋轴盘旋——每圈近半圈是前排、远半圈是后排，从外侧看一座转动的照片螺旋塔；到边缘时照片 flare 亮起、拉成条纹并带彩色描边。

### 已核实参数（?c= 配置解码，真实默认）
| 参数 | 默认 | 说明 |
|---|---|---|
| viewport | 1280×800 | |
| background / ink | `#ececec` / `#161616` | |
| images | 10 张 | 与 Reel Flux 共用图组 |
| cardArc | 47 | 每卡占圆弧角度（度） |
| aspect | 1.667 | 卡宽高比（横版 5:3） |
| gap | 2.5 | |
| size | 100 | 卡尺寸基准 |
| turnSpacing | 3.6 | 每圈竖直间距 |
| depth | 4.7 | 螺旋半径/纵深 |
| tilt | 0.3 | 整体倾斜 |
| backFade | 0.3 | 背面卡片淡化程度 |
| wave / frequency | 1 / 1 | 波浪起伏 |
| smoothing | 9 | 运动平滑（惯性阻尼） |
| sensitivity | 1 | 拖拽灵敏度 |
| autoplay | 30 | 自动旋转速度 |
| wheel | both | 横竖滚轮都驱动 |
| draggable | true | |
| flare / edgeZone | 1 / 26 | 边缘光晕强度/触发区宽 |
| smear / fringe | 0.8 / 0.7 | 条纹/光谱边 |
| labels | Spiral Flux ® / Archive — Nº 08 / 35.6762° N 139.6503° E / Motion Study / SS 2026 | 四角标签（showChrome=false 为嵌入态） |

### 位姿公式（自写实现规格）
- 螺旋参数方程：第 i 张卡角度 θi = i·cardArc + rotation（rotation 随时间/拖拽变化）；
  x = sin(θ)·R，z = cos(θ)·R（R∝depth），y = (i·turnSpacing/cardArc·360) 线性随 i 上升
  并随 rotation 同步平移，形成连续螺旋；整体再 tilt 倾斜。
- 朝向：rotateY = θ（卡面切线朝外）；透视 scale = f/(f-z)；z<0 的远半圈为后排，
  按 backFade 降低不透明度/饱和度，且被前排遮挡（z-index 按 z 排序）。
- wave：y 叠加 sin(θ·frequency)·wave 的起伏，螺旋带呼吸感。
- 边缘效应：|x| 进入 edgeZone（画面左右边缘区）时 flare 亮度提升、smear 横向拉伸、
  fringe 彩色描边（色相随卡片主色），离开边缘衰减——「at its edges they flare, streak
  and pick up a colour rim」是签名细节。
- 循环：rotation 无限，卡片 y 超出上下界 wrap 到另一端，图片循环复用（10 张循环）。
- 交互：autoplay 匀速转；拖拽横向旋转（sensitivity 缩放、smoothing 惯性阻尼趋近目标角）；
  滚轮双向驱动；松手惯性滑行后回 autoplay。
- 实现路线：CSS 3D（perspective + 每卡 transform: translate3d/rotateY）足够，
  边缘 flare/fringe 用 filter: brightness + 双色 drop-shadow 按 |x| 插值；
  或 Canvas 2D 逐卡绘制。CSS 3D 更易与组件库现有卡片体系融合。

### 自动演示脚本
默认 autoplay 转动即演示；中途模拟拖拽甩动加速一圈（边缘 flare/smear 明显）再回匀速；
碰过即停、离屏暂停、reduced-motion 静止。

难度：中高。风险：前后排遮挡与 backFade 层次、边缘三效应叠加的克制程度；
cardArc 47° 意味着每圈约 7.7 张，10 张图约 1.3 圈可见结构，照此排布勿改密度。

---

## 3. Twist Band — 扭转缎带轮播 `twist-band`

一句话：一圈图片卡像缎带环一样旋转——带面上下波浪起伏、卡片在波峰处侧倾（banking），每张卡都沿圆柱面弯曲，Canvas 2D 绘制。

### 已核实信息
- 描述原文：「A ring of picture cards that spins like a ribbon: the band waves up and down,
  banks into each crest and curves every card around the cylinder.」
- 实现：Canvas 2D（页面描述明示）。无索引配置，参数推定如下。

### 位姿公式（自写实现规格，参数推定）
- 圆环：N 张卡（推定 12–16）均布圆周，θi = i·2π/N + rotation；
  x = sin(θ)·R，z = cos(θ)·R，透视 scale = f/(f-z)，后半圈卡更小更淡并被前排遮挡。
- 波浪：y = sin(θ·k + phase)·A（k 推定 2，即一圈两个波峰），带面整体起伏；
  phase 随 rotation 同步，波峰相对卡片移动。
- 侧倾 banking：卡片 rotateZ（或等效倾斜）∝ dy/dθ 即波浪斜率，在波峰/波谷处倾角最大，
  像缎带扭转；同时 rotateY = θ 使卡面沿圆柱切线。
- 卡面弯曲：每张卡沿圆柱面弯——Canvas 2D 实现为把图片竖切成多条（16–32 条），
  每条按其在圆柱上的角度做 x 压缩与 y 偏移逐条绘制，得到曲面感；这是本效果签名，
  平面卡 rotateY 替代会明显降级。
- 交互（推定与同站一致）：拖拽旋转带惯性、滚轮驱动、自动慢转；速度快时波浪幅度/侧倾
  略增（速度感）。
- 循环：圆环天然无限循环。
- 参数表（推定，构建时做成可调）：cards 14、radius 320、cardW/H 竖版约 3:4、
  waveAmp 28、waveK 2、bank 0.35、autoplay 慢速、draggable/wheel true。
- 背景推定同站浅灰 `#ececec` + 四角编辑标签。

### 自动演示脚本
自动慢转展示波浪+侧倾；模拟一次拖拽甩动加速；碰过即停、离屏暂停、reduced-motion 静止。

难度：中高。风险：逐条切片弯曲的性能与接缝（条数与绘制顺序）、banking 方向符号；
Canvas 2D 切片绘制需预渲染图片到离屏 canvas。

---

## 4. Orbit Deck — 轨道三卡轮播 `orbit-deck`

一句话：三卡弧形轨道——中央卡正对观众并放大，两侧卡向后倾斜进透视里，每步/拖拽/点圆点把下一张转到中央；其中一张是暖色渐变信息卡。

### 已核实信息
- 描述原文：「A three-card 3D carousel: the side cards lean back in perspective, the message
  card turns a warm gradient, and every step, drag or dot click brings the [next card to centre]」
- 交互明示：step（步进按钮）、drag（拖拽）、dot click（圆点指示器）。
- 可导出 HTML/Svelte/React（付费）。无索引配置，参数推定。

### 位姿公式（自写实现规格，参数推定）
- 连续偏移 d = i - progress（progress 可为小数，拖拽中连续变化）；
  x = d·spacing（spacing 约卡宽 0.72，侧卡被中央卡部分遮挡）；
  z = -|d|·depth；rotateY = -d·angle（angle 推定 32–42°，侧卡外侧向后倾）；
  scale 随 |d| 减小（中央 1、侧卡约 0.82）；opacity/亮度随 |d| 衰减；
  y 随 |d| 略下沉形成弧线（arc）。
- |d|>1.5 的卡淡出/隐藏；循环 wrap（d 按 N 取模到 [-N/2,N/2]）无限循环。
- 信息卡：牌组中一张为暖渐变（橙/琥珀）文字卡，转到中央时渐变「turns warm」——
  渐变角度/色温随 d 变化，中央最暖最亮。
- 物理：步进/圆点点击用弹簧缓动（约 550–700ms、轻微过冲）；拖拽跟手、松手按速度+
  位置吸附到最近整数（snap）；圆点指示器同步当前索引。
- 质感：大圆角卡、柔和大阴影（中央卡阴影最深）、侧卡轻微降饱和；
  背景推定浅灰 `#ececec` 或暖白，四角编辑标签可选。
- 参数表（推定）：cards 5–7（含 1 信息卡）、cardAspect 竖版约 3:4、angle 36°、
  spacing 0.72、depth 140、spring 刚度/阻尼、dots true、draggable true。
- 实现路线：纯 CSS 3D transform + JS 弹簧，四个里最易与组件库融合。

### 自动演示脚本
每约 2.2s 步进一步（圆点同步），演示一轮后模拟拖拽半步回弹吸附；
碰过即停、离屏暂停、reduced-motion 静止。

难度：低中。风险：侧卡倾角/间距/遮挡比例的「弧感」需对照原站截图微调；
信息卡暖渐变的具体色值未知，推定橙琥珀渐变。

---

## 入库建议

- 四个全部追加进「交互与动效」组（或新设「轮播」分组），id 用原名：
  tunnel-fold-slider / spiral-flux / twist-band / orbit-deck，中文名：
  隧道折叠轮播 / 螺旋流光轮播 / 扭转缎带轮播 / 轨道三卡轮播。
- 与现有照片轮播并存不覆盖；参考来源页新增 HorizonX 来源卡（四链接）。
- 构建顺序建议：Orbit Deck（易）→ Twist Band → Spiral Flux → Tunnel Fold（难），
  每张卡真交互+自动演示（碰过即停/离屏暂停/reduced-motion 不播）。
- 构建前父代理 live browser 截图四页三态校准：尤其 Tunnel 离开段条纹、Twist 波峰侧倾、
  Orbit 侧卡倾角与信息卡配色、Spiral 前后排层次。

## 浏览器实测校准（2026-12-30）
- 共同：舞台1280×800、背景#ECECEC中心略亮渐变；前三页同套编辑海报素材，卡基本无投影（Twist有地面软影）。
- Tunnel：28卡(10图循环)一屏16-18张，竖卡小圆角6-10px近无缝，中央最小最正、两侧变高变宽外翻、边缘拉伸竖条溢出；四角LIGHT/WAVE/SPACE/FUTURE；自动横流，拖拽惯性，滚轮横向；边缘水平条纹+色边+雾化。参数：spacing1.06、Door fold/Exit stretch/Colour fringe/Colour haze均1×、Speed1×。
- Spiral：10张横卡1.67:1近直角，斜螺旋左上到右下，中央最大最正、两端缩小倾斜弯成弧面薄片，大留白；角标SPIRAL FLUX®/ARCHIVE—Nº08/坐标小字/MOTION STUDY—2026；默认近静止极慢漂移，拖拽绕轴旋转惯性，边缘弯曲压缩成斜面+轻拖影。
- Twist：6图×2=12张方卡1:1圆角8%，波浪椭圆环带左低右高回落，曲面明暗缎面高光+地面软影；左下DRAG TO SPIN；缓慢自转，拖拽翻卷惯性，有上/下张按钮；Tilt约0.38。
- Orbit：3张竖卡圆角70px squircle，中央最大正、侧卡后退缩小后倾露大半；两照片卡+一信息卡(灰橙渐变#9f9697/#ff4600以14.45°/s旋转发光，文案Trade Forex/Around The Clock)；灰胶囊分页点3点当前白拉长；Autoplay2s、Intro入场、拖拽/点点切换约0.5s弹性。
- 用户硬约束(2026-12-30)：最少代码最好效果，服务器配置低，优先CSS 3D+少量JS，不拖大库；纯静态零后端，动画transform/opacity，离屏暂停；Codex调用方便：图片数组+少量参数+最小调用代码。

## 深度交互校准（2026-12-30 模拟悬浮/点击/拖拽/滚轮）
- 共性：只响应横向拖拽分量，竖直忽略；悬浮单卡无放大/高亮/标签；点击卡除Orbit外无功能。
- Tunnel：悬浮无视差不暂停；拖拽lerp滞后跟随（240px≈1张），松手吸附整数位，甩拖惯性约多滑1-2张平滑衰减无回弹；条纹重影随速度加长、静止收短，弯曲由位置决定；竖滚轮零响应、横滚轮推进；自动流0.7-1张/秒不停。
- Spiral：悬浮区内暂停自动播放，移出数秒内恢复；拖拽跟手紧（160px≈1张），吸附整张；卡是可弯曲薄片，侧面波浪竖条+彩色光边，速度越快弯曲越夸张，背面镜像压暗；竖/横滚轮都驱动（下/右=下一张）；参数Autoplay30px/s Momentum0.94 Settle9 Drag gain1.08 Wheel gain1.05。
- Twist：唯一Pointer tilt=0.5悬浮相机倾斜（左右侧倾、上下俯仰，中等幅度平滑）；自动旋转永不停（悬浮/松手/移出都不停，40px/s），拖拽临时改速衰减回匀速；wave flow0.35带面起伏，速度越快扭转越强；双层环后排压暗；滚轮双向驱动。
- Orbit：悬浮区内暂停自动换页；点侧卡居中、点中央无反应；拖拽近1:1跟随，松手吸附换1张（甩拖也只换1张，无多张惯性）；滚轮零响应；手动交互后自动换页长时间不恢复（观察13秒）；信息卡渐变14.45°/s持续旋转+毛玻璃感，侧卡后倾压暗。

---

## 5. Dial Carousel — 光圈表盘轮播 `dial-carousel`（2026-12-30 追加分析）

一句话：像镜头光圈环一样转动的轮播——卡片沿大表盘圆弧排布，拨动表盘逐档咔哒吸附，中央卡正对放大，刻度/光圈值随档位走。

### 证据等级
- 实测（文本抓取）：页面标题 Dial Carousel: Interactive Carousel；官方描述原文
  「A carousel built like the aperture ring of a lens. Try it free in your browser.」；
  属 Slider 类（39 个）。无索引到的 ?c= 分享配置，参数面板文本抓取不可见。
- 推定（按官方描述+同站同类组件规律，构建前须 live browser 截图校准）：
  下列排布/刻度/交互/参数均为推定，不得当原站实测值对外宣称。
  校准重点：表盘在画面中的位置与半径（下沉大圆只露上弧？整圆居中？）、
  卡片朝向（始终正立 vs 沿圆周切线旋转）、刻度样式与光圈数字、中央指针位置。

### 视觉规格（推定）
- 舞台同站：1280×800、背景 #ECECEC 中心略亮柔和渐变，大圆角画布。
- 表盘：一个大半径圆环（半径约舞台宽 0.55–0.75 倍），圆心下沉到舞台下方，
  只露顶部一段弧——像镜头光圈环的近景。环面深灰/近黑哑光，带细密防滑齿纹
  （repeating-conic-gradient 或 SVG 齿线），内圈刻度线+光圈值数字
  （1.4 / 2 / 2.8 / 4 / 5.6 / 8 / 11 / 16 循环），每档一刻度、档间小刻度。
- 卡片沿弧排布：中央卡最大最正（竖版约 3:4、大圆角），向两侧沿圆弧逐张
  下沉、缩小、顺切线旋转（rotate = 弧角），远端卡沉入表盘后/淡出；
  一屏约 5–7 张。卡基本无投影，靠遮挡与明暗分层（同站规律）。
- 中央指示：表盘顶部中央一条短指针线/小三角（橙或白），对齐当前档刻度；
  当前光圈值高亮，其余刻度灰。角标推定四角编辑小字（如 DIAL / APERTURE 类），
  构建时按截图校准，不要编造原文案上卡面大字。
- 质感签名：机械表盘的「档位感」——转动不是自由滑动，而是一档一档咔哒吸附，
  刻度与卡片同步走，中央卡落档时轻微回弹定住。

### 位姿公式（自写实现规格）
- 连续进度 p（档位为整数，拖拽中为小数）；卡 i 偏移 d = wrap(i - p, N)。
- 弧角 θ = d · step（step 推定 16–22°/档）；圆心 (cx, cy+R)，卡位
  x = cx + R·sinθ，y = cy + R·(1-cosθ)（两侧下沉），rotate = θ（沿切线，
  若截图显示卡始终正立则 rotate=0、二选一校准）；
  scale = 1 - 0.09·|d|（下限约 0.62），opacity/亮度随 |d| 衰减，|d|>3.2 淡出。
- 表盘环与刻度层随 p 同步旋转 rotate = -p·step（刻度带与卡同速，指针固定中央）；
  齿纹层同转。实现：一个大圆 div + conic 刻度背景，transform-origin 圆心，
  只写 transform，零逐帧重排。
- 档位物理：拖拽横向分量换算 Δp（约 140–180px/档，推定），跟手带轻 lerp；
  松手弹簧吸附最近整数档（约 450–600ms、轻微过冲如机械咔哒），
  甩拖按速度多走 1–3 档后吸附；滚轮每格一档（同站多为双向驱动，推定）；
  点侧卡转到中央（同 Orbit 规律，推定）；悬浮单卡无高亮（同站共性）。
- 自动：推定 autoplay 逐档步进（约 2–2.5s/档）或极慢漂移；悬浮暂停与否待校准。

### 参数表（推定，构建时做成可调）
| 参数 | 推定默认 | 说明 |
|---|---|---|
| count | 8 | 卡数（光圈档数感，图循环填充） |
| step | 19° | 每档弧角 |
| radius | 0.62×舞台宽 | 表盘半径，圆心下沉 |
| cardAspect | 3:4 | 竖卡 |
| dragPxPerStep | 160 | 拖拽每档像素 |
| snapMs | 520 | 吸附弹簧时长，轻过冲 |
| autoplayMs | 2400 | 自动逐档间隔 |
| ticks | true | 刻度+光圈值 |
| wheel | both | 滚轮驱动 |
| background | #ECECEC | 同站舞台 |

调用（Codex 友好）：`dialCarousel(el, { images, step:19, autoplay:2400 })`，
images 数组+options，其余默认；纯 CSS 3D/2D transform+少量 JS，
共用现有轮播拖拽/惯性/吸附引擎，只加表盘刻度层与弧位姿公式。

### 自动演示脚本
逐档步进 3 档（刻度同步、落档咔哒回弹）→ 模拟拖拽甩 2 档吸附 → 点侧卡居中；
碰过即停、离屏暂停、reduced-motion 静止。

### 线上模式照片分配（朝夕 22 张，manifest 同目录）
- 竖卡 3:4 cover 偏上对焦保脸：优先 04湖畔/05海滨步道/07海边栏杆/08海滩/
  13海边合影/15美食火锅/17逛店/18城市商场 8 张一轮，题材交错；
  备选 09木屋/10夜景地标/12海上船行/20花卉户外 方裁混排。
- 横图 01–03 不建议（竖卡裁切损失大）；21/22 长图 cover 可用但焦點上移。
- 原版模式：CSS 编辑海报卡面（同四轮播共用组）；原版/线上小分段切换+总开关同步；
  照片内嵌 data URI 只进 Space 与服务器完整版，不进公开仓库。

难度：中。风险：表盘几何（圆心位置/半径/卡朝向）与刻度文案未经截图校准，
构建前父代理 live browser 截静止/拖动/落档三态+参数面板再定版；
咔哒吸附的过冲量要克制，过了像果冻、少了没机械感。

## Tunnel 深度与时间拖影校准（2026-12-30 实测）
- 沙漏细腰：消失点正中央，中央卡高约预览8%、边缘>600px被裁，高度放大8-10倍指数梯度（外半段每150-180px翻倍）；宽度只放大3-4倍，中段高而窄宽高比0.35-0.45。
- 单卡梯形楔子：外侧竖边为内侧1.7-2倍，竖边保持竖直，顶边斜率中央0-5°→边缘30-35°，顶边连成下凹U谷、底边镜像上凸，中央收拢细腰。
- 间隙中央2-4px贴合、向外张成楔形露背景；几乎无遮挡、无中央变暗雾化，深度纯几何。
- 时间拖影=位置函数：恒定向外与运动方向无关，静止也在；靠中心半锐利本体、靠外半拉长涂抹；6-10层阶梯半透明复制层，层间距3-6px向外拉开，不透明度指数衰减；原图色洗白降饱和，fringe轻微蓝紫/粉色散在层间；外侧1/4区域才有，中央永远锐利。
- 速度放大拖影：甩拖后长度1.5-2.5倍、层间距12-20px，减速1-3秒缩回基础长度不归零；深度几何不随速度变。
- Optics：Door fold楔形陡度；Exit stretch拖影唯一来源（0=无拖影边缘变窄）；Colour fringe只改拖影颜色；Colour haze边缘辉光溢出。
- 签名：主角在边缘不在中央；位置型阶梯拖影；楔形门扇墙。
- 用户偏好覆盖：卡间适当间隙（spacing1.22）、自动速度慢（0.4张/秒），在此基础上加深纵深与拖影，不要回到无缝贴合。

## Dial 实测校准（2026-12-30）
- 近黑#070707舞台，主卡主色Ambient glow巨椭圆光晕随卡平滑变色，暗角。
- 16张方卡圆角6px，中央正对不倾斜约390px，±1邻卡62%低55px外倾18°，±2半露倾36°沉暗；步进角18°，Wheel radius2.9×圆心在舞台下方外。
- 刻度环：主卡下方每档长主刻度+两位数字沿切线旋转，档间3根短副刻度，当前亮白加粗其余灰淡，固定小白圆点指针。
- 左下大序号/16+标题+IMAGE，右下圆形</播放/>按钮，播放进度弧。
- 交互：悬浮中央Photo pan照片框内微平移；点中央开灯箱大图Esc关；点侧卡整盘转过去（±2跳两档连续）；拖拽只水平、弹簧滞后、过半标题先切、松手吸附刻度无过冲，甩拖惯性强多档；滚轮无反应；自动4.2s/档悬浮不暂停，手动后计时重置。
- 参数：Card size60% Neighbour62% Wheel radius2.9× corners6px Tick/Number开关开 Autoplay开 Photo pan开 pause4.2s Background#070707 Ambient glow开。
