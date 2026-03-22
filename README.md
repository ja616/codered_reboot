# 🏥 CohortMesh — Federated Collaborative Healthcare AI

> Privacy-preserving federated learning across 5 heterogeneous hospitals with differential privacy, fairness-weighted aggregation, and blockchain audit trail.

## 🔗 Links

| | |
|--|--|
| 🌐 **Live Demo** | [cohortmesh.vercel.app](https://cohortmesh.vercel.app) *(deploy frontend to update)* |
| 📊 **GitHub** | [github.com/ja616/codered_reboot](https://github.com/ja616/codered_reboot) |

---

## 🧠 What It Does

- **5 hospital nodes** (ECG, Vitals, CXR, Geriatric ECG, Multimodal) train local models without sharing raw data
- **FedProxFairness** strategy: `weight = 0.6×AUROC² + 0.3×samples + 0.1×domain_relevance`
- **Differential Privacy** via Gaussian mechanism: `σ = √(2ln(1.25/δ)) × C / (n × ε/√T)`
- **Blockchain audit trail** — SHA-256 linked blocks per FL round
- **Real results**: Hospital D gained +25.3% AUROC from federation with Hospital A

---

## 🗂 Project Structure

```
codered5/
├── fl_dashboard/          ← React + FastAPI full-stack dashboard
│   ├── frontend/          ← Vite + React (CohortMesh UI)
│   └── backend/           ← FastAPI (fl results, simulate, blockchain, inference)
├── fl_utils/              ← Core FL modules
│   ├── dp_utils.py        ← DP-SGD: gradient clipping + Gaussian noise
│   ├── blockchain_audit.py← SHA-256 blockchain audit log
│   ├── domain_relevance.py← Cosine + Jaccard domain scoring
│   ├── unified_model.py   ← Shared MLP backbone (1200→256→128→5)
│   └── personalization.py ← Freeze encoder / unfreeze head
├── fl_config/
│   └── hospital_profiles.json ← Hospital modalities, labels, samples
├── fl_server_enhanced.py  ← FedProxFairness FL server (Flower)
├── fl_config.py           ← All FL hyperparameters
├── run_hospital_[A-E]_client_enhanced.py ← 5 hospital FL clients
└── fl_results/            ← Round JSONs + blockchain audit (real training data)
```

---

## 🚀 Quick Start

```bash
# 1. Install backend deps
pip install -r fl_dashboard/backend/requirements.txt

# 2. Run full stack (creates 2 terminal windows)
start_full_stack_demo.bat
```

Or manually:
```bash
# Backend (Port 8000)
cd fl_dashboard/backend && uvicorn main:app --reload --port 8000

# Frontend (Port 5173)
cd fl_dashboard/frontend && npm install && npm run dev
```

---

## 🏥 Hospital Profiles

| ID | Specialty | Modality | Samples | AUROC Gain |
|----|-----------|---------|---------|-----------|
| A | General Cardiology | 12-lead ECG | 17,418 | +14.0% ✅ |
| B | ICU Deterioration | Vitals (tabular) | 800 | -34.8% ❌ |
| C | Respiratory | Chest X-Ray | 160 | -10.8% ⚠️ |
| D | Geriatric Cardiology | 12-lead ECG | 2,400 | **+25.3% ✅** |
| E | Multimodal Fusion | ECG+Vitals+CXR | 2,400 | -6.0% ⚠️ |

**Key finding**: FL works best for same-modality, domain-aligned hospitals (A ↔ D).

---

## 🔒 Privacy Guarantee

- ε = 5.0, δ = 1e-5 (Gaussian mechanism)
- No raw data ever leaves the hospital node
- Every round cryptographically logged on-chain

---

## ⚙️ Tech Stack

`Python` · `Flower FL` · `PyTorch` · `FastAPI` · `React` · `Vite` · `SQLite` · `SHA-256 Blockchain`
