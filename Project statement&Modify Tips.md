# 每日英语 · 口语与写作 —— 项目说明与修改指南

一个单文件的英语练习 Web App（PWA 风格）：每天给你一组口语/写作任务，写完可以用 AI 批改，结果按「基础纠错 / 自然表达 / 拓展表达」三个模块分层展示，句式与表达可以收藏进复习。
所有代码、样式、题库都在 `index.html` 一个文件里。

---

## 1. 它是什么，不做什么

**做什么**

- 每日计划：按你的节奏（轻量 / 标准 / 自定义）自动排 2–4 个练习任务；
- 9 种题型：口语 Part 1/2/3、自由话题、中译英、逻辑段落、Task 2 大作文、Task 1 学术图表、Task 1 培训书信；
- 分阶段写作：Task 2 三天（提纲 → 主体段 → 全文），Task 1 两天（概述 → 细节段），Part 2 两段（提纲 → 长回答）；
- 分层提示：方向提示 / 中文提纲 / 关键词句式，三块各自展开收起，默认全收起；
- 批改：手动复制提示词给任意 AI，或填自己的 API Key 一键直接批改；
- 反馈三模块、收藏、复习、记录、导出 JSON / Markdown；
- 云同步（自己的 Supabase 项目，手动触发）。

**不做什么**

- 不录音、不评发音、不给官方雅思成绩（band 只是练习参考）；
- 不做账号体系（除云同步用的 Supabase 账号）；
- 不依赖任何前端框架或构建工具。

---

## 2. 技术形态

| 项 | 说明 |
|---|---|
| 形态 | 单文件 HTML，内联 CSS 与 JS，无外链、无构建 |
| JS 风格 | 传统函数 + 模板字符串渲染，`document.addEventListener('click')` 事件委托 |
| 存储 | `localStorage`，主键 `engTrainer.v2`；会话键 `engTrainer.session` |
| 后端 | 可选：Supabase（Auth + REST + 一张 `progress` 表） |
| AI | 可选：任何 OpenAI 兼容的 `/chat/completions` 接口 |
| 兼容 | Chrome / Edge / Safari 现代版本；语音输入用 Web Speech API（部分浏览器不支持） |

---

## 3. 文件

```
每日英语-部署包/
└── index.html      ← 全部内容
```

改代码只需要改这一个文件。改完后按部署文档替换到 GitHub 即可。

---

## 4. 数据模型（改代码前必读）

`S` 是全局状态对象，整体序列化进 `localStorage['engTrainer.v2']`。

```
S = {
  ver: 2,
  settings: {
    exam: 'academic'|'general',      // 学术类 / 培训类（决定 Task 1 是图表还是书信）
    level: 'uncertain'|'basic'|'mid'|'adv',
    minutes: 35,                      // 每日目标分钟
    pace: 'light'|'standard'|'custom',
    focus: 'speak'|'write'|'balanced',
    topics: ['学习','日常'],          // 偏好主题，选题时略加权
    dailySpeak: 1|2,                  // 每日口语题数
    hintDefault: 0|1|2,               // 默认展开几层提示（0=全收起）
    aiMode: 'manual'|'api',
    aiLimit: 10,                      // 每日批改次数上限
    api: {url,key,model,proxy},       // 接口直连配置（不进云同步、不进导出）
    cloud: {url,key,email,auto:false},// Supabase 配置（同上，不进导出）
    promptTpl: {'模块|阶段': '提示词全文'}, // 用户改过的提示词
    remindOn, remind:'20:00',
  },
  aiUsed: {d:'2026-12-24', n:3},      // 今日已用批改次数
  bank: [题目...],                    // 题库（内置 38 题 + 自建题）
  tasks: [任务...],
  feeds: [反馈...],
  favs: [收藏...],
  sync: {last, state, errMsg},
}
```

### 4.1 题目 `bank[i]`

```js
{ id:'p1_01', m:'p1', t:'学习', lv:'basic', min:3,
  en:'Do you prefer studying alone or with others?',   // 英文题干
  zh:'你更喜欢独自学习还是和别人一起学习？',            // 中文
  h:{ d:'方向提示一句话', o:['提纲点1','提纲点2'], k:['关键词','句式'] },
  bullets:['Part 2 话题卡要点'],                        // 可选，Part 2 用
  table:{ title:'', cols:[], rows:[[]] },               // 可选，Task 1 数据表
  source:'builtin'|'user'|'ai', used:0, lastUsed:'YYYY-MM-DD' }
```

内置题库分布：口语 Part 1 共 8 题、Part 2 共 4 题、Part 3 共 4 题、自由话题 2 题、中译英 8 题、逻辑段落 4 题、Task 2 4 题、Task 1 学术 2 题、Task 1 培训 2 题。

### 4.2 任务 `tasks[i]`

```js
{ id:'t_xxx', date:'2026-12-24', mod:'p1', qid:'p1_01', title:'学习',
  createdAt, status:'pending'|'active'|'done'|'skipped',
  stages:[{key:'answer', label:'回答', text:'', history:[]}],
  stageIdx, hintLevel, hintOpen:{d:false,o:false,k:false},
  target:3, feedbackId:null,
  plan:true,     // 由每日计划生成 → 会出现在「今日任务」
  adhoc:true }   // 练习页随手开的题 → 不进「今日任务」
```

**今日任务的家规**：`todayTasks()` 只返回 `date===今天 && plan && !adhoc` 的任务；启动时 `buildTodayPlanIfEmpty()` 会先按 `模块|题目` 去重（保留进度最深的一条），列表空了才补一份新计划。「历史练习」只收**真正写过内容**的任务（任一阶段有文字）或有反馈的任务。

### 4.3 反馈 `feeds[i]`

```js
{ id:'f_xxx', taskId, stageKey, at, source:'manual'|'api',
  parsed:{ complete, band, bandNote, logic,
           issues:[{type:'grammar'|'natural'|'upgrade', original, suggestion, reason}],
           rewrite, highScore,
           chunks:[{en,note}], followup },
  raw:'AI 原始输出（解析失败时原样保存）' }
```

`issues[].type` 决定它出现在批改面板的哪个模块——这是三个模块「互不串味」的唯一依据。

---

## 5. 界面与模块

底部四个标签：**今日 / 练习 / 复习 / 我的**（`UI.view`，`setView()` 渲染）。

### 5.1 今日（`viewHome`）

- 顶部问候、计划分钟、连续天数 / 近 7 天完成 / 待复习；
- 若有写到一半的长任务（Task 1/2、Part 2），单独一条「继续未完成的长任务」；
- 「今日任务」卡片列表：未完成显示「开始 / 继续」，**已完成 / 已跳过显示「查看」，整张卡片可点**，点进去能回看原文和批改；
- 右上「重新安排」：清掉今天未完成的草稿、重新排计划（已完成不受影响），会二次确认。

### 5.2 练习（`viewPractice`）

**选择页 `practicePicker()`**

- 顶部两个 chip 显示当前学术/培训类与水平，点「设置里可调整」跳转；
- 有进行中的练习时给一条「建议先继续」横幅；
- 「＋ 添加我自己的题目」（见 5.2.3）；
- 「⇪ 批量导入题库」（见 5.2.4）；
- 口语 4 张卡、写作 4 张卡（写作顺序：Task 1 小作文 → Task 2 大作文 → 中译英 → 逻辑段落）；
- 点卡片 `start-mod`：优先接着自己练到一半的同题型，其次接今日计划，都没有就新开一道自主练习（`adhocTask`，不占今日任务）。

**会话页 `practiceSession(t)`**

- 题目区：数据表（Task 1）、英文题干、要点、中文释义（口语默认隐藏，可切换）、朗读题目、换一道题、字数统计；
- 多阶段题型有阶段 chip（`switch-stage`），带 ✓ 表示该阶段已写内容；前序阶段折叠展示可回改；
- 三块提示 `hintBlock()`：方向提示 `d` / 中文提纲 `o` / 关键词句式 `k`，**各自独立展开收起**，状态存在 `t.hintOpen`；
- 编辑器：`#editor` textarea，输入自动存草稿；语音输入 `dictate`、保存草稿 `save-now`、口语的「隐藏文字」`hide-text`；
- 底部「批改」`get-feedback` 与「这一段完成 / 标记完成」`mark-stage`；
- 已有反馈时直接在下方渲染 `feedbackPanel()`。

**5.2.3 自建题目 `openAddQ()`**

流程：选题型（口语/写作）→ 选分类（下拉，选项与练习页分类一致 `addQSubs()`）→ 主题 → 英文题干 / 中文原文 → 保存。
保存后写入 `bank`（`source:'user'`），立即建一道自主练习并进入。

**5.2.4 批量导入题库 `openImport()`**

练习页「⇪ 批量导入题库」，两种模式：

- **粘贴题目**，支持三种写法：
  1. JSON 数组：`[{"en":"...","zh":"...","t":"日常","hint":"..."}]`（也可带完整 `h:{d,o,k}`）；
  2. 每行一条，字段用 `|` 或制表符分隔：`英文题干 | 中文 | 主题 | 方向提示`；
  3. 每行可带题型：`p3 | 英文 | 中文 | 主题 | 提示`（题型代号见 `IMP_MODS`，另有 `p1/p2/free/trans/para/task2/task1a/task1g`）。
  不带题型时按顶部下拉的分类入库；题干含逗号时不要用逗号当分隔符。
- **词表转题目**：粘贴词表（每行一个词，或「词,释义」）→ 选分类与数量（1–30）→「用 AI 生成题目」→ 模型按模板返回 JSON 数组 → 自动回落成预览 → 导入。生成的是原创练习题，不涉及真题版权；中译英题型会让模型输出含目标词的中文句子而不是英文题干。

实现：`parseImport(text, defMod)` 解析并校验，`impNorm()` 统一成题目对象，返回 `{items, errors}`；`impPreviewText()` 显示识别条数、题型分布、前 3 条样例、重复数量与错误行；入库时按「同分类 + 相同英文或相同中文」跳过重复，id 用 `uid('u_')`，`source:'user'`。词表生成走 `callAI()`，消耗 1 次每日批改额度。

### 5.3 复习（`viewReview`）

- 收藏的表达按标签筛选（`recFilter`），可点「练」进入单句重练（`review-practice`）；
- 待复习队列由 `pickReview(n)` 生成：未被标为「已经会了」的收藏里，先取「还不熟悉」的，再取其余，最多 3 条。

### 5.4 我的（`viewMe`）

四个子页 `me-tab`：**记录 / 收藏 / 设置 / 数据**。

- **记录**：最近一周柱状图 + 累计统计 + 按日期分组的「历史练习」（只列真写过的任务，点开 `record-open` 看草稿与反馈，可删除单条）；
- **收藏**：按标签统计与列表；
- **设置**：考试类型、水平、每日目标分钟、节奏、每日口语题数、偏好主题、默认提示层级 / 云同步 / AI 批改 / 提醒；
- **数据**：导出 JSON、导出 Markdown、导入 JSON、清空数据。

---

## 6. 批改链路（改这一块最常碰）

```
buildPrompt() / 用户改过的 promptTpl
        ↓  （手动模式：复制给任意 AI；直连模式：callAI()）
AI 返回 JSON
        ↓  parseFeedback(raw)
feeds.push(fb) → feedbackPanel(fb, t) 渲染
```

### 6.1 提示词 `buildPrompt(t, stageIdx)`

- 组装：身份约束 → 练习类型 → 题目（含数据表）→ 当前阶段 → 学生原文 → 10 条批改要求 → 阶段专项要求 → 第 11 条补充 → **输出 JSON 模板**；
- 阶段专项由 `st.key` 判断：`outline` / `body` / `full` / `plan` / `detail`；
- 用户可在批改面板点「查看/改提示词」，改完点「保存我的改法」，按 `模块|阶段` 记进 `settings.promptTpl`；`promptFor()` 优先取用户版本，`prompt-reset` 恢复默认。

### 6.2 输出字段

`complete / band / bandNote / issues[] / logic / rewrite / highScore / chunks[] / followup`

### 6.3 面板 `feedbackPanel(fb, t)`

顶部三个模式切换（`UI.fbMode`）：`basic` / `natural` / `expand`。

| 模块 | 显示（顺序固定） | 过滤条件 |
|---|---|---|
| 基础纠错 basic | ① 完成情况 ② 内容与逻辑（雅思参考分 + 评分说明 + logic + 收藏） ③ 语言问题（纠错） | `allow=['grammar']` |
| 自然表达 natural | ① 语言问题 ② 保留原意的自然版本（可复制 / 朗读） ③ 高分表达 | `['natural']` |
| 拓展表达 expand | ① 语言问题 ② 可以迁移到别的题目 ③ 继续展开（可生成本题变体） | `['upgrade']` |

未在当前模块展示的同类问题，会用「另有 N 条属于 XX，在其它模块里看」提示，避免误以为丢数据。
缺字段时各有占位文案（如「这条反馈没有给出…」）。

---

## 7. 云同步（Supabase）

- 认证：`sbAuth()` 调 `/auth/v1/signup|token`，会话存 `engTrainer.session`（`access/refresh/uid/email`）；
- 读写：`sbFetch()` 调 `/rest/v1/progress`，请求头带 `apikey` 与 `Authorization: Bearer <access>`；
- 同步一次（`syncNow(manual)`）：拉全表 → `mergeRemote()` 合并（同草稿不同版本保留两份、记冲突）→ `POST ?on_conflict=user_id` 以 `merge-duplicates` 覆盖写；
- 上传内容是 `payloadForCloud()`：整份 `S` 去掉 `sync / aiUsed / settings.api / settings.cloud`——**Key 不会上云**；
- 只在点「立即同步」时执行，写作过程中不会自动弹同步（`scheduleAutoSync` 默认关闭）；
- 需要的数据库对象：`progress` 表（`user_id uuid`、`data jsonb`、`updated_at`），开启 RLS + 只允许本人读写 + 两条 `grant`。页面里点「建表步骤」可直接复制完整 SQL（`CLOUD_SQL`）。

---

## 8. AI 接口直连

- 地址：用户填的完整 `/chat/completions`；只填 base 时 `apiEndpoint()` 会自动补全；
- 请求：`callAI(prompt)`，带 `Authorization: Bearer <key>`、`model: settings.api.model`；
- 代理：填了 `settings.api.proxy` 时，请求变成 `proxy?url=<encodeURIComponent(接口地址)>`，用于绕过浏览器 CORS；
- 额度：每次成功调用 `aiUsed.n+1`，到达 `settings.aiLimit` 拒绝并提示改手动模式；
- 错误分级：404（地址错）/ 401·403（Key 或域名不匹配）/ CORS（被浏览器拦）/ 超时，提示里带状态码、实际地址与服务端原话。

---

## 9. 代码结构地图（按文件里的分区注释查找）

| 分区 | 内容 | 关键函数 |
|---|---|---|
| 1 题库 | 38 道内置题 | `BANK` |
| 2 工具 | 小工具 | `uid` `esc` `wordCount` `todayStr` `fmtDate` |
| 3 状态 | 常量、默认值、迁移、读写 | `defaultState` `migrate` `load` `save` `KEY` |
| 4 选题 | 轮换 / 加权 / 复习抽题 | `pickQuestion` `pickReview` `recentTopics` |
| 5 任务与计划 | 阶段、建任务、今日计划 | `stagesFor` `estimateMinutes` `createTask` `planTask` `adhocTask` `todayTasks` `buildTodayPlan` `buildTodayPlanIfEmpty` |
| 6 路由渲染 | 顶栏、底部导航 | `setView` `render` `TITLES` |
| 7 今日 | 首页 | `viewHome` |
| 8 练习 | 选择页与会话页 | `viewPractice` `practicePicker` `practiceSession` |
| 8b 自建题 | 添加题目弹层 | `openAddQ` `addQSubs` `readAddQ` |
| 8c 批量导入 | 粘贴导入 / 词表转题目 | `openImport` `readImp` `parseImport` `impNorm` `impPreviewText` `IMP_MODS` |
| 9 编辑器 | 绑定与当前任务 | `currentTask` `currentStage` `bindEditor` |
| 9b 本机检查 | 早期「本机规则检查」的残留（界面已删除，不再被调用） | — |
| 11 提示词 | 批改提示词、解析 | `buildPrompt` `promptKey/promptTpl/promptFor` `parseFeedback` |
| 12 反馈展示 | 三模块面板 | `feedbackPanel` `TYPE_LABEL` |
| 13 复习 | 收藏与重练 | `viewReview` `openReviewPractice` |
| 14 我的 | 记录/收藏/设置/数据（同一函数内切换子页） | `viewMe`（子页 `me-tab`） |
| 15 弹层 | 记录详情、冲突、确认 | `openRecord` `conflictSheet` |
| 16 导入导出 | JSON / Markdown | `exportJSON` `exportMD` `importJSON` |
| 16b 云同步 | Supabase | `syncNow` `mergeRemote` `payloadForCloud` `cloudTest` `CLOUD_SQL` |
| 17 AI 直连 | 请求与报错 | `callAI` `apiEndpoint` `aiLeft` |
| 18 语音 | 朗读与听写 | `speakText` `dictate` |
| 19 事件 | 所有 `data-act` 分支 | 一个大 `switch` |
| 20 启动 | 引导 | `boot` |

**交互约定**：所有按钮/可点区域都写 `data-act="xxx"`（需要参数时用 `data-id/data-i/data-k/data-mod`），事件在文件末尾的大 `switch` 里处理。新增按钮 = 模板里加 `data-act` + 在 switch 里加一个 `case`。

---

## 10. 常见修改手册

> 通用前提：只改相关片段；改完保存文件、刷新页面；控制台（F12）无红色报错即基本正常。改完把我给的新 `index.html` 换到 GitHub 即可上线。

### 10.1 换主色 / 深色化

`:root` 里的 `--brand` `--brand2` `--brandSoft` `--bg` `--card` `--ink*` 六个变量是全局主题，改这组即可整体换色（如深绿 `#0f766e` → 蓝 `#1d4ed8`，同时把 `--brandSoft` 改成对应的浅色）。

### 10.2 加/改题目

在 `BANK` 数组里按同结构追加一条（`id` 必须唯一，建议 `p1_09` 这种命名），或在应用内「＋ 添加我自己的题目」。
改题干只改 `en/zh`；改提示改 `h.h`；Task 1 的图表数据改 `q.table`（`cols/rows` 会渲染成表格，也参与批改）。

### 10.3 改阶段划分

`stagesFor(mod)` 决定每种题型有几段、段名是什么。改这里会同时影响练习页阶段 chip、批改的阶段专项提示（`buildPrompt` 里按 `st.key` 判断的那几行要一起对上）。

### 10.4 改提示的默认状态和文案

- 默认全收起：`defaultState().settings.hintDefault = 0`（已在 `migrate()` 里做过一次性迁移 `hintFixV3`）；
- 三块提示的标题与引导语在 `hintBlock()`；某题的提示内容在题库的 `h` 字段。

### 10.5 改批改要求（最重要）

- 想改「怎么批」：改 `buildPrompt()` 里「【批改要求】」那 10 条；
- 想加新字段（例如「错误数量统计」）：三处一起改 —— `buildPrompt` 的输出 JSON 模板、`parseFeedback` 的 `out` 与赋值、`feedbackPanel` 里的渲染；
- 想改三模块归属：改 `feedbackPanel` 里 `mode → allow` 的映射表，以及各 `xxxBody` 里取哪些字段；
- 不想动代码也行：批改面板里「查看/改提示词」可直接改，按 `模块|阶段` 记忆。

### 10.5b 改「词表转题目」的生成规则

在事件分支 `case 'imp-gen'` 里拼的那段 `prompt` 数组：想换题型风格、加例句要求、限制题目长度，都改这几行；返回必须仍是 JSON 数组（字段 `en/zh/t/hint`），否则解析会失败。想给生成结果加上「必须包含目标词」这类约束，也在这里加。

### 10.6 改分数规则

分数完全由 AI 按提示词给出（`band`+`bandNote`），代码只负责显示。想改成 7 分制、想按四项分别给分，都在 `buildPrompt` 第 2 条与 JSON 模板里加字段，再在 `feedbackPanel` 基础纠错模块显示。

### 10.7 改今日计划的排法

`buildTodayPlan()`：

- 哪种题型：看 `pace` + `focus` 那段 `mods.push(...)`；
- 每天几道口语：`settings.dailySpeak`（1–2，`speakCount` 处）；
- 时长估算：`estimateMinutes(mod)` 的 map；
- 「先延续长任务」的分支：`open` 查找条件。

### 10.8 加一个新题型（完整清单）

1. 常量：`SPEAK_MODS`/`WRITE_MODS`、`MOD_LABEL`、`MOD_SHORT`；
2. 阶段：`stagesFor(mod)`、`estimateMinutes(mod)`；
3. 选题：题库里加 `m:'新题型'` 的题；
4. 入口：`practicePicker()` 加一张卡（写作卡顺序在 `viewPractice` 里）；
5. 自建题下拉：`addQSubs(mode)` 加一项；
6. 批改：`buildPrompt` 的 `taskType` 映射加一条（必要时加阶段专项）。

### 10.9 改字面文案

页面文案都在模板字符串里，直接搜中文原句即可定位（例如「今日任务」「添加我自己的题目」「批改」）。按钮改名不影响逻辑，只要别改 `data-act`。

### 10.10 改导出内容

- JSON：`exportJSON()` 导出整份 `S`（含题库与草稿）；
- Markdown：`exportMD()` 逐条写任务与反馈，想加字段在这段拼字符串即可。

### 10.11 自测清单（改完逐项过）

1. 刷新页面，F12 控制台无红字；
2. 今日任务数量合理（2–4 条），点已完成条目能进入；
3. 练习页随手开题，今日任务数量不变；
4. 三块提示分别展开/收起，互不影响；
5. 写一句话点批改（手动或直连），三个模块切换后内容不串；
6. 我的 → 记录里，只点开没写的任务不出现；
7. 若改了云同步相关：点「测试连接」，再点「立即同步」。

---

## 11. 改代码的三条铁律

1. **别破坏模板字符串**：渲染函数都是 `return \`...\``，里面用 `${}` 插值，反引号与 `${}` 不能乱动；字符串里出现反引号需转义。
2. **凡是用户输入都要 `esc()`**：题干、草稿、反馈文本在插入 HTML 前都过 `esc()`，否则会破版甚至 XSS。
3. **状态变了要 `save()`**：任何改 `S` 的操作后调用 `save()`（或 `save(true)` 立即写盘），否则刷新即丢；改结构化数据时同步考虑 `migrate()` 的兼容分支。

---

## 12. 备份与迁移

- 换设备/换浏览器：**我的 → 数据 → 导出 JSON** 保存一份；新环境里「导入 JSON」即可（不含 API Key 与云同步配置，需重填）。
- 清缓存前务必先导出或先同步一次。
- 想彻底重来：「数据 → 清空数据」（会二次确认，题库保留内置部分）。
