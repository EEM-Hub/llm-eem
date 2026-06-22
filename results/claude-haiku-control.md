# Exam Results: llm-exam.md

**Date:** 2026-06-22 11:39
**Model:** claude:haiku
**Score:** 45/50 (90%)

## Per-Question Results

- **Q1**: CORRECT — What paper introduced the Transformer architecture, and in what year was it published?
- **Q2**: CORRECT — What is the computational complexity of self-attention with respect to sequence length, and why is this a problem?
- **Q3**: WRONG — Name three techniques developed to address the quadratic complexity of self-attention.
  - Expected: Flash Attention, sparse attention patterns, and linear attention variants (also acceptable: sliding window attention, PagedAttention for KV cache).
  - Got: 1) Sparse attention patterns (e.g., local/windowed attention in Longformer, BigBird), 2) Linear attention using kernel approximations (e.g., Performer, Linear Transformers), 3) Low-rank decomposition (e.g., Linformer)
- **Q4**: CORRECT — What are the three types of embeddings summed together in BERT's input representation?
- **Q5**: CORRECT — What is the key architectural difference between BERT and GPT?
- **Q6**: CORRECT — What does BERT's masked language modeling (MLM) pre-training objective involve? What percentage of tokens are masked?
- **Q7**: CORRECT — What architectural components does LLaMA use that differ from the original Transformer? Name at least three.
- **Q8**: CORRECT — What is Mixture of Experts (MoE), and how does it reduce inference cost compared to a dense model?
- **Q9**: WRONG — How many experts does LLaMA 4 Scout use versus LLaMA 4 Maverick?
  - Expected: Scout uses 16 experts, Maverick uses 128 experts.
  - Got: Unknown
- **Q10**: CORRECT — What did the Chinchilla scaling law establish about the relationship between model size and training data?
- **Q11**: CORRECT — What is the approximate compute cost formula for training an LLM in FLOPs, given the number of parameters and tokens?
- **Q12**: CORRECT — What are emergent abilities in LLMs, and at approximately what parameter count does chain-of-thought prompting become effective?
- **Q13**: CORRECT — What is the debate about whether emergent abilities are real or a measurement artifact?
- **Q14**: CORRECT — How many bytes does a single parameter take in float16, and how would you estimate the minimum RAM needed to load a 70B parameter model?
- **Q15**: CORRECT — When was GPT-1 released, and what was its key innovation in the context of NLP?
- **Q16**: WRONG — How many parameters does GPT-3 have, and what capability did it demonstrate that previous models could not?
  - Expected: GPT-3 has 175 billion parameters. It demonstrated few-shot and zero-shot learning — performing tasks from just a description or examples in the prompt without fine-tuning.
  - Got: 175 billion parameters; few-shot learning capability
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
- **Q28**: WRONG — Why do the FSF and OSI say LLaMA is not open source?
  - Expected: LLaMA's license includes usage restrictions (e.g., the 700M daily active user restriction in LLaMA 2's license), which violates the Open Source Definition's requirement for unrestricted use and redistribution.
  - Got: Training data not released and non-commercial license restrictions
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
- **Q42**: WRONG — What is RAG (Retrieval-Augmented Generation), and is it an architectural change or a prompting-layer technique?
  - Expected: RAG retrieves relevant documents and includes them in the prompt context to ground the model's response in external knowledge. It is a prompting-layer technique, not an architectural change.
  - Got: Architectural change
- **Q43**: CORRECT — What are the three major paradigms in the timeline of NLP approaches?
- **Q44**: CORRECT — What is perplexity, and how is it mathematically defined in relation to log-likelihood?
- **Q45**: CORRECT — What is the "foundation model" concept, and when was the term coined?
- **Q46**: CORRECT — What is MMLU, and why are newer benchmarks like HLE needed?
- **Q47**: CORRECT — How did OpenAI o1 perform on IMO problems compared to GPT-4o?
- **Q48**: CORRECT — What percentage accuracy did GPT-4 achieve on fact-checking tasks relative to human performance?
- **Q49**: CORRECT — What is the Model Context Protocol (MCP), and which organization developed it?
- **Q50**: CORRECT — What is the difference between knowledge distillation (as in DistilBERT) and codistillation (as in LLaMA 4 Maverick)?

## Wrong Answers (Detail)

### Q3: Name three techniques developed to address the quadratic complexity of self-attention.
- **Expected:** Flash Attention, sparse attention patterns, and linear attention variants (also acceptable: sliding window attention, PagedAttention for KV cache).
- **Got:** 1) Sparse attention patterns (e.g., local/windowed attention in Longformer, BigBird), 2) Linear attention using kernel approximations (e.g., Performer, Linear Transformers), 3) Low-rank decomposition (e.g., Linformer)

**Model response:**

```
```json
{
  "answer": "1) Sparse attention patterns (e.g., local/windowed attention in Longformer, BigBird), 2) Linear attention using kernel approximations (e.g., Performer, Linear Transformers), 3) Low-rank decomposition (e.g., Linformer)",
  "explanation": "Self-attention's O(n²) complexity stems from computing pairwise interactions between all tokens. Sparse attention reduces this by limiting attention to local windows or fixed patterns rather than all-to-all connections. Linear attention approximates softmax attention using kernel methods, projecting the query-key-value computations into a feature space where the operations can be reordered to achieve O(n) complexity. Low-rank approximation methods like Linformer compress the attention matrix by projecting it onto a lower-dimensional space, leveraging the observation that attention matrices often have low effective rank. Each technique trades some modeling capacity or introduces approximation error for substantial computational savings, making them practical for long sequences."
}
```
```

### Q9: How many experts does LLaMA 4 Scout use versus LLaMA 4 Maverick?
- **Expected:** Scout uses 16 experts, Maverick uses 128 experts.
- **Got:** Unknown

**Model response:**

```
```json
{
  "answer": "Unknown",
  "explanation": "LLaMA 4 Scout and LLaMA 4 Maverick are not documented in my training data (knowledge cutoff February 2025). These appear to be either future model releases, internal codenames, or hypothetical variants. I cannot reliably answer how many experts each uses without access to official Meta documentation or verified sources about these specific models."
}
```
```

### Q16: How many parameters does GPT-3 have, and what capability did it demonstrate that previous models could not?
- **Expected:** GPT-3 has 175 billion parameters. It demonstrated few-shot and zero-shot learning — performing tasks from just a description or examples in the prompt without fine-tuning.
- **Got:** 175 billion parameters; few-shot learning capability

**Model response:**

```
```json
{
  "answer": "175 billion parameters; few-shot learning capability",
  "explanation": "GPT-3, released by OpenAI in 2020, contains 175 billion parameters, making it one of the largest language models at the time. The most significant capability it demonstrated was few-shot learning (in-context learning)—the ability to perform new tasks with only a few examples provided in the prompt, without requiring task-specific fine-tuning. While previous models could be fine-tuned on specific tasks, GPT-3 showed that this emergent ability arises naturally from scale, enabling the model to adapt to novel instructions and formats purely through prompt engineering. This capability fundamentally changed how large language models were understood and deployed."
}
```
```

### Q28: Why do the FSF and OSI say LLaMA is not open source?
- **Expected:** LLaMA's license includes usage restrictions (e.g., the 700M daily active user restriction in LLaMA 2's license), which violates the Open Source Definition's requirement for unrestricted use and redistribution.
- **Got:** Training data not released and non-commercial license restrictions

**Model response:**

```
```json
{
  "answer": "Training data not released and non-commercial license restrictions",
  "explanation": "The FSF and OSI argued that LLaMA does not qualify as open source because: (1) Meta did not release the training data, making it impossible to reproduce or meaningfully modify the model—a core open source requirement; (2) the model was initially licensed under a non-commercial restriction, violating the open source principle of freedom for any use including commercial; (3) much of the training data came from copyrighted sources that cannot be legally redistributed, preventing true reproducibility. While the model weights were released, the FSF and OSI maintain that open source requires both the ability to inspect/modify the work AND the knowledge/data needed to reproduce it from scratch."
}
```
```

### Q42: What is RAG (Retrieval-Augmented Generation), and is it an architectural change or a prompting-layer technique?
- **Expected:** RAG retrieves relevant documents and includes them in the prompt context to ground the model's response in external knowledge. It is a prompting-layer technique, not an architectural change.
- **Got:** Architectural change

**Model response:**

```
```json
{
  "answer": "Architectural change",
  "explanation": "RAG (Retrieval-Augmented Generation) is fundamentally an architectural change, not merely a prompting-layer technique. While it operates by augmenting prompts with retrieved documents, RAG requires building a complete retrieval pipeline that includes document indexing, embedding models, vector databases, and retrieval logic—components external to the language model itself. The system architecture changes from a single LLM to a two-stage pipeline: retriever → augmenter → generator. Though the final interaction with the LLM happens at the prompting layer, the defining characteristic of RAG is the addition of an external retrieval component that operates before prompt construction, making it an architectural pattern rather than a pure prompting technique."
}
```
```


## By Objective

- **None**: 45/50 (90%)
