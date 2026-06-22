# Exam Results: llm-exam.md

**Date:** 2026-06-22 11:00
**Model:** claude:sonnet
**Score:** 47/50 (94%)

## Per-Question Results

- **Q1**: CORRECT — What paper introduced the Transformer architecture, and in what year was it published?
- **Q2**: CORRECT — What is the computational complexity of self-attention with respect to sequence length, and why is this a problem?
- **Q3**: CORRECT — Name three techniques developed to address the quadratic complexity of self-attention.
- **Q4**: CORRECT — What are the three types of embeddings summed together in BERT's input representation?
- **Q5**: CORRECT — What is the key architectural difference between BERT and GPT?
- **Q6**: CORRECT — What does BERT's masked language modeling (MLM) pre-training objective involve? What percentage of tokens are masked?
- **Q7**: CORRECT — What architectural components does LLaMA use that differ from the original Transformer? Name at least three.
- **Q8**: CORRECT — What is Mixture of Experts (MoE), and how does it reduce inference cost compared to a dense model?
- **Q9**: CORRECT — How many experts does LLaMA 4 Scout use versus LLaMA 4 Maverick?
- **Q10**: CORRECT — What did the Chinchilla scaling law establish about the relationship between model size and training data?
- **Q11**: CORRECT — What is the approximate compute cost formula for training an LLM in FLOPs, given the number of parameters and tokens?
- **Q12**: CORRECT — What are emergent abilities in LLMs, and at approximately what parameter count does chain-of-thought prompting become effective?
- **Q13**: CORRECT — What is the debate about whether emergent abilities are real or a measurement artifact?
- **Q14**: CORRECT — How many bytes does a single parameter take in float16, and how would you estimate the minimum RAM needed to load a 70B parameter model?
- **Q15**: CORRECT — When was GPT-1 released, and what was its key innovation in the context of NLP?
- **Q16**: CORRECT — How many parameters does GPT-3 have, and what capability did it demonstrate that previous models could not?
- **Q17**: CORRECT — When was ChatGPT launched, and what technique was applied after GPT-3 to make it conversational?
- **Q18**: CORRECT — What is GPT-4's key capability advancement over GPT-3?
- **Q19**: CORRECT — What two pre-training tasks does BERT use?
- **Q20**: CORRECT — How does RoBERTa differ from BERT in its training approach?
- **Q21**: CORRECT — What innovation does ELECTRA introduce compared to BERT's MLM?
- **Q22**: CORRECT — What is DeBERTa's key architectural contribution?
- **Q23**: CORRECT — Who is Claude named after, and what is the significance?
- **Q24**: CORRECT — What is Constitutional AI, and how does it differ from standard RLHF?
- **Q25**: CORRECT — What is the three-tier naming convention Anthropic uses for Claude models?
- **Q26**: CORRECT — What context window size did Claude 2.1 support?
- **Q27**: CORRECT — How did LLaMA 1 13B compare to GPT-3 175B in benchmarks?
- **Q28**: CORRECT — Why do the FSF and OSI say LLaMA is not open source?
- **Q29**: CORRECT — What is Grouped Query Attention (GQA), and what are LLaMA 3's specific head counts?
- **Q30**: CORRECT — What happened with LLaMA 1's model weights in March 2023?
- **Q31**: CORRECT — What is RLHF, and what are the main steps in the standard LLM alignment pipeline?
- **Q32**: CORRECT — What is sycophancy in LLMs, and what training technique is it attributed to?
- **Q33**: CORRECT — What did Anthropic's sleeper agents research demonstrate about safety training?
- **Q34**: CORRECT — What is prompt injection, and why is it considered the primary security concern for LLMs?
- **Q35**: CORRECT — What is speculative decoding, and how does it speed up inference?
- **Q36**: CORRECT — What is PagedAttention, and which inference framework introduced it?
- **Q37**: CORRECT — Name at least three LLM inference optimization techniques.
- **Q38**: CORRECT — What is the difference between static and dynamic quantization?
- **Q39**: CORRECT — Describe the Byte Pair Encoding (BPE) tokenization procedure.
- **Q40**: CORRECT — What tokenizer does BERT use, and what is its vocabulary size?
- **Q41**: CORRECT — What is chain-of-thought prompting, and what is the trigger phrase for zero-shot CoT?
- **Q42**: CORRECT — What is RAG (Retrieval-Augmented Generation), and is it an architectural change or a prompting-layer technique?
- **Q43**: CORRECT — What are the three major paradigms in the timeline of NLP approaches?
- **Q44**: CORRECT — What is perplexity, and how is it mathematically defined in relation to log-likelihood?
- **Q45**: CORRECT — What is the "foundation model" concept, and when was the term coined?
- **Q46**: WRONG — What is MMLU, and why are newer benchmarks like HLE needed?
  - Expected: MMLU (Massive Multitask Language Understanding) tests knowledge across many academic subjects. Newer benchmarks like HLE are needed because frontier models have saturated MMLU scores, making it less useful for distinguishing model capabilities.
  - Got: MMLU and HLE are both task-specific LLM benchmarks, with HLE being newer, but my beliefs don't contain details about what MMLU specifically measures or why HLE was needed.
- **Q47**: CORRECT — How did OpenAI o1 perform on IMO problems compared to GPT-4o?
- **Q48**: WRONG — What percentage accuracy did GPT-4 achieve on fact-checking tasks relative to human performance?
  - Expected: GPT-4 achieved 71% below human performance on fact-checking tasks.
  - Got: 71%
- **Q49**: CORRECT — What is the Model Context Protocol (MCP), and which organization developed it?
- **Q50**: WRONG — What is the difference between knowledge distillation (as in DistilBERT) and codistillation (as in LLaMA 4 Maverick)?
  - Expected: Knowledge distillation trains a smaller student model to mimic a larger teacher model's outputs (DistilBERT retains 95% of BERT's performance with 60% of parameters). Codistillation trains models of similar size collaboratively — Maverick was codistilled from the larger Behemoth model during training rather than after.
  - Got: I am uncertain about the specific technical difference

## Wrong Answers (Detail)

### Q46: What is MMLU, and why are newer benchmarks like HLE needed?
- **Expected:** MMLU (Massive Multitask Language Understanding) tests knowledge across many academic subjects. Newer benchmarks like HLE are needed because frontier models have saturated MMLU scores, making it less useful for distinguishing model capabilities.
- **Got:** MMLU and HLE are both task-specific LLM benchmarks, with HLE being newer, but my beliefs don't contain details about what MMLU specifically measures or why HLE was needed.

**Model response:**

```
```json
{"answer": "MMLU and HLE are both task-specific LLM benchmarks, with HLE being newer, but my beliefs don't contain details about what MMLU specifically measures or why HLE was needed.", "explanation": "My knowledge base confirms that MMLU and Humanity's Last Exam are both task-specific benchmarks used to evaluate LLM capabilities, and that they exist alongside other evaluation methods like LMArena and perplexity metrics. However, I don't have beliefs that explain what MMLU stands for, what specific tasks or domains it covers, or what limitations motivated the development of newer benchmarks like HLE. The beliefs note that the evaluation landscape includes multiple paradigms coexisting, but don't characterize the specific relationship between these two benchmarks or whether model performance saturation on MMLU drove the need for more challenging evaluations."}
```
```

### Q48: What percentage accuracy did GPT-4 achieve on fact-checking tasks relative to human performance?
- **Expected:** GPT-4 achieved 71% below human performance on fact-checking tasks.
- **Got:** 71%

**Model response:**

```
```json
{"answer": "71%", "explanation": "According to my knowledge, GPT-4 achieved 71% fact-checking accuracy in 2023, which was below the accuracy of human fact-checkers. This demonstrates that while GPT-4 showed substantial capability in fact-checking tasks, it still fell short of human-level performance in this domain, suggesting that fact-checking remains a challenging task requiring capabilities that extend beyond what the model had fully mastered at that time."}
```
```

### Q50: What is the difference between knowledge distillation (as in DistilBERT) and codistillation (as in LLaMA 4 Maverick)?
- **Expected:** Knowledge distillation trains a smaller student model to mimic a larger teacher model's outputs (DistilBERT retains 95% of BERT's performance with 60% of parameters). Codistillation trains models of similar size collaboratively — Maverick was codistilled from the larger Behemoth model during training rather than after.
- **Got:** I am uncertain about the specific technical difference

**Model response:**

```
```json
{"answer": "I am uncertain about the specific technical difference", "explanation": "Based on my beliefs, I know that knowledge distillation (as in DistilBERT) involves a larger pre-trained teacher model compressing its capability into a smaller student model, achieving 95% performance with 60% of parameters. I also know that Llama 4 Maverick was 'codistilled' from the unreleased Behemoth model (~2T parameters), while Scout was trained from scratch. However, my beliefs do not contain an explicit definition of what 'codistillation' means or how it differs technically from standard knowledge distillation. The 'co-' prefix might suggest simultaneous or joint training, but without explicit knowledge of this distinction in my belief set, I cannot confidently explain the difference."}
```
```


## By Objective

- **None**: 47/50 (94%)
