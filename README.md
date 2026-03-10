# RAG Blueprint — A10 GPU Deployment

Helm chart for deploying the [NVIDIA RAG Blueprint 2.4.0](https://docs.nvidia.com/ai-enterprise/rag-blueprint/latest/) on Kubernetes with **real NVIDIA A10 GPUs** via Run:ai. All three NIM inference services (LLM, Embedding, Ranking) run on GPU with production NIM containers from NGC.

## Components

| Component | Image | GPU | Purpose |
|-----------|-------|-----|---------|
| **nim-llm** | `nvcr.io/nim/meta/llama-3.1-8b-instruct:1.8.6` | 1x A10 (full) | LLM inference (vLLM, 16K context) |
| **nemoretriever-embedding-ms** | `nvcr.io/nim/nvidia/llama-3.2-nv-embedqa-1b-v2:1.10.1` | 0.5x A10 (fractional) | 1024-dim embeddings |
| **nemoretriever-ranking-ms** | `nvcr.io/nim/nvidia/llama-3.2-nv-rerankqa-1b-v2:1.8.0` | 0.5x A10 (fractional) | Passage reranking (ONNX) |
| **rag-server** | `nvcr.io/nvidia/blueprint/rag-server:2.4.0` | -- | RAG orchestrator |
| **rag-frontend** | `nvcr.io/nvidia/blueprint/rag-frontend:2.4.0` | -- | Web UI (port 3000) |
| **ingestor-server** | `python:3.11-slim` | -- | Collection & document management (port 8082) |
| **milvus** | `milvusdb/milvus:v2.4.17` | -- | Vector database (FLAT index) |
| **etcd** | `quay.io/coreos/etcd:v3.5.18` | -- | Milvus metadata store |
| **rag-redis-master** | `redis:7.4` | -- | Caching |
| **rag-minio** | `minio/minio:RELEASE.2024-11-07T00-52-20Z` | -- | Object storage |

**Total: 10 pods, 2x A10 GPUs required (1 full + 2 fractional halves)**

## Architecture

```
                  +------------------+     +--------------+     +-----------------+
                  |   rag-frontend   |---->|  rag-server  |     | ingestor-server |
                  |   (port 3000)    |     |  (port 8081) |     |   (port 8082)   |
                  +------------------+     +------+-------+     +--------+--------+
                                                  |                      |
                             +--------------------+--------------------+ |
                             v                    v                    v v
                       +----------+        +-----------+        +-----------+
                       | nim-llm  |        | embedding |        |  ranking  |
                       |[A10 GPU] |        |[A10 frac] |        |[A10 frac] |
                       +----------+        +-----------+        +-----------+

                       +----------+   +------+   +-------+
                       |  milvus  |<--| etcd |   | redis |
                       +----------+   +------+   +-------+
                            ^
                       +----------+
                       |  minio   |
                       +----------+
```

## Prerequisites

- Kubernetes cluster with **NVIDIA A10 GPUs** and the NVIDIA GPU Operator
- **Run:ai** scheduler installed (uses `runai-scheduler` + GPU fractions)
- `kubectl` and `helm` v3 configured
- Run:ai project namespace (default: `runai-team-a`)
- NGC API key stored as a Kubernetes secret:
  ```bash
  kubectl create secret generic ngc-api-key \
    --from-literal=NGC_API_KEY=<your-key> \
    -n runai-team-a
  ```
- NGC image pull secret in the namespace (default: `dockerregistry-ngcapikey-nvcrio`)

## Quick Start

```bash
# Clone
git clone https://github.com/chadchappy/rag-demo-a10gpu.git
cd rag-demo-a10gpu

# Deploy
helm install rag-demo . --namespace runai-team-a

# Watch pods come up (NIMs take 5-10 min to download models)
kubectl get pods -n runai-team-a -w

# Access the UI
kubectl port-forward svc/rag-frontend 3000:3000 -n runai-team-a
# Open http://localhost:3000
```

## Configuration

Edit `values.yaml`:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `namespace` | `runai-team-a` | Target namespace |
| `imagePullSecret` | `dockerregistry-ngcapikey-nvcrio` | NGC pull secret |

### Key Environment Variables (rag-app.yaml)

| Variable | Value | Description |
|----------|-------|-------------|
| `LLM_MAX_TOKENS` | `2048` | Max completion tokens (must fit in 16K context) |
| `VECTOR_DB_TOPK` | `3` | Docs retrieved from Milvus before reranking |
| `APP_RETRIEVER_TOPK` | `2` | Docs kept after reranking for LLM context |
| `APP_RETRIEVER_SCORETHRESHOLD` | `0.25` | Min reranker confidence score |

### NIM Model Profiles (nims.yaml)

| NIM | Profile | Notes |
|-----|---------|-------|
| LLM (llama-3.1-8b) | `4f904d57...` | vLLM profile -- avoids OOM from TensorRT engine builds on A10 |
| Ranking (rerankqa-1b) | `f7391ddb...` | ONNX profile -- stable on A10, avoids TRT build |

## Troubleshooting

### Context length errors
The LLM has a 16K context window (`NIM_MAX_MODEL_LEN=16384`). If queries fail with "maximum context length" errors, reduce `VECTOR_DB_TOPK` and `APP_RETRIEVER_TOPK` to send fewer documents to the LLM.

### Ranking 500 errors (-inf scores)
The ONNX reranker can return `-inf` for very low-relevance passages, which fails JSON serialization. Keep `VECTOR_DB_TOPK` low (<=10) to avoid sending empty/irrelevant chunks to the ranker.

### NIM pods stuck in init
NIMs download models on first start (~5-10 min). Check logs: `kubectl logs <pod> -n runai-team-a -f`

### Helm upgrade conflicts with ingestor
If `helm upgrade` fails with ownership conflicts on the ingestor resources:
```bash
kubectl delete deployment ingestor-server -n runai-team-a
kubectl delete svc ingestor-server -n runai-team-a
kubectl delete configmap ingestor-service-scripts -n runai-team-a
helm upgrade rag-demo . -n runai-team-a
```

## Manage

```bash
helm list -n runai-team-a                 # Check release
helm upgrade rag-demo . -n runai-team-a   # Apply changes
helm uninstall rag-demo -n runai-team-a   # Tear down
```
