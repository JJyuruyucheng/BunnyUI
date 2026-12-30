# UI 组件索引库（给 AI 读的版）

> 用途：做 React 界面时不要从零手搓下面这些组件。先在本索引里按「场景」找到组件，
> 然后照「安装」装包、照「最小调用」抄代码、照「关键 API / 注意」改参数。
> 每个组件都有一个可交互的展示面板（同名 Space「UI 组件索引库」），面板里的演示
> 效果 = 该组件在真实项目里的效果，演示主题统一为「旅行预订」。
>
> 来源：X 帖子 @awe0_io 2026-12-24《别再让 AI 从零手搓组件了》
> https://x.com/awe0_io/status/2135953856253284813 （正文 10 个 + 评论区补充 1 个地图组件）
> 索引核对日期：2026-12-25。安装命令与 API 已逐个对照官方仓库/文档核实；
> 版本敏感处在「注意」里标注。配套结构化数据见同目录 `components.json`。

## 选型速查（场景 → 组件）

| 场景（用户想要什么） | 用这个 | 一句话理由 |
|---|---|---|
| 操作成功/失败的轻提示、通知弹窗 | sonner | 一行 `toast()`，自带堆叠与滑动关闭 |
| ⌘K 命令面板、全局搜索、快速跳转 | cmdk | 自动过滤排序，键盘导航开箱即用 |
| 短信/邮箱验证码输入框 | input-otp | 单个真实输入框，短信自动填充不失效 |
| 价格/计数变化时的数字滚动动画 | number-flow | 改 `value` 就逐位滚动，支持货币格式 |
| 图片/卡片轮播、横向滑动 | embla-carousel | 无样式、拖拽吸附，插件扩展 |
| 列表拖拽排序、看板拖卡 | dnd-kit | 无头拖拽引擎，支持键盘与触摸 |
| 日期单选/多选/区间（入住-退房） | react-day-picker（新名 @daypicker/react） | 区间选择、禁用日期、双月视图 |
| 文件拖拽上传区 | react-dropzone | 一个 hook 搞定拖放+点击选择+校验 |
| 可排序/筛选/分页的数据表格 | TanStack Table | 无头表格逻辑，样式全自己定 |
| 气泡提示 tooltip、popover、下拉定位 | floating-ui | 定位引擎，自动翻转防溢出 |
| 地图、标记点、路线 | mapcn | shadcn 式复制进项目，基于 MapLibre，免费 |

## 全局约定（AI 必读）

1. 这 11 个都是 **React** 生态。非 React 项目不要硬套，找对应框架的移植版。
2. 多数是**无头/无样式**的（cmdk、input-otp、embla、dnd-kit、TanStack Table、
   floating-ui、react-dropzone）：库只管行为和状态，外观 CSS 必须自己写，
   不要指望装完就有好看的样子。sonner、react-day-picker 自带默认样式。
3. Next.js App Router 里，带交互的组件文件顶部要加 `'use client'`；
   sonner 的 `<Toaster />` 例外，可放在服务端 layout 里。
4. shadcn/ui 项目里 sonner / cmdk / input-otp / react-day-picker 都有现成封装：
   `npx shadcn@latest add sonner|command|input-otp|calendar`，优先用封装版。
5. 不要重复造轮子：需要 toast 不要自己写定时器+绝对定位，用 sonner；
   需要 tooltip 定位不要手算坐标，用 floating-ui；以此类推。

---

## 1. sonner — 消息弹窗（Toast）

- 仓库：https://github.com/emilkowalski/sonner
- 场景：保存成功、删除可撤销、异步任务进度、行李/订单状态通知。
- 展示面板效果：点按钮从右下角滑入白色圆角通知卡（「行李已装机 · 1件，18公斤」），
  多条自动堆叠，可滑动关闭，带成功/错误/加载/撤销按钮等变体。

安装：

```bash
npm install sonner
```

最小调用（`<Toaster />` 全应用只挂一次，放根 layout；`toast()` 在任何地方调用）：

```tsx
import { Toaster, toast } from 'sonner'

export default function App() {
  return (
    <div>
      <Toaster position="bottom-right" richColors />
      <button onClick={() => toast.success('行李已装机', { description: '1件，18公斤 · PVG → HND' })}>
        通知
      </button>
    </div>
  )
}
```

关键 API：

- `toast('文本')` / `toast.success|error|warning|info|loading('文本', { description })`
- `toast.promise(promise, { loading, success, error })` — 异步操作首选，别手动串 loading→success
- `toast('已删除', { action: { label: '撤销', onClick: undo } })` — 带按钮
- `const id = toast.loading('...')` 后 `toast.success('完成', { id })` — 原地更新同一条
- `toast.dismiss(id)` / `toast.dismiss()` — 关闭一条/全部
- `<Toaster />` props：`position`（六个方位）、`richColors`、`closeButton`、
  `duration`（默认 4000ms）、`theme`、`toastOptions`（全局默认）

注意：页面一加载就弹 toast 要包 `setTimeout`/`requestAnimationFrame`，否则 Toaster 还没挂载。

## 2. cmdk — 搜索面板（⌘K 命令菜单）

- 仓库：https://github.com/pacocoursey/cmdk （npm 包名 `cmdk`，演示 cmdk.paco.me）
- 场景：全局搜索、目的地/功能快速跳转、带过滤的下拉选择（combobox）。
- 展示面板效果：搜索框输入即过滤目的地列表，↑↓ 移动高亮，Enter 选中，⌘K 唤起弹窗版。

安装：

```bash
npm install cmdk
```

最小调用（无样式，`[cmdk-item]` 等 data 属性是样式钩子，CSS 自己写）：

```tsx
import { Command } from 'cmdk'

export function DestinationSearch() {
  return (
    <Command label="目的地搜索">
      <Command.Input placeholder="想去哪儿…" />
      <Command.List>
        <Command.Empty>没有找到目的地</Command.Empty>
        <Command.Group heading="热门">
          <Command.Item onSelect={() => go('HND')}>东京 HND</Command.Item>
          <Command.Item keywords={['osaka']}>大阪 KIX</Command.Item>
        </Command.Group>
      </Command.List>
    </Command>
  )
}
```

弹窗版：用 `<Command.Dialog open={open} onOpenChange={setOpen}>` 包住上面的内容，
⌘K 快捷键要自己监听（库故意不绑）：

```tsx
useEffect(() => {
  const down = (e: KeyboardEvent) => {
    if (e.key === 'k' && (e.metaKey || e.ctrlKey)) { e.preventDefault(); setOpen(o => !o) }
  }
  document.addEventListener('keydown', down)
  return () => document.removeEventListener('keydown', down)
}, [])
```

关键 API：`Command.Item` 的 `value`（默认取文本内容）、`keywords`（额外匹配词）、
`onSelect(value)`、`disabled`；`Command` 的 `loop`（方向键循环）、
`filter={(value, search) => 0~1}`（自定义打分）、`shouldFilter={false}`（自己过滤时关掉，
如远程搜索）；`useCommandState(s => s.search)` 读内部状态。

注意：无虚拟化，条目上千会卡；选中值统一转小写去空格，`value` 用小写。

## 3. input-otp — 验证码输入框

- 仓库：https://github.com/guilhermerodz/input-otp
- 场景：短信/邮箱 6 位验证码、双因素认证、邀请码。
- 展示面板效果：6 个圆角方框逐个填入数字，当前框蓝色描边+闪烁光标，
  支持整段粘贴自动分格，填满自动提交。

安装：

```bash
npm install input-otp
```

最小调用（本质是单个隐藏的真实 `<input>`，所以短信自动填充/粘贴/读屏都正常；
格子 UI 用 render prop 自己画）：

```tsx
'use client'
import { OTPInput, REGEXP_ONLY_DIGITS, type SlotProps } from 'input-otp'

function Slot({ char, isActive, hasFakeCaret }: SlotProps) {
  return (
    <div className={`slot ${isActive ? 'slot-active' : ''}`}>
      {char}
      {hasFakeCaret && <span className="caret" />}
    </div>
  )
}

export function VerificationCode() {
  return (
    <OTPInput
      maxLength={6}
      pattern={REGEXP_ONLY_DIGITS}
      onComplete={(code) => verify(code)}
      render={({ slots }) => (
        <div style={{ display: 'flex', gap: 8 }}>
          {slots.map((slot, i) => <Slot key={i} {...slot} />)}
        </div>
      )}
    />
  )
}
```

关键 API：`maxLength`（必填，格子数）、`value`/`onChange`（受控）、
`onComplete(code)`（填满触发，做自动提交）、`pattern`（`REGEXP_ONLY_DIGITS` /
`REGEXP_ONLY_CHARS` / `REGEXP_ONLY_DIGITS_AND_CHARS`）、
`containerClassName`；Slot 收到 `{ char, placeholderChar, isActive, hasFakeCaret }`。

注意：无样式，格子 CSS 全自己写；shadcn 项目直接 `npx shadcn@latest add input-otp`。

## 4. number-flow — 数字滚动

- 仓库：https://github.com/barvian/number-flow （文档 number-flow.barvian.me）
- 场景：价格随人数/日期变化、计数器、仪表盘指标、步数/距离。
- 展示面板效果：点人数步进器 −/+，总价 ¥ 数字逐位上下滚动到新值，带千分位。

安装（React 版；也有 Vue/Svelte/原生 Web Component 版）：

```bash
npm install @number-flow/react
```

最小调用（改 `value` 自动动画，不用写任何动画代码）：

```tsx
import NumberFlow from '@number-flow/react'

<NumberFlow
  value={9120}
  format={{ style: 'currency', currency: 'CNY', trailingZeroDisplay: 'stripIfInteger' }}
  locales="zh-CN"
/>
```

关键 API：`value`（number）、`format`（`Intl.NumberFormatOptions`，如
`{ notation: 'compact' }` 显示 1.2万）、`locales`、`prefix`/`suffix`、
`transformTiming`/`spinTiming`/`opacityTiming`（动画时长曲线）、
`trend`（滚动方向）、`plugins={[continuous]}`（经过中间值）；
多个相邻数字用 `<NumberFlowGroup>` 包住同步动画。

注意：不支持科学计数法、非拉丁数字、RTL；给容器加 `tabular-nums` 防抖动；
不要用在用户正在打字的输入回显上。

## 5. embla-carousel — 轮播图

- 仓库：https://github.com/davidjerleke/embla-carousel （文档 embla-carousel.com）
- 场景：风景/商品图轮播、卡片横滑、Banner。
- 展示面板效果：海岛大图卡左右箭头切换，也可直接拖拽滑动，圆点指示当前张。

安装：

```bash
npm install embla-carousel-react
# 需要自动播放再装：npm install embla-carousel-autoplay
```

最小调用（三层结构缺一不可：viewport 裁剪、container 横排、slide 每张）：

```tsx
import useEmblaCarousel from 'embla-carousel-react'

export function Carousel({ slides }: { slides: string[] }) {
  const [emblaRef, emblaApi] = useEmblaCarousel({ loop: true })
  return (
    <div>
      <div className="embla__viewport" ref={emblaRef}>
        <div className="embla__container">
          {slides.map(src => (
            <div className="embla__slide" key={src}><img src={src} alt="" /></div>
          ))}
        </div>
      </div>
      <button onClick={() => emblaApi?.scrollPrev()}>上一张</button>
      <button onClick={() => emblaApi?.scrollNext()}>下一张</button>
    </div>
  )
}
```

必需 CSS（没有这三条轮播就溢出）：

```css
.embla__viewport { overflow: hidden; }
.embla__container { display: flex; touch-action: pan-y pinch-zoom; }
.embla__slide { flex: 0 0 100%; min-width: 0; }
```

关键 API：`useEmblaCarousel(options, plugins)` 返回 `[ref, api]`；
options 常用 `loop`、`align: 'start'|'center'`、`slidesToScroll`、`dragFree`、`axis: 'y'`；
api 常用 `scrollPrev()/scrollNext()/scrollTo(i)`、`selectedScrollSnap()`、
`canScrollPrev()/canScrollNext()`、`on('select', cb)`；
插件：Autoplay、AutoHeight、Fade、ClassNames 等各自独立包。

注意：`emblaApi` 首帧是 undefined，调用要 `?.`；**版本差异**：v8 用
`scrollPrev/scrollNext`，v9（RC，文档站默认）改名为 `goToPrev/goToNext`，
装的是哪个大版本就用哪个名字，先看 package.json。

## 6. dnd-kit — 拖拽排序

- 仓库：https://github.com/clauderic/dnd-kit （文档 dndkit.com）
- 场景：行程/任务列表拖拽排序、看板跨列拖卡、文件重排。
- 展示面板效果：第 2 天行程列表，拖动条目时它浮起、其余条目让位重排，松手落位。

安装（三个包一起装）：

```bash
npm install @dnd-kit/core @dnd-kit/sortable @dnd-kit/utilities
```

最小调用（三件套：`DndContext` 管拖拽事件、`SortableContext` 管顺序、
`useSortable` 管单个条目；库只报告「谁拖到了谁上面」，数组重排自己用 `arrayMove`）：

```tsx
import { useState } from 'react'
import { DndContext, closestCenter, PointerSensor, useSensor, useSensors, type DragEndEvent } from '@dnd-kit/core'
import { SortableContext, arrayMove, useSortable, verticalListSortingStrategy } from '@dnd-kit/sortable'
import { CSS } from '@dnd-kit/utilities'

function Item({ id, label }: { id: string; label: string }) {
  const { attributes, listeners, setNodeRef, transform, transition } = useSortable({ id })
  return (
    <li ref={setNodeRef} style={{ transform: CSS.Transform.toString(transform), transition }}
        {...attributes} {...listeners}>
      {label}
    </li>
  )
}

export function Itinerary() {
  const [items, setItems] = useState(['浅草寺', '秋叶原', '东京塔'])
  const sensors = useSensors(useSensor(PointerSensor, { activationConstraint: { distance: 8 } }))
  const onDragEnd = (e: DragEndEvent) => {
    const { active, over } = e
    if (over && active.id !== over.id)
      setItems(list => arrayMove(list, list.indexOf(String(active.id)), list.indexOf(String(over.id))))
  }
  return (
    <DndContext sensors={sensors} collisionDetection={closestCenter} onDragEnd={onDragEnd}>
      <SortableContext items={items} strategy={verticalListSortingStrategy}>
        <ul>{items.map(id => <Item key={id} id={id} label={id} />)}</ul>
      </SortableContext>
    </DndContext>
  )
}
```

关键 API：`useSortable({ id })` 返回 `setNodeRef/listeners/attributes/transform/transition/isDragging`；
只想拖把手触发就把 `listeners` 只绑在把手元素上；`DragOverlay` 渲染拖拽中的浮层副本
（可滚动列表推荐）；键盘传感器 `KeyboardSensor` + `sortableKeyboardCoordinates` 支持空格拾取/放下。

注意：`SortableContext` 的 `items` 顺序必须和渲染顺序一致，id 必须稳定唯一；
另有新包 `@dnd-kit/react`（0.x，API 不同），生产项目用上面这套 core+sortable。

## 7. react-day-picker — 日历（日期选择）

- 仓库：https://github.com/gpbl/react-day-picker （文档 daypicker.dev）
- 场景：入住/退房区间、单日预约、多选日期、禁用已订满/过去日期。
- 展示面板效果：2027 年 1 月日历，点两下选出蓝色区间（2–12 日），端点深蓝，显示晚数。

安装（**版本变化**：v10 起官方包名改为 `@daypicker/react`，`react-day-picker`
是同代码的兼容名；新项目装新名，老项目可继续用旧名，API 相同）：

```bash
npm install @daypicker/react
```

最小调用（区间模式）：

```tsx
'use client'
import { useState } from 'react'
import { DayPicker, type DateRange } from '@daypicker/react'
import '@daypicker/react/style.css'

export function TripDates() {
  const [range, setRange] = useState<DateRange | undefined>()
  return (
    <DayPicker
      mode="range"
      numberOfMonths={2}
      selected={range}
      onSelect={setRange}
      disabled={{ before: new Date() }}
      excludeDisabled
    />
  )
}
```

关键 API：`mode="single|multiple|range"`；`selected` + `onSelect` 受控；
`numberOfMonths`（双月）、`disabled`（日期/区间/`{ before }`/`{ dayOfWeek }` 等匹配器）、
`min`/`max`（区间最少/最多天数）、`locale`（传 date-fns locale 如 `zhCN`）、
`classNames`（逐部位换 Tailwind 类）、`footer`（底部自定义内容）。

注意：默认样式要手动 import `style.css`（旧包名是 `react-day-picker/style.css`，
不要用 v8 的 `dist/style.css`）；存日期存「天」不要存时刻，避免时区差一天；
shadcn 项目 `npx shadcn@latest add calendar` 有封装版。

## 8. react-dropzone — 上传文件（拖拽上传区）

- 仓库：https://github.com/react-dropzone/react-dropzone （文档 react-dropzone.js.org）
- 场景：证件/图片/附件上传，拖放或点击选择，限制类型与大小。
- 展示面板效果：虚线框拖放区，文件拖进来时边框变蓝高亮「松手就能上传」，
  放入后列出文件名与大小，可移除。

安装：

```bash
npm install react-dropzone
```

最小调用（一个 hook；`getRootProps` 绑容器、`getInputProps` 绑隐藏 input，缺一不可）：

```tsx
import { useCallback, useState } from 'react'
import { useDropzone } from 'react-dropzone'

export function UploadPassport() {
  const [files, setFiles] = useState<File[]>([])
  const onDrop = useCallback((accepted: File[]) => setFiles(f => [...f, ...accepted]), [])
  const { getRootProps, getInputProps, isDragActive, fileRejections } = useDropzone({
    onDrop,
    accept: { 'image/jpeg': [], 'image/png': [] },
    maxSize: 10 * 1024 * 1024,
  })
  return (
    <div>
      <div {...getRootProps()} className={isDragActive ? 'dropzone active' : 'dropzone'}>
        <input {...getInputProps()} />
        <p>{isDragActive ? '松手就能上传' : '把护照首页拖到这里，或点击选择（JPG/PNG，10MB 内）'}</p>
      </div>
      <ul>{files.map(f => <li key={f.name}>{f.name} · {(f.size / 1024).toFixed(0)}KB</li>)}</ul>
      {fileRejections.map(({ file, errors }) => (
        <p key={file.name}>{file.name}：{errors[0].message}</p>
      ))}
    </div>
  )
}
```

关键 API：options 常用 `accept`（MIME→扩展名映射）、`maxSize/minSize`、`maxFiles`、
`multiple`、`disabled`、`noClick/noDrag`；返回 `isDragActive/isDragAccept/isDragReject`、
`acceptedFiles`、`fileRejections`（含拒绝原因）、`open()`（程序触发选择框）。

注意：它只负责「拿到 File 对象」，真正上传（fetch/FormData/进度条）自己写；
容器上额外 props 要通过 `getRootProps({ onClick })` 传，不要直接写在元素上；
root 用 `<label>` 会双开选择框，改用 div 或加 `noClick`。

## 9. TanStack Table — 表格

- 仓库：https://github.com/TanStack/table （文档 tanstack.com/table）
- 场景：航班/订单/用户等数据表格，排序、筛选、分页、行选择。
- 展示面板效果：航班表（航班/起飞/时长/价格），点价格表头按价格升降序，箭头指示方向。

安装：

```bash
npm install @tanstack/react-table
```

最小调用（无头：库算行模型，`<table>` 标记和样式全自己写；列定义 + `useReactTable`）：

```tsx
import { useState } from 'react'
import {
  useReactTable, getCoreRowModel, getSortedRowModel, flexRender,
  createColumnHelper, type SortingState,
} from '@tanstack/react-table'

type Flight = { code: string; depart: string; duration: string; price: number }
const columnHelper = createColumnHelper<Flight>()
const columns = [
  columnHelper.accessor('code', { header: '航班' }),
  columnHelper.accessor('depart', { header: '起飞' }),
  columnHelper.accessor('duration', { header: '时长' }),
  columnHelper.accessor('price', { header: '价格', cell: info => `¥${info.getValue().toLocaleString()}` }),
]

export function FlightTable({ data }: { data: Flight[] }) {
  const [sorting, setSorting] = useState<SortingState>([])
  const table = useReactTable({
    data, columns,
    state: { sorting }, onSortingChange: setSorting,
    getCoreRowModel: getCoreRowModel(),
    getSortedRowModel: getSortedRowModel(),
  })
  return (
    <table>
      <thead>{table.getHeaderGroups().map(hg => (
        <tr key={hg.id}>{hg.headers.map(h => (
          <th key={h.id} onClick={h.column.getToggleSortingHandler()}>
            {flexRender(h.column.columnDef.header, h.getContext())}
            {{ asc: ' ↑', desc: ' ↓' }[h.column.getIsSorted() as string] ?? null}
          </th>))}
        </tr>))}
      </thead>
      <tbody>{table.getRowModel().rows.map(row => (
        <tr key={row.id}>{row.getVisibleCells().map(cell => (
          <td key={cell.id}>{flexRender(cell.column.columnDef.cell, cell.getContext())}</td>))}
        </tr>))}
      </tbody>
    </table>
  )
}
```

关键 API：按需叠加行模型——`getSortedRowModel`（排序）、`getFilteredRowModel`（筛选）、
`getPaginationRowModel`（分页）、`getExpandedRowModel`（展开行）；
`createColumnHelper<T>()` 给列定义类型推导；服务端排序/分页时设
`manualSorting/manualPagination: true` 并自己请求数据。

注意：`data` 和 `columns` 引用要稳定（放组件外或 `useMemo`），每次渲染新建会导致无限重渲染；
不要自己写排序逻辑再喂给它，用行模型。

## 10. floating-ui — 气泡提示（浮层定位引擎）

- 仓库：https://github.com/floating-ui/floating-ui （文档 floating-ui.com）
- 场景：tooltip、popover、下拉菜单、悬停卡片——一切「浮在某个元素旁边」的东西。
- 展示面板效果：飞机选座图，悬停座位上方浮出黑色气泡「13B 中间 免费」，
  靠边时自动翻转/平移不溢出屏幕。

安装（只要定位不要交互可用更小的 `@floating-ui/react-dom`）：

```bash
npm install @floating-ui/react
```

最小调用（tooltip：`useFloating` 算位置，交互 hooks 管开关，`useInteractions` 合并 props）：

```tsx
import { useState } from 'react'
import {
  useFloating, autoUpdate, offset, flip, shift,
  useHover, useFocus, useDismiss, useRole, useInteractions, FloatingPortal,
} from '@floating-ui/react'

export function Tooltip({ label, children }: { label: string; children: React.ReactNode }) {
  const [open, setOpen] = useState(false)
  const { refs, floatingStyles, context } = useFloating({
    open, onOpenChange: setOpen,
    placement: 'top',
    middleware: [offset(8), flip(), shift({ padding: 8 })],
    whileElementsMounted: autoUpdate,
  })
  const { getReferenceProps, getFloatingProps } = useInteractions([
    useHover(context), useFocus(context), useDismiss(context), useRole(context, { role: 'tooltip' }),
  ])
  return (
    <>
      <button ref={refs.setReference} {...getReferenceProps()}>{children}</button>
      {open && (
        <FloatingPortal>
          <div ref={refs.setFloating} style={floatingStyles} {...getFloatingProps()} className="tooltip">
            {label}
          </div>
        </FloatingPortal>
      )}
    </>
  )
}
```

关键 API：`placement`（`top/bottom/left/right` + `-start/-end`）；
middleware 顺序敏感，常用 `offset(间距) → flip(翻转) → shift(平移) → arrow(箭头)`；
交互：`useClick`（popover）、`useHover`、`useFocus`、`useDismiss`（Esc/点外关闭）、
`useListNavigation`+`useTypeahead`（菜单键盘导航）；`FloatingPortal` 把浮层挂到 body
逃出 `overflow: hidden`；`FloatingFocusManager` 做模态焦点陷阱。

注意：它是引擎不是成品组件，样式和结构自己写；普通 tooltip 优先用
shadcn/Radix 的封装（底层就是它），需要自定义浮层时才直接用本库。

## 11. mapcn — 地图（评论区补充）

- 仓库：https://github.com/AnmolSaini16/mapcn （文档 mapcn.dev）
- 场景：行程地图、门店定位、配送追踪、数据地图（热力/等值区域）。
- 展示面板效果：地图上 PVG→HND 航线弧线 + 起终点标记，带缩放/定位控件，
  点标记出气泡（演示面板为风格化示意，真实项目里是 MapLibre 真地图）。

安装（shadcn 式：不是 npm 包，是把组件源码复制进你的项目，前置需要
Tailwind + shadcn/ui 已初始化；一条命令装好并自动装 `maplibre-gl` 依赖）：

```bash
npx shadcn@latest add @mapcn/map
```

最小调用（装完文件在 `components/ui/map.tsx`，从 `@/components/ui/map` 导入；
坐标顺序是 **[经度, 纬度]**，父容器必须给高度否则地图不显示）：

```tsx
'use client'
import { Map, MapControls } from '@/components/ui/map'

export function TripMap() {
  return (
    <div className="h-[320px] overflow-hidden rounded-lg">
      <Map center={[139.767, 35.681]} zoom={11}>
        <MapControls />
      </Map>
    </div>
  )
}
```

关键 API（全部从 `@/components/ui/map` 导入）：`Map`（`center`/`zoom`）、
`MapControls`（缩放/指南针/定位/全屏）、`MapMarker` + `MarkerPopup`/`MarkerTooltip`、
`MapRoute`（路线）、`MapArc`（弧线）、`MapGeoJSON`、`MapClusterLayer`（聚合）；
整页模板（仪表盘/追踪/门店定位）用 `npx shadcn@latest add @mapcn/<block>` 装；
给 AI 用的官方 skill：`npx skills add AnmolSaini16/mapcn`。

注意：组件代码 MIT 免费，但默认底图是 CARTO（OpenStreetMap 数据），
有月度瓦片额度与署名要求，生产环境看 CARTO 条款或换自己的底图源；
不要手写/粘贴 `map.tsx`，用 CLI 装；用 `useMap` 的子组件要加 `'use client'`。

---

## 组合速记（一个页面里怎么搭）

- 预订页：react-day-picker 选日期区间 + number-flow 显示总价 + sonner 通知结果。
- 搜索入口：cmdk 做 ⌘K 面板，条目跳转到各功能页。
- 登录/支付验证：input-otp 收验证码，填满 `onComplete` 自动提交。
- 列表页：TanStack Table 出数据 + floating-ui 做行内操作菜单/tooltip。
- 行程页：dnd-kit 排顺序 + mapcn 画路线 + embla 轮播景点图。
- 资料上传：react-dropzone 收文件 + sonner 的 `toast.promise` 报上传进度结果。

## 维护说明

- 新增组件时：本文件加一节（场景/安装/最小调用/关键 API/注意），
  `components.json` 加一条，展示面板 Space 加一个演示面板，三处保持一致。
- API 随大版本变化（见 embla v9、day-picker v10 的标注），引用前先看目标项目
  package.json 里装的版本。

---

## 参考来源与第二批：去 AI 味设计 skill（2026-12-25 新增）

组件库的参考帖子来源记录在展示面板 Space 的「参考来源」页（卡片式），
原视频与逐帧分析在 `reference/`（awe0.mp4 / maxinspo.mp4 / ANALYSIS.md）。

### 来源 2：@maxinspo「Stop AI slop with these」
https://x.com/maxinspo/status/2136057735317733417
视频是 iOS Liquid Glass 风组件拼贴（按钮/步进/分页/灵动岛/深色小组件/
玻璃标签栏等），效果已复刻进展示页第二组。这篇给的不是组件而是
**让 AI 做出不 low 的 UI 的 skill 清单**，做界面前先装对应的：

| 仓库 | 用途 | 安装/调用 |
|---|---|---|
| flohoeller/affectui | React 组件库（单文件 tsx 自带样式，含 Agent UI） | `npx shadcn@latest add @affectui/<name>` |
| prathameshagrawal/design-anti-slop | 布局结构，防 AI 味设计 | 仓库 skills/ 目录，`npx skills add prathameshagrawal/design-anti-slop` |
| pbakaus/impeccable | 自我审查/打磨（critique/audit/detect） | `npx impeccable install`；扫描 `npx impeccable detect src/` |
| nextlevelbuilder/ui-ux-pro-max-skill | UX 规则库 | `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill` |
| Leonxlnx/taste-skill | 落地页品味/美术指导 | `npx skills add Leonxlnx/taste-skill --skill design-taste-frontend` |
| LeoStehlik/no-slop-ui | 仪表盘审查（埋藏操作/难扫表格） | 仓库 SKILL.md，`npx skills add LeoStehlik/no-slop-ui` |
| anthropics/skills | 官方 skill 集 | `/plugin install example-skills@anthropic-agent-skills` |
| agshinrajabov/no-slop-design | 调研+情绪板+design tokens | 仓库 SKILL.md，`npx skills add agshinrajabov/no-slop-design` |

给 AI 的用法：做新界面先按场景选一个 skill 装上并遵循它，再从本索引
选组件实现；交付前用 impeccable detect / no-slop-ui 自查一遍。
| Nutlope/hallmark | 品牌页防 AI 味 | `npx skills add nutlope/hallmark -g` |
| emilkowalski/skills | 动效打磨（sonner 作者） | `npx skills@latest add emilkowalski/skills` |

（注：第二篇帖子共 10 项，上表 8 项 + 这 2 项；标题中的「8 个」以 10 个为准。）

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

## Lumen 动效组件包（@heyyashd，2026-12-28 收录，追加不覆盖）
来源：https://x.com/heyyashd/status/2137383692872089640（20s 演示视频，
34 widgets 网格拼贴）；原包 18 个 HTML 文件 + D3motion 动效 skill。
与同类现有组件并存，选型时按质感取舍：要 iOS 风暖灰画布
（#efeee9）+ 纯白卡大圆角（~24px）+ 胶囊控件 + 蓝 #0a84ff/绿 #30d158
+ 200–350ms 弹性动效、操作有反馈，用 Lumen 版；要成熟库行为
（键盘导航/无障碍/虚拟滚动）用前面对应的 React 库。
18 条（lumen- 前缀，场景 → 核心交互）：
- lumen-sidebar 侧边导航：Home/Inbox/Projects/Settings，选中浅蓝底蓝字，滑块跟随
- lumen-view-pagination 视图分页：List/Board/Timeline 分段胶囊 + 页码白圆选中
- lumen-file-upload 文件上传：虚线拖拽区 + Uploading photos 71% 进度条 + coast.png 完成勾
- lumen-team-table 团队表格：头像+状态绿签+更新时间，角色轮换
- lumen-avatars-tags 头像标签：重叠头像组 +2、hover 放大、标签胶囊可删
- lumen-control-center 控制中心：彩色圆开关 + 亮度/音量竖胶囊滑杆
- lumen-tint-actions 色调操作：Glass tint 84% 滑杆 + Cancel/Save changes 胶囊按钮
- lumen-account-otp 账号验证码：Email 输入 + OTP 六格绿数字（528461 式）
- lumen-quantity-price 数量价格：步进器 − 2 + 与 $43.30 价格逐位滚动
- lumen-timer 计时器：Timer 02:14:32 三白方块大数字
- lumen-calendar 日历：January 2027 月历网格，选中蓝圆
- lumen-photo-carousel 照片轮播：真实照片大圆角 + 白圆箭头 + 圆点指示
- lumen-photo-stack-like 照片堆叠：倾斜堆叠照片 + Liked 红心胶囊
- lumen-travel-nav 旅行导航：照片上玻璃底栏 Home/Saved/Trips/Alerts + 搜索圆钮
- lumen-accordion 手风琴：问题展开弹性高度，单开互斥
- lumen-cloud-notifications 云与通知：Cloud space 90% 蓝圆环 + 铃铛红角标
- lumen-action-buttons 操作按钮：Let's go/Published ✓/Done 状态胶囊，危险确认
- lumen-menu-copy 菜单复制：Menu Rename⌘R/Duplicate⌘D/Copy link⌘L/Delete 红字，复制回执
复用方式：参考原包 HTML 自组实现（无 npm 包），样式与动效参数照
reference/LUMEN-ANALYSIS.md 逐卡规格；真交互展示在组件库 Space
「Lumen 动效组件包」组。D3motion 动效 skill 一并收录：弹性
200–350ms、hover 高亮跟随、数字滚动、状态变化不许跳变。

## segmented-control 分段控制器（胶囊页签切换）

- 场景：2-5 个互斥选项切换视图/模式/筛选（效果展示/组件索引/参考来源、往返/单程/多程）。
- 实现：原生 HTML/CSS/JS 自组即可；React 可用 Radix ToggleGroup（type=single）。接口 value/onChange/options。
- 规格：白色圆角胶囊容器，选中项黑胶囊底白字、未选中灰字，选中胶囊约 250-270ms 弹性平滑滑动，点击切换下方内容。
- 区别：是模式切换控件不是页面导航（页签）；选项并排胶囊呈现（单选组）。

## music-player 音乐播放器（黑胶双形态）

- 场景：音乐播放卡，封面/唱片双形态切换、拖唱片旋转 seek、48 根波形进度、切歌交叉淡入。
- 实现：原生 HTML/CSS/JS 自组，规格见 reference/MUSIC-PLAYER-ANALYSIS.md；真实播放接 <audio>/WebAudio。接口 track/playing/progress/onSeek。
- 来源：@heyyashd https://x.com/heyyashd/status/2135928460640125381 ；与 Dynamic Island 音乐小组件并存。

## HorizonX 五轮播（tunnel-fold-slider / spiral-flux / twist-band / orbit-deck / dial-carousel）

- 隧道折叠/螺旋流光/扭转缎带/轨道三卡/光圈表盘，规格与位姿公式见 reference/HORIZONX-CAROUSELS-ANALYSIS.md。
- 实现纪律：最少代码最好效果，纯 CSS 3D+少量 JS、零大库、transform/opacity、rAF 离屏停；调用=images 数组+options（参数默认值见 components.json）。
- dial-carousel 光圈表盘轮播：16 张方卡沿大圆弧排布（步进角 18°、邻卡 62%、Wheel radius 2.9×），近黑 #070707 舞台+主卡主色 Ambient glow，刻度环每档长刻度+两位数字同步走、固定小白圆点指针，逐档吸附无过冲，自动 4.2s/档，点中央开灯箱、点侧卡整盘转过去、滚轮无反应。最小调用 `dialCarousel(el, { images, step:18, autoplay:4200 })`，其余参数见 components.json。
- 原版/线上双模式：线上模式为朝夕真实照片，只进 Space 与服务器完整版，照片不进公开仓库。
