# a2taka

**Verification-first AI/ML systems, Rust performance tooling, Chromium-free Skia rendering, and zero-dependency MCP servers.**

I build, port, and benchmark AI/ML tools and decide what to keep by measurement—shipping reproducible test suites, numerical parity checks, and honest out-of-sample failure records.

---

## Featured Public Repositories (Pinned 6)

| Repository | Focus | Verified Highlights |
| --- | --- | --- |
| **[analogy-bench](https://github.com/a2taka-sourse/analogy-bench)** | Stateful Memory Compiler, Rust 4-bit Quantizer & MCP | Pure-`std` Rust TurboQuant (`7.876×` compression, `Recall@10 = 0.9380`, `290–510 µs`); `0/24` stale leaks (`35/35` tests); `84.4%` token savings; RMU 3B causal proof (`0.5568` vs Sonnet `0.5300`); stdio MCP + [Live UI](https://analogy-bench.onrender.com/) |
| **[skia-frames](https://github.com/a2taka-sourse/skia-frames)** | Chromium-free parallel 2D video renderer | 12-thread `@napi-rs/canvas` (Google Skia) workers in Node.js; rendered **8,858 transparent PNG frames in 4m57s** on 8 GB RAM with `IEND` integrity checks |
| **[escalation-ledger](https://github.com/a2taka-sourse/escalation-ledger)** | Crisis escalation model & audit MCP server | Calibrated on **216 historical crises** (ICB v16; log-lik `-81.84`, Brier `0.118`, AUC `0.71`); cross-source sanctions discrepancy ledger, CLI, and 4-tool stdio MCP server |
| **[telegraph-escrow](https://github.com/a2taka-sourse/telegraph-escrow)** | Pay-per-query EIP-191 escrow SDK & CLI | Lightweight `viem`-only escrow ledger ensuring failed paid API queries are not billed |
| **[parc2026-vla](https://github.com/a2taka-sourse/parc2026-vla)** | Robotics VLA (π0.5) LoRA & failure analysis | Solo entry in PARC2026 (LIBERO-Plus); Qualifier **151 / 411** (advanced to Finals), Final R1 147 / 174 + structured Track 3 retrospective |
| **[raiten-shogi](https://github.com/a2taka-sourse/raiten-shogi)** | Custom-variant Shogi & YaneuraOu NNUE | **禮天将棋（raiten）** — NNUE ported to YaneuraOu, **bit-exact across 9,112 positions** vs Fairy-Stockfish; `2–3×` NPS (`145W–55L`); v6 trained on **41.41M self-play positions** (`189W–111L`) |

---

## Additional Public, Testnet & Active Engineering

- **[geno-wiki-explorer](https://github.com/a2taka-sourse/geno-wiki-explorer)** & **[3D Globe Viewer](https://shikabaton.miraheze.org/wiki/3D%E3%83%93%E3%83%A5%E3%83%BC%E3%82%A2?view=globe&layer=elev)** — File-manager-style browser explorer for any MediaWiki, 1,334-article migration, and Three.js globe visualization for the collaborative world **下腦（geno）**, backed by coupled ExoPlaSim × Veros climate simulation (`0.792` GPCP land precipitation log-correlation).
- **BotGuard** *(Live Gno `onyx-1` Testnet: [r/g1vrctyvv7ueac95qjgevgwhgfv7lxehdm4rye4r/botguard](https://latest.testnets.gno.land/r/g1vrctyvv7ueac95qjgevgwhgfv7lxehdm4rye4r/botguard))* — Pure-Gno Realm (`6/6` tests) enforcing strategy pre-registration, trial-deflated E-Process gates, role separation, and Tombstone Ledger, paired with a live-exchange Python linter + 4-bit TurboQuant duplicate blocker.
- **mdtomovie** *(local)* — Deterministic Markdown-to-MP4 Skia engine with per-card MD5 incremental caching (**~58 fps at 1080p**, dual-character alpha rigs, `7/7` tests).
- **[VoiceCircuits](https://github.com/a2taka-sourse/VoiceCircuits)** & **yomi** — Rust AVX2 bit-sliced runtime for [Griffith](https://github.com/tsukushi-gate/Griffith) LUT logic circuits and [haqumei](https://github.com/o24s/haqumei) Japanese G2P: replaced ONNX Runtime in `"何"` prediction with an exact Rust truth table (`35.6 µs → 0.157 µs`, 0 mismatches across 20k tests) and evaluated Irodori-TTS 1-layer MLP via `vceval` (`1.76 µs/frame` 1T / `0.37 µs/frame` 6T = `55–259×` kernel speedup, `0/23,040` bit mismatches).
- **[sort_xplore](https://github.com/a2taka-sourse/sort_xplore)** — Combinatorial search & Lean 4 formal verification: Burnt Pancake full `n=10` exact table (`3,715,891,200` states, `D(10)=18`), `n=13` IDA* `38.8–40.1×` speedup, Pierre even-`n` witnesses up to `n=5000`, Ratliff–Rosenthal DP, and Sorting Networks AVX2/SAT toolkit.
- **TubeLab** *(local)* — Chrome MV3 extension + standalone Web Studio + stdio MCP server (`34/34` tests).
- **Style-Bert-VITS2** *(private)* — 6,989 clips (7.08h) Japanese speech dataset, Whisper CER evaluation, and 50% linear checkpoint merge (ep5+ep12).

---

## Competitions & Credentials

- **University of Tokyo (Matsuo–Iwasawa Lab)** — GCI 2026 Summer Advanced Certificate & **Competition High Score Award**; Intensive Course *Large Language Models 1* (2026) Certificate.
- **PARC2026 (AIRoA × UTokyo Matsuo–Iwasawa Lab)** — Solo entry; Qualifier 151 / 411 → Finals.
- **Kaggle Gemma 4 Developer Agent Competition (Dec 2026)** — E4B small-model track (`0.08` public; `173 / 358` pure small-model private cohort) with multi-turn tooling failure audit.

---

## Open-Source & Engineering Focus

- **AI Tooling & Verification:** Zero-dep stdio MCP servers, deterministic Vault/Markdown linters, and reproducible evaluation harnesses.
- **Rust & Systems:** Low-memory vector quantization (`std`-only 4-bit TurboQuant), AVX2 bit-sliced inference, and local GPU/VRAM orchestration.
- **3D, Media & Wiki:** Chromium-free Skia/FFmpeg 2D rendering pipelines, Blender Python (`bpy`), MediaWiki/Three.js tooling, and Japanese speech/G2P runtimes.

---

## 日本語サマリー

比較実験・数値検証・再現テストまで含めて実装する、検証重視のAI/ML・Rust・Skia・MCPエンジニアです。`analogy-bench`（Rust 4-bit量子化・Stateful Memory Compiler・MCPサーバー）、`skia-frames`（8GB RAMで透過PNG 8,858枚を4分57秒で並列描画）、`escalation-ledger` / `telegraph-escrow`、`BotGuard`（Gnoテストネット稼働中）、`raiten-shogi`（やねうら王NNUE移植・9,112局面一致）などを開発・公開しています。

Portfolio: [a2taka.is-a.dev](https://a2taka.is-a.dev)  
Contact: `contact@a2taka.is-a.dev`
