# Tushar Bhendarkar

CTO at The AI Lab and primary author of the [Trust Identity Protocol](https://github.com/theailaborg/tip-protocol) core: a post-quantum federated trust layer for content provenance and identity on the open internet.

## Selected work on tip-protocol (primary author, 1,000+ commits, 150+ merged PRs)

- **29x faster ML-DSA-65 signing** (26ms to 0.9ms per sign): routed hedged signing through native OpenSSL by assembling the RFC 9881 expanded-key PKCS8 encoding for stored keys, while keeping deterministic signing on the pure-JS path to preserve consensus reproducibility. [The commit](https://github.com/theailaborg/tip-protocol/commit/c3b79d8)
- **20x faster ML-DSA-65 verify** on Node 24 via native OpenSSL, with noble fallback everywhere else, plus off-thread certificate verification through a worker pool
- **Federated DAG consensus engine, from scratch**: owner-chain sealing, dependency-ordered mempool draining, attested-head resync, snapshot resync for long-idle chains, persistence backpressure and fail-stop guards for burst load
- **Fixed a live production consensus halt** under burst load: sealers now chain onto a TTL-bounded pending owner head so a node commits a whole burst in one round, with self-healing stale-requeue and validation dedup
- **Full FIPS 203/204/205 stack** (ML-KEM, ML-DSA, SLH-DSA) running in production Node

Across the wider TIP ecosystem (~1,900 commits, 200+ merged PRs): content fingerprinting, verification-provider apps, mobile web app, and the browser extension.

Personal projects and open-source work: [@tushar-a-b](https://github.com/tushar-a-b)
