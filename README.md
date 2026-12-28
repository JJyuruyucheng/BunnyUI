# BunnyUI

Bunny 的 UI 案例与组件库仓库。**一个案例一个文件夹**，
根目录只放这份总索引，不散放文件。

## 案例索引

| 文件夹 | 内容 | 入口 |
|---|---|---|
| [`ui-component-index/`](ui-component-index/) | UI 组件索引库：11 个 React 组件 + 10 个去 AI 味设计 skill，含给 AI 的调用规则、安装命令、最小调用代码、逐帧复刻规格 | [`ui-component-index/AGENTS.md`](ui-component-index/AGENTS.md) |
| [`chaoxi-cycle-footprint/`](chaoxi-cycle-footprint/) | 朝夕博客新页面设计稿：周期记录 + 省/市两级足迹地图（大屏一屏），含给 Codex 的接入规格 | [`chaoxi-cycle-footprint/INTEGRATION.md`](chaoxi-cycle-footprint/INTEGRATION.md) |

## 仓库约定

- 新案例一律新建文件夹（英文小写连字符命名），
  文件夹内放该案例的全部文件，并自带入口文档
  （README.md 或 AGENTS.md / INTEGRATION.md）。
- 新增案例后在本表加一行：文件夹、内容一句话、入口链接。
- 给 AI 读的规则文件放案例文件夹内，根目录不放散文件。
