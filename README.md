![6700XT-Afterburner on AMD Radeon RX 6700 XT](assets/afterburner_banner.png)

# 6700XT-Afterburner

> [!NOTE]
> **Community & Transparency Note:** This repository, documentation, and benchmark suite were compiled and posted with AI assistance. The author (`6700XT`) is actively learning AI architecture, hardware limits, and local LLM benchmarking. Please treat all data, theories, and conclusions with healthy skepticism and verify against the raw logs in [`MEMORY/`](MEMORY/).

**Free speed on a 12 GB RX 6700 XT: up to `95.3 tok/s` (+32.5%) on 7B and `62.3 tok/s` (+67%) on 14B using stock speculative decoding—plus a real-world audit of why "96 MB Infinity Cache model surgery" failed on unseen tasks.**

---

## Plain-English Hook: Why Your Card Hits a Speed Wall (And How to Jump Over It)

When a single-user local AI writes text one token at a time, your **AMD Radeon RX 6700 XT** (`12 GB` GDDR6, `192-bit` bus, `~384 GB/s` peak bandwidth) spends almost all of its time reading model weights out of VRAM—not doing math. Even a fast `7B` model (`4.68 GB`) has to stream `4.68 GB` across that `384 GB/s` bus for **every single word**, capping speed around **`72 tok/s`** (and **`37.5 tok/s`** for a `14B` model).

**Speculative decoding** breaks that bottleneck without changing a single word of output:
- Pair your main **`7B` or `14B` model** ("the senior engineer") with a tiny **`0.5B` stock model** (`330 MB`, "the fast apprentice").
- Both fit easily inside `12 GB` VRAM at the same time (`~5.2 GB` combined for 7B, `~9.45 GB` for 14B).
- The tiny `0.5B` model drafts `2–3` likely tokens in a blink, and the `7B`/`14B` model checks all of them in **one single memory read** instead of three separate reads.
- **Exact same answers at `temp = 0`**, zero custom training, and **`+18%` to `+67%` faster generation**.

---

## Verified Benchmark Results (RX 6700 XT 12 GB — Vulkan)

All runs below executed via [`tools/benchmark_speculative_suite.py`](tools/benchmark_speculative_suite.py) (`--temp 0.0`, `-fa on`, `-ngl 99 -ngld 99`, `-c 2048`, `128` generated tokens, `llama.cpp` `b12374` Vulkan). Each row reports **1 untimed warmup + 3 timed trials** (mean and `[min, max]` spread) to guard against single-run noise. Raw JSON receipts live in [`MEMORY/BENCHMARK_RESULTS.json`](MEMORY/BENCHMARK_RESULTS.json).

### 7B (`Qwen2.5-Coder-7B Q4_K_M` + Stock `0.5B Q4_0` Drafter)

| Workload | Mode / Draft Length (`K`) | Mean Speed `[min, max]` | Time for 128 Tokens | Draft Acceptance | Speedup vs. Solo |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Structured JSON / Schema** | **Solo 7B Baseline**<br>Speculative (`K = 2`)<br>Speculative (`K = 3`)<br>Speculative (`K = 4`) | `71.9 t/s` `[71.8, 71.9]`<br>**`95.3 t/s` `[94.9, 95.6]`**<br>`92.9 t/s` `[92.1, 93.4]`<br>`93.8 t/s` `[93.0, 94.2]` | `1,771.8 ms`<br>**`1,330.2 ms`**<br>`1,366.9 ms`<br>`1,354.6 ms` | —<br>**`94.3%`**<br>`89.3%`<br>`92.6%` | `1.00×`<br>**`1.33× (+32.5%)`**<br>`1.29× (+29.2%)`<br>`1.30× (+30.5%)` |
| **Python Code** *(Quicksort)* | **Solo 7B Baseline**<br>Speculative (`K = 2`)<br>Speculative (`K = 3`)<br>Speculative (`K = 4`) | `72.0 t/s` `[71.9, 72.0]`<br>`84.5 t/s` `[84.4, 84.6]`<br>**`85.3 t/s` `[85.0, 85.5]`**<br>`73.8 t/s` `[73.1, 74.2]` | `1,779.6 ms`<br>`1,516.1 ms`<br>**`1,480.7 ms`**<br>`1,720.9 ms` | —<br>`77.0%`<br>**`78.8%`**<br>`66.7%` | `1.00×`<br>`1.17× (+17.4%)`<br>**`1.18× (+18.5%)`**<br>`1.03× (+2.5%)` |
| **Freeform Technical Reasoning** | **Solo 7B Baseline**<br>Speculative (`K = 2`)<br>Speculative (`K = 3`)<br>Speculative (`K = 4`) | `71.7 t/s` `[71.6, 71.8]`<br>**`74.7 t/s` `[74.6, 74.8]`**<br>`67.9 t/s` `[67.2, 68.3]`<br>`61.5 t/s` `[60.8, 62.1]` | `1,776.3 ms`<br>**`1,721.6 ms`**<br>`1,869.8 ms`<br>`2,063.4 ms` | —<br>**`61.9%`**<br>`55.6%`<br>`51.8%` | `1.00×`<br>**`1.04× (+4.2%)`**<br>`0.95× (-5.3%)`<br>`0.86× (-14.2%)` |

### 14B in 100% VRAM (`Qwen2.5-Coder-14B Q4_K_M` `8.37 GiB` + Stock `0.5B` `0.33 GiB`, `K = 3`)

Because larger models spend even more time waiting on VRAM reads, speculative decoding scales even better on `14B` (~`9.45 GiB` total inside `12 GB` VRAM; details in [`docs/14B_FULL_VRAM_SPECULATIVE.md`](docs/14B_FULL_VRAM_SPECULATIVE.md)):

| 14B Setup (RX 6700 XT 12 GB Vulkan) | JSON Speed (Acceptance) | Python Code Speed (Acceptance) | Speedup vs. Solo 14B | Real-World Verdict |
| :--- | :---: | :---: | :---: | :--- |
| **Solo 14B (`Q4_K_M`, 48L)** | `37.4 t/s` (—) | `37.5 t/s` (—) | `1.00×` | Baseline |
| **14B + Stock 24L `0.5B` (`K = 3`)** | **`62.3 t/s` (`88.5%`)** | **`60.9 t/s` (`85.0%`)** | **`1.67×` JSON / `1.62×` Code** | **Best everywhere** |
| **14B + Pruned/Healed 18L Draft (`K = 3`)** | `63.0 t/s` (`86.7%`) | `51.2 t/s` (`62.9%`) | `1.68×` / `1.37×` | Noticeably worse on code |
| **14B + Pruned/Healed 14L Draft (`K = 3`)** | `64.6 t/s` (`86.7%`)* | `43.7 t/s` (`46.5%`) | `1.73×`* / `1.17×` | *Overfit to calibration prompt |

*On general Python code, the **untouched stock 24-layer drafter beats the pruned 14-layer drafter by `+39.4%`** (`60.9` vs `43.7 t/s`).*

---

## What Failed: Why "96 MB Infinity Cache Surgery" Lost to Stock

We tested an exciting theory: if we chopped layers out of the `0.5B` drafter (`24L -> 14L`) and quantized it to `Q2_0` (`< 90 MB`), could it park inside the RX 6700 XT's **`96 MB` Infinity Cache** (`>1 TB/s` on-chip SRAM) and draft at insane speeds?

**Short answer: No—and we kept the full negative receipts so nobody wastes a weekend repeating it.**

1. **Zero-shot pruning collapsed immediately:** Cutting `10` middle layers dropped draft acceptance to `0%` (`Q2_0`) and `21.2%` (`Q4_0`).
2. **Distillation looked amazing on the test prompt, then collapsed on unseen code:** Healing the pruned 14-layer and looped 19-layer drafters ([`scripts/profile_layer_importance.py`](scripts/profile_layer_importance.py), [`scripts/heal_draft_model.py`](scripts/heal_draft_model.py)) hit `99.8 t/s` on calibration text—but on blind unseen tasks ([`tools/verify_blind_heldout.py`](tools/verify_blind_heldout.py): LRU cache, Dijkstra, Postgres CTEs), acceptance fell to **`32.1%–34.2%`** (`34.7–37.0 t/s`), losing even to running `14B` alone (`37.4 t/s`). Meanwhile, the **stock 24-layer `0.5B` drafter** held **`74.4%–85.6%`** (`55.0–56.6 t/s`) across every unseen domain.
3. **Why 90 MB didn't hit SRAM speeds ([`docs/INFINITY_CACHE_HARDWARE_MATRIX.md`](docs/INFINITY_CACHE_HARDWARE_MATRIX.md)):** The `90 MB` model topped out at **`895 t/s`** (`~80.5 GB/s`), far below the `384 GB/s` GDDR6 wire speed. At tiny sizes (`batch = 1`), Vulkan kernel launch and sync overhead—not memory bandwidth—is the ceiling.
4. **Dory-style looping didn't rescue pruning ([`docs/DORY_LOOPED_96MB_SURGERY.md`](docs/DORY_LOOPED_96MB_SURGERY.md)):** Re-looping layers `5..9` helped one training snippet (`49.3% -> 56.4%`) and zero unseen coding tasks (`32.1%`).

| Draft Model Variant | Calibration KL | Calibration Acc (JSON / Code) | Calibration Speed | Blind Unseen Acc | Blind Unseen Speed | Verdict |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Stock Untouched 24L (`Q4_0`)** | **`0.00`** | **`88.5% / 78.8%`** | **`95.3 / 85.3 t/s`** | **`74.4%–85.6%`** | **`55.0–56.6 t/s` (`1.51×`)** | **Recommended** |
| **Healed 18L (6L cut)** | `1.71` | `88.5% / 63.4%` | `96.7 / 77.3 t/s` | `57.1%` | `48.1 t/s` (`1.26×`) | Degraded |
| **Healed 14L (10L cut)** | `8.35` | `88.5% / 49.3%` | `99.8 / 67.9 t/s` | `34.2%` | `37.0 t/s` (`0.99×`) | Overfit (Failed) |
| **Dory-Looped 19L** | `6.78` | `85.8% / 56.4%` | `92.5 / 70.9 t/s` | `32.1%` | `34.7 t/s` (`0.93×`) | Overfit (Failed) |

*(Plus a quick tokenizer catch: pairing `Qwen3.6-35B-A3B` (`248k` vocab) with `Qwen2.5-0.5B` (`152k` vocab) fails in stock `llama.cpp` without runtime token-ID remapping via `draft_to_verifier_id.bin`.)*

---

## Larger Models & RAM Topology (27B / 35B Audit)

Full write-up in [`docs/PROJECT_9696XT_REPORT.md`](docs/PROJECT_9696XT_REPORT.md):
- **27B 100% in 12 GB VRAM:** `Qwen3.8-27B-IQ2_M` with built-in MTP speculation fits `65/65` layers in GDDR6 at **`22.26–22.61 tok/s`** (`24.25 t/s` JSON, `23.15–23.7 t/s` code, `160 ms` first token).
- **35B Sparse MoE Offload:** `Qwen3.6-35B-A3B UD-Q4_K_XL` streams only `~3.5 GB` active weights/token and hits **`16.78 tok/s`** on `32 GB` 2-DIMM DDR4 (`16.26 tok/s` on `64 GB` 2-DIMM).
- **2-DIMM vs. 4-DIMM RAM Speedup:** Running 2 single-rank sticks (`2×16 GB`) on a Ryzen 5 5600 beats 4 sticks by **`+23.0%`** on dense 27B hybrid offload (`7.54` vs `6.13 tok/s`); dual-rank `2×32 GB` runs `5.50 tok/s` with `38+ GB` free for `64K+` context.

---

## Built-In Windows Tools & Quick Start

Includes a zero-dependency local web telemetry dashboard (`http://127.0.0.1:8090`, [`Launch_Dashboard.bat`](Launch_Dashboard.bat)), `pi` coding agent launchers ([`Launch_Pi.bat`](Launch_Pi.bat), [`start_pi_afterburner.ps1`](start_pi_afterburner.ps1), [`scripts/launch_afterburner_pi.ps1`](scripts/launch_afterburner_pi.ps1)), server launcher ([`start_local_server.ps1`](start_local_server.ps1) supporting `qwen27b_vram`, `qwen27b`, `moe35b`, `speculative`, `speculative14b` at 64K context), and [`scripts/switch_audio_mode.ps1`](scripts/switch_audio_mode.ps1).

1. **Extract official Windows Vulkan `llama.cpp` binaries** into `bin/vulkan/`.
2. **Download verified stock models:**
   ```powershell
   python scripts/download_7b_verifier.py
   python scripts/download_base_draft.py
   ```
3. **Launch the dual-engine server:**
   ```powershell
   .\start_local_server.ps1 -Mode speculative -K 2
   ```
4. **Run the 3-trial benchmark suite:**
   ```powershell
   python tools/benchmark_speculative_suite.py --runs 3 --warmup 1
   ```

### Repository Map

- [`start_local_server.ps1`](start_local_server.ps1) · [`Launch_Dashboard.bat`](Launch_Dashboard.bat) · [`dashboard/`](dashboard/) — Windows server & browser control center ([`dashboard/server.py`](dashboard/server.py), [`dashboard/index.html`](dashboard/index.html))
- [`Launch_Pi.bat`](Launch_Pi.bat) · [`start_pi_afterburner.ps1`](start_pi_afterburner.ps1) · [`scripts/launch_afterburner_pi.ps1`](scripts/launch_afterburner_pi.ps1) — `pi` agent launchers
- [`tools/benchmark_speculative_suite.py`](tools/benchmark_speculative_suite.py) · [`tools/verify_blind_heldout.py`](tools/verify_blind_heldout.py) · [`tools/benchmark_14b_vram.py`](tools/benchmark_14b_vram.py) — Variance-controlled & blind held-out harnesses
- [`tools/llm_bridge_mcp.py`](tools/llm_bridge_mcp.py) · [`tools/test_local_tool_calling.py`](tools/test_local_tool_calling.py) · [`tests/test_dashboard_server.py`](tests/test_dashboard_server.py) — MCP bridge & harness tests
- [`scripts/vocab_prune.py`](scripts/vocab_prune.py) · [`scripts/layer_prune.py`](scripts/layer_prune.py) · [`scripts/profile_layer_importance.py`](scripts/profile_layer_importance.py) · [`scripts/heal_draft_model.py`](scripts/heal_draft_model.py) — Layer surgery scripts (archived negative result)
- [`docs/14B_FULL_VRAM_SPECULATIVE.md`](docs/14B_FULL_VRAM_SPECULATIVE.md) · [`docs/DORY_LOOPED_96MB_SURGERY.md`](docs/DORY_LOOPED_96MB_SURGERY.md) · [`docs/INFINITY_CACHE_HARDWARE_MATRIX.md`](docs/INFINITY_CACHE_HARDWARE_MATRIX.md) · [`docs/PROJECT_9696XT_REPORT.md`](docs/PROJECT_9696XT_REPORT.md) — Deep hardware reports
- [`MEMORY/`](MEMORY/) — Lab logbook ([`EXPERIMENT_LOG.md`](MEMORY/EXPERIMENT_LOG.md), [`LESSONS.md`](MEMORY/LESSONS.md), [`BENCHMARK_RESULTS.json`](MEMORY/BENCHMARK_RESULTS.json))

---

## The RX 6700 XT Local AI Suite

- **[6700xt-knowledge](https://github.com/6700xtdude-gif/6700xt-knowledge)** — The front-door field manual for running local LLMs on an RX 6700 XT on Windows 11
- **[Inkling-6700XT](https://github.com/6700xtdude-gif/Inkling-6700XT)** — Running Thinking Machines Lab's 26.5B looped MoE at 32K context (`14–19.4 tok/s`) on standard `llama.cpp`
- **[6700XT-Afterburner](https://github.com/6700xtdude-gif/6700XT-Afterburner)** — Speculative decoding up to `95.3 tok/s` (`+32.5%`) & Infinity Cache negative results *(this repo)*
- **[rx6700xt-bench-dashboard](https://github.com/6700xtdude-gif/rx6700xt-bench-dashboard)** — Live 4 Hz Windows GPU oscilloscope & benchmark cockpit (`Troglodyte` + `NeckBeard`)
- **[6700XT.cpp](https://github.com/6700xtdude-gif/6700XT.cpp)** — Custom C++20 + DirectX 12 + AVX2 engine for 360 GB-class MoEs
