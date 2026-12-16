# Cover letter

**Goran Peshanski**\
Skopje, North Macedonia\
pesanski.goran@gmail.com\
[linkedin.com/in/goran-peshanski](https://www.linkedin.com/in/goran-peshanski/) · [github.com/gpeshans](https://github.com/gpeshans)

December 16, 2026

ClickHouse Hiring Team\
ClickHouse

**Application for Senior AI Product Engineer - ClickStack**

Dear ClickHouse Hiring Team,

I'm applying for the Senior AI Product Engineer role on ClickStack, which I found on your careers page. I believe I'm a strong candidate, because I've worked with agents for more than two years and run them in production at scale, including at Beep, where 2,000 to 4,000 agents trade at a time. Along the way I've dealt with challenges of very different kinds: wrong answers, cost, slow calls and stalled work.

An agent that investigates an incident at 2 AM and proposes a root cause has to be right about the data, cheap to run and verifiable. Generic copilots don't meet that bar. A copilot helps one person with one question, and the person does the work. Production agents run a loop against live systems, with the team's knowledge and permissions, and get checked against real failures. At Beep, we started with generic copilots because we were a small team and the product was in its early stages. They helped us through several phases of improvement to scale our production agent infrastructure. At ClickStack's scale, a copilot can't do this job. The agent has to be part of the observability platform, using ClickStack as its substrate.

At Beep I co-built the shared LLM layer, which records tokens and cost for each agent and tracks response time for every call. A replay eval on production prompts led to a model switch that cut the median trading call from 112 seconds to about 7, at about 85% less cost per call. When one hung model call froze every agent for 16 minutes, the scheduler rework added a 45-second deadline on each pass and per-agent locks.

For eval coverage, Spencer, my open-source expense tracker on Supabase, uses a golden set of 31 questions for regression detection after each change. Its LLM plans each report, and code checks that the SQL it writes returns the same results as SQL compiled from that plan. Tint uses an LLM-as-judge (Claude Sonnet 5.5) calibrated on ten answers I labelled by hand.

Beyond evals, I built context compaction for an agent's memory and the first version of Beep's Markdown skills, and I was part of the team that built Beep's MCP server. My backend work is in TypeScript and Python.

I haven't used ClickHouse or ClickStack yet. The closest work I have is the Redshift ETL pipeline I led at Jeeves, OpenTelemetry tracing at Beep, and SQL performance training. I've led engineering teams for more than eight years, and I want to build this hands-on. A first project I'd like to try is an incident-response skills library, tested against past incidents.

I'm based in Skopje, North Macedonia, and for almost six years I've worked fully remotely, mainly for companies in the US. I'm available to start immediately. I'd welcome a conversation about the agent layer. Thank you for your time.

Best regards,

Goran Peshanski
