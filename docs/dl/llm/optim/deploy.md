## 模型部署

ONNX（Open Neural Network Exchange）是一种深度学习模型的"通用格式"。

常见的推理服务方案有 vLLM、Hugging Face Transformers 等。

### vLLM（高并发 API 服务）

vLLM 是一个高速大语言模型推理服务框架，由 UC Berkeley 于 2023 年开源。

#### 核心问题：为什么需要 vLLM

传统 LLM 推理的 KV Cache 痛点——每个请求都预分配固定大小的**连续显存**：

| 问题 | 说明 |
| --- | --- |
| 预分配浪费 | 序列短了，预留的显存空着不用 |
| 无法扩展 | 序列变长必须重新分配一块更大的 |
| 无法共享 | 不同请求之间的显存不能复用 |

#### vLLM 的解决方案：PagedAttention

借鉴操作系统「虚拟内存 + 分页管理」的思想，把 KV Cache 切成固定大小的 Block，按需分配。

| 对比项 | 传统连续分配 | PagedAttention 分页 |
| --- | --- | --- |
| 分配方式 | 一次性预分配固定大小 | 按需分配 Block |
| 序列变长 | 重新分配整块 | 追加新 Block |
| 显存共享 | 不能 | 多请求共享同一个 Block Pool |
| 显存浪费 | 高（碎片化严重） | 低 |

举例：Request 1 占用 Block B1、B2，Request 2 占用 Block B3、B4、B5，都从同一个 Block Pool 里取，用完归还。

#### 性能对比

| 指标 | HuggingFace | vLLM | 提升 |
| --- | --- | --- | --- |
| 吞吐量 | 1x | 10 ~ 20x | 显著 |
| 显存利用率 | 约 60% | 约 95% | 显著 |
| 并发能力 | 弱 | 强 | 显著 |

#### 简单使用示例

```python
from vllm import LLM, SamplingParams

# 初始化模型
llm = LLM(model="meta-llama/Llama-2-7b-hf")

# 生成参数
sampling_params = SamplingParams(temperature=0.8, top_p=0.95)

# 批量生成
prompts = ["Hello, my name is", "The future of AI is"]
outputs = llm.generate(prompts, sampling_params)

# 输出结果
for output in outputs:
    print(output.outputs[0].text)
```

#### 面试常问问题

| 问题 | 简答 |
| --- | --- |
| PagedAttention 核心思想？ | 将 KV Cache 分块管理，类似 OS 虚拟内存分页 |
| 为什么吞吐量高？ | 连续批处理 + 显存高效利用 + 减少碎片 |
| 和 Flash Attention 区别？ | Flash Attention 优化计算；vLLM 优化显存管理 |
| 适用场景？ | 高并发 API 服务、多用户同时访问 |

#### 关键技术点总结

| 组件 | 作用 |
| --- | --- |
| PagedAttention | 分页显存管理 |
| Continuous Batching | 动态批处理 |
| KV Cache 管理 | 高效内存复用 |

在大模型场景下，主要关注 VRAM（显存）和 RAM（内存）。VRAM 存储模型参数和计算数据，速度最快；RAM 可用于 CPU Offload 临时存储参数。vLLM 通过 PagedAttention 高效管理 VRAM，结合 CPU Offload 技术，可以在有限显存下运行更大模型。

---

### SGLang（多请求前缀复用）

SGLang 是 UC Berkeley 与 LMSYS 团队开源的推理框架，2024 年发布。它的核心目标不是"单条请求更快"，而是**让大量共享前缀的请求跑得更快**。

#### 核心问题：重复的 prefill

Agent、多轮对话、few-shot 这类场景有个共同特征：**每个请求的开头一大段是一样的**。

| 场景 | 重复的部分 |
| --- | --- |
| 多轮对话 | 同一段 system prompt + 历史对话 |
| Agent 工具调用 | 同一套 system prompt + 工具定义 |
| few-shot 提示 | 同样那几个示例 |
| 批量生成 | 同一个长上下文配不同问题 |

传统做法每个请求都重新 prefill 一遍这几千个 token。而 prefill 是最吃算力的阶段（见下文性能章节），重复做就是纯浪费。

#### 解决方案：RadixAttention

把 KV Cache 组织成**基数树（radix tree）**，公共前缀在树里只存一份：

| 对比项 | HuggingFace | vLLM（PagedAttention） | SGLang（RadixAttention） |
| --- | --- | --- | --- |
| KV Cache 组织 | 连续内存 | 分页 Block 池 | 基数树 |
| 解决什么 | 无优化 | 显存碎片、动态批处理 | 前缀复用 |
| 命中前缀时 | 重新 prefill | 需显式开启 prefix caching | 自动复用，命中即跳过 prefill |
| 淘汰策略 | 无 | LRU | LRU（按树的子树整体淘汰） |

关键差别是**自动**：vLLM 的前缀缓存要显式开启并依赖块哈希对齐，SGLang 从树结构上天然支持任意长度的公共前缀。

SGLang 另外提供前端 DSL，把"生成 → 解析 → 再生成"的控制流写在服务端，省掉客户端往返：

```python
import sglang as sgl

@sgl.function
def few_shot_qa(s, question):
    s += sgl.system("You are a helpful assistant.")
    s += sgl.user("What is the capital of France?")
    s += sgl.assistant("Paris.")
    s += sgl.user(question)
    s += sgl.assistant(sgl.gen("answer", max_tokens=256))
```

#### 启动服务

它同样提供 OpenAI 兼容接口，用 HuggingFace 格式的权重（不是 GGUF）：

```bash
python -m sglang.launch_server     --model-path meta-llama/Llama-3.1-8B-Instruct     --port 30000     --tp-size 1     --mem-fraction-static 0.85     --chunked-prefill-size 8192
```

| 参数 | 作用 |
| --- | --- |
| `--tp-size` | 张量并行的卡数 |
| `--mem-fraction-static` | 权重 + KV 池占用的显存比例上限 |
| `--chunked-prefill-size` | 单步 prefill 的 token 上限，控制长提示的延迟 |
| `--disable-radix-cache` | 关闭 RadixAttention（默认开启） |
| `--enable-cache-report` | 在返回的 `usage` 里报告命中了多少 cached token |

#### 和 vLLM 怎么选

| 维度 | vLLM | SGLang |
| --- | --- | --- |
| 强项 | 生态成熟、模型支持广、部署文档多 | 前缀复用、结构化输出（压缩 FSM 约束解码）、前端 DSL |
| 典型收益场景 | 高并发、请求之间无共同前缀 | Agent、多轮对话、few-shot、批量同上下文 |
| 权重格式 | safetensors | safetensors |
| 单请求低延迟 | 相当 | 相当 |

两者在单条长请求上速度接近，**差别只在"请求之间是否共享前缀"**。共享越多，SGLang 优势越大。

#### 为什么本机不用它

和 vLLM 同样的原因：需要 safetensors 原始权重，9B 的 fp16 是 18 GB，16 GB 的消费卡装不下，得先量化成 FP8 或 AWQ。而且它的收益前提是**多请求、共享前缀**，单用户单请求完全拿不到。

单机本地跑 GGUF，llama.cpp 是更简单的选择。

### llama.cpp + GGUF（单机本地）

家用单卡场景下，最省事又完全可控的方案是直接跑 llama.cpp 自带的 `llama-server`。它同时提供 OpenAI 兼容的 `/v1` 接口和自带的 Web UI。

#### 为什么不用其它方案

| 方案 | 不适合单卡 16GB 的理由 |
| --- | --- |
| Ollama | 底层也是 llama.cpp，多一层服务管理；KV 量化、Flash Attention 这类参数不好精确控制 |
| LM Studio / Ollama GUI | 可视化方便，但同样受限于图形界面暴露的选项 |
| vLLM | 需要 safetensors 原始权重（9B 的 fp16 是 18 GB，16 GB 卡装不下），Windows 支持差 |
| SGLang | 优势在 RadixAttention 的多请求前缀复用，单用户场景没有收益 |

**llama.cpp 的优势**：GGUF 量化格式最丰富（Q2 到 Q8 任选）、参数粒度最细、显存占用可精确控制、Windows 原生跑。

#### 实际运行配置

以 RTX 5060 Ti 16GB 跑 Qwen3.5-9B Q4_K_M 为例：

| 参数 | 取值 | 作用 |
| --- | --- | --- |
| `-m` | Q4_K_M 的 GGUF | 模型权重，约 5.61 GB |
| `--mmproj` | BF16 的 mmproj | 视觉投影层，让模型能看图，约 0.9 GB |
| `-ngl 99` | 99 | 所有层放显存，不留在 CPU |
| `-ctk q4_0`、`-ctv q4_0` | 4 bit | KV cache 量化，显存占用降到约四分之一 |
| `-c 98304` | 98304 | 上下文长度，必须和客户端的 `contextWindow` 完全一致 |
| `-fa on` | 开 | Flash Attention，减少长上下文显存与计算开销 |
| `-lm none` | 关闭 | 不用内置的草稿模型（投机解码） |
| `--reasoning off` | 关闭 | 不把思考过程写进输出 |
| `--jinja` | 开 | 使用 GGUF 内嵌的对话模板，而不是 llama.cpp 的简化模板 |
| `--alias local-vision` | 字符串 | 客户端调用时使用的模型名句柄，**不是模型的真实名称** |
| `--host`、`--port` | 127.0.0.1:18080 | 端口选 18080 是因为 8080 常被 Hyper-V 的保留端口段占用 |

#### 硬件与实测性能

| 项目 | 数值 |
| --- | --- |
| 显卡 | RTX 5060 Ti 16GB，448 GB/s |
| 权重 | 5.61 GB（Q4_K_M） |
| mmproj | 0.9 GB |
| KV cache | 约 1.7 GB（98304 上下文，q4_0 量化） |
| 显存占用合计 | 约 11.9 GB / 16.3 GB |
| 空上下文生成 | 67.3 tok/s |
| 35k 上下文生成 | 51.3 tok/s |
| 空上下文 prefill | 1969 tok/s |
| 35k 上下文 prefill | 1043 tok/s |

上下文越长，生成越慢——attention 需要从更大的 KV cache 里读数据。详见上一节「推理速度到底卡在哪」。

#### 启动与停止

用 `serve.ps1` 脚本管理，预设里已经写好了上面那套参数：

```powershell
cd ~/.agents/skills/custom/llamacpp-moe-tuning/scripts

.\serve.ps1 -Model 9b -Vision          # 启动
.\serve.ps1 -Model 9b -Vision -Force   # 强制重启
.\serve.ps1 -Status                    # 查看状态
.\serve.ps1 -Stop                      # 停止
```

脚本会用 `Start-Process` 拉起服务，然后轮询 `/health` 直到就绪再返回。

#### 客户端接入

任何支持 OpenAI 兼容协议的工具都能接：

| 客户端 | 配置项 | 值 |
| --- | --- | --- |
| simple-agent | `LLM_PROVIDER` | `local` |
| simple-agent | `base_url` | `http://127.0.0.1:18080/v1` |
| simple-agent | `api_key` | 任意非空字符串（llama.cpp 不校验） |
| simple-agent | `model` | `local-vision`（必须等于 `--alias`） |
| pi | `baseUrl` | `http://127.0.0.1:18080/v1` |
| pi | `contextWindow` | `98304`（必须等于 `-c`） |

#### 三个容易踩的坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 启动时 `CUDA error: shared object initialization failed` | CUDA JIT 编译缓存损坏，不是驱动问题也不是显存不够 | 删除 `%APPDATA%\NVIDIA\ComputeCache` 后重启，不要用 `CUDA_CACHE_DISABLE` 绕 |
| 客户端报 `exceeds the available context size` 的 400 | `contextWindow` 配置得比 `-c` 大 | 两边改成完全相同的数字 |
| 模型被问「你是什么模型」时自称 `local-vision` | `--alias` 是协议层句柄，被模型当成了自己的名字 | 在系统提示里显式注入模型的真实名称，不要让模型自己去查 |

---

## 推理性能与优化

### 三个硬件指标管三件不同的事

| 指标 | 你这张卡 | 决定什么 |
| --- | --- | --- |
| 显存容量 | 16 GB | 能装多大的模型和多长上下文（仓库大小） |
| 显存带宽 | 448 GB/s | 每秒能搬多少数据（传送带速度） |
| CUDA 算力 | 约 23 TFLOPS | 每秒能算多少次（工人数量） |

**容量决定能不能跑，带宽决定跑多快，算力决定算不算得完。** 单流生成通常卡在带宽。

### 核心公式

> 单流生成速度上限 ≈ 显存带宽 ÷ 权重体积

以 RTX 5060 Ti 16GB 跑 9B Q4_K_M（权重 5.61 GB）为例：

| 项目 | 计算 | 结果 |
| --- | --- | --- |
| 理论上限 | 448 GB/s ÷ 5.61 GB | 79.8 tok/s |
| 实测 | llama-bench tg128 | 67.3 tok/s |
| 带宽利用率 | 67.3 ÷ 79.8 | 84% |

原因是**每生成一个 token，必须把全部权重从显存读一遍**：

| 阶段 | 数据量 | 耗时 |
| --- | --- | --- |
| 搬数据 | 5.61 GB ÷ 448 GB/s | 12.5 ms |
| 做计算 | 17.9 GFLOP ÷ 23 TFLOPS | 0.8 ms |

搬运比计算慢 16 倍，所以一秒顶多 `1 / 0.0125` ≈ 80 个 token。

### 怎么判断自己是哪种瓶颈

**方法一：有效带宽法（最直接）**

> 有效带宽 = 速度 × 权重体积

实测 57.8 t/s × 5.61 GB = 324 GB/s，占峰值 448 GB/s 的 72%。

| 有效带宽占峰值 | 判定 |
| --- | --- |
| 大于 70% | 带宽受限（喂不饱） |
| 40% ~ 70% | 两者都有影响 |
| 小于 40% | 算力受限，或根本没跑满 |

**方法二：换量化，看速度是否与体积成反比**

| 量化 | 权重体积 | 速度 |
| --- | --- | --- |
| Q4_K_M | 4,861 MiB | 69.4 t/s |
| Q6_K | 6,307 MiB | 55.6 t/s |

体积比 1.30，速度比 1.25 —— 几乎完美反比。算力受限时换量化速度几乎不变（计算量没变），带宽受限时速度严格反比。

**方法三：算术强度（不用跑，纯算）**

| 项 | 数值 |
| --- | --- |
| LLM 生成阶段的算术强度 | 2 FLOP/byte（每个权重只用于一次乘加） |
| RTX 5060 Ti 的机器平衡点 | 23 TFLOPS ÷ 448 GB/s = 51 FLOP/byte |
| 差距 | 约 25 倍 |

机器能承受每个字节配 51 次计算，模型只配了 2 次 —— 算力有 25 倍是闲着的，全在等数据。

!!! warning "别用 nvidia-smi 的 utilization.gpu 判断"
    `utilization.gpu` 在 Windows 上的定义是「过去一个采样周期内有没有 kernel 在跑」，不是 SM 繁忙度。一个死等内存的 kernel 照样显示 100%。

    要看真实情况，用 Nsight Compute 的 `sm__throughput` 和 `dram__throughput`；日常判断用上面的「有效带宽法」就够了。

### 两种瓶颈的对照

| 特征 | 带宽受限（喂不饱） | 算力受限（算得慢） |
| --- | --- | --- |
| 有效带宽 | 大于 70% 峰值 | 小于 40% 峰值 |
| 显存控制器占用 | 高（70% ~ 85%） | 低 |
| 功耗 | 不到 TDP | 顶到 TDP |
| 增加并发 | 总吞吐明显上升 | 总吞吐不变 |
| 降低量化 | 速度按体积反比上升 | 速度几乎不变 |
| 典型场景 | 单流生成、长上下文 | 大 batch prefill、图像生成、训练 |

### 为什么 prefill 比生成快 30 倍

一次处理 500 个 token 时：

| 阶段 | 数据量 | 耗时 |
| --- | --- | --- |
| 搬数据（权重只搬一次） | 5.61 GB | 12.5 ms |
| 做计算 | 500 × 17.9 = 8,950 GFLOP | 389 ms |

每个 token 摊到的搬运成本只有 1/500，于是从带宽受限切换到算力受限。这就是 prefill 能跑 1969 t/s、生成只有 67 t/s 的原因。

### 多卡能叠加带宽吗

GPU 之间的互联带宽对比：

| 互联方式 | 带宽 | 说明 |
| --- | --- | --- |
| NVLink（H100 / A100） | 600 ~ 900 GB/s | 可接近线性扩展 |
| PCIe 5.0 x16 | 约 64 GB/s | 只有显存带宽的 1/7 |

**RTX 50 系全系没有 NVLink，4090 也没有** —— 消费卡只能走 PCIe。

**张量并行**把权重矩阵切分到多卡，理论上每张卡只搬一半数据、速度翻倍。但实际受限于两项：

| 切分方式 | 带宽是否叠加 | 说明 |
| --- | --- | --- |
| `--split-mode layer`（llama.cpp 默认） | 不叠加 | 按层切分，同一时刻只有一张卡在算；价值是显存加起来能装更大模型 |
| `--split-mode row`（接近张量并行） | 部分叠加 | 每层都要 all-reduce，PCIe 延迟吃掉收益，实测 1.2 ~ 1.6 倍 |

**结论：想要速度，换一张带宽更高的单卡，别指望多卡。** 想要显存容量，单卡大显存更划算。

### 提速手段的有效性

| 手段 | 效果 | 说明 |
| --- | --- | --- |
| 换更高带宽的卡 | 线性提升 | 唯一有效的大幅手段 |
| 降低量化（Q4 → Q3/Q2） | +25% ~ 40% | 有质量损失，代码任务容易出错 |
| 换更小的模型 | 成倍提升 | 能力下降一档 |
| 换推理引擎 | +5% ~ 15% | llama.cpp 已到 84%，没有大空间 |
| 投机解码 | 视卡而定 | 在 5060 Ti + 9B 上实测**无收益** |
| 调 batch / ubatch | 只影响 prefill | 对生成零作用 |
| 多卡张量并行 | 1.2 ~ 1.6 倍 | PCIe 延迟吃掉大部分收益 |

---
