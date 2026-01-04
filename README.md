"# Industrial GraphRAG Assistant""

A **Graph-Enhanced Retrieval-Augmented Generation (RAG)** system that combines knowledge graphs with LLMs for intelligent document retrieval and question-answering.

## 📋 Overview

This project implements a sophisticated RAG pipeline that:
- **Extracts** entities and relationships from documents using LLMs
- **Stores** knowledge graphs in Neo4j for structured querying
- **Retrieves** contextually relevant information using hybrid search (vector + graph)
- **Generates** accurate answers using Llama 3.1 or alternative open-source LLMs
- **Visualizes** knowledge graphs and search results

**Use Case**: Answer complex questions about domain-specific documents by understanding relationships between entities.

---

## 🏗️ Architecture

```
Documents (dummytext.txt)
    ↓
[Chunking: 250 chars, 24 overlap]
    ↓
73 Document Chunks
    ↓
┌─────────────────────────────────────┐
│ Parallel Processing:                │
├─────────────────┬───────────────────┤
│ LLM Graph       │ Embedding Model   │
│ Transformer     │ (mxbai-embed)     │
│ (Extract        │ (Vector Index)    │
│  Entities &     │                   │
│  Relationships) │                   │
└────────┬────────┴────────┬──────────┘
         │                 │
    ┌────▼─────┐      ┌────▼──────────┐
    │  Neo4j   │      │  Vector Store │
    │ Knowledge│      │   (Neo4jVector)│
    │  Graph   │      │                │
    └────┬─────┘      └────┬───────────┘
         │                 │
         └────────┬────────┘
                  ▼
           [Hybrid Retriever]
                  ▼
           [LLM Chain]
                  ▼
              Answers
```

---

## 🛠️ Prerequisites

### System Requirements
| Component | Requirement |
|-----------|-----------|
| RAM | 4GB+ (llama3.1:8b), 5GB+ (mistral:7b), 2GB (llama3.2:1b) |
| Disk | 20GB (for models + database) |
| Docker | v20.10+ |
| Python | 3.10+ |

### Models & Sizes
| Model | Size | VRAM | Accuracy | Notes |
|-------|------|------|----------|-------|
| llama3.1:8b | ~4.7GB | 4.8GB | ⭐⭐⭐⭐⭐ | Default; requires 4GB+ VRAM |
| mistral:7b | ~4.7GB | 5GB | ⭐⭐⭐⭐ | Good alternative |
| llama3.2:1b | ~0.6GB | 2GB | ⭐⭐⭐ | Minimum footprint; lower accuracy |
| deepseek-r1:8b | ~4.7GB | 4.8GB | ⭐⭐⭐⭐⭐ | Alternative to Llama 3.1 |

**⚠️ VRAM Note**: VRAM is GPU memory, NOT system RAM. Ollama can run on CPU but will be slow. Check: `nvidia-smi` (NVIDIA) or monitor VRAM usage during inference.

---

## 📦 Installation

### 1. Clone Repository
```bash
git clone <repo-url>
cd "Industrial GraphRAG Assistant"
```

### 2. Install Python Dependencies
```bash
pip install -r requirements.txt
# OR manually:
pip install langchain langchain-community langchain-experimental langchain-ollama langchain-text-splitters
pip install neo4j python-dotenv
pip install plotly networkx pandas tqdm
pip install ollama yfiles-jupyter-graphs
```

### 3. Start Neo4j Database
```bash
docker-compose up -d
# Wait 30 seconds for Neo4j to initialize
# Verify: docker-compose ps
```

### 4. Pull LLM Models
```bash
# Primary model (requires 4.8GB VRAM):
ollama pull llama3.1:8b

# OR alternative (5GB VRAM):
ollama pull mistral:7b

# OR minimal (2GB VRAM):
ollama pull llama3.2:1b

# Embedding model (required):
ollama pull mxbai-embed-large
```

### 5. Configure Environment
Create `.env` file:
```env
NEO4J_URI=bolt://localhost:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=your_password
OPENAI_API_KEY=sk-proj-...  # Optional, for fallback
```

---

## 🚀 Usage

### Running the Pipeline

**Option A: VS Code Python Kernel** (Recommended for development)
```bash
# Open enhancing_rag_with_graph.ipynb in VS Code
# Select Python kernel: Ctrl+Shift+P → "Python: Select Interpreter"
# Run cells sequentially (Ctrl+Enter)
```

**Option B: Jupyter Lab**
```bash
pip install jupyter
jupyter lab enhancing_rag_with_graph.ipynb
```

### Pipeline Execution Steps

#### Cell 1: Install Packages
```python
# Installs all required dependencies
```

#### Cell 2-4: Initialize System
```python
# Load environment variables
# Connect to Neo4j
# Verify connection with: graph.query("RETURN 'Neo4j Connected!' as message")
```

#### Cell 5-7: Load & Chunk Documents
```python
# Loads dummytext.txt
# Chunks into 73 documents (250 chars, 24 overlap)
# Shows: Document count, sample content
```

#### Cell 8-9: Extract Knowledge Graph
```python
# CRITICAL STEP - Requires sufficient VRAM!
# LLM extracts entities and relationships
# Creates graph documents from text
# Processing time: ~20-60 minutes (depends on model)

# If you get "model requires more system memory" error:
# 1. Check available VRAM: nvidia-smi
# 2. Switch to smaller model (mistral:7b or llama3.2:1b)
# 3. Reduce NUM_DOCS_TO_PROCESS from 10 to 5
# 4. Enable GPU acceleration in Ollama settings
```

#### Cell 11-12: Index Documents
```python
# Creates vector embeddings (mxbai-embed-large)
# Stores in Neo4j vector index
# Enables hybrid search (graph + semantic)
```

#### Cell 14-17: Set Up Retrieval
```python
# Creates graph_retriever (entity-based)
# Creates vector_retriever (semantic similarity)
# Combines both for hybrid retrieval
```

#### Cell 18-19: Build Q&A Chain
```python
# Assembles RAG chain
# Integrates LLM + retrieval
# Ready for inference
```

#### Cell 20: Ask Questions
```python
# Example: "Who is Nonna Lucia? What did she teach?"
# Chain retrieves context from graph + vectors
# LLM generates answer with citations
result = chain.invoke("Your question here")
print(result)
```

---

## 🔧 Troubleshooting

### Problem: "Model requires more system memory than available"
**Solution**:
```python
# Change model in Cell 8:
llm = ChatOllama(model="mistral:7b", temperature=0, format="json")  # Smaller model
# OR
llm = ChatOllama(model="llama3.2:1b", temperature=0, format="json")  # Minimum

# Run Cell 8 again
```

### Problem: Neo4j Connection Failed
**Solution**:
```bash
# Check Docker status:
docker-compose ps
# Should show neo4j container as "Up"

# Restart if needed:
docker-compose restart neo4j

# Wait 30 seconds, then retry connection in Cell 4
```

### Problem: "No module named 'langchain.text_splitter'"
**Solution**: Already fixed in provided notebook. If error persists:
```bash
pip install langchain-text-splitters --upgrade
```

### Problem: Graph Visualization Not Showing in VS Code
**Solution**: VS Code Python kernel doesn't support Jupyter widgets. Use alternatives:
- **Option 1**: View in Neo4j Browser: http://localhost:7474
  - Username: `neo4j`
  - Password: (from .env)
  - Query: `MATCH (n) RETURN n LIMIT 100`

- **Option 2**: Open saved HTML: `knowledge_graph.html` in browser

- **Option 3**: Switch to Jupyter Lab for interactive graphs

### Problem: Slow Document Processing (>30 min for 10 docs)
**Cause**: Running LLM on CPU instead of GPU
**Solution**:
```bash
# Check GPU availability:
nvidia-smi  # For NVIDIA
rocm-smi    # For AMD

# Ensure Ollama uses GPU:
# Edit ~/.ollama/ollama.conf or environment variable
# Set: CUDA_VISIBLE_DEVICES=0  (or your GPU ID)

# Restart Ollama:
# killall ollama
# ollama serve
```

---

## 📊 Sample Questions

Once graph is populated, try:

```
- "Who is Nonna Lucia and what did she teach?"
- "What restaurants are mentioned in Tuscany?"
- "List all family members mentioned in the documents"
- "Which cities have the most restaurants?"
- "Describe the Caruso family's restaurant history"
```

---

## 📁 Project Structure

```
Industrial GraphRAG Assistant/
├── enhancing_rag_with_graph.ipynb    # Main pipeline (20 cells)
├── dummytext.txt                      # Sample data (67 lines)
├── docker-compose.yaml                # Neo4j configuration
├── neo4j/
│   └── Dockerfile                     # Neo4j 5.22.0 with APOC
├── data/
│   ├── databases/                     # Neo4j data storage
│   ├── dbms/                          # Neo4j auth
│   └── transactions/                  # Neo4j transactions
├── .env                               # Credentials (create manually)
└── README.md                          # This file
```

---

## 🔐 Security Notes

- **.env**: Contains credentials - **NEVER commit to Git**
- **Neo4j Password**: Change from default in `docker-compose.yaml`
- **API Keys**: Store securely; don't log credentials
- **Database Access**: Limit Neo4j to localhost (default)

---

## 🎯 Key Technologies

| Tool | Purpose | Version |
|------|---------|---------|
| LangChain | RAG framework | 0.0.x+ |
| Neo4j | Graph database | 5.22.0 |
| Ollama | Local LLM runtime | Latest |
| Llama 3.1 | Language model | 8B |
| mxbai-embed | Embeddings | Latest |
| Docker | Container runtime | 20.10+ |

---

## 📈 Performance Metrics

**Tested on**: 2GB RAM system (struggles), 4GB+ VRAM recommended

| Task | Time | Notes |
|------|------|-------|
| Document loading | 2 sec | Trivial; 73 chunks |
| Graph extraction (1 doc) | 1-2 min | Depends on LLM size |
| Embedding creation | 30 sec | Fast; parallel |
| Single query | 5-10 sec | LLM inference |

**Bottleneck**: Graph extraction with large models. Use mistral:7b or llama3.2:1b for 2GB systems.

---

## 📝 Citation

If you use this project, cite:
```
Industrial GraphRAG Assistant: Graph-Enhanced RAG with Local LLMs
Implements: LangChain GraphRAG pipeline + Neo4j + Ollama
```

---

## 📧 Support

- **Neo4j Docs**: https://neo4j.com/docs/
- **LangChain**: https://python.langchain.com/
- **Ollama**: https://ollama.ai/
- **Troubleshooting**: Check cell outputs in notebook for error details

---

**Last Updated**: 2024
**Status**: Production-ready (with RAM constraints noted)
" 
