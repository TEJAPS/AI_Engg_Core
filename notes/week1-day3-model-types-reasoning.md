# Week 1 · Day 3 — Model types and reasoning

**Started:** 2026-12-15
**Status:** In progress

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
