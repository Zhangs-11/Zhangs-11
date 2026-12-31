<p align="center">
  <a href="https://kakarotlab.pages.dev/"><img src="https://kakarotlab.pages.dev/assets/profile/kakarot-lab.webp" width="100%" alt="Kakarot · AI Agent Developer. Visit my workshop." /></a>
</p>

<p align="center">
  <a href="https://kakarotlab.pages.dev/"><strong>Kakarot Lab</strong></a> ·
  <a href="https://kakarotlab.pages.dev/works/"><strong>作品</strong></a> ·
  <a href="https://kakarotlab.pages.dev/labs/"><strong>18 实验台</strong></a> ·
  <a href="https://kakarotlab.pages.dev/cards/"><strong>62 闪卡</strong></a> ·
  <a href="https://kakarotlab.pages.dev/algo/"><strong>Hot 100</strong></a> ·
  <a href="https://kakarotlab.pages.dev/blog/"><strong>笔记</strong></a>
</p>

<p align="center">
  <strong>Hi, I'm Kakarot</strong> — <strong>AI Agent &amp; Backend Engineer (Java / Go / Python)</strong>.<br />
  Building enterprise AI agents, reliable tool execution, distributed backend services, and writing in Chinese at <strong>卡卡罗特学AI</strong>.
</p>

<p align="center">
  <a href="#featured-projects--代表作品">Projects · 代表作品</a> · <a href="#agent-observability--eval--智能体可观测与评测">Observability &amp; Eval</a> · <a href="#interactive-labs--交互实验">Labs · 交互实验</a>
</p>

---

## Featured Projects · 代表作品

**核心工程**　[Java 21 Spring AI 后端套件](https://github.com/Zhangs-11/spring-ai-agent-kit) · [Python Agent 安全护栏库](https://github.com/Zhangs-11/agent-guard) · [Go 远程预览网关](https://github.com/Zhangs-11/agent-preview) · [31 个 Agent Skills](https://github.com/Zhangs-11/zs-skills/blob/main/README.zh-CN.md)

**先看演示**　[恢复一段会话](https://kakarotlab.pages.dev/works/#inbox-recording) · [动手做 18 个实验](https://kakarotlab.pages.dev/labs/) · [刷 62 张闪卡](https://kakarotlab.pages.dev/cards/) · [Hot 100 手撕 25 题](https://kakarotlab.pages.dev/algo/)

<p align="center">
  <a href="https://github.com/Zhangs-11/spring-ai-agent-kit"><img src="https://kakarotlab.pages.dev/assets/profile/cards/card-spring-ai-agent-kit.svg" width="398" alt="spring-ai-agent-kit · Java 21 + Spring Boot 3.5 + Spring AI 工具授权、Redis Lua 锁、409 分节合并与 SSE 取消" /></a>
  <a href="https://github.com/Zhangs-11/agent-guard"><img src="https://kakarotlab.pages.dev/assets/profile/cards/card-agent-guard.svg" width="398" alt="agent-guard · 零依赖 Python Agent 运行时护栏：ReAct 熔断、MCP 权限、SQLite 幂等与防 SSRF 探针" /></a>
  <a href="https://github.com/Zhangs-11/agent-preview"><img src="https://kakarotlab.pages.dev/assets/profile/cards/card-agent-preview.svg" width="398" alt="agent-preview · 把远程网页变成同事能点开的预览链接" /></a>
  <a href="https://github.com/Zhangs-11/codex-draft-inbox"><img src="https://kakarotlab.pages.dev/assets/profile/cards/card-draft-inbox.svg" width="398" alt="Codex Draft Inbox · 在菜单栏找回草稿，接着上次的会话写" /></a>
  <a href="https://github.com/Zhangs-11/zs-skills"><img src="https://kakarotlab.pages.dev/assets/profile/cards/card-zs-skills.svg" width="398" alt="zs-skills · 31 个可复用 Agent Skills，覆盖工程开发、代码审查、评测与面试演练" /></a>
  <a href="https://github.com/Zhangs-11/kakarot-index"><img src="https://kakarotlab.pages.dev/assets/profile/cards/card-kakarot-index.svg" width="398" alt="Kakarot Index · 18 台交互实验、62 张 3D 面试闪卡与 25 题 Hot 100 手撕速查" /></a>
</p>

---

## Agent Observability & Eval · 智能体可观测与评测

<table>
  <tr>
    <td width="52%" valign="middle">
      <a href="https://github.com/Zhangs-11/agent-replay"><img src="https://raw.githubusercontent.com/Zhangs-11/agent-replay/main/preview.png" alt="Agent Replay · 离线会话回放" width="100%"></a>
    </td>
    <td width="48%" valign="top">
      <h3><a href="https://github.com/Zhangs-11/agent-replay">agent-replay</a></h3>
      <p>单文件离线 <strong>Codex / Claude Code</strong> JSONL 会话回放器。沿时间线配对工具调用与耗时（均值 / P95）、定位失败调用并汇总 Token / 缓存命中率，严格 <code>default-src 'none'</code> CSP 零外联。</p>
      <hr />
      <p><strong><a href="https://github.com/Zhangs-11/agent-eval-lab">agent-eval-lab</a></strong> — 零依赖 Python 离线轨迹评测：对比两批 Codex JSONL 的工具失败率、重复重试、P50/P90 耗时、缓存命中率与外部判定矩阵，输出隐私安全的自包含 HTML 报告。</p>
      <p><strong><a href="https://github.com/Zhangs-11/agent-rules-linter">agent-rules-linter</a></strong> — 基于 CommonMark AST 与 PyYAML 的 <code>AGENTS.md</code> / <code>CLAUDE.md</code> / <code>SKILL.md</code> 静态检查器，拦截断链、重复段落、上下文膨胀与元数据错误。</p>
    </td>
  </tr>
</table>

<details>
<summary><strong>Daily Developer CLI Toolkit · 日常开发效率小工具（11 个公开仓库）</strong></summary>
<br />

| Tool | What it solves | Stack |
| --- | --- | --- |
| **[agy-clipboard](https://github.com/Zhangs-11/agy-clipboard)** | Fix macOS copy/cut/paste & screenshot paste in Antigravity (local & Remote SSH) | `Swift` · macOS |
| **[agy-manager](https://github.com/Zhangs-11/agy-manager)** | Terminal multi-account manager for Antigravity, Codex & Claude Code with Fernet encryption & SSH sync | `Python` · Encrypted |
| **[mac-hotkey-refresh](https://github.com/Zhangs-11/mac-hotkey-refresh)** | Keep Raycast & macOS menu bar global hotkeys responsive with an idle-aware launchd refresher | `Python` · macOS |
| **[ai-daily-feishu](https://github.com/Zhangs-11/ai-daily-feishu)** | Daily AI briefing collector & Feishu bot via GitHub Actions | `Python` · Actions |
| **[git-safe-clean](https://github.com/Zhangs-11/git-safe-clean)** | Audit Git worktrees for unpushed commits, stashes & ignored files before cleanup（清理前只读检查本地独有代码） | `Python` · Read-only |
| **[codex-usage-inspector](https://github.com/Zhangs-11/codex-usage-inspector)** | Inspect local Codex CLI token usage & cache hit rate by day, model, project & session | `Python` · Local |
| **[ssh-clipboard-doctor](https://github.com/Zhangs-11/ssh-clipboard-doctor)** | Diagnose clipboard & OSC 52 / X11 / Wayland / tmux issues across macOS, Linux, WSL & SSH | `Python` · Doctor |
| **[tmux-janitor](https://github.com/Zhangs-11/tmux-janitor)** | Spot idle tmux sessions and explain why active jobs are kept without killing anything | `Python` · Read-only |
| **[agent-session-backup](https://github.com/Zhangs-11/agent-session-backup)** | Local SHA-256 deduplicated snapshots, diffs & restores for Codex / Claude Code JSONL sessions | `Python` · Backup |
| **[mac-duplicate-finder](https://github.com/Zhangs-11/mac-duplicate-finder)** | Two-stage SHA-256 duplicate finder & macOS Finder ZIP extraction verifier | `Python` · Read-only |
| **[mac-space-keeper](https://github.com/Zhangs-11/mac-space-keeper)** | Local macOS disk and memory monitoring with scheduled cache maintenance（macOS 磁盘与内存监测、定时缓存清理） | `Python` · macOS |

</details>

---

## Merged Patches · 开源修复

- **[alibaba/spring-ai-alibaba](https://github.com/alibaba/spring-ai-alibaba)（11k+ ★）**
  - **[PR #5373](https://github.com/alibaba/spring-ai-alibaba/pull/5373)** — 修复 MCP 工具发现自死锁、`HashMap` 并发竞态与 SSE 客户端泄漏（`MERGED`）。
  - **[PR #5376](https://github.com/alibaba/spring-ai-alibaba/pull/5376)** — 修复 A2A 流式需求驱动背压（`Flux.create`）、HttpClient 5 超时、keep-alive `[DONE]` 挂死、取消中断及 `AsyncGeneratorQueue` 终态信号（`MERGED`）。
- **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)（12k+ ★，58 PRs merged）** — 为什么第 7 项到了 Word 里变成了第 1 项？我让 GenOffice 读取 ODT 列表样式里的起始值再传给 Word 生成器：[切换修复前后](https://kakarotlab.pages.dev/#patch-heading) · [对照两个 Word 文件](https://kakarotlab.pages.dev/works/#genoffice) · [GenOffice PR #2733 ↗](https://github.com/genspark-ai/genoffice/pull/2733)

## Interactive Labs · 交互实验

**服务器列出了 3 个工具，为什么模型只看见 2 个？** 取消勾选「查订单」，观察模型能看到的工具还剩几个。

<a href="https://kakarotlab.pages.dev/labs/#lab-mcp"><img src="https://kakarotlab.pages.dev/assets/profile/mcp-lab.svg" width="100%" alt="Open the MCP lab. The server lists three tools, the host allows two and the model picks one." /></a>

<p align="center">
  <a href="https://kakarotlab.pages.dev/labs/#lab-mcp"><strong>试权限</strong></a>
  → <a href="https://kakarotlab.pages.dev/blog/mcp/"><strong>读笔记</strong></a>
  → <a href="https://kakarotlab.pages.dev/cards/?card=fc-vs-mcp#practice"><strong>翻牌自测</strong></a>
</p>

<p align="center">
  <a href="https://kakarotlab.pages.dev/labs/#lab-http-stream"><strong>HTTP/1→3 &amp; SSE ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="https://kakarotlab.pages.dev/labs/#lab-redis-lock"><strong>Redis Lock &amp; Cache ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="https://kakarotlab.pages.dev/labs/#lab-db-lock"><strong>MVCC &amp; PG Lock ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="https://kakarotlab.pages.dev/algo/"><strong>Hot 100 (25) ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="https://kakarotlab.pages.dev/map/"><strong>Learning Map ↗</strong></a>
</p>

---

## Tech Stack · 技术栈

<p align="center">
  <img src="https://kakarotlab.pages.dev/assets/profile/tech-stack.svg" width="100%" alt="Tech Stack: Spring AI, MCP, Claude Code, Codex, LangGraph, RAG, Java, Go, Python, Spring Boot, TypeScript, PostgreSQL, MySQL, K8s, Redis, Docker, GitHub Actions" />
</p>

<details>
<summary><strong>How I work with Codex &amp; Claude Code</strong></summary>
<br />

- **Before building** — [Clarify the trade-off](https://github.com/Zhangs-11/zs-skills/tree/main/steelman-before-answer) and [look for evidence against the plan](https://github.com/Zhangs-11/zs-skills/tree/main/first-principles-adversarial-review).
- **In a repository** — [Read existing code first](https://github.com/Zhangs-11/zs-skills/tree/main/project-aware-coding), [diagnose failures](https://github.com/Zhangs-11/zs-skills/tree/main/diagnose-and-explain) or [review a PR](https://github.com/Zhangs-11/zs-skills/tree/main/peer-pr-review).
- **When learning & publishing** — [Deep research](https://github.com/Zhangs-11/zs-skills/tree/main/deep-research), [explain to master](https://github.com/Zhangs-11/zs-skills/tree/main/explain-to-master), [draft articles](https://github.com/Zhangs-11/zs-skills/tree/main/kakarot-writer) & [check WeChat drafts](https://github.com/Zhangs-11/zs-skills/tree/main/wechat-publisher).
- **Evaluating & interviewing** — [Layered Agent Eval Harness](https://github.com/Zhangs-11/zs-skills/tree/main/agent-eval-harness) and [evidence-grounded Interview Drill](https://github.com/Zhangs-11/zs-skills/tree/main/interview-drill).
- **Regression tests** — [GenOffice #2733](https://github.com/genspark-ai/genoffice/pull/2733/files) covers lists starting at 0 and 7, plus the default start for invalid input.
- **More to explore** — [Coding style quiz ↗](https://kakarotlab.pages.dev/coder-style/).

</details>

---

## Notes · 卡卡罗特学AI

我把开发 Agent 时碰到的问题写成[中文笔记](https://kakarotlab.pages.dev/blog/)，再做成[浏览器里的交互实验](https://kakarotlab.pages.dev/labs/)。欢迎在对应仓库的 Issues 里讨论可复现的问题。请用最小示例，避免贴出密钥、私人对话或完整日志。
