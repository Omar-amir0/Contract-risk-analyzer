# Contract Risk RAG Prototype

A hackathon prototype for preparing a contract reference knowledge base and checking retrieval against a synthetic test contract. The current project stores reference chunks in a persistent local Chroma database. It does not yet generate LLM risk ratings or include a Streamlit app.

## Project layout

```text
contractRisk/
├── codes/           # Jupyter notebooks and optional API helper modules
├── database/        # Persistent Chroma data (created/used by the ingestion notebook)
├── knowledge_base/  # Two reference PDFs plus a synthetic test contract
├── uploads/         # Reserved for future uploaded contracts
├── requirements.txt
└── README.md
```

The synthetic contract is for testing retrieval only. It is not a source of legal guidance and is not indexed into the reference collection.

## Use the project virtual environment on Windows

From PowerShell in the project root, create the environment if needed and install the current project dependencies:

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install --upgrade pip
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

These commands call the venv's Python directly, so PowerShell script activation policy does not need to be changed. In VS Code, select `venv\Scripts\python.exe` as the Python interpreter and choose the same interpreter as the notebook kernel. To register a named Jupyter kernel:

```powershell
.\venv\Scripts\python.exe -m ipykernel install --user --name contract-risk --display-name "Python (contract-risk venv)"
```

## Notebook workflow

Open the `codes/` folder in VS Code and select the `Python (contract-risk venv)` kernel (or the venv interpreter).

1. `Rag_ingestion.ipynb` extracts the two reference PDFs, cleans text, creates page- and heading-aware chunks, embeds them with `BAAI/bge-m3`, and refreshes their records in `database/chroma_contract_risk`.
2. `RAG_retrieval.ipynb` is retrieval-only. It reads the existing Chroma collection, runs topic smoke checks, and automatically reads the synthetic test contract from `knowledge_base/` and compares its clauses with reference passages. It does not change the collection.
3. `Final_API (1).ipynb` is an optional local retrieval API prototype. Its helper-generation cell writes `codes/retrieval.py` and `codes/api.py`; it does not create an LLM answer or risk score. The service can run locally with the command in that notebook.

**Ingestion caution:** the embedding/storage cell in the first notebook recomputes vectors and replaces records for the two reference PDFs. It can take several minutes, especially the first time while `BAAI/bge-m3` downloads. Do not rerun it just to inspect retrieval; use `RAG_retrieval.ipynb` instead. The Chroma folder is local persistent data and should not be deleted unless you intend to rebuild it.

## Current dependencies

The focused `requirements.txt` lists only packages used by the current notebooks and optional API prototype. It includes `rank_bm25` for the new hybrid retrieval cell; `CrossEncoder` comes from `sentence-transformers`. The reranker downloads separately on first use. Future LLM and Streamlit dependencies can be added when that app is implemented.

## Git and sensitive files

Do not commit `venv/`, `.venv/`, model caches, or confidential contract uploads. Keep only synthetic or approved demo documents in the repository.
