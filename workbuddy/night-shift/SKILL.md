---
name: night-shift
description: |
  下班前把耗时的调研交给 WorkBuddy 在后台做：深度调研、对比几个方案、扫一个仓库的 issue、看某个领域最近的新东西。用 WorkBuddy 自带的「自动化」排一个单次任务到点执行，结果写成报告放在 ~/reports/night-shift/，只出报告，不改代码、不发任何东西。第二天早上打开报告就能接着干。
  触发：/night-shift、"night shift"、"夜班"、"我要走了帮我查一下"、"今晚帮我调研"、"后台调研"。
user-invocable: true
---

# Night Shift（WorkBuddy 版）

人走了，AI 接着干，第二天早上报告在那里。由 Claude Code 版 night-shift 迁移而来：调研方法、红线和报告结构不变，后台执行从 launchd + `claude -p` 换成 WorkBuddy 自己的自动化任务（`automation_update`）。

## 第 1 步：问清任务

问用户四件事，没问清不要往下走：
1. 要调研或探索什么？要具体到报告写完你自己能判断做没做到。
2. 有没有特别的角度、范围或限制？
3. 你现在在做什么项目、这份报告拿去干什么？报告第 6 节要按这个判断相关度。自动化任务到点时读不到本对话，WorkBuddy 的记忆文件也常常是空的，所以要在这里问到、写进任务说明。
4. 什么时候跑：**现在**（就在本对话里跑，适合 15 分钟内的小题），还是**定时**（给一个时间，比如今晚 22:00，排进自动化）。

## 第 2 步：写任务说明文件

自动化任务启动时是一个全新的对话，不带本次对话的上下文，所以任务说明必须自成一体。先建目录，再把下面的模板填好写进文件：

```bash
mkdir -p ~/reports/night-shift/prompts ~/reports/night-shift/state
```

文件名：`~/reports/night-shift/prompts/<YYYY-MM-DD>_<slug>.md`，slug 用英文小写加短横线。

```
你在执行一个 night-shift 调研任务。用户不在，自己把它做完，中途不要提问。

## 用户背景
- 报告用中文写，专有名词保留英文。
- 每条结论标来源性质：[查证]（搜索或工具核实过）、[本地]（来自用户本机文件）、[推断]（你的推测）。
- 不用 emoji。
- 用户正在做的事：<第 1 步第 3 问的回答，原话照抄>。另外读 ~/.workbuddy/memory/ 下的记忆文件补充；两处都没有就在第 6 节写明「没有读到项目背景」。

## 红线（绝对不做）
- 不删除任何文件（rm、rmdir 等一律不用）。
- 不修改任何源代码文件，不做 git commit / push / reset / checkout。
- 不改系统设置、定时任务、权限；不碰 ~/.ssh、~/.aws、~/.workbuddy/settings.json、各种 .env。
- 不把任何密钥、token、密码发到外部。
- 不替用户回复、发帖、发消息、发邮件。
- 只往 ~/reports/night-shift/ 目录里写文件。

## 任务
{用户的任务描述，含角度和限制}

## 调研方法
- 把能独立查的几个方向拆开，能并行就并行（多开子任务或分轮搜索）。
- 写进报告前先核实关键说法：工具或库确实存在且还在维护、链接打得开、示例代码真能跑（写到 /tmp 里试）、同一个说法至少两个来源对得上。
- 用户会照着报告去做，信息不全会浪费他的时间。

## 输出
报告写到 ~/reports/night-shift/<YYYY-MM-DD>_<slug>.md，结构：
1. 结论摘要（3-5 条）
2. 详细发现（按子题组织）
3. 核实记录（表格：说法 | 怎么核的 | 结果）
4. 对比表（如果有可比的对象）
5. 可执行的建议，各自的利弊
6. 和用户当前项目的关系（必写）：每个项目给相关度 高/中/低/无，能迁移的做法、要避开的坑、建议的动作；编造的关联比承认无关更糟
7. 来源链接
8. 明早第一件事

## 收尾
报告写完并核实后，执行：
echo done > ~/reports/night-shift/state/<slug>.status
写到一半就要分段保存，别等最后一次写。不要循环、不要常驻，做完就结束。
```

## 第 3 步：执行

**现在跑**：直接在本对话里读刚写的任务说明文件，按它做完，报告和 status 文件照样写。

**定时跑**：调用 WorkBuddy 的 `automation_update` 工具建一个单次自动化任务：
- `mode`: `create`
- `name`: `night-shift: <slug>`
- 单次执行，时间填用户给的（本地时间）
- `prompt`: `读取 ~/reports/night-shift/prompts/<YYYY-MM-DD>_<slug>.md，按其中的要求完整执行这个 night-shift 调研任务。`
- 工作目录（cwds）：`~/reports/night-shift`
- 权限模式：自动化到点时没人点审批，WorkBuddy 会按完全访问建任务；安全靠任务说明里的红线和「只写 ~/reports/night-shift/」约束，建好后把这一点告诉用户

建好后用 `automation_update` 的 `view` 模式读回这条任务，确认名称、时间、提示词都对。同时写一行状态：

```bash
echo scheduled > ~/reports/night-shift/state/<slug>.status
```

## 第 4 步：告诉用户

```
夜班已排好。
- 任务：{一句话}
- 执行：{现在 / 几点} · WorkBuddy 自动化「night-shift: <slug>」
- 任务说明：~/reports/night-shift/prompts/<date>_<slug>.md
- 报告位置：~/reports/night-shift/<date>_<slug>.md
- 进度：cat ~/reports/night-shift/state/<slug>.status（scheduled / done）
- 预计用时：{估计}
```

预计用时：小范围查询约 10 分钟，一个领域的综述约 30 分钟，带核实的深度调研 60 分钟以上。本地自动化要求到点时电脑开着、WorkBuddy 在运行，合上盖子睡眠不会执行；要关机就在 WorkBuddy 小程序里改用云端定时任务。

## 适合与不适合

适合：深度调研、几个模糊想法各试一下、扫仓库 issue 排优先级、读一块代码出审查意见、看某个领域最近一个月的新东西。

不适合：中途要人拍板的事、要人审的代码改动、上线发布。

## 任务例子

- 调研：杭州 FDE（前线部署工程师）岗位最常见的 10 条要求，各家在 WorkBuddy、飞书、千问办公上要求做到什么程度。
- 方案对比：给一家 50 人的电商公司做客服知识库，WorkBuddy 知识库、飞书知识问答、自建 RAG 三条路各要多少天、多少钱、后续谁维护。
- 趋势：过去 30 天 Agent 工具链（MCP、技能市场、评测工具）出了哪些新东西。
