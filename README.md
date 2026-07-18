# Emoji SigLIP 2 + UMAP Space Explorer

An interactive web dashboard for exploring and searching 3,921 emojis in a 2D/3D projected vector space. 

This repository is pre-configured for instant **cloud deployment** (e.g. via Portainer or standard Docker Compose) on CPU-only hosts without requiring GPU or indexing resources.

---

## Architecture & Optimization

1. **Pre-Embedded Database (`qdrant_storage/`)**:
   - Contains all **3,921 indexed emojis** (including base characters, skin-tone variations, and custom modifier components).
   - The database is pre-populated with 768-dimensional vision embeddings extracted using `google/siglip2-base-patch16-224` and projected via UMAP.
   - **No indexing takes place at startup**, avoiding high memory/time consumption and GPU dependencies.

2. **CPU-Optimized Inference**:
   - The FastAPI backend runs PyTorch on **CPU only** (~170MB container size) to generate embeddings for user search queries.
   
3. **Hybrid Search System**:
   - Resolves the zero-shot domain gap of CLIP/SigLIP models on clipart illustrations by combining vector cosine similarity with direct keyword matching on emoji names, short names, and subcategories.

---

## Deployment (Docker Compose / Portainer)

### Option 1: Portainer Stack
1. Create a new **Stack** in Portainer.
2. Select **Repository** as the build method.
3. Reference this GitHub repository URL.
4. Set the Compose file path to `docker-compose.yml`.
5. Deploy the stack.

### Option 2: Local / Server Compose
Clone the repository and run:
```bash
docker compose up --build -d
```

Once running, the application will be accessible at:
👉 **`http://<server-ip>:8015`**

---

## Simple Text Search API (No UMAP)

If you or a collaborator want to retrieve search results as a simple list of Unicode emojis (without loading the UMAP page or handling image assets), you can query the `/api/search/unicode` GET endpoint.

### Example Request
```bash
curl "http://<server-ip>:8015/api/search/unicode?q=flying+saucer&limit=3"
```

### Example Response
```json
[
  "🛸",
  "🥏",
  "🕳️"
]
```

This endpoint is completely self-contained, does not require an LLM, and utilizes the pre-embedded SigLIP 2 vector database on CPU for semantic lookup.

---

## Repository Structure

```text
├── app/
│   ├── main.py             # FastAPI backend (query embedding on CPU)
│   ├── static/             # JS/CSS assets (Plotly.js visual interface)
│   └── templates/          # HTML index template
├── img-apple-160/          # All 3,921 indexed emoji images
├── qdrant_storage/         # Pre-populated Qdrant database data
├── Dockerfile              # CPU-only Python Docker configuration
├── docker-compose.yml      # Service link orchestrator
└── requirements.txt        # Slim python package requirements
```
