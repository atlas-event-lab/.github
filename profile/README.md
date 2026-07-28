<!--
  ORGANIZATION PROFILE README — atlas-event-lab
  Placement: PUBLIC repo named `.github`, file at `profile/README.md`
  (literal path: atlas-event-lab/.github → profile/README.md).
  GitHub renders this as the org landing page at github.com/atlas-event-lab, and it is the
  FIRST document a visitor reads — vision, what Atlas is, why it's worth your time, and how to
  use it. Community-health files (LICENSE, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY) live in this
  same repo and GitHub applies them org-wide.
  The hub repo is github.com/atlas-event-lab/atlas.
-->

<div align="center">

# 🌍 Atlas

**Learn distributed systems by running one — not just by reading about them.**

An open, event-driven **travel-booking platform** you can stand up, break on purpose, load-test,
and deploy to any cloud — built to make **Kafka, Event-Driven Architecture, the Saga pattern,
CQRS, and Kubernetes** tangible, with every hard guarantee _demonstrated by a reproducible
experiment_ rather than asserted in prose.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)
[![Status](https://img.shields.io/badge/status-active%20learning%20lab-brightgreen.svg)](#)
[![Deploy](https://img.shields.io/badge/deploy-any%20Kubernetes-326ce5.svg)](https://github.com/atlas-event-lab/atlas)

### 👉 Start here: the **[atlas repo](https://github.com/atlas-event-lab/atlas)**

_architecture diagrams · one-command cluster bootstrap · deployment runbook · experiments · decision records_

</div>

---

## The vision

Most distributed-systems learning stops at the whiteboard: boxes and arrows, a paragraph that
_asserts_ exactly-once, a diagram of a saga that always takes the happy path. Atlas is the
opposite bet — that you understand these systems only once you have **run one, put it under
load, broken it on purpose, and watched it stay correct**. So Atlas is a real, running system
whose genuinely hard parts are shown working, with the scripts and results in the open so you
can reproduce them, question them, and improve them.

## What Atlas is

Atlas is a production-inspired travel-booking platform — flights, hotels, a cart, bookings,
payments, search — split into independent microservices that coordinate through **Apache Kafka**
using a **choreographed saga**, with a **CQRS** read side, identity via **Keycloak**, and a full
Kubernetes deployment (operators for Postgres and Kafka, autoscalers, and an observability
stack). It ships the automation to stand the whole thing up on a fresh cloud cluster in one
command, and a set of experiments that turn the architecture's promises into evidence.

> Atlas is **not** a commercial product. It is an open learning laboratory — reproducible, and
> meant to be read, run, broken, and improved.

## Why it's worth your time

The hard guarantees are **demonstrated, not asserted** — each by a reproducible experiment you
can run yourself:

- **No oversell under contention** — hundreds of racers competing for the last few seats settle
  to exactly capacity, never one over.
- **Effectively-once processing over at-least-once delivery** — redelivered events are skipped
  by idempotent consumers, with zero state change.
- **Saga compensation** — a stalled payment times out and the saga returns the held inventory and
  the read models to baseline.
- **Crash recovery with zero double charges** — kill a payment consumer mid-flight and it resumes
  with nothing lost and nothing charged twice.
- **Event-sourced read-model rebuilds** — the CQRS read side is fully derivable by replaying
  events (and a run that _failed_ usefully exposed the beyond-retention gap and drove the fix).

**Who it's for**

- Backend engineers leveling up on event-driven and distributed patterns.
- People preparing for system-design interviews who want a concrete, end-to-end example.
- Anyone who wants to _see_ a saga confirm, fail, time out, and compensate — with distributed
  traces in Grafana — instead of trusting that it would.

## What you can do with it

- **Run the whole platform locally in minutes** with Docker Compose, make a booking, and follow
  it end-to-end through the saga across Inventory and Payment.
- **Break it on purpose.** Kill a consumer mid-saga, stall the payment provider, replay duplicate
  messages, poison a queue — and watch it stay correct: no double charges, no oversell, no lost
  or stranded bookings.
- **Push it under load** with k6 and watch it scale out via HPA / KEDA instead of falling over.
- **Stand up a real cluster on your own cloud** — vendor-agnostic by design, made to ride
  free-trial credits (Oracle OKE, Civo, GKE, EKS) and move between them.
- **Observe everything** — distributed traces threaded across the whole saga, RED metrics, and
  Kafka consumer lag, all in Grafana.

## The experiments — the heart of the lab

Each experiment is a self-contained probe with a **hypothesis, a runnable k6 / fault-injection
script, and a written result**. This is where the claims get earned.

| # | Experiment | Proves | Result so far |
|---|------------|--------|---------------|
| 01 | High booking concurrency | HPA scales the hot path; the pool keeps DB connections bounded | Scaled to **~28.8k bookings at 100% success** after tuning; latency degrades gracefully, no error cliff |
| 02 | Inventory contention | Many concurrent bookings for one scarce seat never oversell | **No oversell** — 400 racers on capacity 314 settle to exactly 314/314, 0 stuck |
| 03 | Duplicate messages / idempotency | At-least-once delivery + idempotent consumers = effectively-once | 106 redelivered events, **all skipped as duplicates**, zero state change |
| 04 | Consumer crash mid-saga | A killed consumer resumes with no loss and no double-processing | 1000 bookings, 2 payment pods killed mid-flight → **0 double charges**, 0 left in-flight |
| 05 | Payment timeout → compensation | A stalled payment times out and the saga compensates, returning stock | 20 stalls → 20 expiries, inventory **and** read models return to baseline |
| 06 | Dead-letter-queue recovery | A poison message parks; a recoverable one replays cleanly | Replay path implemented; scripted run pending |
| 07 | Read-model rebuild | The CQRS read side is fully derivable by replaying events | Rebuild works within retention; the run **surfaced the beyond-retention gap** and drove a resync design |

The interesting part isn't just the green checks — it's the **findings**. Experiment 07 failed
in a useful way (data aged out of Kafka retention), exposed a real gap, and produced the fix.
That is the kind of thing this lab is for.

## Architecture at a glance

```mermaid
flowchart TB
    user([User / Client])
    subgraph edge[Edge]
        gw[API Gateway]
        kc[(Keycloak · OIDC / JWT)]
    end
    subgraph apps[Services · database-per-service]
        usr[User]
        fl[Flight]
        ht[Hotel]
        inv[Inventory]
        cart[Travel Cart]
        bk[Booking]
        pay[Payment]
        srch[Search · CQRS]
    end
    kafka{{Apache Kafka · domain events}}
    psp[[Fake Payment Provider]]

    user --> gw
    gw --> usr & fl & ht & cart & bk & srch
    bk -.->|each service validates JWT| kc
    bk <-->|saga choreography| kafka
    inv <--> kafka
    pay <--> kafka
    srch <-->|read models| kafka
    pay --> psp
```

**Non-negotiable principles:** database per service (no cross-service joins or foreign keys) ·
no distributed transactions / 2PC — consistency via the **Saga pattern** · events preferred over
synchronous REST · every endpoint born from a contract · identity via Keycloak JWTs validated by
each service. The full diagrams and the reasoning (Architecture Decision Records) live in the
hub repo.

## How to use it

The whole point of Atlas is to **run the experiments on a real cluster** and _see_ the evidence
in Grafana. The [`atlas repo`](https://github.com/atlas-event-lab/atlas) is the single front door:

1. **Skim the architecture diagrams** — system context, the saga, the state machines (~10 min).
2. **Bootstrap a cluster.** One `terraform apply` for a trial-credit cluster (Civo / OKE), then
   one `bootstrap.sh`, and GitOps brings up the entire stack — the 8 services, Kafka, Postgres,
   Keycloak, autoscalers, and observability — wave by wave.
3. **Make your first booking and open the dashboards** — Grafana (RED metrics, Kafka, saga
   traces) and the Kafka UI.
4. **Run the experiments** — load-test it, replay duplicates, kill a consumer mid-saga, and watch
   it scale, heal, and never oversell or double-charge, live in Grafana.
5. **Read the ADRs** to see _why_ each decision was made.

> Just want to poke the API by hand? The hub repo also has a local Docker-Compose walkthrough —
> the experiments, though, need Kubernetes.

## Across the organization

- **[`atlas`](https://github.com/atlas-event-lab/atlas)** — the hub: what Atlas is, how it fits together, how to run
  it locally and deploy it to Kubernetes, and the experiments (with results). **Read this first.**
- **The services** — each an independent repo with its own CI:
  [booking-service](https://github.com/atlas-event-lab/atlas-booking-service),
  [payment-service](https://github.com/atlas-event-lab/atlas-payment-service),
  [inventory-service](https://github.com/atlas-event-lab/atlas-inventory-service),
  [search-service](https://github.com/atlas-event-lab/atlas-search-service),
  [flight-service](https://github.com/atlas-event-lab/atlas-flight-service),
  [hotel-service](https://github.com/atlas-event-lab/atlas-hotel-service),
  [user-service](https://github.com/atlas-event-lab/atlas-user-service),
  [travel-cart-service](https://github.com/atlas-event-lab/atlas-travel-cart-service).

## About

A learning project, not a commercial product — open, reproducible, and meant to be read, run,
broken, and improved. Contributions, corrections, and experiment proposals are welcome; see
[`CONTRIBUTING.md`](./../CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](./../CODE_OF_CONDUCT.md), and
[`SECURITY.md`](./../SECURITY.md). Distributed under the **[Apache License 2.0](./../LICENSE)**.
