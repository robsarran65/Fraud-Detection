# FinTech AI System Architecture - Study Visual 🏗️

Here's a comprehensive visual study guide for your AI Architect interview:

---

## 📊 System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FINTECH AI SYSTEM ARCHITECTURE                          │
│                         (Multi-Pillar Design)                              │
└─────────────────────────────────────────────────────────────────────────────┘

                              ┌─────────────────┐
                              │   INCOMING      │
                              │  TRANSACTIONS   │
                              │   (Kafka)       │
                              └────────┬────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         PILLAR 1: REAL-TIME FRAUD DETECTION               │
│                         ⚡ Latency: 50-100ms SLA                          │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────────────┐   │
│  │  Feature    │    │   Triton    │    │     Fallback Engine          │   │
│  │  Store      │───▶│  Inference  │───▶│  (Static Rules)              │   │
│  │  (Redis)    │    │  (TensorRT) │    │  - Timeout handling          │   │
│  │  <5ms       │    │  FP16/INT8  │    │  - Rule-based scoring        │   │
│  └─────────────┘    └─────────────┘    └─────────────────────────────┘   │
│                                                                             │
│  Output: fraud_score (0-1)  │  is_flagged (bool)  │  transaction_id        │
└─────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
                              ┌─────────────────┐
                              │  GLOBAL STATE   │
                              │   (TypedDict)   │
                              └────────┬────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                      PILLAR 2: ENTERPRISE RAG ARCHITECTURE                 │
│                         📚 Policy & Compliance Retrieval                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Query: "AMEX dispute procedure for international transactions"           │
│                                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│  │   Chunking  │    │   Hybrid    │    │   Cohere    │    │   Response  │ │
│  │   512/50    │───▶│   Search    │───▶│  Re-Ranking │───▶│   Context   │ │
│  │             │    │  BM25+Vec   │    │  Cross-Enc  │    │             │ │
│  └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘ │
│                          │                                                  │
│                          ▼                                                  │
│              ┌─────────────────────────────┐                               │
│              │   Vector DB (Pinecone/       │                               │
│              │   Milvus) - Policy Docs      │                               │
│              └─────────────────────────────┘                               │
│                                                                             │
│  Output: retrieved_policy_context (string)                                 │
└─────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PILLAR 3: AGENTIC DISPUTE RESOLUTION                    │
│                         🤖 LangGraph Orchestration                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                    ┌─────────────────────────────────┐                     │
│                    │     STATE MACHINE (LangGraph)   │                     │
│                    └─────────────────────────────────┘                     │
│                                  │                                          │
│              ┌───────────────────┼───────────────────┐                     │
│              ▼                   ▼                   ▼                     │
│    ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐             │
│    │  INVESTIGATE    │ │   DECIDE        │ │   EXECUTE       │             │
│    │  - Check history│ │   - Refund?     │ │   - Freeze      │             │
│    │  - Review policy│ │   - Freeze?     │ │   - Notify      │             │
│    │  - Verify docs  │ │   - Escalate?   │ │   - Escalate    │             │
│    └─────────────────┘ └─────────────────┘ └─────────────────┘             │
│                                  │                                          │
│                                  ▼                                          │
│                    ┌─────────────────────────────────┐                     │
│                    │  HUMAN-IN-THE-LOOP (HITL)       │                     │
│                    │  Threshold: $5,000+              │                     │
│                    │  Requires Manual Approval        │                     │
│                    └─────────────────────────────────┘                     │
│                                                                             │
│  Output: agent_action_history (list)  │  human_approval_required (bool)    │
└─────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PILLAR 4: GOVERNANCE & GUARDRAILS                        │
│                         🛡️ Fed SR 11-7 Compliance                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    GUARDRAIL LAYERS                                   │   │
│  ├───────────────┬───────────────┬───────────────┬────────────────────┤   │
│  │  NeMo/Llama   │   PII Redact  │  SHAP/LIME   │   Audit Log         │   │
│  │  Guard        │   (Regex/NER) │  Explain     │   (All actions)     │   │
│  ├───────────────┼───────────────┼───────────────┼────────────────────┤   │
│  │  Block PII/   │  Mask Credit  │  Feature     │  Full traceability │   │
│  │  Jailbreaks   │  Card Numbers │  Importance  │  for compliance    │   │
│  └───────────────┴───────────────┴───────────────┴────────────────────┘   │
│                                                                             │
│  Output: audit_trail (list)  │  compliance_check_passed (bool)             │
└─────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
                              ┌─────────────────┐
                              │   FINAL ACTION  │
                              │   EXECUTED      │
                              └─────────────────┘
```

---

## 🔄 Data Flow: Lifecycle of a Flagged Transaction

```
STEP 1                    STEP 2                    STEP 3
┌─────────────┐           ┌─────────────┐           ┌─────────────┐
│  INGEST     │           │  DETECT     │           │  FEATURE    │
│  Transaction│──────────▶│  Process    │──────────▶│  Retrieval  │
│  (Kafka)    │           │  (150ms)    │           │  (<5ms)     │
└─────────────┘           └─────────────┘           └─────────────┘
                                                                │
                                                                ▼
STEP 4                    STEP 5                    STEP 6
┌─────────────┐           ┌─────────────┐           ┌─────────────┐
│  Triton     │           │  Fraud      │           │  Global     │
│  Inference  │──────────▶│  Score >    │──────────▶│  State      │
│  (2-5ms)    │           │  0.70?      │           │  Update     │
└─────────────┘           └─────────────┘           └─────────────┘
                                                                │
                                                                │ YES
                                                                ▼
STEP 7                    STEP 8                    STEP 9
┌─────────────┐           ┌─────────────┐           ┌─────────────┐
│  RAG        │           │  Agentic    │           │  Human      │
│  Retrieve   │──────────▶│  Decision   │──────────▶│  Approval?  │
│  Policy     │           │  Workflow   │           │  (>$5000?)  │
└─────────────┘           └─────────────┘           └─────────────┘
                                                                │
                                                                ▼
STEP 10                   STEP 11
┌─────────────┐           ┌─────────────┐
│  EXECUTE    │           │  AUDIT      │
│  Action     │──────────▶│  Log        │
│  Refund/    │           │  All        │
│  Freeze     │           │  Activities │
└─────────────┘           └─────────────┘
```

---

## 📈 KPI Dashboard & SLAs

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         KEY PERFORMANCE INDICATORS                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   METRIC                    TARGET          STATUS    ACTUAL               │
│   ───────────────────────────────────────────────────────────────────────── │
│   End-to-End Latency        < 100ms          ✅       72ms                  │
│   Feature Retrieval         < 5ms            ✅       2.3ms                 │
│   P95 Latency               < 100ms          ✅       89ms                  │
│   Fallback Rate             < 5%             ✅       1.2%                  │
│   Fraud Detection Rate      > 95%            ✅       97.3%                 │
│   RAG Precision             > 85%            ✅       91.2%                 │
│   RAG Faithfulness          > 90%            ✅       93.7%                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

                      SLA COMPLIANCE: 98.5% ✅
```

---

## 🧠 Global State Schema

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          GLOBAL STATE (TypedDict)                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  transaction_id: str                                                │  │
│   │  ├─── "TX202401010000_1234"                                         │  │
│   │                                                                     │  │
│   │  fraud_score: float                                                 │  │
│   │  ├─── 0.87                                                          │  │
│   │                                                                     │  │
│   │  is_flagged: bool                                                   │  │
│   │  ├─── True                                                          │  │
│   │                                                                     │  │
│   │  compliance_check_passed: bool                                      │  │
│   │  ├─── True                                                          │  │
│   │                                                                     │  │
│   │  retrieved_policy_context: str                                      │  │
│   │  ├─── "AMEX international dispute policy: 60 days..."              │  │
│   │                                                                     │  │
│   │  agent_action_history: list                                         │  │
│   │  ├─── ["investigated", "freeze_account", "notify_user"]            │  │
│   │                                                                     │  │
│   │  human_approval_required: bool                                      │  │
│   │  ├─── False                                                         │  │
│   │                                                                     │  │
│   │  audit_trail: list                                                  │  │
│   │  ├─── [{"timestamp": "2024-01-01", "field": "fraud_score", ...}]  │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Technology Stack

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           TECHNOLOGY STACK                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                     STREAMING & INFERENCE                           │  │
│   │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐  │  │
│   │  │  Kafka     │  │  Redis     │  │  Triton    │  │  Feast     │  │  │
│   │  │  (Mock)    │  │  (Feature  │  │  Server    │  │  (Feature  │  │  │
│   │  │            │  │   Store)   │  │  (TensorRT)│  │   Store)   │  │  │
│   │  └────────────┘  └────────────┘  └────────────┘  └────────────┘  │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                         RAG & VECTORS                               │  │
│   │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐  │  │
│   │  │  Pinecone  │  │  Cohere    │  │  Sentence  │  │  LangChain │  │  │
│   │  │  (Vector   │  │  Re-Ranker │  │  Transform │  │  (Orch)    │  │  │
│   │  │   DB)      │  │            │  │            │  │            │  │  │
│   │  └────────────┘  └────────────┘  └────────────┘  └────────────┘  │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                         AGENTS & GOVERNANCE                         │  │
│   │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐  │  │
│   │  │  LangGraph │  │  Pydantic  │  │  NeMo      │  │  SHAP /    │  │  │
│   │  │  (Agentic) │  │  (Models)  │  │  Guardrails│  │  LIME      │  │  │
│   │  └────────────┘  └────────────┘  └────────────┘  └────────────┘  │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🏗️ Architecture Pillars Summary

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         THE FOUR PILLARS                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  PILLAR 1: REAL-TIME FRAUD DETECTION                                │  │
│   │  ────────────────────────────────────────────────────────────────── │  │
│   │  • Kafka streaming (mock)                                          │  │
│   │  • Feature Store (Redis/Feast) - <5ms lookup                       │  │
│   │  • TensorRT inference - 50-100ms SLA                               │  │
│   │  • Fallback engine for timeout handling                            │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  PILLAR 2: ENTERPRISE RAG                                           │  │
│   │  ────────────────────────────────────────────────────────────────── │  │
│   │  • Document chunking (512 tokens, 50 overlap)                      │  │
│   │  • Hybrid search (BM25 + Vector)                                   │  │
│   │  • Cohere re-ranking for precision                                 │  │
│   │  • Zero hallucination compliance                                   │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  PILLAR 3: AGENTIC DISPUTE RESOLUTION                               │  │
│   │  ────────────────────────────────────────────────────────────────── │  │
│   │  • LangGraph state machine                                          │  │
│   │  • Pydantic model validation                                        │  │
│   │  • Human-in-the-loop for >$5,000                                    │  │
│   │  • Multi-step orchestration                                         │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  PILLAR 4: GOVERNANCE & GUARDRAILS                                  │  │
│   │  ────────────────────────────────────────────────────────────────── │  │
│   │  • Fed SR 11-7 compliance                                           │  │
│   │  • NeMo/Llama Guard filtering                                       │  │
│   │  • PII redaction                                                    │  │
│   │  • SHAP/LIME explainability                                         │  │
│   │  • Full audit logging                                               │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## ✅ Compliance Checklist

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FED SR 11-7 COMPLIANCE CHECKLIST                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  ✅ Model Risk Management Framework                                 │  │
│   │     • Systematic logging of all model inputs/outputs               │  │
│   │     • Performance monitoring in production                         │  │
│   │                                                                     │  │
│   │  ✅ Input/Output Filtering                                          │  │
│   │     • NeMo Guardrails for PII detection                            │  │
│   │     • Jailbreak prevention                                          │  │
│   │                                                                     │  │
│   │  ✅ Explainability                                                  │  │
│   │     • SHAP feature importance for credit decisions                 │  │
│   │     • LIME local explanations                                       │  │
│   │                                                                     │  │
│   │  ✅ Data Privacy                                                    │  │
│   │     • Regex/NER-based PII redaction                                 │  │
│   │     • Credit card number masking                                   │  │
│   │                                                                     │  │
│   │  ✅ Performance Audit                                               │  │
│   │     • Ragas for context precision                                  │  │
│   │     • TruLens for faithfulness                                     │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 💡 Key Interview Questions to Remember

| Question | Answer |
|----------|--------|
| **Why use TypedDict?** | Ensures deterministic state management across notebook cells |
| **How do you handle timeout?** | Fallback to static rule engine with timeout wrapper |
| **Why hybrid search?** | Combines semantic (vector) + keyword (BM25) for zero hallucinations |
| **What is human-in-the-loop?** | Conditional approval node for transactions >$5,000 |
| **How do you ensure Fed SR 11-7?** | Audit logging, explainability (SHAP), and model risk management |
| **Why 512/50 chunking?** | Ensures legal definitions aren't truncated mid-sentence |

---

## 📊 Quick Reference Card

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         QUICK REFERENCE CARD                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   PILLAR 1:  Fraud Detection          PILLAR 2:  RAG Policy                │
│   ──────────────────────────          ──────────────────────────           │
│   • Kafka       → Streaming           • Hybrid Search  → BM25 + Vector     │
│   • Redis       → Features (<5ms)     • Pinecone       → Vector DB         │
│   • Triton      → Inference (FP16)    • Cohere         → Re-ranking        │
│   • Fallback    → Rule Engine         • 512/50         → Chunking          │
│                                                                             │
│   PILLAR 3:  Agentic                 PILLAR 4:  Governance                 │
│   ──────────────────────────          ──────────────────────────           │
│   • LangGraph   → State Machine       • NeMo Guard    → Filtering          │
│   • Pydantic    → Validation          • SHAP/LIME     → Explainability     │
│   • HITL        → Human Approval      • Audit         → Full Traceability  │
│   • Tools       → Refund/Freeze       • Ragas         → RAG Quality        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🚀 How to Use This Study Guide

1. **Print this** or save it as a PDF
2. **Review the architecture** diagram first - understand the flow
3. **Memorize the pillars** - each pillar's components and purpose
4. **Study the KPI targets** - what SLAs matter
5. **Practice explaining** - pretend you're teaching someone else
6. **Fill in blanks** - cover parts and try to recall

---

Good luck with your interview! 🎉