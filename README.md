<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img alt="Stepan Kuzmin — Backend, systems & fullstack engineer" src="assets/hero-light.png" width="100%">
</picture>

<br><br>

<a href="https://github.com/shamelessl"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/GitHub.svg?variant=secondary&font=geist&logo=github&mode=dark"><img alt="GitHub" src="https://shieldcn.dev/badge/GitHub.svg?variant=secondary&font=geist&logo=github&mode=light"></picture></a>
<a href="https://github.com/shamelessl/engineering-samples"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Engineering%20Samples.svg?variant=secondary&font=geist&logo=python&mode=dark"><img alt="Engineering Samples" src="https://shieldcn.dev/badge/Engineering%20Samples.svg?variant=secondary&font=geist&logo=python&mode=light"></picture></a>
<a href="https://github.com/shamelessl/itsm-business-card"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/GraphQL%20Service.svg?variant=secondary&font=geist&logo=graphql&mode=dark"><img alt="GraphQL Service" src="https://shieldcn.dev/badge/GraphQL%20Service.svg?variant=secondary&font=geist&logo=graphql&mode=light"></picture></a>
<a href="https://github.com/shamelessl/green-api-max-chat-test"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/GREEN-API%20Client.svg?variant=secondary&font=geist&logo=typescript&mode=dark"><img alt="GREEN-API Client" src="https://shieldcn.dev/badge/GREEN-API%20Client.svg?variant=secondary&font=geist&logo=typescript&mode=light"></picture></a>

</div>

<br>

## VelaVPN &amp; Agent Systems <sub><sup>2026</sup></sub>

<table>
  <tr>
    <td width="52%" valign="top">
      <img src="assets/vela-vpn.png" alt="VelaVPN Windows client">
    </td>
    <td width="48%" valign="top">
      <h3>VelaVPN</h3>
      <p><sub>2026 · Python · Rust · Go · C#</sub></p>
      <p>Full-stack VPN platform with a custom Windows desktop client (WebView2, <code>mihomo</code>, Wintun), Python stdlib covert control-plane (JSON, Covert SVG, RFC&nbsp;8484 DoH), Rust edge accelerator, and Go VPS node agent.</p>
      <p>Features smart split-tunneling (RU sites, games, voice calls, torrents, custom <code>.exe</code> rules), per-app server pinning, built-in DPI bypass without VPN + Tor mode, kill-switch, pre-logon autostart, and 1-click diagnostics.</p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/mcp-browser.png" alt="MCP Browser">
      <p><b>MCP Browser</b> <sub>2026</sub><br>Real visible Chromium/Electron browser for AI agents over MCP: persistent session profiles, one-click Chrome cookie/password/bookmark import, 37 browser actions with AX-snapshot deltas, iframe &amp; dialog handling, and native confirmation gates.</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/agent-desktop.png" alt="Agent Desktop">
      <p><b>Agent Desktop</b> <sub>2026</sub><br>Persistent Rust Win32 UIA daemon and Freefall batch DSL over MCP. Delivers ~0.9&nbsp;ms window enumeration, single-pass <code>IUIAutomationCacheRequest</code> + dual-monitor GDI capture in 25–80&nbsp;ms, and hybrid UIA / <code>SendInput</code> control with zero external npm dependencies.</p>
    </td>
  </tr>
</table>

## Product &amp; Applied AI <sub><sup>2026</sup></sub>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/artem-crm.png" alt="Artem CRM">
      <p><b>Artem CRM</b><br>Sales and operations CRM for modular housing built on Fastify, TypeScript, and React. Includes an attention inbox for missed calls and stale leads, call logs, deal queues, and Telphin / Avito / Meta webhook integrations.</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/horus.png" alt="Horus">
      <p><b>Horus</b><br>Personal handwriting synthesizer and AI page layout engine with a local Python backend and browser workspace. Generates realistic pen strokes, character variants, joins, and structured notebook sheets ready for vector plotters.</p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="52%" valign="top"><img src="assets/studygram.png" alt="Studygram"></td>
    <td width="48%" valign="top">
      <h3>Studygram</h3>
      <p><sub>2026 · Telegram Mini App · University</sub></p>
      <p>Mobile-first student workspace inside Telegram: live class timetable with break countdowns and subgroup filtering, shared homework tracking, teacher queue ordering per subgroup, and versioned group-switch guards against stale-tab writes.</p>
    </td>
  </tr>
</table>

<br>

## Open Source

<table>
  <tr>
    <td width="34%" valign="top">
      <a href="https://github.com/shamelessl/engineering-samples"><b>engineering-samples</b></a>
      <a href="https://github.com/shamelessl/engineering-samples/stargazers"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/stars/shamelessl/engineering-samples.svg?variant=secondary&font=geist&size=xs&mode=dark"><img alt="engineering-samples stars" src="https://shieldcn.dev/github/stars/shamelessl/engineering-samples.svg?variant=secondary&font=geist&size=xs&mode=light"></picture></a>
      <br><sub>Python · SQLite WAL · TypeScript · CI</sub>
    </td>
    <td width="66%" valign="top">
      11 runnable architectural labs with invariant tests (verified via <code>python check.py</code> in GitHub Actions):
      <a href="https://github.com/shamelessl/engineering-samples/tree/main/payments">payment outbox reconciliation</a>,
      <a href="https://github.com/shamelessl/engineering-samples/tree/main/data">SCD2 historical pricing</a>,
      <a href="https://github.com/shamelessl/engineering-samples/tree/main/forms">optimistic concurrency &amp; draft preservation</a>,
      <a href="https://github.com/shamelessl/engineering-samples/tree/main/crm">idempotent CRM batch replay</a>,
      <a href="https://github.com/shamelessl/engineering-samples/tree/main/rag">RAG citation verification</a>, and
      <a href="https://github.com/shamelessl/engineering-samples/tree/main/ipc">Electron IPC contract checks</a>.
    </td>
  </tr>
  <tr>
    <td width="34%" valign="top">
      <a href="https://github.com/shamelessl/itsm-business-card"><b>itsm-business-card</b></a>
      <a href="https://github.com/shamelessl/itsm-business-card/stargazers"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/stars/shamelessl/itsm-business-card.svg?variant=secondary&font=geist&size=xs&mode=dark"><img alt="itsm-business-card stars" src="https://shieldcn.dev/github/stars/shamelessl/itsm-business-card.svg?variant=secondary&font=geist&size=xs&mode=light"></picture></a>
      <br><sub>TypeScript · NestJS · Prisma · PostgreSQL</sub>
    </td>
    <td width="66%" valign="top">
      GraphQL service on NestJS, Apollo, Prisma, and PostgreSQL with single-SQL <code>join</code> loading, idempotent seeding, query complexity &amp; CSRF guards, Docker Compose, and isolated-schema E2E tests.
    </td>
  </tr>
  <tr>
    <td width="34%" valign="top">
      <a href="https://github.com/shamelessl/green-api-max-chat-test"><b>green-api-max-chat-test</b></a>
      <a href="https://github.com/shamelessl/green-api-max-chat-test/stargazers"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/stars/shamelessl/green-api-max-chat-test.svg?variant=secondary&font=geist&size=xs&mode=dark"><img alt="green-api-max-chat-test stars" src="https://shieldcn.dev/github/stars/shamelessl/green-api-max-chat-test.svg?variant=secondary&font=geist&size=xs&mode=light"></picture></a>
      <br><sub>TypeScript · React · Vite · Node.js</sub>
    </td>
    <td width="66%" valign="top">
      React + TypeScript client and Node.js proxy for MAX messenger integration over GREEN-API HTTP notification queues, with serialized polling, in-memory credentials, and local mock server tests.
    </td>
  </tr>
</table>

<details>
<summary><b>More engineering systems</b> <sub>Production &amp; internal work</sub></summary>

<br>

<table>
  <tr>
    <td><b>Virex</b></td>
    <td>Web video render studio with chunked resumable uploads, lease-bound worker heartbeats, and <code>ffprobe</code> output verification.</td>
  </tr>
  <tr>
    <td><b>INDUORA &amp; 1C / Bitrix24 Sync</b></td>
    <td>PostgreSQL-backed operational accounting &amp; task board with row-level limit locks, versioned cancellations, and idempotent batch sync across 10k+ records.</td>
  </tr>
  <tr>
    <td><b>Clinic RAG &amp; Industrial OCR</b></td>
    <td>Regulation QA (91% Recall@5, 132/150 QA-verified answers) and document OCR fine-tuned on 60k pages/month (character error rate reduced from 19.4% to 10.6%).</td>
  </tr>
</table>

</details>

<br>

## Stack

<table>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Python.svg?variant=secondary&font=geist&logo=python&mode=dark"><img alt="Python" src="https://shieldcn.dev/badge/Python.svg?variant=secondary&font=geist&logo=python&mode=light"></picture>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Rust.svg?variant=secondary&font=geist&logo=rust&mode=dark"><img alt="Rust" src="https://shieldcn.dev/badge/Rust.svg?variant=secondary&font=geist&logo=rust&mode=light"></picture>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Go.svg?variant=secondary&font=geist&logo=go&mode=dark"><img alt="Go" src="https://shieldcn.dev/badge/Go.svg?variant=secondary&font=geist&logo=go&mode=light"></picture>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/TypeScript.svg?variant=secondary&font=geist&logo=typescript&mode=dark"><img alt="TypeScript" src="https://shieldcn.dev/badge/TypeScript.svg?variant=secondary&font=geist&logo=typescript&mode=light"></picture>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/C%23.svg?variant=secondary&font=geist&logo=dotnet&mode=dark"><img alt="C#" src="https://shieldcn.dev/badge/C%23.svg?variant=secondary&font=geist&logo=dotnet&mode=light"></picture>
    </td>
  </tr>
  <tr>
    <td><b>Backend &amp; Data</b></td>
    <td>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/FastAPI.svg?variant=secondary&font=geist&logo=fastapi&mode=dark"><img alt="FastAPI" src="https://shieldcn.dev/badge/FastAPI.svg?variant=secondary&font=geist&logo=fastapi&mode=light"></picture>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/NestJS.svg?variant=secondary&font=geist&logo=nestjs&mode=dark"><img alt="NestJS" src="https://shieldcn.dev/badge/NestJS.svg?variant=secondary&font=geist&logo=nestjs&mode=light"></picture>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/GraphQL.svg?variant=secondary&font=geist&logo=graphql&mode=dark"><img alt="GraphQL" src="https://shieldcn.dev/badge/GraphQL.svg?variant=secondary&font=geist&logo=graphql&mode=light"></picture>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/PostgreSQL.svg?variant=secondary&font=geist&logo=postgresql&mode=dark"><img alt="PostgreSQL" src="https://shieldcn.dev/badge/PostgreSQL.svg?variant=secondary&font=geist&logo=postgresql&mode=light"></picture>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Prisma.svg?variant=secondary&font=geist&logo=prisma&mode=dark"><img alt="Prisma" src="https://shieldcn.dev/badge/Prisma.svg?variant=secondary&font=geist&logo=prisma&mode=light"></picture>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/SQLite.svg?variant=secondary&font=geist&logo=sqlite&mode=dark"><img alt="SQLite" src="https://shieldcn.dev/badge/SQLite.svg?variant=secondary&font=geist&logo=sqlite&mode=light"></picture>
    </td>
  </tr>
  <tr>
    <td><b>Frontend &amp; Desktop</b></td>
    <td>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/React.svg?variant=secondary&font=geist&logo=react&mode=dark"><img alt="React" src="https://shieldcn.dev/badge/React.svg?variant=secondary&font=geist&logo=react&mode=light"></picture>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Vite.svg?variant=secondary&font=geist&logo=vite&mode=dark"><img alt="Vite" src="https://shieldcn.dev/badge/Vite.svg?variant=secondary&font=geist&logo=vite&mode=light"></picture>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Electron.svg?variant=secondary&font=geist&logo=electron&mode=dark"><img alt="Electron" src="https://shieldcn.dev/badge/Electron.svg?variant=secondary&font=geist&logo=electron&mode=light"></picture>
    </td>
  </tr>
  <tr>
    <td><b>Everyday</b></td>
    <td>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Docker.svg?variant=secondary&font=geist&logo=docker&mode=dark"><img alt="Docker" src="https://shieldcn.dev/badge/Docker.svg?variant=secondary&font=geist&logo=docker&mode=light"></picture>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Linux.svg?variant=secondary&font=geist&logo=linux&mode=dark"><img alt="Linux" src="https://shieldcn.dev/badge/Linux.svg?variant=secondary&font=geist&logo=linux&mode=light"></picture>
      <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Git.svg?variant=secondary&font=geist&logo=git&mode=dark"><img alt="Git" src="https://shieldcn.dev/badge/Git.svg?variant=secondary&font=geist&logo=git&mode=light"></picture>
    </td>
  </tr>
</table>

---

<div align="center">
<sub>Moscow · RTU MIREA · <a href="https://github.com/shamelessl">@shamelessl</a></sub>
</div>
