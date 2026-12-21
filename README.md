# 盗梦空间 · 课堂互动套件 / Inception · Classroom Interaction Kit

A zero-dependency classroom kit for a 2-hour Communication & Collaboration session. Each player sees only their own dream card and may only describe it aloud — the team has to put a 29- or 31-card deck in the right order. Two single-file HTML apps: a host dashboard for the projector and a group terminal for each team.

一套「沟通与协作」课堂用的离线互动套件：每人只看自己的图卡、不许展示，只能口述，全组把整副梦境卡按正确顺序排好。两个单文件 HTML：老师用的 **场控大屏** + 各组屏幕用的 **小组端**。纯本地运行，不需要安装，不需要联网。

![Host dashboard 场控大屏](figures/host-dashboard.png)

| 小组端 · 设置页 Group setup | 小组端 · 分发实体卡 Dealing |
| --- | --- |
| ![Group terminal setup](figures/group-terminal.png) | ![Group terminal dealing](figures/group-terminal-deal.png) |

**小组端 · 排序工作台 Sorting board**（已放 6 / 29 张；点卡背 → 点格子插入，后面自动后移）

![Group terminal sorting board](figures/group-terminal-board.png)

## 快速开始 · Quick start

1. 下载或克隆本仓库（Download the repo）。
2. **老师**：用 Chrome / Edge 打开 `盗梦空间_场控大屏.html` → 点右上「⛶ 全屏」投到大屏。
3. **每组**：把整个文件夹拷到小组电脑，用 Chrome / Edge 打开 `盗梦空间_小组端.html`。
4. 全部离线运行；小组端进度自动存在本机浏览器（localStorage），刷新不丢。

No build step, no server, no network access: both pages are single self-contained HTML files. The card images live in `cards/` and are loaded with relative paths.

## 文件清单 · What's inside

```
inception-classroom-kit/
├── 盗梦空间_场控大屏.html     老师用：10 阶段流程导航 + 计时 + 排行榜 + 随机点名
├── 盗梦空间_小组端.html       每组屏幕用：设置 → 发牌 → 分发 → 排序 → 揭晓 → 复盘
├── cards/
│   ├── deck1/                 第一套牌 29 张（01.jpg – 29.jpg）
│   └── deck2/                 第二套牌 31 张（01.jpg – 31.jpg）
├── docs/
│   └── 当天流程-人话版.pdf     主持人 / 小组 DM 的极简操作指南（可打印）
├── figures/                   README 截图
├── LICENSE                    MIT
└── README.md
```

**两套牌任选**（小组端设置页可选）。`cards/deck1`、`cards/deck2` 的**文件名顺序 = 正确顺序**；发牌打乱是程序自动做的。
**没放图也能玩**：缺图时程序会给每张卡生成抽象占位卡，可以直接彩排。

## 一局怎么玩 · How a round works

1. **发牌**：随机分配，张数按牌组与人数均分（余数从前往后各多 1 张）。例：第一套 29 张 6 人 → `5/5/5/5/5/4`；第二套 31 张 6 人 → `6/5/5/5/5/5`。
2. **分发实体卡**（无倒计时）：屏幕依次点名，牌面**先盖住**——本人确认其他成员都转头后点「👁 确认查看」翻开，显示该成员分到的卡（**内部编号从 1 开始** + 图片）→ DM 照屏幕把实体卡交给他、提醒记住编号 → 点「下一位」→ 最后一位点「开始排序」。
3. **排序（插入式，槽位不固定）**：点一张**卡背**选中 → 点任意格子**插入**，后面的卡自动后移；点**已放的卡**选中它 → 点别的位置 = 整张移动，再点它自己 = 放回卡池。
   - 卡背上的编号（如「成员 3 · 2」）是该成员自己的**内部编号**（每人从 1 开始，发牌时随机分配），只用来口头称呼某张卡，**与正确位置无关**。
4. **提交**：所有位置放满才能提交 → 自动揭晓、计分、撒花。
5. **导出成绩单**：下载 txt（含逐槽明细），交给主持人录排行榜。
6. **局中复查**：右上「🃏 复查手牌」→ 选成员 → 牌面先盖住 → 「确认查看」翻开（已放上板的卡标「已放上板」）；须在 DM 指引下使用。
7. **复盘页**：自动算出「断层区」（连续放错最长的一段）+ 3 个讨论题。

### 计分 · Scoring

| 项 | 分值 |
| --- | ---: |
| 相邻正确对（第一套最多 28 对 / 第二套最多 30 对） | 每对 +2 |
| 完全命中（卡放在正确位置） | 每张 +1 |
| 用时奖励 | ≤35' +10 / ≤45' +5 |

第一套 29 张满分 **95**，第二套 31 张满分 **101**。排行榜按**得分率**（得分 ÷ 满分）排名，混用两套牌也能公平比较。

## 2 小时流程 · 10 phases (120 min)

| # | 阶段 | 时长 |
| --- | --- | ---: |
| 1 | 🎬 开场 · 破冰 | 5' |
| 2 | 🧠 主题导入 · 沟通为什么会失真 | 15' |
| 3 | 📜 规则说明 · 盗梦空间 | 5' |
| 4 | 🔍 示范 · 一张卡的三层信息 | 5' |
| 5 | 🎴 主局 · 发牌与分发实体卡 | 8' |
| 6 | ⏳ 主局 · 口述与排序 | 40' |
| 7 | 🌅 提交 · 揭晓 | 5' |
| 8 | 🏆 组间对标 · 排行榜 | 5' |
| 9 | 🪞 复盘工作坊 | 25' |
| 10 | ✨ 总结 · 颁奖 | 7' |

### 场控大屏 · Host dashboard

- 左栏：10 阶段导航（点击跳转）；主区大标题 + 大倒计时（开始 / 暂停 / 重置 / ±1 分）
- 每个阶段自带要点卡片（可直接照着讲）+「🎤 主持提示」折叠区
- 🏆 排行榜：每组可选「29张 / 31张」牌组，填组名和总分后柱状图按**得分率**自动生长
- 🎯 随机点名：右侧名单可编辑，滚动抽取 + 撒花
- 快捷键：`→` 下一阶段、`←` 上一阶段、`空格` 开始 / 暂停计时

### 小组端 · Group terminal

- 人数支持 **5–12 人**（推荐 5–7 人）；组名、成员逐个填
- 支持**实体卡适配**：分发页按成员逐个点名（牌面先盖住 → 「确认查看」→ 下一位），无倒计时
- 局中「复查手牌」、提交后自动揭晓与计分、导出成绩单、复盘页

## 换一套卡 · Use your own cards

替换 `cards/deck1`（29 张）和/或 `cards/deck2`（31 张）里的图片即可 —— 保持**两位数字命名**（`01.jpg … 29.jpg`），支持 `.jpg` / `.png` / `.jpeg` / `.webp`。文件名顺序就是正确顺序。张数变了记得同步改牌组设置。

## 文档 · Docs

- [`docs/当天流程-人话版.pdf`](docs/当天流程-人话版.pdf) — 主持人 / 小组 DM 各看各的极简操作指南（3 页，可打印）

## 验证 · Verification

- 2026-12-21 用 Playwright 的 Chromium 打开两个页面：页面标题正常、无 JS 报错（仅 favicon 404）。
- 小组端：填 6 名成员 → 第一套 29 张显示「当前：6 人分 29 张 → 5 / 5 / 5 / 5 / 5 / 4 张/人」→ 点「开始发牌」→ 进入分发页，成员 1 显示 5 张卡背。
- 卡片文件：`deck1` 29 张、`deck2` 31 张，命名 `01`–`29` / `01`–`31`。

## 背景 · Background

「沟通与协作」（2026-12）课程的小组作业。玩法核心是《盗梦空间》图卡排序：**每张画和下一张之间都有逻辑关系**，顺着这条关系链把整副牌排好；每张卡只有持有者本人能看，只能靠嘴描述。

设计思路致敬前两组同学的作品《闭槌交易》（场控大屏 + 主持稿）与《方舟 90 分钟》（DM / 玩家双助手）：沿用**零依赖单文件 HTML** 的路线。

| 游戏环节 | 沟通概念 |
| --- | --- |
| 只有持有者能看卡 | 信息不对称（information asymmetry） |
| 口述卡面 | 编码（encoding） |
| 听者还原画面 | 解码（decoding） |
| 复述确认 | 反馈回路（feedback loop） |
| 排序与卡槽 | 共识建构（shared mental model） |
| 断层区 | 信息链断裂点 |

## License

MIT — see [LICENSE](LICENSE).
