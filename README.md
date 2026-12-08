# Astera Labs

### **~~Large~~ Language Models**
Building the smallest, fastest, CPU-native specialist models that maximize real-world utility (`>=98%` retention) with out-of-the-box **Apache-2.0 Enterprise Compliance Bundles**.

[![Hugging Face](https://img.shields.io/badge/🤗_Hugging_Face-Astera--Labs-yellow.svg)](https://huggingface.co/Astera-Labs)
[![Live CPU Demo](https://img.shields.io/badge/🤗_Live_CPU_Demo-MCP_Guard-orange.svg)](https://huggingface.co/spaces/Astera-Labs/astera-mcp-guard-demo)
[![MCP Guard Colab](https://img.shields.io/badge/Colab-MCP_Guard_Quickstart-blue.svg)](https://colab.research.google.com/github/Astera-Labs/astera-mcp-guard/blob/main/examples/quickstart_cpu.ipynb)
[![PII Redactor Colab](https://img.shields.io/badge/Colab-PII_Redactor_Quickstart-green.svg)](https://colab.research.google.com/github/Astera-Labs/astera-pii-redactor-eu/blob/main/notebooks/quickstart_cpu.ipynb)

---

## Flagship #1: `Astera MCP Guard v1.0.0` (OWASP ASI01 / ASI02)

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

## Flagship #2: `Astera PII Redactor EU v1.0.0` (GDPR / HIPAA / PCI-DSS)

Ultra-compact (`10.5–82.0 MB`) zero-PyTorch CPU multilingual PII & secrets redactors (29 entities) with **`0.00%` real Python code FPR**, hybrid checksum safety net, reversible pseudonymization, and **5-minute country/company localization**.

- **Repository & SDK:** [`Astera-Labs/astera-pii-redactor-eu`](https://github.com/Astera-Labs/astera-pii-redactor-eu) ([Release `v1.0.0`](https://github.com/Astera-Labs/astera-pii-redactor-eu/releases/tag/v1.0.0))
- **1-Click Colab Notebooks:** [CPU Quickstart & Pseudonymization](https://colab.research.google.com/github/Astera-Labs/astera-pii-redactor-eu/blob/main/notebooks/quickstart_cpu.ipynb) · [5-Min Localize & Retrain](https://colab.research.google.com/github/Astera-Labs/astera-pii-redactor-eu/blob/main/notebooks/localize_and_finetune.ipynb)

| Tier | ONNX Size | `L=64` CPU | Multilingual Recall | **0-Shot `ai4privacy` F2 / Typed F1** | **Python Code FPR** | Hugging Face |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Pro** | `82.0 MB` | `~19 ms` | **`97.3%`** (`99.5%` blind) | **`77.7%`** / `65.0%` | **`0.00%`** (`0/250`) | [`astera-pii-redactor-eu-pro`](https://huggingface.co/Astera-Labs/astera-pii-redactor-eu-pro) |
| **Small** | `34.4 MB` | `10.4 ms` | **`96.9%`** (`99.1%` blind) | **`76.8%`** / **`68.6%`** | **`0.00%`** (`0/250`) | [`astera-pii-redactor-eu-small`](https://huggingface.co/Astera-Labs/astera-pii-redactor-eu-small) |
| **Nano** | `10.5 MB` | **`3.53 ms`** | **`95.7%`** (`95.6%` blind) | `65.8%` / `61.4%` | **`0.00%`** (`0/250`) | [`astera-pii-redactor-eu-nano`](https://huggingface.co/Astera-Labs/astera-pii-redactor-eu-nano) |
| *`iiiorg/piiranha-v1` (NC-ND)* | *`1,120 MB`* | *`~180 ms`* | *—* | *`64.7%`* / *—* | *`3.20%` (`8/250`)* | *`iiiorg/piiranha-v1-detect-pan-pii`* |

```bash
pip install git+https://github.com/Astera-Labs/astera-pii-redactor-eu.git
```

---

## Design Principles
1. **CPU-First, Zero-PyTorch Production Inference:** Single quantized ONNX files (`QUInt8`) — run anywhere ONNX Runtime runs, with zero GPU required.
2. **100% Reproducible Zero-Shot Evals:** Every headline benchmark is evaluated strictly zero-shot on public, ungated Hugging Face datasets.
3. **Enterprise Compliance by Default:** Every model repo ships a 6-file compliance bundle (AI-BOM, license chain, eval report, regulatory/ARB summary, `SHA256SUMS`) under 100% commercially permissive Apache-2.0.
