<a href="https://df.is-a.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile/banner-light.svg" />
    <img alt="ChuFei Wu (吳朱飛) — Backend &amp; Platform Engineer. Schematic trace showing contract spans, observed runtime events, and state-model path verification." src="./assets/profile/banner-light.svg" width="100%" />
  </picture>
</a>

<p align="center">
  <a href="https://df.is-a.dev">Portfolio</a> ·
  <a href="https://github.com/DF-wu/resume/blob/main/CHUFEIWU_Resume.pdf">Resume (PDF)</a> ·
  <a href="https://www.linkedin.com/in/chufei-wu-b33990164/">LinkedIn</a> ·
  <a href="mailto:df@dfder.tw">df@dfder.tw</a> ·
  <a href="https://g0v.social/@df">Mastodon (@df@g0v.social)</a>
</p>

I'm **ChuFei Wu (吳朱飛)**, a backend and platform engineer in Tainan, Taiwan (M.S./B.S. CS, NTOU). I maintain internal systems at Ming-Chyuan Ltd., run self-hosted services, and previously interned at ITRI deploying microservices on Azure Kubernetes Service. Open to backend and platform roles.

## Selected work

**[CCTS](https://github.com/DF-wu/CCTS):** A payment confirmation can arrive before its request even when both messages match their contracts. Built for my thesis, CCTS checks Pact verification results, RabbitMQ event logs, and state-model paths together to catch missing transitions and out-of-order deliveries.

**[CapsWriter-Offline-Container](https://github.com/DF-wu/CapsWriter-Offline-Container):** Offline voice dictation and shared NAS speech-to-text server ([`fork-v4.0.0`](https://github.com/DF-wu/CapsWriter-Offline-Container/releases/tag/fork-v4.0.0)) for Docker (CPU/GPU), Windows, and Intel Mac, with an OpenAI-compatible audio API.

**[catalina-mono](https://github.com/DF-wu/catalina-mono):** My fork of [`stanley2058/lilac-mono`](https://github.com/stanley2058/lilac-mono) (an event-driven agent runtime), adding Telegram, provider extensions, read-aloud, Discord recording, and Docker deployment while tracking upstream.

**[iDRACFanSpeedControl](https://github.com/DF-wu/iDRACFanSpeedControl):** Containerized Dell PowerEdge fan controller ([GHCR](https://github.com/DF-wu/iDRACFanSpeedControl/pkgs/container/idrac-fan-control)) driven by iDRAC, NVMe, disk, and GPU temperatures with guided setup, diagnostics, and fail-safe handback.

<details>
<summary>More projects</summary>

- **[HideReplier](https://github.com/DF-wu/HideReplier):** Anonymous Discord reply bot for NTOU CS, rewritten from Java/Spring Boot to Go and Vite to run on a 256 MB Fly.io VM.
- **[myServices](https://github.com/DF-wu/myServices):** Configuration and operations notes for my self-hosted services.
- **[Skills](https://github.com/DF-wu/Skills):** Public Agent Skills for AI coding agents; most pair `SKILL.md` with runnable Go, Python, or Node.js tools and tests.
- **[df.is-a.dev](https://df.is-a.dev):** Personal portfolio and CV site in [`site/`](./site).
- **[BehaviorMonitor](https://github.com/DF-wu/BehaviorMonitor):** Real-time React, TypeScript, and Firebase full-stack experiment.
- **[urlbalancer](https://github.com/DF-wu/urlbalancer):** Control-plane and data-plane reverse-proxy experiment in Go, Gin, React, and SQLite.
- **CCTS PoC services:** [orchestrator](https://github.com/DF-wu/CCTS_poc_orchestrator), [payment](https://github.com/DF-wu/CCTS_poc_payment), [points](https://github.com/DF-wu/CCTS_poc_points), and [logging](https://github.com/DF-wu/CCTS_poc_logging).

</details>

## Open source

Upstream in [`stanley2058/lilac-mono`](https://github.com/stanley2058/lilac-mono) (distinct from `catalina-mono`), I fixed a restart failure on stored messages with over 128 parts ([#40](https://github.com/stanley2058/lilac-mono/pull/40)) and stopped macOS Safari from clearing drafts when confirming IME text with Enter ([#39](https://github.com/stanley2058/lilac-mono/pull/39)). See [GitHub search](https://github.com/search?q=author%3ADF-wu+is%3Apr+is%3Amerged+-user%3ADF-wu+is%3Apublic&type=pullrequests) for all external PRs.

<details>
<summary>Other merged PRs by repo</summary>

- **[`stanley2058/lilac-mono`](https://github.com/stanley2058/lilac-mono):** [#36](https://github.com/stanley2058/lilac-mono/pull/36) deterministic UUID delivery IDs for webhooks and workflow cancellation; [#35](https://github.com/stanley2058/lilac-mono/pull/35) reply links on the configured GitHub host; [#13](https://github.com/stanley2058/lilac-mono/pull/13) prevent `issue_comment` self-trigger loops; [#4](https://github.com/stanley2058/lilac-mono/pull/4) & [#5](https://github.com/stanley2058/lilac-mono/pull/5) custom Tavily API endpoint and cleanup; [#1](https://github.com/stanley2058/lilac-mono/pull/1) Exa web search provider.
- **[`Minidoracat/mcp-feedback-enhanced`](https://github.com/Minidoracat/mcp-feedback-enhanced):** [#138](https://github.com/Minidoracat/mcp-feedback-enhanced/pull/138) Traditional Chinese localization and docs.
- **[`yym68686/ChatGPT-Telegram-Bot`](https://github.com/yym68686/ChatGPT-Telegram-Bot):** [#111](https://github.com/yym68686/ChatGPT-Telegram-Bot/pull/111) Markdown table syntax fix in docs.
- **[`SrinivasanTarget/ContractTestingBoilerplate`](https://github.com/SrinivasanTarget/ContractTestingBoilerplate):** [#167](https://github.com/SrinivasanTarget/ContractTestingBoilerplate/pull/167) Pact Broker port fix.
- **[`flipperdevices/flipperzero-firmware`](https://github.com/flipperdevices/flipperzero-firmware):** [#691](https://github.com/flipperdevices/flipperzero-firmware/pull/691) `docker-compose` build docs fix.
- **[`WayneChang65/ptt-crawler`](https://github.com/WayneChang65/ptt-crawler):** [#19](https://github.com/WayneChang65/ptt-crawler/pull/19) typo fix (`BP` abbreviation).
- **[`penut85420/TranslationImprover`](https://github.com/penut85420/TranslationImprover):** [#3](https://github.com/penut85420/TranslationImprover/pull/3) MIT license and English README.
- **[`is-a-dev/register`](https://github.com/is-a-dev/register):** [#19293](https://github.com/is-a-dev/register/pull/19293) `df.is-a.dev` domain registration (`df.json`).
- **[`github-education-resources/GitHubGraduation-2022`](https://github.com/github-education-resources/GitHubGraduation-2022):** [#7039](https://github.com/github-education-resources/GitHubGraduation-2022/pull/7039) 2022 graduation profile submission.

</details>

## Research

At [SOSELab](https://ntou-soselab.github.io/SOSELab/) (advised by [Prof. Shang-Pin Ma](https://ntou-soselab.github.io/SOSELab/director.html)), I published [IEEE APSEC 2022](https://ieeexplore.ieee.org/document/10043304/) (first author), won the **TCSE 2022 Best Chinese Paper Award**, and co-authored [IEEE ICS 2020](https://ieeexplore.ieee.org/document/9359082/).

<details>
<summary>Thesis &amp; full publications</summary>

1. **Master's Thesis (2022):** Chu-Fei Wu (吳朱飛). *Study on Contract Testing and End-to-End Testing for Event-driven Microservice Systems* (事件驅動微服務系統之契約測試及端到端測試方法研究). Department of Computer Science and Engineering, National Taiwan Ocean University. Advisor: Shang-Pin Ma (馬尚彬). Catalog ID `110NTOU5394018`. [NCL thesis record](https://hdl.handle.net/11296/2qgj97) · [CCTS research notes](https://github.com/DF-wu/CCTS/blob/master/doc/research.md)
2. **IEEE APSEC 2022:** Chu-Fei Wu, Shang-Pin Ma, An-Chi Shau, Hang-Wei Yeh. *Testing for Event-Driven Microservices Based on Consumer-Driven Contracts and State Models.* 29th Asia-Pacific Software Engineering Conference (APSEC 2022), Virtual, December 2022, pp. 467–471. [IEEE Xplore](https://ieeexplore.ieee.org/document/10043304/) · [DOI](https://doi.org/10.1109/APSEC57359.2022.00064)
3. **TCSE 2022 · Best Chinese Paper Award (最佳中文論文獎):** 吳朱飛、馬尚彬、邵安祺。〈事件驅動微服務系統之複合契約測試機制〉。2022 年台灣軟體工程研討會（TCSE），台北（政治大學），2022 年 6 月。
4. **NCS 2021:** 馬尚彬、陳宣同、吳朱飛、王宇德、黃郁文、張仕穎。〈數位個人資料授權之計價與雙向支付平台之系統設計〉。2021 年全國計算機會議（NCS 2021），台中（東海大學），2021 年 12 月。
5. **IEEE ICS 2020:** Yu-Te Wang, Chu-Fei Wu, Shang-Pin Ma, Hsuan-Tung Chen, Shih-Ying Chang, ChunSheng Li. *PDAS: A Digital-Signature-Based Authorization Platform for Digital Personal Data.* 2020 International Computer Symposium (ICS 2020), Tainan, Taiwan, December 2020. [IEEE Xplore](https://ieeexplore.ieee.org/document/9359082/) · [DOI](https://doi.org/10.1109/ICS51289.2020.00070)
6. **TCSE 2020:** 馬尚彬、陳宣同、張仕穎、吳朱飛、王宇德、陳筱蓉、李昀陞。〈基於數位簽章之個資授權平台設計〉。2020 年台灣軟體工程研討會（TCSE），嘉義（嘉義大學），2020 年 7 月。

Full lab publication index: [SOSELab publications](https://ntou-soselab.github.io/SOSELab/publications.html).

</details>

## Experience

- **Ming-Chyuan Ltd.** — MIS / internal systems (2012–present): maintaining CNC manufacturing systems and modernizing legacy workflows.
- **SOSELab, NTOU CSE** — Research assistant (2020–2022): built CCTS and its proof-of-concept services for my thesis.
- **ITRI · PDAS-team** — Software engineer intern (Jul–Dec 2021): personal-data authorization and payment systems.
- **National Taiwan Ocean University** — Teaching assistant (2020–2022): migrated course materials to a newer CMS and supported classes.

<details>
<summary>GitHub activity cards</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/0-profile-details.svg" />
    <img alt="GitHub profile details" src="./profile-summary-card-output/github/0-profile-details.svg" width="700" />
  </picture>
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/1-repos-per-language.svg" />
    <img alt="Repositories per language" src="./profile-summary-card-output/github/1-repos-per-language.svg" width="340" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/2-most-commit-language.svg" />
    <img alt="Most committed languages" src="./profile-summary-card-output/github/2-most-commit-language.svg" width="340" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/3-stats.svg" />
    <img alt="GitHub stats" src="./profile-summary-card-output/github/3-stats.svg" width="340" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/4-productive-time.svg" />
    <img alt="Productive time" src="./profile-summary-card-output/github/4-productive-time.svg" width="340" />
  </picture>
</p>

<sub>Generated by <a href="https://github.com/vn7n24fzkq/github-profile-summary-cards">github-profile-summary-cards</a>.</sub>

</details>
