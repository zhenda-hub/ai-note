## 模型部署

推理引擎按使用场景分为两类：**用户级部署**面向单机单用户，追求低门槛、隐私可控、单卡能跑；**服务器级部署**面向多用户并发访问，追求高吞吐与显存利用率。

ONNX（Open Neural Network Exchange）是深度学习模型的"通用格式"。常见推理方案：

| 方案 | 分类 | 定位 | 权重格式 | 16 GB 单卡能否运行 |
| --- | --- | --- | --- | --- |
| llama.cpp | 用户级部署 | 单机本地 | GGUF | 能跑 |
| Basalt | 用户级部署 | Blackwell 专用引擎 | `.basalt` pack | 视 pack 而定 |
| Strata | 用户级部署 | 跨品牌 GPU 引擎 | `.strata` pack / GGUF | 能跑 |
| vLLM | 服务器级部署 | 高并发 API 服务 | safetensors | 装不下 |
| SGLang | 服务器级部署 | 多请求前缀复用 | safetensors | 装不下 |

## 用户级部署（单机本地）

### llama.cpp + GGUF（单机本地）

单卡家用最省事又完全可控的方案，自带 OpenAI 兼容 `/v1` 与 Web UI。Ollama 底层也是它，只是多一层服务管理，KV 量化、Flash Attention 这类参数不好精确控制。vLLM 与 SGLang 需要 safetensors 原始权重（9B fp16 是 18 GB，16 GB 卡装不下），且优势都在多请求场景。

#### 实际运行配置

以 RTX 5060 Ti 16GB 跑 Qwen3.5-9B Q4_K_M 为例：

| 参数 | 取值 | 作用 |
| --- | --- | --- |
| `-m` | Q4_K_M 的 GGUF | 权重，约 5.61 GB |
| `--mmproj` | BF16 mmproj | 视觉投影层，约 0.9 GB |
| `-ngl 99` | 99 | 所有层放显存 |
| `-ctk`、`-ctv` | q4_0 | KV cache 量化到 4 bit，显存降到约四分之一 |
| `-c 98304` | 98304 | 上下文长度，必须与客户端 `contextWindow` 一致 |
| `-fa on` | 开 | Flash Attention |
| `-lm none` | 关 | 不用内置草稿模型 |
| `--reasoning off` | 关 | 不把思考过程写进输出 |
| `--jinja` | 开 | 使用 GGUF 内嵌对话模板 |
| `--alias local-vision` | 字符串 | 客户端调用的句柄，**不是模型真实名称** |
| `--port` | 18080 | 8080 常被 Hyper-V 保留端口段占用 |

#### 硬件与实测

| 项目 | 数值 |
| --- | --- |
| 显卡 | RTX 5060 Ti 16GB，448 GB/s |
| 权重 + mmproj | 5.61 GB + 0.9 GB |
| KV cache | 约 1.7 GB（98304 上下文，q4_0） |
| 显存合计 | 约 11.9 GB / 16.3 GB |
| 空上下文 | 生成 67.3 tok/s，prefill 1969 tok/s |
| 35k 上下文 | 生成 51.3 tok/s，prefill 1043 tok/s |

### Ollama / LM Studio

- **LM Studio**：图形界面工具，内置模型下载与对话，底层基于 llama.cpp 推理内核。
- **Ollama**：基于 llama.cpp 封装的命令行服务，使用更省事，但 KV cache 量化、Flash Attention 等底层参数不如直接调用 llama.cpp 精细。

Ollama 导入本地 GGUF 需要写 Modelfile（路径按实际位置替换）：

```txt
FROM /path/to/Qwen3-9B-Q4_K_M.gguf
PARAMETER num_ctx 8192
SYSTEM You are a helpful AI assistant.
```

```bash
ollama create qwen9b -f /path/to/qwen9b.modelfile
ollama run qwen9b
```

服务默认监听 `http://localhost:11434`，OpenAI 兼容接口地址为 `http://localhost:11434/v1`。

### Basalt（Blackwell 专用引擎）

只支持 Blackwell 架构（sm_120 / sm_121，如 RTX 50 系），使用专用 `.basalt` pack，不读取 GGUF。以 RTX 5060 Ti 16GB + 32GB 内存、131K 上下文运行 Qwen4 35B-A3B STQ 3.0bpw 为例，解码速度约 135 tok/s。依赖 cuBLAS 13，缺失时会静默退出（退出码 0、无报错输出）。

### Strata（跨品牌 GPU 引擎）

开源本地推理引擎，支持 RTX 20/30/40/50、AMD RX 7700–9070、Intel Arc（Linux）、Apple Silicon 等平台。除自有 `.strata` pack 外也能加载部分 GGUF，但仅限引擎已实现的模型架构与量化类型，支持的模型家族有限（如 Qwen3.6-35B-A3B、Qwen4-35B-A3B）。以 RTX 5060 Ti 16GB + 32GB 内存、131K 上下文运行 Qwen3.6-35B-A3B UD-IQ3_XXS 为例：默认 KV fp32 约 60 tok/s，加 `--set kv=q4_0` 后约 70.7 tok/s；同一文件在 llama.cpp 下约 87.3 tok/s。注意启动参数 `--kv q4_0` 不生效，需用 `--set kv=q4_0`。

## 服务器级部署（高并发 API 服务）

### vLLM（高并发 API 服务）

UC Berkeley 于 2023 年开源，核心解决 KV Cache 的显存管理问题。

#### 为什么需要它

传统推理为每个请求预分配固定大小的连续显存，造成三种浪费：

| 问题 | 说明 |
| --- | --- |
| 预分配浪费 | 序列短了，预留显存空着 |
| 无法扩展 | 序列变长必须重新分配整块 |
| 无法共享 | 请求之间的显存不能复用 |

#### 解决方案：PagedAttention

借鉴操作系统「虚拟内存 + 分页管理」，把 KV Cache 切成固定大小的 Block，按需分配。多个请求的 Block 都从同一个池里取，用完归还。

| 对比项 | 传统连续分配 | PagedAttention |
| --- | --- | --- |
| 分配方式 | 一次性预分配固定大小 | 按需分配 Block |
| 序列变长 | 重新分配整块 | 追加新 Block |
| 显存共享 | 不能 | 多请求共享 Block Pool |
| 显存浪费 | 碎片化严重 | 低 |

#### 性能对比

| 指标 | HuggingFace | vLLM | 提升 |
| --- | --- | --- | --- |
| 吞吐量 | 1x | 10 ~ 20x | 显著 |
| 显存利用率 | 约 60% | 约 95% | 显著 |
| 并发能力 | 弱 | 强 | 显著 |

#### 使用示例

```python
from vllm import LLM, SamplingParams

llm = LLM(model="meta-llama/Llama-2-7b-hf")
sampling_params = SamplingParams(temperature=0.8, top_p=0.95)

prompts = ["Hello, my name is", "The future of AI is"]
outputs = llm.generate(prompts, sampling_params)

for output in outputs:
    print(output.outputs[0].text)
```

#### 面试常问

| 问题 | 简答 |
| --- | --- |
| PagedAttention 核心思想？ | KV Cache 分块管理，类似 OS 虚拟内存分页 |
| 为什么吞吐量高？ | 连续批处理 + 显存高效利用 + 减少碎片 |
| 和 Flash Attention 区别？ | Flash Attention 优化计算；vLLM 优化显存管理 |
| 适用场景？ | 高并发 API 服务、多用户同时访问 |

### SGLang（多请求前缀复用）

UC Berkeley 与 LMSYS 开源。目标不是让单条请求更快，而是**让大量共享前缀的请求更快**。

#### 重复的 prefill

多轮对话、Agent 工具调用、few-shot 批量的开头一大段完全相同：同一套 system prompt、同一批工具定义、同样几个示例。传统做法每个请求重新 prefill 一遍，纯属浪费。

#### 解决方案：RadixAttention

把 KV Cache 组织成基数树，公共前缀在树里只存一份。

| 对比项 | HuggingFace | vLLM | SGLang |
| --- | --- | --- | --- |
| KV Cache 组织 | 连续内存 | 分页 Block 池 | 基数树 |
| 解决的问题 | 无优化 | 显存碎片、动态批处理 | 前缀复用 |
| 命中公共前缀 | 重新 prefill | 需显式开启 prefix caching | 自动复用，跳过 prefill |

差别在**自动**：vLLM 依赖块哈希对齐，SGLang 从树结构上天然支持任意长度公共前缀。

#### 启动服务

权重用 HuggingFace 格式（不是 GGUF），同样提供 OpenAI 兼容接口：

```bash
python -m sglang.launch_server \
    --model-path meta-llama/Llama-3.1-8B-Instruct \
    --port 30000 \
    --tp-size 1 \
    --mem-fraction-static 0.85 \
    --chunked-prefill-size 8192
```

| 参数 | 作用 |
| --- | --- |
| `--tp-size` | 张量并行的卡数 |
| `--mem-fraction-static` | 权重 + KV 池的显存占用上限 |
| `--chunked-prefill-size` | 单步 prefill 的 token 上限 |
| `--disable-radix-cache` | 关闭 RadixAttention（默认开启） |

#### 和 vLLM 怎么选

vLLM 胜在生态成熟、模型支持广；SGLang 胜在前缀复用与结构化输出。单条长请求速度接近，**差别只在请求之间是否共享前缀**——Agent、多轮对话、few-shot 选 SGLang，其余选 vLLM。

## 推理性能与优化

### 一条公式

> 单流生成速度上限 ≈ 显存带宽 ÷ 权重体积

生成时每吐一个 token 都要把全部权重从显存读一遍，所以瓶颈在带宽，不在算力。

| 硬件指标 | RTX 5060 Ti 16GB | 决定什么 |
| --- | --- | --- |
| 显存容量 | 16 GB | 装多大的模型和多长上下文 |
| 显存带宽 | 448 GB/s | 跑多快 |
| 算力 | 约 23 TFLOPS | 算不算得完 |

以 9B Q4_K_M（权重 5.61 GB）在 RTX 5060 Ti 16GB 上运行为例：`448 ÷ 5.61 = 79.8 tok/s` 是理论上限，实测 67.3，利用率 84%。每 token 搬数据 12.5 ms、算 0.8 ms，差 16 倍。

**prefill 为什么快 30 倍**：一次处理 500 个 token，权重只搬一次（12.5 ms），计算要 389 ms，瓶颈从带宽切换到算力。

### 判断瓶颈

算一下有效带宽就够：

> 有效带宽 = 速度 × 权重体积

`57.8 t/s × 5.61 GB = 324 GB/s`，占峰值 72% → 带宽受限。

| 有效带宽占峰值 | 判定 |
| --- | --- |
| 大于 70% | 带宽受限（喂不饱） |
| 40% ~ 70% | 两者都有影响 |
| 小于 40% | 算力受限，或没跑满 |

两个旁证，不用任何工具，换参数对比即可：

| 现象 | 结论 |
| --- | --- |
| 降量化后速度与体积成反比（Q4 69.4 / Q6 55.6，体积比 1.30 速度比 1.25） | 带宽受限 |
| 加并发总吞吐上升（4 路 105 t/s，单路 46.5） | 算力还有余量 |

!!! warning "别用 nvidia-smi 的 utilization.gpu 判断"
    `utilization.gpu` 只表示「有没有 kernel 在跑」，不是 SM 繁忙度，死等内存的 kernel 照样显示 100%。要看真实数据用 Nsight Compute 的 `sm__throughput` 与 `dram__throughput`。

### 多卡不能叠加带宽

NVLink 的 600 ~ 900 GB/s 只有 H100 / A100 有，**RTX 50 系全系和 4090 都没有**，消费卡只有 PCIe 5.0 的约 64 GB/s。llama.cpp 默认的 `--split-mode layer` 按层切分，同一时刻只有一张卡在算，带宽完全不叠加；`--split-mode row` 才接近张量并行，实测只有 1.2 ~ 1.6 倍。**要速度就换一张带宽更高的单卡。**

### 提速手段

| 手段 | 效果 | 说明 |
| --- | --- | --- |
| 换更高带宽的卡 | 线性提升 | 唯一有效的大幅手段 |
| 降低量化（Q4 → Q3/Q2） | +25% ~ 40% | 有质量损失，代码任务易出错 |
| 换更小的模型 | 成倍提升 | 能力下降一档 |
| 换推理引擎 | +5% ~ 15% | llama.cpp 已到 84%，没有大空间 |
| 投机解码 | 视卡而定 | 5060 Ti + 9B 实测**无收益** |
| 调 batch / ubatch | 只影响 prefill | 对生成零作用 |
| 多卡张量并行 | 1.2 ~ 1.6 倍 | PCIe 延迟吃掉大部分收益 |
