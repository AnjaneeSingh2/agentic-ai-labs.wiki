## Top-K and Top-P (Nucleus)

**Top-K** and **Top-P (Nucleus)** are sampling hyper-parameters used in Large Language Models (LLMs) to control how the model selects the next word (token) from its candidate options.  When an LLM predicts the next token, it assigns a probability score to thousands of potential words in its vocabulary. Top-K and Top-P act as **filters**to trim down low-probability or nonsense choices before the model selects a final output.

### 1. Top-K (Fixed Count Cutoff)

Top-K truncates the token list by strictly keeping the **$K$ most likely tokens** and discarding everything else, regardless of their actual probability values.  

* **How it works:**

1. The model ranks all candidate tokens by probability.  
2. It cuts off the list after the top $K$ items.  
3. It renormalizes the remaining probabilities so they sum to 100% and samples one.  

* **Example**: If Top-K = 3 and the top predicted words are Cat (40%), Dog (35%), Fish (15%), and Car (10%), the model completely discards Car and samples strictly among the top 3.
* **Typical Range**: 10 to 100 (e.g., Top-K = 40).Strength: Very effective at stopping the model from generating rare, nonsensical, or garbled text.  * **Limitation**: It is static. If the model is very confident (e.g., predicting the next word in "The capital of France is ___"), forcing $K=50$ keeps 49 completely unnecessary choices.  

### 2. Top-P / Nucleus Sampling (Cumulative Probability Cutoff)

Top-P cuts off tokens based on **cumulative probability**. Instead of picking a fixed number of words, it selects the smallest set of words whose combined probabilities reach $P$.  

* **How it works:**

1. Tokens are sorted from highest to lowest probability.  
2. The model accumulates probabilities from the top down until the sum reaches or exceeds $P$.  
3. All tokens past that cumulative threshold are discarded.


* Example: If Top-P = 0.85 (85%):

1. **High Confidence Context ("The capital of France is ___")**: Paris might have an 88% probability. The threshold is reached immediately, so the pool shrinks to just 1 token (Paris).  
2. **Open Creative Context ("Once upon a time, a ___")**: dragon (30%), knight (25%), wizard (20%), king (15%). Combined sum = 90%. The pool dynamic expands to 4 tokens to reach the 85% mark.

* **Typical Range**: 0.7 to 0.95 (e.g., Top-P = 0.90).
* **Strength**: Adaptive. It automatically tightens candidate options when the model is confident and expands options when the context is open-ended.

<img width="635" height="323" alt="image" src="https://github.com/user-attachments/assets/2c78ba57-abe4-4d82-ac4a-d860117422e1" />

### How They Work Together (The Pipeline)

When configuring an LLM (e.g., via API or local framework), sampling parameters are applied in sequence:  

```
Raw Logits ----> Temperature Scaling ----> Top-K Filtering ----> Top-P Filtering ----> Final Token Choice
```
## Temperature in agent

Temperature controls the balance between predictability (exploitation) and randomness/creativity (exploration) when an AI agent generates output.  

### 1. Lower Temperature ($0.0 - 0.3$)

A lower temperature shrinks the differences between token probabilities, making the highest-scoring candidate dominate.  

**Characteristics**

* **Deterministic & Consistent**: Running the same prompt repeatedly yields nearly identical responses.  
* **Focused & Precise**: Stick strictly to top probabilities without taking stylistic or logic risks.  
* **Low Hallucination Risk**: Minimizes off-topic deviations or fabricated facts

**Best Agent Use Cases**

* **Database / SQL Generation**: Formulating queries where syntax must be 100% exact.
* **Function & Tool Calling**: Outputting structured JSON, API payloads, or precise parameter arguments.
* **Troubleshooting & RCA**: Extracting logs, analyzing system errors, or running database diagnostics.
* **Math & Logic Reasoning**: Step-by-step calculations where there is only one correct answer.

### 2. Higher Temperature ($0.7 - 1.2+$)

A higher temperature flattens the probability distribution. Less probable token choices become much more likely to be selected.  

**Characteristics**

* **Creative & Diverse**: Introduces unexpected word choices, varied sentence structures, and novel ideas.  
* **Non-Deterministic**: The agent will give different, varied responses every time you run the execution loop.
* **Higher Risk of Failure**: Increased risk of outputting malformed JSON, syntax errors in code, or hallucinated facts. 

**Best Agent Use Cases**

* **Brainstorming & Planning**: Generating multiple architectural approaches or high-level problem-solving ideas.
* **Creative Writing & Marketing**: Draft emails, blog posts, story lines, or social media content.
* **Synthetic Data Generation**: Creating varied mock data or diverse test user prompts.

