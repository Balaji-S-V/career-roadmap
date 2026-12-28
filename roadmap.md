# Data engineer roadmap

Work from top to bottom. Tick each step, then answer its "Prove it" question from memory before moving on.

| Level | Target date | Topics | Study time |
| --- | --- | --- | --- |
| 0. Warm-up | 2027-01-03 | 3 | 4.2 h |
| 1. Core skills | 2027-01-24 | 19 | 20.8 h |
| 2. Project 1: lakehouse | 2027-02-14 | 20 | 20.4 h |
| 3. Project 2: RAG | 2027-03-14 | 12 | 15.4 h |
| 4. Project 3: agent | 2027-03-28 | 8 | 10 h |

## Level 0: Warm-up

Target: 2027-01-03

### Create repo data-engineer-journey

Git · 25 min

- [ ] Create the public repo, add a README with your goal and folders sql, python, notes (25 min)
- [ ] **Prove it:** Paste the repo link below and say what the README promises.

### Set up Databricks Free Edition

Databricks · 25 min

- [ ] Sign up with a personal email and run one notebook cell (25 min)
- [ ] **Prove it:** What did you run and what did it print?

### SQL baseline test

SQL · 200 min

- [ ] LeetCode 176, 178, 180 (50 min)
- [ ] LeetCode 184, 185, 550 (50 min)
- [ ] LeetCode 570, 1164 (50 min)
- [ ] LeetCode 1321, 262 (50 min)
- [ ] **Prove it:** Score each problem: solved, solved with hint, or could not. Which topic is weakest?

## Level 1: Core skills

Target: 2027-01-24

### Joins and subqueries

SQL · 75 min

- [ ] Revise inner, left, anti and semi joins with tiny tables (25 min)
- [ ] Solve 3 join problems (25 min)
- [ ] Rewrite one correlated subquery as a join (25 min)
- [ ] **Prove it:** Why can a LEFT JOIN with a filter in WHERE act like an INNER JOIN? Show the fix.

### Window functions

SQL · 125 min

- [ ] ROW_NUMBER, RANK, DENSE_RANK on ties (25 min)
- [ ] LAG, LEAD and running totals (25 min)
- [ ] ROWS vs RANGE frames (25 min)
- [ ] Solve 4 window problems (50 min)
- [ ] **Prove it:** Write a 7-day rolling average per customer and explain the frame.

### CTEs and recursive queries

SQL · 50 min

- [ ] Break one long query into CTEs (25 min)
- [ ] Write a recursive CTE over an employee tree (25 min)
- [ ] **Prove it:** What are the two parts of a recursive CTE, and what stops it?

### Gaps, islands and dedup

SQL · 75 min

- [ ] Learn the row-number difference trick (25 min)
- [ ] Find login streaks (25 min)
- [ ] Keep the latest record per key (25 min)
- [ ] **Prove it:** Explain why date minus row number is constant inside a streak.

### Indexes, transactions, query plans

SQL · 75 min

- [ ] B-tree indexes and when they are skipped (25 min)
- [ ] ACID and isolation levels (25 min)
- [ ] Read two EXPLAIN plans (25 min)
- [ ] **Prove it:** Give two cases where an index exists but is not used.

### Python data structures

Python · 75 min

- [ ] List, dict, set costs (25 min)
- [ ] heapq, deque, Counter, defaultdict (25 min)
- [ ] Solve 3 easy problems (25 min)
- [ ] **Prove it:** When would you pick a heap over sorting? Give the time costs.

### Algorithm basics

Python · 100 min

- [ ] Hashing: two sum, anagrams (25 min)
- [ ] Two pointers and sliding window (25 min)
- [ ] Solve 4 easy or medium problems (50 min)
- [ ] **Prove it:** Explain sliding window on longest substring without repeats.

### Pythonic code

Python · 75 min

- [ ] Generators and memory (25 min)
- [ ] Decorators: write a retry (25 min)
- [ ] Classes and custom exceptions (25 min)
- [ ] **Prove it:** Write a retry decorator from memory and explain each line.

### Spark architecture

Spark · 50 min

- [ ] Driver, executors, jobs, stages, tasks (25 min)
- [ ] Lazy evaluation, narrow vs wide (25 min)
- [ ] **Prove it:** Trace what happens from df.groupBy().count().show() to the result.

### Shuffle, partitioning, skew

Spark · 75 min

- [ ] What a shuffle writes and reads (25 min)
- [ ] repartition vs coalesce (25 min)
- [ ] Create skew on purpose and fix it with salting (25 min)
- [ ] **Prove it:** How do you detect skew, and what are two ways to fix it?

### Join strategies and AQE

Spark · 50 min

- [ ] Broadcast, sort-merge, shuffle hash (25 min)
- [ ] What AQE changes at runtime (25 min)
- [ ] **Prove it:** When is a broadcast join a bad idea? What does AQE do for skew?

### Reading query plans and tuning

Spark · 75 min

- [ ] Read a query profile or Spark UI (25 min)
- [ ] Find the slowest step of a job (25 min)
- [ ] Tune it and note before and after (25 min)
- [ ] **Prove it:** Describe one job you tuned: symptom, cause, change, result.

### Delta: MERGE and layout

Databricks · 75 min

- [ ] MERGE with insert, update, delete (25 min)
- [ ] Small files and OPTIMIZE (25 min)
- [ ] Liquid clustering vs partitioning (25 min)
- [ ] **Prove it:** Why can a MERGE be slow, and what would you check first?

### Delta: time travel and CDF

Databricks · 50 min

- [ ] Transaction log and versions (25 min)
- [ ] Change data feed on a small table (25 min)
- [ ] **Prove it:** How does VACUUM affect time travel?

### Unity Catalog

Governance · 50 min

- [ ] Catalog, schema, table and grants (25 min)
- [ ] Lineage and system tables (25 min)
- [ ] **Prove it:** How would you give a team read access to one schema only?

### Linux and networking

Foundations · 50 min

- [ ] grep, awk, pipes, permissions (25 min)
- [ ] DNS, ports, HTTP (25 min)
- [ ] **Prove it:** A job cannot reach a database. List your checks in order.

### Distributed systems and CAP

Foundations · 25 min

- [ ] Replication, partitioning, CAP (25 min)
- [ ] **Prove it:** Explain CAP with one real system.

### Git branching and pull requests

Git · 25 min

- [ ] Branch, rebase, conflict, pull request in your repo (25 min)
- [ ] **Prove it:** Merge vs rebase: when do you use each? Link your pull request.

### Three STAR stories

Interview · 75 min

- [ ] Story 1: a performance fix (25 min)
- [ ] Story 2: a production incident (25 min)
- [ ] Story 3: the migration (25 min)
- [ ] **Prove it:** Write one story in under 120 words with a true number. No client secrets.

## Level 2: Project 1: lakehouse

Target: 2027-02-14

### Normalization, OLTP vs OLAP

Data modelling · 50 min

- [ ] 1NF to 3NF on one messy table (25 min)
- [ ] Row vs column storage (25 min)
- [ ] **Prove it:** Why are analytics tables often denormalized?

### Star schema, facts, dimensions

Data modelling · 75 min

- [ ] Grain, facts, dimensions (25 min)
- [ ] Model a food delivery app (25 min)
- [ ] Model your project data (25 min)
- [ ] **Prove it:** State the grain of your fact table and why it matters.

### Slowly changing dimensions

Data modelling · 50 min

- [ ] Types 1, 2, 3 (25 min)
- [ ] Build Type 2 with MERGE (25 min)
- [ ] **Prove it:** Which columns does Type 2 need, and how do you join a fact to the right version?

### Warehouse, lake, lakehouse, medallion

Architecture · 25 min

- [ ] Compare the three, then define bronze, silver, gold (25 min)
- [ ] **Prove it:** What belongs in silver but not in bronze? Give an example.

### Batch vs streaming

Ingestion · 25 min

- [ ] Latency, cost, late data (25 min)
- [ ] **Prove it:** Give one case where streaming is the wrong choice.

### Kafka fundamentals

Streaming · 100 min

- [ ] Topics, partitions, offsets (25 min)
- [ ] Consumer groups and rebalancing (25 min)
- [ ] Run Kafka in Docker and send events (50 min)
- [ ] **Prove it:** What happens with 3 partitions and 4 consumers in one group?

### Structured Streaming, watermarks

Streaming · 75 min

- [ ] Triggers and checkpoints (25 min)
- [ ] Watermarks and late data (25 min)
- [ ] Run one streaming aggregation (25 min)
- [ ] **Prove it:** What does a watermark let Spark drop, and why?

### Auto Loader and declarative pipelines

Databricks · 50 min

- [ ] Ingest files with Auto Loader (25 min)
- [ ] Build a small declarative pipeline (25 min)
- [ ] **Prove it:** How does Auto Loader avoid reading a file twice?

### Orchestration: retries, backfills

Orchestration · 50 min

- [ ] DAGs, retries, dependencies (25 min)
- [ ] Backfill 3 days safely (25 min)
- [ ] **Prove it:** What makes a task safe to retry?

### Data quality and idempotency

Data quality · 50 min

- [ ] Null, unique, range, freshness checks (25 min)
- [ ] Make one load idempotent (25 min)
- [ ] **Prove it:** How do you prove a rerun creates no duplicates?

### Testing with pytest

Testing · 50 min

- [ ] Unit test a transform (25 min)
- [ ] Fixtures and one integration test (25 min)
- [ ] **Prove it:** What would you unit test, and what needs an integration test?

### Docker

DevOps · 50 min

- [ ] Images, layers, containers (25 min)
- [ ] Write a Dockerfile for a Python job (25 min)
- [ ] **Prove it:** Why does the order of lines in a Dockerfile matter?

### CI/CD with GitHub Actions

DevOps · 50 min

- [ ] Run tests on every push (25 min)
- [ ] Add linting and a badge (25 min)
- [ ] **Prove it:** What should block a merge in a data repo?

### AWS: S3, IAM, Glue, Lambda

Cloud · 50 min

- [ ] S3 and IAM roles (25 min)
- [ ] Glue vs Lambda vs Databricks (25 min)
- [ ] **Prove it:** Which would you use for a tiny file every minute, and why?

### Terraform basics

DevOps · 25 min

- [ ] Provider, resource, state, plan, apply (25 min)
- [ ] **Prove it:** What is Terraform state and why protect it?

### dbt basics

Transformation · 25 min

- [ ] Models, refs, tests (25 min)
- [ ] **Prove it:** What does ref() give you over a table name?

### NoSQL types

Databases · 25 min

- [ ] Document, column, key-value, graph (25 min)
- [ ] **Prove it:** Match each type to one use case.

### Monitoring and alerting

Operations · 25 min

- [ ] Logs, metrics, freshness alerts (25 min)
- [ ] **Prove it:** Which 3 alerts would you put on your pipeline?

### Encryption, masking, GDPR

Governance · 25 min

- [ ] At rest, in transit, masking, deletion requests (25 min)
- [ ] **Prove it:** How do you delete one person's data from Delta fully?

### PROJECT 1: lakehouse pipeline

Steps and status: [project-1-lakehouse.md](projects/project-1-lakehouse.md)

## Level 3: Project 2: RAG

Target: 2027-03-14

### LLM basics

GenAI · 50 min

- [ ] Tokens and context (25 min)
- [ ] Temperature and why models make things up (25 min)
- [ ] **Prove it:** Why does an LLM give a confident wrong answer?

### Prompting and structured output

GenAI · 50 min

- [ ] Instructions, examples, format (25 min)
- [ ] Get valid JSON 10 times out of 10 (25 min)
- [ ] **Prove it:** How do you handle output that fails your schema?

### Calling an LLM from Python

GenAI · 50 min

- [ ] Make one call on a free tier (25 min)
- [ ] Add retries, timeouts, token logging (25 min)
- [ ] **Prove it:** How do you keep the key out of GitHub?

### Embeddings and similarity

GenAI · 50 min

- [ ] Embed 20 sentences and compare (25 min)
- [ ] Cosine similarity by hand (25 min)
- [ ] **Prove it:** When does similarity search return the wrong text?

### Parsing and chunking

RAG · 50 min

- [ ] Parse one drug label (25 min)
- [ ] Fixed vs section-based chunks (25 min)
- [ ] **Prove it:** What goes wrong when chunks are too big, and too small?

### Vector index on Databricks

RAG · 50 min

- [ ] Create the endpoint and index (25 min)
- [ ] Query with a metadata filter (25 min)
- [ ] **Prove it:** How does the index stay in sync with the Delta table?

### Hybrid search and reranking

RAG · 50 min

- [ ] Keyword plus vector (25 min)
- [ ] Add a reranker or compare results (25 min)
- [ ] **Prove it:** Give a query where keyword search beats vectors.

### Grounded answers, citations

RAG · 50 min

- [ ] Answer only from sources (25 min)
- [ ] Refuse when nothing matches (25 min)
- [ ] **Prove it:** How do you test that it refuses properly?

### RAG evaluation with MLflow

LLMOps · 100 min

- [ ] Write 25 test questions (50 min)
- [ ] Score retrieval (25 min)
- [ ] Score answers (25 min)
- [ ] **Prove it:** Retrieval vs answer quality: which failed in your worst case?

### Cost and latency

LLMOps · 25 min

- [ ] Measure tokens and time per question (25 min)
- [ ] **Prove it:** Name 3 ways to halve the cost and what each risks.

### Serving an app

Serving · 50 min

- [ ] Put a Streamlit page on your RAG (50 min)
- [ ] **Prove it:** What happens when two people ask at once?

### PROJECT 2: RAG on public drug labels

Steps and status: [project-2-rag.md](projects/project-2-rag.md)

## Level 4: Project 3: agent

Target: 2027-03-28

### Tool calling

Agents · 50 min

- [ ] Define one function as a tool (25 min)
- [ ] Handle bad arguments (25 min)
- [ ] **Prove it:** Who runs the tool, the model or your code? Explain the loop.

### Agent loops and state

Agents · 50 min

- [ ] Build a plain loop with a step limit (25 min)
- [ ] Keep state between steps (25 min)
- [ ] **Prove it:** How does your agent know when to stop?

### MCP basics

Agents · 25 min

- [ ] Servers, clients, tools (25 min)
- [ ] **Prove it:** What problem does MCP solve?

### Guardrails, prompt injection

LLMOps · 50 min

- [ ] Attack your own agent (25 min)
- [ ] Limit tools and validate output (25 min)
- [ ] **Prove it:** A log file says "ignore your instructions". What happens in your agent?

### Tracing agents

LLMOps · 25 min

- [ ] Trace one run in MLflow (25 min)
- [ ] **Prove it:** What did the trace show that logs did not?

### System design: pipelines

System design · 100 min

- [ ] Design batch sales reporting (50 min)
- [ ] Design a clickstream pipeline (50 min)
- [ ] **Prove it:** Walk through one design: needs, flow, storage, failure, cost.

### System design: RAG

System design · 50 min

- [ ] Design RAG for 1 million documents (50 min)
- [ ] **Prove it:** How do you handle updates, access rights and evaluation?

### PROJECT 3: failure triage agent

Steps and status: [project-3-agent.md](projects/project-3-agent.md)
