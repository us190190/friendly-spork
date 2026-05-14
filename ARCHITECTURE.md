# Scalable Challenge Evaluation Module

## 1. Context and Requirements

This module evaluates coding submissions in real time for live challenges with 100k+ concurrent users and a throughput target of 1M+ submissions per hour (~280 submissions/second).
Key functional requirements:
- Accept code submitted from a browser IDE in multiple programming languages.
- Compile and execute code against hidden and public test cases.
- Return pass/fail and per–test case feedback in near real time.

Key non‑functional requirements:
- Horizontal scalability to 1M+ submissions/hour with bursty traffic.
- Strong isolation between user submissions (no cross‑tenant data access or arbitrary network access).
- Fault tolerance, at‑least‑once processing, and idempotent result updates.
- Cost efficiency by auto‑scaling compute to match load.

## 2. High‑Level Architecture

```mermaid
flowchart LR
  subgraph Client
    IDE[Web IDE]
  end

  subgraph Edge
    CDN[CDN + WAF]
    ALB[HTTPS Load Balancer]
  end

  subgraph ControlPlane[Control Plane]
    API[Submission API Service]
    AUTH[Auth Service]
    META[Challenge & Testcase Service]
    SUBDB[(Submissions DB)]
    CACHE[(Redis Cache)]
  end

  subgraph DataPlane[Execution Plane]
    Q[SQS Submission Queue]
    DLQ[(Dead Letter Queue)]
    ORCH[Evaluation Orchestrator]
    subgraph Workers
      W1[Fargate/EKS Worker Pool]
    end
    LOGS[(Logs & Metrics)]
  end

  IDE -->|HTTPS| CDN --> ALB --> API
  API --> AUTH
  API --> META
  API --> SUBDB
  API --> CACHE
  API -->|enqueue job| Q
  Q --> ORCH --> W1
  W1 --> SUBDB
  W1 --> LOGS
  ORCH --> DLQ
```

### Major components (AWS‑first but cloud agnostic)

- **API Gateway / Load Balancer (Amazon ALB or API Gateway)**: Terminates TLS, performs routing, rate limiting, and WAF rules.
- **Auth (Cognito or custom OAuth2)**: Manages user identity, JWT validation, and per‑user quotas.
- **Submission API Service (ECS/Fargate or EKS microservice)**: Validates requests, persists submission metadata, and enqueues evaluation jobs.
- **Challenge & Testcase Service**: Stores challenge metadata and test cases (metadata in DynamoDB/RDS, I/O files in S3).
- **Submissions Store**: DynamoDB (or Aurora) table for submission status, results, and telemetry, optimized for primary key `(challenge_id, user_id, submission_id)`.
- **Redis Cache (ElastiCache)**: Caches challenge metadata and public testcases, supports rate limiting and short‑lived result caching for fast polling.
- **Queue (Amazon SQS standard)**: Decouples ingestion from execution, smooths spikes, and supports retry and DLQ.
- **Evaluation Orchestrator**: Consumes SQS messages, applies scheduling policies (per‑user fairness, language routing, priority), and dispatches work to worker pools.
- **Worker Pool (ECS on Fargate or EKS with Karpenter)**: Runs sandboxed containers/Firecracker micro‑VMs per submission, with language‑specific images.
- **Object Storage (S3)**: Stores user code archives and execution logs; enables offline re‑judging and auditing.
- **Observability (CloudWatch/X‑Ray + centralized logging)**: Metrics, traces, structured logs, and alerts.

## 3. Request and Evaluation Flow

1. User writes code in the web IDE and clicks **Run/Submit**.
2. Browser calls the Submission API with auth token, challenge ID, language, and source code.
3. API validates payload, enforces rate limits (Redis token bucket), assigns a `submission_id`, saves a `PENDING` record in Submissions DB, stores source in S3, and enqueues a job into SQS.
4. Evaluation Orchestrator pulls jobs from SQS in batches, groups them by language and priority, and dispatches them to appropriate worker pools.
5. A worker container:
   - Fetches code and test metadata (with aggressive caching).
   - Compiles/interprets code inside a locked‑down sandbox (no root, no outbound network, CPU/memory/time limits).
   - Runs against public and private tests, capturing stdout/stderr, exit codes, and performance metrics.
6. Worker writes the final result (`PASSED`, `FAILED`, `COMPILE_ERROR`, `RUNTIME_ERROR`, etc.) and per‑test outcomes back to Submissions DB in an idempotent way (conditional update on `submission_id` and status).
7. API exposes a `GET /submissions/{id}` endpoint and optional WebSocket/SSE channel so the IDE can poll or receive push notifications for completion and display real‑time feedback.

Typical expected end‑to‑end latency for small submissions is sub‑second to a few seconds depending on queue depth and test case cost.

## 4. Scaling, Concurrency, and Throughput Strategy

- **Decoupled ingestion and execution**: SQS absorbs bursty traffic from live contests; control plane scales on request rate, data plane scales on queue depth.
- **Horizontal scaling of workers**: Auto‑scale worker clusters based on SQS metrics (ApproximateNumberOfMessages, AgeOfOldestMessage) and CPU utilization.
- **Language‑specific worker pools**: Separate queues or routing keys per language (e.g., `python`, `java`, `cpp`) to avoid noisy neighbors and tune resource limits per runtime.
- **Submission fairness**: Orchestrator applies per‑user and per‑contest concurrency caps (e.g., max N active submissions per user) to avoid abuse.
- **Sharding test data**: Frequently used testcases are pre‑fetched into ephemeral volumes or local caches on workers to reduce S3 I/O at scale.

At 1M submissions/hour, assuming an average execution time of 2 seconds CPU time per submission, we need roughly 550–600 vCPU equivalents in steady state; auto‑scaling allows provisioning higher capacity for spikes and de‑provisioning after contests.

## 5. Queueing, Retry, and Failure Handling

### Queueing model

- **Primary queue**: Each accepted submission creates a single message in the primary SQS queue; the message carries `submission_id`, `language`, `timeout`, and priority.
- **Visibility timeout**: Set slightly above the max expected execution time (e.g., 3–5x) to avoid duplicate processing during normal runs.
- **Dead‑letter queue (DLQ)**: Messages that exceed a small retry threshold (e.g., 3 attempts) are moved to a DLQ for investigation and optional offline re‑judging.

### Retries and idempotency

- Worker failures (container crash, node failure) are handled by SQS redelivery; workers must be idempotent.
- The submission record includes a `version` or `processed_at` field; workers perform conditional updates so that late retries do not overwrite a more recent result.
- API responses to clients use the `submission_id` as an idempotency key: repeated submits with the same key simply return the existing record.

### Degradation strategies

- If queue depth grows beyond SLA thresholds, orchestrator can:
  - Temporarily limit non‑critical operations (e.g., disable "run against all hidden tests" for practice mode).
  - Apply stricter per‑user rate limits.
  - Preferentially process contest submissions over practice submissions using message priorities.

## 6. Security, Isolation, and Compliance

- **Sandboxing**: Each submission runs inside a minimal container or micro‑VM with:
  - No outbound network access and no shared filesystem with the host.
  - CPU, memory, and wall‑clock time limits.
  - Read‑only mounted testcases and write‑only scratch space.
- **Secrets and IAM**: Workers obtain least‑privilege access via IAM roles (read‑only S3 for testcases, write to logs and results only). Secrets are stored in AWS Secrets Manager or SSM Parameter Store.
- **Multi‑tenant isolation**: Data is scoped by tenant and challenge; APIs enforce access control at every read/write.
- **Auditability**: Store execution metadata and logs for a limited retention window for dispute resolution and anomaly detection.

## 7. Operational Observability

- **Metrics**: Per‑service metrics for request rates, p95/p99 latency, error rates, SQS depth, worker utilization, and per‑language performance.
- **Logging**: Structured logs with correlation IDs (`request_id`, `submission_id`) pushed to a centralized log store.
- **Tracing**: Distributed traces from API through orchestrator to workers using X‑Ray/OpenTelemetry.
- **Alerting**: On latency SLO violations, sustained queue depth beyond thresholds, high worker failure rates, or security anomalies.

## 8. Trade‑offs and Alternatives

- **AWS Lambda vs container workers**: Lambda offers simpler scaling but tighter CPU/memory/time limits and cold‑start overhead; Fargate/EKS gives more control and is better for CPU‑intensive or long‑running test suites.
- **DynamoDB vs relational DB**: DynamoDB scales effortlessly for write‑heavy workloads with predictable key‑value access patterns; a relational DB can be added alongside for reporting and analytics.
- **Single vs multi‑stage queues**: A single queue keeps the design simple; very high scale or complex workflows (e.g., per‑test parallelization) can be modeled with multi‑stage queues or Step Functions at the cost of complexity.

This design satisfies the requirements for real‑time, scalable, secure, and fault‑tolerant evaluation of coding submissions while remaining largely cloud‑agnostic and extensible as traffic and feature scope grow.