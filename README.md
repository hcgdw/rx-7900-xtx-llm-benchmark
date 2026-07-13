# RX 7900 XTX Local LLM Backend Benchmark: ROCm vs Vulkan vs Mesa/RADV

This report compares several llama.cpp backend stacks on a single AMD Radeon RX 7900 XTX 24GB GPU for long-context local LLM inference.

The focus is practical interactive use, not short synthetic peak throughput. The benchmark uses a long prompt, MTP/speculative decoding, a long generated output, and resource sampling.

All private hostnames, LAN addresses, local usernames, service ports, absolute filesystem paths, and exact private model filenames have been removed from this public version.

## Keywords

RX 7900 XTX LLM benchmark, AMD Radeon RX 7900 XTX llama.cpp, llama.cpp ROCm vs Vulkan, ROCm 7.2.4 llama.cpp, ROCm 7.13 preview, Mesa RADV 25.3.5, RADV Vulkan LLM inference, AMD Navi 31 gfx1100, Qwen 27B GGUF benchmark, GGUF MTP benchmark, speculative decoding llama.cpp, long context LLM benchmark, prefill speed, decode speed, rocWMMA RX 7900 XTX, Vulkan vs ROCm local LLM, AMD GPU local AI benchmark, Linux AMD LLM inference, llama.cpp TOP_K ROCm, 24GB VRAM local LLM.

## Summary

Main findings:

- ROCm has the fastest prompt prefill in this setup.
- Vulkan with a newer Mesa/RADV stack has the best end-to-end latency for long output.
- Upgrading Mesa/RADV matters much more than changing between the two tested llama.cpp Vulkan builds.
- rocWMMA was much slower for this workload on RX 7900 XTX and should not be enabled by default here.
- ROCm 7.13 preview did not outperform ROCm 7.2.4 in this test.

Best results in this test:

| Goal | Best Stack |
|---|---|
| Fastest prefill | ROCm 7.2.4, TOP_K fix, rocWMMA off |
| Fastest end-to-end run | Vulkan, Mesa/RADV 25.3.5, older llama.cpp build |
| Best Vulkan stack tested | Vulkan + Mesa/RADV 25.3.5 |
| Setting to avoid | ROCm + rocWMMA for this workload |

## Test System

| Component | Value |
|---|---|
| GPU | AMD Radeon RX 7900 XTX 24GB |
| GPU architecture | Navi 31 / gfx1100 |
| OS | Ubuntu Linux |
| Kernel family | Linux 6.8 series |
| ReBAR / SAM | Enabled |
| Model class | Qwen-family 27B GGUF MTP model |
| Quantization | Q4_K_M-style GGUF |
| Runtime | llama.cpp server |

Notes:

- The exact model filename is intentionally omitted.
- The original benchmark was performed on a single local workstation.
- The tested model and local service configuration are not included in this public report to avoid exposing private deployment details.

## Benchmark Methodology

All backend combinations were tested with the same workload:

| Parameter | Value |
|---|---:|
| Context size | 32k |
| Prompt tokens | 28,053 |
| Generated tokens | 2,000 |
| Speculative decoding | MTP / draft tokens = 3 |
| KV cache type | q8_0 / q8_0 |
| Flash Attention | Enabled |
| GPU layers | Full GPU offload |
| Parallel requests | 1 |
| Context checkpoints | 8 |
| Cache RAM limit | 8 GiB |
| Output mode | SSE streaming |
| Resource sampling interval | 0.5 seconds |

The benchmark recorded:

- Prompt processing speed
- Token generation speed
- Time to first token
- Total elapsed time
- Draft acceptance
- VRAM and GTT usage
- GPU busy percentage
- GPU power
- GPU temperature
- Fan speed
- System RAM and swap
- Process RSS and CPU
- Per-stream-event timing for the full 2,000-token output

This is intentionally closer to a real long-context assistant workload than a short `tg128`-only microbenchmark.

## Tested Backend Stacks

### ROCm

| Stack | Notes |
|---|---|
| ROCm 7.2.4 original build | Baseline ROCm build |
| ROCm 7.2.4 TOP_K fixed, rocWMMA off | Best ROCm result |
| ROCm 7.13 preview TOP_K fixed, rocWMMA off | Preview stack |
| ROCm 7.2.4 TOP_K fixed, rocWMMA on | rocWMMA test |
| ROCm 7.13 preview TOP_K fixed, rocWMMA on | rocWMMA test |

### Vulkan

| Stack | Notes |
|---|---|
| Vulkan, older llama.cpp build, system Mesa/RADV 23.2.1 | Baseline system Mesa |
| Vulkan, newer llama.cpp build, system Mesa/RADV 23.2.1 | Newer local build |
| Vulkan, older llama.cpp build, Mesa/RADV 25.3.5 | Best overall result |
| Vulkan, newer llama.cpp build, Mesa/RADV 25.3.5 | Newer local build |

The older llama.cpp Vulkan build was based on `b9947` / commit `3de7dd4c8`. The newer local build was only a few days newer and included local changes, so it should not be interpreted as a formal upstream release comparison.

## Results

| Backend Stack | Prefill tok/s | Decode tok/s | Total Time | TTFT | VRAM Peak | Avg Power | Peak Temp |
|---|---:|---:|---:|---:|---:|---:|---:|
| ROCm 7.2.4 original build | 711.4 | 40.2 | 89.43s | 39.66s | 18.35 GiB | 335.6 W | 64 C |
| ROCm 7.2.4 TOP_K fixed, rocWMMA off | 713.4 | 44.0 | 85.03s | 39.55s | 18.36 GiB | 335.1 W | 59 C |
| ROCm 7.13 preview, rocWMMA off | 709.0 | 41.3 | 88.17s | 39.79s | 18.35 GiB | 333.7 W | 60 C |
| ROCm 7.2.4 TOP_K fixed, rocWMMA on | 254.6 | 16.6 | 230.82s | 110.40s | 18.84 GiB | 286.4 W | 59 C |
| ROCm 7.13 preview, rocWMMA on | 259.1 | 17.3 | 224.22s | 108.47s | 18.82 GiB | 287.1 W | 59 C |
| Vulkan, older llama.cpp, Mesa/RADV 23.2.1 | 416.6 | 58.9 | 101.56s | 67.60s | 17.35 GiB | 327.1 W | 65 C |
| Vulkan, newer llama.cpp, Mesa/RADV 23.2.1 | 413.7 | 58.1 | 102.49s | 68.07s | 17.35 GiB | 329.0 W | 58 C |
| Vulkan, older llama.cpp, Mesa/RADV 25.3.5 | 635.5 | 60.3 | 77.56s | 44.39s | 17.35 GiB | 329.2 W | 59 C |
| Vulkan, newer llama.cpp, Mesa/RADV 25.3.5 | 631.9 | 57.9 | 79.19s | 44.64s | 17.35 GiB | 329.2 W | 59 C |

## Observations

### 1. ROCm has the fastest prefill

The best ROCm run reached `713.4 tok/s` prompt processing. That was the fastest prefill result in this test.

However, ROCm decode speed was much lower than Vulkan:

```text
ROCm 7.2.4 TOP_K fixed, rocWMMA off: 44.0 tok/s
Vulkan + Mesa/RADV 25.3.5:            57.9-60.3 tok/s
```

For short outputs after long prompts, ROCm can feel strong. For longer outputs, Vulkan can finish sooner.

### 2. Mesa/RADV version dominates Vulkan performance

The biggest Vulkan improvement came from Mesa/RADV:

```text
Vulkan + Mesa/RADV 23.2.1: 416.6 tok/s prefill
Vulkan + Mesa/RADV 25.3.5: 635.5 tok/s prefill
```

That is roughly a 52.5% prefill improvement in the older llama.cpp Vulkan build.

The newer llama.cpp Vulkan build was not faster in this test. With Mesa/RADV 25.3.5:

```text
older build: prefill 635.5 tok/s, decode 60.3 tok/s, total 77.56s
newer build: prefill 631.9 tok/s, decode 57.9 tok/s, total 79.19s
```

The difference is small, but the older build won in this workload.

### 3. rocWMMA should stay off for this setup

rocWMMA was dramatically slower in both ROCm stacks:

```text
ROCm 7.2.4, rocWMMA off: prefill 713.4, decode 44.0, total 85.03s
ROCm 7.2.4, rocWMMA on:  prefill 254.6, decode 16.6, total 230.82s
```

ROCm 7.13 preview showed the same pattern:

```text
ROCm 7.13, rocWMMA off: prefill 709.0, decode 41.3, total 88.17s
ROCm 7.13, rocWMMA on:  prefill 259.1, decode 17.3, total 224.22s
```

For this RX 7900 XTX long-context workload, rocWMMA is not a win.

### 4. ROCm 7.13 preview was not faster than ROCm 7.2.4

ROCm 7.13 preview did not improve the no-rocWMMA case:

```text
ROCm 7.2.4 no rocWMMA:  prefill 713.4, decode 44.0, total 85.03s
ROCm 7.13 no rocWMMA:   prefill 709.0, decode 41.3, total 88.17s
```

This may be because 7.13 here is a preview stack rather than a later stable production release.

## Version Timing

| Comparison | Older Date | Newer Date | Difference |
|---|---:|---:|---:|
| Mesa/RADV 23.2.1 -> Mesa/RADV 25.3.5 | 2023-09-28 | 2026-02-06 | 862 days |
| ROCm 7.13 preview -> ROCm 7.2.4 official | 2026-05-15 | 2026-05-29 | 14 days |
| llama.cpp b9947 -> newer local build | 2026-07-09 | 2026-07-13 | about 3.4 days |

This helps explain the results:

- Mesa/RADV changed by more than two years, so a large Vulkan improvement is plausible.
- The llama.cpp builds were only a few days apart, so a small difference is expected.
- ROCm 7.13 preview is not simply a much newer stable successor to ROCm 7.2.4.

## Recommended Configuration

For best end-to-end time in this specific long-output test:

```text
Vulkan + Mesa/RADV 25.3.5 + older llama.cpp Vulkan build
```

For fastest prompt prefill:

```text
ROCm 7.2.4 + TOP_K fix + rocWMMA off
```

Avoid for this workload:

```text
ROCm + rocWMMA
```

## Privacy Notes

This public report intentionally omits:

- Hostnames
- LAN IP addresses
- Local usernames
- Absolute filesystem paths
- Service ports
- Exact private model filename
- Raw logs containing local process commands
- Original machine-specific benchmark directory names

The reported numbers are preserved, but deployment-identifying details are removed.

## Limitations

- Each backend stack was tested with one long detailed run, not a multi-run average.
- The benchmark uses one 27B-class GGUF model and one workload shape.
- Results may differ for other model families, quantization formats, prompt lengths, and output lengths.
- ROCm 7.13 was tested as a preview stack.
- The newer llama.cpp build was a local build and should not be treated as an official release benchmark.

## References

- [llama.cpp llama-bench README](https://github.com/ggml-org/llama.cpp/blob/master/tools/llama-bench/README.md)
- [llama.cpp Vulkan performance discussion](https://github.com/ggml-org/llama.cpp/discussions/10879)
- [llama.cpp ROCm/HIP performance discussion](https://github.com/ggml-org/llama.cpp/discussions/15021)
- [ROCm vs Vulkan issue on RX 7900 XTX](https://github.com/ggml-org/llama.cpp/issues/20934)
- [Mesa 23.2.1 release notes](https://docs.mesa3d.org/relnotes/23.2.1.html)
- [Mesa 25.3.5 release notes](https://docs.mesa3d.org/relnotes/25.3.5.html)
- [ROCm 7.2.4 release](https://github.com/ROCm/ROCm/releases/tag/rocm-7.2.4)
- [TheRock 7.13 preview release](https://github.com/ROCm/TheRock/releases/tag/therock-7.13)
- [llama.cpp b9947 commit](https://github.com/ggml-org/llama.cpp/commit/3de7dd4c8f5d9806279249310b6c3db24a1a67ab)
