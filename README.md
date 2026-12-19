# Ayush Srivastav

**C++ & Systems Engineering · Open Source · Backend Development**

I'm a Mathematics and Computing undergraduate at Netaji Subhas University of Technology (NSUT), New Delhi (2024–2028). I'm interested in how software behaves under the hood: how work is scheduled, how distributed components recover from failures, and how algorithms can be made faster without sacrificing correctness.

My open-source work currently focuses on HPX, a C++ runtime for parallel and distributed applications. I also build backend systems, streaming data pipelines and applications that combine systems engineering with machine learning.

[LinkedIn](https://linkedin.com/in/ayush-54b931381) · [Repositories](https://github.com/Ayush-CS-89112521?tab=repositories) · [Email](mailto:ayush.cs.ug24@nsut.ac.in)

## Open-source contributions

### HPX — The STE||AR Group

[HPX](https://github.com/TheHPXProject/hpx) is a C++ runtime for parallelism and distributed computing. My merged contributions focus on distributed failure handling and parallel algorithm correctness.

| Contribution | Engineering work | Status |
| :--- | :--- | :--- |
| [#8116 — Distributed bootstrap failure handling](https://github.com/TheHPXProject/hpx/pull/8116) | Added collective agreement on registration failures across localities, propagated error codes, guarded empty AGAS namespace unregistration and added regression coverage to prevent hangs during initialization and shutdown. | Merged |
| [#8092 — Startup and pre-startup exception handling](https://github.com/TheHPXProject/hpx/pull/8092) | Synchronized localities through boot barriers and collective agreement on startup outcomes. Preserved the original exception on the failing locality and prevented execution of `hpx_main` after initialization failure. Added multi-locality regression scenarios. | Merged |
| [#7989 — Parallel sorting regression tests](https://github.com/TheHPXProject/hpx/pull/7989) | Extended tests for `hpx::partial_sort`, checking sorted prefixes, partition boundaries, permutation preservation, comparators and edge cases across sequential and parallel policies. | Merged |

I'm continuing to explore asynchronous runtimes, task scheduling, parallel algorithms and performance-oriented C++ development.

## Selected projects

### [ASTRA — Adaptive Smart Traffic Response & Analytics](https://github.com/Ayush-CS-89112521/Astra-Adaptive-Smart-Traffic-Response-Analytics)

*Traffic intelligence and performance-oriented backend — Flipkart Gridlock 2.0 prototype*

- Combines CatBoost incident classification, HDBSCAN clustering and Dijkstra routing on directed road networks.
- Uses SentenceTransformers and FAISS for semantic incident retrieval, with C++ TreeSHAP explainability.
- Reduced measured API latency from **2,100 ms to 46 ms** through feature pruning and a multi-tier in-memory LRU cache — approximately **45.7× faster** in the recorded project measurement.

**Stack:** Python, FastAPI, React, CatBoost, FAISS, HDBSCAN, NetworkX, C++

### [CampusLens — AI Media Management Platform](https://github.com/Ayush-CS-89112521/Campus-Lens)

*Computer vision, database management and full-stack engineering*

- Organizes campus photos with an automated captioning and semantic tagging pipeline using BLIP, CLIP and NLTK.
- Uses a FastAPI REST backend, pooled MySQL connections and a React frontend for filtering, sorting and analytics.
- Integrates Clerk JWT authentication and protected API routes.

**Stack:** Python, FastAPI, React, Vite, MySQL, PyTorch, BLIP, CLIP, Tailwind CSS, Clerk

### [EcoSphere 3D — Geospatial Environmental Intelligence](https://github.com/Ayush-CS-89112521/ECOSPHERE)

*Environmental telemetry and interactive 3D visualization*

- Renders an interactive WebGL Earth with custom atmospheric shaders and regional air-quality spotlights.
- Integrates OpenAQ sensor feeds for Delhi NCR air-quality monitoring and environmental risk analysis.
- Implements automated CAQM GRAP-IV compliance checks.

**Stack:** Next.js, React, Three.js, React Three Fiber, Supabase PostgreSQL, Tailwind CSS

### GitHub Intelligence — Apache Flink & Apache Fluss

*Local development project · Streaming analytics and distributed state*

- Incrementally collects GitHub issue and pull-request observations across HPX, CGAL, OpenCV, igraph and Apache Arrow.
- Runs continuous Flink streaming jobs with Fluss primary-key state tables, checkpoint recovery and durable SQLite control state.
- Includes deterministic candidate scoring, issue-watch state and a seven-page local dashboard.
- Tested controlled job recovery and isolated backup restoration. Collection is bounded; production Telegram migration remains pending.

**Stack:** Apache Flink, Apache Fluss, Python, SQL, SQLite, Docker, ZooKeeper

### Personal Automation Infrastructure

*Local development project · Reliability and developer tooling*

- Self-hosted n8n workflows for GitHub contribution discovery, hourly issue monitoring and Telegram alerts.
- Uses a private authenticated queue service, persistent deduplication, retry handling, scheduled recovery and protected backups.
- Verified local delivery and restart persistence while keeping service endpoints private.

**Stack:** n8n, Python, JavaScript, Docker, SQLite, GitHub REST API, Telegram Bot API

## Technical toolkit

| Domain | Technologies |
| :--- | :--- |
| Programming languages | C++, Python, Java, TypeScript, JavaScript, SQL |
| Systems & engineering | Linux, concurrency, distributed computing, CMake, Ninja, Git, Docker |
| Backend & web | FastAPI, Node.js, Express.js, React, Next.js, Three.js |
| Data & storage | PostgreSQL, MySQL, MongoDB, SQLite, FAISS, Apache Flink, Apache Fluss |
| Machine learning | CatBoost, HDBSCAN, TreeSHAP, SentenceTransformers, PyTorch |

## Currently learning

- Modern C++ and performance analysis: concurrency, runtime internals and parallel algorithm correctness.
- System design: distributed storage, consistency, fault tolerance and scalable backend architecture.
- Data structures and algorithms, with a focus on understanding complexity and implementation trade-offs.

## Education & highlights

**B.Tech, Mathematics and Computing — NSUT**  
2024–2028 · CGPA: 8.51/10

- **NPTEL Programming in Java — Elite + Gold (93/100)**, IIT Kharagpur. [Certificate](https://beta.nptel.ac.in/verify/NOC-BDMM-40NT-6XWFF)
- **Machine Learning Specialization**, Stanford Online & DeepLearning.AI. [Certificate](https://coursera.org/verify/specialization/NPO3JHZMHNSJ)
- Solved 160+ algorithmic problems across LeetCode and Codeforces, with a 100-day problem-solving streak and more than 60% Medium/Hard problems.

---

Open to software engineering internships, open-source collaboration and opportunities to work on C++, backend and distributed systems.

[LinkedIn](https://linkedin.com/in/ayush-54b931381) · [Email](mailto:ayush.cs.ug24@nsut.ac.in)
