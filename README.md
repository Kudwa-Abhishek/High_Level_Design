# High-Level Design (HLD) Notes

A curated collection of High-Level System Design (HLD) notes, architectural diagrams, and scalability breakdowns compiled from various learning resources (YouTube, Udemy, and engineering blogs).

## 📄 Repository Contents

* **[High-Level Design Notes (PDF)](./your-file-name.pdf)** — Complete compiled notes covering core system design problems and trade-offs.

---

## 📚 Topics Covered

| # | System Design Topic | Key Concepts & Focus Areas |
| :--- | :--- | :--- |
| 1 | **URL Shortener (TinyURL)** | Hashing vs. Base62 encoding, read-heavy caching, database partitioning |
| 2 | **OTP Service** | Rate limiting, TTL/expiration, SMS/email provider fallbacks, idempotency |
| 3 | **Rate Limiter** | Token bucket, sliding window, Redis distributed counters, API gateway integration |
| 4 | **Notification System** | Pub/Sub architecture, message queues, push/SMS/email workers, retry mechanisms |
| 5 | **Distributed Logging** | Log aggregation, write-heavy ingestion, Kafka/message brokers, indexing & search |
| 6 | **Instagram Newsfeed** | Fan-out on write vs. fan-out on read, hybrid feed generation, CDN media delivery |
| 7 | **WhatsApp / Chat System** | WebSockets, 1-on-1 & group messaging, message delivery receipts, online presence |
| 8 | **YouTube / Netflix** | Video transcoding pipelines, adaptive bitrate streaming, global CDN caching |
| 9 | **Search Systems** | Inverted index, crawling/indexing pipelines, autocomplete (Trie), ranking |
| 10 | **Airbnb / Booking System** | Concurrency & double-booking prevention, distributed locks, geospatial search |

---

## 🛠️ Core Building Blocks Referenced

* **Load Balancing & API Gateways**
* **Caching Strategies** (Cache-aside, Write-through, Eviction policies)
* **Database Scaling** (Replication, Sharding, SQL vs. NoSQL trade-offs)
* **Asynchronous Processing** (Message Queues & Event-Driven Architecture)

---

## 📌 Note

*This repository is an ongoing personal knowledge base for interview preparation and system design practice. More designs and updated PDFs will be added over time.*
Use code with caution.

Quick Tip Before Committing

1. Click the Copy icon at the top right of the code block above.
2. Paste it directly into GitHub's README.md editor.
3. Replace ./your-file-name.pdf with your actual PDF filename (keep the ./ at the start so the link works).
4. Click the Preview tab in GitHub's editor before committing to see how cleanly the table and headings render.
If you'd like, share the exact filename of your PDF or the specific designs you have completed so far, and I can update the raw Markdown block so it's ready to paste as-is.
Try without personalization
