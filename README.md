# System Design Playbook

A practical reference for designing scalable, resilient distributed systems, covering core building blocks, trade-offs, and architecture decision records (ADRs).

## Table of Contents
1. [Core Principles](#core-principles)
2. [Scalability & Load Balancing](#scalability--load-balancing)
3. [Caching Strategies](#caching-strategies)
4. [Database & Storage Patterns](#database--storage-patterns)
5. [Asynchronous Messaging & Event-Driven Systems](#asynchronous-messaging--event-driven-systems)
6. [Resilience Patterns](#resilience-patterns)

---

## Core Principles
- **Design for failure:** Assume networks partition, disks fill, and downstream services time out.
- **Measure before optimizing:** Profile latency (p50, p95, p99), throughput (RPS), and error rates before adding complexity.
- **Document trade-offs:** Use lightweight Architecture Decision Records (ADRs) for major choices.

## Scalability & Load Balancing
- **Stateless services** behind L7 load balancers enable horizontal auto-scaling.
- **Consistent hashing** for distributed caches and partitioned workloads.
- **Rate limiting:** Token bucket or sliding window at the API gateway to protect downstream services.

## Caching Strategies
- **Cache-Aside (Lazy Loading):** App checks cache -> on miss, reads DB -> writes to cache with TTL.
- **Write-Through:** Writes go through cache to DB synchronously (higher write latency, strong consistency).
- **Cache Stampede Prevention:** Use mutex locks, probabilistic early expiration, or background refresh for hot keys.

## Database & Storage Patterns
- **Read Replicas:** Offload read-heavy traffic from the primary write node.
- **Sharding / Partitioning:** Partition by tenant ID or time range when single-node storage/write limits are reached.
- **CQRS:** Separate read and write models when query patterns diverge significantly from transactional writes.

## Asynchronous Messaging & Event-Driven Systems
- **Outbox Pattern:** Persist domain state + outbox event in the same DB transaction, then publish reliably to Kafka/RabbitMQ.
- **Idempotency:** Every consumer must handle duplicate deliveries safely using idempotency keys.
- **Dead Letter Queues (DLQ):** Route poison messages to a DLQ with alerting and replay tooling.

## Resilience Patterns
- **Timeouts:** Always set explicit connect and read timeouts on every HTTP/DB/RPC client.
- **Retries:** Exponential backoff + jitter, only for idempotent operations.
- **Circuit Breakers:** Fail fast when a downstream dependency is degraded to prevent cascading failures.

---
Maintained by [Vijay Kumar K Y](https://github.com/Vijay-Ky) · [Doctor Java Technologies](https://doctorjava.in)
