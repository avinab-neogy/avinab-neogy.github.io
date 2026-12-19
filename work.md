## work

<!-- UNCOMMENT ONCE RESUME.PDF IS READY AND REMOVED FROM _config.yml EXCLUDE
[download resume (pdf)](/resume.pdf)
-->

### [ai-plans](<same-url-as-index.md>) — ml systems & alignment contributor
*jan 2026 – present | remote*
- prototyped post-training alignment pipelines (sft, dpo, grpo) and red-teaming/liability evaluation harnesses for open-weight models.
- profiled decode-stage memory bottlenecks and evaluated weight-only int4 quantization and kv-cache sizing trade-offs for qwen-class models on consumer gpus.

### [google summer of code](https://summerofcode.withgoogle.com/) (the r project) — systems contributor
*may 2025 – sep 2025 | remote*
- engineered a cross-platform dev container for r-core c development across macos, windows (wsl2 path mapping), and linux, optimising docker volume mounts for source-tree i/o.
- enabled interactive c-level debugging inside headless containers by compiling r from svn source with debug symbols (`-g -O0`) and valgrind instrumentation, configuring `SYS_PTRACE` permissions, and tunnelling lldb over devpod ssh gateways.
- automated revision-pinned svn builds and `make check` regression suites in bash, pairing builds with valgrind checks to catch memory leaks and invalid `SEXP` accesses across the r–c boundary.

### [forma.ai](https://www.forma.ai/) — operations data analyst
*jun 2024 – jan 2025 | pune, india*
- built automated, git-versioned python and sql validation pipelines for $10m+ fy25 enterprise commission runs (autodesk, datastax), enforcing scd type 2 territory history and immutable clawback ledgers.
- deployed median absolute deviation (mad) outlier detection to flag payout anomalies and polynomial/huber regression simulations to forecast commission liability on right-skewed sales data.

### [licious](https://www.licious.in/) — data analyst intern (return offer)
*jul 2023 – dec 2023 | bangalore, india*
- refactored denormalised snowflake views into star-schema fact/dimension tables during a qlik-to-tableau migration, preventing join fan-outs and cutting bi extract footprints.
- prototyped a multivariate xgboost demand forecasting model using order lags, weather signals, and kml delivery-zone features under strict out-of-time splits (-7.85% mae over historical baseline).

---

## education

- **bits pilani, k. k. birla goa campus** — b.e. in mechanical engineering (2024)