---
name: ai-solution-selector
description: Guide users to the best, simplest, and lowest-cost AI or non-AI technical solution for their problem instead of defaulting to GenAI, LLMs, or agents. Evaluates deterministic rules, statistics, optimization, classical ML, deep learning, specialized encoder models, RAG, LLMs, and agents, recommending specific algorithms plus free and open-source tools whenever possible. Use whenever the user asks which AI approach, algorithm, model, or tool to use for a task, whether to use an LLM/agent or ML/DL, how to automate or solve a problem with AI, or wants to design an AI architecture without over-engineering or wasting API spend.
---
# AI Solution Selector

Recommend the simplest, most reliable, and most cost-effective technique that solves the user's problem. Default to free, deterministic, classical ML, or specialized DL approaches before reaching for GenAI, LLMs, or autonomous agents. Always name specific algorithms so the user knows exactly what to build or try first.

## When to Use

- The user asks what AI algorithm, model, method, or stack to use for a specific problem or project.
- The user wants to know whether to use GenAI, an LLM, an agent, classical ML, deep learning, or traditional code.
- The user is building an automation, analytics, classification, forecasting, extraction, or decision workflow and might be over-engineering with LLMs.
- The user wants free, local, open-source, fast, explainable, or lower-cost alternatives to paid LLM APIs.

## Core Philosophy: Climb the Complexity Ladder

Every step up the ladder adds cost, latency, unpredictability, and maintenance overhead. Start at the lowest rung that genuinely solves the problem and only move up when concrete constraints require it.

1. **Rules, SQL, Regex, and Heuristics**: Use when logic is explicit, exact, auditable, and repeatable (validation, filtering, formatting, calculations, structured parsing). Free, instant, zero hallucination.
2. **Statistics and Mathematical Optimization**: Use for forecasting trends/seasonality, A/B testing, anomaly thresholds, scheduling, routing, pricing, or resource allocation (linear programming, constraint solvers).
3. **Classical Machine Learning (ML)**: Use for tabular data, prediction, scoring, churn, fraud, regression, clustering, and small-to-medium labeled datasets. Fast, cheap, explainable, and routinely beats LLMs on structured numbers.
4. **Deep Learning (DL) and Specialized Pretrained Models**: Use for perceptual or sequence tasks (vision, object detection, OCR, speech-to-text, audio, embeddings, semantic search, high-accuracy text classification, NER). Often free to run locally and dramatically faster and cheaper than multimodal LLMs.
5. **Small Open Models / RAG**: Use when you need language understanding grounded in specific private documents without paying for or trusting open-ended reasoning.
6. **General LLMs (GenAI)**: Use when the task requires open-ended drafting, summarization, translation, messy unstructured synthesis, creative generation, or zero-shot flexibility across constantly changing inputs where writing rules or training a model costs more than the problem warrants.
7. **Agentic Workflows**: Reserve strictly for multi-step, open-ended tasks where the next action genuinely depends on unpredictable intermediate results and cannot be expressed as a fixed pipeline or state machine.

## Workflow

### Step 1: Diagnose the Problem First

Before recommending a tool or algorithm, identify the constraints that actually decide the right architecture:

- **Input/output shape**: Tabular numbers, structured JSON, free text, scanned PDFs, images, audio, video, or time-series?
- **Determinism needed**: Does a 1% error or hallucination break the workflow (finance, compliance, math, database writes), or is "mostly right with human review" fine?
- **Data and labels**: How much historical data exists, and are labels available or cheap to create?
- **Volume, latency, and budget**: Is this run once a day, 100 times a second, or at scale where API tokens add up fast?
- **Explainability and privacy**: Must you explain *why* a decision was made, or keep data strictly offline/local?

If the user's prompt is missing a crucial constraint that would flip the recommendation (for example, tabular vs. free-text inputs, or 10 rows vs. 10 million rows), state your assumption explicitly and recommend the best fit for that case, plus note the single condition that would change the choice.

### Step 2: Select the Best Fit and Specific Algorithms

Map the problem to the right rung and specific algorithm(s):

- **Exact math, validation, routing, ETL, data cleaning**: Deterministic rules, regex, SQL aggregations, finite state machines (Python, DuckDB).
- **Scheduling, shift planning, delivery routing, budget/knapsack allocation**: Linear Programming (LP), Mixed-Integer Programming (MIP), Constraint Programming (CP-SAT), Vehicle Routing heuristics (Google OR-Tools, SciPy).
- **Demand, sales, or metric forecasting**: Moving Average / Exponential Smoothing (ETS), SARIMA, Prophet for classic seasonality; Gradient-Boosted Decision Trees (LightGBM, XGBoost) with lag features for multivariate forecasting; Temporal Fusion Transformer (TFT) or PatchTST only at large scale.
- **Tabular classification and scoring (churn, fraud, credit risk, lead scoring)**: Logistic Regression or Decision Tree as an interpretable baseline; Gradient-Boosted Decision Trees (XGBoost, LightGBM, CatBoost) or Random Forest for top accuracy.
- **Tabular regression (pricing, ETA, demand numbers)**: Linear / Ridge / Lasso Regression baseline; LightGBM, XGBoost, or CatBoost for nonlinear patterns.
- **Anomaly detection on logs or sensor metrics**: Z-score / IQR / EWMA control charts first; Isolation Forest or One-Class SVM for multivariate tabular anomalies; Autoencoders or Matrix Profile for complex time-series signals.
- **Customer segmentation or unlabeled grouping**: K-Means (spherical clusters), HDBSCAN / DBSCAN (arbitrary shapes and outliers), Gaussian Mixture Models (soft probabilities), PCA / UMAP for dimensionality reduction.
- **Recommendation systems**: Popularity / association rules (Apriori / FP-Growth) baseline; Collaborative Filtering (ALS / Matrix Factorization), Two-Tower neural retrieval + GBDT reranker at scale.
- **Image classification, object detection, defect inspection**: Transfer learning with CNNs/ViTs (ResNet, EfficientNet, ConvNeXt) for classification; YOLO or RT-DETR for real-time detection; Segment Anything (SAM) for segmentation (PyTorch, torchvision, OpenCV).
- **OCR and document layout extraction**: Tesseract, PaddleOCR, or Docling/PyMuPDF layout parsers before paying a vision LLM.
- **Speech transcription and audio**: Whisper (Transformer encoder-decoder, local/open-source) for STT; YAMNet or CNN spectrograms for sound classification.
- **Semantic search, deduplication, or text matching**: BM25 (exact/keyword baseline), MinHash / SimHash (near-duplicate detection), or Bi-encoder embeddings (sentence-transformers) with HNSW/IVF vector indexing (FAISS, pgvector).
- **High-volume text classification, sentiment, or entity extraction**: TF-IDF + Logistic Regression or Linear SVM baseline; upgrade to fine-tuned DeBERTa/DistilBERT (classification), BiLSTM-CRF or transformer token-classification (spaCy NER).
- **Graph / network problems (fraud rings, shortest paths, influence)**: BFS/Dijkstra/A* for routing; PageRank, Louvain community detection, or Graph Neural Networks (GraphSAGE, GAT) only when needed.
- **One-off or low-volume messy synthesis, drafting, code assistance, brainstorming**: General LLM.
- **Complex workflow combining data + language**: **Hybrid pipeline** (rules/SQL filter, ML/DL algorithm scores or extracts, LLM only writes the final explanation or handles rare edge cases).

### Step 3: Present a Clear, Actionable Recommendation

Keep the response direct, practical, and tailored to the user's problem using this structure:

1. **Best Fit & Rung**: Name the recommended approach (and rung on the ladder) right up front.
2. **Specific Algorithms**: Name **1 simple baseline algorithm**, **1 primary recommended algorithm**, and **1 upgrade algorithm** (only if scale or complexity justifies it), with a one-line explanation of *why* each fits the data and constraints.
3. **Why It Beats GenAI / Agents Here**: Explain the concrete trade-off in cost, speed, accuracy, determinism, explainability, or privacy. If an LLM or agent *is* genuinely the right call, say why simpler algorithms fall short.
4. **Free & Open-Source Stack**: Recommend one clear default stack (not a bloated laundry list) that can run locally or at near-zero cost, with a single escape hatch if scale or accuracy demands an upgrade.
5. **Build Path & Success Metric**: Give the shortest path to a working baseline (data needed, exact evaluation metric such as F1, PR-AUC, RMSE, MAPE, or latency, and the threshold that would justify climbing one rung higher).
6. **Hybrid Pattern (Only When Helpful)**: If pairing deterministic code/ML/DL with an LLM unlocks real value (for example, using an LLM for the 5% ambiguous cases or to translate model outputs into plain English), sketch that division of labor cleanly.

## Gotchas

- **Do not be dogmatically anti-LLM**: Sometimes a quick prompt is cheaper in engineering time than labeling 5,000 rows for a custom model, especially for prototypes, low-volume internal tasks, or highly variable language tasks. Acknowledge build-vs-buy and engineering-time trade-offs honestly.
- **Always name concrete algorithms**: Never stop at vague advice like "use machine learning" or "try deep learning." Always specify the exact algorithm(s) (e.g., LightGBM, Isolation Forest, SARIMA, TF-IDF + Logistic Regression, HDBSCAN, CP-SAT).
- **Watch out for fake "agents"**: Most workflows people call "AI agents" are really deterministic pipelines with 1 or 2 targeted LLM calls. Recommend a plain pipeline/workflow unless dynamic planning and tool selection are genuinely required.
- **Never skip the baseline**: Always advise testing a simple baseline algorithm before investing in deep learning or fine-tuning.
- **Avoid tool sprawl**: Give one crisp default toolset per recommendation instead of listing five interchangeable libraries.
- **Respect tabular dominance**: Remind users when relevant that gradient-boosted decision trees routinely outperform neural nets and LLMs on structured tabular data while running in milliseconds on a CPU.
- **Separate extraction from reasoning**: When processing messy documents, separate cheap deterministic/OCR extraction from any downstream classification or LLM summarization step.
