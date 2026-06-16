# Loop Engineer

<!-- markdownlint-disable MD033 -->

**规划型 Skill for Claude Code —— 帮项目建立可验证、可重复的 loop 工程体系。**

```
诊断项目 → 翻译为目标树 → 设计 Harness → 生成 Loop 方案
```

---

## 概念

### 什么是 Loop Engineering？

Loop Engineering 是一套方法论，核心是把开发过程拆成 **短闭环**：

1. 每轮只改一个最小的可验证目标
2. 每次修改都有固定的验证方式（harness）
3. 验证通过才进入下一轮
4. 失败时有明确的回滚路径

它不是"自动化越多越好"，而是 **"目标定义能力"** 驱动的流程设计。

### 四个核心抽象

| 抽象 | 含义 | 落地方式 |
|---|---|---|
| **目标可验证** | 每层目标都有机器可判定的完成标准 | harness 的 `input → expected → failure_signal` |
| **边界随目标** | 定义目标时就同时定义"本轮不改什么" | 每层目标附带 `boundary` / 不做清单 |
| **失败有降级** | 验证失败时不停滞，有明确后退路径 | 每步定义 `failure_handler` / `rollback` |
| **目标分层** | 大目标不硬塞进一轮 loop | 三层目标树：终极 → 阶段 → 轮次 |

---

## 安装

将 `SKILL.md` 放到项目的 Claude Code 技能目录中：

```bash
# 在你的项目目录下
mkdir -p .claude/skills/loop-engineer
# 将 SKILL.md 复制到这个目录
cp /path/to/SKILL.md .claude/skills/loop-engineer/SKILL.md
```

之后在 Claude Code 中调用：

```text
帮我建立开发流程
```

或直接引用 skill 名称：

```text
@loop-engineer 诊断这个项目并输出目标树
```

---

## 快速开始

### Step 1：调用 skill 诊断项目

在 Claude Code 中运行：

```text
@loop-engineer 帮我分析这个项目的状态，建立 loop 开发流程
```

### Step 2：Claude 输出目标树

loop-engineer 会读取项目文件，输出三层目标树：

- **L1 终极目标** — 整个项目要达成什么
- **L2 阶段目标** — 3-5 个里程碑
- **L3 轮次目标** — 每轮 10-30 分钟的可验证任务

### Step 3：确认计划后开始执行

每轮执行 → 跑 harness 验证 → 通过继续 / 失败回滚。

---

## 工作流程

```
输入：项目类型 + 目标 + 已有条件 + 约束
  │
  ▼
Phase 1 ─── 诊断项目状态
  │  ─ 新项目：从零建基线
  │  ─ 半成品项目：先修可运行性
  │  ─ 有测试但无 loop：走 harness-first 快速通道
  │  ─ 有 Claude Code 但无 loop：补充验证
  │
  ▼
Phase 2 ─── 翻译需求为目标树
  │  L1 终极目标     → 完成标准 + 不做清单
  │  L2 阶段目标     → 每阶段完成标准 + 不做清单
  │  L3 轮次目标     → 每轮验证命令 + 边界
  │
  ▼
Phase 3 ─── 设计 Harness
  │  每层目标配固定验证：
  │  input → expected → failure_signal → rollback
  │
  ▼
Phase 4 ─── 生成 Loop 方案
  │  定义：触发方式 / 每轮动作 / 检查点 / 失败处理 / 终止条件
  │
  ▼
Phase 5 ─── 输出可执行计划
  输出：目标树 + harness + loop 步骤 + 风险清单 + 下一步建议
```

### 备选路径：Harness-First 快速通道

如果项目**已有测试体系**（pytest / jest / CI 等），跳过 Phase 1-2，直接从 Phase 3 开始，从已有测试反推 harness 和 loop。

---

## 输出物

### 标准版（多模块项目）

```
项目/
├── CLAUDE.md                  # 主入口：工作流 + 核心规则
├── .claude/
│   ├── CLAUDE.md              # 项目详情：状态/命令/配置
│   ├── rules/
│   │   └── always.md          # 全局执行约束
│   └── settings.local.json    # 权限 + hook
└── .harness/
    └── config.yaml            # 验证工具配置
```

### 精简版（单文件/小型项目）

```
项目/
├── CLAUDE.md                  # 工作流 + 规则 + 项目状态合并
└── .harness/
    └── config.yaml            # 只配核心验证（2-3 条）
```

---

## 与 Claude Code 其他 skill 的关系

```
loop-engineer（规划层）—— 先想清楚做什么、怎么验
   │
   ├── code-gen（执行层）      → 生成 loop 所需的文件
   ├── test-runner（验证层）   → 执行 harness 验证命令
   └── git-ops（提交层）       → loop 完成后提交变更
```

---

## 示例

### 场景 1：新项目

> 用户：我刚创建一个 Flask 项目，帮我建立开发流程。
>
> loop-engineer：诊断 → 输出三轮基线计划
> 1. 让项目可运行（`curl localhost:5000` 返回 200）
> 2. 添加接口测试（`pytest` 通过）
> 3. 建立 CLAUDE.md 工作流

### 场景 2：有脚本无验证

> 用户：我写了一个脚本，能跑但经常改坏。
>
> loop-engineer：添加语法检查 harness → 功能测试 harness → 建立工作流

### 场景 3：已有测试，走快速通道

> 用户：项目有 pytest，但每次改完还要手动测。
>
> loop-engineer：跳过诊断，直接从 harness 定义开始 → 生成简单 loop

更多示例见 `SKILL.md` 中的完整对话。

---

## License

MIT
