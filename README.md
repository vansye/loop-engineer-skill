# Loop Engineer

> **AI 改代码总翻车？不是 AI 不行，是你没有 Loop。**  
> *AI keeps breaking things? It's not the AI — it's the lack of a loop.*

Loop Engineer 是 Claude Code 的规划型 skill，帮你把"让 AI 改代码"从**开盲盒**变成**闭环流水线**——每一轮改什么、怎么验、失败了怎么退，全部提前定义好，机器可判定，不改完不放过。

---

## 痛点 → 方案

| 你在经历的 | Loop Engineer 怎么解决 |
|-----------|----------------------|
| AI 一次改太多，改崩了不知道哪行出问题 | **目标分层**：每轮只改一个最小可验证目标（10-30 分钟），不改完不进下一轮 |
| 改完"看起来没问题"，一跑就挂 | **Harness 验证**：每个改动绑一条 shell 命令，验证通过才算完成 |
| 失败了只能 `git checkout .`，没改完的代码也丢了 | **分层回滚**：根据场景自动选择 git_stash / git_revert / manual_prompt，不丢未提交工作 |
| Claude 上下文一满，进度全丢，还得从头说 | **持久化状态**：`loop-state.yaml` 记录进度，重启自动恢复 |
| 目标模糊，做一半发现方向错了 | **Gate Check 硬拒绝**：目标树不达标直接拒绝，不让你浪费时间跑错方向 |
| 每次改代码都提心吊胆，不敢让 AI 放手干 | **可重复的闭环**：same harness, same standard, every round |

---

## 怎么工作？一句话

```
接收目标树（来自上游/用户）→ Gate Check 验收 → 设计 Harness → 生成 Loop 方案
```

这个 skill **不猜你想要什么**。它只对已经说清楚的目标负责——说不清楚？它会让你先去 /grill-me 或 /superpower 想清楚再来。

---

## 一分钟上手

```bash
# 1. 安装：把 SKILL.md 放到项目技能目录
mkdir -p .claude/skills/loop-engineer
cp /path/to/SKILL.md .claude/skills/loop-engineer/SKILL.md

# 2. 调用
@loop-engineer 帮我建立开发流程
```

三个步骤走完：

1. **提供目标树**（`goal_tree` YAML，手动写或上游 skill 生成）
2. **过 Gate Check**——6 项验收，一条不过就拒绝 + 给出修正建议
3. **执行 loop**——每轮改代码 → 跑 harness 验证 → 通过继续 / 失败回滚

如果项目已有 pytest/jest 等测试体系，走**快速通道**，跳过诊断直接生成 harness。

---

## 五大核心抽象

| 抽象 | 一句话 | 落地 |
|------|--------|------|
| **目标可验证** | 每个目标都有机器判定的"做完"标准 | harness: `input → expected → failure_signal` |
| **边界随目标** | 定目标时就定"不做什么" | 每层附带 `dont` / 不做清单 |
| **失败有降级** | 挂了有路退，不是硬躺 | git_stash / git_revert / manual_prompt 按场景选 |
| **目标分层** | 大目标拆小，不一锅端 | 三层树：终极 → 阶段 → 轮次 |
| **错误可恢复** | 断连、重启、失败都不丢进度 | `loop-state.yaml` 自动持久化 |

---

## 完整工作流

```mermaid
flowchart LR
    Input["🎯 goal_tree / raw_idea"] --> GC["🔍 Gate Check<br/>6项验收"]
    GC -- 不通过 --> Reject["❌ 拒绝报告<br/>+ 修正建议"]
    GC -- 通过 --> H["🛠️ 设计 Harness<br/>含回滚策略"]
    H --> L["🔄 生成 Loop 方案"]
    L --> Out["📦 CLAUDE.md<br/>.harness/ 文件"]
```

细节：

- **Phase 1** — 诊断项目类别（新项目 / 半成品 / 有测试无 loop / 有 Claude Code 无 loop / 成熟项目）
- **Phase 2 (Gate Check)** — 验收目标树：6 项检查，不过硬拒绝
- **Phase 3** — 设计 Harness（含 Rollback 策略：git_stash / git_revert / manual_prompt）
- **Phase 4** — 生成 Loop 方案（触发方式 / 每轮动作 / 检查点 / 终止条件）
- **Phase 5** — 输出可执行计划 + 风险清单

---

## 输出物

### 标准版（多模块项目）

```
project/
├── CLAUDE.md                  # 主入口：工作流 + 核心规则
├── .claude/
│   ├── CLAUDE.md              # 项目详情：状态/命令/配置
│   ├── rules/
│   │   └── always.md          # 全局执行约束
│   └── settings.local.json    # 权限 + hook
└── .harness/
    ├── config.yaml            # 验证工具配置
    └── loop-state.yaml        # ⭐ 持久状态（自动维护，跨会话恢复）
```

### 精简版（单文件/小项目）

```
project/
├── CLAUDE.md                  # 工作流 + 规则 + 项目状态合并
└── .harness/
    ├── config.yaml            # 核心验证（2-3 条）
    └── loop-state.yaml        # 运行时状态（自动维护）
```

---

## 判定标准

| 条件 | 结果 |
|------|------|
| `goal_tree` 通过 Gate Check | ✅ 进入 harness 设计 |
| `goal_tree` 未通过 Gate Check | ❌ 硬拒绝 + 给出修正建议 |
| 输入是 `raw_idea` | 📋 输出追问清单，不翻译 |
| 连续 2 轮验证失败 | ⏸️ 强制暂停，记录到 `loop-state.yaml` |
| 指定 `--turbo` 且 Gate Check 通过 | ⚡ 跳过对话，直接出文件 |
| 所有 L3 完成且验证通过 | 🎉 Loop 结束 |

---

## 什么时候用 / 什么时候别用

### ✅ 推荐场景

- **新项目**起手——先建 baseline loop，后面每轮都有安全感
- **已有代码但流程混乱**——加一层 harness 和状态跟踪，改代码不心慌
- **用 Claude Code 但经常改崩**——loop 让你敢让 AI 放手干活
- **想学习 Loop Engineering 方法论**——这个 skill 本身就是一份可执行教材

### ❌ 不适合

- **线上 bug 紧急修复**——先修再补流程
- **一次性脚本**——用完即弃，不需要 loop
- **已有成熟 CI/CD + 测试 + 规范**——你已经有了，不需要这个
- **纯探索**——先走 /grill-me 想清楚目标再来

---

## 与其他 Skill 的关系

```
loop-engineer（规划层）—— 先想清楚做什么、怎么验
   │
   ├── code-gen（执行层）      → 生成 loop 所需的文件
   ├── test-runner（验证层）   → 执行 harness 验证命令
   └── git-ops（提交层）       → loop 完成后提交变更
```

loop-engineer 是**规划层**，不替你写代码，只出计划和验证体系。执行层由下游 skill 负责。

---

## 典型场景

### 场景 1：新项目，没有 baseline

> **你**：刚创了一个 Flask 项目，帮我搭开发流程。  
> **loop-engineer**：诊断 → 输出三轮基线计划  
> 1. 让项目可运行（`curl localhost:5000` 返回 200）  
> 2. 加接口测试（`pytest` 全部通过）  
> 3. 建立 CLAUDE.md + .harness 配置  
> 每轮 15-20 分钟，从哪轮开始？

### 场景 2：有脚本，改一次崩一次

> **你**：写了个脚本，经常改坏，但手动测太累。
> **loop-engineer**：加语法检查 harness → 加功能测试 harness → 建 CLAUDE.md 工作流

### 场景 3：已有 pytest，想自动跑

> **你**：项目有 pytest，但每次改完还要手动敲命令跑。  
> **loop-engineer**：走快速通道，直接设计 harness：`pytest tests/` → 全通过才算完

---

## License

MIT

---

# English Version

## Loop Engineer

> **AI keeps breaking your code? It's not the AI — it's the lack of a loop.**

Loop Engineer is a planning skill for Claude Code that turns AI-assisted development from **a gamble** into **a closed-loop pipeline** — every round has a defined goal, a machine-checkable validation, and a fallback if it fails.

---

## Pain → Solution

| The Pain | How Loop Engineer Solves It |
|----------|---------------------------|
| AI changes too much at once, hard to pinpoint what broke | **Layered goals**: one minimal change per round (10-30 min), no next round until verified |
| Changes "look right" but crash at runtime | **Harness validation**: every change has a shell command that must pass |
| Rollback is messy — `git checkout .` loses everything | **Layered rollback**: git_stash / git_revert / manual_prompt per scenario, preserves uncommitted work |
| Context window fills up, progress lost | **Persistent state**: `loop-state.yaml` survives restarts, auto-resume |
| Vague goals lead to wrong direction mid-way | **Gate Check hard reject**: rejects unexecutable goals before you waste time |
| Afraid to let AI work autonomously | **Repeatable loop**: same harness, same standard, every round |

---

## How It Works

```
Receive goal tree → Gate Check → Design harnesses → Generate loop plan
```

This skill **does not guess goals**. It only takes responsibility for goals that have been clearly stated. Not clear yet? Go to /grill-me or /superpower first.

### Quick Start

```bash
mkdir -p .claude/skills/loop-engineer
cp /path/to/SKILL.md .claude/skills/loop-engineer/SKILL.md
# Then in Claude Code:
@loop-engineer help me set up a development workflow
```

### Five Core Abstractions

| Abstraction | Meaning |
|------------|---------|
| **Verifiable goals** | Machine-checkable "done" criteria |
| **Boundaries with goals** | Define what NOT to do when defining the goal |
| **Graceful failure** | git_stash / git_revert / manual_prompt per scenario |
| **Layered goals** | Tree: ultimate → phases → rounds |
| **Recoverable errors** | `loop-state.yaml` persistence across sessions |

### When to Use

- **New project** — establish a baseline loop before writing real code
- **Existing messy codebase** — add harness + state tracking, stop breaking things
- **Claude Code without guardrails** — loop lets you trust the AI to work autonomously
- **Learning Loop Engineering** — this skill is an executable textbook

### When NOT to Use

- Emergency hotfix (fix first, add workflow later)
- One-off script (use once, discard)
- Already mature CI/CD + testing (you don't need this)
- Pure exploration (go to /grill-me first)

---

## License

MIT
