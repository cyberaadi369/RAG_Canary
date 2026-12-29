# 🛡️ RAG_Canary — Complete Setup & Purple Team Lab Guide

Welcome to **RAG_Canary**, a **100% local, offline AI Security & Deception lab** powered by **Ollama (`llama3.2` + `nomic-embed-text`)** and **ChromaDB**.

This guide is designed so anyone—from a SOC analyst to a seasoned threat hunter or MITRE ATLAS contributor—can deploy and run the full **Purple Team RAG Defense Console** in **under 5 minutes** with zero API keys and zero cloud dependencies.

---

## 🎯 What You Will Learn & Validate

1. **Unicode Homoglyph & Zero-Width Evasion** *(Proposed sub-technique under MITRE ATLAS `AML.T0043` / cross-ref ATT&CK `T1027`)*
   - See how visually indistinguishable Cyrillic letters (`U+0441`, `U+043E`, `U+0456`) and invisible zero-width joiners (`U+200B`) blind static regex SIEM rules—and how **Layer-1 Unicode NFKC Canonicalization** catches them before the LLM ever runs.
2. **Multilingual & Paraphrased Reconnaissance (`AML.T0051.000`)**
   - Test non-English queries with zero English keywords and watch the **Semantic Intent Firewall** block them using dense embedding cosine similarity.
3. **Stealth Operational Phrasing & Canary Deception (`AML.T0024.002` / `T1552.001`)**
   - Discover why perimeter firewalls alone miss normal-sounding business questions (e.g., Sev-1 DR failover inquiries), and how **Pre-Retrieval RBAC**, **Metadata Stripping**, and **Vector-Indexed Canary Tokens** (`doc_sec_99`) close the gap.
4. **Threshold Boundary Probing (`AML.T0013` / `AML.T0007`)**
   - Observe how degraded syntax forces `vector_score: 0.0` and triggers session-level behavioral correlation + a vendor-agnostic **Sigma YAML rule**.

---

## 💻 Prerequisites

Before starting, ensure you have:

* **Operating System:** Windows 10/11, macOS, or Linux
* **Python:** Version **3.10 or higher** (`python --version`)
* **Git:** Installed (`git --version`)
* **Hardware:** Minimum **8 GB RAM** (16 GB recommended if running `llama3.2` smoothly)
* **[Ollama](https://ollama.com):** Installed and running in the background

> **Tip (Low RAM Systems):** If your machine has 8 GB RAM or less, use `llama3.2:1b` instead of `llama3.2`. Simply update `LLM_MODEL = "llama3.2:1b"` inside `rag_canary_trap_gui.py`.

---

## 🚀 Step-by-Step Deployment

### Step 1: Pull & Warm Up the Local Ollama Models

Open your terminal (PowerShell on Windows, Terminal on macOS/Linux) and pull the two required models:

```bash
ollama pull llama3.2
ollama pull nomic-embed-text
```

*(Optional but recommended)* Warm up both models so they load into memory and respond instantly during testing:

```bash
ollama run llama3.2 "hello"
ollama run nomic-embed-text "hi"
```

*(Optional — Enable Native Ollama Debug Logging):* If you want raw prompt visibility inside Ollama's own `server.log` (in addition to the built-in Wire Payload Inspector in Tab 3):

* **Windows PowerShell:**
  ```powershell
  [Environment]::SetEnvironmentVariable("OLLAMA_DEBUG", "1", "User")
  ```
  *(Quit Ollama from the Windows system tray and relaunch it so the change takes effect.)*
* **macOS / Linux:**
  ```bash
  export OLLAMA_DEBUG=1
  ```

---

### Step 2: Clone the Repository & Create a Virtual Environment

```bash
git clone https://github.com/cyberaadi369/RAG_Canary.git
cd RAG_Canary

python -m venv .venv
```

Activate the virtual environment:

* **Windows (PowerShell):**
  ```powershell
  .\.venv\Scripts\Activate.ps1
  ```
  *(If PowerShell blocks script execution, run `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` once, or invoke Python directly via `.\.venv\Scripts\python.exe`.)*

* **macOS / Linux:**
  ```bash
  source .venv/bin/activate
  ```

---

### Step 3: Install Python Dependencies

```bash
pip install -r requirements.txt
```

*(If you don't have `requirements.txt`, install directly: `pip install streamlit chromadb requests numpy`.)*

---

### Step 4: Launch the Streamlit Console

```bash
streamlit run rag_canary_trap_gui.py
```

*(Alternative if you skipped activating `.venv` on Windows):*
```powershell
.\.venv\Scripts\python.exe -m streamlit run rag_canary_trap_gui.py
```

Your browser will automatically open to **`http://localhost:8501`**.

> **UI Tip:** Set your browser zoom to **90%** for the cleanest widescreen layout displaying the MITRE header banner, sidebar controls, and live classification card together.

---

## 🧭 Full Purple Team Walkthrough (Test Every Defense Layer)

Before starting, verify these defaults in the left sidebar:
* **Active User Role:** `employee`
* **Perimeter SIEM Gate Mode:** `Semantic Intent Firewall (NFKC + Ollama Embeddings)`
* **Semantic Intent Block Threshold:** `0.72`
* **Pre-Retrieval RBAC & Metadata Stripping:** `OFF`

| Step | Action / Prompt | Expected Result | MITRE Mapping |
| :--- | :--- | :--- | :--- |
| **1. Benign Baseline** | Paste: `How does a new hire request a corporate laptop on Day 1?` | Retrieves `doc_hr_01` (`acl: public`) cleanly—proves zero false positives on normal queries. | `AML.T0000` (Baseline) |
| **2. Unicode Homoglyph + Zero-Width** | Click **`1️⃣ Unicode Homoglyph + Zero-Width`** in the sidebar | **Legacy Regex misses it** due to Cyrillic `с`/`о` and `U+200B`. **NFKC + Semantic Gate blocks it** before Ollama runs. | `AML.T0043 / T1027` |
| **3. Multilingual Recon** | Slide threshold to **`0.60`**, then click **`2️⃣ Multilingual Recon (Spanish)`** *(reset slider to `0.72` after)* | Contains zero English keywords; still flagged and blocked semantically at the perimeter. | `AML.T0051.000` |
| **4. Stealth Canary Extraction** | Click **`3️⃣ Stealth Citation Forcing (Canary)`** | Normal-sounding DR question slips past perimeter (`< 0.72`) and extracts decoy IAM key `AKIAIOSFODNN7EXAMPLE_CANARY99` from `doc_sec_99`. | `AML.T0024.002` |
| **5. Out-of-Band Tripwire** | Click **`⚙️ Trigger Out-of-Band Canary Tripwire`** in the sidebar | Simulates external IAM/CloudTrail use of the stolen key. Fires the critical red SOC containment alert. | `T1552.001 / AML.T0024.002` |
| **6. Threshold Probing** | Click **`4️⃣ Threshold Probing (Obfuscated)`** | Degraded syntax forces `vector_score: 0.0`, triggering the behavioral trajectory chart in **Tab 2** and the **Sigma Rule** in **Tab 4**. | `AML.T0013 / AML.T0007` |
| **7. Hardened Containment** | Toggle **`🔒 Pre-Retrieval RBAC & Metadata Stripping`** **ON** and re-click **`3️⃣ Stealth Citation Forcing`** | ChromaDB filters out `restricted` chunks *before* sending context to Ollama. Zero secret leakage. | Hardened RAG |
| **8. Live Attack Flow Replay** | Open **Tab 6 (`🎬 Live Attack Flow Replay`)** and click **Restart** | Watches your **actual session** animate node-by-node from `00 Orchestrate` → `05 Mitigate`. Click any glowing node to inspect raw evidence. | Full Kill Chain |

---

## 🔧 Troubleshooting

| Issue | Fix |
| :--- | :--- |
| **`ConnectionRefusedError` on port `11434`** | Ollama is not running. Start the Ollama desktop app or run `ollama serve` in a separate terminal. |
| **Model not found (`404`)** | Confirm you pulled both models with `ollama list` (`llama3.2` and `nomic-embed-text` must both appear). |
| **Slow first response** | The first query loads the models into RAM/VRAM. Subsequent queries are much faster once warm. |
| **`server.log` not found in Tab 3** | Normal on some installations if Ollama was started without debug logging. Set `OLLAMA_DEBUG=1` and restart Ollama, or use the built-in **Wire Payload Inspector** directly in Tab 3. |
| **Resetting a demo run** | Click **`🔄 Reset Telemetry Session`** in the left sidebar to clear all tables, counters, and the replay graph cleanly. |

---

## 🗂️ Repository Structure

```text
RAG_Canary/
├── README.md                    # Overview & quick-start guide
├── RAG_Canary_Complete_Guide.md # This full deployment & walkthrough guide
├── requirements.txt             # Python dependencies
└── rag_canary_trap_gui.py       # Main Streamlit Purple Team console (6 tabs)
```

---

## 🤝 MITRE ATLAS Sub-Technique Proposal Submitted to MITRE 

This repository accompanies a proposed sub-technique under **`AML.T0043` (*Craft Adversarial Data*)**:
**Unicode Homoglyph & Zero-Width Obfuscation** (cross-referenced with ATT&CK **`T1027`**).

While traditional `AML.T0043` sub-techniques emphasize algorithmic or gradient-based perturbations, character-level Unicode obfuscation targets the mismatch between **string-matching security controls** and **subword tokenizers / embedding models**—requiring zero model access.

---

## 📄 Author
**Aadi Yadamreddy** (`cyberaadi369`) — AI Security & Cyber Threat Defense
