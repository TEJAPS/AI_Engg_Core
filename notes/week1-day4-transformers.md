# Week 1 · Day 4 — Understanding Transformers

**Started:** 2026-12-16
**Status:** In progress

Learner confirmed transition from Day 3 to Day 4, Understanding Transformers.

## Lecture notes
Pending learner takeaways.

## Supplementary learning outline (not verified instructor syllabus)
Tokenization, embeddings, positional information, self-attention, transformer blocks, context windows and next-token prediction.

## Lecture notes — Rise of Transformers

Learner timeline: 2017 Attention Is All You Need introduced Transformer architecture; 2018 GPT-1; 2019 GPT-2; 2020 GPT-3; 2022 RLHF and ChatGPT; 2023 GPT-4; 2024 GPT-4o.

Supplementary context: GPT-1 117M parameters, GPT-2 largest variant 1.5B, GPT-3 largest variant 175B (~1496x GPT-1). GPT-4 and GPT-4o parameter counts not officially disclosed. RLHF helped align instruction-following behavior; GPT-4o introduced native multimodal capabilities. GPT stands for Generative Pre-trained Transformer. Original Transformer paper: https://arxiv.org/abs/1706.03762 . Supplementary historical details not independently source-verified in this session. Day 4 remains in progress.

## Lecture notes — Transformer advantages and alternative architectures

Learner notes: Transformer architecture is scalable, supports more parameters and efficient processing. Alternatives mentioned: 'space architectures' and hybrid architecture. Interpreted 'space architectures' as State Space Models (SSMs), pending confirmation.

Supplementary explanation: Transformers enable parallel token processing during training and distributed scaling; standard full attention scales quadratically with sequence length and autoregressive generation remains sequential. SSMs (e.g. Mamba, Mamba-2) update a state and can scale linearly with sequence length. Hybrid architectures (e.g. Jamba, Zamba) combine attention and SSM layers. Actual performance depends on implementation and workload. FDE relevance: evaluate latency, memory, context performance, accuracy and cost. Examples and explanations are supplementary, not verified lecture content.

## Lecture notes — LSTM, RNN and evolution of AI engineering

Learner notes: LSTM is a type of RNN, discussed for deeper understanding and compared favorably with Transformers, but parallel processing was a limitation. Along the way: prompt engineers; copilots (Microsoft Copilot, GitHub Copilot); context engineering (RAG); agentic AI (Claude Code, Cursor Agents).

Supplementary clarification: LSTM uses gated cell and hidden states to mitigate vanishing gradients and retain sequence information. Recurrent state dependencies limit parallelization across sequence positions. Transformers support parallel token processing during training, though autoregressive generation is sequential. LSTM can outperform Transformers on some workloads but is not universally better. Context engineering encompasses RAG, memory, instructions and tool results. Agentic AI combines these with planning, tool execution and feedback. These approaches coexist rather than strictly replacing each other. FDE relevance: combine prompts, context, tools, security and evaluation for reliable deployments.

## Lecture notes — Parameter scaling from millions to trillions

Learner notes: GPT, Llama and DeepSeek parameter scaling; GPT-1 117M, GPT-2 1.5B, GPT-3 175B, GPT-4 1.76T, latest frontier models up to 10T. Clarification: GPT-4 1.76T is an unofficial estimate, and 10T is an unverified lecture figure, not a confirmed current maximum.

Supplementary context: parameters are learned numerical values (weights/biases). Llama 2 variants 7B/13B/70B; Llama 3.1 8B/70B/405B; DeepSeek-V3 and full DeepSeek-R1 671B total, 37B active per token. Mixture of Experts activates a subset per token, reducing compute relative to activating all weights but not eliminating storage requirements. FDE relevance: memory, latency, cost, accuracy and deployment constraints; larger does not necessarily mean better. Supplementary figures not independently source-verified this session.

## Lecture notes — Introducing tokens

Learner notes: initial neural language models predicted the next character in a sequence; later word-level models predicted the next word; the breakthrough was using chunks of text called tokens.

Supplementary clarification: character-, word- and subword-level approaches coexist; modern subword tokenizers can represent whole words, word fragments, punctuation, whitespace or byte-level units. Character-level models have small vocabularies but longer sequences; word-level models have large vocabularies and unfamiliar-word challenges; subword approaches balance vocabulary and sequence length. Tokenizer maps text to token IDs, which are mapped to embeddings for transformer processing. Examples are illustrative, not verified tokenizer output. Rough English estimate: 1000 tokens ~750 words, varies by model/language/content. FDE relevance: token budgets, API costs, context windows, RAG chunking and latency.
