# Local agentic RAG with LangGraph and OpenVINO

This notebook builds a retrieval-augmented generation (RAG) pipeline as a [LangGraph](https://langchain-ai.github.io/langgraph/) graph, where the LLM decides what to do next instead of always running the same steps. Both the LLM and the embedding model run locally with [OpenVINO GenAI](https://github.com/openvinotoolkit/openvino.genai).

## Notebook contents

- Download [Qwen2.5-1.5B-Instruct](https://huggingface.co/OpenVINO/Qwen2.5-1.5B-Instruct-int4-ov) (INT4) and [bge-base-en-v1.5](https://huggingface.co/OpenVINO/bge-base-en-v1.5-int8-ov) (INT8), already converted to OpenVINO IR.
- Build a vector store from OpenVINO documentation with embeddings computed by `openvino_genai.TextEmbeddingPipeline`.
- Build a LangGraph graph that:
  - routes each question to the knowledge base or to a direct answer,
  - grades the retrieved chunks and keeps only the relevant ones,
  - rewrites the search query and retrieves again when nothing relevant is found,
  - generates the answer from a context limited to a token budget.
- Follow the path the graph takes for each question.

## Installation Instructions

This is a self-contained example that relies solely on its own code. The models are small enough to run on CPU.

For details, please refer to the [Installation Guide](https://github.com/openvinotoolkit/openvino_notebooks/blob/latest/README.md#-installation-guide).

<img referrerpolicy="no-referrer-when-downgrade" src="https://static.scarf.sh/a.png?x-pxid=5b5a4db0-7875-4bfb-bdbd-01698b5b1a77&file=notebooks/llm-agentic-rag-langgraph/README.md" />
