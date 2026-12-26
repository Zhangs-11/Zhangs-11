<p align="center">
  <a href="https://kakarotlab.pages.dev/"><img src="./assets/kakarot-lab.webp" width="100%" alt="Kakarot · AI Agent Developer. Visit my workshop." /></a>
</p>

<p align="center">
  <a href="https://kakarotlab.pages.dev/works/"><img src="./assets/nav/nav-works.svg" height="36" alt="作品 Demos" /></a>
  &nbsp;
  <a href="https://kakarotlab.pages.dev/labs/"><img src="./assets/nav/nav-labs.svg" height="36" alt="交互实验 Labs" /></a>
  &nbsp;
  <a href="https://kakarotlab.pages.dev/blog/"><img src="./assets/nav/nav-notes.svg" height="36" alt="技术笔记 Notes" /></a>
  &nbsp;
  <a href="https://kakarotlab.pages.dev/daily/"><img src="./assets/nav/nav-daily.svg" height="36" alt="AI 每日简报" /></a>
</p>

<p align="center">
  <strong>Hi, I'm Kakarot</strong> — AI Agent developer building practical tools for <strong>Codex</strong>, <strong>Claude Code</strong> &amp; <strong>Antigravity</strong>, and writing in Chinese at <strong>卡卡罗特学AI</strong>.
</p>

<p align="center">
  <a href="https://kakarotlab.pages.dev/"><img src="./assets/social/website.svg" height="32" alt="Kakarot Lab" /></a>
  <a href="https://space.bilibili.com/1710554433"><img src="./assets/social/bilibili.svg" height="32" alt="Bilibili" /></a>
  <a href="https://www.zhihu.com/people/zhi-xian-yuan-yang-bu-xian-xian-84-78"><img src="./assets/social/zhihu.svg" height="32" alt="知乎" /></a>
  <a href="https://juejin.cn/user/59799755827562"><img src="./assets/social/juejin.svg" height="32" alt="掘金" /></a>
  <a href="https://blog.csdn.net/m0_75095618"><img src="./assets/social/csdn.svg" height="32" alt="CSDN" /></a>
  <a href="https://x.com/zshuo666"><img src="./assets/social/x.svg" height="32" alt="X @zshuo666" /></a>
  <a href="mailto:zshuo0828@gmail.com"><img src="./assets/social/email.svg" height="32" alt="Email" /></a>
</p>

---

## Featured Projects · 代表作品

**先看演示**　[恢复一段会话](https://kakarotlab.pages.dev/works/#inbox-recording) · [生成远程预览](https://kakarotlab.pages.dev/works/#preview) · [动手做实验](https://kakarotlab.pages.dev/labs/) · [读 AI 日报](https://kakarotlab.pages.dev/daily/)

**使用指南**　[Agent Skills 中文指南](https://github.com/Zhangs-11/zs-skills/blob/main/README.zh-CN.md) · [AGY Clipboard 安装说明](https://github.com/Zhangs-11/agy-clipboard#安装与首次使用--installation)

<p align="center">
  <a href="https://github.com/Zhangs-11/codex-draft-inbox"><img src="./assets/cards/card-draft-inbox.svg" width="398" alt="Codex Draft Inbox" /></a>
  <a href="https://github.com/Zhangs-11/agent-preview"><img src="./assets/cards/card-agent-preview.svg" width="398" alt="agent-preview" /></a>
  <a href="https://github.com/Zhangs-11/zs-skills"><img src="./assets/cards/card-zs-skills.svg" width="398" alt="zs-skills" /></a>
  <a href="https://github.com/Zhangs-11/agy-clipboard"><img src="./assets/cards/card-agy-clipboard.svg" width="398" alt="AGY Clipboard" /></a>
  <a href="https://github.com/Zhangs-11/kakarot-index"><img src="./assets/cards/card-kakarot-index.svg" width="398" alt="Kakarot Index" /></a>
  <a href="https://github.com/Zhangs-11/ai-daily-feishu"><img src="./assets/cards/card-ai-daily.svg" width="398" alt="AI Daily to Feishu" /></a>
</p>

<details>
<summary><strong>Daily Developer CLI Toolkit · 日常开发零依赖小工具（6 个公开仓库）</strong></summary>
<br />

| Tool | What it solves | Stack |
| --- | --- | --- |
| **[git-safe-clean](https://github.com/Zhangs-11/git-safe-clean)** | Audit Git worktrees for unpushed commits, stashes & ignored files before cleanup（清理前只读检查本地独有代码） | `Python` · Read-only |
| **[codex-usage-inspector](https://github.com/Zhangs-11/codex-usage-inspector)** | Inspect local Codex CLI token usage & cache hit rate by day, model, project & session | `Python` · Local |
| **[ssh-clipboard-doctor](https://github.com/Zhangs-11/ssh-clipboard-doctor)** | Diagnose clipboard & OSC 52 / X11 / Wayland / tmux issues across macOS, Linux, WSL & SSH | `Python` · Doctor |
| **[tmux-janitor](https://github.com/Zhangs-11/tmux-janitor)** | Spot idle tmux sessions and explain why active jobs are kept without killing anything | `Python` · Read-only |
| **[agent-session-backup](https://github.com/Zhangs-11/agent-session-backup)** | Local SHA-256 deduplicated snapshots, diffs & restores for Codex / Claude Code JSONL sessions | `Python` · Backup |
| **[mac-duplicate-finder](https://github.com/Zhangs-11/mac-duplicate-finder)** | Two-stage SHA-256 duplicate finder & macOS Finder ZIP extraction verifier | `Python` · Read-only |

</details>

---

## Merged Patch · 开源修复

**为什么第 7 项到了 Word 里变成了第 1 项？**

> 原稿接着上一页，从 **7、8** 开始。转成 Word 后，文字还在，编号却成了 **1、2**。我让 GenOffice 读取 ODT 列表样式里的起始值，再把它传给 Word 文档生成器。

[切换修复前后](https://kakarotlab.pages.dev/#patch-heading) · [对照两个 Word 文件](https://kakarotlab.pages.dev/works/#genoffice) · [GenOffice PR #2733 ↗](https://github.com/genspark-ai/genoffice/pull/2733)

## Interactive Labs · 交互实验

**服务器列出了 3 个工具，为什么模型只看见 2 个？** 取消勾选「查订单」，观察模型能看到的工具还剩几个。

<a href="https://kakarotlab.pages.dev/labs/#lab-mcp"><img src="./assets/mcp-lab.svg" width="100%" alt="Open the MCP lab. The server lists three tools, the host allows two and the model picks one." /></a>

<p align="center">
  <a href="https://kakarotlab.pages.dev/labs/#lab-mcp"><strong>试权限</strong></a>
  → <a href="https://kakarotlab.pages.dev/blog/mcp/"><strong>读笔记</strong></a>
  → <a href="https://kakarotlab.pages.dev/cards/?card=fc-vs-mcp#practice"><strong>翻牌自测</strong></a>
</p>

<p align="center">
  <a href="https://kakarotlab.pages.dev/labs/#lab-react-loop"><strong>ReAct Loop ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="https://kakarotlab.pages.dev/map/"><strong>Learning Map ↗</strong></a>
</p>

---

## Tech Stack · 技术栈

<p align="center">
  <img src="./assets/tech-stack.svg" width="100%" alt="Tech Stack: Codex, Claude Code, MCP, LangChain, RAG, Python, Go, Java, Spring Boot, Swift, PostgreSQL, MySQL, Redis, Docker, GitHub Actions" />
</p>

<details>
<summary><strong>How I work with Codex &amp; Claude Code</strong></summary>
<br />

- **Before building** — [Clarify the trade-off](https://github.com/Zhangs-11/zs-skills/tree/main/steelman-before-answer) and [look for evidence against the plan](https://github.com/Zhangs-11/zs-skills/tree/main/first-principles-adversarial-review).
- **In a repository** — [Read existing code first](https://github.com/Zhangs-11/zs-skills/tree/main/project-aware-coding), [diagnose failures](https://github.com/Zhangs-11/zs-skills/tree/main/diagnose-and-explain) or [review a PR](https://github.com/Zhangs-11/zs-skills/tree/main/peer-pr-review).
- **When learning & publishing** — [Deep research](https://github.com/Zhangs-11/zs-skills/tree/main/deep-research), [explain to master](https://github.com/Zhangs-11/zs-skills/tree/main/explain-to-master), [draft articles](https://github.com/Zhangs-11/zs-skills/tree/main/kakarot-writer) & [check WeChat drafts](https://github.com/Zhangs-11/zs-skills/tree/main/wechat-publisher).
- **Regression tests** — [GenOffice #2733](https://github.com/genspark-ai/genoffice/pull/2733/files) covers lists starting at 0 and 7, plus the default start for invalid input.
- **About** — Graduated in 2026 and joined a major tech company through campus recruitment, now working full-time on AI Agents ([More about me ↗](https://kakarotlab.pages.dev/about/) · [Coding style quiz ↗](https://kakarotlab.pages.dev/coder-style/)).

</details>

---

## Find Me Online · 卡卡罗特学AI

<table>
  <tr>
    <td width="64%" valign="middle">
      <h3>卡卡罗特学AI · From understanding AI to building with it</h3>
      <p>把日常 Agent 工程里反复踩过的坑写成中文笔记，再做成打开浏览器就能动手试的交互实验。欢迎在各平台搜索 <strong>卡卡罗特学AI</strong> 交流。</p>
      <p>
        <img src="./assets/social/wechat.svg" height="32" alt="微信公众号 卡卡罗特学AI" />
        <img src="./assets/social/xiaohongshu.svg" height="32" alt="小红书 卡卡罗特学AI" />
      </p>
      <p>
        <a href="https://space.bilibili.com/1710554433"><img src="./assets/social/bilibili.svg" height="32" alt="Bilibili" /></a>
        <a href="https://www.zhihu.com/people/zhi-xian-yuan-yang-bu-xian-xian-84-78"><img src="./assets/social/zhihu.svg" height="32" alt="知乎" /></a>
        <a href="https://juejin.cn/user/59799755827562"><img src="./assets/social/juejin.svg" height="32" alt="掘金" /></a>
        <a href="https://blog.csdn.net/m0_75095618"><img src="./assets/social/csdn.svg" height="32" alt="CSDN" /></a>
        <a href="https://x.com/zshuo666"><img src="./assets/social/x.svg" height="32" alt="X" /></a>
        <a href="mailto:zshuo0828@gmail.com"><img src="./assets/social/email.svg" height="32" alt="Email" /></a>
      </p>
    </td>
    <td width="36%" align="center" valign="middle">
      <img src="./assets/wechat-qr.jpg" width="185" alt="Kakarot 的个人微信二维码" /><br />
      <sub>扫码加个人微信 · 备注 GitHub</sub>
    </td>
  </tr>
</table>
