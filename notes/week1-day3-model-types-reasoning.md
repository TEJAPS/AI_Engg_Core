# Week 1 · Day 3 — Model types and reasoning

**Started:** 2026-12-15
**Status:** Lecture coverage completed by transition to Day 4; individual exercises unverified

## Learner lecture notes
- Base models: sequence completion / next-token prediction.
- Chat/instruct variants: additional training for instruction following and conversational style; conceptual transition from GPT to ChatGPT; system prompts guide behaviour.
- Reasoning/thinking models: additional reasoning before final output, useful for complex problem solving.
- Hybrid models: chat/instruct plus reasoning capabilities; examples discussed Gemini 2.5 Pro and GPT-5.
- Budget forcing: extend reasoning computation; s1 paper and the word `Wait`.
- Model selection: reasoning for problem solving, chat for interactive and creative use cases, base for fine-tuning new skills.

## Supplementary technical clarifications
- Model categories are conceptual, not a universal training pipeline. Reasoning models need not expose private reasoning; some expose generated traces or summaries.
- Budget forcing controls inference-time computation in suitable models; it does not automatically convert arbitrary models into reasoning models. The s1 technique extends generation by suppressing termination and appending `Wait`. More reasoning can increase latency and cost without guaranteeing accuracy.
- Base or instruct models may be suitable for fine-tuning depending on the objective; base models are not always preferable.
- FDE application: route simple requests to efficient chat models and complex tasks to reasoning models; evaluate quality, latency and token cost.

## Research reference
- s1: Simple test-time scaling — https://arxiv.org/abs/2501.19393 (supplementary reference, paper not independently reviewed in this session).

## Progress
Lecture notes captured; hands-on exercises and Day 3 completion not yet confirmed.

## Lecture notes — Foundation vs frontier models and chat products

Learner's topics: foundation model vs frontier model; model families and their chat products.

| Provider | Model family | Chat product (lecture terminology) |
|---|---|---|
| OpenAI | GPT | ChatGPT |
| Anthropic | Claude | Claude |
| Google | Gemini | Gemini / Gemini Advanced |
| xAI | Grok | Grok |
| DeepSeek AI | DeepSeek | DeepSeek Chat |

Supplementary clarification: foundation models are broadly trained and adaptable to downstream tasks; frontier models are at or near leading-edge capabilities. These categories overlap, and neither implies a particular licensing model. Foundation and base model are not strictly synonymous. A chat product is an application around models, potentially including UI, history, orchestration, tools and safety. FDE relevance: build enterprise applications around existing models with RAG, agents, security and evaluation. Product naming follows lecture terminology; current branding not independently verified.

## Lecture notes — Limitations of frontier models

Learner identified three limitations: specialized domains, limited knowledge, and confidently making mistakes.

Supplementary explanation: specialized or proprietary domain expertise may be missing; training knowledge may be outdated or incomplete; models can hallucinate plausible but incorrect information. Mitigations include domain fine-tuning and RAG, retrieval and tool calling for external knowledge, and grounding, evaluations, guardrails and human oversight for reliability. These mitigate rather than eliminate limitations. FDE takeaway: production reliability requires engineering beyond simply integrating a frontier model.

## Lecture progress — 2026-12-16

Learner reports Week 1 Day 3 lecture 24, **Agentic AI in Action: Deep Research, Claude Code, and Agent Mode** (11 min), in progress. Screenshot also shows lecture 23, Testing Claude, Gemini, Grok & DeepSeek with ChatGPT Deep Research (12 min), unchecked; completion not independently confirmed. Lecture 24 content and exercises pending learner notes.

## Course resource — Outsmart LLM competition game (2026-12-16)

Learner reports the instructor discusses the LLM competition game as part of frontier models: https://edwarddonner.com/outsmart/ . Game mechanics and results not yet inspected or confirmed. Supplementary FDE connection: comparative model evaluation, including reasoning, instruction following, accuracy, creativity and consistency; these are suggested evaluation dimensions, not verified game rules.

- 2026-12-16: Learner moved to Day 4, Understanding Transformers. Day 3 lecture coverage treated as complete based on transition; individual exercises and lecture checkbox completion unverified. [Day 4 notes]( https://github.com/TEJAPS/AI_Engg_Core/blob/main/notes/week1-day4-transformers.md).
