<h1 style="color:#2E7D32;">Shivam Kumar</h1>

**Senior AI Engineer | Agentic AI · RAG · MCP · LLM Platforms · Python**
New Delhi, India (open to remote) | +91-7065233064 | kshivam1177@gmail.com | linkedin.com/in/kshivam1177 | github.com/kshivam1177

<h2 style="color:#2E7D32; border-bottom: 2px solid #A5D6A7; padding-bottom: 2px;">Summary</h2>

AI engineer who ships agents and RAG systems to production and has the platform depth to keep them running. 9+ years building at scale: apps for 330K+ daily users and 5M+ learners, a notification platform sending 2–3 million messages a day. Recently built and deployed an AI pull-request review agent, a single-tenant AI assistant and an open-source MCP server with 58 tools, and cut a 30+ server release process from 3–4 hours to 20–30 minutes. AI-native every day with Claude Code, Codex, Antigravity and GitHub Copilot (custom skills, sub-agents, MCP servers, hooks).

<span style="color:#2E7D32;"><b>Selected Impact:</b></span> 58-tool MCP server (open source): lets AI coding agents build, run and test Android apps end to end | [ReviewFox](https://ai-review-fox.navnitblister.com/), deployed: reviews every pull request automatically and posts inline comments, with no human trigger<br />Release automation, 30+ servers: full deployments cut from 3–4 hours to 20–30 minutes | SDK platform, 10+ enterprise apps: client integration cut from 1 week to 1–2 days; 2–3M notifications a day at a 90% delivery rate

<h2 style="color:#2E7D32; border-bottom: 2px solid #A5D6A7; padding-bottom: 2px;">Core Skills</h2>

- **Agentic AI & LLM:** agent design, tool calling, MCP servers, RAG, embeddings, vector search, prompt engineering, conversational memory, provider-agnostic LLM routing (OpenAI, Groq), guardrails
- **AI-Native Development:** Claude Code, Codex, Antigravity, GitHub Copilot, custom skills, sub-agents, hooks
- **Backend & Data:** Python, FastAPI, Node.js, TypeScript, Next.js, REST, Spring Boot
- **Cloud & DevOps:** AWS, Docker, Kubernetes, GitHub Actions (self-hosted runners), CI/CD, Azure Pipelines
- **Mobile:** Flutter, Dart, Kotlin, Swift, React Native, offline-first sync, cross-platform SDKs
- **Engineering:** system design, event-driven services, Clean Architecture, testing, code reviews, mentoring
- **Currently building hands-on:** LangGraph, evals and tracing (RAGAS, Langfuse), vector databases (pgvector), hybrid search and reranking, local models (Ollama)

<h2 style="color:#2E7D32; border-bottom: 2px solid #A5D6A7; padding-bottom: 2px;">AI Projects</h2>

**ReviewFox: AI Pull Request Review Agent | GitHub Actions, REST API, LLM (Groq free tier) | Deployed** | [Live](https://ai-review-fox.navnitblister.com/)
- Automated first-pass code review: the agent posts inline GitHub comments on architecture, naming, and each repo's own guidelines, with no human trigger.
- Zero-touch: a GitHub Actions workflow calls one REST endpoint on PR creation; review and comment posting run fully in the backend.
- Triage-ready output: three severities (Blocker, Warning, Good to have), each with the rule, source, confidence and a suggested diff.

**AI - Clever Owl: Single-Tenant AI Assistant | Python, FastAPI, OpenAI APIs, Vector Search, Next.js | Deployed**
- Gave a company a single-tenant AI assistant that answers questions from its own documents (PDF, Word, text, Excel), with a Python backend and a Next.js chat UI.
- Answers real-time questions from live data: connects to the company's database, builds and executes queries, and calls APIs on request, returning the result in chat.
- Runs scheduled reports: executes a data query or an API call on a schedule and sends the report daily or at a set time; also sends emails and collects information from people when needed.

**[AndroidMCP-Framwork](https://github.com/kshivam1177/android-mcp-framwork) (open source) | Node.js, TypeScript, Python**
- Gave AI coding agents 58 tools across 11 workflows to build, run and test Android apps through adb and uiautomator2, plus Compose scaffolding; verified with unit tests and MCP smoke tests.

**[Deployment Manager](http://sfabuild.cboservices.co): Release Automation for 30+ Multi-Tenant Servers | GitHub Actions, self-hosted runners, Bash**
- Cut full web and API deployments from 3–4 hours to 20–30 minutes with one person monitoring, replacing manual builds and Azure Pipelines with one centralised pipeline (some servers host around 100 companies each).
- Made rollouts safe at scale: deploy to one server or all by company code, in parallel batches, skipping offline servers, isolating failures and sending one summary email.

<h2 style="color:#2E7D32; border-bottom: 2px solid #A5D6A7; padding-bottom: 2px;">Experience</h2>

### Contract & Freelance — Jun 2026 – Oct 2026
**CBO ERP Limited (Contract) — Aug 2026 – Oct 2026**
- Cut web and API release time from 3–4 hours to 20–30 minutes across 30+ servers as the sole owner of the GitHub Actions pipeline (see [Deployment Manager](http://sfabuild.cboservices.co)).
- Brought AI and automation to field users: shipped a RAG chatbot, scan-based sales upload and face-scan attendance in the offline-first Flutter app.

**Savera Storewell (Freelance) — Jun 2026**
- Delivered [Savera Staff](https://play.google.com/store/apps/details?id=com.palang.savera_rm&hl=en_IN), an app that tracks relationship managers across a multi-level hierarchy and lets production staff log in with their own credentials, with a Next.js admin backend.

### Xeno Private Limited, New Delhi — Sep 2023 – Jan 2026
*Senior Software Engineer, Mobile Platform & Backend Systems*
- Cut client SDK integration time from 1 week to 1–2 days by leading SDKs built from scratch for [Android](https://guide.sonatype.com/component/maven/com.getxeno.sdk%3Axeno-android/1.0.0), iOS, React Native, [Flutter](https://pub.dev/packages/xeno_flutter) and [web](https://www.npmjs.com/package/xeno-sdk-web), adopted by 10+ enterprise apps.
- SDK capabilities: notification SDK, deeplinks, click tracking and uninstall tracking.
- Delivered 2–3 million notifications a day for 8–10 clients at a 90% delivery rate by architecting the campaign platform on Kubernetes, Docker, Redis, RabbitMQ and AWS.
- Gave clients visibility into data sync with webhook products, customer data reconciliation, a sent-vs-received events dashboard, reports and mismatch alerts.
- Grew a team of 2–3 engineers through mentoring, design discussions and code reviews.

### IvyPods Technologies (Yellow Class), Gurugram — Oct 2021 – Aug 2023
*Senior Software Engineer, Mobile Product Engineering | SpeakX* | [Android](https://play.google.com/store/apps/details?id=yellowclass.kids.live&hl=en_IN) · [iOS](https://apps.apple.com/in/app/speakx-english-speaking-app/id6756059415)
- Cut feature delivery time by 50%+ and removed the wait for app store releases with a backend-driven dynamic UI built on reusable JSON rendering components.
- Personalised learning for 5M+ users with GenAI English exercise generation and audio pronunciation evaluation APIs, plus user management and push backends.
- Held a weekly release cycle for 6 engineers while owning the roadmap, architecture and quality.

### CBO ERP Limited, New Delhi — Oct 2017 – Sep 2021
*Senior Software Engineer – Mobile & Platform Systems | CBO SFA (Android & iOS) — Jan 2020 – Sep 2021 (On-site)* | [Android](https://play.google.com/store/apps/details?id=com.cbo.moibile_reporting_new&hl=en_IN) · [iOS](https://apps.apple.com/in/app/cbo-sfa/id1562996802)
- Moved a field app with 330K+ daily active users from Android to Flutter in under 6 months, improving release velocity, crash stability and code reuse.
- Kept field teams productive without connectivity with an offline-first, backend-driven platform: SQLite sync, GPS tracking, multimedia presentations and runtime validations.

*Software Engineer – Mobile Engineering | CBO SFA Native & HairFact (Android & iOS) — Oct 2017 – Dec 2019*
- Migrated native Android apps to Flutter with modular architecture and state management → payments, push notifications, Firebase chat, crash reporting and ERP integrations on one codebase.

### Timble Technologies, New Delhi — Mar 2017 – Sep 2017
*Software Engineer, Android | Delhi Ford*
- Built service booking, comparison workflows and background processing.

<h2 style="color:#2E7D32; border-bottom: 2px solid #A5D6A7; padding-bottom: 2px;">Education</h2>

Bachelor of Computer Applications (BCA), Indira Gandhi National Open University — 2020
