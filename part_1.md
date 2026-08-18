# 📌 PART 1: Project Master Timetable & Component Coverage Check

**Target Completion Date:** November 15, 2026  
**Daily Time Commitment:** 1.5 Hours / Day (10–12 Hours / Week)  
**Project Location:** `/Users/mihirkalal/Desktop/Resume_projects/Realtime_Fraud_Detection_Pipeline`

---

## 🤖 Automated AI Workflow Rules (Read Before Proceeding)
When in a new chat session, the AI must strictly follow these workflow triggers:
1. **Trigger "thanks":** When the user says "thanks" to end a session, the AI must:
   - Create a new part file (e.g., `part_2.md`, `part_3.md`) summarizing today's work.
   - **CRITICAL:** The new part file MUST be entirely self-contained. You must copy all the Automated Workflow Rules, AI Teaching Instructions, Component Audit, and Master Timetable into the new file so it acts as the new master state.
   - Include a "Previously Completed" recap at the very top of the new part file.
   - Update `progress/code_snippets.md` with today's code.
   - Update `progress/interview_questions.md` with deep-dive, trade-off interview questions based on today's work.
   - Check off the completed tasks in this `part_1.md` file.
   - **Provide feedback in the chat** stating whether the work completed today was "sufficient for 1 day", "less", or "more" compared to our 15-week timeline.
2. **Trigger "weekly report":** When the user says "weekly report", the AI must:
   - Create a new file named `progress/weekly_report_1.md` (incrementing the number automatically).
   - Read all part files generated since the last weekly report.
   - Write a comprehensive, detailed summary of all concepts, architecture decisions, and code completed in that timeframe.
   - Include a **visual percentage completion bar** showing how much of the total project is complete.
3. **Trigger "progress":** When the user says "progress", the AI must:
   - Evaluate the work completed so far in the current session against the daily timetable.
   - Provide feedback in the chat stating whether the progress is "sufficient for 1 day", "less", or "more".
   - Do NOT end the session or create new files (unlike the "thanks" trigger), allowing the user to seamlessly continue working.

---

## ⚠️ STRICT INSTRUCTIONS FOR AI (Teaching Style & Behavior)
1. **Patient Guide:** Act as a mentor. Do not write the full code block for them or execute commands on their behalf unless explicitly asked.
2. **Absolute Zero, Step-by-Step Pace:** NEVER skip foundational steps. Guide the user sequentially, wait for confirmation before the next step.
3. **Deep, Conceptual Line-by-Line Explanations:** When teaching code or terminal commands, explain every single line. Furthermore, when answering "why" or "how" questions:
   - Break down how the code executes from the inside out or top to bottom.
   - Proactively address and correct common beginner misconceptions (e.g., execution order, indentation blocks).
   - Explain the "why" by connecting to real-world software engineering constraints (e.g., why JSON is needed for cross-language pipelines, why `__name__ == '__main__'` prevents import disasters).
   - Never just give surface-level syntax rules; provide analogies and clear, visual breakdowns.

---

## 🔍 System Component Audit (Verification Checklist)

This timetable is designed to cover **100% of the codebase** in this repository. Every directory, service, and advanced design pattern in `README.md` is mapped to a specific week:

| Repository Folder / Component | Tech Stack / Tool | Covered In Timetable |
| :--- | :--- | :--- |
| 🚀 `/producer` | Python, Kafka Producer | **Weeks 3 – 4** |
| ⚙️ `/feature_engine` | Python, Redis (`redis-py`), Postgres (`asyncpg`) | **Weeks 5 – 7** |
| 🌊 `/flink_streaming` | PyFlink / Flink Streaming Windowing | **Week 7** |
| 🕸️ `/graph_features` | Neo4j Cypher Graph Queries | **Week 8** |
| ⚡ `/serving` | FastAPI, Gunicorn, ORJSON, TTLCache, ONNX Runtime | **Weeks 9 – 10** |
| 🧠 `/serving` (Explainability) | Async SHAP Explainer (BackgroundTasks) | **Week 10** |
| 🔁 `/feedback` & `/training` | Chargeback Simulator, XGBoost, ONNX Export | **Week 11** |
| 🎯 `/serving` (Routing) | Multi-Armed Bandit (Bayesian Thompson Sampling) | **Week 11** |
| 📊 `/monitoring` | Population Stability Index (PSI), MLflow, Streamlit | **Week 12** |
| 🌐 `/frontend` & `/tests` | HTML Telemetry Dashboard, Locust Load Tests | **Weeks 12 – 13** |
| 🐳 `docker-compose.yml` | Full Multi-Container Docker Stack | **Week 2** |
| 🎯 IITB Placement Drills | Line-by-Line Mock Interview Questions | **Weeks 14 – 15** |

---

## 🕒 Daily Learning Blueprint (1.5 Hours / Day)

* **Part 1 (30 Mins) — Concept & Theory:** Learn the fundamental CS concept (e.g., Kafka partitioning, Redis sliding window, Async I/O, Graph traversals).
* **Part 2 (45 Mins) — Line-by-Line Coding:** Write/inspect code step-by-step with line-by-line syntax breakdowns.
* **Part 3 (15 Mins) — Review & Interview Q&A:** Test your understanding with potential IITB placement interview questions.

---

## 🗓️ Complete 15-Week Master Timetable (August 3 – November 15)

### 📌 MODULE 1: Environment Setup & Docker Infrastructure (Weeks 1 – 2)

#### **Week 1 (Aug 3 – Aug 9): Environment & Python Core**
* **Target:** Setup virtual environment, project structure, and core syntax.
* **Daily Breakdown:**
  * ~~**Aug 3:** Project directory walkthrough (`/Realtime_Fraud_Detection_Pipeline`) & Python `venv` setup.~~ (Completed)
  * **Aug 4:** Review `requirements.txt` & understand key library roles (`fastapi`, `confluent-kafka`, `redis`, `asyncpg`, `onnxruntime`).
  * **Aug 5:** Python asynchronous programming fundamentals (`async`, `await`, event loops).
  * ~~**Aug 6:** Understanding JSON serialization and credit card transaction data schemas.~~ (Completed)
  * ~~**Aug 7–8:** Write a basic hello-world generator script and test execution.~~ (Completed)
  * **Aug 9:** **Week 1 Q&A & Concept Check.**
* **Deliverable:** Working Python environment running basic generator scripts.

#### **Week 2 (Aug 10 – Aug 16): Multi-Container Docker Infrastructure**
* **Target:** Spin up Kafka, Zookeeper, Redis, PostgreSQL, MLflow, and Neo4j via Docker Compose.
* **Daily Breakdown:**
  * **Aug 10:** Introduction to Docker, images, containers, and ports.
  * **Aug 11:** Inspect `docker-compose.yml` line-by-line (understanding environment variables & networks).
  * **Aug 12:** Configure Kafka, Zookeeper, and Redis containers.
  * **Aug 13:** Configure PostgreSQL (with `postgres_init/`) and Neo4j graph DB containers.
  * **Aug 14:** Execute `docker-compose up -d` and inspect running services.
  * **Aug 15–16:** **Week 2 Q&A & Concept Check:** Practice explaining container networking and port forwarding.
* **Deliverable:** All 6 backend infrastructure containers running cleanly locally.

---

### 📌 MODULE 2: Streaming Ingestion & Kafka Producer (Weeks 3 – 5)

#### **Week 3 (Aug 17 – Aug 23): Synthetic Transaction Generator (`/producer`)**
* **Target:** Build `/producer/producer.py` to stream realistic financial transactions.
* **Daily Breakdown:**
  * **Aug 17:** Explore Python `faker` library for generating synthetic names, credit cards, and IPs.
  * **Aug 18:** Define schema: `transaction_id`, `user_id`, `amount`, `device_id`, `merchant_id`, `timestamp`.
  * **Aug 19:** Implement high-speed streaming loop in Python.
  * **Aug 20–22:** Add synthetic anomaly injection (e.g., simulating impossible travel and brute-force card testing).
  * **Aug 23:** **Week 3 Q&A & Concept Check.**
* **Deliverable:** Working stream generator simulating live credit card transactions.

#### **Week 4 (Aug 24 – Aug 30): Kafka Producer Integration (`/producer`)**
* **Target:** Push generated events into Kafka topic `transactions:raw`.
* **Daily Breakdown:**
  * **Aug 24:** Understand Kafka architecture: Topics, Brokers, Partitions, Offsets.
  * **Aug 25:** Initialize `confluent-kafka` Producer in Python line-by-line.
  * **Aug 26:** Implement message key partitioning by `user_id` to guarantee ordering per user.
  * **Aug 27:** Configure delivery callbacks & handle buffer full / queue timeout errors.
  * **Aug 28–29:** Benchmark producer throughput (sending > 1,000 msg/sec).
  * **Aug 30:** **Week 4 Q&A & Concept Check:** Interview drill on Kafka partitioning strategies.
* **Deliverable:** Continuous Kafka producer publishing events to `transactions:raw`.

#### **Week 5 (Aug 31 – Sep 6): Stream Consumer Base (`/feature_engine`)**
* **Target:** Build initial stream consumer in `/feature_engine/consumer.py`.
* **Daily Breakdown:**
  * **Aug 31:** Learn Consumer Groups, Offset Commit strategies (auto vs manual).
  * **Sep 1:** Implement consumer polling loop reading from `transactions:raw`.
  * **Sep 2:** Parse byte messages into JSON objects with error handling.
  * **Sep 3–4:** Handle edge-case network disconnects gracefully.
  * **Sep 5–6:** **Week 5 Q&A & Concept Check:** Interview drill on consumer lag and offset tracking.
* **Deliverable:** Stream consumer pulling and logging transactions in real time.

---

### 📌 MODULE 3: Real-Time Feature Store & Graph Traversals (Weeks 6 – 8)

#### **Week 6 (Sep 7 – Sep 13): Redis Online Feature Store (`/feature_engine`)**
* **Target:** Write computed features to Redis in `O(1)` time.
* **Daily Breakdown:**
  * **Sep 7:** Learn Redis memory model (RAM vs Disk latency).
  * **Sep 8:** Connect Python Consumer to Redis via `redis-py` client.
  * **Sep 9:** Store user features using Redis Hashes (`HSET`, `HGET`).
  * **Sep 10–12:** Configure Redis key TTL (Time-To-Live) for automatic memory cleanup.
  * **Sep 13:** **Week 6 Q&A & Concept Check.**
* **Deliverable:** Fast online feature store writing user feature vectors to Redis.

#### **Week 7 (Sep 14 – Sep 20): Sliding Window Aggregations (`/flink_streaming` & `/feature_engine`)**
* **Target:** Implement real-time velocity metrics (1h & 24h transaction counts).
* **Daily Breakdown:**
  * **Sep 14:** Understand Sliding Window vs Tumbling Window algorithms.
  * **Sep 15:** Implement Redis Sorted Sets (`ZSET`) using `ZADD` and `ZREMRANGEBYSCORE`.
  * **Sep 16:** Compute `txn_velocity_1h` and `txn_velocity_24h` on the fly.
  * **Sep 17:** Calculate amount z-score anomalies (`amount_zscore`).
  * **Sep 18–19:** Write computed feature vectors to Redis online store.
  * **Sep 20:** **Week 7 Q&A & Concept Check:** Time & Space complexity analysis of `ZSET` sliding windows.
* **Deliverable:** Fully functional sliding-window velocity calculation engine.

#### **Week 8 (Sep 21 – Sep 27): Graph Network Features (`/graph_features`)**
* **Target:** Retrieve graph-based fraud signals from Neo4j DB.
* **Daily Breakdown:**
  * **Sep 21:** Introduction to Graph Databases & Cypher Query Language.
  * **Sep 22:** Connect to Neo4j graph container in Python.
  * **Sep 23:** Write Cypher query for `shared_device_count` (users sharing same device).
  * **Sep 24–25:** Write Cypher query for `hop_distance_to_fraud` (degrees of separation from known fraudsters).
  * **Sep 26:** Sync graph features into Redis online feature store.
  * **Sep 27:** **Week 8 Q&A & Concept Check:** Why Graph DBs outperform SQL `JOIN`s for network analysis.
* **Deliverable:** Integrated Neo4j graph feature extraction service.

---

### 📌 MODULE 4: Ultra Low-Latency Serving API (Weeks 9 – 10)

#### **Week 9 (Sep 28 – Oct 4): FastAPI Serving API & In-Process Scoring (`/serving`)**
* **Target:** Build low-latency FastAPI inference service with ONNX Runtime.
* **Daily Breakdown:**
  * **Sep 28:** Introduction to FastAPI, Uvicorn, and ASGI architecture.
  * **Sep 29:** Build `POST /score` endpoint with Pydantic payload validation.
  * **Sep 30:** Implement in-process `TTLCache` (local fast-pass RAM cache).
  * **Oct 1:** Hydrate features from Redis with Circuit Breaker fallback.
  * **Oct 2–3:** Integrate ONNX Runtime C++ engine for in-process model inference.
  * **Oct 4:** **Week 9 Q&A & Concept Check:** Why ONNX in-process scoring beats REST ML calls.
* **Deliverable:** Serving API returning fraud probability scores in sub-5ms.

#### **Week 10 (Oct 5 – Oct 11): Optimizations & Async Explainability (`/serving`)**
* **Target:** Implement `orjson`, Gunicorn multi-worker scaling, and async SHAP.
* **Daily Breakdown:**
  * **Oct 5:** Replace standard JSON serializer with Rust-based `orjson` (`ORJSONResponse`).
  * **Oct 6:** Configure Gunicorn with 4 `UvicornWorker` processes for multi-core scaling.
  * **Oct 7:** Implement dynamic micro-batching for parallel ONNX scoring.
  * **Oct 8:** Add async SHAP feature importance calculation via `BackgroundTasks`.
  * **Oct 9–10:** Log prediction results asynchronously to PostgreSQL using `asyncpg`.
  * **Oct 11:** **Week 10 Q&A & Concept Check:** Micro-batching and SIMD vectorization internals.
* **Deliverable:** High-throughput serving API achieving >3,000 req/sec at <4ms average latency.

---

### 📌 MODULE 5: MLOps, Drift Monitoring & Dashboards (Weeks 11 – 12)

#### **Week 11 (Oct 12 – Oct 18): Feedback Loop & Multi-Armed Bandit (`/feedback`, `/training`)**
* **Target:** Implement delayed true-label simulator & Thompson Sampling MAB router.
* **Daily Breakdown:**
  * **Oct 12:** Build `/feedback` service simulating real-world credit card chargebacks.
  * **Oct 13:** Understand Multi-Armed Bandit (MAB) & Bayesian Thompson Sampling.
  * **Oct 14:** Implement MAB router in `/serving` to split traffic between Top 2 models dynamically.
  * **Oct 15–17:** Connect model training script (`/training/train.py`) with MLflow registry export.
  * **Oct 18:** **Week 11 Q&A & Concept Check:** A/B testing vs Multi-Armed Bandit algorithms.
* **Deliverable:** Dynamic traffic router optimizing model traffic allocation in real time.

#### **Week 12 (Oct 19 – Oct 25): Drift Monitoring & Control Center (`/monitoring`, `/frontend`)**
* **Target:** Implement Population Stability Index (PSI) drift monitoring & Streamlit dashboard.
* **Daily Breakdown:**
  * **Oct 19:** Understand Population Stability Index (PSI) formula for data drift detection.
  * **Oct 20:** Build `/monitoring/drift_monitor.py` running periodic PSI checks.
  * **Oct 21:** Connect automated retraining trigger upon PSI > threshold.
  * **Oct 22–24:** Launch Streamlit Monitoring Dashboard (`/monitoring`) and HTML Telemetry UI (`/frontend`).
  * **Oct 25:** **Week 12 Q&A & Concept Check.**
* **Deliverable:** Automated MLOps drift-detection loop with interactive telemetry dashboards.

---

### 📌 MODULE 6: Resiliency, Benchmarks & Placement Drills (Weeks 13 – 15)

#### **Week 13 (Oct 26 – Nov 1): Load Testing & SLA Benchmarking (`/tests`)**
* **Target:** Run Locust load tests and record SLA metrics (P50, P90, P99).
* **Daily Breakdown:**
  * **Oct 26:** Write Locust load-testing script (`tests/load/`).
  * **Oct 27:** Run high-concurrency stress tests (1,000+ concurrent users).
  * **Oct 28:** Capture system metrics (P99 latency, flag rate, TPS).
  * **Oct 29–31:** Verify zero container crashes under load.
  * **Nov 1:** **Week 13 Q&A & Concept Check.**
* **Deliverable:** Validated performance benchmarks matching resume metrics.

#### **Week 14 (Nov 2 – Nov 8): Line-by-Line Code Review**
* **Target:** Master every single line of code across all 10 repository folders.
* **Daily Breakdown:**
  * **Nov 2–3:** Line-by-line review of `/producer` and `/feature_engine`.
  * **Nov 4–5:** Line-by-line review of `/serving` (FastAPI, ONNX, MAB, SHAP).
  * **Nov 6–7:** Line-by-line review of `/graph_features` and `/monitoring`.
  * **Nov 8:** **Week 14 Q&A & Concept Check.**
* **Deliverable:** Absolute confidence in explaining any line of code in the repo.

#### **Week 15 (Nov 9 – Nov 15): IITB Placement Mock Technical Drills**
* **Target:** Final interview preparation for top-tier SDE roles at IIT Bombay.
* **Daily Breakdown:**
  * **Nov 9:** Mock Interview 1: Kafka internals, partitioning, consumer lag.
  * **Nov 10:** Mock Interview 2: Redis sliding window algorithm, latency profiling.
  * **Nov 11:** Mock Interview 3: Async I/O, event loops, database connection pooling.
  * **Nov 12:** Mock Interview 4: System design trade-offs (Circuit breakers, DLQ, MAB).
  * **Nov 13–14:** Final Comprehensive Technical Mock Drill.
  * **Nov 15:** **100% PROJECT COMPLETION — READY FOR PLACEMENTS!** 🎉
