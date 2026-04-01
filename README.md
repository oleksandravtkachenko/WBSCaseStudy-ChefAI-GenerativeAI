# WBSCaseStudy-ChefAI-GenerativeAI
🍳 RAG-powered recipe chatbot finds recipes from 13k dishes based on user's ingredients. Built with LlamaIndex, Groq, and Gradio.
---

## What It Does

- **Ingredient-based search** — tell the bot what you have and it finds the closest matching recipe
- **General questions** — ask "what to cook for dinner?" and get a simple recipe suggestion
- **Missing ingredients** — clearly shows what extra items you need
- **Filters** — filter by complexity, max cooking time, and number of servings
- **Streaming output** — results appear word by word for a smooth experience

---

## Tech Stack

| Layer | Tool |
|---|---|
| Dataset | 13k Recipes SQLite database |
| Embeddings | HuggingFace `sentence-transformers/all-MiniLM-L6-v2` |
| Vector Store | LlamaIndex `VectorStoreIndex` |
| LLM | Groq API — `llama-3.1-8b-instant` |
| UI | Gradio |
| Storage | Google Drive (index persistence) |
| Environment | Google Colab |

---

## Architecture

```
User input (ingredients or question)
        │
        ▼
build_retrieval_query() — strips fillers, formats ingredient query
        │
        ▼
LlamaIndex VectorStoreIndex — semantic search across 13k recipes
        │
        ▼
ContextChatEngine — passes retrieved recipes to LLM as context
        │
        ▼
Groq LLM (llama-3.1-8b-instant) — selects best match, formats output
        │
        ▼
Gradio UI — streams response word by word
```

---

## Features

- Finds closest recipe match from 13,000 recipes using semantic search
- Shows servings, cooking time, and complexity per recipe
- Lists up to 3 missing ingredients clearly
- Filters by complexity (easy / medium / hard), max time, and servings
- Simple recipe mode for general questions
- Fallback logic — always returns a result even when filters are strict
- Word-by-word streaming for fast perceived response time

---

## Dataset

13k Recipes dataset by Joseph Martinez:
https://github.com/josephrmartinez/recipe-dataset

File used: `13k-recipes.db` (SQLite)
Columns: `Title`, `Ingredients`, `Instructions`

---

## How to Run

### First Session (builds the index)
1. Open the notebook in Google Colab
2. Add your API key to Colab Secrets:
   - `GROQ_API_KEY` — get free at console.groq.com
   - `HF_TOKEN` - get free at Hugging Face
3. Mount Google Drive when prompted
4. Run all blocks in order (Block 1 through Block 13)
5. Blocks 9, 10 build and save the vector index to Drive — takes ~40 minutes

### Return Sessions (loads saved index)
1. Run Block 1 — install dependencies
2. Run Block 2 — API keys
3. Run Block 3 — mount Drive
4. Run Block 4 — LLM setup
5. Skip Blocks 9-10 — run Block 11 to load saved index
6. Run Block 11, 12, 13 — chatbot and UI

---

## Block Order Reference

| Block | Description | Run every session? |
|---|---|---|
| 1 | Install dependencies | Yes |
| 2 | API keys | Yes |
| 3 | Mount Google Drive | Yes |
| 4 | LLM setup + test | Yes |
| 5 | Download dataset | First time only |
| 6 | Explore database | Optional |
| 7 | Load and parse documents | Yes |
| 7.1. | Verify metadata | Optional |
| 8 | Chunk documents | Yes |
| 9 | Creating vector with embeddings | First time only |
| 10 | Creating a vector database | First time only |
| 11 | Load index from Drive | Yes (skip Blocks 9-10) |
| 12 | Build Chatbot | Yes |
| 12.1. | get_retriever + is_general_question | Yes |
| 13 | Gradio UI | Yes |

---

## Requirements

```
!pip install -q llama-index-core
!pip install -q llama-index-llms-groq
!pip install -q llama-index-readers-file
!pip install -q llama-index-embeddings-huggingface
!pip install -q llama-index-embeddings-instructor
!pip install -q sentence-transformers
!pip install -Uqqq gradio==6.3.0
```

---

## Author

Oleksandra Tkachenko
Data Science Student
GitHub: github.com/oleksandravtkachenko
