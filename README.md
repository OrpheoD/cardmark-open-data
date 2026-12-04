# CARDMARK Open Data & Benchmark Methodology

[**CARDMARK**](https://cardmark.net/) is a free, zero-install, 1-second browser benchmark that measures smartphone CPU throughput in an intuitive unit: **how many 52-card poker decks a device can genuinely shuffle in one second** across all CPU cores using WebAssembly and Web Workers.

Over **2,000+ anonymous real-world runs across 195+ smartphone models** are aggregated into open leaderboards and live observatories under **CC BY 4.0**.

## Live Pages & Observatories

- **Run the 1-second test (40 languages):** https://cardmark.net/
- **Worldwide Smartphone Leaderboard:** https://cardmark.net/leaderboard/
- **Single-Core vs. Multi-Core & Scaling:** https://cardmark.net/single-core/
- **Real-World Mobile Browser Speed Comparison:** https://cardmark.net/browsers/
- **1-Second Smartphone CPU Health Check:** https://cardmark.net/phone-health/
- **Head-to-Head Model Comparisons:** https://cardmark.net/comparisons/
- **Embeddable Leaderboard Widget:** https://cardmark.net/widget

## Open Data API (CC BY 4.0)

Aggregated per-model averages, ranges, and rankings are available in JSON via the free open-data API:

- Documentation & free API key: https://cardmark.net/api/
- Attribution: link back to `https://cardmark.net` under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Benchmark Kernel Design

Every device executes the exact same WebAssembly workload:

1. **Unbiased Fisher–Yates shuffle** on a 52-byte deck (`0..51`).
2. **Zero modulo bias** via 32-bit rejection sampling (`threshold = (0u - bound) % bound`).
3. **Deterministic PRNG:** `xoshiro128**` (David Blackman & Sebastiano Vigna), bit-identical across Chrome, Safari, Firefox, and Samsung Internet.
4. **Anti-DCE verification:** per-deck FNV-1a digest across 5 fixed slots + 52-bit bitmask completeness check every 1,024 decks.
5. **Measurement protocol:** SHA-256 WASM integrity seal + warm-up + best of 3 consecutive 1-second windows with animations paused.

## Privacy

- No app installation, no account, no advertising trackers, no profiling cookies.
- Results are anonymous and statistically filtered for physical plausibility.

## License

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — CARDMARK (Adv Pro S.R.L., `ciao@cardmark.net`).
