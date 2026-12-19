<div align="center">
  <img src="./assets/hero-banner.svg" alt="PrayerT — Full-Stack and AI Agent Infrastructure Engineer" width="100%" />
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Python-FastAPI%20%C2%B7%20Django%20%C2%B7%20Celery-0F172A?style=for-the-badge&logo=python&logoColor=38BDF8" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-React%20%C2%B7%20Next.js-0F172A?style=for-the-badge&logo=typescript&logoColor=38BDF8" alt="TypeScript" />
  <img src="https://img.shields.io/badge/AI%20Agents-MCP%20%C2%B7%20Multi--LLM-0F172A?style=for-the-badge&logo=anthropic&logoColor=818CF8" alt="AI Agents" />
  <img src="https://img.shields.io/badge/Runtime-Docker%20%C2%B7%20Temporal-0F172A?style=for-the-badge&logo=docker&logoColor=34D399" alt="Docker & Temporal" />
  <img src="https://img.shields.io/badge/Data-PostgreSQL%20%C2%B7%20Redis-0F172A?style=for-the-badge&logo=postgresql&logoColor=7DD3FC" alt="PostgreSQL & Redis" />
</p>

---

### Flagship Production System — HiveCore *(Open-Sourced)*

> Production-deployed multi-agent collaborative software engineering platform, now archived & open-sourced under **[`Hiveagents-ones`](https://github.com/Hiveagents-ones)**.

<div align="center">
  <img src="./assets/hivecore-arch.svg" alt="HiveCore Multi-Agent Architecture" width="100%" />
</div>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Hiveagents-ones/hivecore-backend"><strong>Hiveagents-ones/hivecore-backend</strong></a><br/>
      <sub><code>Python</code> · <code>FastAPI</code> · <code>Django</code> · <code>Celery</code> · <code>MCP</code></sub><br/><br/>
      Multi-agent orchestration engine with a plan-critique adversarial revision loop, DB-driven multi-LLM routing &amp; pricing, Celery orphan watchdog, and automated <code>/verify</code> acceptance gates.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Hiveagents-ones/hive_runtime"><strong>Hiveagents-ones/hive_runtime</strong></a><br/>
      <sub><code>Python</code> · <code>Docker</code> · <code>Shell</code> · <code>Sidecar</code></sub><br/><br/>
      Sandboxed container &amp; sidecar execution runtime for autonomous agents with <code>PreToolUse</code> security guard hooks (including Bash), supervisor backoff, and <code>/verify</code> slash-command integration.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Hiveagents-ones/Hive"><strong>Hiveagents-ones/Hive</strong></a><br/>
      <sub><code>TypeScript</code> · <code>React</code> · <code>Tailwind CSS</code> · <code>Playwright</code></sub><br/><br/>
      Real-time collaborative multi-agent web workspace (lead frontend contributor with 156+ commits), featuring live artifact previews and full E2E verification.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Hiveagents-ones/hive-admin"><strong>Hiveagents-ones/hive-admin</strong></a><br/>
      <sub><code>TypeScript</code> · <code>React</code> · <code>Admin Console</code></sub><br/><br/>
      Operations, billing, and dynamic LLM provider configuration console for managing runtime deployments.
    </td>
  </tr>
</table>

---

### Open-Source Contributions — [Dreamshift](https://github.com/dreamshiftdev/dreamshift) (formerly Taskdesk)

I contribute to the TypeScript backend of this self-hosted AI agent platform, focusing on scheduling, recovery and diagnostics.

- **Codex reliability** · [Prevented tasks from acting on an interrupted response](https://github.com/dreamshiftdev/dreamshift/pull/5396) when a retry returned no output. Added [timeout diagnostics](https://github.com/dreamshiftdev/dreamshift/pull/5412) that identify the last stage reached without logging prompts or replies. In [40 controlled calls across two Linux users](https://github.com/dreamshiftdev/dreamshift/issues/4529#issuecomment-7864749548), all 18 induced timeouts reported the expected stage.
- **Scheduling** · [Split placement retries by computer](https://github.com/dreamshiftdev/dreamshift/pull/5602) so a slow Git clone no longer blocks unrelated server work. [Fixed a race](https://github.com/dreamshiftdev/dreamshift/pull/1728) that let concurrent tasks exceed a paired computer’s task limit and [kept scheduled jobs from missing a run](https://github.com/dreamshiftdev/dreamshift/pull/1702) while another job checked its prerequisites.
- **Upgrade testing** · [Added a GitHub Actions workflow](https://github.com/dreamshiftdev/dreamshift/pull/1705) that upgrades a stable server to a beta release on a fresh Ubuntu VM and verifies that user data survives.

[View my merged pull requests →](https://github.com/dreamshiftdev/dreamshift/pulls?q=is%3Apr+is%3Amerged+author%3APrayerT)

---

### Featured Open-Source Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/PrayerT/Showra"><strong>PrayerT/Showra</strong></a><br/>
      <sub><code>Python</code> · <code>TypeScript</code> · <code>Next.js</code> · <code>MCP</code> · <code>Temporal</code></sub><br/><br/>
      Warehouse-native product asset, catalog &amp; showroom platform featuring an MCP server, agent skills, Temporal workflows, and multi-service Docker/Terraform infra.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/PrayerT/intel-engine"><strong>PrayerT/intel-engine</strong></a><br/>
      <sub><code>Python</code> · <code>React</code> · <code>AI Agents</code></sub><br/><br/>
      Demand-driven cross-border market intelligence engine with automated source discovery, credibility scoring, and full unit-test coverage.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/PrayerT/retro-sfx-gen"><strong>PrayerT/retro-sfx-gen</strong></a><br/>
      <sub><code>Python</code> · <code>Zero-Dependency</code> · <code>Audio DSP</code></sub><br/><br/>
      Pure-Python procedural audio synthesizer for 8-bit and chiptune game sound effects with zero external dependencies.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/PrayerT/zicash-dashboard"><strong>PrayerT/zicash-dashboard</strong></a><br/>
      <sub><code>TypeScript</code> · <code>React</code> · <code>Tailwind CSS</code> · <code>ECharts</code></sub><br/><br/>
      Modern retail ERP analytics dashboard with interactive charts, geo maps, and responsive layouts.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/PrayerT/warehouse_manager"><strong>PrayerT/warehouse_manager</strong></a><br/>
      <sub><code>Python</code> · <code>Flask</code> · <code>Barcode</code></sub><br/><br/>
      Lightweight web-based warehouse management system with serial barcode generation and thermal printer integration.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/PrayerT/subtitle-tools"><strong>PrayerT/subtitle-tools</strong></a><br/>
      <sub><code>HTML</code> · <code>JavaScript</code> · <code>100% Client-Side</code></sub><br/><br/>
      Zero-upload browser utility for converting SRT/VTT/SBV subtitles and shifting timestamps locally.
    </td>
  </tr>
</table>

---

### Contribution Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PrayerT/PrayerT/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/PrayerT/PrayerT/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub Contribution Snake" src="https://raw.githubusercontent.com/PrayerT/PrayerT/output/github-contribution-grid-snake-dark.svg" width="100%" />
  </picture>
</div>

<div align="center">
  <img src="./assets/footer-wave.svg" alt="Built by PrayerT" width="100%" />
</div>
