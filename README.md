<a href="https://www.andresio.com">
  <img alt="Andres Carreon. I break software on purpose. Senior SDET and AI automation engineer: 10 years testing iOS, Android, desktop and web apps. A real jevvium run: a login test explored on an iOS simulator, passed in 5.2 seconds and replayed with plain Appium." src="https://raw.githubusercontent.com/AndresCarreonDiaz/AndresCarreonDiaz/main/assets/banner.svg" width="100%">
</a>

### Experience

<details>
<summary><b>Payments fintech startup</b> (name under NDA) · Aug 2026 to now · AI agents for every engineer, LLM evals, release gates, CI</summary>
<br>

- An AI agent in Slack for every engineer, now the team's first stop for alerts and outages. Each agent is isolated, never sees a credential, and needs its owner's approval to act.
- The eval suite for the customer-support AI agent, at a 94% pass rate. A twice-daily LLM-as-judge review of real conversations found a platform bug that was inflating every dashboard.
- End-to-end testing and pre-merge gates for the core services, with mutation checks that prove the tests would catch a break on the money paths. The first run found 14 real defects.
- A shared Claude Code skills library, synced to every engineer's agent, so everyone tests and ships the same way.
- Self-hosted GitHub Actions runners: backend test time roughly halved, about 40,000 CI minutes saved a month.
- Production code too: KYC validations, a payment idempotency fix traced with a repro harness, and the backend move to AWS with a one-command rollback.

</details>

<details>
<summary><b>Exodus Movement</b> (self-custody crypto wallet) · 2022 to 2026 · built the test automation from zero, led 4 QA engineers</summary>
<br>

- Built the end-to-end automation from zero in TypeScript across iOS, Android, the Electron desktop app and the browser extension, focused on where users lose money or trust: send, receive, swap and buy.
- An AI bot that read each pull request, generated targeted tests and proposed them as a PR; an alert named the pull request that broke staging.
- AI triage that told a product bug from an environment problem, in Slack run reports with logs and screenshots.
- Led 4 QA engineers and owned release sign-off.

</details>

<details>
<summary><b>Accenture</b> · 2017 to 2022 · led a QA team of 15</summary>
<br>

- Led a QA team of 15 building automated regression suites and page-object frameworks in CI for enterprise systems.

</details>

### Contributing to Hermes Agent

<a href="https://www.andresio.com/contributions#work-folder-deleted"><img alt="P1 bug in Hermes Agent: the clean-up can delete a git worktree you worked in today, with its .env and local database. Opens the video, 14 seconds." src="https://raw.githubusercontent.com/AndresCarreonDiaz/AndresCarreonDiaz/main/assets/bug-work-folder-deleted.svg" width="49%"></a>
<a href="https://www.andresio.com/contributions#restore-wrong-agent"><img alt="P1 bug in Hermes Agent: restoring a full backup can write the default agent over the one you are using. Opens the video, 16 seconds." src="https://raw.githubusercontent.com/AndresCarreonDiaz/AndresCarreonDiaz/main/assets/bug-restore-wrong-agent.svg" width="49%"></a>

[Hermes Agent](https://github.com/NousResearch/hermes-agent) is the open-source AI agent by Nous Research, and I use it too. Each bug is reproduced step by step before it is reported, and each fix comes with a test. [All of them, with videos](https://www.andresio.com/contributions).

- **Merged:** the repair of [two release checks](https://github.com/NousResearch/hermes-agent/pull/181630) that blocked a release, with me as co-author.
- **Continued by a maintainer,** with my commits in their pull request: the [deleted work folder](https://github.com/NousResearch/hermes-agent/pull/181783) and the [restore over the wrong agent](https://github.com/NousResearch/hermes-agent/pull/181785), both P1 (high priority), a [damaged chat database](https://github.com/NousResearch/hermes-agent/pull/181791) that can stop the app without saying why, a [Local backup model](https://github.com/NousResearch/hermes-agent/pull/181793) that may never take over, and [lost unsent text](https://github.com/NousResearch/hermes-agent/pull/180405).
- **Waiting for review:** a [right sidebar](https://github.com/NousResearch/hermes-agent/pull/181263) that closes when you come back to a chat, and [`/new` in a second tab](https://github.com/NousResearch/hermes-agent/pull/179403) that replaces the first chat.
- **[Hermes watch](https://github.com/AndresCarreonDiaz/hermes-watch),** my own project: it turns merged changes into Playwright tests for the Hermes Desktop app. When one breaks, it looks for the change that did it.

### jevvium

<a href="https://github.com/AndresCarreonDiaz/jevvium"><img alt="Four iOS simulators explore five acceptance criteria of a shop app at once while the terminal prints the run" src="https://raw.githubusercontent.com/AndresCarreonDiaz/jevvium/main/docs/demo.gif" width="100%"></a>

Write a mobile test plan in plain words and get a real Appium test. A decision model walks the plan through the app once; jevvium writes the path as a plain WebdriverIO test, replays it with plain Appium to prove it stands on its own, and hands it to CI with no AI in the loop. Parallel simulators, real iPhones, React Native apps. [Read the code](https://github.com/AndresCarreonDiaz/jevvium) · `npm i -D jevvium`

### Products I build and run

Four iOS apps on the App Store, built alone in Expo and React Native, each with a web app.

<a href="https://www.stylica.io"><img alt="Stylica: AI photo studio. Paying customers, on the App Store." src="https://raw.githubusercontent.com/AndresCarreonDiaz/AndresCarreonDiaz/main/assets/card-stylica.svg" width="49%"></a>
<a href="https://pixalia.io"><img alt="Pixalia: AI creators that make video ads. Paying customers, on the App Store." src="https://raw.githubusercontent.com/AndresCarreonDiaz/AndresCarreonDiaz/main/assets/card-pixalia.svg" width="49%"></a>
<a href="https://booksic.io"><img alt="Booksic: soundtracks for the book you are reading. On the App Store." src="https://raw.githubusercontent.com/AndresCarreonDiaz/AndresCarreonDiaz/main/assets/card-booksic.svg" width="49%"></a>
<a href="https://meowsic.io"><img alt="Meowsic: songs from one sentence and radio stations with an AI DJ. On the App Store." src="https://raw.githubusercontent.com/AndresCarreonDiaz/AndresCarreonDiaz/main/assets/card-meowsic.svg" width="49%"></a>
<a href="https://bubblio.dev"><img alt="Bubblio: lets AI agents use your website, safely. Private beta, SDK on npm." src="https://raw.githubusercontent.com/AndresCarreonDiaz/AndresCarreonDiaz/main/assets/card-bubblio.svg" width="49%"></a>
<a href="https://github.com/AndresCarreonDiaz/capturia"><img alt="Capturia: an AI producer inside your camera. 1st place, AI Tinkerers Generative UI Hackathon. Open source." src="https://raw.githubusercontent.com/AndresCarreonDiaz/AndresCarreonDiaz/main/assets/card-capturia.svg" width="49%"></a>

### More open source

- **[AgentDesk](https://github.com/AndresCarreonDiaz/agentDesk)**: a drop-in front desk for AI agents that starts empty and learns from every visit. Built in a day with two teammates at the MongoDB hackathon in San Francisco.
- **[iJev](https://github.com/AndresCarreonDiaz/iJev)**: eyes for a text-only decision model, with no vision model. A weekend experiment.
- **[Qwen City](https://github.com/AndresCarreonDiaz/QwenCity)**: a 24/7 soap opera of AI agents where the chat is memory the characters act on.

### Writing

- [Will agents learn every website, or will websites learn agents?](https://www.andresio.com/blog/agents-learn-sites-or-sites-learn-agents) · Nov 2026
- [I built a door for AI agents. Nobody walked through it.](https://www.andresio.com/blog/nobody-walked-through-my-agent-door) · Nov 2026
- [I spent a weekend giving an AI eyes. It already had them.](https://www.andresio.com/blog/i-built-eyes-for-an-ai-that-already-had-them) · Oct 2026
- [I ran an AI soap opera on Qwen Cloud for a week. It cost $0.36.](https://www.andresio.com/blog/building-qwen-city) · Jul 2026

### Toolbox

**Testing:** Playwright · Appium · WebdriverIO · Maestro · Jest · Vitest · Cypress · Selenium · BrowserStack · Percy · Charles Proxy · Postman<br>
**CI and release:** GitHub Actions · self-hosted macOS and Linux runners · pre-merge gates · mutation checks · Allure · release sign-off<br>
**AI and agents:** MCP · tool calling · RAG · LLM evals · LLM-as-judge · AI failure triage · Claude Code · Codex · Hermes Agent<br>
**Code:** TypeScript · Node · NestJS · React · Next.js · React Native · Expo · PostgreSQL (Supabase, Neon) · Stripe · AWS (ECS) · Docker

<sub>Most of my professional test code lives in private company repositories. The public repos here are my own projects.</sub>

[andresio.com](https://www.andresio.com) · [LinkedIn](https://www.linkedin.com/in/andrescarreon/) · [CV](https://www.andresio.com/Andres-Carreon-CV.pdf)
