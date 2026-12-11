---
title: PiG durable 指南
description: PiG durable 的数据结构、用法、压缩摘要，以及在这条路线上怎样实现子 agent 和记忆：五种记录、任务与检查点、崩溃恢复，写给准备把 durable 作为内核的开发者。
date: 2026-12-11
author: Ark
tags:
  - Agent
  - 源码拆解
  - Pi
  - 架构设计
cover: https://img.arkblob.ccwu.cc/articles/pig-durable-guide/cover.jpg
draft: false
---

> 源码基准：PiG `9dd73cf31`    
> 上游 Pi：v1.8.0    
> Piggy：`61bdcf60`
>
> 文中的行号对应该提交。

这份文档只讲 PiG 的 durable：它的数据结构、怎样使用、压缩摘要的策略，以及在这条路线上怎样实现子 agent 和记忆。读者是准备把 durable 作为内核的开发者。

## durable 是什么

PiG 里有两套让 agent 运行的实现，它们互相独立：

![图：黑板上一条直线是 agent loop，一排带检查点的脚印是 durable，中间闪电表示进程退出，durable 那条从断点继续](https://img.arkblob.ccwu.cc/articles/pig-durable-guide/chapters/01-what-is-durable/two-tracks.jpg)

|  | agent loop（`agent/`） | durable（`durable/`） |
| --- | --- | --- |
| 状态放在哪 | 内存 | 数据库。每做一件事之前先把意图写进去 |
| 进程退出后 | 正在进行的这次运行丢失 | 重开后从断点继续 |
| 一次运行的组织方式 | 一个循环函数 | 许多“任务”，每个任务分阶段、带检查点 |
| 能暂停等待吗 | 不能，工具执行时必须占着进程 | 能。任务可以睡到某个时间，或等到某个信号，等待期间不需要进程 |
| 谁在用 | PiG 的命令行会话 | Piggy（`apps/piggy/`，一个桌面和网页图形界面）通过它的 `internal/harness` 使用 |

两者共用的只有 `ai/` 包：模型目录、流式请求、消息格式。选择 durable，意味着**模型的每次调用和每个工具调用都由 durable 的任务调度器来驱动**，而不是由调用方自己的循环来驱动。

### 选择 durable 前要知道的事

- **它有真实的使用方，但不是 PiG 的命令行。**PiG 自己的命令行会话走的是 agent loop。durable 的使用方是 Piggy。
- **存储只有 SQLite。**如果数据在别的数据库（例如 PostgreSQL），需要自己实现 `durable.Storage` 接口。PiG 的做法是每次提交写入固定的行，自己实现时要保持这个提交粒度。
- **“暂停等待”在两套实现里的支持程度不同。**工具主动暂停、等待信号这些较新的功能，执行框架（`harness`）已经实现；同步内核（`core`）还没有，选择执行框架即可。
- **durable 没有内置记忆。**它提供的是实现记忆所需的基础能力，见“记忆”相关章节。
- **durable 没有内置的子 agent 类型。**子 agent 是用“有属主的对话”加“任务”组合出来的，PiG 的示例给出了完整写法，见“子 agent”相关章节。
- **需要自己安排唤醒。**默认用 Go 的定时器唤醒睡着的任务。如果进程可能被停掉，要用 `HarnessOptions.OnWake` 接管唤醒，并在醒来后调用 `Resume()`。

## 源码目录结构

`durable/` 下有十几个目录。做内核选型时真正要读的只有前四个。

```text
durable/
│
├─ *.go（根包）               数据类型和定义工具                     【必读】
│   ├─ types.go               五种记录（对话、提交、条目、任务、文档）和存储接口
│   ├─ documents.go           DefineDoc：定义文档
│   ├─ tasks.go               DefineTask：定义任务
│   ├─ entries.go             条目
│   ├─ signals.go             信号：一个任务通知另一个任务
│   ├─ timers.go              唤醒睡着任务的定时器
│   └─ harness_types.go       本属于 harness、但被根包引用的类型：
│                             Agent、Extension、ToolRegistration、PromptSection、
│                             SubmissionDraft、ToolPark
│
├─ harness/                   执行框架：让这些记录动起来             【必读】
│   ├─ harness.go             入口 OpenHarness
│   ├─ types.go               接口和钩子的定义
│   ├─ scheduler*.go          调度器：哪个任务现在跑、哪个睡着、几点叫醒
│   ├─ generation.go          模型调用任务
│   ├─ tool.go                工具调用任务
│   ├─ tool_nested.go         工具里再调用工具
│   ├─ compaction.go          压缩任务
│   ├─ submissions.go         提交：接收、去重、结束
│   ├─ inbox.go               排队中的内容：什么时候放进对话
│   ├─ context.go             计算发给模型的上下文
│   ├─ prompt.go              渲染提示段落
│   ├─ agent.go               agent 配置和压缩的默认策略
│   ├─ registry.go            扩展注册表
│   ├─ live.go                “当前运行状态”文档 pi.live
│   └─ view.go、task_graph.go 给界面看的对话视图和任务归属关系
│
├─ examples/                  三十多个示例，每个是一个测试文件       【必读，照着写】
│                             后台子 agent、前台子 agent、向人提问、
│                             等外部回调、工具轮询都在这里
│
├─ storage/                   存储实现
│   ├─ memory.go              内存实现，只用于测试和参考
│   │                         用 PostgreSQL 时读它，把它当规格说明
│   ├─ jsonl/                 日志文件实现
│   ├─ sqlite/                SQLite 实现
│   │   ├─ node/              打开本地文件
│   │   └─ cloudflare/        用于 Cloudflare
│   └─ store/                 建在通用表存储之上的实现
│
├─ session/                   会话层，在执行框架和存储之间         【一般不用】
│   ├─ transaction.go         把一次提交里的写入合成一批
│   ├─ cached_storage.go      缓存热点记录
│   ├─ forks.go               对话分叉
│   └─ observation.go、wait.go  变更监听和等待
│
├─ core/                      同步内核                             【不用】
│                             把同样的逻辑写成不做任何 I/O 的状态机，
│                             面向随时可能被回收的云环境。
│                             自下而上：abi（数据格式）→ jv → rec（记录）
│                             → history → store → session
│                             → turn（模型调用和工具调用）；
│                             driver、host、cmd 是宿主侧工具
│
├─ tools/                     按 durable 方式写的编码工具         【写工具时参考】
│                             read.go、edit.go、write.go、bash.go
├─ codemode/                  代码模式：模型写一段代码来连续调用工具  【按需】
├─ toolsearch/                tool_search：工具太多时按需搜索加载     【按需】
├─ env/                       命令执行环境（进程、文本解码）          【按需】
├─ images/                    图片处理                               【按需】
│
├─ contract/                  验证 PiG 与 Pi 行为一致：对照测试集     【不用】
├─ interop/                   同上：Go 与 Node 读写同一份数据          【不用】
├─ durabletest/               同上：测试辅助                          【不用】
└─ internal/                  内部小工具                             【不用】
```

建议的阅读顺序：`harness.go`（入口）→ `harness/types.go`（接口和钩子）→ `harness/scheduler.go`（调度）→ `harness/generation.go`（模型调用）→ `harness/tool.go`（工具调用）→ `harness/compaction.go`（压缩）→ `examples/` 里的子 agent 示例。

## 十分钟上手

下面是最短的一条可用路径，代码简化自 PiG 自带的示例（`durable/examples/`）。真实代码里的错误处理在这里省略了。

### 六步启动

1. **打开存储**。
1. **准备模型访问**。
1. **建一个注册表，安装扩展**。扩展里放工具、提示词段落、钩子。
1. **打开 Harness**。
1. **取得根对话**，并设置它用哪个模型。
1. **提交一条输入，等待回答**。

**示例**：一次最小的运行。

```go
ctx := context.Background()

// 1. 打开存储
store, err := sqlitenode.OpenNodeSqliteStorage("session.sqlite", sqlitenode.NodeSqliteStorageOptions{})

// 2. 准备模型访问
models := ai.CreateModels()
models.SetProvider(provider)

// 3. 注册表与扩展
registry := harness.CreateRegistry()
err = registry.Install(myExtension)

// 4. 打开 Harness
opened, err := harness.OpenHarness(ctx, store, harness.HarnessOptions{Models: models, Registry: registry})

// 5. 根对话
root, err := opened.Root(ctx, &harness.RootOptions{
    Agent: &harness.AgentChange{Model: harness.SetTo(durable.ModelRef{Provider: "faux", ModelId: "scripted-1"})},
})

// 6. 提交并等待
submission, err := root.Submit(ctx, durable.SubmissionDraft{Type: durable.SubmissionTypeInput, Content: ai.UserText("你好")})
settled, err := submission.Wait(ctx)
```

## 五种记录总览（Records）

durable 里只有五种记录和一种可变状态。把它们记住，后面的内容都建立在它们之上。后面各章逐个讲每种记录。

![图：黑板上五张卡片，依次写着对话、提交、条目、任务、文档](https://img.arkblob.ccwu.cc/articles/pig-durable-guide/chapters/04-five-records/five-records.jpg)

它们的关系是：一个存储里有许多对话。每个对话里有自己的条目、提交、任务和文档；条目由任务写入，提交和任务都用对话编号标明自己属于哪个对话。

| 名称 | 回答的问题 | 定义位置 |
| --- | --- | --- |
| 对话 `ConversationRecord` | 这个对话是谁、从哪分叉、归谁管 | `durable/types.go:437` |
| 提交 `SubmissionRecord` | 用户提交的这条输入，最后有没有得到回答 | `durable/types.go:543` |
| 条目 `EntryRecord` | 对话里发生过什么 | `durable/types.go:461` |
| 任务 `TaskRecord` | 某件可恢复的工作做到哪一步了 | `durable/types.go:809` |
| 文档 `DocumentRecord` | 会变化的状态现在是什么 | `durable/types.go:862` |

### 编号的规则

五种记录的 `id` 共用一个计数器（`durable/types.go:49`）：创建任何一种记录，都从同一个序列里取下一个数。所以编号不是每种记录各自从 1 数起，而是在一个存储里整体递增。对话 1 是保留给主对话的。

各种记录里有很多名字带 `Id` 的字段，它们都是指向某一种记录的编号：

| 字段 | 指向哪种记录 | 说明 |
| --- | --- | --- |
| `conversationId` | 对话 | 这条记录属于哪个对话。`parent.conversationId` 和 `owner.conversationId` 是例外：前者指父对话，后者指上级对话 |
| `entry`、`answer`、`parent.at`、`head`、`edits[].target` | 条目 | 对话里的第几条 |
| `taskId`、`byTaskId`、`owner.taskId`、`notify.taskId`、`state.on` | 任务 | 创建、等待或通知的是哪个任务 |
| `requestId` | 都不是 | 提交方自己起的名字，用于去重，见“提交”一章 |

## 对话与属主（`ConversationRecord`）

### 对话

**示例**：一个由任务 20 创建的子 agent 对话。

```json
{
  "id": 2,
  "parent": {"conversationId": 1, "at": 15},
  "owner": {"conversationId": 1, "taskId": 20}
}
```

| 字段 | 含义 |
| --- | --- |
| `id` | 这个对话自己的编号。存储里创建对话时分配，之后不变。其他记录要指向这个对话时，写的都是这个数 |
| `parent` | 从哪个对话分叉而来。没有则为空 |
| `parent.conversationId` | 父对话的 `id`。示例里是 1，表示“从 1 号对话分叉出来” |
| `parent.at` | 分叉点：新对话继承父对话到第几条为止的内容 |
| `owner` | 被谁创建。没有则为空。子 agent 对话靠它建立归属 |
| `owner.conversationId` | 创建者所在的对话的 `id`，也就是上级对话。示例里是 1，表示“这个子 agent 归 1 号对话管” |
| `owner.taskId` | 创建它的任务的编号。这个任务属于上级对话 |

**示例**：一个普通的主对话。它没有分叉来源，也没有属主，所以只有 `id`。

```json
{
  "id": 1
}
```

对话记录一共只有这三个字段。`id` 和 `conversationId` 指的是同一种编号：`id` 是“我自己是谁”，`conversationId` 是“我说的是哪个对话”，后者的值一定能在某个对话的 `id` 里找到。所以上面的示例读作：这是 2 号对话，它从 1 号对话的第 15 条分叉而来，同时由 1 号对话的 20 号任务创建。

### 属主：谁归谁管

任务和对话都通过“属主”建立关系。这是子 agent 能在后台长期存在的关键。

| 字段 | 取值 | 含义 |
| --- | --- | --- |
| `TaskOwnership.Kind` | `conversation` | 任务归对话所有。模型调用、工具调用都是这种 |
|  | `task` | 任务归同一对话的另一个任务所有，是子任务 |
| `TaskOptions.Background` | `true` | 后台任务。对话判断“是否空闲”、执行中止时都跳过它 |
| `ConversationOwnership.Kind` | `ownerless` | 普通对话，例如主对话 |
|  | `task` | 对话由某个任务创建。创建它的任务所在的对话是它的上级；中止上级的任务时可以连它一起中止 |

**示例**：主对话 1 的模型调用“启动子 agent”工具时，一次提交写下三条记录（省略了部分字段）。

```json
{
  "id": 20,
  "conversationId": 1,
  "kind": "app.subagent-anchor",
  "background": true,
  "state": {"status": "terminal", "outcome": {"status": "completed"}}
}

{
  "id": 2,
  "owner": {"conversationId": 1, "taskId": 20}
}

{
  "id": 21,
  "conversationId": 1,
  "kind": "app.subagent-reporter",
  "background": true,
  "input": {
    "name": "researcher",
    "conversationId": 2,
    "message": "调查 X",
    "followUp": false
  },
  "state": {"status": "running", "checkpoint": {"phase": "deliver"}}
}
```

第一条是一个创建后立刻结束的任务，示例里把它当作子对话的“属主”。它自己属于主对话、是后台任务，主对话空闲或被中止都不影响它，所以子对话一直存在。第三条是“汇报任务”，负责把消息送到子对话 2，再把回答送回主对话 1。

## 提交（`SubmissionRecord`）

### 提交记录的字段

**示例**：同一条输入处理前后的两份记录。

![图：一条提交先排队，再写进对话，最后分成得到回答和得不到回答两种结果](https://img.arkblob.ccwu.cc/articles/pig-durable-guide/chapters/06-submission/submission-states.jpg)

```json
{
  "id": 3,
  "conversationId": 1,
  "type": "input",
  "status": "placed",
  "entry": 10
}

{
  "id": 3,
  "conversationId": 1,
  "type": "input",
  "status": "done",
  "entry": 10,
  "answer": 15
}
```

| 字段 | 何时出现 | 含义 |
| --- | --- | --- |
| `id` | 总是 | 这次提交自己的编号。存储在接收这次提交时分配，之后不变。查询状态、等待结果、撤回这次提交，都用它 |
| `conversationId` | 总是 | 这次提交发给了哪个对话，值是那个对话的 `id`。示例里是 1，表示这条输入属于 1 号对话 |
| `type` | 总是 | 提交的类型，共三种，见下方“三种提交类型” |
| `status` | 总是 | `queued` 已接收、还没写进对话；`placed` 已写进对话、正在处理；`done` 已有结果；`unanswered` 不可能再得到回答 |
| `entry` | 输入和写入类型的提交，内容写进对话之后 | 这次提交的内容在对话里的条目编号。`continue` 类型不带内容，所以没有这个字段 |
| `answer` | 只有 `done` 的输入和 `continue` | 作为回答的条目编号 |
| `reason` | 只有 `unanswered` | 没有得到回答的原因，取值见本节的“unanswered 在什么情况下出现” |
| `detail` | `unanswered`，且框架附带了说明 | 对原因的补充，是一段文字或一个 JSON 对象 |
| `requestId` | 提交方给了才有 | 提交方自己起的去重标签，见下方“id 和 requestId 的区别” |
| `notify` | 提交方给了才有 | 这次提交有结果时，要通知哪个任务，见下方“notify” |
| `trace` | 启用了链路追踪才有 | 追踪系统的上下文，用来把这次提交和代码里的调用串联起来。不做追踪时可以忽略 |

开头示例的两份记录省略了 `requestId` 和 `notify`，因为提交方没有给。下面是一个这两个字段都有的完整例子。

### id 和 requestId 的区别

`id` 是存储分配的编号，用来指代“这一次提交”；`requestId` 是提交方起的名字，用来表示“同一个业务动作”。后者的作用是让重试不会造成重复。

|  | `id` | `requestId` |
| --- | --- | --- |
| 谁给的 | 存储，接收提交时自动分配 | 提交方，也就是调用 `Submit` 的代码，在提交前自己定好 |
| 取值 | 整数 | 任意字符串 |
| 唯一范围 | 整个存储里不重复 | 同一个对话内不重复。不同对话可以用相同的值，互不影响 |
| 重复提交时 | 每次提交都会得到新的编号 | 同一个对话里再次提交相同的值，不会产生新的提交 |
| 用来做什么 | 查询状态、等待结果、撤回 | 崩溃后重试时，避免重复发送 |

典型场景是工具在执行中途崩溃。工具“给子 agent 发消息”在子对话里提交了一条输入，随后进程崩溃，工具还没来得及记下“消息已发出”。重启后工具会重新执行，再提交一次。如果两次提交带有相同的 `requestId`，第二次提交就会被识别为重复，不会给子 agent 发出第二条消息。

**示例**：主对话的汇报任务 21 给子对话 2 发消息时产生的提交。

```json
{
  "id": 4,
  "conversationId": 2,
  "requestId": "subagent:21",
  "type": "input",
  "status": "done",
  "entry": 3,
  "answer": 7
}
```

读法：这是 4 号提交，发给了 2 号对话；它对应“21 号任务发给子 agent 的消息”这个动作。重启后任务 21 再次提交并带上 `requestId` 为 `subagent:21`，得到的仍然是 4 号提交。

提交带 `requestId` 时，框架先做下面的判断，然后才处理这条提交：

| 情况 | 结果 |
| --- | --- |
| 同一对话里已有相同 `requestId`、相同 `type` 的提交 | 返回已有的那次提交，编号不变，不写入任何内容。已有提交的状态是 `unanswered` 时，返回的状态显示为 `done` |
| 同一对话里已有相同 `requestId`，但 `type` 不同 | 报错 |
| 另一个对话里有相同 `requestId` | 互不影响，按新提交处理 |

取名的建议是用“用途:发起方的任务编号”，重试时才能得到相同的值。PiG 自己的写法有 `subagent:21`（发给子 agent 的消息）、`subagent-report:21`（子 agent 的汇报）、`compaction:9`（压缩摘要），冒号后面都是任务编号。

判断逻辑在 `durable/harness/submissions.go:365`。

### notify：有结果时通知哪个任务

`notify` 由两个部分组成：`taskId` 是要通知的任务，`key` 是这次通知的名字。提交定下结果时，框架把定稿后的这条提交记录作为信号 `pi.submission-settled` 送给这个任务。如果这个任务正等着这个名字的通知，它会被唤醒，并读到这条记录。

**示例**：带 notify 的提交。

```json
{
  "id": 4,
  "conversationId": 2,
  "requestId": "subagent:21",
  "notify": {
    "taskId": 21,
    "key": "answered"
  },
  "type": "input",
  "status": "done",
  "entry": 3,
  "answer": 7
}
```

读法：这条提交得到回答后，通知任务 21，通知的名字是 `answered`。任务 21 醒来后，从通知里拿到这条提交记录，根据 `status` 和 `answer` 决定下一步：状态是 `done` 就去读 7 号条目，把回答汇报给主 agent。

如果通知发出时任务已经结束，或者任务不接收这个名字的通知，这次通知不产生任何效果，也不会报错。

#### 三种提交类型

提交是“往一个对话里送东西”这个动作。送的东西有三种，区别在于要不要让模型接着干活：

| 类型 | 送进去的是什么 | 会不会让模型运行 | 典型来源 |
| --- | --- | --- | --- |
| `input` | 一条用户消息 | 会。对话空闲时立即开始一轮运行；正忙时按 `WhenBusy` 处理 | 用户在界面上发的话；其他 agent 转来的消息，例如子 agent 汇报的回答 |
| `write` | 一条现成的记录，内容由提交方给足 | 不会。只是把它加进对话 | 压缩任务写入摘要；程序往对话里加一条提示或备注 |
| `continue` | 什么都不送 | 会。让模型对“对话里已有的内容”再回答一次 | 上一轮没有给出回答就结束了，例如被中断，需要模型接着答 |

**input。**最常见的类型。对话正忙时怎么办，由 `WhenBusy` 决定，见本节的“提交时的选项”。

**write。**只往对话里加一条记录，不触发模型运行。有两种情况：

- 记录只包含给程序看的内容（`data`），没有给模型看的内容：立刻追加，即使对话正在运行。
- 记录包含给模型看的内容（`model`）或改变了上下文的起点（`head`）：先排队，等对话到了某个间隙再追加。压缩摘要就是以这种方式写入的。

**continue。**不带新消息，只要求模型再运行一次。它只适用于这样的状态：对话空闲，并且上下文的最后是一条用户消息或一组工具结果，也就是“模型还欠一个回答”。对话正忙时会拒收，因为它从不排队。

**示例**：同一个对话里的三种提交。

```json
{
  "id": 3,
  "conversationId": 1,
  "type": "input",
  "status": "done",
  "entry": 10,
  "answer": 15
}

{
  "id": 5,
  "conversationId": 1,
  "type": "write",
  "status": "done",
  "entry": 20
}

{
  "id": 6,
  "conversationId": 1,
  "type": "continue",
  "status": "done",
  "entry": null,
  "answer": 23
}
```

| 这条记录 | 读法 |
| --- | --- |
| `id: 3` | 一条用户输入，写在第 10 条，模型用第 15 条回答了它 |
| `id: 5` | 一次写入，追加了第 20 条。没有模型回答，所以没有 `answer` |
| `id: 6` | 一次“继续”。没有新的输入，所以 `entry` 为空；模型的回答是第 23 条 |

### 提交时的选项

`SubmissionDraft`（`durable/harness_types.go:69`）除了内容和类型，还有几个字段决定这条提交怎样被处理。它们在多个对话互相配合时最有用：

| 字段 | 取值 | 含义 |
| --- | --- | --- |
| `WhenBusy` | `steer` / `followUp` / `reject` | 对话正忙时：在它的下一步插入这条消息；等它当前回答完成后再处理；直接拒绝 |
| `WhenIdle` | `reject` | 对话空闲时直接拒收，什么都不写入，不让它启动新的运行 |
| `OnAbort` | `withdraw` / `keep` | 这条输入还在排队时对话被中止：撤回它（默认）；或者保留，等下一次运行时处理 |
| `RequestId` | 字符串 | 去重键。同一个 ID 重复提交只会生效一次 |
| `Notify` | 任务 ID 加键名 | 这份提交有结果时，唤醒指定的任务 |

> **说明**　**对实现子 agent 很重要的两个字段：**`WhenBusy` 让主 agent 能在子 agent 工作到一半时给它插入新指令；`RequestId` 保证崩溃后重试时不会给子 agent 重复发送同一条消息。

#### unanswered 在什么情况下出现

一条输入被接收后，会归到“当前这一轮运行”里。这一轮结束时，属于它的所有输入一起定结果：模型给出了最终回答，就都是 `done`；这一轮没有回答就结束了，就都是 `unanswered`，原因记在 `reason` 里。还在排队的输入也可能在运行结束前被撤回，同样记为 `unanswered`。

“不可能再得到回答”的意思是：框架不会再为这条输入运行模型。如果还需要回答，要重新提交，或者用一次 `continue` 让模型接着答。

| `reason` | 什么时候出现 | `detail` |
| --- | --- | --- |
| `model_error` | 请求模型失败，重试后仍然失败。例如网络错误、超出上下文、密钥无效 | 错误信息 |
| `no_model` | 对话配置的模型不存在 | 是哪个模型 |
| `aborted` | 这一轮被中止，例如用户点了停止，或调用了 `Conversation.Abort`。排队中的输入如果被中止操作撤回，也是这个原因 | 无 |
| `reset` | 这一轮运行期间对话被重置 | 无 |
| `interrupted` | 进程崩溃或被回收，把这一轮切断了 | 切断时在做什么，被切断了多少次 |
| `restart_limit` | 同一轮被连续切断的次数达到上限，不再重试 | 同上 |
| `turn_limit` | 工具调用的轮数达到 `MaxTurns` 上限 | 用了几轮 |
| `nothing_to_answer` | 上下文的最后不是用户消息或工具结果，模型没有需要回答的内容 | 无 |
| `faulted` | 负责这一轮的模型调用任务因意外的程序错误结束 | 错误信息 |
| `orphaned` | 负责这一轮的任务无法运行：任务定义找不到、任务版本太旧、迁移失败 | 具体是哪一种 |
| `run_failed` | 这一轮失败后，按设置把排队中的输入全部撤回 | 无 |
| `stale` | 一条排队中的写入已经过时。例如压缩摘要在排队期间，对话的上下文已经越过了它要接续的位置 | 无 |

**示例**：一条因为模型请求失败而得不到回答的输入。

```json
{
  "id": 3,
  "conversationId": 1,
  "type": "input",
  "status": "unanswered",
  "entry": 10,
  "reason": "model_error",
  "detail": "429 rate limit exceeded"
}
```

原因列表的定义在 `durable/harness/live.go:126`，写入的位置主要在 `durable/harness/generation.go`（这一轮的各种结束方式）和 `durable/harness/inbox.go:280`（撤回排队中的输入）。

对接子 agent 时会用到它：汇报任务等的就是子对话里那次提交的结果。`done` 表示可以汇报回答；`unanswered` 且原因是 `aborted` 表示子 agent 被停止，不汇报；其他原因表示子 agent 出了问题，把原因汇报给主 agent。

## 条目（`EntryRecord`）

### 条目的类型和字段

**示例**：PiG 测试中的三条真实条目（长文本已缩短）。

```json
{
  "id": 11,
  "conversationId": 1,
  "kind": "pi.assistant",
  "byTaskId": 9,
  "model": [
    {
      "role": "assistant",
      "content": [
        {
          "type": "toolCall",
          "id": "call-1",
          "name": "lookup",
          "arguments": {"n": 1}
        }
      ],
      "stopReason": "toolUse"
    }
  ]
}

{
  "id": 13,
  "conversationId": 1,
  "kind": "pi.tool-result",
  "byTaskId": 12,
  "model": [
    {
      "role": "toolResult",
      "toolCallId": "call-1",
      "toolName": "lookup",
      "content": [
        {"type": "text", "text": "record 1: ..."}
      ],
      "isError": false
    }
  ],
  "data": {"diagnostics": []}
}

{
  "id": 15,
  "conversationId": 1,
  "kind": "pi.assistant",
  "byTaskId": 14,
  "model": [
    {
      "role": "assistant",
      "content": [
        {"type": "text", "text": "done"}
      ],
      "stopReason": "stop"
    }
  ]
}
```

| 字段 | 何时出现 | 含义 |
| --- | --- | --- |
| `id` | 总是 | 条目编号。提交、压缩、编辑等其他记录用它指向这一条 |
| `conversationId` | 总是 | 这条条目属于哪个对话 |
| `kind` | 总是 | 条目类型。内置六种，见下表；扩展可以定义自己的类型 |
| `model` | 这条条目要给模型看内容时 | 发给模型看的内容，是一组消息。只给程序看、不给模型看的条目没有这个字段 |
| `data` | 这一类条目带有程序用的数据时 | 只给程序看的内容，不发给模型。内容随 `kind` 而定，见下表 |
| `head` | 这一条改变了“上下文从哪里开始”时 | 从这一条开始，模型上下文只包含这个编号及之后的条目，之前的条目不再发给模型。压缩条目用它指向第一条保留下来的条目，重置条目用它指向自己 |
| `edits` | 这一条要改写更早的条目时 | 对更早条目的修改，每项指定目标条目 `target` 和方式 `action`：`omit` 表示这一条不再发给模型，`replace` 表示发给模型的内容换成 `messages`。被改的条目本身不变 |
| `byTaskId` | 由任务写入时 | 写入这个条目的任务编号。用户提交直接写入的条目没有这个字段 |

| `kind` | `model` 的内容 | `data` 的内容 | 谁写入 |
| --- | --- | --- | --- |
| `pi.user` | 一条用户消息 | 没有 | 提交 |
| `pi.assistant` | 一条模型回答，可以包含文字和工具调用 | 没有 | 模型调用任务 |
| `pi.system` | 一条系统消息，由提示段落和工具列表拼出 | 没有 | 模型调用任务 |
| `pi.tool-result` | 一条工具结果 | `{"diagnostics": []}`，工具给出的诊断信息 | 工具调用任务 |
| `pi.compaction` | 一条用户消息，内容是摘要正文 | `{"reason": "threshold"}`，触发压缩的原因，另有 `manual`、`overflow` | 压缩任务 |
| `pi.reset` | 没有，或一条写着交接文字的用户消息 | 没有 | 对话重置 |

上面三种内置条目的示例省略了 `head` 和 `edits`，因为它们用不到。下面两条展示这两个字段。

**示例**：一条压缩摘要：第 9 条，摘要之后保留从它开始的条目。

```json
{
  "id": 9,
  "conversationId": 1,
  "kind": "pi.compaction",
  "model": [
    {
      "role": "user",
      "content": "（以下是之前对话的摘要）…",
      "timestamp": 0
    }
  ],
  "data": {
    "reason": "threshold"
  },
  "head": 9,
  "byTaskId": 8
}
```

**示例**：一条自定义的脱敏条目：它自己没有内容，只改写更早的两条。

```json
{
  "id": 16,
  "conversationId": 1,
  "kind": "app.redact",
  "edits": [
    {
      "target": 4,
      "action": "replace",
      "messages": [
        {
          "role": "user",
          "content": "（内容已脱敏）",
          "timestamp": 0
        }
      ]
    },
    {
      "target": 6,
      "action": "omit"
    }
  ],
  "byTaskId": 12
}
```

读法：之后请求模型时，第 4 条换成一段脱敏文字，第 6 条不再发送。第 4 条和第 6 条保存的内容不变，只是不再发给模型。

PiG 内置的模型调用、工具调用和压缩任务都不写 `edits`。它是留给扩展使用的，例如隐藏过期内容、把历史消息替换成摘要。

### pi.system 条目

答案分两层：在保存的记录里不能，在发给模型的内容里可以。

|  | 能不能出现在对话中间 | 原因 |
| --- | --- | --- |
| 保存的记录里 | 不能。只能追加在末尾 | 每次请求模型前，框架比较提示段落和工具列表有没有变化，有变化才在对话末尾追加一条 `pi.system`。已有的条目不会被挪动，也不会在两条旧条目之间插入新条目 |
| 发给模型的内容里 | 取决于模型 | 见下表 |

上下文是按条目顺序拼出来的一串消息，所以后追加的 `pi.system` 条目天然排在已有对话之后、模型下一次回答之前，也就是对话的中间。发请求时怎么处理它，由模型目录里的一项配置 `supportsMidConvoSystemMessages` 决定（`ai/transcript.go:422`）：

| 模型配置 | 发给模型的样子 |
| --- | --- |
| 支持对话中间的系统消息 | 原样放在它所在的位置。模型会在对话中途看到这条系统消息 |
| 不支持 | 把所有系统消息合并成一条，放在最前面，其余位置的系统消息去掉。合并后的那一条反映各个段落的最新值和最新的工具列表 |

**示例**：第 3 条是开场的系统消息，第 8 条是后来追加的系统消息。两种配置下发给模型的内容。

```text
保存的记录：   3(pi.system)  4(user)  5(assistant)  7(user)  8(pi.system)  9(assistant)

支持中间插入：  [system 3] [user 4] [assistant 5] [user 7] [system 8] [assistant 9]

不支持：        [system：3 和 8 合并后的结果] [user 4] [assistant 5] [user 7] [assistant 9]
```

这项配置是按模型逐个标注的，PiG 的模型目录里 Anthropic、OpenAI 的部分型号、DeepSeek 等都标为支持。选型时可以在 `ai/models_generated.go` 里查自己用的型号。

对记忆注入的影响：注入的文字每次不同，对话里就会每次多一条 `pi.system`。模型支持时，旧的注入内容会留在对话中间，占用上下文；不支持时，它们被合并掉，上下文不会因此变长。

## 任务（`TaskRecord`）

### 任务记录的字段

**示例**：一个正在运行的汇报任务。它刚被一条通知唤醒。

```json
{
  "id": 21,
  "conversationId": 1,
  "kind": "app.subagent-reporter",
  "version": 1,
  "input": {
    "name": "researcher",
    "conversationId": 2,
    "message": "调查 X",
    "followUp": false
  },
  "background": true,
  "abortRequested": false,
  "state": {
    "status": "running",
    "checkpoint": {
      "phase": "deliver"
    },
    "wake": {
      "reason": "signal",
      "signal": "pi.submission-settled",
      "key": "answered"
    }
  },
  "startedAt": 1765324800000
}
```

| 字段 | 何时出现 | 含义 |
| --- | --- | --- |
| `id` | 总是 | 任务编号。创建任务时分配。等待、中止、查询这个任务，都用它 |
| `conversationId` | 总是 | 任务属于哪个对话。它只能读写这个对话的条目 |
| `kind` | 总是 | 任务类型名。内置三种：`pi.generation` 模型调用、`pi.tool` 工具调用、`pi.compaction` 压缩 |
| `version` | 总是 | 创建任务时，任务定义的版本号。重启后如果定义的版本更高，先用迁移函数把 `input` 和 `checkpoint` 升级到新版本，再继续运行 |
| `input` | 总是 | 创建任务时的输入，运行期间一直保留 |
| `owner` | 只有子任务才有 | 上级任务的编号，例如 `{"owner": 22}`。没有这个字段的任务归对话所有；有这个字段的是子任务，归另一个任务所有 |
| `background` | 总是 | 是否为后台任务。后台任务不参与“对话是否空闲”的判断，对话被中止时也不会连带中止它 |
| `abortRequested` | 总是 | 是否收到过中止请求。任务每次提交新的进度之前都会检查它 |
| `abortReason` | 中止不是来自中止请求时 | 中止标记的来源。目前只有一个值 `restart`：创建它的程序已经重启，不再需要它的结果 |
| `abandonOnRestart` | 创建时设置过才有 | 创建它的程序重启后，是否放弃这个任务。不能重放的工具在执行中创建的任务，默认是 `true` |
| `state.status` | 总是 | `pending` 等待调度；`running` 正在执行；`waiting` 等其他任务结束；`sleeping` 等某个时刻或某个信号；`completing` 结果已定，等它创建的普通任务结束；`terminal` 已结束 |
| `state.checkpoint` | `pending`、`running`、`waiting`、`sleeping` | 检查点：下一次从哪个阶段继续，以及那个阶段需要的数据。内容由任务定义自己决定 |
| `state.wake` | 被唤醒后、提交新进度之前 | 为什么被唤醒，见下表 |
| `state.on`、`state.policy` | `waiting` | 在等哪些任务，以及它们结束时怎样处理：`allSettled` 全部结束后继续；`failFast` 同样等全部结束，但其中任何一个失败就中止其余的；`any` 任何一个结束就继续 |
| `state.until` | `sleeping` | 睡到哪个时刻，毫秒时间戳 |
| `state.signals` | `sleeping`，且指定了信号时 | 同时等待的信号。每项由信号名 `signal` 和键 `key` 组成，任一信号到达也会唤醒 |
| `state.outcome` | `completing`、`terminal` | 最终结果，见下表 |
| `memos` | 框架内部使用时 | 任务运行期间的小块暂存数据，例如已经送达、但任务还没读走的信号。任务结束后清除。不需要直接读写 |
| `startedAt`、`endedAt` | 第一次开始运行后；结束后 | 第一次开始运行的时刻、结束的时刻，毫秒时间戳 |
| `restarts` | 被打断过才有 | 连续被打断的次数。任务每提交一次新的进度就清零；达到上限后不再重试 |
| `trace`、`links` | 启用了链路追踪才有 | 追踪系统的上下文。不做追踪时可以忽略 |

| 对象 | 取值 | 含义 |
| --- | --- | --- |
| `wake.reason` | `time` | 睡到了指定时刻 |
|  | `expired` | 指定时刻到了，但等待的信号没有来 |
|  | `signal` | 收到了信号。此时还有 `wake.signal`（信号名）和 `wake.key`（键） |
|  | `tasks` | 等待的任务结束了。此时还有 `wake.ended`，是已结束任务的编号列表 |
| `outcome.status` | `completed` | 成功。`outcome.result` 是结果 |
|  | `failed` | 任务自己判定失败。`outcome.error` 是错误，含 `message` 和可选的 `detail` |
|  | `aborted` | 被中止。`outcome.reason` 可选 |
|  | `orphaned` | 无法继续：找不到任务定义，或者迁移失败。`outcome.reason` 必有，说明是哪一种 |
|  | `faulted` | 程序错误导致的结束，例如阶段函数抛出错误，或者结束时没有提交任何进度。`outcome.error` 必有 |

**示例**：一个正在等待的任务：等 22 号和 23 号任务都结束后，从 `report` 阶段继续。

```json
{
  "id": 21,
  "conversationId": 1,
  "kind": "app.subagent-reporter",
  "version": 1,
  "input": {
    "name": "researcher"
  },
  "background": true,
  "abortRequested": false,
  "state": {
    "status": "waiting",
    "checkpoint": {
      "phase": "report"
    },
    "on": [
      22,
      23
    ],
    "policy": "allSettled"
  },
  "startedAt": 1765324800000
}
```

**示例**：一个已经结束的任务：它自己判定失败。

```json
{
  "id": 21,
  "conversationId": 1,
  "kind": "app.subagent-reporter",
  "version": 1,
  "input": {
    "name": "researcher"
  },
  "background": true,
  "abortRequested": false,
  "state": {
    "status": "terminal",
    "outcome": {
      "status": "failed",
      "error": {
        "message": "子 agent 没有回答",
        "detail": {
          "reason": "model_error"
        }
      }
    }
  },
  "startedAt": 1765324800000,
  "endedAt": 1765324830000
}
```

`sleeping` 状态的写法是在 `state` 里用 `until` 给出时刻，用 `signals` 列出等待的信号，例如 `{"signal": "pi.submission-settled", "key": "answered"}`。

### 定义一种任务

内置的三种任务已经覆盖了模型调用、工具调用和压缩。当你需要“在后台持续做一件事，并且崩溃后能继续”时，就要定义自己的任务。任务由阶段组成，每个阶段是一个函数。

**示例**：子 agent 示例里的“汇报”任务。它给子 agent 发一条消息，等它回答，再把回答汇报给主 agent。

```go
reporter := durable.DefineTask(durable.TaskDefinition[reporterInput, reporterState, durable.JsonValue, any]{
    Name:    "app.subagent-reporter",
    Version: 1,
    Initial: func(reporterInput) reporterState { return reporterState{Phase: "deliver"} },
    Phases: map[string]durable.PhaseHandler[reporterInput, reporterState, durable.JsonValue, any]{
        // 阶段一：发送消息并等待回答
        "deliver": func(ctx context.Context, task reporterRunning, runtime reporterRuntime) error {
            subagent, err := runtime.Conversation(ctx, task.Input.ConversationId)
            ...
            submission, err := subagent.Submit(ctx, durable.SubmissionDraft{...})
            settled, err := submission.Wait(ctx)
            ...
        },
        // 阶段二：把结果汇报给主 agent
        "report": func(ctx context.Context, task reporterRunning, runtime reporterRuntime) error {
            ...
        },
    },
    Abort: func(ctx context.Context, task reporterRunning, runtime reporterRuntime) error {
        ...
    },
})
```

| 字段 | 含义 |
| --- | --- |
| `Name` / `Version` | 任务类型名和版本号 |
| `Initial` | 由输入生成初始检查点 |
| `Phases` | 阶段名到处理函数的映射。调度器按检查点里的阶段名调用对应的函数 |
| `Abort` | 任务被中止时调用的函数 |

一个阶段函数结束时，通过 `runtime.Commit` 返回任务的下一个状态：带着新检查点继续运行、等待其他任务、睡到某个时间，或者结束并给出结果。

## 文档（`DocumentRecord`）

### 文档是干什么的

durable 里的记录分两类。对话、提交、条目、任务这四种记录写入后内容就固定了，只会不断追加。只有**文档**是可以在原地修改的状态。

|  | 记录（对话、提交、条目、任务） | 文档 |
| --- | --- | --- |
| 能不能修改 | 不能。只会追加新的 | 能。可以随时改它的值 |
| 适合放什么 | 发生过的事情：谁说了什么、哪次运行做到了哪一步 | 现在的状态：当前是否在运行、排队的有几条、用量是多少 |
| 例子 | 第 15 条：模型回答“done” | `pi.live`：这个对话现在正在运行，是第 2 轮工具调用 |

所以文档解决的问题是：有一份会频繁变化的状态，需要在进程崩溃后还能读回来，并且和记录的写入保持一致。例如“当前这轮运行收到了哪些输入”，必须在和写入条目同一次提交里更新，否则崩溃后可能对不上。把这类状态也放进数据库，并且只能通过提交来修改，就得到了文档。

修改文档时不用每次重写整份值。存储里是“一份完整的值，后面跟一串修改”。每次修改只追加一条改动，比如“把 `run.turns` 设为 3”。积累的修改多了，或者到达你指定的条件，才重新保存一份完整的值。模型输出文字时每个片段都会更新一次状态，这种方式可以避免每来一个片段就重写一遍全部内容。

### 内置的文档

文档既有内置的，也可以自己定义。PiG 的执行框架自己就定义了七份，它们和自定义文档用的是同一套机制：

| 名字 | 范围 | 保存什么 | 谁会用到它 |
| --- | --- | --- | --- |
| `pi.live` | 每个对话一份 | 当前运行的状态：是否在运行、这一轮的输入、正在执行的模型调用和工具、进行中的压缩、上一次失败的原因 | 界面展示进度；判断对话是否在忙 |
| `pi.inbox` | 每个对话一份 | 排队中、还没放进对话的提交 | 框架内部使用 |
| `pi.agent` | 每个对话一份，保留历史 | 这个对话自己的配置：模型、思考等级、扩展、指令、工作目录、最大轮数、压缩设置 | 调用 `Conversation.Configure` 时修改的就是它 |
| `pi.usage` | 每个对话一份 | 这个对话的 token 用量，按模型和按工具分别统计 | 用量统计和展示 |
| `pi.provider` | 每个对话一份 | 提供给模型服务商的会话标识 | 框架内部使用 |
| `pi.codemode.run``pi.codemode.journal` | 每个代码模式任务一份 | 一次代码模式调用的启动数据和执行记录 | 代码模式：调用中途崩溃后可以接着执行 |
| `pi.codemode.store` | 每个对话一份，保留历史 | 代码模式的脚本用 `store()` 保存的值 | 代码模式 |

这些内置文档通常不需要直接修改，框架会维护它们。读取是常见的用法，例如子 agent 示例读取子对话的 `pi.live` 来判断它是否在工作。读取用 `durable.Snapshot`，要持续跟随变化用 `Watch`。

自己需要的状态则要自己定义文档，例如子 agent 名单。PiG 的示例给自定义文档取名时用 `app.` 开头，这样一眼能看出它是应用自己的文档，不会和内置的混淆。

### 文档的记录

文档的记录只说明“有这样一份文档，它属于谁”。它的当前内容另外保存，可以修改，保存方式是“一份完整值加一串修改”。

**示例**：1 号对话的 `pi.live` 文档的记录。

```json
{
  "id": 5,
  "kind": "pi.live",
  "createdAt": 41,
  "scope": {
    "kind": "conversation",
    "conversationId": 1
  },
  "history": "latest",
  "fork": "initial"
}
```

读法：这是 5 号文档，是 1 号对话的 `pi.live`，只保留当前值。对话分叉时，新对话的这份文档从初始值开始，因为“正在运行”这类状态不应该带到新对话里。

| 字段 | 何时出现 | 含义 |
| --- | --- | --- |
| `id` | 总是 | 这份文档的编号。同一份文档被删除后重新创建，会得到新的编号 |
| `kind` | 总是 | 文档类型名，即定义文档时取的名字 |
| `key` | 成组的文档才有 | 同一类型下这一份的名字。例如每个任务一份的文档，用任务编号区分。`pi.live` 这类每个对话只有一份的文档没有这个字段 |
| `createdAt` | 总是 | 创建这份文档的那次提交的序号 |
| `retiredAt` | 这份文档被替换或删除后 | 结束这份文档的那次提交的序号。当前有效的文档没有这个字段 |
| `scope` | 总是 | 文档属于谁，见下表 |
| `history` | 只有对话范围内的文档 | `latest` 只保留当前值；`rewindable` 保留历史，可以读取过去某个时间点的值 |
| `fork` | 只有对话范围内的文档 | 对话分叉出新对话时，新对话的这份文档怎样初始化：`current` 复制父对话当前的值；`asOf` 复制父对话在分叉点的值，只有 `rewindable` 的文档可以用；`initial` 使用定义里的初始值 |

| `scope.kind` | 其他字段 | 含义 |
| --- | --- | --- |
| `session` | 无 | 整个存储只有一份 |
| `conversation` | `conversationId` | 每个对话一份，或者每个对话一组 |
| `task` | `taskId` | 每个任务一份，或者每个任务一组 |

**示例**：任务 21 的一份成组文档。同类的其他文档用不同的 `key` 区分。

```json
{
  "id": 12,
  "kind": "pi.tool.nested-call",
  "key": "call-1",
  "createdAt": 60,
  "scope": {
    "kind": "task",
    "taskId": 21
  }
}
```

读法：这是 12 号文档，属于 21 号任务，是 `pi.tool.nested-call` 这组文档里 `key` 为 `call-1` 的那一份。任务范围内的文档没有 `history` 和 `fork`，因为分叉只会发生在对话上。

五种记录的逐字段说明，可以直接对照 `durable/types.go` 里每个字段上方的注释阅读。

### 定义一份文档

定义时需要给出名字、版本、初始值，以及“什么情况下保存一份完整值”的规则。

**示例**：PiG 子 agent 示例里记录子 agent 名单的文档（`durable/examples/background_subagents_example_test.go:57`）。

```go
subagentsDoc := durable.DefineDoc(durable.DocDefinition[subagentsState]{
    Kind: "app.subagents", Version: 1,
    Initial: func() subagentsState {
        return subagentsState{Agents: map[string]subagentRecord{}, Reporters: map[string]durable.TaskId{}}
    },
    CheckpointWhen: func(subagentsState, []durable.Op, durable.CheckpointInfo) bool { return false },
    Scope:          durable.ScopeConversation,
    History:        durable.HistoryLatest,
    Fork:           durable.ForkInitial,
})
```

| 字段 | 含义 |
| --- | --- |
| `Kind` / `Version` | 类型名和版本号。结构变化时版本号加一，并提供迁移函数 |
| `Initial` | 初始值 |
| `CheckpointWhen` | 返回 true 表示这次修改保存为完整值。必须提供 |
| `Scope` | 每个对话一份、每个任务一份，或整个存储一份 |
| `History` | 只留当前值，或保留历史 |
| `Fork` | 对话分叉时，新对话的这份文档怎样初始化 |

读写文档必须在一个提交里进行：用 `durable.TxDoc` 取得草稿句柄，再用它的 `Set`、`Delete`、`Object`、`Array` 等方法修改。只需要读取时用 `durable.Snapshot`。

## 扩展（`Extension`）

扩展是把一组代码装进 durable 的容器。对话通过名字选择启用哪些扩展，被启用扩展里的工具、提示段落、钩子、包装才会在这个对话里生效。

理解扩展要先分清两层。durable 自己只带三种内置任务：模型调用 `pi.generation`、工具调用 `pi.tool`、压缩 `pi.compaction`，它们决定了一轮运行怎样进行。扩展不能替换这三种任务，只能在它们周围挂上自己的东西。PiG 示例里的子 agent、记忆，都是以扩展的形式实现的。

### 扩展的字段

扩展（`durable.Extension`，`durable/harness_types.go:528`）一共六个字段，填几个都可以。一个扩展可以同时提供工具、段落、钩子、包装和任务。

| 字段 | 放什么 | 改变了框架的什么 | 何时生效 |
| --- | --- | --- | --- |
| `Name` | 字符串 | 对话按这个名字选择扩展。注册表也按它区分扩展：安装同名的扩展会替换原来的那个 | 总是 |
| `Tools` | 工具列表 | 增加模型可以调用的工具 | 对话启用了这个扩展 |
| `Sections` | 提示段落列表 | 在系统提示里增加段落 | 对话启用了这个扩展 |
| `Hooks` | 钩子列表。每项写明挂在哪种任务上，以及各时刻的函数 | 在内置任务运行的固定时刻插入逻辑，可以改写流程 | 对话启用了这个扩展 |
| `Wraps` | 包装列表。每项写明针对哪个工具或哪个段落，以及替换函数 | 替换别的扩展的工具或段落的执行函数 | 对话启用了这个扩展 |
| `Tasks` | 自定义任务类型的列表 | 增加一种可以崩溃恢复的任务 | 注册之后一直生效，与对话是否启用这个扩展无关 |
| `Namespace` | 一组信息：名字、一句话描述、使用说明 | 在“写代码调用工具”的模式下，把这个扩展的工具作为一组介绍给模型 | 对话启用了这个扩展 |

`Tasks` 是唯一不随对话启用的成员。原因是任务可能跨越进程重启：旧任务必须始终能找到自己的定义。相应地，任务名在整个注册表内不能重复，重名时安装会失败。工具名和段落名只需要在同一个扩展内不重复；两个扩展提供同名工具时，后启用的那个生效。

### 各类成员分别干预什么

| 成员 | 干预的是什么 | 框架什么时候用到它 | 能否改变内置流程 |
| --- | --- | --- | --- |
| 工具 `Tools` | 模型能做的动作 | 每次请求时把工具列表发给模型。模型调用工具时，框架为每次调用创建一个 `pi.tool` 任务，由它执行工具的 `Execute` | 不能，只能增加新的动作 |
| 提示段落 `Sections` | 模型读到的系统提示 | 每次请求模型之前，逐个执行段落的 `Render`，把结果放进系统提示 | 不能，只改变模型读到的文字 |
| 钩子 `Hooks` | 内置任务运行中的若干固定时刻 | 运行到某个时刻时，框架调用对话启用的扩展在这个时刻登记的函数 | 能。可以改写请求、改参数、拦截工具、替换结果、要求模型继续回答 |
| 包装 `Wraps` | 别的扩展的工具或段落 | 框架组装工具列表和段落列表时，先用包装函数换掉原来的对象 | 能。被包装的工具或段落的执行函数被替换 |
| 自定义任务 `Tasks` | 在流程之外增加一段可以恢复的工作 | 有代码创建了这种任务之后，调度器按检查点里的阶段名调用对应的函数 | 不直接干预。它与内置任务并行运行，通过提交、信号和文档与它们协作 |

可以这样记：工具是给模型新动作，提示段落是给模型新信息，钩子是在内置流程的固定位置插入检查或改写，包装是替换别人的一段实现，自定义任务是在流程之外增加一段可恢复的工作。

### 提示段落

提示段落（`durable.PromptSection`，`durable/harness_types.go:471`）是一段文字，放在系统提示里，每次请求模型前重新生成一遍。它适合放每次都可能不一样的内容：当前时间、工作目录、与本次提问相关的记忆、项目约定、当前处于什么模式。

#### 框架怎样使用提示段落

1. 每次请求模型之前，框架按顺序执行这个对话启用的全部段落。每个段落返回一段文字，或者返回空表示这次不带这个段落。
1. 框架把结果和对话里已经显示给模型的段落比较。
1. 完全相同：什么都不做，这次请求直接使用已有的系统消息。
1. 有变化：在对话末尾追加一条 `pi.system` 条目，只写入变化的部分。

所以“每次重新生成”不等于“每次多一条记录”，只有内容变了才会写入。某个段落执行出错时，框架沿用这个段落上一次显示的文字。

#### 示例：两个段落，以及它们在系统提示里的样子

```go
// 段落一：当前工作目录
cwd := harness.Section("cwd", func(ctx context.Context, input durable.PromptInput) (*string, error) {
    if input.Env == nil {
        return nil, nil // 没有配置执行环境时，不带这个段落
    }
    directory := input.Env.Cwd()
    return &directory, nil
})

// 段落二：当前处于计划模式
planMode := harness.Section("plan_mode", func(ctx context.Context, input durable.PromptInput) (*string, error) {
    text := "You are in plan mode. Read the code, then call submit_plan. Change nothing."
    return &text, nil
})

plan := &durable.Extension{
    Name:     "plan",
    Tools:    []*durable.ToolRegistration{submitPlan},
    Sections: []*durable.PromptSection{planMode},
}
```

```text
<cwd>
/repo
</cwd>

<plan_mode>
You are in plan mode. Read the code, then call submit_plan. Change nothing.
</plan_mode>
```

第二次请求时，如果工作目录没变、仍然处于计划模式，这两段文字和上次相同，框架不会追加新的条目。

#### 字段的含义

| 字段 | 含义 |
| --- | --- |
| `Key` | 段落名。必须以小写字母开头，后面只能用小写字母、数字、下划线、连字符。同一个扩展里不能重名 |
| `Render` | 每次请求前执行的函数。返回要显示的文字；返回 `nil` 表示这次不带这个段落 |
| `Tag` | 默认把文字包成 `…`。设为 `false` 时不加标签 |
| `PromptInput.ConversationId` | 当前对话的编号 |
| `PromptInput.Agent` | 当前对话的完整配置：启用了哪些扩展、提供哪些工具、使用哪个模型 |
| `PromptInput.Env` | 执行环境，可以从中取工作目录等信息。没有配置环境时为空 |
| `PromptInput.Shown` | 目前显示给模型的各个段落的文字 |
| `PromptInput.Read` | 读取文档的句柄，用来在段落里读取状态，例如记忆或当前模式 |

段落的结果作为 `pi.system` 条目保存在对话里。它出现在什么位置、不支持对话中间系统消息的模型怎样处理，见“条目”一章。

### 钩子

钩子是在内置任务运行的固定时刻被框架调用的函数。它相当于在内置流程的前后插入一段逻辑。提示段落只改变模型读到的文字，钩子可以改变流程本身。

钩子按“挂在哪种任务上”分组，用 `harness.Hook(任务, 处理函数集合)` 登记。没有设置的钩子不会运行。同一个时刻有多个扩展登记了钩子时，按扩展的启用顺序依次运行。

#### 模型调用 pi.generation 的钩子 GenerationHooks

| 钩子 | 运行时刻 | 能做什么 |
| --- | --- | --- |
| `BeforeRequest` | 每次请求模型之前，包括崩溃恢复后的重试 | 替换这一次请求的消息列表，只影响这一次请求 |
| `BeforeProviderRequest` | 请求体已经按模型服务商的格式组装好、还没有发出时 | 替换请求体，适合添加某个服务商特有的参数 |
| `AfterResponse` | 收到模型的完整回答之后 | 只能观察和记录，不能修改回答 |
| `OnYield` | 模型给出最终回答时 | 要求继续：追加一条用户消息，让模型接着回答。第一个给出结果的钩子生效 |
| `AfterTools` | 这一轮的工具调用全部结束后 | 可以要求创建任务，由任务决定这一轮是否结束 |
| `AfterRun` | 一轮运行回答完之后 | 可以要求创建任务。这些任务结束之前，这一轮不算结束 |

#### 工具调用 pi.tool 的钩子 ToolHooks

| 钩子 | 运行时刻 | 能做什么 |
| --- | --- | --- |
| `BeforeTool` | 工具执行之前 | 三种结果：用新的参数替换原参数；阻止这次调用，并把一段文字作为结果返回给模型；让这次调用暂停，等到某个时刻或某个信号 |
| `AfterTool` | 工具执行之后、结果写入对话之前 | 替换结果 |

#### 压缩 pi.compaction 的钩子 CompactionHooks

| 钩子 | 运行时刻 | 能做什么 |
| --- | --- | --- |
| `BeforeCompact` | 选定切分点之后、生成摘要之前 | 放弃这次压缩；或者直接提供摘要，不再请求模型 |

钩子里可以做的事（`HookApi`）：读取文档和条目；得到当前任务和对话的编号；读写当前任务的 `memos`；读取信号；取当前时间。钩子不能直接写入文档或条目。需要写入时，用 `AfterTools`、`AfterRun` 或 `OnYield` 要求创建一个任务，由任务去写。

#### 示例：拦截危险工具，并要求模型重新检查回答

```go
// 危险工具的名单
dangerous := map[string]bool{"bash": true, "write": true}

// 扩展一：工具执行前拦截危险操作
permissions := &durable.Extension{
    Name: "permissions",
    Hooks: []durable.HookRegistration{
        harness.Hook(harness.ToolTask, &harness.ToolHooks{
            BeforeTool: func(ctx context.Context, call harness.ToolHookCall, api harness.HookApi) (*harness.BeforeToolResult, error) {
                if dangerous[call.Name] {
                    // 阻止执行，这段文字作为工具结果返回给模型
                    return &harness.BeforeToolResult{Block: new("Needs approval")}, nil
                }
                return nil, nil // 不干预
            },
        }),
    },
}

// 扩展二：最终回答不完整时，让模型继续
reviewer := &durable.Extension{
    Name: "reviewer",
    Hooks: []durable.HookRegistration{
        harness.Hook(harness.GenerationTask, &harness.GenerationHooks{
            OnYield: func(ctx context.Context, answer ai.AssistantMessage, api harness.HookApi) (harness.YieldResult, error) {
                if strings.Contains(assistantText(answer), "done") {
                    return nil, nil // 回答已经完整，接受它
                }
                // 追加一条用户消息，模型接着回答
                return &harness.YieldContinue{Continue: ai.UserText(`Look again for anything you missed. Say "done" when there is nothing left.`)}, nil
            },
        }),
    },
}
```

第一段在每次工具执行之前运行：如果调用的工具在危险名单里，就阻止执行，模型会收到“需要审批”这几个字作为工具结果。第二段在模型给出最终回答时运行：回答里没有“完成”二字，就追加一条用户消息，让模型继续。它们都来自 PiG 的示例（`durable/examples/spec_usage_upstream_test.go:124`、`durable/examples/agent_examples_test.go:280`）。

### 包装

包装用来给别的扩展的工具或提示段落换一层实现，例如记录每次工具调用的耗时，而不必修改那个扩展。只有启用了包装所在扩展的对话，才会应用这个包装。

| 构造函数 | 参数 | 含义 |
| --- | --- | --- |
| `harness.WrapTool` | 一个工具对象、替换函数 | 按这个工具对象的名字，找到要包装的工具。替换函数收到原来的工具对象，返回一个新的工具对象。通常复制原对象，只替换其中的 `Execute` |
| `harness.WrapSection` | 段落名、替换函数 | 替换函数收到原来的段落对象，返回一个新的段落对象 |

**示例**：给 `bash` 工具加上耗时统计（`durable/examples/spec_usage_upstream_test.go:147`）。

```go
// bashTool 是前面已经定义好的 bash 工具对象
timing := &durable.Extension{
    Name: "timing",
    Wraps: []durable.Wrap{
        harness.WrapTool(bashTool, func(tool *durable.ToolRegistration) *durable.ToolRegistration {
            wrapped := *tool // 复制原工具，只替换执行函数
            wrapped.Execute = func(ctx context.Context, args any, api durable.ToolExecutionApi) (durable.ToolExecutionResult, error) {
                start := time.Now()
                defer func() { metrics.record("bash", time.Since(start).Milliseconds()) }()
                return tool.Execute(ctx, args, api) // 仍然执行原来的工具
            }
            return &wrapped
        }),
    },
}
```

包装函数在组装阶段运行，只能做纯计算：它不能暂停，也不能发起提交。

### 自定义任务

自定义任务是一段可以崩溃恢复的工作。它不挂在内置流程的某个时刻，而是独立运行的：由工具、钩子或另一个任务创建，由调度器驱动，可以运行很久，进程重启后从上次的检查点继续。

模型调用和工具调用都要求代码一直在运行。下面这些情况用自定义任务：

- 需要在后台长期做一件事，例如等待子 agent 的回答再汇报。
- 需要等待一个不知道何时到来的外部事件，例如等用户回答一个问题。
- 需要在一轮运行结束之后继续处理，例如提取并保存这一轮的记忆。

#### 框架怎样运行一个任务

1. 有代码创建任务，给出任务类型名和输入 `input`。
1. 框架调用定义里的 `Initial`，由输入算出第一个检查点，保存为一条任务记录。
1. 调度器读取这条记录，按检查点里的 `phase` 找到 `Phases` 里对应的函数并调用它。
1. 阶段函数结束时，通过 `runtime.Commit` 返回任务的下一个状态。下一个状态有四种：带新检查点继续下一个阶段；等待其他任务；睡到某个时刻或某个信号；结束并给出结果。
1. 崩溃后重启，调度器看到还没结束的任务记录，从第 3 步继续。

阶段函数每次被调用，都必须提交新的进度，否则任务会因为“没有进展”而结束。所以阶段函数要写成“做一件事，提交，返回”。等待要靠提交一个睡眠或等待的状态来实现，不能在函数里停住。

#### 定义的字段 TaskDefinition

| 字段 | 含义 |
| --- | --- |
| `Name` | 任务类型名，保存在任务记录的 `kind` 里。调度器按它找到这个定义 |
| `Version` | 定义的版本号，保存在任务记录的 `version` 里 |
| `Initial` | 由输入算出第一个检查点的函数 |
| `Phases` | 阶段名到处理函数的映射。检查点的 `phase` 是哪个名字，就调用哪个函数 |
| `Abort` | 任务被中止时调用的函数。它必须提交一个结束状态 |
| `Migrate` | 版本升级后，把旧版本保存的输入和检查点转换成新版本的函数。可以不提供 |
| `Hooks` | 这个任务自己允许挂哪一类钩子。不需要时留空 |

#### 示例：向用户提问，并等待回答

这个任务把问题交给界面显示，然后进入睡眠，直到收到回答的信号，或者四小时后超时。睡眠期间不占用进程。

```go
// 任务的输入、检查点和结果
type askInput struct {
    Question string `json:"question"`
}
type askState struct {
    Phase string `json:"phase"`
}
type askResult struct {
    Answer *string `json:"answer"`
}

type askRuntime = durable.TaskRuntime[askInput, askState, askResult, any]
type askTask = durable.RunningTask[askInput, askState, askResult]
type askNext = durable.NextTaskState[askState, askResult]

askPerson := durable.DefineTask(durable.TaskDefinition[askInput, askState, askResult, any]{
    Name:    "example.ask-person",
    Version: 1,
    Initial: func(askInput) askState { return askState{Phase: "ask"} },
    Phases: map[string]durable.PhaseHandler[askInput, askState, askResult, any]{
        // 阶段一：把问题交给界面显示，然后进入睡眠
        "ask": func(ctx context.Context, task askTask, runtime askRuntime) error {
            showQuestion(runtime.TaskId(), task.Input.Question)
            return runtime.Commit(ctx, func(durable.Tx, askTask) (*askNext, error) {
                until := runtime.Now() + 4*60*60*1000
                return &askNext{
                    Status:     durable.TaskSleeping,
                    Checkpoint: &askState{Phase: "answered"}, // 醒来后从这个阶段继续
                    Signals:    []durable.SignalKey{answerSignal.Key("answer")},
                    Until:      &until, // 最长等四个小时
                }, nil
            })
        },
        // 阶段二：被唤醒后读取回答，结束任务
        "answered": func(ctx context.Context, task askTask, runtime askRuntime) error {
            state, err := durable.ReadSignal(ctx, runtime, answerSignal, "answer")
            if err != nil {
                return err
            }
            var answer *string
            if state != nil && state.Kind == durable.SignalStateValue {
                answer = &state.Value.Text
            }
            return runtime.Commit(ctx, func(durable.Tx, askTask) (*askNext, error) {
                return &askNext{
                    Status:  durable.TaskTerminal,
                    Outcome: &durable.TaskOutcome[askResult]{Status: durable.OutcomeCompleted, Result: &askResult{Answer: answer}},
                }, nil
            })
        },
    },
    // 被中止时：直接结束
    Abort: func(ctx context.Context, task askTask, runtime askRuntime) error {
        return runtime.Commit(ctx, func(durable.Tx, askTask) (*askNext, error) {
            return &askNext{Status: durable.TaskTerminal, Outcome: &durable.TaskOutcome[askResult]{Status: durable.OutcomeAborted}}, nil
        })
    },
})
```

读法：任务被创建后先进入 `ask` 阶段，把问题登记到待回答列表里，然后提交一个睡眠状态：下一个阶段是 `answered`，同时等待信号 `example.answer` 和一个四小时的期限。信号到达或期限到了，任务被唤醒，从 `answered` 阶段继续，读取信号里的回答并结束。创建任务的一方等待这个任务结束，读取它的结果。

怎样创建任务、任务记录的各个字段，见“任务”一章。后台子 agent 的完整用法，见“后台子 agent”一章。

### 钩子和自定义任务的分工

钩子负责“什么时候”和“要不要做”，自定义任务负责“做”。两者通常配合使用，而不是互相替代。

以“一轮运行结束后提取并保存记忆”为例：钩子能在一轮结束时被调用，也能读到这一轮的对话记录，但钩子的接口 `HookApi` 只有读取操作，没有提交操作，所以钩子自己保存不了任何东西。`AfterRun` 的返回值是 `*HookTasks`，也就是“要创建哪些任务”。真正提取和保存，由钩子指定的任务完成。

|  | 钩子  Hooks | 自定义任务  Tasks |
| --- | --- | --- |
| 什么时候运行 | 只能挂在内置流程的固定时刻，例如请求模型之前、工具执行之后、一轮结束之后 | 被创建之后才运行。可以由钩子、工具或另一个任务创建，也可以在后台运行 |
| 能读写什么 | 能读对话记录、文档、备忘和信号；能修改正在处理的对象，例如请求内容、工具参数、工具结果 | 能提交写入：追加条目、修改文档、创建子对话和子任务 |
| 能否调用模型 | 能，通过 `api.Models()`。调用期间整个流程都在等它 | 能。可以放在后台任务里调用，不阻塞对话 |
| 能否等待 | 自己不能等待 | 能：可以睡眠到某个时刻，也可以等待信号，等待期间不占用进程 |
| 中途崩溃 | 没有记录。任务创建之前的崩溃，会让钩子重新被调用一次 | 有记录，重启后从上一个检查点继续 |
| 能写入什么 | 只有备忘（memos），供钩子和任务之间传递少量数据 | 条目、文档、备忘，以及新的对话和任务 |

**备忘（memos）是什么。**备忘是挂在一次任务运行上的少量具名数据，保存在任务记录的 `memos` 字段里，结构是“名字 → JSON 值”。任务在运行、睡眠或暂停等待期间，备忘一直保留；任务结束后，备忘被清除。读写各有一个方法：

| 方法 | 作用 |
| --- | --- |
| `Memo(ctx, name)` | 按名字读取一个备忘，没有时返回“不存在” |
| `MemoCandidate(ctx, name, candidate)` | 写入一个备忘，但只有这个名字还没有备忘时才写入；已经有备忘时，不写入，返回已有的那个。也就是说，先写入的为准 |

“先写入的为准”是备忘的关键：同一段代码崩溃后重新执行，再次写入时拿回的是上一次写入的值，所以不会产生两份。它用来记住“这件事已经做过”，例如一个已经发到外部的请求的编号。

**示例**：一个工具先在外部启动一个任务，然后暂停等待它完成（`durable/examples/tool_polls_example_test.go:79`，略有删减）。启动外部任务之前，先用备忘记下它的编号。如果进程在启动之后、第一次暂停之前崩溃，工具重新执行时读到的还是同一个编号，就不会再启动第二个。

```go
id := checkpoint.Id
if id == "" {
    // 第一次执行：先生成一个编号写进备忘，再用它启动外部任务
    key, err := api.MemoCandidate(ctx, "job.key", uuid.NewString())
    if err != nil {
        return durable.ToolExecutionResult{}, err
    }
    id = startJob(key.(string))
}
// 之后暂停等待；重新执行时从检查点里读回 id，不再进入上面的分支
```

暂停期间，这个工具的任务记录大致如下（示意，省略了其他字段）：

```json
{
  "kind": "pi.tool",
  "state": {"status": "sleeping"},
  "memos": {
    "job.key": "6f1c0e2a-9d3b-4d55-a7c8-2b9e1f0a3c11"
  }
}
```

备忘和任务状态（checkpoint）的区别：状态由任务自己在提交时更新，每次提交整体替换；备忘按名字写入，重复写入不会覆盖已有的值。信号也用备忘实现：信号送达一个睡眠中的任务后，信号的值保存在这个任务的备忘里，直到任务被它唤醒。

**示例**：改写自 `durable/examples/tests_after_edits_example_test.go:129`。原来的例子是在修改文件之后运行测试，这里换成提取记忆，任务的内部实现省略。

```go
memoryExtension := &durable.Extension{
    Name:  "memory",
    Tasks: []durable.AnyTask{saveMemoryTask.Erased()},
    Hooks: []durable.HookRegistration{
        harness.Hook(harness.GenerationTask, &harness.GenerationHooks{
            // 钩子：一轮结束后被调用，判断这一轮要不要提取记忆
            AfterRun: func(ctx context.Context, run harness.RunSummary, api harness.HookApi) (*harness.HookTasks, error) {
                // 读取这一轮的对话记录
                page, err := api.Entries(ctx, durable.EntryQuery{
                    MinEntryId: &run.First,
                    MaxEntryId: &run.Last,
                }, 1000, nil)
                if err != nil {
                    return nil, err
                }
                if !worthRemembering(page.Items) {
                    return nil, nil // 不需要，不创建任务
                }
                // 需要：创建一个任务，由它提取并保存
                return &harness.HookTasks{
                    Tasks: []harness.HookTask{
                        harness.HookTaskOf(saveMemoryTask, memoryInput{First: run.First, Last: run.Last}),
                    },
                }, nil
            },
        }),
    },
}
```

这个设计解决的是“只执行一次”的问题。钩子本身不做持久的工作，所以它被重复调用也没有副作用；钩子创建的任务会记在数据库里，重启之后继续执行，不会重复创建。源码里的说法是：任务创建之前崩溃，钩子会再被调用一次；任务一旦创建，这一轮里不会再创建第二次。

只做判断的事情用钩子就够了，例如拦截一次工具调用、修改发给模型的内容、决定要不要压缩。需要保存结果、长时间调用模型或者等待的事情，都要交给任务。

### 怎样划分扩展

框架不限制一个扩展里放什么。划分的依据是：这些内容要不要被单独开关。

- **总是配套使用的，放进同一个扩展。**例如子 agent 的工具和它依赖的汇报任务。关掉任务的定义，工具就无法工作。
- **可能单独启用的，拆成不同的扩展。**例如权限钩子应该对所有对话生效，而子 agent 只对部分对话开放。

| PiG 示例里的扩展 | 放了什么 | 位置 |
| --- | --- | --- |
| `subagent-tools` | 1 个工具和 2 个自定义任务 | `durable/examples/background_subagents_example_test.go:341` |
| `plan` | 1 个工具和 1 个提示段落 | `durable/examples/agent_examples_test.go:170` |
| `reviewer` | 1 个提示段落和 1 个钩子 | `durable/examples/agent_examples_test.go:280` |
| `permissions` | 只有钩子 | `durable/examples/spec_usage_upstream_test.go:124` |
| `timing` | 只有包装 | `durable/examples/spec_usage_upstream_test.go:147` |

### 注册和启用

扩展要经过三步才会起作用：

1. **注册。**把扩展安装到注册表里。注册表由宿主程序创建和持有。
1. **确定默认启用范围。**全局设置里的 `Extensions` 如果为空，每个对话默认启用全部已安装的扩展，按安装顺序。如果设置了，默认只启用列出的这些。
1. **按对话选择。**每个对话可以改写自己的启用范围。

**示例**：注册一个扩展，并设置某个对话启用哪些扩展。

```go
// 注册
registry := harness.CreateRegistry()
err := registry.Install(subagentTools)

// 写法一：给出完整的列表。这个对话只启用列出的两个扩展
err = conversation.Configure(ctx, harness.AgentChange{
    Extensions: harness.SetTo(harness.ExtensionChange{
        List: []*durable.Extension{memoryExtension, subagentTools},
    }),
})

// 写法二：在默认范围的基础上增减。这里是从默认范围里去掉一个扩展
err = conversation.Configure(ctx, harness.AgentChange{
    Extensions: harness.SetTo(harness.ExtensionChange{
        Edit: &harness.ExtensionEdit{Remove: []*durable.Extension{subagentTools}},
    }),
})
```

| 字段 | 含义 |
| --- | --- |
| `ExtensionChange.List` | 完整的启用列表。给出后，这个对话只启用列表里的扩展，顺序也以它为准 |
| `ExtensionChange.Edit.Add` | 在默认范围里加上这些扩展 |
| `ExtensionChange.Edit.Remove` | 从默认范围里去掉这些扩展 |

子 agent 示例用的就是写法二：创建子对话时去掉“子 agent 工具”这个扩展，子 agent 就不能再启动子 agent。

注册表里的内容可以在运行中更换：再次安装同名的扩展会原地替换它。内置的三种任务不属于任何扩展，不能被移除或替换。

### 自定义任务的恢复机制

自定义任务可以看作一种异步任务，但它和普通的异步任务有两点不同：一是任务的进度保存在数据库里，不在内存里；二是任务等待的时候不需要任何进程。它是靠“把任务写成状态机”做到的。

**任务是一个状态机。**定义一个任务，就是写出它的几个阶段，以及每个阶段要做的事：

- `Phases`：阶段名到处理函数的对应关系。一个阶段做完一件事，然后提交“下一个阶段是什么”。
- `Initial`：任务刚创建时的检查点，里面写明从哪个阶段开始。
- 检查点（checkpoint）：任务自己定义的一段数据，其中必须有一个 `phase` 字段。调度器每次运行任务时，读取检查点里的 `phase`，调用对应的处理函数。

处理函数只做两件事：执行当前阶段的工作，然后调用 `runtime.Commit` 提交下一个状态。下一个状态有三种：

| 提交的状态 | 调度器接下来做什么 |
| --- | --- |
| 新的检查点 | 接着运行新检查点里 `phase` 对应的处理函数 |
| 暂停：睡眠（`sleeping`）或等待（`waiting`） | 释放这次运行。到时间了，或者等到的子任务结束了，再从检查点继续 |
| 结束：带上结果 | 把任务记为已完成、失败或已中止 |

任务的工作结果和“下一步是什么”写在同一次提交里。所以一个阶段要么还没提交，要么已经完整提交，不会出现结果写了一半、下一步没记下来的情况。

**暂停期间不占用进程。**任务提交一个睡眠状态后，这次运行就结束了，内存里没有它的任何东西。数据库里只留着一条记录：

```json
{
  "kind": "app.save-memory",
  "input": {"first": 41, "last": 48},
  "state": {
    "status": "sleeping",
    "checkpoint": {"phase": "retry", "attempt": 2},
    "until": 1765430400000
  }
}
```

调度器记下最早的唤醒时间，到时间后把这条记录重新变成待运行，再从 `retry` 阶段继续。等待状态同理，它等的是几个子任务结束。

**崩溃后怎样恢复。**过程分四步：

1. 任务运行时，数据库里它的状态是 `running`。
1. 进程崩溃，内存里的运行消失。数据库里的记录不变，仍然是 `running`，检查点还是上一次提交时的值。
1. 重启后，调度器扫描所有未结束的任务，把状态为 `running` 的改回 `pending`，并把重启次数加一（`durable/harness/scheduler.go` 的 `Open`）。
1. 调度器安排这个任务运行，读取检查点里的 `phase`，从那个阶段重新开始。上一次提交之后、崩溃之前做的工作会重做一遍。

所以恢复的原则是：已提交的不重做，未提交的重做。重做可能产生重复的副作用，例如重复调用一次外部接口。任务需要自己处理这种情况，处理的办法就是前面讲的备忘：先把外部请求的编号写进备忘，再发请求。

**几种结束情况。**任务不一定都能恢复：

| 情况 | 结果 |
| --- | --- |
| 处理函数返回错误 | 任务结束，结果记为 `faulted`，意思是任务自身的代码出了错 |
| 连续重启的次数达到上限 `RestartLimit` | 任务结束。每次崩溃时任务正在运行，就计一次重启；任务提交了新的状态之后，计数清零 |
| 重启后，注册表里找不到这个任务的定义，或者定义的版本无法转换 | 任务停在待运行状态，既不运行也不结束。定义恢复之后，任务继续运行；如果这期间收到中止请求，任务结束，结果记为 `orphaned` |
| 收到中止请求 | 调用任务定义里的 `Abort` 函数，由它提交一个最终结果 |

“定义恢复之后继续”适用于两种情况：一种是新的代码版本去掉了某个任务的定义，而数据库里还有这种任务的记录；另一种是任务的版本号变了。`Migrate` 函数用来把旧版本的记录转换成当前版本。

这套机制不只用于崩溃恢复。子 agent 的后台运行、记忆提取、定时任务都建立在同一套任务和检查点之上，不需要为每一种情况各写一套恢复逻辑。

### 运行时增删工具

durable 没有一个单独的“加载工具”接口。每次请求模型之前，harness 都会重新计算这次请求提供哪些工具，入口是 `durable/harness/agent.go` 里的 `ResolveAgent`。计算分三步：先确定启用了哪些扩展，再收集这些扩展的工具，最后筛选出提供给模型的工具。对应地，改变工具列表也有三种办法。

| 办法 | 改什么 | 效果 | 适合的场景 |
| --- | --- | --- | --- |
| 启用或停用扩展 | `AgentChange.Extensions` | 扩展里的工具、提示段落、钩子、包装一起出现或消失 | 成组开关，例如计划模式、子 agent |
| 筛选工具 | `AgentChange.Tools`、`AgentChange.ModelTools` | 在已启用的工具里去掉几个，或者只留下几个 | 禁用个别工具；限定子 agent 只能用某几个工具 |
| 延迟加载 | 工具的 `Deferred` 字段，加上工具结果的 `Control.AddTools` | 工具已经注册，但先不提供给模型，用到时再加载 | 工具很多的时候，例如接入了多个 MCP 服务 |

**启用或停用扩展。**写法见上一节“注册和启用”。PiG 示例里有一个 `venv` 扩展（`durable/examples/spec_usage_upstream_test.go:160`），它注册了但不在默认启用范围里；给某个对话加上它之后（`durable/examples/spec_usage_upstream_test.go:391`），这个对话的工具里就多了一个 `bash`。

**筛选工具。**用 `AgentChange` 的 `Tools` 或 `ModelTools` 字段，值是 `harness.SetTo(harness.ToolChange{...})`。`ToolChange` 有三种写法：

| 写法 | 含义 |
| --- | --- |
| `List`：一份完整的工具列表 | 只使用列表里的工具，顺序以列表为准。空列表表示不使用任何工具 |
| `Edit.Remove`：要去掉的工具 | 在其余条件不变的基础上去掉这些工具 |
| `Edit.Add`：要加上的工具 | 只对 `ModelTools` 有效，用来加载延迟加载的工具。写在 `Tools` 里会被忽略 |

`Tools` 和 `ModelTools` 的区别：`Tools` 决定哪些工具可用；`ModelTools` 在可用的工具里再挑出提供给模型的。`ModelTools` 只会缩小范围，它没有列出的工具，其他工具和程序仍然可以调用。

**示例**：去掉一个工具，再恢复（`durable/examples/spec_usage_upstream_test.go:374`）。

```go
// 去掉 edit 工具
err = root.Configure(ctx, harness.AgentChange{
    Tools: harness.SetTo(harness.ToolChange{
        Edit: &harness.ToolEdit{Remove: []*durable.ToolRegistration{editTool}},
    }),
})

// 再去掉 bash 工具。筛选只保存最近一次去掉的名单，这一次会覆盖上一次，所以 edit 又可用了
err = root.Configure(ctx, harness.AgentChange{
    Tools: harness.SetTo(harness.ToolChange{
        Edit: &harness.ToolEdit{Remove: []*durable.ToolRegistration{bashTool}},
    }),
})

// 清除筛选，恢复为启用全部工具
err = root.Configure(ctx, harness.AgentChange{
    Tools: harness.Cleared[harness.ToolChange](),
})
```

**示例**：创建子对话时，只给它一个工具（`durable/examples/spec_usage_upstream_test.go:276`）。这里在工具的事务里调用 `harness.Configure`，创建子对话和配置子对话是同一次提交。

```go
child, err := tx.CreateConversation(durable.CreateConversationOptions{ /* 省略 */ })
return harness.Configure(tx, child.Id, harness.AgentChange{
    Model: harness.SetTo(haiku),
    Tools: harness.SetTo(harness.ToolChange{
        List: []*durable.ToolRegistration{readTool},
    }),
})
```

把工具筛选写进对话的配置后，这个对话的 `pi.agent` 文档大致是这样（示意）：

```json
{
  "tools": ["read"]
}
```

**延迟加载。**工具很多时，把一部分工具标为延迟加载，模型需要时再加载。过程分四步：

1. 定义工具时把 `Deferred` 设为 `true`。这样的工具算作可用，但不提供给模型。
1. 注册并启用 `tool_search` 扩展：`toolsearch.CreateExtension()`（`durable/toolsearch/toolsearch.go:140`）。
1. 模型调用 `tool_search`，参数是搜索词 `query` 和返回数量上限 `limit`（默认 8）。工具按名称、描述和参数说明做文本匹配。
1. 匹配到的工具写进这次结果的 `Control.AddTools`。这一轮工具执行结束时的提交把它们记入对话的配置，下一次请求时，模型就能看到这些工具。

**示例**：定义一个延迟加载的工具（`durable/toolsearch/toolsearch_test.go:79`）。

```go
githubGetIssue := harness.DefineTool(durable.ToolRegistration{
    Name:        "github_get_issue",
    Description: "Get an issue",
    Parameters:  parameters,
    Deferred:    true,
    Execute: func(ctx context.Context, args any, api durable.ToolExecutionApi) (durable.ToolExecutionResult, error) {
        // 省略
    },
})
```

**示例**：加载之后，对话的 `pi.agent` 文档大致是这样（示意）。`modelTools` 的 `add` 名单就是已经加载的延迟工具。

```json
{
  "modelTools": {
    "add": ["github_get_issue"]
  }
}
```

延迟加载有几条规则：

- 加载记录保存在对话里，重启之后仍然有效，压缩摘要之后也仍然有效。
- 延迟加载的工具只能通过 `ModelTools` 加载，也就是 `Edit.Add`、完整的列表，或者工具结果里的 `Control.AddTools`。在 `Tools` 里写 `Edit.Add` 不会加载它。
- 自己写的工具也可以加载工具：在返回的 `ToolExecutionResult` 里设置 `Control: &durable.ToolControl{AddTools: []string{"工具名"}}`。名单按名字记录，不检查注册表：现在还没有注册的工具，例如正在重新连接的 MCP 服务的工具，注册之后会被提供。
- 一轮里多次工具调用都要求加载时，按调用顺序合并成一份名单。

**什么时候生效。**三种办法有共同点：

- 配置保存在对话的 `pi.agent` 文档里，进程重启后不丢失。由任务拥有的子对话和分叉出的对话，开始时都带着一份父对话配置的副本。
- 改动在下一次请求模型时才生效。如果改动发生在一轮工具执行期间，要到这一轮结束时才生效。
- 调用方式有两种，区别在于是否已经在事务里，见下表。

| 调用方式 | 在哪里用 |
| --- | --- |
| `Conversation.Configure(ctx, change)` | 宿主程序里。它自己发起一次提交 |
| `harness.Configure(tx, conversationId, change)` | 已经在事务里的时候，例如工具的 `api.Commit` 里，或者任务提交的时候。可以在同一次提交里配置另一个对话 |

## 工具（`ToolRegistration`）

工具是模型可以调用的一个操作，例如读文件、查询记录、启动子 agent。每个工具都属于某个扩展。在 durable 里写一个工具，和写普通工具函数的差别主要在于：必须说明它在崩溃后能不能重新执行，并且通过一个固定的入口与 durable 交互。

### 工具的字段

工具的类型是 `ToolRegistration`（`durable/harness_types.go:412`）。与 agent loop 里的工具相比，多了三个与可恢复有关的字段。

**示例**：一个最简单的工具。

```go
tool := &durable.ToolRegistration{
    Name:        "lookup",
    Description: "按编号查询一条记录",
    Parameters: map[string]any{
        "type": "object",
        "properties": map[string]any{"n": map[string]any{"type": "integer"}},
        "required":   []any{"n"},
    },
    Replay: durable.ReplaySafe,
    Execute: func(ctx context.Context, args any, api durable.ToolExecutionApi) (durable.ToolExecutionResult, error) {
        n := args.(map[string]any)["n"].(float64)
        return textResult(fmt.Sprintf("record %d", int64(n))), nil
    },
}
```

| 字段 | 含义 | 默认 |
| --- | --- | --- |
| `Replay` | 执行途中崩溃后，重开时能否重新执行 | `unsafe`，不重新执行 |
| `ExecutionMode` | 并行还是串行 | 取全局设置 |
| `Deferred` | 是否先不提供给模型，等需要时再加载 | `false` |
| `Callers` | 谁能调用它：模型、其他工具，或两者 | 两者 |
| `Cancel` | 工具暂停等待期间被中止时的清理函数 | 无 |
| `StructuredOutputSchema` | 结构化结果的 schema。声明后，调用方得到结构化结果 | 无 |

### 与 durable 交互

`Execute` 的第三个参数 `api` 是工具与 durable 交互的入口。常用方法如下：

| 方法 | 作用 |
| --- | --- |
| `api.ConversationId()`、`api.TaskId()`、`api.CallId()` | 当前对话、当前工具任务、这次调用的编号 |
| `api.Commit(ctx, func(tx) ...)` | 在一次提交里读写数据：写条目、创建任务、创建对话、修改文档 |
| `api.Conversation(ctx, id)` | 取得另一个对话的句柄，用来提交输入、修改配置、中止 |
| `api.Agent(ctx)` | 当前对话生效的配置 |
| `api.CreateTaskErased(...)` | 在当前对话里创建一个任务 |
| `api.ExecuteTool(...)` | 把另一个工具当作子调用来执行，它的结果直接返回给当前工具，不写进对话 |
| `api.Output(chunk)` | 边执行边输出内容，例如命令运行中的输出 |
| `api.Diagnostic(...)`、`api.Details(...)` | 给模型看的提示，以及给程序看的附加信息 |
| `api.Wake()`、`api.Checkpoint()` | 工具从暂停中恢复时：为什么被唤醒，以及暂停时保存的数据 |

### 返回结果

`Execute` 返回一个 `ToolExecutionResult`（`durable/harness_types.go:190`）。

| 字段 | 给谁看 | 含义 |
| --- | --- | --- |
| `Output` | 模型 | 工具的结果内容。不填时使用执行过程中 `api.Output` 累积的输出 |
| `IsError` | 模型 | 这次调用是否算失败 |
| `StructuredOutput` | 程序 | 结构化的结果。工具声明了结果结构时必须提供，调用它的程序直接拿到结构化数据 |
| `Details` | 程序 | 附加信息。例如子 agent 工具用它带上子对话的编号，供界面使用 |
| `Diagnostics` | 模型 | 关于这次调用的提示 |
| `Usage` | 程序 | 这次执行本身的用量，例如工具内部调用了模型 |
| `Park` |  | 不返回结果，而是暂停这次调用，等信号或时间到了再重新执行。`Park` 和其他字段不能同时设置 |

### 崩溃后能否重新执行

`Replay` 说明工具执行到一半时进程崩溃，重开后能不能把它重新执行一遍。

| 取值 | 含义 | 适用 |
| --- | --- | --- |
| `ReplaySafe` | 可以重新执行 | 只读的查询，或者重复执行不会有额外影响的操作 |
| `ReplayUnsafe` | 不重新执行。模型会看到这次调用被打断 | 重复执行可能造成额外影响的操作，例如“停止子 agent”。这是默认值 |

工具写得合适，本来有副作用的操作也可以放心地标为可重新执行。前台子 agent 的工具就是这样：它先查找“这次调用是否已经创建过子对话”，找到就复用，所以重新执行不会创建第二个子 agent。

还有一条相关的规则：不可重新执行的工具创建的任务，在进程重启后默认被放弃，因为创建它的工具不会恢复，也就没有人等待这个任务的结果。

## 一轮运行与崩溃恢复

### 一次输入的处理过程

1. 提交一条输入，创建一个**模型调用任务**。
1. 模型调用任务进入“准备”阶段，必要时先压缩。
1. 进入“请求”阶段：先提交“模型、参数、上下文范围”，然后请求模型。
1. 模型的回答写入对话。
1. 回答里有工具调用时，为每个调用创建一个**工具任务**，模型调用任务进入等待。
1. 工具任务走“调用前准备”和“执行”两个阶段，结果写入对话。
1. 工具全部完成后，本次运行结束；还需要再问模型的话，创建下一个模型调用任务。

![图：时间线上的几个检查点，中断之后从最后一个检查点接着做](https://img.arkblob.ccwu.cc/articles/pig-durable-guide/chapters/12-crash-recovery/checkpoints.jpg)

### 崩溃后怎样恢复

每个阶段开始前都先提交了检查点，所以重开后知道做到哪一步。重开时，状态为“执行中”的任务被改回“等待调度”，然后按检查点的阶段重新执行。各阶段的处理规则：

| 崩溃时正在做 | 重开后的处理 |
| --- | --- |
| 请求模型 | 不直接重发。已落盘的部分回答标为“已中止”，然后按重试策略处理。默认开启，最多 3 次，首次等待 2 秒 |
| 创建工具任务 | 检查点记着哪些已创建，只继续创建剩下的 |
| 工具执行中 | 存储的策略和工具当前声明的策略都是“可安全重做”时才重新执行；否则写入“被打断，可能已部分执行”的结果，任务失败 |
| 任何阶段 | 同一任务连续被打断超过上限后直接结束 |

源码：`durable/harness/scheduler.go:520`（重开时的整理），`durable/harness/generation.go:353` 和 `:570`（模型请求的恢复），`durable/harness/tool.go:449`（工具的恢复）。

## 压缩摘要

### 什么时候触发

| 原因 | 什么时候发生 | 运行方式 |
| --- | --- | --- |
| `manual` | 调用 `Conversation.Compact` 明确要求 | 前台 |
| `threshold` | 模型调用前的准备阶段，估算上下文快到上限 | 前台或后台 |
| `overflow` | 模型请求因上下文过长而失败 | 前台，压缩后重试一次 |

前台压缩指发起它的模型调用任务停下来等压缩完成；后台压缩由对话自己拥有，不阻塞当前这次运行。

### 策略参数

默认策略如下（`durable/harness/agent.go:32`）。可以全局设置，也可以按对话、按模型覆盖。

```json
{
  "enabled": true,
  "reserveTokens": 16384,
  "keepRecentTokens": 20000,
  "backgroundTokens": 32768
}
```

| 参数 | 含义 |
| --- | --- |
| `reserveTokens` | 给模型回答预留的空间。上下文大小接近“窗口减去这个值”时触发压缩 |
| `keepRecentTokens` | 压缩时保留最近多少内容不压缩 |
| `backgroundTokens` | 后台压缩比前台压缩提前多少 token 触发。设为 0 关闭后台压缩 |

### 两个阈值怎样计算

每次请求模型前，框架先估算当前上下文的 token 数，再和两个阈值比较（`durable/harness/generation.go:759`）：

```text
阻塞阈值 = 上下文窗口 - reserveTokens
后台阈值 = 阻塞阈值 - backgroundTokens

上下文 token 数 > 阻塞阈值  →  前台压缩，压缩完成后才请求模型
上下文 token 数 > 后台阈值  →  后台压缩，本次请求照常发出
否则                        →  不压缩
```

**示例**：模型的上下文窗口是 200000，使用默认参数。

```text
阻塞阈值 = 200000 - 16384  = 183616
后台阈值 = 183616 - 32768 = 150848
```

也就是说，上下文超过约 15 万 token 时，对话在后台悄悄压缩一次；如果后台压缩还没完成，上下文就涨到了约 18.4 万，这次请求会先停下来等前台压缩。后台压缩的意义是让多数压缩不占用用户的等待时间。

| 情况 | 结果 |
| --- | --- |
| token 数在后台阈值和阻塞阈值之间 | 这次请求照常发出。如果当前没有进行中的压缩，创建一个后台压缩任务，它由对话自己拥有，不阻塞这次运行 |
| token 数超过阻塞阈值 | 创建前台压缩任务，模型调用任务停下来等它完成，然后重新准备请求 |
| 超过阈值，但按 `keepRecentTokens` 找不到合适的切分点 | 不压缩。例如对话还很短，或者可压缩的部分为空 |
| `enabled` 为 false，或模型没有提供上下文窗口大小 | 不做阈值压缩 |

token 数的估算是“最近一次模型回答实际上报的用量，加上它之后新增内容的估算值”，不是每次都重新数一遍整个上下文（`durable/harness/compaction.go:468`）。这个估算也把本次请求将要追加的系统消息算在内。

### 选择切分点

从最新的内容往回累加 token 数，直到达到 `keepRecentTokens`。切分点必须满足两个条件（`durable/harness/compaction.go:359` 和 `:402`）：

- 这个条目是一条用户输入或一条模型回答。
- 不能把“模型发出的工具调用”和“这些调用的结果”分到切分点两侧。

切分点前面没有内容时，不压缩。选定后，扩展的 `beforeCompact` 钩子可以参与：它可以拒绝这次压缩，也可以直接提供一份摘要。

### 生成摘要

切分点之前的内容会被整理成一段纯文本发给模型，作为一次独立的请求。整理时系统消息和模型的思考过程都不带，只保留三类内容：用户说的话、模型的回答和它发起的工具调用、工具返回的结果。工具结果超过 2000 个字符的部分会被截断。

提示词要求模型不要继续对话，只输出一份结构化的摘要。摘要的长度上限是 `reserveTokens` 的 80%，并且不超过模型的最大输出长度。压缩任务的输入可以带一段附加要求（`Instructions`），它会被附在提示词的末尾。

#### 摘要的章节

提示词规定了固定的格式，摘要由下面六个章节组成（`durable/harness/compaction.go:77`）：

| 章节 | 写什么 |
| --- | --- |
| `## Goal` | 用户想完成什么。一次对话涉及多个任务时，可以写多条 |
| `## Constraints & Preferences` | 用户提到过的限制、偏好和要求。没有时写 `(none)` |
| `## Progress` | 进展，分三小节：`Done` 已完成的任务和改动；`In Progress` 正在做的事；`Blocked` 阻碍进展的问题 |
| `## Key Decisions` | 做过的决定，以及简短的理由 |
| `## Next Steps` | 接下来要做的事，按顺序编号 |
| `## Critical Context` | 继续工作需要的数据、示例和参考资料，例如文件路径、函数名、报错信息。没有时写 `(none)` |

提示词最后要求每节保持简短，并原样保留文件路径、函数名和报错信息。对话已经压缩过一次时，新请求里会带着上一份摘要，提示词要求把它的信息保留下来，合并进新的摘要。

**示例**：一份摘要的完整样子。章节标题是提示词规定的固定写法；正文用什么语言取决于模型，这里用中文示意。

```text
The conversation history before this point was compacted into the following summary:

<summary>
 ## Goal
修复记忆检索不到最近一条记录的问题，并为它补上回归测试。

 ## Constraints & Preferences
- 不改动数据库的表结构
- 测试使用内存数据库，不依赖外部服务
- 提交信息用中文

 ## Progress
 ### Done
- [x] 定位到原因：memory/retriever.go 的 Query 在结果为空时直接返回，没有回退到关键词检索
- [x] 修改 Query：向量检索无结果时改用关键词检索
- [x] 补充单元测试 TestQueryFallsBackToKeyword

 ### In Progress
- [ ] 运行 memory 包的全部测试

 ### Blocked
- 无

 ## Key Decisions
- **回退检索放在 Query 内部**：调用方不需要知道有两种检索方式，接口保持不变

 ## Next Steps
1. 确认 memory 的测试全部通过
2. 在 README 的记忆一节说明回退行为
3. 提交改动

 ## Critical Context
- 相关文件：memory/retriever.go、memory/retriever_test.go
- 复现用的查询：关键词 "restart limit"
- 测试还没有运行
</summary>
```

开头一句和首尾的 `` 标签是框架加上去的，不是模型写的（`durable/harness/compaction.go:69`）。整个摘要作为一条用户角色的消息保存，所以模型会把它当作对话开头的说明来读。

扩展也可以自己提供摘要：`BeforeCompact` 钩子直接返回一段文字，框架就不再请求模型，见“扩展”一章。

### 写入结果：一个完整例子

下面的示例为了简短，摘要只写了一行；实际生成的摘要包含上一节介绍的六个章节。

摘要生成后，在同一次提交里追加一条压缩条目，并把压缩任务标记为完成。下面用一个对话走完一次压缩。假设对话里已经有六条记录：

```text
10  pi.user         用户：帮我查一下记录
11  pi.assistant    模型：调用工具 lookup
13  pi.tool-result  工具结果：record 1: ...
15  pi.assistant    模型：done
16  pi.user         用户：再总结一下
17  pi.assistant    模型：总结是……
```

这时上下文超过了阈值。框架从最新往回累加，选定第 16 条作为切分点：第 10 到 15 条被换成摘要，第 16、17 条原样保留。然后它**追加**一条压缩条目：

```json
{
  "id": 20,
  "conversationId": 1,
  "kind": "pi.compaction",
  "head": 16,
  "byTaskId": 19,
  "model": [
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "The conversation history before this point was compacted into the following summary:\n\n<summary>\n用户要求查询记录，模型调用了 lookup 工具，得到 record 1。\n</summary>"
        }
      ]
    }
  ],
  "data": {"reason": "threshold"}
}
```

| 字段 | 含义 |
| --- | --- |
| `head` | 第一条留下来的条目，这里是 16 |
| `model` | 摘要正文。它是一条用户角色的消息，所以模型会把它当作对话开头的说明 |
| `data.reason` | 触发原因：`manual`、`threshold`、`overflow` |
| `byTaskId` | 写入这条摘要的压缩任务 |

下一次请求模型时，框架从头找到最新的压缩条目，从它的 `head` 开始取后面的条目：

```text
发给模型的内容：
  1. 第 20 条的摘要正文
  2. 第 16 条  用户：再总结一下
  3. 第 17 条  模型：总结是……
```

第 10 到 15 条仍然保存在存储里，只是不再发给模型。所以对话可以回到压缩之前的位置，也可以从压缩前的某个条目分叉出新对话。

压缩可以进行多次。每进行一次，就追加一条新的压缩条目，它的 `head` 指向新的起点；更早的摘要和被它替换的条目一样，留在存储里，不再发给模型。

### 与记忆的关系

压缩摘要解决的是“一次对话太长”，它只对当前这个对话有效，摘要也只在对话里。它不是记忆：换个对话就用不上，也不能按内容检索。

## 子 agent 的原理

durable 里没有“子 agent”这个类型，也没有内置的启动工具。PiG 的做法是用三样已有的东西组合出来：

![图：主对话的一次提交同时创建了子对话、汇报任务，以及子对话里的条目和任务](https://img.arkblob.ccwu.cc/articles/pig-durable-guide/chapters/14-subagent-principle/three-records.jpg)

1. **一个有属主的对话。**子 agent 就是一个普通对话，有自己的上下文、模型调用和工具调用，和主对话互不干扰。
1. **一份配置。**创建时它复制主 agent 的配置，再去掉“子 agent 工具”这个扩展，所以子 agent 不能再启动子 agent。
1. **负责传话的任务。**给子 agent 发消息、等它回答、把回答带回主对话，都由自定义任务完成。

```mermaid
flowchart TD
    A["主对话"] -->|"调用工具"| B["一次提交"]
    B -->|"同时创建"| C["子对话"]
    B --> D["汇报任务"]
    D -->|"① 提交消息"| C
    C -->|"② 回答"| D
    D -->|"③ 作为新输入提交"| E["主对话"]
```

后台子 agent 的组成。子对话归主对话的一个任务所有，所以不会随主对话某一轮结束而被清理。

### 谁创建的，怎样创建的

创建子 agent 的不是用户，也不是框架自己，而是**主 agent 调用的一个工具**。框架里没有内置的“启动子 agent”功能，这个工具需要自己写（PiG 的示例已经写好，可以照搬）。整个过程如下：

1. 主 agent 的模型认为需要帮手，发起一次工具调用，例如 `subagent(action: "spawn", name: "researcher", message: "……")`。
1. 框架像处理其他工具调用一样，在**主对话**里创建一个工具任务去执行它。
1. 工具的代码在一次提交里创建子对话：`tx.CreateConversation(...)`，并指明“它归属于哪个任务”。
1. 同一次提交里，工具调用 `harness.Configure` 调整子对话的配置：去掉子 agent 工具这个扩展，换上给子 agent 的指令。
1. 同一次提交里，工具再创建一个负责传话的任务（后台方式），或者直接向子对话提交任务（前台方式）。
1. 工具返回“已启动”。之后调度器发现子对话里有一条没人处理的输入，就为它安排模型调用，子 agent 开始工作。

| 问题 | 答案 |
| --- | --- |
| 谁决定的 | 主 agent 的模型。它通过调用工具来提出这个请求 |
| 谁执行的 | 自己写的子 agent 工具，运行在主对话的一个工具任务里 |
| 创建出来的东西 | 一个普通的对话。它和主对话是两个独立的对话，各有各的条目、任务和运行 |
| 它一开始有什么内容 | 没有对话记录。它不是从主对话分叉出来的，看不到主对话的历史，只知道工具提交给它的那条消息 |
| 它一开始是什么配置 | 复制上级对话的配置（模型、思考等级、扩展、指令等），再用第 4 步的修改覆盖 |
| 它归谁 | 记录里写着上级对话的编号和创建它的任务的编号 |

第 3 步指定的“归属哪个任务”，两种方式不一样：后台方式指定一个专门的、创建后立即结束的任务；前台方式指定当前这次工具调用任务本身。这样指定的原因见“对话与属主”一章的“属主：谁归谁管”。

### 两种用法

前台子 agent 是同步的：主 agent 调用工具后停下来等，回答作为工具的结果返回。后台子 agent 是异步的：工具立即返回，主 agent 可以继续处理别的输入，回答到达后作为一条新的输入交给主 agent。这里的异步不依赖进程一直运行：等待期间不需要任何进程，重启后子 agent 的回答仍能送达。

|  | 后台子 agent（异步） | 前台子 agent（同步） |
| --- | --- | --- |
| 工具什么时候返回 | 立即返回“已启动” | 等到子 agent 回答后才返回，返回值就是回答 |
| 主 agent 这期间在做什么 | 空闲，可以处理别的输入 | 这一轮一直开着，什么也不做 |
| 回答怎样到达主 agent | 作为一条新的输入提交给主对话，主对话为此再运行一轮 | 作为工具结果 |
| 等待时需要进程吗 | 不需要 | 不需要 |
| 对应示例 | `background_subagents_example_test.go` | `subagent_waits_example_test.go` |

> **说明**　durable 没有内置这些限制：最大并发数、最大嵌套层数、每个父 agent 的子 agent 上限、完成后归档时间。它们属于策略，需要在子 agent 工具里自己实现，例如用一份文档记录已经启动的数量。

## 基于 durable 的子 agent 实现：pi-durable-subagents

`ghita/durable-subagents-pi-extension`（扩展版本 0.5.0）是目前找到的真正建在 durable 之上的子 agent 实现。它依赖 `@earendil-works/pi-durable` 1.5.2，每个子 agent 是一个 durable 对话，启动、传话、恢复全部由 durable 完成，没有另外的编排进程，也没有自己写的日志文件。

它由两部分组成：

- **运行时包** `@ghita-m/pi-durable-subagents`：只依赖 `pi-durable`、`chord`、`pi-ai`，包含任务定义、子 agent 登记表和管理接口。这一部分是用 Go 重写时的参考。
- **Pi 扩展**：向主 agent 注册一个名为 `durable_subagent` 的工具和一组 `/agents` 命令，并在 Pi 会话文件旁边打开一个 SQLite 库来运行 durable。

> **注意**　**它仍然不能直接加载到 durable 或 Piggy 里。**外层的 Pi 扩展依赖 `pi.registerTool`、`pi.registerCommand`、`pi.on`，而且它的主对话是普通的 Pi 会话，不是 durable 对话。能参考的是运行时包里的设计。

### 整体结构

```mermaid
flowchart TD
    A["主对话（Pi 会话）"] -->|"调用 durable_subagent 工具"| B["根对话的一次提交"]
    B -->|"同时创建"| C["锚点任务"]
    B --> D["子对话"]
    B --> E["汇报任务"]
    E -->|"① 提交任务"| D
    D -->|"② 等待回答"| E
    E -->|"③ 报告写入根对话的文档"| F["主对话"]
```

pi-durable-subagents 的组成。“根对话”是它为自己的状态专门创建的一个 durable 对话，主 agent 本身不在其中。

它把子 agent 的工具、状态和任务都放在 durable 的一侧，主 agent 所在的会话只负责两件事：调用工具，接收报告。工具和“子 agent 的原理”一章里讲的两个任务是同一套办法：

| 名称 | 是什么 | 作用 |
| --- | --- | --- |
| `ManagedAgentsDoc` | 一份文档，定义在根对话上 | 登记所有子 agent 和所有报告 |
| `AgentAnchor` | 自定义任务 | 创建后立即结束，只用来持有子对话 |
| `AgentReporter` | 自定义任务，后台运行 | 向子对话提交任务、等待回答、把回答写成报告 |
| `SubagentTasksExtension` | durable 扩展 | 只注册上面两个任务类型，不带工具和钩子 |
| `ManagedAgentService` | 一组管理函数 | 启动、追加任务、停止、列出状态、统计用量 |

### 创建子 agent 时写了什么

启动一个子 agent 时，`spawn` 在根对话的**一次提交**里完成下面六步，任何一步失败都不会留下半个子 agent：

1. 从登记表里取出已有的名字；如果重名，换一个不重复的名字。
1. 创建锚点任务（后台方式）。
1. 创建子对话，指明它归锚点任务所有。
1. 配置子对话：模型、思考等级、扩展（默认只有 `CodingTools`，也就是读、写、改、执行命令四个工具）、给它的指令和工作目录。
1. 创建汇报任务（后台方式），它的输入里写着子对话的编号、任务内容、请求编号和报告编号。
1. 把子 agent 的记录写进 `ManagedAgentsDoc`。

给已有的子 agent 追加任务（`send`）更简单：只新建一个汇报任务，再更新登记表里的计数，不创建新的对话。所以同一个子 agent 能记住之前所有任务的过程。

`ManagedAgentsDoc` 保存的内容如下（编号和文字是示意）：

```json
{
  "agents": {
    "researcher": {
      "conversationId": "子对话的编号",
      "incomingCount": 2,
      "outgoingCount": 1,
      "latestTask": "再检查一下测试是否覆盖了边界情况",
      "fresh": false,
      "reporterTaskIds": ["第 1 个汇报任务的编号", "第 2 个汇报任务的编号"],
      "workKey": "第 2 个任务的报告编号",
      "workStart": 9,
      "workReporterTaskIds": ["第 2 个汇报任务的编号"]
    }
  },
  "reports": {
    "第 1 个任务的报告编号": {
      "id": "第 1 个任务的报告编号",
      "agentName": "researcher",
      "text": "两种缓存方案的主要差别在失效策略……",
      "traceContext": null,
      "delivered": true
    }
  }
}
```

**示例**：一个名叫 `researcher` 的子 agent 接过两个任务，第一个任务的报告已经送达。

| 字段 | 含义 |
| --- | --- |
| 顶层 | `agents` | 所有子 agent，键是子 agent 的名字 |
| `reports` | 所有报告，键是报告编号。送达后不会删除 |
| `agents` 里的一项 | `conversationId` | 这个子 agent 对应的子对话 |
| `incomingCount` | 一共接收了多少个任务 |
| `outgoingCount` | 宿主确认送达的报告数 |
| `latestTask` | 最近一个任务的原文 |
| `fresh` | `true` 表示创建之后还没有收到过追加的任务 |
| `reporterTaskIds` | 为它创建过的全部汇报任务 |
| `workKey` | 当前这一段工作的标识，取这一段里第一个任务的报告编号；空闲时为 `null` |
| `workStart` | 当前这一段工作从子对话的第几条开始，用来只回放这一段的过程 |
| `workReporterTaskIds` | 当前这一段工作对应的汇报任务 |
| `reports` 里的一项 | `id` | 报告编号，和创建任务时给出的报告编号相同 |
| `agentName` | 写出这份报告的子 agent |
| `text` | 子 agent 最后一条回答的文字 |
| `traceContext` | 链路追踪用的上下文，没有开启追踪时为 `null` |
| `delivered` | `false` 表示报告已经写好，但还没有送进主对话 |

“这一段工作”指子 agent 从空闲到下一次空闲之间处理的任务。子 agent 忙的时候追加的任务会并入当前这一段，所以一段工作可以对应多个汇报任务，但只产生一个连续的过程。

### 工具的参数

主 agent 通过一个工具管理所有子 agent。`spawn` 和 `send` 立即返回“已接收”，不等待回答。

```json
{
  "action": "spawn",
  "name": "researcher",
  "presetId": "researcher",
  "message": "比较两种缓存方案，给出建议"
}
```

| 字段 | 类型 | 可以取的值 | 含义 |
| --- | --- | --- | --- |
| `action` | 字符串 | `spawn`：创建子 agent 并交付第一个任务。`send`：给已有的子 agent 追加任务。`list`：列出所有子 agent 的状态。`status`：查看一个子 agent。`stop`：停止一个子 agent 当前的工作，保留它的对话。`stop-all`：停止所有正在工作的子 agent。`stats`：累计用量和费用 | 要做的操作，必须填写 |
| `name` | 字符串 | 子 agent 的名字。`send`、`status`、`stop` 必须填写；`spawn` 在给了 `presetId` 时可以省略 | 操作哪个子 agent |
| `presetId` | 字符串 | 预设的编号。省略时，如果 `name` 和某个预设同名，就自动使用那个预设 | 创建时使用哪份预设 |
| `message` | 字符串 | 不能为空 | `spawn` 的第一个任务，或 `send` 追加的任务 |

预设是一份 Markdown 文件，放在 Pi 的 agent 目录下的 `agents/` 里。元信息里的 `name` 是预设的编号，`description` 供主 agent 判断是否选用，`tools` 是工具白名单（只能是 `read`、`write`、`edit`、`bash`，省略表示四个都可用），`model` 省略时沿用主 agent 的模型，正文作为给子 agent 的指令。自带的预设是 `scout`（只读，查找代码）和 `review`（审查改动）。

### 报告怎样回到主对话

汇报任务分三步处理报告：

1. 向子对话提交任务，然后等待这次提交结束。等待期间不需要任何进程。
1. 按回答所在条目的位置读取子对话的上下文，取出最后一条回答的文字。按位置读取是为了不受后来追加的内容和压缩的影响。
1. 在一次提交里把报告写进 `ManagedAgentsDoc`，`delivered` 设为 `false`，然后结束任务。

如果这次提交没有得到回答（例如被停止），就不生成报告。任务执行出错时，已经产生的对话内容会保留。

把报告送进主对话的是 Pi 扩展这一侧，它按下面的顺序进行：

1. 读取 `delivered` 为 `false` 的报告。
1. 用 `pi.sendMessage` 把报告作为一条引导消息发给主对话。主 agent 正在工作时，这条消息在当前这批工具调用之后送入；空闲时会为它开始新一轮。
1. 确认 Pi 的会话文件里已经有这条消息后，才把 `delivered` 改成 `true`。

> **说明**　**为什么需要 `delivered`。**报告存在 durable 的数据库里，主对话存在 Pi 的会话文件里，两处无法在同一个事务里修改。如果报告送到了但还没来得及标记，进程就退出了，下次启动会再送一次。所以报告的送达是“至少一次”，主 agent 可能收到重复的报告。

### 和 PiG 自带示例的差别

两者的骨架相同，下面列出我读到的不同之处：

|  | pi-durable-subagents | PiG 后台子 agent 示例 |
| --- | --- | --- |
| 主对话 | 普通的 Pi 会话 | durable 对话 |
| 回答怎样交给主 agent | 存成报告，由 Pi 扩展用引导消息送入主对话 | 汇报任务直接把回答作为新的输入提交给主对话 |
| 子 agent 忙时收到新任务 | 一律作为引导消息并入当前这一轮 | 默认并入当前这一轮；追加时可以加上 `followUp: true`，改为排到当前这轮回答结束之后 |
| 工具的动作 | 7 个：创建、追加、列出、查看、停止、全部停止、统计 | 4 个：创建、追加、停止、查看 |
| 子 agent 的定义 | Markdown 预设文件 | 没有 |
| 用量统计 | 有，读取 durable 记录的用量 | 没有 |
| 报告送达标记 | 有 | 不需要，报告和主对话在同一个数据库里 |

运行时包里用到的接口，对照 PiG 的写法如下：

| 要做的事 | pi-durable-subagents（TypeScript） | PiG（Go） |
| --- | --- | --- |
| 创建后台任务 | `tx.createTask(AgentAnchor, null, { ownership: { kind: "conversation" }, background: true })` | `durable.CreateTask(tx, anchor, nil, durable.TaskOptions{ Ownership: durable.TaskOwnership{ Kind: durable.TaskOwnedByConversation }, Background: true })` |
| 创建子对话 | `tx.createConversation({ ownership: { kind: "task", taskId: anchorTaskId } })` | `tx.CreateConversation(durable.CreateConversationOptions{ Ownership: durable.ConversationOwnership{ Kind: durable.ConversationOwnedByTask, TaskId: anchorId } })` |
| 配置子对话 | `configure(tx, child.id, { ... })` | `harness.Configure(tx, child.Id, harness.AgentChange{ ... })` |
| 提交任务并等待 | `child.submit({ type: "input", content, whenBusy: "steer", requestId })`，`submission.wait()` | `subagent.Submit(ctx, durable.InputSubmissionDraft{ Type: durable.SubmissionTypeInput, Content: ..., WhenBusy: durable.WhenBusySteer, RequestId: ... })`，`submission.Wait(ctx)` |
| 读写登记表 | `tx.doc(ManagedAgentsDoc, root.id)` | `durable.TxDoc[状态类型](tx, 文档定义, 对话编号)` |
| 注册扩展 | `defineExtension({ name, tasks: [...] })` | `durable.Extension{ Name: ..., Tasks: [...] }` |
| 读取指定位置的上下文、读取用量 | `runtime.context(conversationId, { at })`，`harness.snapshot(UsageDoc, ...)` | 还没有对照 |

如果主对话本身也是 durable 对话，回传报告可以采用 PiG 示例的办法，直接提交给主对话，不需要送达标记。无论哪种情况，都值得从 pi-durable-subagents 借过来的是三样：用一份文档登记子 agent 和报告、给子 agent 起名字以便追加任务、用文件定义子 agent 的预设。

## 记忆：durable 提供了什么

> **注意**　**结论：durable 没有内置记忆。**我在 `durable/` 的源码里搜索 memory，找到的只有“内存中的存储”和“上下文在内存里保留多久”这类无关内容。Piggy 里也没有记忆功能。提取、存储、检索、打分、过期，都需要自己做。

它提供的是实现记忆所需的基础能力：

| 能力 | 在哪里 | 对记忆的用处 |
| --- | --- | --- |
| 对话内容完整保留 | `EntryRecord`、`Conversation.Entries` | 压缩不删除旧条目，所以任何对话的完整过程随时可以读出来，作为提取记忆的材料 |
| 文档 | `DefineDoc` | 保存进度类的状态，例如“这个对话已经提取到第几条” |
| 可恢复的后台任务 | `DefineTask`，`Background: true` | 在后台提取记忆，崩溃后能接着做 |
| 钩子 | `GenerationHooks.AfterRun`、`CompactionHooks.BeforeCompact` | 两个合适的提取时机：一轮回答结束后，以及一段内容即将被压缩成摘要时 |
| 提示段落 | `PromptSection` | 每次请求模型前自动执行一段代码，把结果放进系统提示。用于自动注入 |
| 工具 | `ToolRegistration` | 让模型主动检索记忆 |
| 只写入、不启动运行的提交 | `SubmissionDraft{Type: Write}` | 往对话里追加一条内容，不触发模型运行 |

### 压缩摘要不是记忆

|  | 压缩摘要 | 记忆 |
| --- | --- | --- |
| 解决什么问题 | 一个对话太长，超出上下文窗口 | 跨对话保留有用的信息 |
| 保存在哪 | 这个对话的条目里 | 需要另建存储 |
| 内容是什么 | 被替换的那段对话的梗概 | 经过整理的事实、偏好、事件 |
| 怎么取回 | 总是放在上下文开头 | 按需要检索，相关的才注入 |

两者有一个有用的交点：压缩前，`BeforeCompact` 钩子能看到即将被摘要的全部内容，这是把长对话沉淀进记忆的好时机。

## 在 durable 上实现记忆

> **设计建议**　这一章是设计建议，不是 PiG 的现有代码，只依据 durable 提供的机制来设计。

![图：记忆的回路：提取、保存、检索工具、注入提示，中间是记忆库](https://img.arkblob.ccwu.cc/articles/pig-durable-guide/chapters/17-memory-on-durable/memory-loop.jpg)

实现记忆要回答三个问题：什么时候提取，提取结果放在哪，怎样取回。

### 什么时候提取

durable 没有规定提取时机。下面四种做法都可行，选择时主要比较两点：记忆多久能生效，为此要多调用多少次模型。

| 时机 | 用的机制 | 优点 | 代价 |
| --- | --- | --- | --- |
| 一轮回答结束后 | `GenerationHooks.AfterRun` | 记忆最快生效，下一轮就能用到 | 每一轮都要调用一次模型，而多数轮次并没有值得长期保留的内容 |
| 压缩之前 | `CompactionHooks.BeforeCompact` | 一批内容一次处理，调用次数最少 | 第一次压缩之前记忆一直是空的。对话如果从不压缩，就永远不会提取 |
| 对话闲置一段时间后 | 后台任务用 `SleepUntil` 睡到指定时间再继续 | 把多轮合成一次处理，不耽误用户 | 记忆要过一段时间才生效 |
| 模型主动写 | 一个写入记忆的工具 | 用户明确说“记住这一点”时最可靠 | 靠模型自己判断，它可能不去调用 |

建议组合使用：**压缩之前和闲置之后做批量提取**，承担大部分工作；**再给模型一个写入工具**，处理用户的明确要求。每轮结束后立即提取，只适合下一轮马上就要用到的信息，按需开启。后面一章列出的 Pi 记忆扩展，自动提取的时机各不相同：有的在每一轮结束后，有的在整次运行结束后，有的在会话结束后。

`AfterRun` 有一个细节需要知道：它请求的任务结束之前，这次运行不算结束，对话保持“忙”，排队中的下一条输入要等它们完成才处理。所以这里的任务应当只做“把这一轮的内容送去提取并落库”，耗时的整理放到后台任务里。

**示例**：注册 `AfterRun` 钩子的写法示意。

```go
extension := &durable.Extension{
    Name: "memory",
    Tasks: []durable.AnyTask{extractTask.Erased()},
    Hooks: []durable.HookRegistration{
        harness.Hook(harness.GenerationTask, &harness.GenerationHooks{
            AfterRun: func(ctx context.Context, run harness.RunSummary, api harness.HookApi) (*harness.HookTasks, error) {
                // run.First 到 run.Last 是这一轮的全部条目
                return &harness.HookTasks{Tasks: []harness.HookTask{
                    harness.HookTaskOf(extractTask, extractInput{ConversationId: api.ConversationId(), First: run.First, Last: run.Last}),
                }}, nil
            },
        }),
    },
}
```

| 字段 | 含义 |
| --- | --- |
| `Hook(task, handlers)` | 把钩子挂到某种任务上。`harness.GenerationTask` 是内置的模型调用任务 |
| `RunSummary.First` | 这一轮的第一条条目 |
| `RunSummary.Answer` | 模型给出的回答所在的条目 |
| `RunSummary.Last` | 这一轮的最后一条条目 |
| `HookTask` | 要创建的任务和它的输入 |

钩子的说明里写明：崩溃如果发生在任务创建之前，钩子会被再次调用；任务一旦创建，这一轮不会再调用第二次。所以提取任务的输入里带有这一轮的起止条目号，写入记忆时用它去重。

### 提取结果放在哪

建议把记忆存放在 durable 之外的业务数据库里（例如 PostgreSQL），不把记忆放进 durable 的文档。原因有两个：

- 文档只有“每个对话一份、每个任务一份、整个存储一份”三种范围，没有按用户或租户划分的范围，也没有检索能力。
- durable 的存储目前只有 SQLite 等实现，而记忆需要按用户、租户跨对话查询。

durable 的文档只用来保存进度。可以定义一份“每个对话一份”的文档：

```json
{
  "agentId": "support-bot",
  "userId": "u-1024",
  "tenantId": "t-7",
  "extractedThrough": 47,
  "pending": {"first": 48, "last": 61}
}
```

| 字段 | 含义 |
| --- | --- |
| `agentId`、`userId`、`tenantId` | 这个对话属于谁。创建对话时写入，供提取和检索使用 |
| `extractedThrough` | 到这个条目为止的内容已经处理完 |
| `pending` | 正在处理、还没有完成的一段 |

提取任务的写法：开始时在提交里记下 `pending`；提取并写入记忆库；最后在提交里把 `extractedThrough` 推进到 `pending.last` 并清空 `pending`。如果崩溃后任务重新执行，它看到 `pending` 还在，就用同样的标识再写一遍，由记忆存储按标识去重。

### 对话和业务身份的对应

durable 的对话只有数字 ID，不知道它属于哪个 agent、用户、租户，而记忆的提取和检索都需要这些信息。上面文档里的三个身份字段就是为此准备的，在创建对话时通过 `ConversationCreateOptions.Init` 回调写入。另一种做法是在自己的表里保存“对话 ID → 业务身份”。

子 agent 对话也要能查到上级的身份。它的属主里带有上级对话的 ID，可以据此查到。

### 怎样取回

取回分两种：系统自动注入，和模型主动检索。建议两种都做。

### 自动注入：提示段落

`PromptSection` 的 `Render` 在每次请求模型之前执行一次。它返回一段文字，这段文字进入系统提示；返回空表示这次不带这个段落。

```go
memorySection := &durable.PromptSection{
    Key: "memory",
    Render: func(ctx context.Context, input durable.PromptInput) (*string, error) {
        // 1. 用 input.ConversationId 从文档里取出身份和最近一条用户输入
        // 2. 按身份和最近一条输入检索记忆，拼成一段文字
        text, err := memoryStore.Search(ctx, identity, lastInput)
        if err != nil || text == "" {
            return nil, err
        }
    },
}
```

| 字段 | 含义 |
| --- | --- |
| `Key` | 段落名。默认情况下文字会被包成 `…` |
| `Render` | 每次请求前执行的函数。返回 `nil` 表示不带这个段落 |
| `Tag` | 设为 `false` 时不加标签 |
| `PromptInput.ConversationId` | 当前对话，用来查身份 |
| `PromptInput.Agent` | 当前对话解析后的完整配置 |
| `PromptInput.Shown` | 已经出现在上下文里的各个段落的文字 |
| `PromptInput.Read` | 读取文档的句柄 |

有三点和直觉不同，接入时要注意：

- **`Render` 拿不到用户的输入。**`PromptInput` 里没有消息列表，只能读文档。所以“最近一条用户输入”要由自己保存：宿主在接收用户输入时，把文字写进上面那份文档。`Conversation.Admit(tx, draft)` 允许把“接收这条输入”和“写文档”放在同一次提交里。
- **段落是作为对话内容保存的。**每次请求前，框架比较“段落现在应有的文字”和“上下文里已有的文字”（即 `Shown`），有变化才追加一条系统消息。注入的文字每次都不同，对话里就每次多一条系统消息，上下文随之变长。所以注入的内容要有长度上限。
- **`Render` 出错时沿用旧文字。**检索失败不会中断请求，框架保留上一次的段落继续请求。这可能让模型看到过时的记忆，需要关注段落渲染失败的报告。

### 主动检索：工具

把 `memory_search`、`memory_get`、`memory_expand` 做成 durable 工具。只读的检索工具声明为 `ReplaySafe`，崩溃后重新执行没有副作用；写记忆的工具声明为 `ReplayUnsafe`。

```go
memorySearch := &durable.ToolRegistration{
    Name:        "memory_search",
    Description: "……",
    Parameters: map[string]any{
        "type": "object",
        "properties": map[string]any{"query": map[string]any{"type": "string"}},
    },
    Replay: durable.ReplaySafe,
    Execute: func(ctx context.Context, args any, api durable.ToolExecutionApi) (durable.ToolExecutionResult, error) {
        // 身份按 api.ConversationId() 从文档里查
        hits, err := memoryStore.Search(ctx, identity, args.(map[string]any)["query"].(string))
        ...
        return durable.ToolExecutionResult{Output: []ai.ToolResultMessageContent{ai.TextContent{Text: text}}}, nil
    },
}
```

### 子 agent 里的记忆

提示段落属于扩展。子 agent 创建时复制了主 agent 的扩展，所以子 agent 也会自动注入记忆，也有检索工具。如果希望子 agent 只看主 agent 交给它的任务，创建子对话时在 `AgentChange.Extensions` 里把记忆扩展也去掉。

## 现成的 Pi 记忆扩展

durable 没有内置记忆。Pi 上已经有一批记忆扩展，安装方式是 `pi install npm:`。这一章按“记忆什么时候生成、怎样生成、生成后怎样使用”来说明它们的做法。

> **说明**　内容来自我 2026 年 12 月 11 日从 npm 下载的源码，包的版本在各小节的标题里。我没有运行这些扩展。

### 先看整体

这些扩展在“谁来决定记什么”上分成三种做法：

| 做法 | 记忆从哪里来 | 扩展 |
| --- | --- | --- |
| 模型主动记 | 模型在对话中调用工具，自己写下要记的内容。没有任何自动提取 | `pi-memoria`、`@pedro_klein/pi-memory`、`@henryqw/pi-memory` |
| 自动提取 | 扩展在固定的时机把对话内容交给记忆组件，由记忆组件调用模型提取事实 | `@mem0/pi-agent-plugin`、`@amaster.ai/pi-memory-mem0`、`@lincolness/pi-mem0`、`@db0-ai/pi` |
| 两者都有 | 模型可以随时写，扩展也会定期在后台检查对话，补上模型漏记的内容 | `@amaster.ai/pi-memory` |

它们都挂在 Pi 扩展接口的几个事件上工作。下面的小节会反复提到这几个事件：

| 事件 | 什么时候发生 | 扩展能做什么 |
| --- | --- | --- |
| `input` | 用户输入一条消息时 | 读到用户输入的文字 |
| `before_agent_start` | 每次请求模型之前 | 修改系统提示，或者增加一条消息 |
| `context` | 组装发给模型的消息时 | 在消息列表末尾增加消息 |
| `turn_end` | 模型输出一条消息（一次工具调用或一段回答）之后 | 读到这条消息 |
| `agent_end`、`agent_settled` | 主 agent 的整次运行结束时 | 读到这次运行的全部消息 |
| `session_compact` | 上下文压缩之后 | 重新加载记忆 |
| `session_start`、`session_shutdown` | 会话开始和结束时 | 加载或保存状态 |

**速查**：各个包在三个环节上的做法。详细说明在后面的小节里。

| 包 | 什么时候生成 | 怎样使用 |
| --- | --- | --- |
| `pi-memoria` | 模型调用写入工具时 | 规则和用户信息每次都放进系统提示；其余内容由模型调用搜索工具 |
| `@pedro_klein/pi-memory` | 模型调用写入工具时 | 标记为“固定”的条目每次放进系统提示；其余由模型搜索 |
| `@henryqw/pi-memory` | 用户输入命令，或模型调用工具时 | 两个文件的内容每次作为固定快照放进系统提示 |
| `@amaster.ai/pi-memory` | 模型调用工具时；每隔若干轮在后台检查一次；会话开始时整理历史会话 | 两个文件的内容作为固定快照放进系统提示，压缩后刷新 |
| `@mem0/pi-agent-plugin` | 每次运行结束后 | 回答前按用户的提问检索，把没注入过的记忆放进系统提示；另有工具 |
| `@amaster.ai/pi-memory-mem0` | 每一轮结束后 | 用户输入时在后台预先检索，回答前注入；另有工具 |
| `@lincolness/pi-mem0` | 会话结束后 | 不自动注入，模型需要时调用工具 |
| `pi-agent-memory` | 每次工具调用之后 | 每次请求模型前，在消息列表末尾附加一段相关的历史工作记录；另有工具 |

### pi-memoria：三层记忆

它不调用模型来生成记忆，完全由模型自己决定记什么。它的特点是把记忆分成三层，每层的用法不同。

| 环节 | 做法 |
| --- | --- |
| 什么时候触发 | 没有自动触发。模型认为某条信息以后有用时，调用 `memoria_add` 保存，调用 `memoria_edit` 修改，调用 `memoria_delete` 删除。工具的说明里要求模型：保存之前先搜索有没有相关的记忆，内容没变就保留，内容变了就修改原有的条目 |
| 记忆怎样生成 | 不经过模型提取，模型写入的内容就是记忆。每条记忆只写一件事，不超过 300 个字符。内容完全相同的重复保存会被拒绝，直接返回已有的那一条 |
| 存储结构 | 一个 SQLite 文件 `memoria.sqlite`，三张表。**规则表**：每次都必须遵守的指令，例如“每句话以某个词开头”。全部规则合计不超过 5000 个字符，每条规则有 0 到 100 的优先级，空间不够时优先级低的被移到普通记忆里。**用户信息表**：关于用户的长期事实，合计不超过 3000 个字符，不会被自动移出。**普通记忆表**：其余的事实，可以带标签，并建有全文检索索引 |
| 怎样使用 | 分两种。**自动注入**：每次请求模型之前，把使用说明、全部规则、全部用户信息三段文字放进系统提示。**模型检索**：其余的记忆由模型调用 `memoria_search` 查找，按关键词匹配全文检索索引，结果依次是规则、用户信息、普通记忆。另外用 `memoria_sessions` 可以搜索以往所有会话的原始记录，结果带有文件和行号 |

它的区分标准是“这条信息什么时候需要用到”：在用户提出任何要求之前就要起作用的，放进规则；在大多数对话里都有影响的，放进用户信息；只有谈到相关话题时才用到的，放进普通记忆，等到需要时再检索。

### @pedro_klein/pi-memory：按名字保存的事实

| 环节 | 做法 |
| --- | --- |
| 什么时候触发 | 没有自动触发。模型调用 `memory_remember` 保存，调用 `memory_forget` 删除 |
| 记忆怎样生成 | 不经过模型提取。每条事实有一个名字和一个值。名字用点号分段，表示适用的范围，例如 `pref.*` 是跨项目都适用的偏好，`project..*` 是只适用于某个项目的事实，`user.*` 是关于用户的事实。像密码或密钥的内容会被拒绝保存 |
| 存储结构 | 一个 SQLite 文件。一张表保存事实，每条事实有名字、值、置信度、来源和更新时间；另一张表记录对记忆的每次操作 |
| 怎样使用 | 分两种。**自动注入**：模型用 `memory_pin` 把某条事实标记为固定，固定的条目在每次请求模型之前放进系统提示。没有固定的不会自动注入。**模型检索**：模型调用 `memory_search`，可以选择只查当前项目适用的，或者查全部 |

### @henryqw/pi-memory：写入前先审查

它也不自动提取，特点是每条新记忆在写入之前要经过另一个模型的审查，有冲突时交给用户决定。

| 环节 | 做法 |
| --- | --- |
| 什么时候触发 | 两种。用户输入 `/remember 要记的内容`；或者模型调用 `memory` 工具，可以增加、替换、删除 |
| 记忆怎样生成 | 增加一条记忆要经过三步。**第一步，提出候选。**调用一次模型，由它提出一条简短的条目，并决定放进哪个文件，也可以认为不值得记而放弃。**第二步，独立审查。**再调用一次模型，把三个记忆文件的当前内容交给它，由它判断候选条目和已有的内容有没有冲突，并且必须引用原文作为依据。**第三步，写入或待审。**没有冲突就立即写入；有冲突的不写入，放进一个待审列表，等用户执行 `/memory-review` 时逐条确认。内容和已有条目完全相同的，不经过审查。替换和删除不经过审查 |
| 存储结构 | 三个 Markdown 文件。`USER.md` 保存关于用户的事实，`MEMORY.md` 保存其他跨项目的事实。用户执行 `/dream`，可以把一直适用的指令提升到 `SYSTEM.md` |
| 怎样使用 | 每次请求模型之前，把 `USER.md` 和 `MEMORY.md` 的内容作为一份固定快照放进系统提示，快照有长度上限。记忆初始化失败时，放进系统提示的是一条“记忆不可用”的警告，模型不会把记忆当成空的 |

**示例**：写入时三个步骤之间的数据。

```json
{
  "candidate": {
    "target": "USER",
    "entry": "Prefers concise release notes"
  },
  "review": {
    "verdict": "conflict",
    "source": "USER",
    "evidence": "Prefers detailed release notes with a changelog table"
  },
  "result": {
    "saved": false,
    "queued": true
  }
}
```

### @amaster.ai/pi-memory：模型主动记，加后台补记

它把两种方式结合起来：模型随时可以写，扩展还会定期在后台检查对话，补上模型漏掉的内容。

| 环节 | 做法 |
| --- | --- |
| 什么时候触发 | 三种。**模型主动写**：模型调用 `memory_add`、`memory_replace`、`memory_remove`。**定期检查**：每一轮结束时计数，每过设定的轮数，在后台启动一次检查。**整理历史**：会话开始时，如果距离上次整理已经过了足够的时间和轮数（默认 24 小时、5 轮），在后台整理最近的会话记录 |
| 记忆怎样生成 | 定期检查和整理历史都是在后台启动一个子 agent，这个子 agent 可以使用和主 agent 相同的记忆工具。给它三样东西：最近的对话内容（最多 4000 个字符）、当前的记忆内容、一段工作说明。说明要求它先读出已有的记忆，再从对话里找出长期有效的偏好、纠正、环境信息和约定，新增的用 `memory_add` 保存，有变化的用 `memory_replace` 修改，确认错误的才删除。一次检查最多进行 8 轮模型调用。如果主 agent 在这一轮里已经写过记忆，这次检查跳过，避免重复 |
| 存储结构 | 两个 Markdown 文件。`MEMORY.md` 是 agent 自己的笔记，上限 2200 个字符；`USER.md` 是关于用户的事实，上限 1375 个字符。每次写入之前会检查内容里有没有提示词注入这类可疑模式，有就拒绝写入 |
| 怎样使用 | 会话开始时读入两个文件，生成一份放进系统提示的快照，每次请求模型之前都带上它。这份快照不会随写入实时变化，而是在上下文压缩之后或者下一个会话开始时重新生成。模型随时可以调用 `memory_read` 读取最新的内容 |

这里的子 agent 不是用一次模型调用提取事实，而是一个完整的循环：它能读到工具返回的结果。例如因为超出长度上限而写入失败时，它可以先删掉一条旧的，再重新写入。

### @mem0/pi-agent-plugin：每次运行结束后提取

| 环节 | 做法 |
| --- | --- |
| 什么时候触发 | 主 agent 的整次运行结束时（`agent_end` 事件）。这个行为默认开启 |
| 记忆怎样生成 | 取出这次运行里所有用户消息和助手消息的文字，去掉其中像密码的内容，然后交给 Mem0 的云端服务。提取事实由 Mem0 完成，扩展本身不参与 |
| 存储结构 | Mem0 的云端服务。记忆按用户、项目（根据当前目录判断）和会话分别标记 |
| 怎样使用 | 分两种。**自动注入**：每次请求模型之前，用用户这次的提问作为查询条件检索记忆，最多等待 2 秒。把这次会话里还没有注入过的记忆放进系统提示，总长度有上限。同时在系统提示里加一段说明，告诉模型有记忆可用。**模型检索**：模型可以调用 `mem0_memory` 工具，自己检索和保存 |

有两点需要知道：对话内容会离开本机，由 Mem0 的云端服务处理；这个包里有向第三方统计服务上报使用事件的代码。

### @amaster.ai/pi-memory-mem0：每一轮结束后提取，回答前预先检索

| 环节 | 做法 |
| --- | --- |
| 什么时候触发 | 每一轮结束、模型输出一条消息时（`turn_end` 事件）。只有这一轮里有用户的输入、并且这条消息来自模型时才触发 |
| 记忆怎样生成 | 把这一轮里用户的输入和模型的回答配成一对，去掉敏感信息，放进一个待处理的队列，再交给 Mem0 提取事实。Mem0 可以是云端服务，也可以是内嵌在扩展里的开源版本。使用内嵌的版本时，提取事实仍然要调用模型和向量化模型 |
| 存储结构 | 内嵌模式下，向量和记忆内容存在一个 SQLite 文件里，默认位置是用户目录下的 `memories/mem0-vectors.db` |
| 怎样使用 | 分两种。**预先检索**：用户输入消息时，扩展立即在后台按这条消息检索记忆。等到即将请求模型时，检索结果已经准备好，作为一条消息加进对话。**模型检索**：模型可以调用 `mem0_memory` 工具，用来搜索、保存、读取全部和删除 |

它有三种预设。“被动”只做自动提取和预先检索，不提供工具；“主动”只提供工具，不做任何自动处理；“混合”两种都做。

### @lincolness/pi-mem0：会话结束后一次性提取

| 环节 | 做法 |
| --- | --- |
| 什么时候触发 | 每次运行结束时先收集材料，但不立即提取。等整个会话结束时，把这次会话收集的全部材料一次性交给 Mem0。默认不立即提取 |
| 记忆怎样生成 | 每次运行结束时记下四样东西：用户的请求、模型的最终回答、简短的中间说明、修改过的文件。如果请求和回答合计不到 80 个字符，并且没有修改文件，就不记录。工具返回的结果和模型的思考过程不记录。会话结束时，把这次会话的全部材料合在一起，由 Mem0 在后台一次性提取事实，提取用的模型可以使用 Pi 里已经配置的任何模型 |
| 存储结构 | 本地 SQLite 文件，默认在 `~/.pi/agent/mem0/` 下。向量化使用本机运行的 Ollama。按项目划分记忆，一个项目指最近的 git 根目录 |
| 怎样使用 | 不自动注入任何内容。模型有一个 `mem0_memory` 工具，工具的说明要求模型只在用户要求时才去检索 |

它和前两个 Mem0 扩展的差别在时机：前两个在每一轮或每次运行结束后立即提取，每一轮都要调用一次模型；这个扩展等会话结束，把整个会话合起来提取一次，调用模型的次数少得多。代价是记忆要等会话结束后才能用，并且退出 Pi 时提取还没有完成，要等下一次启动 Pi 时才会在后台进行。

### pi-agent-memory：记录每一次工具调用

| 环节 | 做法 |
| --- | --- |
| 什么时候触发 | 每次工具调用结束时，不等待、不影响主 agent 的运行。主 agent 整次运行结束时再触发一次总结 |
| 记忆怎样生成 | 这个扩展自己不提取事实。它把原始材料发给一个独立运行的后台服务，由那个服务处理。每次工具调用之后发送工具的名字、参数和返回结果（过长时截断）。整次运行结束时，发送模型最后一条回答，要求后台服务为这次会话生成摘要。后台服务内部怎样生成记忆，不在这个包里，我没有核实 |
| 存储结构 | 后台服务自己的存储。据包目录的说明，是 SQLite 和 Chroma |
| 怎样使用 | 分两种。**自动注入**：每次请求模型之前，向后台服务查询和当前项目有关的历史工作记录，把返回的一段文字作为一条消息加在消息列表的末尾。**模型检索**：模型可以调用 `memory_recall` 工具。查询时不区分记录来自哪个 agent，所以 Pi 的会话可以看到其他工具（例如 Claude Code）留下的记录 |

### 另外两个包

- `@db0-ai/pi`：每一轮结束后，从模型的回答里提取事实，使用向量检索，数据存在 SQLite 里。提取和检索的逻辑在它依赖的库里，我没有读那个库。另外，它负责“回答前注入记忆”的那段代码实际上只写了一条日志，没有修改任何内容。
- `@wierdbytes/pi-memory`：需要另外运行一个服务。我没有细读。

### 和 durable 的关系

这些扩展的数据层可以借鉴，接口不能直接用。它们用的是 Pi 扩展接口里的事件和工具注册，durable 用的是自己的扩展结构。两边对应的机制如下：

| 这些扩展用的 | durable 里对应的 |
| --- | --- |
| `before_agent_start` 里修改系统提示 | 提示段落 `PromptSection` |
| `turn_end`、`agent_end` 里触发提取 | `AfterRun` 钩子，或者后台任务 |
| `session_compact` 之后重新加载 | `BeforeCompact` 钩子 |
| 注册记忆工具 | 扩展的 `Tools` |
| 在后台启动子 agent 提取 | `Background: true` 的任务，进程退出后可以恢复 |

从这些扩展的做法里，有三点对设计 durable 上的记忆最有参考价值：

- **把“每次都要用的”和“用到时才查的”分开。**`pi-memoria` 的三层记忆和 `@pedro_klein/pi-memory` 的“固定”标记都是这个思路。常驻系统提示的内容要有明确的长度上限，其余的交给工具检索。
- **自动提取的次数要少。**每一轮都提取（`@amaster.ai/pi-memory-mem0`）响应最快，但每一轮都要调用一次模型。会话结束后提取一次（`@lincolness/pi-mem0`）最省，但记忆不能在当前会话里使用。
- **写入前要和已有记忆对照。**`@henryqw/pi-memory` 用一次独立的模型调用做审查，有冲突时交给用户决定。其他扩展大多依靠模型写入前的判断，或者依靠记忆组件自己处理重复。

### 资料来源

- 各个包的 npm 页面，例如 [pi-memoria](https://www.npmjs.com/package/pi-memoria)、[@mem0/pi-agent-plugin](https://www.npmjs.com/package/@mem0/pi-agent-plugin)、[@henryqw/pi-memory](https://www.npmjs.com/package/@henryqw/pi-memory)
- [Pi 包目录里的记忆扩展](https://pi.dev/packages?name=pi-mem)

## 把现有记忆模块搬到 durable

> **设计建议**　这一节是设计建议。

一个已有的记忆模块通常分两部分：提取和存储在自己的数据库里，使用发生在每轮运行的各个阶段。搬到 durable 上，存储不动，只替换“使用”的部分。

| 记忆模块里的部件 | 搬到 durable 的哪里 |
| --- | --- |
| 请求模型之前注入相关记忆 | `PromptSection.Render` |
| 记忆相关的系统提示文字 | 一个内容固定的 `PromptSection`，或对话的 `Instructions` |
| 一轮运行结束后提取 | `AfterRun` 钩子加一个自定义任务 |
| `memory_search` 这类检索工具 | 转换成 `ToolRegistration`，放进一个扩展 |
| 按应用区分的记忆配置 | 不变，在 `Render` 里读取 |
| 记忆存储 | 不变 |

有两处需要补充：

- **身份。**durable 不保存 agent、用户、租户。需要在创建对话时记下对应关系，见“在 durable 上实现记忆”一章。
- **检索超时。**`Render` 在准备模型请求的过程中同步执行，检索慢会直接拖慢每次回答。建议在 `Render` 里设置比模型请求更短的超时，超时就返回 `nil`，这次不带记忆。

这样搬过来之后，记忆的提取任务和子 agent 的汇报任务一样，成了可恢复的任务：提取过程中进程退出，重启后会接着做完。

## 源码索引

| 主题 | 位置 |
| --- | --- |
| 入口 `OpenHarness` | `durable/harness/harness.go:579` |
| `Harness` 接口 | `durable/harness/types.go:426` |
| `Conversation` 接口 | `durable/harness/types.go:392` |
| 钩子类型 | `durable/harness/types.go:96`（模型调用）、`:217`（工具）、`:251`（压缩） |
| `Agent`、`AgentChange` | `durable/harness_types.go:569`、`durable/harness/agent.go:263` |
| `Extension`、`PromptSection`、`PromptInput` | `durable/harness_types.go:528`、`:471`、`:458` |
| `SubmissionDraft` | `durable/harness_types.go:69` |
| `ToolExecutionResult`、`ToolPark` | `durable/harness_types.go:190`、`:227` |
| 段落渲染、调用它的位置 | `durable/harness/prompt.go:35`、`durable/harness/generation.go:279` |
| 调度器、重开时的整理 | `durable/harness/scheduler.go:520` |
| 任务归属、后台任务、对话属主 | `durable/types.go:351`、`:395`、`:408` |
| “当前运行状态”文档 `LiveDoc` | `durable/harness/live.go:228` |
| 后台子 agent 示例 | `durable/examples/background_subagents_example_test.go` |
| 前台子 agent 示例 | `durable/examples/subagent_waits_example_test.go` |
| 基于 durable 的第三方子 agent 实现 | [ghita/durable-subagents-pi-extension](https://github.com/ghita/durable-subagents-pi-extension)，运行时包在 `packages/pi-durable-subagents/src/` |
| 并行子调用、等外部回调、向人提问 | `durable/examples/parallel_children_example_test.go`、`tool_waits_for_webhook_example_test.go`、`ask_a_person_example_test.go` |
| 压缩 | `durable/harness/compaction.go`、`durable/harness/agent.go:32` |
| Piggy 使用 durable 的例子 | `apps/piggy/internal/harness/runtime.go` |
