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
