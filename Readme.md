## How I Build ML Systems

I build machine learning systems under the assumption that silent failure is more dangerous than visible failure.

Rather than optimizing models in isolation, I focus on evaluation, monitoring, and decision impact — the parts of ML systems that determine whether they remain reliable over time.

---

## What I’ve Learned by Building

### Retrieval-Augmented Generation (RAG) Systems
- Retrieval quality degrades silently as data grows unless measured explicitly
- Strong generation can mask weak retrieval, making manual inspection unreliable
- Hallucinations require grounding checks, not better prompts
- Latency tail behavior (p95) matters more than average latency

### Volatility Forecasting & Decision Systems
- Low prediction error does not guarantee acceptable risk
- Forecasts must be evaluated through downstream decisions, not loss functions
- Regime shifts are inevitable and must be monitored, not assumed away

### Synthetic Financial Data
- Synthetic data is only useful if it preserves decision-relevant structure
- Visual plausibility is meaningless without statistical and downstream validation

---

## How I Evaluate Systems

- Retrieval: Recall@K, MRR  
- Generation: Groundedness checks  
- Decisions: Drawdown, exposure, stability  
- Monitoring: Baseline snapshots and drift detection  
- Performance: p50 / p95 latency analysis  

---

## What I Can Be Trusted With

- ML systems where incorrect confidence has real cost  
- Surfacing failure modes before they become incidents  
- Translating model outputs into decisions under uncertainty  
- Building evaluation and monitoring into the system, not bolting it on later  

---

## Selected Work

- **Production-Style Financial RAG System**  
  Evaluation, monitoring, latency tradeoffs  
- **Volatility Forecasting → Decision System (BTC)**  
  Forecasting, risk-aware decisions, drift monitoring  

(Details and code in pinned repositories.)
