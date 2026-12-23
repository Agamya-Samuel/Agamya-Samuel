
# Professional Experience

This document records employment, internships, and research separately. Client and project work performed within an employment role is described under that role rather than represented as separate employment.

## Vowell — Software Technology Park of India (STPI)

**Founding Engineer**  
Prayagraj, Uttar Pradesh · January 2025 – Present

Engineering work across full-stack product development, AI-enabled systems, cloud infrastructure, real-time communication, data platforms, and developer tooling.

### Product and platform engineering

- **Kognitapp — Live virtual classroom:** Architected and deployed a virtual classroom platform supporting up to 50 concurrent students per session using LiveKit, WebRTC, and SFU-based media distribution. Reduced connection overhead by 90% compared with a full-mesh WebRTC approach.
- **Video processing and delivery:** Built an automated FFmpeg and HLS transcoding and delivery pipeline, reducing recording-processing and publishing turnaround by an estimated 40–60%.
- **Algogini — Financial data platform:** Improved time-series data ingestion throughput by 3.5× using TimescaleDB hypertables for large-scale OHLC market data.
- Implemented time-weighted OHLC analytics and candlestick visualization, reducing historical aggregation p99 latency by an estimated 40–50% through optimized queries and pre-aggregation.
- Engineered a deterministic strategy engine to translate and execute TradingView Pine Script strategies in Python, reducing strategy-porting effort by an estimated 80–85% and enabling reproducible backtesting.
- **Indic book metadata extraction — OKI, IIIT Hyderabad:** Built an OCR and LLM pipeline using Tesseract 5, Qwen 7B, and Celery to extract 52 bibliographic fields per book at 94% accuracy, processing 10+ books per day using CPU-only inference.
- Reduced per-book processing time by 60% (45 to 18 minutes) using parallel Celery workers, SQLAlchemy row-level locking, Redis-based SSE streaming, and automatic retries.
- Extracted 1,200+ Wikidata-mapped metadata fields with 91% field-level confidence, reduced manual review time by 70% through per-field evidence tracking, and enabled sub-200 ms search across 10,000+ records.
- **Cloud infrastructure:** Architected and deployed cloud infrastructure across seven AWS regions for a 25,000-member community, supporting approximately 500 daily active users and 7,500 monthly active users through automated CI/CD, containerized services, observability, and capacity planning.
- **Real-time voice communication:** Designed and implemented LiveKit SFU, WebRTC, and WebSocket-based voice chat supporting 50–100 participants per virtual room.
- **Dealbana — E-commerce and logistics:** Built and deployed an e-commerce platform integrating BigShip's multi-carrier logistics APIs, connecting to 30+ logistics partners across India and automating shipment creation, tracking, and delivery.
- Architected and open-sourced reusable BigShip SDKs and a BigShip AI Agent in collaboration with BigShip, then integrated them across internal platforms. This reduced duplicate logistics integration code by an estimated 40–60% and integration effort by 50–70%.

### Additional platform outcomes

The following metrics are confirmed achievements, but their exact project attribution should be documented in the relevant project entry:

- Scaled an e-commerce platform from 0 to 10,000 daily active users within six months while maintaining 99.95% uptime.
- Reduced average database query latency by 60% through PostgreSQL indexing and Redis caching.

## MNNIT Allahabad

**Cryptography and Network Security Researcher**  
Under Prof. Rama Shankar Yadav · Prayagraj, Uttar Pradesh · November 2024 – December 2024

- Improved AES key-recovery signal efficiency by 25% over baseline by optimizing a side-channel methodology combining timing analysis and CPU probing.
- Analyzed implementation-level vulnerabilities in hardened encryption deployments and contributed mitigation strategies.
- Contributed to cryptographic security research and technical analysis.

## Impulsive Web

**Software Development Engineer Intern**  
Greater Noida, Uttar Pradesh · July 2024 – October 2024

- Reduced HRMS backend response time to approximately 300 ms p99 under production traffic by optimizing query pipelines and refactoring high-latency backend workflows.
- Collaborated with frontend engineers to redesign Angular state management and introduce modular architecture patterns, improving feature delivery and maintainability.

---

## Experience classification

| Category | Organization / work |
|---|---|
| Full-time engineering | Vowell / STPI |
| Research | MNNIT Allahabad |
| Internship | Impulsive Web |
| Open-source and community work | Documented separately under `open-source/` |
