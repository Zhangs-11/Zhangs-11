<a href="https://kakarotlab.pages.dev/"><img src="./assets/kakarot-lab.webp" width="100%" alt="Kakarot · AI Agent Developer. Visit my workshop." /></a>

<p align="center">
  <a href="https://kakarotlab.pages.dev/works/"><strong>作品 Demos</strong></a> &nbsp; · &nbsp; <a href="https://kakarotlab.pages.dev/labs/"><strong>实验 Labs</strong></a> &nbsp; · &nbsp; <a href="https://kakarotlab.pages.dev/blog/"><strong>笔记 Notes</strong></a>
</p>

I'm **Kakarot**. I build AI agents and write about them in Chinese at **卡卡罗特学AI**.

Yesterday’s prompt is still sitting in a terminal somewhere. Which one? That question is why I built a menu bar app for Codex and Claude Code.

## Tools I built

**[Codex Draft Inbox](https://github.com/Zhangs-11/codex-draft-inbox)**　[Watch the demo ↗](https://kakarotlab.pages.dev/works/#inbox)<br>Find drafts and finished tasks across Codex and Claude Code, then jump back into the original session.

**[agent-preview](https://github.com/Zhangs-11/agent-preview)**　[See the workflow ↗](https://kakarotlab.pages.dev/works/#preview)<br>Open a page built on a remote machine from a temporary link. The CLI checks that the link actually works.

**[zs-skills](https://github.com/Zhangs-11/zs-skills)**　[中文指南 ↗](https://github.com/Zhangs-11/zs-skills/blob/main/README.zh-CN.md)<br>My instructions and test cases for code reviews, research and writing with agents.

**[AI Daily → Feishu](https://github.com/Zhangs-11/ai-daily-feishu)**　[Read the news ↗](https://kakarotlab.pages.dev/daily/)<br>A scheduled GitHub Action sends the morning AI HOT briefing to Feishu and a three-day digest on Mondays.

## Can an agent use every tool it discovers?

<a href="https://kakarotlab.pages.dev/labs/#lab-mcp"><img src="./assets/mcp-lab.svg" width="100%" alt="Open the MCP lab. The server lists three tools, the host allows two and the model picks one." /></a>

[Open the MCP lab](https://kakarotlab.pages.dev/labs/#lab-mcp) and switch off `query_orders`. Step through the host filter to see which tools reach the model. Then [follow the ReAct loop](https://kakarotlab.pages.dev/labs/#lab-react-loop) or [start with attention](https://kakarotlab.pages.dev/map/).

## One bug I liked fixing

A list that started at **7** restarted at **1** after conversion to Word. I traced the bug to the ODT reader and passed the starting number through to the DOCX generator.

[Compare the two Word files](https://kakarotlab.pages.dev/works/#genoffice) · [Read the merged patch in GenOffice](https://github.com/genspark-ai/genoffice/pull/2733)

<details>
<summary><strong>How I work with Codex and Claude Code</strong></summary>

- **Before building** — [Clarify the trade-off](https://github.com/Zhangs-11/zs-skills/tree/main/steelman-before-answer) and [look for evidence against the plan](https://github.com/Zhangs-11/zs-skills/tree/main/first-principles-adversarial-review).
- **In a repository** — [Read the existing code](https://github.com/Zhangs-11/zs-skills/tree/main/project-aware-coding), [diagnose a failure](https://github.com/Zhangs-11/zs-skills/tree/main/diagnose-and-explain) or [review a pull request](https://github.com/Zhangs-11/zs-skills/tree/main/peer-pr-review).
- **When learning** — [Check sources](https://github.com/Zhangs-11/zs-skills/tree/main/deep-research), then [explain the idea through a concrete example](https://github.com/Zhangs-11/zs-skills/tree/main/explain-to-master).
- **When publishing** — [Draft an article](https://github.com/Zhangs-11/zs-skills/tree/main/kakarot-writer) and [check the WeChat draft](https://github.com/Zhangs-11/zs-skills/tree/main/wechat-publisher).
- **On my Mac** — [Inspect disk usage](https://github.com/Zhangs-11/zs-skills/tree/main/storage-analyzer) before deciding what to clean up.

</details>

<details>
<summary><strong>Background and tools</strong></summary>

I graduated in 2026 from a non-elite university and joined a major tech company through campus recruitment. I now work full-time on agents, particularly how they coordinate, use tools and manage context. I write in Chinese about the parts I can demonstrate for myself.

- **Agent development** · Codex, Claude Code, MCP, LangChain and RAG
- **Applications** · Java, Spring Boot, Python, Go and SwiftUI
- **Data and infrastructure** · MySQL, PostgreSQL, Redis and Docker

[More about me](https://kakarotlab.pages.dev/about/) · [My coding style quiz](https://kakarotlab.pages.dev/coder-style/)

</details>

## 卡卡罗特学AI

我把工作中反复遇到的问题写成中文笔记，再做成能动手试的实验。微信公众号和小红书都可以搜 **卡卡罗特学AI**。

[Email](mailto:zshuo0828@gmail.com) · [CSDN](https://blog.csdn.net/m0_75095618) · [掘金](https://juejin.cn/user/59799755827562) · [知乎](https://www.zhihu.com/people/zhi-xian-yuan-yang-bu-xian-xian-84-78) · [Bilibili](https://space.bilibili.com/1710554433) · [X](https://x.com/zshuo666)

<details>
<summary><strong>加我微信 · Personal WeChat</strong></summary>

<img src="./assets/wechat-qr.jpg" width="210" alt="Kakarot 的个人微信二维码" />

</details>
