# Vibe 流水线（静态站底层 v0.1）

一套给「完全不会编程」的人用的项目流水线：八道关卡，每关给你一条可以照抄给 AI 的指令，你把结果贴回来，逐项判定通过才解锁下一关。走完八关，交付的是**一个能上线的链接 + 一份读得懂的 README**。

这一版只是**静态前端底层**，没有后端、没有账号、没有真实 AI 判卷。

- 线上地址：https://rikusankun.github.io/vibe-pipeline/
- 仓库地址：https://github.com/rikusankun/vibe-pipeline

## 两条线

两条线是**互相独立的两套页面**，各有导航入口、各有自己的步骤和进度，地址也不同：

| 地址 | 是什么 |
|---|---|
| `#/` | 首页，两个入口 |
| `#/flow` | 从零主线，8 关，门禁制 |
| `#/audit` | 项目体检，5 关，分级制 |
| `#/standard` | 判卷标准 |
| `#/about` | 边界说明 |

进度用 localStorage 分开存，体检走完点「带着修复清单进入主线」会跳到主线第 6 关，前面 5 关标成略过（`skipped`），不重走。

| | 从零主线 | 项目体检 |
|---|---|---|
| 面向 | 什么都没有，想做新东西 | 手上已经有项目，不知道好不好 |
| 关卡 | 8 关（需求 → 范围 → 路线 → 任务单 → 空壳 → 逐个功能 → 评审 → 上线） | 5 关（认清技术类型 → 能不能跑 → 结构 → 风险 → 诊断报告） |
| 判定 | 门禁制：全部检查项通过才放行 | 分级制：P0 阻塞，P1/P2 只记录 |
| 出路 | 上线链接 + README | 修复清单，可一键带进主线第 6 关 |

### 技术栈识别怎么做的

不接后端，纯前端两招：

1. **读公开仓库**：用户贴 `https://github.com/owner/repo`，前端直接 `fetch` 官方 API（`api.github.com` 允许跨域）。先读根目录文件列表，有 `package.json` 再读它，按依赖判断：
   - `next` / `express` / `fastify` / `@nestjs/core` / `fastapi` → 带后端
   - `react` / `vue` / `svelte` / `vite` → 组件化前端
   - 只有 `index.html` → 纯静态
2. **规则兜底 + 手动覆盖**：识别不出来就让用户点一下，三个选项而已，他不需要懂技术。

**限制**：只有公开仓库能读；匿名请求每小时 60 次（个人用足够）；私有仓库手动选。

### 体检的分级规则

体检关卡的检查项写成对象，带 `level`：

```js
rubric: [
  { text: '确认没有写死的密钥或密码', level: 'P0' },
  { text: '失败时有提示，不是一片白屏', level: 'P1' }
]
```

判定逻辑：这一关有 P0 项时，只看 P0 是否全过；没有 P0 项（也就是主线关卡），等价于全过才放行。这样旧项目不会因为 P1/P2 卡死，同时该拦的一个不漏。

---

## 目录

```
代码开发流程/
├── index.html    # 整个站（单文件：结构 + 样式 + 逻辑）
├── README.md     # 你正在看的这份
└── .nojekyll     # GitHub Pages 需要，防止 Jekyll 忽略文件
```

只有一个 HTML 文件是刻意的：改内容不用装任何东西，双击就能看。

---

## 本地预览

直接双击 `index.html` 就能打开，但哈希路由和剪贴板在 `file://` 下偶尔受限，建议起个本地服务：

```powershell
# 在项目目录下执行
python -m http.server 8000
# 然后打开 http://localhost:8000
```

没有 Python 就用 Node：

```powershell
npx serve .
```

---

## 发布到 GitHub Pages

**方式一：网页操作（不用命令行，推荐新手）**

1. 在 GitHub 新建仓库，比如 `vibe-pipeline`，选 Public。
2. 点仓库里的 `Add file → Upload files`，把 `index.html`、`README.md`、`.nojekyll` 一起拖进去（三件文件都要，`.nojekyll` 是隐藏文件，Windows 资源管理器里要先开启「显示隐藏的项目」）。
3. 提交后进 `Settings → Pages`，`Source` 选 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`，保存。
4. 等 1～2 分钟，访问 `https://<你的用户名>.github.io/vibe-pipeline/`。

**方式二：命令行**

```powershell
cd D:\Administrator\桌面\代码开发流程
git init
git add .
git commit -m "feat: 静态站底层"
git branch -M main
git remote add origin https://github.com/<用户名>/vibe-pipeline.git
git push -u origin main
```

推完仍然要去 `Settings → Pages` 打开一次（仓库首次不会自动开启）。

---

## 代码怎么改

所有内容都在 `index.html` 末尾的 `<script>` 里，结构很简单。

### 1. 改关卡内容（最常做的事）

只动 `STEPS` 数组，其它都不用碰。每一步长这样：

```js
{
  id: 's1',
  title: '把想法说清楚',
  brief: '一句话说明这关干嘛',        // 首页总览显示
  time: '20 分钟',
  goal: '这关为什么要做（正文）',
  prompt: '要用户复制给 AI 的指令，支持 {{project}} 占位',
  submits: [ { key:'out', label:'字段名', hint:'提示', rows:7 } ],
  rubric: ['可验证的检查项 1', '检查项 2'],
  remedy: '不通过时生成的补救指令，支持 {n} 和 {item} 占位'
}
```

加一关就多一个对象，删一关就少一个，首页数量会跟着变。

**检查项（rubric）的写法要求**：能数、能否定、一句话只查一件事。写「界面美观」是废的，写「MVP 功能不超过 4 条」才是有效的。

### 2. 判卷逻辑

现在是本地规则判卷，逻辑在 `judge()` 函数里，只有两条依据：

- 用户有没有勾上这条检查项
- 主产出字段有没有至少 15 个字

它不读你贴进来的内容，所以**不会真的判断你做得对不对**。这是 v0.1 的明确限制。

### 3. 接真 AI 判卷

改 `CONFIG`：

```js
const CONFIG = {
  judgeMode: 'api',
  judgeEndpoint: 'https://你的接口地址/judge',
  storageKey: 'vibe.pipeline.v1'
};
```

然后把 `judge()` 里的本地判定替换成一次请求（函数里已经留了位置）。**接口契约**：

请求：

```json
{
  "stepId": "s4",
  "project": "记录每天读书页数",
  "rubric": ["任务数在 5～8 个之间", "每个任务都有可验证的做完标志"],
  "submissions": { "out": "用户贴回来的全文……" },
  "checks": { "0": true, "1": false }
}
```

响应（字段名必须一致）：

```json
{
  "passed": false,
  "items": [
    { "text": "任务数在 5～8 个之间", "pass": true,  "reason": "共 7 个任务" },
    { "text": "每个任务都有可验证的做完标志", "pass": false, "reason": "任务 3 只写了『优化一下』" }
  ],
  "remedy": "第 2 条没过：任务 3 缺可验证标志。只重写这一条。"
}
```

接后端的两个硬要求：

- **判卷模型和执行模型要分开**，让同一个模型自己判自己必然放水。
- **提示词里禁止输出鼓励性结论**，只允许逐项「通过 / 不通过 + 依据」。

后端最省事的做法是 Cloudflare Workers 或腾讯云云函数，一个 POST 转发一次大模型调用即可，不需要数据库。

---

## 已实现 / 没实现

**已实现**

- hash 路由：首页 / 流水线 / 判卷标准 / 关于
- 八关状态机：锁定 → 进行中 → 已通过，通过才解锁下一关
- 提示词自动填入项目名，一键复制
- 交作业字段、自检清单、结论卡、补救指令生成
- 进度存 localStorage，刷新不丢，可一键重置
- 响应式，手机上是横向步骤条

**没实现**

- 真实 AI 判卷（只判勾选和字数）
- 账号、云端同步、多设备
- 任何后端能力

---

## 下一步可以做的

1. 接一个判卷接口，把 `judgeMode` 改成 `api`
2. 每关补「常见翻车现场」，用真实案例写，不写泛泛而谈的建议
3. 把每关的产出串起来：第 1 关的需求说明自动带进第 3、4 关的提示词
4. 走完一遍后导出一份项目骨架，下次直接复用