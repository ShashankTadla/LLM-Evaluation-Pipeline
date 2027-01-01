# LLM Evaluation Pipeline for RAG Applications

A locally hosted Retrieval-Augmented Generation (RAG) application with an automated evaluation pipeline for assessing LLM-generated answers.

The system uses Ollama for local model inference and evaluates retrieval quality, answer requirements, abstention behavior, and response latency.

## Features

- RAG-based employee handbook assistant
- Semantic search using text embeddings and cosine similarity
- Local LLM inference using Ollama
- Six automated evaluation metrics
- YAML-based configuration
- JSONL evaluation datasets
- JSON-based evaluation result storage
- Failure diagnosis and Streamlit dashboard

## Technology Stack

- Python
- Ollama
- Qwen 2.5 (1.5B)
- NumPy
- Pandas
- Scikit-learn
- Streamlit
- YAML
- JSONL

## Models Used

| Component | Model |
|---|---|
| Answer Generation | qwen2.5:1.5b |
| Text Embeddings | nomic-embed-text |
| Evaluation | Code-based scorers |

## Evaluation Metrics

- Retrieval Hit
- Evidence Recall
- Reciprocal Rank
- Must Contain
- Correct Abstention
- Response Latency

## Evaluation Results

The application was tested using 15 sample questions across easy, tricky, and unanswerable categories.

| Evaluation | Result |
|---|---:|
| Handbook chunks indexed | 43 |
| Easy sample checks | 5/5 |
| Tricky retrieval checks | 5/5 |
| Correct abstention | 4/5 |
| Responses within 15 seconds | 15/15 |
| Application crashes | 0 |

These results represent sample evaluations rather than full-dataset accuracy.

## Dataset

The project uses a fictional Acme Robotics Employee Handbook containing nine documents covering company policies, compensation, safety, expenses, and employee guidelines.

## Local Setup

### 1. Install dependencies

```bash
uv sync
```

### 2. Download Ollama models

```bash
ollama pull qwen2.5:1.5b
ollama pull nomic-embed-text
```

### 3. Run the RAG application

```bash
python -m evaluation.app
```

### 4. Run evaluation

```bash
python -m evaluation.run_eval --limit 5 --workers 1 --scorers must_contain,retrieval_hit,evidence_recall,reciprocal_rank,latency_ok
```

## Project Structure

- `app.py` – RAG application
- `run_eval.py` – Evaluation runner
- `code_scorers.py` – Automated scoring metrics
- `llm_judge_scorers.py` – LLM-as-judge evaluation
- `diagnose.py` – Failure analysis
- `dashboard.py` – Evaluation dashboard
- `configs/` – YAML configurations
- `datasets/` – Evaluation datasets

## Acknowledgements

Based on the original [LLM Evaluation Pipeline](https://github.com/cris-m/llm-evaluation-pipeline) educational project, with local model configuration and evaluation experiments adapted for this implementation."# LLM-Evaluation-Pipeline" 
