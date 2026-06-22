# Exam Results: llm-exam.md

**Date:** 2026-06-22 11:27
**Model:** claude:haiku
**Score:** 45/50 (90%)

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
- **Q13**: WRONG — What is the debate about whether emergent abilities are real or a measurement artifact?
  - Expected: Some researchers argue emergent abilities are artifacts of the metrics used (discontinuous metrics like exact-match create apparent thresholds), while others maintain they represent genuine qualitative capability jumps.
  - Got: The debate centers on metric choice: accuracy metrics show discontinuous emergence, while log-probability metrics show smooth scaling.
- **Q14**: CORRECT — How many bytes does a single parameter take in float16, and how would you estimate the minimum RAM needed to load a 70B parameter model?
- **Q15**: CORRECT — When was GPT-1 released, and what was its key innovation in the context of NLP?
- **Q16**: CORRECT — How many parameters does GPT-3 have, and what capability did it demonstrate that previous models could not?
- **Q17**: CORRECT — When was ChatGPT launched, and what technique was applied after GPT-3 to make it conversational?
- **Q18**: CORRECT — What is GPT-4's key capability advancement over GPT-3?
- **Q19**: CORRECT — What two pre-training tasks does BERT use?
- **Q20**: WRONG — How does RoBERTa differ from BERT in its training approach?
  - Expected: RoBERTa removed the Next Sentence Prediction task, used larger batch sizes, and trained on more data with dynamic masking.
  - Got: RoBERTa (2019) removes Next Sentence Prediction (NSP) and uses larger mini-batch sizes and more training data compared to BERT, while maintaining the same architecture.
- **Q21**: CORRECT — What innovation does ELECTRA introduce compared to BERT's MLM?
- **Q22**: CORRECT — What is DeBERTa's key architectural contribution?
- **Q23**: CORRECT — Who is Claude named after, and what is the significance?
- **Q24**: CORRECT — What is Constitutional AI, and how does it differ from standard RLHF?
- **Q25**: CORRECT — What is the three-tier naming convention Anthropic uses for Claude models?
- **Q26**: CORRECT — What context window size did Claude 2.1 support?
- **Q27**: WRONG — How did LLaMA 1 13B compare to GPT-3 175B in benchmarks?
  - Expected: LLaMA 1 13B outperformed GPT-3 175B on most benchmarks despite having roughly 13x fewer parameters.
  - Got: Llama 1 13B outperformed GPT-3 175B on most NLP benchmarks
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
  - Got: I am unsure
- **Q47**: CORRECT — How did OpenAI o1 perform on IMO problems compared to GPT-4o?
- **Q48**: CORRECT — What percentage accuracy did GPT-4 achieve on fact-checking tasks relative to human performance?
- **Q49**: CORRECT — What is the Model Context Protocol (MCP), and which organization developed it?
- **Q50**: WRONG — What is the difference between knowledge distillation (as in DistilBERT) and codistillation (as in LLaMA 4 Maverick)?
  - Expected: Knowledge distillation trains a smaller student model to mimic a larger teacher model's outputs (DistilBERT retains 95% of BERT's performance with 60% of parameters). Codistillation trains models of similar size collaboratively — Maverick was codistilled from the larger Behemoth model during training rather than after.
  - Got: The beliefs do not explicitly distinguish codistillation as a separate technique from standard knowledge distillation. Both DistilBERT and Llama 4 Maverick appear to be knowledge distillation applied at different scales.

## Wrong Answers (Detail)

### Q13: What is the debate about whether emergent abilities are real or a measurement artifact?
- **Expected:** Some researchers argue emergent abilities are artifacts of the metrics used (discontinuous metrics like exact-match create apparent thresholds), while others maintain they represent genuine qualitative capability jumps.
- **Got:** The debate centers on metric choice: accuracy metrics show discontinuous emergence, while log-probability metrics show smooth scaling.

**Model response:**

```
```json
{
  "answer": "The debate centers on metric choice: accuracy metrics show discontinuous emergence, while log-probability metrics show smooth scaling.",
  "explanation": "Emergent abilities in LLMs appear to exhibit different characteristics depending on measurement methodology. When evaluated using accuracy metrics, models appear to show step-function discontinuities at certain scale thresholds, suggesting genuine emergent capabilities. However, when the same phenomena are measured using log-probability metrics (loss-based measures), the same underlying behavior exhibits smooth, continuous scaling curves across model sizes. This metric-dependent appearance suggests that emergent abilities may be a measurement artifact rather than a true discontinuity in capability—the underlying model performance scales smoothly, but thresholding at specific accuracy levels creates the illusion of sudden capability jumps. The debate reflects a deeper question about whether discontinuous improvements in task performance represent fundamentally new capabilities or simply reflect the arbitrary choice of evaluation metric."
}
```
```

### Q20: How does RoBERTa differ from BERT in its training approach?
- **Expected:** RoBERTa removed the Next Sentence Prediction task, used larger batch sizes, and trained on more data with dynamic masking.
- **Got:** RoBERTa (2019) removes Next Sentence Prediction (NSP) and uses larger mini-batch sizes and more training data compared to BERT, while maintaining the same architecture.

**Model response:**

```
```json
{
  "answer": "RoBERTa (2019) removes Next Sentence Prediction (NSP) and uses larger mini-batch sizes and more training data compared to BERT, while maintaining the same architecture.",
  "explanation": "BERT uses two simultaneous pretraining tasks—Masked Language Modeling (MLM) and Next Sentence Prediction (NSP)—whereas RoBERTa eliminates the NSP task. Beyond this objective modification, RoBERTa increases the mini-batch size during training and trains on larger amounts of data. These training modifications represent systematic ablations of BERT's pretraining design choices, demonstrating that BERT's specific design decisions could be improved while preserving its core architectural foundation."
}
```
```

### Q27: How did LLaMA 1 13B compare to GPT-3 175B in benchmarks?
- **Expected:** LLaMA 1 13B outperformed GPT-3 175B on most benchmarks despite having roughly 13x fewer parameters.
- **Got:** Llama 1 13B outperformed GPT-3 175B on most NLP benchmarks

**Model response:**

```
```json
{"answer": "Llama 1 13B outperformed GPT-3 175B on most NLP benchmarks", "explanation": "This comparison is a canonical example demonstrating that data scaling matters more than parameter scaling for model performance. Despite having only 13 billion parameters compared to GPT-3's 175 billion (7.6x smaller), Llama 1 achieved superior performance on most standard NLP benchmarks. This result, along with similar evidence from the Chinchilla scaling work, established that training data volume is a more important scaling lever than raw parameter count, fundamentally reshaping how the field approached model development and directly motivating the data-intensive training strategies adopted by subsequent Llama generations."}
```
```

### Q46: What is MMLU, and why are newer benchmarks like HLE needed?
- **Expected:** MMLU (Massive Multitask Language Understanding) tests knowledge across many academic subjects. Newer benchmarks like HLE are needed because frontier models have saturated MMLU scores, making it less useful for distinguishing model capabilities.
- **Got:** I am unsure

**Model response:**

```
```json
{"answer": "I am unsure", "explanation": "My knowledge indicates that MMLU and Humanity's Last Exam (HLE) are both key LLM benchmarks, but I do not have sufficient detail in my beliefs about what MMLU specifically measures, what its limitations are, or why HLE was created as a newer benchmark to address those limitations. To answer this question properly, I would need information about MMLU's domain coverage, difficulty level, and the specific gaps that motivated the development of HLE."}
```
```

### Q50: What is the difference between knowledge distillation (as in DistilBERT) and codistillation (as in LLaMA 4 Maverick)?
- **Expected:** Knowledge distillation trains a smaller student model to mimic a larger teacher model's outputs (DistilBERT retains 95% of BERT's performance with 60% of parameters). Codistillation trains models of similar size collaboratively — Maverick was codistilled from the larger Behemoth model during training rather than after.
- **Got:** The beliefs do not explicitly distinguish codistillation as a separate technique from standard knowledge distillation. Both DistilBERT and Llama 4 Maverick appear to be knowledge distillation applied at different scales.

**Model response:**

```
```json
{"answer": "The beliefs do not explicitly distinguish codistillation as a separate technique from standard knowledge distillation. Both DistilBERT and Llama 4 Maverick appear to be knowledge distillation applied at different scales.", "explanation": "According to the beliefs, knowledge distillation is validated across the full spectrum from BERT-scale (DistilBERT retaining 95% performance at 60% of parameters, 110M→66M) to frontier-scale (Llama 4 Maverick codistilled from the unreleased ~2T-parameter Behemoth). The key difference appears to be scale: DistilBERT performs small-scale compression of a ~100M parameter model, while Maverick performs frontier-scale distillation from an enormous unreleased model. The term 'codistillation' is used only in the context of Maverick without explicit technical definition distinguishing it from standard knowledge distillation. The beliefs establish both as examples of a single distillation capability validated across scales, rather than fundamentally different techniques."}
```
```


## By Objective

- **None**: 45/50 (90%)
