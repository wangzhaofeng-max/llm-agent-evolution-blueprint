# LLM Agent Self-Evolution Architecture Blueprint

> 一套自演化 LLM Agent 生态的架构蓝图与方法论。沉淀自一年期车载嵌入式领域真实落地实战，剥离业务代码后仅保留方法论级抽象与架构图。

## 概述

本仓库记录了在工程实战中跑通的 LLM Agent 工程化体系：

- **三层自演化闭环**：让 Agent 在协作中持续学习、反思、避免重犯错误
- **多 Agent 协作框架**：策略级主 Agent + 执行级子 Agent 池 + 跨 session 接力机制
- **AI 工具链与 Skill 集**：MCP Server + Skill 集 + 全自动开发管线
- **LLM 自维护知识库**：3,618 文件 / 41 MB 的研究 wiki，由 Agent 自动写入维护
- **AI 防御研究**：anti-sycophantic completion / hallucination 缓解策略

适合参考的场景：
- 嵌入式 / 工控 / 汽车软件领域引入 AI 工程
- 多 Agent 协作框架设计
- LLM Agent 长期记忆与自演化机制
- 跨 session / 跨 Agent 知识沉淀

---

## 一、三层自演化闭环（核心方法论）

![Self-Evolution Loop](diagrams/1-self-evolution.png)

让 LLM Agent 不只是"执行任务"，而是在执行过程中持续进化：

| 层 | 触发 | 机制 | 产出 |
|---|---|---|---|
| ① 主动学习 | cron daily | 扫描新进 sources，自动抽取实体、生成跨页关联 | entity 创建 / 更新 |
| ② 被动反思 | Stop hook（会话结束）| reflection-queue 分析用户纠正信号，沉淀 feedback memory | 长期记忆 |
| ③ 预防召回 | UserPromptSubmit hook（新任务进入）| memory-recall 按上下文匹配历史教训，注入到当前 prompt | 避免重犯 |

三层共享一个 LLM Wiki 作为单一可信源：
- **3,618 文件 / 41 MB**（实测部署规模）
- 50+ entity 知识页 + 30+ synthesis 综合分析
- 1,132 条 agent 事件流 + 19 次 session handoff

人类只做两件事：**curate sources**（提供原始资料）和 **ask & guide**（提问与引导）。其余的 entity 抽取、关联生成、纠正沉淀、教训召回全部由 Agent 自动维护。

---

## 二、多 Agent 协作架构

![Multi-Agent Collaboration](diagrams/2-multi-agent.png)

实战峰值：**4 个主 Agent + 68 个子 Agent 协同**。

- **第 1 层 · 主 Agent（策略级）**：每个负责一类高层任务（架构调研 / 代码评审 / 文档撰写 / 测试集成等）
- **第 2 层 · 子 Agent 池（执行级）**：每个主 Agent 调度约 17 个子 Agent，做具体动作（fetch & grep / 代码图谱分析 / diff & report / test & verify 等）
- **协作基础设施**：
  - **Session Registry v2** — PPID-based session key + handoff↔session 双向绑定 + workdir 匹配 pickup + 僵尸检测 + supersede 保护
  - **跨 Session Handoff** — 19 次跨会话工作交接（含 workdir 自动 pickup）
  - **双通道通知** — 群卡片（团队可见）+ 私聊推送（点对点提醒）

---

## 三、AI 工具链与 Skill 全景

![AI Tooling Overview](diagrams/3-tooling-overview.png)

### 全自动开发管线（22 Skill / 9 环节）

从需求表 → 协议栈配置 → 代码生成 → 测试 → 编译 → 调试 → 静态扫描 → 日志聚类 → 提交校验，**5 分钟完成**（原手工流程数天）。

### MCP Server（6 个 / 36+ 工具）

| Server | 工具数 | 用途 |
|---|---:|---|
| ECU 诊断 | 13 | UDS 命令、自动会话切换、安全解锁、NRC 重试 |
| 编译部署 | 5 | 一键 6 步 pipeline（拉配置→编译→push→重启→git→远程构建）|
| 网络抓包 | 3 | DoIP 抓包 + UDS 协议自动解码 |
| ADB 工具 | 5 | 多 tag 聚合诊断日志、危险命令拦截 |
| Bugreport 分析 | 6 | bugreport 离线分析 |
| MCU Shell | 4 | ADB 串口连接 MCU、实时日志流 |

### 通用 Skill（7+）

UDS 响应解析 / 代码评审 / 流程图生成 / 多 Agent PK / DID 自动化测试 / 浏览器自动化 等。

---

## 量化总览（真实部署）

| 维度 | 数据 |
|---|---:|
| LLM Wiki 文件数 | 3,618 |
| LLM Wiki 体量 | 41 MB |
| Entity 知识页 | 50+ |
| Synthesis 综合分析 | 30+ 篇 |
| Agent 事件流 | 1,132 条 |
| Session handoff | 19 次 |
| 累计代码图谱节点 | 50,000+ |
| 累计代码图谱边 | 110,000+ |
| MCP Server | 6 |
| Skill 总数 | 29+ |
| Agent 协同实战峰值 | 72 个（4 主 + 68 子） |
| 内部 Gerrit Change | 310 个 / 13 仓 |
| 量产项目变种 | 5 个 |

---

## 设计原则

1. **LLM 主写 + 人类策划**：知识库由 Agent 自动维护，人类不直接编辑 wiki，只 curate sources 和 ask
2. **Stop hook 是反思入口**：用户每次会话结束的纠正信号都进入 reflection-queue，自动沉淀
3. **UserPromptSubmit 是预防入口**：新任务开始时召回相关教训，把错误防在前面
4. **Session 是一等公民**：每个 session 用 PPID-based key 唯一标识，handoff 文档跟 session 双向绑定
5. **Audit 全可追溯**：所有 Agent 自动推送 / 写入 / 删除行为记录到 audit log，可回放
6. **Anti-sycophantic 防御**：明确反对 Agent 一味迎合用户，要求事实优先、证据驱动
7. **AI hallucination 系统性研究**：维护幻觉模式库 + 缓解策略，防御代码 review / 文档撰写场景

---

## Mermaid 源文件

`diagrams/*.mmd` 是图的源码，需要修改文字或样式直接编辑后重新渲染：

```bash
cd diagrams
npx --yes @mermaid-js/mermaid-cli -i 1-self-evolution.mmd -o 1-self-evolution.png -w 2000 -H 1400 -b white
```

---

## License

[MIT](LICENSE)

---

## 致谢

设计与方法论沉淀过程中受益于：
- Anthropic Claude / Claude Code
- OpenCode
- mermaid-js
- 行业开源协议栈（iso14229、ISO 13400 / DoIP）
- AUTOSAR / NuttX / Vela 等车载 OS 生态
