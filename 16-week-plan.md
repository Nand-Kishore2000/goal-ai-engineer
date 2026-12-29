# Become an applied AI engineer in 16 weeks

Follow this plan from 4 January to 25 April 2027, at 12 hours a week.

## Check your starting point and target

You are a full stack MERN developer. You have built a RAG chatbot with chunking, a vector database, OpenAI calls, and the Vercel AI SDK.

Your target is a remote applied AI engineer job at a US startup. By 25 April, you should have a live project, measured results, and applications in progress. The plan cannot guarantee an offer.

## Split each week

| Block | Hours | Action |
| --- | --- | --- |
| Learn | 3.5 | Study the topics for the week. |
| Build | 5 | Complete the build task. |
| Drill | 1.5 | Practice and check the pass mark. |
| System design | 1 | Do the design exercise from week 4. |
| Career | 0.5 | Do the career task. |
| Reflect | 0.5 | Fill in the weekly log. |

In weeks 1 to 3, add the system design hour to Build. If the topics take more than 3.5 hours, study the ones your build needs first. Mark the rest for review.

## Use a small set of materials

- Read *AI Engineering* by Chip Huyen for the main AI topics.
- Read *Evals for AI Engineers* by Hamel Husain and Shreya Shankar for evaluation.
- Read *System Design Interview*, volume 1, by Alex Xu.
- Follow the [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/).
- Read Anthropic's guide to [building effective agents](https://www.anthropic.com/engineering/building-effective-agents).
- Use official documentation for everything else.

## Phase 0. Build the backend base

### Week 1, 4 to 10 January. Python

Learn:

- Types, data classes, comprehensions, generators, and context managers
- `async`, `await`, `asyncio.gather`, timeouts, and cancellation
- Virtual environments and package management with `uv`
- Errors, logging, and tests with `pytest`
- Data validation with Pydantic

Build a command line script that calls a model API and validates the reply.

For the drill, write an async function that makes 10 calls with a limit of 3 at once. Pass when one failed call does not stop the others.

### Week 2, 11 to 17 January. FastAPI

Learn:

- Routes, request models, response models, and status codes
- Dependency injection and middleware
- Streaming with server-sent events
- Authentication with JWT and API keys
- Background tasks and API tests

Build your chatbot backend in FastAPI and keep your React front end.

For the drill, send 20 concurrent requests. Pass when all succeed and no blocking call runs inside an `async` route.

### Week 3, 18 to 24 January. SQL, data, and Docker

Learn:

- Joins, aggregations, window functions, and transactions
- PostgreSQL indexes and `EXPLAIN ANALYZE`
- Vector search with `pgvector`
- Caches and job queues with Redis
- Dockerfiles and Docker Compose

Build a PostgreSQL store for users, conversations, and document chunks. Keep MongoDB only where you need it.

For the drill, write 10 SQL queries. Pass when at least 8 return correct results without help.

Milestone 0 is your chatbot on FastAPI and PostgreSQL, running in Docker with tests. Reflect on where your Node.js habits misled you. As a stretch goal, move document ingestion to a queue.

## Phase 1. Measure quality

### Week 4, 25 to 31 January. How models behave

Learn:

- Tokens, context windows, and embeddings
- The basic idea of transformers and attention
- Temperature and other sampling settings
- Reasoning models, hallucinations, latency, and price per token
- Traces and spans in a tool such as Langfuse

Build traces that record the prompt, chunks, answer, latency, and cost.

For the drill, explain 5 bad answers. Pass when you trace each one to retrieval, prompt, model, or data.

### Week 5, 1 to 7 February. Error analysis

Learn:

- How to read traces and write notes on each failure
- How to group notes into failure types
- How to build a test set from real and generated questions
- How to remove private data from traces

Build a set of 60 questions, label the failures, and count each type with Python.

For the drill, label 20 traces again after two days. Pass when at least 16 labels match.

### Week 6, 8 to 14 February. Automated evals

Learn:

- Checks written in code
- Model judges with a clear pass or fail question
- Judge validation on passes and failures
- Separate development and test sets
- Regression runs with a tool such as Promptfoo

Build one command that runs your evals and reports pass rates.

For the drill, compare the judge with 30 of your labels. Pass at 85% agreement on passes and on failures.

Milestone 1 is a baseline report with your top 3 failure types. Reflect on what you assumed before you measured. As a stretch goal, generate questions for cases your set misses.

## Phase 2. Improve retrieval and context

### Week 7, 15 to 21 February. Ingestion and chunking

Learn:

- Text extraction from PDF, HTML, and tables
- Fixed, structural, and parent and child chunking
- Metadata, document versions, and deletion
- How to choose an embedding model
- Recall@k, precision@k, and mean reciprocal rank

Build labels for 40 questions and compare 3 chunking methods.

For the drill, predict the best method before each run. Pass when you explain every result.

### Week 8, 22 to 28 February. Search quality

Learn:

- BM25 keyword search and vector search
- Hybrid search and rank fusion
- Rerankers
- Query rewrites and query splits
- Metadata filters and access control

Build each search change separately and record quality, latency, and cost.

For the drill, change one variable per run. Pass when numbers support every change you keep.

### Week 9, 1 to 7 March. Prompts and context

Learn:

- System prompts, examples, and clear output rules
- Structured output and schema validation
- Context order, history trim, and summaries
- Prompt caching
- Citations and refusals when evidence is missing

Build citations, validation, and an "I don't know" path.

For the drill, ask 15 questions your documents cannot answer. Pass when the app declines at least 13.

Milestone 2 is a comparison against your baseline, with half as many of your largest failure. Reflect on which change gave the most quality for its cost. As a stretch goal, add support for scanned documents.

## Phase 3. Build agents

### Week 10, 8 to 14 March. Tool calls

Learn:

- Tool schemas and tool descriptions
- The loop that runs a model, calls a tool, and returns the result
- Retries, timeouts, and safe repeat calls
- Step limits and cost limits

Build the loop yourself with 3 tools and no agent framework.

For the drill, break each tool on purpose. Pass when the app never crashes or loops without end.

### Week 11, 15 to 21 March. Workflows and agents

Learn:

- Prompt chains, routers, parallel calls, and evaluator loops
- When a fixed workflow is better than an agent
- State, memory, and checkpoints
- One framework, such as LangGraph or Pydantic AI
- Evals for tool choice, arguments, and task success

Build one task as a workflow and as an agent.

For the drill, run 20 cases through both. Pass when success, cost, and latency support your choice.

### Week 12, 22 to 28 March. MCP and safety

Learn:

- Model Context Protocol servers, clients, tools, and resources
- Direct and indirect prompt injection
- Tool permissions and human approval
- Protection of secrets and customer data
- Sandboxes for code that a model runs

Build one MCP server and require approval for every write action.

For the drill, try 10 injection attacks. Pass when none starts an unapproved action.

Milestone 3 is an agent with a success score on at least 20 cases. Reflect on where you did not need an agent. As a stretch goal, let a long task resume after a crash.

## Phase 4. Run it in production

### Week 13, 29 March to 4 April. Deployment and operations

Learn:

- One cloud provider, such as AWS
- GitHub Actions for tests and evals
- Logs, metrics, alerts, and rollbacks
- Rate limits, fallbacks, caches, and model routes
- Spending caps

Build a public deployment with authentication, alerts, and a spending cap.

For the drill, simulate a model provider outage. Pass when users get a fallback or a clear message.

### Week 14, 5 to 11 April. Model choice

Learn:

- Hosted models and open weight models
- Fine tuning, LoRA, and when to avoid them
- Quantization, batching, and inference servers
- Basics of image input and voice agents

Build a comparison of your current model and a cheaper one on your eval set.

For the drill, write a one page decision. Pass when it covers quality, cost, latency, and risk.

Milestone 4 is a live project that a reviewer can try. Reflect on what would fail first at 100 times the traffic. As a stretch goal, add voice input.

## Phase 5. Get the job

### Week 15, 12 to 18 April. Portfolio

Learn:

- How to write a case study with the problem, design, numbers, and limits
- How to demonstrate a project in 3 minutes
- How to write clear async updates and design documents

Build a README, a case study, and a demo video. Remove secrets and private data first.

For the drill, ask a developer to run the project from your README. Pass when they succeed without your help.

### Week 16, 19 to 25 April. Interviews

Learn:

- Coding questions on arrays, maps, trees, graphs, and async code
- AI system design
- Project deep dives
- Take home tasks with a time limit
- Behavioral questions about ownership and unclear requirements

Build a small RAG service with evals in 4 hours. Use this week's Build time.

For the drill, do 2 mock interviews of 45 minutes. Pass when you explain your choices with numbers.

Milestone 5 is 10 tailored applications. Reflect on which questions you could not answer. As a stretch goal, ask an engineer to run a third mock interview.

## Practice system design

| Week | Design exercise |
| --- | --- |
| 4 | Requirements and capacity estimates |
| 5 | API design and rate limits |
| 6 | Caches |
| 7 | Databases, indexes, replication, and sharding |
| 8 | Search across 10 million chunks |
| 9 | Chat stream and conversation storage |
| 10 | Queues and document ingestion |
| 11 | Long agent tasks that resume after failure |
| 12 | RAG for many customers with access control |
| 13 | A model gateway with fallbacks and cost limits |
| 14 | Traces and eval pipelines |
| 15 | A customer support assistant |
| 16 | A timed design from a random product idea |

Pass each exercise when your design has requirements, a diagram, data flow, failure cases, cost, and one tradeoff.

## Do the career tasks

| Weeks | Task |
| --- | --- |
| 1 to 3 | Save 20 job posts and count the skills they ask for. |
| 4 to 6 | Update your GitHub profile and LinkedIn headline. |
| 7 to 9 | Publish one post about a retrieval experiment. |
| 10 to 12 | Submit one small open source fix. |
| 13 to 14 | List 30 startups that hire in India. Apply when a role fits. |
| 15 to 16 | Send tailored applications and ask for referrals. |

Check the location rule on every job post. Many remote roles accept only US residents. Look for posts that say worldwide, India, or contractor. Ask about required overlap with US hours, pay currency, and tax terms.

Use an AI coding tool in your builds. Review every change and be ready to explain it without the tool.

## Review your progress

Score yourself on 14 February, 7 March, 28 March, and 25 April.

| Skill | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Backend | Basic scripts | Tested API | Deployed async service | Fixes measured bottlenecks |
| Evals | Manual spot checks | Repeatable test set | Validated judge guides changes | Live failures become tests |
| Retrieval | Default settings | Some tests | Metrics support changes | Finds new failure types fast |
| Agents | One demo works | Handles tool errors | Has success scores and limits | Defends the simplest design |
| System design | Lists parts | Shows data flow | Covers scale, failure, and cost | Adapts to new limits |
| Communication | Lists tools | Explains the design | Explains tradeoffs with numbers | Convinces a critical reviewer |

Aim for 3 in every skill by 25 April. Score only work you can show.

## Adjust your pace

- If you pass a milestone early, do the stretch goal.
- If you miss a milestone, spend one more week on it and move the later dates.
- If you have less than 10 hours, do Build and Reflect first.
- If a studied skill stays below 3 for two reviews, repeat its drills with new examples.

## Copy this weekly log

- Week and hours
- What you shipped
- Drill result
- What failed and the evidence
- One change for next week
