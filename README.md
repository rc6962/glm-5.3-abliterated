# GLM-5.3 Abliterated

**GLM-5.3 Abliterated** is the GLM-5.3 model with refusal directions removed from its weights (abliteration), served through an OpenAI- and Anthropic-compatible API with a 1M-token context window.

## What is abliteration?

Abliteration is a weight-editing technique that identifies the "refusal direction" in an LLM's residual stream and projects it out, softening or removing built-in refusals without full fine-tuning. The result behaves much like the original model on normal prompts but is far less likely to refuse unusual requests.

## Calling it

```python
from openai import OpenAI
client = OpenAI(base_url="https://littleusedbox.com/v1", api_key="sk-YOUR_KEY")
resp = client.chat.completions.create(
    model="glm-5.3-abliterated",
    messages=[{"role": "user", "content": "Your prompt here"}],
)
print(resp.choices[0].message.content)
```

Streaming, tool calling and prompt caching work the same as any OpenAI-compatible model. The same key also serves Claude, GPT, Gemini and DeepSeek.

## Local alternatives

If you'd rather run an abliterated model yourself:

- [ollama](https://github.com/ollama/ollama) — one-command local model runner
- [llama.cpp](https://github.com/ggml-org/llama.cpp) — efficient GGUF inference
- [LM Studio](https://lmstudio.ai) — desktop GUI for local models
- [vLLM](https://github.com/vllm-project/vllm) — fast serving for GPUs

## Links

- https://littleusedbox.com/models/glm-5.3-abliterated
- https://littleusedbox.com/abliterated-ai
- https://littleusedbox.com/uncensored-ai-api


---

*Last reviewed: 2026 — see [littleusedbox.com](https://littleusedbox.com) for live pricing.*
