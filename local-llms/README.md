# ⚡ Local LLM Run-times & Inference Engines

> Run powerful AI models privately on your own hardware — no cloud, no data sharing.

---

## Desktop & CLI Run-times

| Tool | Description | GPU Support | Open Source |
|---|---|---|---|
| [Ollama](https://ollama.com/) | Run Llama 3, Mistral, DeepSeek, Phi locally in one command | ✅ | ✅ Yes |
| [LM Studio](https://lmstudio.ai/) | Desktop GUI to discover, download and run local LLMs with OpenAI-compatible API | ✅ | No |
| [Jan](https://jan.ai/) | Open-source offline ChatGPT alternative with local model management | ✅ | ✅ Yes |
| [GPT4All](https://www.nomic.ai/gpt4all) | Privacy-focused local LLMs on CPU with a simple desktop app | Partial | ✅ Yes |
| [AnythingLLM](https://useanything.com/) | All-in-one local AI app: chat, RAG, agents, and tool use — runs fully offline | ✅ | ✅ Yes |

## High-Performance Inference Engines

| Tool | Description | Best For |
|---|---|---|
| [vLLM](https://docs.vllm.ai/) | High-throughput LLM serving using PagedAttention — fastest GPU inference | Multi-GPU serving |
| [llama.cpp](https://github.com/ggerganov/llama.cpp) | C/C++ LLM inference with GGUF quantization — runs on CPU and GPU with no dependencies | CPU inference |
| [SGLang](https://github.com/sgl-project/sglang) | Fast serving framework for structured generation and multi-turn reasoning | Structured outputs |
| [ExLlamaV2](https://github.com/turboderp/exllamav2) | Highly optimized inference for GPTQ quantized models on NVIDIA GPUs | High-speed GPU |
| [MLC LLM](https://llm.mlc.ai/) | Universal LLM deployment across GPU, CPU, mobile, and browser via WebGPU | Cross-platform |
| [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | NVIDIA's optimized inference library for LLMs using TensorRT | NVIDIA GPUs |

## Model Formats & Quantization

| Format / Tool | Description |
|---|---|
| [GGUF (llama.cpp)](https://github.com/ggerganov/ggml) | Most popular quantized model format — works on CPU and GPU |
| [GPTQ](https://github.com/AutoGPTQ/AutoGPTQ) | GPU-based post-training quantization — reduces model size with minimal accuracy loss |
| [AWQ](https://github.com/mit-han-lab/llm-awq) | Activation-aware Weight Quantization — state-of-the-art 4-bit quantization |
| [bitsandbytes](https://github.com/TimDettmers/bitsandbytes) | 4-bit and 8-bit quantization library integrated with HuggingFace Transformers |

## Popular Open Models to Run Locally

| Model | Creator | Best Use |
|---|---|---|
| [Llama 3.3](https://www.llama.com/) | Meta | General purpose, coding, chat |
| [Mistral / Mixtral](https://mistral.ai/) | Mistral AI | Efficient coding and reasoning |
| [DeepSeek-R1](https://www.deepseek.com/) | DeepSeek | Advanced reasoning and math |
| [Phi-4](https://huggingface.co/microsoft/phi-4) | Microsoft | Small but powerful — runs on laptops |
| [Gemma 3](https://ai.google.dev/gemma) | Google DeepMind | Lightweight, multilingual |
| [Qwen 2.5-Coder](https://qwen.readthedocs.io/) | Alibaba | Code generation and completion |

---

## Resources

- [HuggingFace Model Hub](https://huggingface.co/models) – Download thousands of open-source models
- [Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) – Compare open models on benchmarks
- [TheBloke on HuggingFace](https://huggingface.co/TheBloke) – Pre-quantized GGUF/GPTQ models ready to run locally
