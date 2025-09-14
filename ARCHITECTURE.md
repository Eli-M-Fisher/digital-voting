# ARCHITECTURE

## Overview

The project implements a digital voting proof-of-concept (POC) that demonstrates an end-to-end data engineering pipeline. The system supports ingestion of votes, validation against contracts and rules, lightweight zero-knowledge proof checks, reliable storage with full audit trail, processing for counts and anomalies, orchestration of the pipeline, and serving of results via APIs and a live dashboard.

---

## System Components

1. Ingestion
   * api_receiver.py: FastAPI endpoint that receives votes in JSON format.
   * kafka_producer.py: Sends incoming votes into a streaming topic (Kafka/Redis).
   * batch_loader.py: Supports bulk loading from CSV/JSON files for testing.
2. Validation
   * rules_engine.py: Checks votes against schema and business rules.
   * zk_proof.py: Performs token verification and duplicate prevention (nullifiers, blind signature).
   * contracts.yaml: Stores data contracts (candidates, ballot boxes, voting window).
3. Storage
   * db_client.py: Database connection logic (Postgres).
   * models.py: Defines tables for raw votes, valid votes, invalid votes, and audit events.
   * snapshots.py: Periodic snapshots of election results for turnout over time.
4. Processing
   * aggregator.py: Counts votes per candidate.
   * fraud_detector.py: Detects anomalies such as bursts, duplicates, and suspicious patterns.
   * metrics.py: Computes KPIs (invalid rate, latency, duplicates, throughput).
5. Orchestration
   * dag.py: Defines an Airflow DAG for end-to-end workflow.
   * tasks.py: Contains pipeline tasks (ingest → validate → store → process).
   * monitor.py: Monitoring and retry logic.
6. Serving
   * api.py: Exposes REST endpoints (results, KPIs, anomalies).
   * dashboard.py: Streamlit app showing results, turnout, KPIs, and anomalies in real time.
   * reports.py: Generates signed JSON/HTML reports for audit and demo.

---

## Data Flow

1. Vote arrives through API or batch loader.
2. Vote pushed into raw stream topic.
3. Validation services check schema, business rules, and ZKP proof.
4. Valid votes are inserted into database, invalid votes logged separately.
5. Snapshots and aggregations update results over time.
6. Processing layer calculates counts, KPIs, and detects anomalies.
7. Orchestration ensures the pipeline runs in sequence with retries.
8. Serving layer provides API endpoints and a real-time dashboard for demo.

---

## Security Notes (High Level)

* Tokens are signed and verified (blind signature POC).
* Nullifier mechanism prevents double voting.
* No personal data stored (only technical tokens).
* Audit trail allows replay of results for transparency.

---

## Strengths of Architecture

* Clear modular design with separation of concerns.
* Full data lineage: every vote can be traced from ingestion to results.
* Real-time capabilities with anomaly detection.
* Transparent serving layer that is understandable for both technical and non-technical audiences.

---
