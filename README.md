<div align="center">
  <img src="./assets/hero-banner.svg" alt="PrayerT — Full-Stack and AI Agent Infrastructure Engineer" width="100%" />
</div>

I build software that coordinates AI agents and recovers interrupted work. I led a four-person team that shipped **HiveCore**, and I contribute to **Dreamshift** (formerly Taskdesk). I work mainly in Python and TypeScript, from Linux services to React interfaces.

**Open to remote roles** · UTC+8 · Comfortable working asynchronously in English

## Reliability work in Dreamshift

[13 merged pull requests](https://github.com/dreamshiftdev/dreamshift/pulls?q=is%3Apr+is%3Amerged+author%3APrayerT) in a self-hosted AI agent platform. Here are three changes you can trace from the failure to the fix.

**What happens to a message if the server crashes before saving its queue?**  
A chat could answer a new question while an earlier correction stayed queued. I [fixed the recovery path](https://github.com/dreamshiftdev/dreamshift/pull/5993) and tested it with two Linux users and a simulated client. With the relay still running, **6 of 6 chats recovered, up from 0 of 6**. Each correction arrived once, in order.

**Where did a timed-out request stop?**  
I [prevented the Codex judge from using an interrupted decision](https://github.com/dreamshiftdev/dreamshift/pull/5396) after an empty retry and [added stage timings](https://github.com/dreamshiftdev/dreamshift/pull/5412) without logging prompts or replies. In [40 controlled calls](https://github.com/dreamshiftdev/dreamshift/issues/4529#issuecomment-7864749548), all 18 induced timeouts logged the expected stage.

**Should one slow clone hold up other chats?**  
I [split scheduling retries by computer](https://github.com/dreamshiftdev/dreamshift/pull/5602) so other work could start during a clone. On shared Linux servers, I also [kept nested Bash commands within job limits](https://github.com/dreamshiftdev/dreamshift/pull/6475).

**Code review** · I [reproduced a lock held by a detached child process](https://github.com/dreamshiftdev/dreamshift/pull/6402#issuecomment-7941782149) and shared a two-user test case. The [PR author confirmed the bug and reported](https://github.com/dreamshiftdev/dreamshift/pull/6402#issuecomment-7990759325) that their fix reduced the wait from 6.6 seconds to 77 ms in one comparison.

## HiveCore

I led the engineering team from design to production and worked on both the execution engine and the workspace. HiveCore breaks a software task into steps, runs independent steps in parallel, and revises the plan when verification fails.

[Orchestration service](https://github.com/Hiveagents-ones/hivecore-backend) · [Sandbox runtime](https://github.com/Hiveagents-ones/hive_runtime) · [React workspace](https://github.com/Hiveagents-ones/Hive) · [Billing and model configuration](https://github.com/Hiveagents-ones/hive-admin)

<details>
<summary>View the HiveCore architecture</summary>
<img src="./assets/hivecore-arch.svg" alt="HiveCore orchestration, model routing and sandbox architecture" width="100%" />
</details>

## Other projects

- **[Showra](https://github.com/PrayerT/Showra)** turns warehouse photos, video and voice notes into a catalog that suppliers can review and buyers can browse. Built with Flutter, Django, React, Next.js and Temporal.
- **[Intel Engine](https://github.com/PrayerT/intel-engine)** discovers and scores sources for cross-border market research, with a Python and SQLite backend and a React interface.

<details>
<summary>More projects</summary>

- [Warehouse Manager](https://github.com/PrayerT/warehouse_manager) · Inventory, barcode generation and thermal printing
- [Zicash Dashboard](https://github.com/PrayerT/zicash-dashboard) · Retail analytics with React and ECharts
- [Retro SFX Generator](https://github.com/PrayerT/retro-sfx-gen) · Procedural sound effects in Python
- [Subtitle Tools](https://github.com/PrayerT/subtitle-tools) · Browser-only subtitle conversion and timing adjustments

</details>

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
