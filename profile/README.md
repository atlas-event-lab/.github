<!--
  ORGANIZATION PROFILE README.
  Placement: a PUBLIC repo named `.github` in the org, file at `profile/README.md`
  (path is literal: atlas-event-lab/.github → profile/README.md).
  GitHub renders this as the org landing page at github.com/atlas-event-lab.
  Keep it short — it's a teaser that funnels visitors to the hub repo. Set the real repo URL.
-->

<div align="center">

# 🌍 Atlas

**An open, event-driven distributed-systems learning laboratory.**

Learn Kafka, Event-Driven Architecture, the Saga pattern, CQRS and Kubernetes by running a
real travel-booking platform — one you can stand up, break on purpose, load-test, and deploy
to any cloud.

### 👉 Start here: **[`atlas`](https://github.com/atlas-event-lab/atlas)** — the central hub

_(architecture diagrams · quickstart · deployment runbook · experiments · decision records)_

</div>

---

**What you'll find across this organization**

- **[atlas-hub](https://github.com/atlas-event-lab/hub)** — the hub: what Atlas is, how it fits
  together, how to run it locally and deploy it to Kubernetes, and the resilience/scalability
  **experiments** (with results). **Read this first.**
- **The services** — each an independent repo: [booking-service](https://github.com/atlas-event-lab/atlas-booking-service),
  [payment-service](https://github.com/atlas-event-lab/atlas-payment-service), 
  [inventory-service](https://github.com/atlas-event-lab/atlas-inventory-service), 
  [search-service](https://github.com/atlas-event-lab/atlas-search-service),
  [flight-service](https://github.com/atlas-event-lab/atlas-flight-service), 
  [hotel-service](https://github.com/atlas-event-lab/atlas-hotel-service), 
  [user-service](https://github.com/atlas-event-lab/atlas-user-service),
  [travel-cart-service](https://github.com/atlas-event-lab/atlas-travel-cart-service).
- **[atlas-gitops](https://github.com/atlas-event-lab/atlas-gitops)** — Helm charts and
  deployment values.

**Why it's worth your time** — the hard guarantees are *demonstrated, not asserted*: no
oversell under contention, effectively-once processing over at-least-once delivery, saga
compensation, crash recovery with zero double charges, and event-sourced read-model rebuilds
— each with a reproducible experiment you can run yourself.

> Atlas is a learning project, not a commercial product. Open, reproducible, and meant to be
> read, run, broken, and improved. Apache-2.0.
