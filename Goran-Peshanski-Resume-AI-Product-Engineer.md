![Goran Peshanski](goran-peshanski-photo.jpg)

# Goran Peshanski

**AI Product Engineer | Engineering Lead**

Skopje, North Macedonia

Email: pesanski.goran@gmail.com · LinkedIn: [linkedin.com/in/goran-peshanski](https://www.linkedin.com/in/goran-peshanski/) · GitHub: [github.com/gpeshans](https://github.com/gpeshans)

## Summary

AI Product Engineer and technical leader with 13+ years of experience, the last two and a half years building AI-native products end to end: LLM agents that run in production, the evals and tooling that keep them reliable, and AI features that stream straight into the product.

At [Beep AI](https://www.justbeep.it/), that means working across the AI stack of a platform where 2,000 to 4,000 LLM agents trade for users at any given time, from the agent engine and shared LLM layer to MCP tools and evals. A replay eval there led to a model switch that made each sponsored trading call about 16x faster and about 85% cheaper. I built the LLM composer and agentic execution engine behind [Mosh](https://app.justbeep.it/mosh), an AI-managed investing product. Before that, I built the contract-drafting engine at Cimphony AI, and in my own time I created [Spencer](https://github.com/gpeshans/spencer), an open-source AI reporting tool for Supabase.

Good AI features have to hold up in real use, so I lean on evals to check quality, cost and latency before trusting anything in production. Eight-plus years of leading engineering teams, most of them fully remote, have taught me to turn product goals into clear plans, explain trade-offs simply, and give engineers room to own their work.

## Experience

### [Beep AI, Inc.](https://www.justbeep.it/), San Francisco, CA, USA (Remote) - *Founding Engineering Lead*

JUNE 2025 - PRESENT

- **Role:** Founding engineer and Engineering Lead on a fully remote, highly autonomous team building [Beep](https://www.justbeep.it/), an AI-native trading platform on Sui where 2,000 to 4,000 LLM agents at a time trade prediction markets and perpetual futures for users.
- **Prediction markets:** Own the Polymarket integration, including its funding flow (deposits, withdrawals and cross-chain USDC transfers), the execution and reconciliation of the prediction agents, and exactly-once agent fees.
- **Customizable agents:** Users define their own trading agents with plain-language instructions, and each agent runs on those instructions within limits on leverage and trade size, with a conservative default when the instructions are empty. I built the first version.
- **Shared LLM layer:** Co-built the layer every agent runs on: a model registry across the major providers, an audit log of LLM decisions, and tracking of every call's cost and response time, which drives agent budgets, credit alerts and model replacement when one slows or hangs.
- **Model selection and eval:** Built replay evals that rerun real production prompts against other models and settings, comparing quality, latency and cost against a noise floor. One led to a model switch: the median sponsored trading call went from 112 seconds to about 7, roughly 16x faster, and about 85% cheaper per call.
- **MCP tools:** Contributed early wallet and product tools to Beep's MCP server, plus the shared Zod-typed tool definition that both the MCP tools and the LangChain agents build on.
- **Chat agent:** Built Money Talks, a chat agent for Beep users with streamed answers, pgvector memory, text-to-SQL and generated charts.
- **Scale:** Got the platform ready for up to 2,500 agents at the Token2049 conference: sponsored agents now trade every 15 minutes, for a third of the model spend, and a sponsor-wallet pool and queue cut free-agent claim waits from about 45 seconds to about 6.
- **[Mosh](https://app.justbeep.it/mosh):** Led the product from first code to real-money launch in under five weeks, driving product decisions and coordinating backend, web, iOS and Android. Mosh turns an investing idea into an AI-managed basket of perpetual futures on Hyperliquid, and I built its LLM composer and agentic execution engine.

### [Cimphony AI, Inc.](https://www.linkedin.com/company/cimphony-ai/), San Francisco, CA, USA (Remote) - *Engineering Lead*

OCTOBER 2024 - JUNE 2025

- **Team:** Part of a small, fully remote team of independent contributors building Cimphony, an AI-native platform that drafts, reviews and tracks contracts for startups and SMBs. Each engineer owned large product areas and drove features end to end.
- **Drafting:** Built the contract-drafting engine: a planning model outlines each document, a second model writes each section, and drafts stream live over SSE, resuming after a dropped connection.
- **Model selection:** Added a model-comparison mode and ran side-by-side reviews across providers, which put GPT-4.1 for planning and Claude Sonnet 4 for drafting into production.
- **Review:** Built playbook-driven contract review, where a company's own playbook shapes the review prompts, redline order and confidence score.
- **Agents and templates:** Added specialist agents and a router that picks the right one for each request, routing checks in the team's intent eval, and template ingestion with pgvector embeddings.
- **Document conversion:** Built style-preserving conversion between DOCX, HTML and PDF.

### [Jeeves, Inc.](https://www.tryjeeves.com/), Miami, FL, USA (Remote) - *Engineering Team Lead*

MAY 2022 - OCTOBER 2024

- **Role:** Technical lead for the fully remote Customer Accounting and Underwriting teams, setting quarterly objectives with Product and owning planning, delivery and stakeholder expectations.
- **ERP sync:** Designed and led the new Customer Accounting module, which lets customers connect their ERPs and sync data into [Jeeves](https://www.tryjeeves.com/).
- **Other features:** Led and built several independent features, including the transaction exporter and the SAP integration.
- **Underwriting data:** Led the design and build of the ETL pipeline that pulls data from multiple sources into underwriting.
- **Card processing:** Played a key role in the Cards team's rewrite of the card transaction processing engine, making it scalable and resilient.

## Open Source

### [Spencer](https://github.com/gpeshans/spencer) - *Creator*

JULY 2026 - PRESENT

- [Spencer](https://github.com/gpeshans/spencer) is an open-source expense tracker on Supabase, extended with report-engine: a standalone TypeScript library that turns plain-language questions into reports, charts and PDFs from Postgres data.
- Designed a plan-then-verify flow: the LLM plans the report and writes SQL without any tools, and code validates, runs and cross-checks every query against SQL compiled from the plan.
- Generates a semantic model of the database from schema introspection, so the LLM works from clean, structured knowledge and risky RLS setups get flagged.
- Measured it with a code-graded eval suite covering correctness, tenant isolation and prompt injection, along with cost and latency per question.
- Hardened the SQL layer with a parser-based allow-list, read-only transactions and row-level security, including protection against a published bypass of the Postgres MCP Pro server.
- Wrote the LLM layer with validated structured output, model fallback, prompt caching and spend limits.

### [Quotavore](https://github.com/Igor-G/quotavore) - *Contributor*

DECEMBER 2026 - PRESENT

- [Quotavore](https://github.com/Igor-G/quotavore) is an open-source, local-first tracker of Claude subscription and Claude Code usage. It shows how close you are to your plan limits and recommends changes that save tokens, each one previewed and reversible.
- Built the meter's handling of plan changes in Rust: when a plan changes mid-window (say Max to Ultra), the meter follows the new limits from the first response that shows them, and the status line, menu bar, reports and warnings update to match.

Earlier open-source work: core contributor to [h4bff](https://github.com/hfour/h4bff), H4's TypeScript web framework; contributor to [Envaridator](https://github.com/hfour/envaridator), environment variable validation for Node.js; co-maintainer of [valdr](https://github.com/netceteragroup/valdr), an AngularJS validation library.

## Projects

### [GlotBee](https://glotbee.com) - *Core contributor*

NOVEMBER 2026

- [GlotBee](https://glotbee.com) is an AI product for translating and proofreading documents, such as PDF, Word, Markdown and HTML, for translators and agencies. It is in pre-launch.
- Built the layout evaluation, a set of invented documents that measures how well a translation keeps the original layout, including right-to-left scripts such as Arabic.
- Built the sign-in terms flow: people accept the current Terms of use and confirm the Privacy notice at sign-in, every sign-in is recorded, and new versions go live from the admin portal without a code change.
- Added in-app notifications, with a bell in the top bar, and split the test suite into tiers so the quick run takes about a minute.

### Tint - *Creator*

DECEMBER 2026 - PRESENT

- Tint is a full management tool that offers an AI assistant for small interior design and architecture studios of up to five people. It is in private beta. Tap a project to start its timer, and Tint keeps the hours, shows where the week went, writes PDF reports and gives each project a few AI insights on request.
- Built with Next.js 16, React 19 and TypeScript, on Supabase Postgres with row-level security and invite-only Google sign-in.
- Claude, through the Anthropic API, writes the project insights. An eval suite checks them, and a per-task cost report tracks what the AI requests spend.

## Earlier Experience

### [VERO Leasing, Inc.](https://sayvero.com/), New York, NY, USA (Remote) - *Technical Team Lead, Senior Software Engineer*

APRIL 2021 - MAY 2022

- Tech lead on a fully remote team building core services of [VERO](https://sayvero.com/), a real estate management SaaS, including renter applications, the decision-making engine, deals and PDF exports.

### [H4, LTD](https://www.linkedin.com/company/hfour/), Skopje, North Macedonia (Hybrid) - *Tech Lead Manager, Team Lead Manager, Senior Software Engineer*

JUNE 2018 - APRIL 2021

- Tech Lead Manager (Dec 2020 - Apr 2021): helped form the Contract Workflows team and led its multi-tenant contract services on Node.js, NestJS and AWS.
- Team Lead Manager (Jan 2019 - Dec 2020): led the Collab team behind the document creation and collaboration tool, from quarterly planning and delivery to coaching the people on it.
- Senior Software Engineer (Jun 2018 - Jan 2019): worked on authentication services (2FA, audit logging) and developer tooling for a TypeScript platform used by large financial and legal firms.
- Helped H4 get ISO 27001 certified, co-leading the effort on the engineering side.

### [Netcetera](https://www.netcetera.com), Skopje, North Macedonia - *Technical Team Coordinator, Senior Software Engineer, Software Engineer*

OCTOBER 2013 - JUNE 2018

- Technical Team Coordinator (Jan 2016 - Jun 2018) on [Netcetera](https://www.netcetera.com/)'s Wüest Dimensions team: tech lead of its sister project, Order Manager, front-end lead, and owner of the company-wide Node/npm infrastructure.
- Software Engineer, then Senior (Oct 2013 - Jan 2016): built most of the platform's reusable AngularJS components on a Java and Spring stack and helped set up its CI/CD.

## Skills

- **AI:** LLM agents and tool calling (LangGraph, LangChain.js, MCP), evals, structured output, text-to-SQL, embeddings and pgvector, prompt-injection defense, multi-provider LLM routing, prompt caching and cost tracking, Claude Code
- **Engineering:** TypeScript, JavaScript, Node.js, React, Next.js, Express, NestJS, Java, Spring
- **Data and infrastructure:** Postgres, Supabase, Redis, BullMQ, AWS, Docker, Kubernetes, CI/CD

## Education

- **Master of Computer Science and Engineering** in the field of software engineering - Faculty of Computer Science and Engineering, Ss. Cyril and Methodius University, Skopje (2013 - 2018). Master's thesis: *Application of machine learning for intonation modeling for a text-to-speech synthesis system in Macedonian*.
- **Bachelor of Computer Science and Engineering** - Faculty of Electrical Engineering and Information Technologies, Ss. Cyril and Methodius University, Skopje (2009 - 2013).

## Publications

- [Robustness of Speech Recognition System of Isolated Speech in Macedonian](https://link.springer.com/chapter/10.1007/978-3-319-09879-1_20) - ICT Innovations 2014, Springer
- [The Influence the Training Set Size Has on the Performance of a Digit Speech Recognition System in Macedonian](https://link.springer.com/chapter/10.1007/978-3-319-09879-1_21) - ICT Innovations 2014, Springer
- [Automatic Music Classification into Genres](https://proceedings.ictinnovations.org/attachment/paper/124/automatic-music-classification-into-genres.pdf) - ICT Innovations 2012

## Courses and Trainings

- **SQL Performance Training for Developers** - Markus Winand (2016)
- **Core Spring 4.0 Training** - 42talents GmbH (2015), then Pivotal Certified Spring Professional

## Languages

English (full professional proficiency) · Macedonian (native) · Spanish (elementary)
