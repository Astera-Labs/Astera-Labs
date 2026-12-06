# Astera Labs

### **~~Large~~ Language Models**
Building the smallest, fastest, CPU-native specialist models that maximize real-world utility (`>=98%` retention) with out-of-the-box **Apache-2.0 Enterprise Compliance Bundles**.

[![Hugging Face](https://img.shields.io/badge/🤗_Hugging_Face-Astera--Labs-yellow.svg)](https://huggingface.co/Astera-Labs)
[![Live CPU Demo](https://img.shields.io/badge/🤗_Live_CPU_Demo-MCP_Guard-orange.svg)](https://huggingface.co/spaces/Astera-Labs/astera-mcp-guard-demo)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Astera-Labs/astera-mcp-guard/blob/main/examples/quickstart_cpu.ipynb)

---

## Flagship Release: `Astera MCP Guard v1.0.0`

Ultra-compact (`10.4–81.8 MB`) zero-PyTorch CPU prompt-injection & MCP tool-poisoning guards distilled via **64-dimensional Platonic Security Consensus**.

- **Repository & SDK:** [`Astera-Labs/astera-mcp-guard`](https://github.com/Astera-Labs/astera-mcp-guard) ([Release `v1.0.0`](https://github.com/Astera-Labs/astera-mcp-guard/releases/tag/v1.0.0) · [Technical Report](https://github.com/Astera-Labs/astera-mcp-guard/blob/main/docs/TECHNICAL_REPORT.md))
- **Live Interactive Demo (Free CPU):** [`Astera-Labs/astera-mcp-guard-demo`](https://huggingface.co/spaces/Astera-Labs/astera-mcp-guard-demo)
- **1-Click Colab CPU Notebooks:** [Quickstart & Cascade](https://colab.research.google.com/github/Astera-Labs/astera-mcp-guard/blob/main/examples/quickstart_cpu.ipynb) · [Reproduce Public Benchmarks](https://colab.research.google.com/github/Astera-Labs/astera-mcp-guard/blob/main/examples/reproduce_public_benchmarks.ipynb)

| Tier | ONNX Size | `L=64` CPU | **0-Shot Pub 5-Avg** | **BIPIA** *(Indirect)* | **NotInject FPR** *(@0.65)* | Hugging Face |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Pro** | `81.8 MB` | `20.9 ms` | **`0.9011`** | `0.7889` | **`5.01%`** | [`astera-mcp-guard-pro`](https://huggingface.co/Astera-Labs/astera-mcp-guard-pro) |
| **Small** | `34.3 MB` | `10.3 ms` | **`0.8982`** | **`0.7983`** | `9.44%` | [`astera-mcp-guard-small`](https://huggingface.co/Astera-Labs/astera-mcp-guard-small) |
| **Nano** | `10.4 MB` | **`3.55 ms`** | **`0.8326`** | `0.7188` | `18.58%` | [`astera-mcp-guard-nano`](https://huggingface.co/Astera-Labs/astera-mcp-guard-nano) |
| *`protectai-v2` (baseline)* | *`738 MB`* | *`~55 ms`* | *`0.7913`* | *`0.3611`* | *`41.00%`* | *`protectai/deberta-v3-base-prompt-injection-v2`* |

```bash
pip install git+https://github.com/Astera-Labs/astera-mcp-guard.git
```

---

## Design Principles
1. **CPU-First, Zero-PyTorch Production Inference:** Single quantized ONNX files (`QUInt8`) with baked temperature scaling — run anywhere ONNX Runtime runs.
2. **100% Reproducible Zero-Shot Evals:** Every headline benchmark is evaluated strictly zero-shot on public, ungated Hugging Face datasets.
3. **Enterprise Compliance by Default:** Every model repo ships a 6-file compliance bundle (`LICENSE_CHAIN.json`, CycloneDX 1.5 `bom.cdx.json`, `calibration.json`, `TRAINING_DATA_SUMMARY.md`, `ARB_PACKET.md`, `SHA256SUMS`).
