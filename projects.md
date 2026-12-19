## projects

- **[baremetal-gpt2-triton](https://github.com/avinab-neogy)** *(in progress)* — zero-framework gpt-2 inference engine in pytorch and triton targeting a 6 gb rtx 3060. covers raw state-dict ingestion, memory coalescing and stride audits, fused triton rmsnorm kernels, and paged kv-cache allocation.
  <!-- DEC 31 UPDATE: add measured tok/s, unfused vs fused rmsnorm latency (us), and achieved gb/s vs 336 gb/s peak -->

## open source

- **[r-dev-env (gsoc '25 — the r project)](https://github.com/avinab-neogy)** — cross-platform containerised c/r development environment enabling interactive lldb debugging (`SYS_PTRACE` + devpod ssh port forwarding), valgrind instrumentation, and automated svn `make check` builds across linux, macos, and wsl2.
- **[opentelemetry-python #5438](https://github.com/open-telemetry/opentelemetry-python/pull/5438)** — upstream contribution to the python observability sdk.

## fundamentals

- **[makemore](/makemore/)** — character-level language models (bigram, mlp, batchnorm internals) implemented from scratch in pytorch.
- **[scalar-autograd](https://github.com/avinab-neogy/tinygrad)** — scalar autograd engine extending [micrograd](https://github.com/karpathy/micrograd) with relu, softmax, and a pytorch-like neural net api.

<!--
## paper implementations
uncomment once standalone paper re-implementations (e.g. flashattention, speculative decoding, awq) are pushed
-->