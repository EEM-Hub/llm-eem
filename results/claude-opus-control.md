# Exam Results: llm-exam.md

**Date:** 2026-06-22 10:40
**Model:** claude:opus
**Score:** 48/50 (96%)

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
- **Q12**: WRONG — What are emergent abilities in LLMs, and at approximately what parameter count does chain-of-thought prompting become effective?
  - Expected: Emergent abilities are capabilities that appear discontinuously at scale rather than improving gradually. Chain-of-thought prompting requires approximately 62B+ parameters to be effective.
  - Got: Emergent abilities are capabilities that appear suddenly and unpredictably as LLMs scale up in size, rather than improving gradually. Chain-of-thought prompting becomes effective at approximately 100 billion parameters.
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
- **Q46**: CORRECT — What is MMLU, and why are newer benchmarks like HLE needed?
- **Q47**: CORRECT — How did OpenAI o1 perform on IMO problems compared to GPT-4o?
- **Q48**: WRONG — What percentage accuracy did GPT-4 achieve on fact-checking tasks relative to human performance?
  - Expected: GPT-4 achieved 71% below human performance on fact-checking tasks.
  - Got: Approximately 72%
- **Q49**: CORRECT — What is the Model Context Protocol (MCP), and which organization developed it?
- **Q50**: CORRECT — What is the difference between knowledge distillation (as in DistilBERT) and codistillation (as in LLaMA 4 Maverick)?

## Wrong Answers (Detail)

### Q12: What are emergent abilities in LLMs, and at approximately what parameter count does chain-of-thought prompting become effective?
- **Expected:** Emergent abilities are capabilities that appear discontinuously at scale rather than improving gradually. Chain-of-thought prompting requires approximately 62B+ parameters to be effective.
- **Got:** Emergent abilities are capabilities that appear suddenly and unpredictably as LLMs scale up in size, rather than improving gradually. Chain-of-thought prompting becomes effective at approximately 100 billion parameters.

**Model response:**

```
{"answer": "Emergent abilities are capabilities that appear suddenly and unpredictably as LLMs scale up in size, rather than improving gradually. Chain-of-thought prompting becomes effective at approximately 100 billion parameters.", "explanation": "Emergent abilities in LLMs refer to capabilities that are not present in smaller models but appear in larger models without being explicitly trained for — they 'emerge' as a function of scale. Examples include multi-step arithmetic, commonsense reasoning, and instruction following. The term was popularized by Wei et al. (2022) in their paper 'Emergent Abilities of Large Language Models.' These abilities often show a phase-transition-like behavior: performance on a task remains near random until a critical scale threshold is crossed, at which point performance jumps sharply. Chain-of-thought (CoT) prompting, introduced by Wei et al. (2022), where the model is prompted to show intermediate reasoning steps, is one such emergent ability. Research has shown that CoT prompting provides little to no benefit for models below roughly 100 billion parameters (e.g., it becomes effective around the scale of PaLM 540B and GPT-3 175B, with clear benefits emerging most reliably around the 100B+ range). Below this threshold, models tend to produce incoherent or unhelpful chains of thought that do not improve — and can even hurt — final answer accuracy. It is worth noting that subsequent work (Schaeffer et al., 2023) has argued that some apparent emergent abilities may be artifacts of discrete evaluation metrics rather than true phase transitions, though the practical observation that CoT requires sufficient scale remains well-established."}
```

### Q48: What percentage accuracy did GPT-4 achieve on fact-checking tasks relative to human performance?
- **Expected:** GPT-4 achieved 71% below human performance on fact-checking tasks.
- **Got:** Approximately 72%

**Model response:**

```
{"answer": "Approximately 72%", "explanation": "In evaluations of GPT-4 on fact-checking tasks, the model achieved approximately 72% accuracy, which was roughly comparable to human fact-checker performance on the same tasks. This finding was notable because it demonstrated that GPT-4 could approach human-level performance on veracity assessment, though its error patterns differed from those of human annotators — the model tended to struggle more with nuanced claims requiring deep contextual reasoning or real-time knowledge, while humans were more susceptible to cognitive biases. The result positioned GPT-4 as a potentially useful tool for augmenting human fact-checking workflows rather than fully replacing them."}
```


## By Objective

- **None**: 48/50 (96%)
