# Hi, I'm Jeshurun

Backend, systems, and applied-ML engineer building fault-tolerant infrastructure, verifiable data pipelines, and measurable ML tools.
Full portfolio and case studies: **[iamjeshurun.com](https://iamjeshurun.com)**.

## Systems & Distributed Infrastructure

| Project | Verified engineering outcome | Stack |
|---|---|---|
| [**canary-operator-rust**](https://github.com/iamjeshurun/canary-operator-rust) | k3s/Traefik rollout operator; rolled back 20% 5xx canaries in 45.5 s, resumed from CRD status after `SIGKILL`, and completed 160 paired fixed-vs-Wilson runs with 0 false rollbacks or missed faults (replayed local load). | Rust, kube-rs, k3s, Traefik |
| [**market-data-replay-cpp**](https://github.com/iamjeshurun/market-data-replay-cpp) | Rebuilds Bybit BTCUSDT order books matching a Python reference at 7,001 boundaries over 200k messages, suppresses OFI across sequence gaps (0 wrong windows vs 2 naive), and benchmarks `std::map` vs flat-array (1300 ns vs 183 ns p50). | C++20, CMake, GoogleTest, Python |
| [**durable-job-worker-java**](https://github.com/iamjeshurun/durable-job-worker-java) | `SKIP LOCKED` + fenced-lease worker; recovers from dropped 201s and pre-commit `SIGKILL`s via operation-ID digest lookup with 0 duplicate postings across 1,000-job concurrency and 200-job seeded runs. | Java 21, Spring Boot 3, PostgreSQL 16, Testcontainers |
| [**ledger-rails**](https://github.com/iamjeshurun/ledger-rails) | Double-entry ledger enforcing balance and immutability in PostgreSQL triggers; idempotent posting, 2-feed reconciliation, byte-identical period revisions, and 10-run `:snapshot` vs `:lock` cutoff benchmarks (0 unexplained ops). | Ruby on Rails 8, PostgreSQL 16, Solid Queue |
| [**offline-telemetry-java**](https://github.com/iamjeshurun/offline-telemetry-java) | Durable SQLite device journal and idempotent HTTP receiver preserving first-ingestion timestamps across lost acks, bounded retention, skewed clocks, and simulated disk-full failures (synthetic readings). | Java 21, SQLite, Docker |

## Verification, Data Integrity & Applied AI

| Project | Verified engineering outcome | Stack |
|---|---|---|
| [**support-handoff**](https://github.com/iamjeshurun/support-handoff) | Bounded support RAG + MCP server that withholds answers without line-span verified citations and gates writes on approval tokens; 0 invalid citations and 0 unapproved writes across 40 authored dev/held-out cases. | Python, SQLite FTS5, Chroma, MCP, pytest |
| [**clinic-migration-toolkit**](https://github.com/iamjeshurun/clinic-migration-toolkit) | Replayable importer keeping field provenance and SHA-256-scoped reviewer decisions across synthetic batches (260 rows, 1,537 stored values, byte-identical M3 handoff packet; synthetic records only). | Python, SQLite, pytest |
| [**document-extraction**](https://github.com/iamjeshurun/document-extraction) | Invoice/receipt verifier routing unbalanced or incomplete totals to review; 0 wrongly accepted across 95 CORD v2 receipts (92/95 total labels matched, 58/95 exact totals on annotated text, 14/95 end-to-end with Tesseract). | Python, Tesseract OCR, PyTorch, Docker |

## Live Demos & Analytics

| Project | What it does (with data boundaries) | Stack |
|---|---|---|
| [**InsightPulse**](https://github.com/iamjeshurun/InsightPulse) · [live demo](https://iamjeshurun.github.io/InsightPulse/) | Voice-of-customer sentiment/aspect API, cost-matrix release gate, and drift monitoring (0.642 CFPB aspect macro-F1; precomputed 2024 sample + public complaint demo). | Python, FastAPI, scikit-learn, React, SQLite, Prometheus |
| [**Internship Monitor**](https://github.com/iamjeshurun/internship-monitor) · [live demo](https://iamjeshurun.github.io/internship-monitor/) | Cloud GitHub Actions polling and scoring paired with local macOS Apple Mail reconciliation and dashboard, with no auto-submit (130 Python + 3 JS tests; demo uses 16 fictional records). | Python, GitHub Actions, Flask, BeautifulSoup, JS |
| [**Portfolio Risk Analytics**](https://github.com/iamjeshurun/portfolio-risk-analytics) · [live demo](https://iamjeshurun.github.io/portfolio-risk-analytics/) | Long-only equity portfolio risk API (return, volatility, max drawdown, Sharpe, correlation) with bitemporal point-in-time report revisions (precomputed example + Yahoo Finance cache). | Python, FastAPI, pandas, SQLAlchemy, yfinance |
| [**SHS Campus Health Dashboard**](https://github.com/iamjeshurun/shs-campus-health-dashboard-public) · [live demo](https://iamjeshurun.github.io/shs-campus-health-dashboard-public/) | Privacy-preserving multi-year health trend pipeline enforcing `k = 5` suppression, complementary row suppression, and PII scans in a standalone SVG page (synthetic inputs only). | Python, pandas, JavaScript, SVG, Playwright |

## Tools & Stack

- **Languages:** Rust, C++20, Java 21, Python, Ruby, TypeScript / JavaScript, SQL
- **Frameworks & Data:** Spring Boot 3, Rails 8, FastAPI, React, Astro, PostgreSQL 16, SQLite, pandas, scikit-learn
- **Infrastructure & Observability:** Kubernetes / k3s, Traefik, Docker, GitHub Actions, Prometheus, Grafana
