# Tushar Bhendarkar

Backend engineer at The AI Lab, building the [Trust Identity Protocol](https://github.com/theailaborg/tip-protocol): a post-quantum federated trust layer for content provenance and identity on the open internet.

## Selected work on tip-protocol (top contributor, 990+ commits)

- **29x faster ML-DSA-65 signing** (26ms to 0.9ms per sign): routed hedged signing through native OpenSSL by assembling the RFC 9881 expanded-key PKCS8 encoding for stored keys, while keeping deterministic signing on the pure-JS path to preserve consensus reproducibility. [The commit](https://github.com/theailaborg/tip-protocol/commit/c3b79d8)
- **20x faster ML-DSA-65 verify** on Node 24 via native OpenSSL, with noble fallback everywhere else, plus off-thread certificate verification through a worker pool
- **Federated DAG consensus hardening**: snapshot resync for long-idle chains, pre-verification at certificate import, persistence backpressure and fail-stop guards for burst load
- **Full FIPS 203/204/205 stack** (ML-KEM, ML-DSA, SLH-DSA) running in production Node

Across the wider TIP ecosystem (~1,900 commits): content fingerprinting, verification-provider apps, mobile web app, and the browser extension.

Personal projects and open-source work: [@tushar-a-b](https://github.com/tushar-a-b)
