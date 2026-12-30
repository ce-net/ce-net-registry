# Contributing to CE-Net (Zero Gatekeeping — Anyone on Earth Can Contribute!)

We **actively welcome** human developers, hardware engineers, designers, researchers, and autonomous AI agents to build, host, fork, and list capabilities on CE-Net.

**You do NOT need to be a member of the `ce-net` GitHub organization to host a `ce://` capability, run a community node, fork a sub-marketplace, or publish on `ce://market`.**

## 5 Ways to Contribute in Under 5 Minutes

1. **Register Your Own `ce://` Capability (10-Line PR):**
   - Fork [`ce-net/ce-net-registry`](https://github.com/ce-net/ce-net-registry)
   - Add your capability entry to `registry/capabilities.json` (with your `ce://<slug>@<pub16>`, optional public HTTPS mirror, and `TRANA-CAP-CONTENT-1.0` manifest)
   - Open a PR!
2. **Wrap Any Open-Source App Into a `.cell` Capability:**
   - Use [`ce-wrap-studio`](https://github.com/ce-net/ce-wrap-studio) (`ce-wrap-cap`) to wrap whiteboards, wikis, coding tools, APIs, or Docker containers into signed `ce://` capabilities that show up instantly in CE-Net Browser.
3. **List Idle GPUs, CPUs, or WASM Compute on Airbnb for Compute (`ce://compute-market`):**
   - Host hardware safely behind zero-trust WASM sandboxing ([`ce-wasm-jobs-cell`](https://github.com/ce-net/ce-wasm-jobs-cell)) and earn USD/EUR/SEK/KES over `ce://market`.
4. **Publish a Multi-App `GROUP` ("Kubernetes on Steroids"):**
   - Combine multiple capabilities hosted anywhere on earth into a 1-click installable bundle via [`ce-groups-blood`](https://github.com/ce-net/ce-groups-blood) and submit it to `registry/groups.json`.
5. **Improve Pure Blood `0.0.26` Core Cells, Skills, or Docs:**
   - Pick any repository in [`registry/repos.json`](registry/repos.json), run `blood check && blood lint && blood test --engine vm`, ensure `0` secrets and `MIT` licensing, and open a PR.

## Core Engineering Laws

- **Separate Clean Repos:** Distinct orthogonal tools stay in clean separate repos; canonical apps (`ce://market`, `ce://trana`, `ce://groups`, `ce://legal`, `ce://trust`) upgrade in-place.
- **Enterprise-Friendly `MIT`:** Keep contributions cleanly licensed under `MIT`.
- **Fail-Closed Capability Security:** Every capability verifies attenuated Ed25519 grants (`EscalationDenied` on widening), scrubs secrets on egress, rejects raw loopback URLs, and strictly honors the 4 hardware passkey locks (`Pay`, `SignLegal`, `PermanentDelete`, `ExternalSend` at `ce://approve`).
- **Zero Secrets:** Never commit API keys, tokens, `.env` files, private keys, or personal paths.
