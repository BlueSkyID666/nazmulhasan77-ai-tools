# 🎯 LLM Fine-Tuning & Training Frameworks

> Tools and frameworks for adapting, fine-tuning, and aligning large language models with custom datasets and preferences.

---

## Fine-Tuning Frameworks & Trainers

| Tool | Description | License | Open Source |
|---|---|---|---|
| [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) | YAML-configured framework for full, LoRA, QLoRA, and distributed post-training of large language models | Apache 2.0 | ✅ Yes |
| [LitGPT](https://github.com/Lightning-AI/litgpt) | PyTorch library providing model implementations and YAML recipes to pretrain, fine-tune, and deploy 20+ LLMs | Apache 2.0 | ✅ Yes |
| [LLaMA-Factory](https://github.com/hiyouga/LlamaFactory) | Unified CLI and Gradio web UI framework supporting SFT, LoRA, QLoRA, and RLHF fine-tuning across 100+ language models | Apache 2.0 | ✅ Yes |
| [TRL](https://github.com/huggingface/trl) | Hugging Face library for post-training foundation models using supervised fine-tuning, DPO, PPO, and GRPO trainers | Apache 2.0 | ✅ Yes |
| [Unsloth](https://github.com/unslothai/unsloth) | Memory-efficient fine-tuning framework and desktop app for training LLMs and multimodal models with LoRA, QLoRA, and RL | Apache 2.0 | ✅ Yes |

## Parameter-Efficient Fine-Tuning (PEFT) & Quantized Training

| Tool | Description | License | Open Source |
|---|---|---|---|
| [bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes) | PyTorch library providing 8-bit optimizers and 4-bit/8-bit quantization primitives for QLoRA fine-tuning | MIT | ✅ Yes |
| [Liger-Kernel](https://github.com/linkedin/Liger-Kernel) | Collection of Triton kernels for LLM training and post-training losses that reduce memory usage and increase throughput | BSD 2-Clause | ✅ Yes |
| [PEFT](https://github.com/huggingface/peft) | Hugging Face library implementing parameter-efficient adaptation methods including LoRA, prefix tuning, and prompt tuning | Apache 2.0 | ✅ Yes |

## Alignment & Preference Optimization

| Tool | Description | License | Open Source |
|---|---|---|---|
| [Alignment Handbook](https://github.com/huggingface/alignment-handbook) | Collection of reproducible training recipes and configurations for aligning language models with DPO, ORPO, and RLHF | Apache 2.0 | ✅ Yes |
| [open-instruct](https://github.com/allenai/open-instruct) | AllenAI codebase for instruction tuning, preference fine-tuning (DPO), and reinforcement learning with verifiable rewards (RLVR) | Apache 2.0 | ✅ Yes |
| [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) | Distributed RLHF framework built on Ray, vLLM, and DeepSpeed supporting PPO, GRPO, REINFORCE++, and multimodal RL | Apache 2.0 | ✅ Yes |
| [verl](https://github.com/verl-project/verl) | Distributed reinforcement learning training library implementing the HybridFlow framework for LLM post-training | Apache 2.0 | ✅ Yes |

## No-Code / Hosted & Local Fine-Tuning

| Tool | Description | License | Open Source |
|---|---|---|---|
| [H2O LLM Studio](https://github.com/h2oai/h2o-llmstudio) | No-code graphical user interface and CLI framework for fine-tuning, evaluating, and exporting large language models | Apache 2.0 | ✅ Yes |
| [Kiln](https://github.com/Kiln-AI/Kiln) | Free desktop workbench and MIT-licensed Python library supporting zero-code fine-tuning, synthetic data, and evaluations | MIT | No |
| [MLX-LM](https://github.com/ml-explore/mlx-lm) | Python package for LoRA and full fine-tuning of quantized and open-weight LLMs on Apple silicon using MLX | MIT | ✅ Yes |

## Fine-Tuning Datasets & Data Tools

| Tool | Description | License | Open Source |
|---|---|---|---|
| [DataTrove](https://github.com/huggingface/datatrove) | Hugging Face library for processing, filtering, and deduplicating large-scale text datasets across local or cluster executors | Apache 2.0 | ✅ Yes |
| [Distilabel](https://github.com/argilla-io/distilabel) | Framework for synthetic data generation and AI feedback pipelines used in LLM fine-tuning and alignment | Apache 2.0 | ✅ Yes |
| [Hugging Face Datasets](https://github.com/huggingface/datasets) | Library for loading, streaming, and preprocessing public or local datasets in Arrow, Parquet, JSONL, and CSV formats | Apache 2.0 | ✅ Yes |

---

## Resources

- [Hugging Face Transformers Fine-Tuning Docs](https://huggingface.co/docs/transformers/training) – Official guide to fine-tuning pretrained models with the Hugging Face Trainer API
- [Hugging Face TRL Documentation](https://huggingface.co/docs/trl/index) – Reference documentation for post-training methods including SFT, DPO, PPO, and GRPO
- [Unsloth Documentation](https://unsloth.ai/docs) – Guides and tutorials for fine-tuning and running open-weight LLMs with reduced VRAM usage
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1) – Free course covering transformer architectures, fine-tuning, and dataset preparation
