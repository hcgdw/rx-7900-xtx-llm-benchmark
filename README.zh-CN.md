# RX 7900 XTX 本地大模型后端测试：ROCm vs Vulkan vs Mesa/RADV

这份报告比较了单张 AMD Radeon RX 7900 XTX 24GB 显卡在 llama.cpp 本地长上下文推理中的几个后端组合。

重点不是短 prompt 的理论峰值，而是接近真实助手使用的长上下文场景：长 prompt、MTP/推测解码、较长输出，以及运行过程中的资源采样。

这个公开版本已经移除了私有主机名、局域网地址、本地用户名、服务端口、绝对路径和精确的私有模型文件名。

## 搜索关键词

RX 7900 XTX 大模型测试，AMD 7900 XTX llama.cpp，llama.cpp ROCm Vulkan 对比，ROCm 7.2.4 llama.cpp，ROCm 7.13 preview，Mesa RADV 25.3.5，RADV Vulkan LLM 推理，AMD Navi 31 gfx1100，Qwen 27B GGUF 测试，GGUF MTP 测试，llama.cpp 推测解码，长上下文 LLM benchmark，prefill 速度，decode 速度，rocWMMA RX 7900 XTX，Vulkan vs ROCm 本地大模型，AMD 显卡本地 AI 测试，Linux AMD LLM 推理，llama.cpp TOP_K ROCm，24GB 显存本地大模型。

English keywords: RX 7900 XTX LLM benchmark, AMD Radeon RX 7900 XTX llama.cpp, llama.cpp ROCm vs Vulkan, ROCm 7.2.4 llama.cpp, ROCm 7.13 preview, Mesa RADV 25.3.5, RADV Vulkan LLM inference, AMD Navi 31 gfx1100, Qwen 27B GGUF benchmark, GGUF MTP benchmark, speculative decoding llama.cpp, long context LLM benchmark, prefill speed, decode speed, rocWMMA RX 7900 XTX, Vulkan vs ROCm local LLM, AMD GPU local AI benchmark, Linux AMD LLM inference.

## 摘要

主要结论：

- ROCm 在这个配置下有最快的 prompt prefill。
- 使用新版 Mesa/RADV 的 Vulkan，在长输出场景中端到端耗时最好。
- 对 Vulkan 来说，升级 Mesa/RADV 的影响明显大于更换这两版 llama.cpp Vulkan 构建。
- 在 RX 7900 XTX 的这个工作负载里，rocWMMA 明显变慢，不建议默认开启。
- ROCm 7.13 preview 在这次测试中没有超过 ROCm 7.2.4。

本次测试中的最佳结果：

| 目标 | 最佳组合 |
|---|---|
| 最快 prefill | ROCm 7.2.4，TOP_K 修复，rocWMMA 关闭 |
| 最快端到端完成 | Vulkan，Mesa/RADV 25.3.5，较旧 llama.cpp Vulkan 构建 |
| 最好的 Vulkan 组合 | Vulkan + Mesa/RADV 25.3.5 |
| 建议避免 | 这个工作负载下的 ROCm + rocWMMA |

## 测试系统

| 组件 | 配置 |
|---|---|
| GPU | AMD Radeon RX 7900 XTX 24GB |
| GPU 架构 | Navi 31 / gfx1100 |
| 操作系统 | Ubuntu Linux |
| Kernel 系列 | Linux 6.8 系列 |
| ReBAR / SAM | 已开启 |
| 模型类别 | Qwen 系 27B GGUF MTP 模型 |
| 量化 | Q4_K_M 风格 GGUF |
| 运行时 | llama.cpp server |

说明：

- 精确模型文件名有意省略。
- 原始测试在单台本地工作站上完成。
- 为避免暴露私有部署细节，本公开报告不包含具体本地服务配置。

## 测试方法

所有后端组合都使用同一套负载：

| 参数 | 值 |
|---|---:|
| 上下文大小 | 32k |
| Prompt tokens | 28,053 |
| 输出 tokens | 2,000 |
| 推测解码 | MTP / draft tokens = 3 |
| KV cache 类型 | q8_0 / q8_0 |
| Flash Attention | 开启 |
| GPU layers | 全部 GPU offload |
| 并发请求 | 1 |
| Context checkpoints | 8 |
| Cache RAM 限制 | 8 GiB |
| 输出模式 | SSE streaming |
| 资源采样间隔 | 0.5 秒 |

记录指标包括：

- Prompt 处理速度
- Token 输出速度
- 首 token 延迟
- 总耗时
- Draft 接受情况
- VRAM 与 GTT 使用量
- GPU busy 百分比
- GPU 功耗
- GPU 温度
- 风扇速度
- 系统 RAM 与 swap
- 进程 RSS 与 CPU
- 完整 2,000 token 输出过程中的每个流式事件时间

这个测试更接近真实长上下文助手负载，而不是只测短 `tg128` 的微基准。

## 测试的后端组合

### ROCm

| 组合 | 说明 |
|---|---|
| ROCm 7.2.4 original build | ROCm 基线构建 |
| ROCm 7.2.4 TOP_K fixed, rocWMMA off | 最好的 ROCm 结果 |
| ROCm 7.13 preview TOP_K fixed, rocWMMA off | Preview stack |
| ROCm 7.2.4 TOP_K fixed, rocWMMA on | rocWMMA 测试 |
| ROCm 7.13 preview TOP_K fixed, rocWMMA on | rocWMMA 测试 |

### Vulkan

| 组合 | 说明 |
|---|---|
| Vulkan, older llama.cpp build, system Mesa/RADV 23.2.1 | 系统 Mesa 基线 |
| Vulkan, newer llama.cpp build, system Mesa/RADV 23.2.1 | 较新的本地构建 |
| Vulkan, older llama.cpp build, Mesa/RADV 25.3.5 | 本次最佳整体结果 |
| Vulkan, newer llama.cpp build, Mesa/RADV 25.3.5 | 较新的本地构建 |

较旧的 llama.cpp Vulkan 构建基于 `b9947` / commit `3de7dd4c8`。较新的本地构建只晚了几天，并且包含本地改动，所以不应把它当作正式的上游版本对比。

## 结果

| 后端组合 | Prefill tok/s | Decode tok/s | 总耗时 | TTFT | VRAM 峰值 | 平均功耗 | 最高温度 |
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

## 观察

### 1. ROCm 的 prefill 最快

最好的 ROCm 结果达到了 `713.4 tok/s` 的 prompt 处理速度，是本次测试中最快的 prefill。

但是 ROCm 的 decode 速度低于 Vulkan：

```text
ROCm 7.2.4 TOP_K fixed, rocWMMA off: 44.0 tok/s
Vulkan + Mesa/RADV 25.3.5:            57.9-60.3 tok/s
```

如果是长 prompt 后短输出，ROCm 可能体感很强；如果输出较长，Vulkan 可能更早完成。

### 2. Mesa/RADV 版本主导 Vulkan 性能

Vulkan 最大的提升来自 Mesa/RADV：

```text
Vulkan + Mesa/RADV 23.2.1: 416.6 tok/s prefill
Vulkan + Mesa/RADV 25.3.5: 635.5 tok/s prefill
```

在较旧的 llama.cpp Vulkan 构建中，这大约是 52.5% 的 prefill 提升。

较新的 llama.cpp Vulkan 构建在这次测试中没有更快。使用 Mesa/RADV 25.3.5 时：

```text
older build: prefill 635.5 tok/s, decode 60.3 tok/s, total 77.56s
newer build: prefill 631.9 tok/s, decode 57.9 tok/s, total 79.19s
```

差距不大，但在这个负载里较旧构建胜出。

### 3. rocWMMA 在这个配置下应关闭

rocWMMA 在两个 ROCm 组合里都明显更慢：

```text
ROCm 7.2.4, rocWMMA off: prefill 713.4, decode 44.0, total 85.03s
ROCm 7.2.4, rocWMMA on:  prefill 254.6, decode 16.6, total 230.82s
```

ROCm 7.13 preview 也呈现同样模式：

```text
ROCm 7.13, rocWMMA off: prefill 709.0, decode 41.3, total 88.17s
ROCm 7.13, rocWMMA on:  prefill 259.1, decode 17.3, total 224.22s
```

对这张 RX 7900 XTX 的长上下文负载来说，rocWMMA 不是收益项。

### 4. ROCm 7.13 preview 没有快过 ROCm 7.2.4

ROCm 7.13 preview 没有提升关闭 rocWMMA 的情况：

```text
ROCm 7.2.4 no rocWMMA:  prefill 713.4, decode 44.0, total 85.03s
ROCm 7.13 no rocWMMA:   prefill 709.0, decode 41.3, total 88.17s
```

这可能和这里测试的是 preview stack，而不是后续稳定生产版本有关。

## 版本时间差

| 对比 | 较旧日期 | 较新日期 | 间隔 |
|---|---:|---:|---:|
| Mesa/RADV 23.2.1 -> Mesa/RADV 25.3.5 | 2023-09-28 | 2026-02-06 | 862 天 |
| ROCm 7.13 preview -> ROCm 7.2.4 official | 2026-05-15 | 2026-05-29 | 14 天 |
| llama.cpp b9947 -> newer local build | 2026-07-09 | 2026-07-13 | 约 3.4 天 |

这解释了为什么：

- Mesa/RADV 跨了两年多，Vulkan 大幅提升是合理的。
- 两个 llama.cpp 构建只差几天，所以差距小是合理的。
- ROCm 7.13 preview 不能简单理解成比 ROCm 7.2.4 更新很多的稳定后继版本。

## 推荐配置

如果追求这个长输出测试中的最佳端到端耗时：

```text
Vulkan + Mesa/RADV 25.3.5 + older llama.cpp Vulkan build
```

如果追求最快 prompt prefill：

```text
ROCm 7.2.4 + TOP_K fix + rocWMMA off
```

这个工作负载下建议避免：

```text
ROCm + rocWMMA
```

## 隐私说明

这个公开报告有意省略：

- 主机名
- 局域网 IP 地址
- 本地用户名
- 绝对文件路径
- 服务端口
- 精确私有模型文件名
- 包含本地进程命令的原始日志
- 原始机器相关的 benchmark 目录名

报告保留了测试数字，但移除了可识别部署环境的细节。

## 局限

- 每个后端组合只做了一次长详细测试，不是多次平均。
- 测试只覆盖一个 27B 级 GGUF 模型和一种负载形态。
- 其他模型家族、量化格式、prompt 长度和输出长度可能得到不同结果。
- ROCm 7.13 是以 preview stack 形式测试。
- 较新的 llama.cpp 构建是本地构建，不应视为正式 release benchmark。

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
