I build AI products and the back-end systems that keep them running. As co-founder and CTO at EditSpur, I took two products from architecture to launch. At Direct Line Supplies, I built software for purchasing, logistics and finance.

**When a system fails halfway through a job, how much work can we save?**

For a researcher, that might mean repeating a long search. For a dispatcher, it might mean waiting for accounting software to come back online before a delivery can leave. Here’s how I approached both problems.

## Selected work

### ResearchHand · AI research copilot

I built the Flutter app and deployed the Python back end for a research workspace that reached **100+ regular users in its first two months**.

Researchers could search PubMed, query uploaded documents and follow citations back to the source. I designed Mira, the assistant, to answer straightforward questions directly and delegate specialist work only when needed.

```mermaid
flowchart TD
    Q[Research question] --> M{Mira}
    M --> A[Direct answer]
    M --> S[Quick search]
    M --> D[Deep research]
    M --> P[Paper discovery]
    S --> E[Answer with sources]
    D --> E
    P --> R[Structured PubMed records]
    R --> W[Save to project]
```

<details>
<summary><strong>Engineering notes · Recovery, memory and citation integrity</strong></summary>

- **Recovery.** I saved completed steps in PostgreSQL so interrupted research jobs could resume from the last checkpoint. Celery, Redis and asyncio coordinated concurrent searches on a single EC2 micro instance.
- **Memory.** I combined recent messages with semantic search over earlier exchanges in the same thread. If pgvector was unavailable, Mira could still use the latest context.
- **Citation integrity.** I validated PubMed records with Pydantic and passed them straight to the app. This avoided a second model pass that could alter a citation or abstract.

</details>

### [Fika](https://www.usefika.com/) · AI content automation

I designed a **five-agent system** that turned market research into editorial plans, social posts and performance reports. Editors could inspect the research, compare drafts and decide what went live.

I designed the workflow around four questions that come up when several agents and external services share a job.

| Question | How I handled it |
| --- | --- |
| Is the research current? | Writing agents could proceed only after research finished for the current campaign run. |
| Is a post live? | I tracked editorial approval separately from the publishing provider’s confirmation. |
| Did a post get zero engagement? | I recorded failed analytics requests separately so missing data couldn’t count as zero. |
| Can another worker call the model? | I used Redis and Lua to enforce shared rate limits across Celery workers. |

### Direct Line Supplies · Enterprise software

As the team’s primary developer on a procurement platform, I built remote approvals that cut **management sign-off from days to minutes**. If an order changed, the system cancelled the pending request so managers reviewed the latest terms.

I also separated invoice printing from Sage 50 synchronisation. Dispatchers could print delivery paperwork during an accounting outage, while failed updates retried in the background. I checked record references before retries to reduce the risk of duplicate entries.

<details>
<summary><strong>More work · Dispatch, forecasting and reconciliation</strong></summary>

- Built a Vue.js dispatch board and a Python connector so planners could reassign stops and resequence deliveries across runs.
- Scheduled Temporal Fusion Transformer forecasts in Odoo and built replenishment reports that helped buyers compare projected shortages with incoming stock.
- Built an audit API that linked discrepancies between purchasing and accounting records to the original orders.

</details>

## Technologies I work with

| Area | Tools |
| --- | --- |
| Applied AI | OpenAI Agents SDK, Pydantic AI, LangChain, Claude, GPT Researcher, pgvector |
| Back-end engineering | Python, Django, Django REST Framework, C#, .NET, PostgreSQL |
| Distributed systems | Apache Kafka, Celery, Redis, asyncio, WebSockets |
| Web and mobile | TypeScript, React, Next.js, Vue.js, Dart, Flutter |
| Infrastructure and testing | AWS EC2, Google Cloud, Docker, pytest, Vitest, Logfire |

## Beyond the code

I taught **55+ learners** at Data Girl Technologies, helping beginners go from their first HTML pages to deploying full-stack applications.

If you’re working on agent reliability, retrieval quality or distributed job processing, [I’d love to compare notes](mailto:obiemmanuel2018@gmail.com).
