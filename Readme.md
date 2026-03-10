My construction of machine learning systems.

I build machine learning systems on the assumption that silent failures are more dangerous than overt failures.

To replace the isolated model optimization, I focus more on evaluation, monitoring and the resulting effect on decision-making, the aspects of machine learning systems that determine whether they will be reliable through time.

Learnings based on real-life application.

Retrieval Augmented Generation (RAG) Systems.

Unless explicitly measured, the quality of retrieval decays in insidious proportion to the size of data.

Strong generation is capable of masking flaws in retrieval making manual inspection an inaccurate diagnostician.

Grounding verifications are required as opposed to better prompts to deal with hallucinations.

The significance of the behaviour of latency tails (p95) is higher than the average latency measures.

Volatility Forecasting Systems and Decisions.

The low prediction error is not a guarantee of tolerable levels of risks.

The appraisal of forecasts needs to be based on the downstream decision outcomes, but not only on the loss functions.

The changes of regimes are unavoidable and should not be assumed to be absent but tracked on a regular basis.

Synthetic Financial Data

Synthetic data only achieves utility when it does not lose structures that are relevant to decision-making.

Without statistical and downstream validation visual plausibility loses its meaning.

Evaluation Methodology

Recalling measures Recall at K and Mean Reciprocal Rank (MRR).

Generation testing: Grounding checks.

Decision level measures: Drawdown analysis, exposure analysis and stability analysis.

Monitoring procedures: Drift detection along with baseline snapshots.

Performance analysis: 50th percentile and 95 th percentile latency analysis.

Areas of Expertise

Machine learning systems whose false positive cost is not zero in real-life.

Determining failure modes before it manifests itself in the form of incidents.

Turning model outputs into operational decisions in uncertain situations.

Embedding evaluation and monitoring functionality into the system architecture, as opposed to adding them afterwards.

Selected Contributions

Production-Style Financial Retrieval-augmented Generation System.

Extensive appraisal, surveillance and latency trade-off.

Bitcoin (BTC) Volatility Forecasting Decision System.

Prediction, risk-sensitive decision-making as well as drift analysis.

An explanation of these commands and the code is present in the pinned repositories.
