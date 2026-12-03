### Hi, I'm Andres

**Senior SDET and AI automation engineer.** 9+ years of test automation, CI and release across iOS, Android, desktop and web. Lately I build AI agents and the evals that keep them honest.

**Now: payments fintech startup** (name under NDA), since Aug 2026
- An AI agent in Slack for every engineer, now the team's first stop for alerts and outages. Each agent is isolated, never sees a credential, and needs its owner's approval to act.
- The eval suite for the customer-support AI agent, at a 94% pass rate. A twice-daily LLM-as-judge review of real conversations found a platform bug that was inflating every dashboard.
- End-to-end testing and pre-merge gates for the core services, with mutation checks that prove the tests would catch a break on the money paths. The first run found 14 real defects.
- A shared Claude Code skills library, synced to every engineer's agent, so everyone tests and ships the same way.
- Self-hosted GitHub Actions runners: backend test time roughly halved, about 40,000 CI minutes saved a month.
- Production code too: KYC validations, a payment idempotency fix traced with a repro harness, and the backend move to AWS with a one-command rollback.

**Exodus Movement** (self-custody crypto wallet), 2022 to 2026
- Built the end-to-end automation from zero in TypeScript across iOS, Android, the Electron desktop app and the browser extension, focused on where users lose money or trust: send, receive, swap and buy.
- An AI bot that read each pull request, generated targeted tests and proposed them as a PR; an alert named the pull request that broke staging.
- AI triage that told a product bug from an environment problem. Led 4 QA engineers and owned release sign-off.

**Accenture**, 2017 to 2022: led a QA team of 15 building automated regression suites for enterprise systems.

### Open source

- **[jevvium](https://github.com/AndresCarreonDiaz/jevvium)**: write a mobile test plan in plain words and get a real Appium test. A decision model walks the plan through the app once; CI runs the plain WebdriverIO test it wrote, with no AI in the loop. Parallel simulators, real iPhones, React Native apps. On [npm](https://www.npmjs.com/package/jevvium).
- **[Capturia](https://github.com/AndresCarreonDiaz/capturia)**: 1st place, global, AI Tinkerers Generative UI Hackathon. An AI producer that installs as a camera on your Mac and puts live numbers, charts and votes on your feed in Zoom, Meet or Slack.
- **[AgentDesk](https://github.com/AndresCarreonDiaz/agentDesk)**: a drop-in front desk for AI agents that starts empty and learns from every visit. Built in a day with two teammates at the MongoDB hackathon in San Francisco.
- **[iJev](https://github.com/AndresCarreonDiaz/iJev)**: eyes for a text-only decision model, with no vision model. A weekend experiment, [written up](https://www.andresio.com/blog/i-built-eyes-for-an-ai-that-already-had-them).
- **[Qwen City](https://github.com/AndresCarreonDiaz/QwenCity)**: a 24/7 soap opera of AI agents where the chat is memory the characters act on. A week of it cost $0.36.

### Products I build and run

Four iOS apps on the App Store, built alone in Expo and React Native, each with a web app.

- **[Stylica](https://www.stylica.io)**: AI photo studio. One selfie becomes a headshot, a new outfit or a new place. Paying customers.
- **[Pixalia](https://pixalia.io)**: AI creators that turn your product into a vertical video ad. Paying customers.
- **[Booksic](https://booksic.io)**: soundtracks for the book you are reading, composed with AI.
- **[Meowsic](https://meowsic.io)**: a song from one sentence, and radio stations with an AI DJ.
- **[Bubblio](https://bubblio.dev)**: lets AI agents use your website, safely. One line of middleware learns what agents ask your site to do; nothing that changes data goes live until you allow it, spending waits for a passkey, and every action runs exactly once. `@bubblio/door` on npm, private beta.

### Toolbox

**Testing:** Playwright · Appium · WebdriverIO · Maestro · Jest · Vitest · Cypress · Selenium · BrowserStack · Percy · Charles Proxy · Postman<br>
**CI and release:** GitHub Actions · self-hosted macOS and Linux runners · pre-merge gates · mutation checks · Allure · release sign-off<br>
**AI and agents:** MCP · tool calling · RAG · LLM evals · LLM-as-judge · AI failure triage · Claude Code · Codex · Hermes Agent<br>
**Code:** TypeScript · Node · NestJS · React · Next.js · React Native · Expo · PostgreSQL (Supabase, Neon) · Stripe · AWS (ECS) · Docker

Most of my professional test code lives in private company repositories. The public repos here are my own projects.

[andresio.com](https://www.andresio.com) · [Writing](https://www.andresio.com/blog) · [LinkedIn](https://www.linkedin.com/in/andrescarreon/) · [CV](https://www.andresio.com/Andres-Carreon-CV.pdf)
