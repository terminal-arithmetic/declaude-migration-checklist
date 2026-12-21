# Model Replacement Matrix

Open-weight and local alternatives by hardware tier. Model families and sizes change quickly, so check current releases and licenses before you commit. Pick the smallest model that passes your Phase 5 tests.

## By hardware tier

| Hardware tier | Typical memory | Model size to target | Example open-weight families | Common runtimes |
| --- | --- | --- | --- | --- |
| Laptop or mini PC (CPU, or integrated GPU) | 16 to 32 GB RAM | 3B to 8B, quantized; small mixture-of-experts models with few active parameters | Llama, Qwen, Gemma, Mistral, Phi, Nemotron | Ollama, LM Studio, llama.cpp |
| Enthusiast desktop or Mac | 24 to 64 GB VRAM or unified memory | 8B to 32B, quantized | Llama, Qwen, Gemma, Mistral, DeepSeek distilled models, Nemotron | Ollama, LM Studio, llama.cpp, MLX (Apple Silicon) |
| Workstation | 64 to 128 GB+ VRAM or unified memory | 32B to 70B+, or large mixture-of-experts models | Llama, Qwen, DeepSeek, Mistral, Nemotron | llama.cpp, vLLM, SGLang |
| Small server or multi-GPU | 128 GB+ VRAM | Large dense or mixture-of-experts models, longer context, several users | Llama, Qwen, DeepSeek, Mistral | vLLM, SGLang, TensorRT-LLM |

## By task

| Task | What to look for | Replacement approach |
| --- | --- | --- |
| Coding and agentic terminal work | Tool use, long context, instruction following | A coding-capable open-weight model in an agent that reads `AGENTS.md`; test on your own repo |
| Writing and editing | Style control, consistency | A mid-size instruct model plus your saved style guide and examples |
| Research and summarization | Faithful citation, low hallucination | An instruct model plus retrieval over your sources, with citation checks |
| Document Q&A | Grounding in private files | Local retrieval (RAG) over your documents, running on hardware you own |
| Private or regulated data | Data stays on your hardware | Local runtime only; no third-party API calls |

## Selection rules

1. **Open weights first.** You can download, inspect, and keep the model.
2. **OpenAI-compatible API.** Keeps you free to swap models and runtimes.
3. **Two options per critical workflow.** Avoid trading one lock-in for another.
4. **Test on your own tasks.** Benchmarks are a starting point, not a verdict.
5. **Check the license.** Some open-weight licenses have usage conditions.
