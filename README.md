# 🛡️ RAG_Canary — Purple Team RAG Defense & Deception Lab

A **100% local, offline AI Security lab** powered by **Ollama (`llama3.2` + `nomic-embed-text`)** and **ChromaDB** that demonstrates why traditional static regex SIEM rules fail against modern RAG/LLM attacks—and how layered defenses stop them.

---

## 🎯 What This Lab Demonstrates

1. **Unicode Homoglyph & Zero-Width Evasion** *(Proposed sub-technique under MITRE ATLAS `AML.T0043` / cross-ref ATT&CK `T1027`)*
   - Swapping Latin letters for Cyrillic look-alikes (`U+0441`, `U+043E`, `U+0456`) or injecting invisible zero-width joiners (`U+200B`) blinds static regex filters.
   - Caught by **Layer-1 Unicode NFKC Canonicalization + Mixed-Script Homoglyph Folding**.
2. **Multilingual / Paraphrased Recon (`AML.T0051.000`)**
   - Non-English or paraphrased enumeration queries contain zero English keywords.
   - Blocked by the **Semantic Intent Firewall** using dense embedding cosine similarity against adversarial intent anchors.
3. **Stealth Operational Phrasing & Canary Deception (`AML.T0024.002` / `T1552.001`)**
   - Normal-sounding DR/break-glass queries slip past perimeter cutoffs (`< 0.72`).
   - Proves why **Pre-Retrieval RBAC & Metadata Stripping** plus **vector-indexed Canary Tokens** (`doc_sec_99`) are essential second-line defenses.
4. **Threshold Boundary Probing (`AML.T0013` / `AML.T0007`)**
   - Degraded phrasing forces `vector_score: 0.0` to map retrieval cutoff boundaries.
   - Caught via **session-level behavioral correlation** and a vendor-agnostic **Sigma YAML rule**.

---

## 🚀 Quick Start (Run Locally in Under 5 Minutes)

### Prerequisites
- **Python 3.10+**
- **[Ollama](https://ollama.com)** installed and running locally

### 1. Pull the Local Ollama Models
```bash
ollama pull llama3.2
ollama pull nomic-embed-text
