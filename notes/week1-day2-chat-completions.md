# Week 1 · Day 2 — Chat Completions API and OpenAI-compatible endpoints

**Started:** 2026-12-15  
**Status:** Day 2 lecture completed; learner moved to Day 3 on 2026-12-15. Individual lab and homework execution not verified.  
**Instructor notebook:** https://github.com/ed-donner/llm_engineering/blob/main/week1/day2.ipynb

## Instructor's Day 2 sequence

1. Chat Completions API: send a conversation as structured messages and ask the LLM to predict what comes next.
2. Read `OPENAI_API_KEY` from `.env` with `python-dotenv`.
3. HTTP request using `requests.post` to `https://api.openai.com/v1/chat/completions`.
4. Compare with the `OpenAI` Python client (`client.chat.completions.create`).
5. OpenAI-compatible endpoints, including optional Google Gemini API.
6. Check the local Ollama server at `http://localhost:11434`.
7. Pull/use `llama3.2` (or `llama3.2:1b`), call its compatible endpoint at `http://localhost:11434/v1`.
8. Pull/use `deepseek-r1:1.5b` via Ollama.
9. Homework: change Day 1 webpage summarization to use an open-source model locally with Ollama instead of OpenAI.

## Notes to fill as exercises are completed

- HTTP request/response JSON, choices, roles:
- OpenAI Python SDK:
- Endpoint, model and API key configuration:
- OpenAI-compatible provider differences:
- Local Ollama test results:
- DeepSeek test results:
- Day 1 summarizer migration:
- Bugs, solutions and benchmarks:

## Optional reuse of already installed model

The learner has already tried `gemma3:270m`, so for an extra experiment this can be used instead of the instructor's Llama example:

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
response = client.chat.completions.create(
    model="gemma3:270m",
    messages=[{"role": "user", "content": "Tell me a fun fact"}],
)
print(response.choices[0].message.content)
```

This is a suggested adaptation, not yet confirmed as executed.

## FDE perspective

Separate application logic from inference provider through configurable endpoint URL, model ID and credentials. Test provider compatibility, correctness, latency and security rather than assuming all models behave identically.

**Security:** never commit `.env` or API keys; a successful prefix check in the instructor notebook is not proof that a key is valid.

## Completion checklist

- [ ] HTTP Chat Completions request executed
- [ ] SDK request executed
- [ ] Ollama API accessed programmatically
- [ ] Day 1 webpage summarizer migrated to Ollama
- [ ] Results and issues recorded

## Lecture notes — Frontier models (2026-12-15)

Learner reports the Day 2 lecture starts with closed-source frontier models, followed by open-source models.

| Provider | Model family | Variants mentioned |
|---|---|---|
| OpenAI | GPT | GPT family |
| Anthropic | Claude | Haiku, Sonnet, Opus |
| Google | Gemini | Gemini family |
| xAI | Grok | Grok family |

Technical clarification (supplementary): frontier describes leading-edge capabilities, whereas closed-source describes access to model weights and implementation. These are not synonyms. Open-weight models can also be frontier models. Open-weight availability does not necessarily imply a fully open-source license or public training data. Day 1 Ollama experiments provide examples of local open-weight inference.

Next lecture topic: open-source models, including Meta; detailed coverage pending learner notes. No Day 2 lab completion inferred.

## Lecture notes — Open models, distillation and access methods

Learner's lecture notes: Meta Llama; Mistral AI Mixtral; Alibaba Cloud Qwen; Google Gemma; Microsoft Phi; DeepSeek AI DeepSeek; OpenAI GPT-OSS. Some are more precisely described as open-weight, depending on license and training transparency.

### Knowledge distillation (supplementary explanation)
A student model learns from a teacher model, for example through generated outputs, reasoning traces or probability distributions. Smaller models can reduce inference cost and memory requirements, but quality must be evaluated. DeepSeek-R1-Distill Qwen/Llama variants illustrate this technique.

### Three ways to use models (lecture notes)
1. Chat interfaces: interact through a hosted application.
2. Cloud LLM APIs: provider APIs, AWS Bedrock, Google Vertex AI, Azure ML; LangChain can integrate with these services but is an orchestration framework, not a hosting provider.
3. Download model weights and run inference directly: Hugging Face Transformers or a local runtime such as Ollama.

FDE takeaway: choose access method and model based on quality, latency, data governance, cost and operational ownership. Day 1 Ollama experiments illustrate local inference. These are lecture notes, not confirmation of Day 2 lab completion.

## Lecture progression — Chat UI, HTTP endpoint, Python SDK

Learner reports the sequence: first chat interface, then direct API endpoints, then the OpenAI Python package.

- Chat UI: manual prompts and responses.
- Direct HTTP: Python `requests.post` to `/v1/chat/completions`, bearer authorization, JSON model and messages, parse `choices[0].message.content` from response JSON.
- SDK: `from openai import OpenAI`, instantiate client, call `client.chat.completions.create(model=..., messages=...)`, read `response.choices[0].message.content`.

The SDK abstracts HTTP communication; it does not contain the model. Both programmatic approaches can call the same underlying endpoint. Java analogy (supplementary): WebClient or RestTemplate abstracts lower-level HTTP operations. Lecture progression recorded; actual successful API executions not yet confirmed.

## Final lecture notes — Ollama

Use `ollama serve` to start the server; check http://localhost:11434/ to validate availability. Download a model with `ollama pull llama3.2` and run with `ollama run llama3.2`. `ollama list` and `ollama ps` inspect downloaded and loaded models. Learner moved to Day 3; individual API outputs and homework remain unverified.
