# digital-voting

---

## Overview

This project demonstrates a digital voting system built as a 4-day sprint by a team of 6 data engineers.

It showcases a full data pipeline: ingestion of votes, validation with contracts and lightweight ZKP checks, reliable storage with audit trail, processing (counts, KPIs, anomalies), orchestration, and serving results via API and dashboard.

---

## Quick Start

Requirements:

* Python 3.11
* Docker + Docker Compose
* Kafka or Redis Streams
* Postgres

Setup:

1. Clone repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Start services: `docker-compose up`
4. Run simulation: `python scripts/simulate_votes.py`
5. Open dashboard: `streamlit run serving/dashboard.py`

---

## Key Features

* Ingestion: API + batch loader for votes.
* Validation: schema checks, business rules, ZKP (POC).
* Storage: Postgres with raw/valid/invalid tables + audit.
* Processing: vote counts, KPIs, anomaly detection.
* Orchestration: Airflow DAG for pipeline execution.
* Serving: FastAPI endpoints + Streamlit dashboard.

---

## Demo Scenarios

* Normal voting flow.
* Invalid votes (wrong candidate, wrong time).
* Duplicate vote attempt blocked by nullifier.
* Anomaly: burst of votes from a single ballot box.
* Replay of results from audit log.

---

## Team Notes

This is a proof of concept.

ZKP implementation is basic (blind signature + nullifier).

No personal identifiers are stored.

Focus: data engineering pipeline + real-time analytics.

---
