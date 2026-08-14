# OPC Harness

**你负责做产品，AI 负责把它做出来。**

OPC Harness 不替你做产品判断，也不是一键生成应用。它负责把 AI 开发过程里的工程复杂度、项目状态和交接规则尽量藏起来。

它是给**不以工程为主业的独立产品人**准备的一套 AI 开发工作流——面向 **OPC**（One-Person Company，一人公司 / 独立产品人）。希望你把主要精力放在产品判断、体验和拍板，而不是 Git、端口、Docker 和部署状态。

**目前开源的 v0.1 先解决最基础的一件事：Project Truth（项目事实）。**

它让 AI（以及下一个接手的窗口）分清：

* 什么已经决定；
* 什么正在实现；
* 什么只存在于预览；
* 什么已经经过验证；
* 什么真的上线了。

因为长期 AI Coding 最麻烦的往往不是 AI 不会写代码，而是项目做久以后，「产品决定」「当前代码」「预览版本」「线上版本」开始变成四个不同的世界。

完整方向是把这层继续延伸到实现、预览、验证和发布：工程检查尽量交给 Harness，**对人只给结论，不给人塞基础设施课。**

如果你已经很熟悉 Git、worktree、CI/CD，并且喜欢精细控制 Agent，这可能不是给你的。  
如果你只想持续把产品做下去，不想同时兼职项目经理、Git 管理员和运维——这就是它想解决的问题。

---

## 为什么需要它

**普通 AI Coding**

```text
想法 → 开始改代码 → 越做越多
    → 版本混乱 / Agent 失忆 / 不知道线上是哪版
    → 你被迫开始学工程管理
```

**OPC Harness**

```text
想法 → 先建立产品事实与边界
    → AI 按固定施工协议执行
    → 独立验证 → 预览 → 生产证据确认
    → 你继续做产品判断、体验与拍板
```

```text
OPC 有一个产品想法
        ↓
AI 帮他把事情拆开
        ↓
Harness 负责：
- 保持产品目标和边界
- 记录当前项目事实
- 区分 决定 / 实现 / 验证 / 线上
- 让不同 Agent 接力不丢上下文
- 自动做必要的工程检查
- 把 branch / port / deploy 等复杂度藏起来
        ↓
用户把主要精力留给产品判断、体验和拍板
        ↓
产品稳定迭代并真实上线
```

---

## 一张图：人 · Harness · 工程世界

```text
产品人（OPC）
  │
  │ 主要负责：目标 / 体验 / 拍板 / 验收纠偏
  ↓
┌──────────────────────────┐
│       OPC Harness         │
│                          │
│  Product Truth           │  ← v0.1 已开源（本仓库）
│  Task / Change           │  ← 路线图
│  Implement               │
│  Verify                  │
│  Preview                 │
│  Release / Production    │
└──────────────────────────┘
  ↓
Coding Agents / Tools / Git / Infra
（用户默认不必理解这些）
```

重点不是「教你成为更好的工程师」，而是：

> **让你不用成为工程师，也能更安全地用越来越强的 Coding Agent 做长期真实产品。**

Harness 是你和复杂工程世界之间的**缓冲层**。

---

## 现在开源了什么（诚实版）

完整 OPC Harness 在真实产品施工里已经长出多块（施工三角色、发布基线、Production Gate、Dev Preview、冲突协议等）。  
**本仓库 v0.1 先开源最底层：Project Truth（项目事实层）。**

没有统一事实，后面的预览、验证、发布都会建立在沙子上。

| 模块 | 作用（对人） | 本仓状态 |
|------|----------------|----------|
| **Product Truth** | 决定 ≠ 实现 ≠ 验证 ≠ 线上；Agent 不准猜 | **已交付** |
| Task / Change | 「正在改」≠「已经成立」 | §4 Active Change 已有骨架 |
| Implement / Verify | 固定施工与独立验收 | 协议思想已验证；**模板待抽入** |
| Preview | 一个入口看改动，不必懂端口 | **路线图** |
| Release / Production | 冻结可发布版本；无 live 证据不说「已上线」 | §2 字段已有；**探针 Skill 待 v0.2** |

### 十分钟上手（v0.1）

把这些拷进你的产品仓库：

| 文件 | 干什么 |
|------|--------|
| `template/PROJECT_STATE.md` | 现在到底是什么 |
| `template/DECISIONS.md` | 为什么这样定 |
| `template/AGENTS.md` | 每个新 Agent 必须怎么确认世界 |
| `template/.cursor/skills/project-truth/` | 「以前做过吗 / 线上哪版 / 两个 Agent 说法不同」时查证，不准猜 |

然后对 Cursor 说一句：

> 以后按这套协议工作。开工前先读 `PROJECT_STATE.md`。

填空时：不知道的生产字段写 `verify-needed`，**不要猜**。

- 中文一页介绍：[`docs/INTRO.zh.md`](docs/INTRO.zh.md)
- 填好后应该长这样：[`examples/filled-project-state.md`](examples/filled-project-state.md)
- 机制从哪借、明确不借什么：[`docs/MECHANISM_EXTRACT.md`](docs/MECHANISM_EXTRACT.md)

### 小词典（只记一次）

| 词 | 意思 |
|----|------|
| **OPC** | One-Person Company：一人公司 / 独立产品人 |
| **决定 / 实现 / 验证 / 生产** | 四件不同的事实，不要塌成一句「做好了」 |
| **tip** | 某条代码线当前指向的版本（给 Agent 用） |
| **official** | 你当成正式产品的那条线，不是「这个聊天窗口打开的文件」 |
| **verify-needed** | 故意写未知；禁止用聊天记忆填 |

---

## 真实案例：为什么需要 Project Truth

> 问题不是 AI 不聪明，而是项目没有统一事实源。

开发中出现过：一个 Agent 说「命名从没改过」，另一个却从临时存放区找到了历史实现；预览里已经换了名字，线上标题却还是旧的。  
三个窗口，三个世界。

完整叙述（已脱敏）：[`examples/case-three-worlds.md`](examples/case-three-worlds.md)  
填完的地图长什么样：[`examples/filled-project-state.md`](examples/filled-project-state.md)

这证明的不是「多 Agent memory 模板」，而是：

> **长期做真实产品时，人和 Agent 必须共享同一份「现在到底发生了什么」。**

---

## 成功标准（不是看 stars）

找 3～5 个会用 Cursor、但不是工程师的人。只给上面那一句协议。十分钟后问：

1. 知不知道哪一个才是正式版本？
2. 新开的 Agent 会不会先读项目状态，而不是重新猜？
3. 当你说「我记得以前做过」时，Agent 还会不会武断说「没有」？

有 2～3 人觉得省脑子，就值得继续把 Preview / Release 层开进来。

---

## 明确不做

- 不模拟一家软件公司（不要 12 个角色 Agent）
- 不把用户推进 slash 命令森林或 Spec 流程机
- 不教用户管理 worktree / 端口 / Docker
- 不为了 Harness 再引入一个更复杂的 Harness

---

## 名称

| 层 | 名字 |
|----|------|
| 项目 | **OPC Harness** |
| 当前开源能力 | **Project Truth** |
| 一句话 | 产品人与工程世界之间的缓冲层 |

License: MIT
