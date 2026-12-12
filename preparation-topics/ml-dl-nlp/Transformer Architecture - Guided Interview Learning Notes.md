# Transformer Architecture — Detailed Guided Learning Record

> **Purpose:** Preserve the detailed, interview-oriented Transformer learning session, including explanations, examples, architecture flows, learner questions, corrections, and interview checks.
>
> **Record note:** This is a detailed reconstruction of the learning conversation from the conversation context available for this document. It preserves the concepts, examples, Q&A, and teaching sequence, but it is not a verbatim export of every message in the original chat thread.

---

## Learning approach

The learner wanted to deepen their intuitive understanding of Transformer architecture for Senior AI Engineer / AI Architect interviews. They had basic familiarity with Transformers but found the original *Attention Is All You Need* paper difficult and preferred an incremental, intuitive explanation style. The session proceeded one concept at a time, with short interview checks and gentle corrections.

The learner later felt mentally fatigued after covering many concepts in one sitting and chose to pause the remaining topics. The final decoder-output stages were then completed separately.

---

# Part 1 — Transformer overview

The original Transformer (2017) has an **Encoder** and a **Decoder**.

- **Encoder:** reads the input sequence and produces contextual representations for its tokens.
- **Decoder:** generates output tokens autoregressively. In encoder-decoder models, it can also use the encoder's output through cross-attention.

```text
Input tokens
     |
     v
  Encoder
     |
     v
Contextual representations ------------------+
                                            |
Target tokens / previous output              |
     |                                      |
     v                                      |
  Decoder <---------------------------------+
     |
     v
Generated output tokens
```

Common Transformer architecture families:

| Family | Example | Typical purpose |
|---|---|---|
| Encoder-only | BERT | Text understanding |
| Decoder-only | GPT, Llama | Autoregressive generation |
| Encoder-decoder | BART, T5, original Transformer | Input-to-output tasks such as summarization and translation |

The learner had previously worked with BART-based summarization, so BART was used as a practical anchor for encoder-decoder concepts.

---

# Part 2 — Static embeddings vs contextual representations

## Initial token embedding

A token ID is used to look up an initial vector in an embedding table. The same token ID initially receives the same embedding regardless of context.

Example:

- “The **bank** is near the river.”
- “I deposited money in the **bank**.”

At the embedding lookup stage, the token `bank` starts with the same embedding in both sentences.

## Contextual representation

As the token passes through Transformer layers, self-attention allows it to gather information from surrounding tokens. Its representation becomes context-dependent.

```text
Token ID: bank
     |
     v
Embedding lookup
     |
     +--> same initial embedding for both uses
     |
     v
Transformer layers + self-attention
     |
     +--> contextual representation in river context
     |
     +--> different contextual representation in money context
```

**Key distinction:**

- Token embedding: initial lookup representation.
- Contextual representation: representation produced by Transformer layers after processing context.

The learner confirmed this distinction.

---

# Part 3 — Positional information

## Why is position needed?

Self-attention by itself does not inherently encode the order of tokens. Word order changes meaning:

- “The cat chased the dog.”
- “The dog chased the cat.”

The model needs position information to distinguish the sequences.

The original Transformer combines token embeddings with positional encodings:

```text
Input representation = Token embedding + Positional encoding
```

or:

`X = E + PE`

The original paper uses fixed sinusoidal positional encoding:

`PE(pos, 2i)   = sin(pos / 10000^(2i / d_model))`

`PE(pos, 2i+1) = cos(pos / 10000^(2i / d_model))`

The learner found the mathematical generation method unclear and chose to defer the detailed mathematics. The intuitive understanding was retained:

- Positional encoding: where the token is / its position in the sequence.
- Self-attention: how the token relates to other tokens.

Modern methods include learned positional embeddings and RoPE (used by many modern decoder-only models, including Llama-family models). These were noted but not explored in depth at that point.

---

# Part 4 — Self-attention and Q/K/V

## What self-attention does

Self-attention allows each token to decide how much information to gather from other tokens in the same sequence.

For example, in “The bank is near the river,” the representation of `bank` can gather useful context from `river`.

## Query, Key, Value

The input representation `X` is projected through learned linear transformations:

`Q = XW_Q`

`K = XW_K`

`V = XW_V`

Intuition:

- **Query (Q):** What information am I looking for?
- **Key (K):** What information do I contain that could match a query?
- **Value (V):** What information can I contribute if I am attended to?

Q and K determine compatibility / relevance scores. V contains the content that gets aggregated.

The learner correctly explained that:

1. Query(bank) represents what the `bank` token is looking for.
2. Key(river) represents matching information offered by `river`.
3. A high Query–Key score means the learned representations are compatible / relevant for attention.

**Nuance:** A high attention weight is a learned relevance signal. It is not necessarily a direct semantic explanation or proof of causality.

---

# Part 5 — Scaled dot-product attention

The formula is:

`Attention(Q, K, V) = softmax((QK^T) / sqrt(d_k)) V`

## Step-by-step

1. **QKᵀ:** Compute compatibility scores between queries and keys.
2. **Scale by √dₖ:** Control the magnitude of dot products. As dimensions grow, dot products can become large. Large scores can make softmax overly peaked and gradients very small. Scaling helps stabilize training.
3. **Softmax:** Convert scores into normalized attention weights that sum to 1.
4. **Weighted sum of V:** Use the weights to combine Value vectors into the contextual output.

```text
Query and Key vectors
        |
        v
     QK^T scores
        |
        v
  Divide by sqrt(d_k)
        |
        v
      Softmax
        |
        v
  Attention weights
        |
        v
 Weighted sum of Values
        |
        v
Contextual representation
```

## Scaling vs softmax

- Scaling controls score magnitude and helps avoid an excessively peaked softmax.
- Softmax converts scores into normalized attention weights.

Example: if `bank` assigns weights `river = 0.8` and `near = 0.1`, the Value vector for `river` contributes much more to the resulting contextual representation than the Value for `near`.

## Why is V needed?

Q and K produce relevance scores. Without V, the operation would identify relevance but would not aggregate the actual content into a contextual representation.

The learner understood this distinction.

---

# Part 6 — Multi-head attention

Multiple attention heads perform separate attention operations in parallel, each with its own learned Q/K/V projections.

Different heads may learn complementary patterns—for example, syntactic, semantic, positional, or coreference-related patterns. These roles are illustrative and are not hard-coded.

For head `i`:

`head_i = Attention(Q_i, K_i, V_i)`

Then:

`MultiHead = Concat(head_1, ..., head_h) W_O`

```text
                 Input X
                   |
        +----------+----------+
        |          |          |
        v          v          v
      Head 1     Head 2     Head h
    Attention  Attention   Attention
        |          |          |
        +----------+----------+
                   |
                   v
              Concatenate
                   |
                   v
             Output projection W_O
                   |
                   v
          Combined representation
```

Example:

- `d_model = 768`
- `h = 12` heads
- Per-head dimension = `768 / 12 = 64`

Concatenation keeps the head outputs separate before the output projection. If they were simply added immediately, the head outputs would be merged earlier. The output projection `W_O` then mixes information across heads and projects the result back to `d_model`.

The learner correctly answered that multiple heads allow different relationships to be modeled in parallel and that 768 dimensions divided among 12 heads gives 64 dimensions per head.

---

# Part 7 — Feed-forward network (FFN)

Attention exchanges information across tokens. The FFN applies a nonlinear transformation to each token's contextual representation.

The original Transformer FFN is:

`FFN(x) = max(0, xW₁ + b₁)W₂ + b₂`

(ReLU is used in the original paper.)

Typical dimensions:

`d_model → larger hidden dimension → d_model`

Example:

`512 → 2048 → 512`

## Why expand the dimension?

The expansion creates a richer intermediate feature space in which nonlinear feature transformations can be learned. The second projection returns to `d_model`, allowing the output to be combined with the residual input.

The FFN uses the same parameters at each token position, but processes each token representation independently. It does not directly exchange information across tokens.

**Key distinction:**

- Self-attention: cross-token information exchange.
- FFN: per-token nonlinear feature transformation.

The learner correctly noted that without self-attention, an FFN alone cannot directly model relationships between tokens.

---

# Part 8 — Residual connections and LayerNorm

## Residual connection

A residual connection adds the input of a sublayer to its output:

`Output = X + Sublayer(X)`

This creates a direct information path, helps preserve the input signal, and improves gradient flow through deep networks.

The learner initially described the original input as passing through to the next layer; the refinement was that the input is **added** to the sublayer's transformed output, not simply copied unchanged.

## LayerNorm

In the original Transformer (Post-LN), a sublayer is followed by residual addition and LayerNorm:

`LayerNorm(X + Sublayer(X))`

The original encoder layer can be written conceptually as:

`H = LayerNorm(X + MultiHeadAttention(X))`

`Y = LayerNorm(H + FFN(H))`

LayerNorm normalizes across the feature dimensions of an individual token representation, then applies learnable scale and shift parameters:

`LN(x) = gamma * (x - mu) / sqrt(sigma^2 + epsilon) + beta`

Illustrative input:

`x = [2, 4, 6, 8]`

Mean = 5; variance = 5. Before learnable scale and shift, normalized values are approximately:

`[-1.34, -0.45, 0.45, 1.34]`

LayerNorm helps stabilize activation behavior and optimization. It should not be described simply as “bringing values into a fixed range.”

## BatchNorm vs LayerNorm

- BatchNorm normalizes a feature across examples in a batch.
- LayerNorm normalizes across features within an individual representation (such as one token's hidden vector), independently of other examples in the batch.

LayerNorm is widely used in Transformers because it works naturally with variable sequence lengths and does not depend on batch statistics in the same way as BatchNorm.

**Architecture note:** The original Transformer uses Post-LN. Many modern Transformers use Pre-LN, where normalization occurs before attention or FFN. The detailed comparison was left for later.

---

# Part 9 — Encoder architecture

An original Transformer encoder layer contains two sublayers:

1. Multi-head self-attention
2. Position-wise FFN

Each sublayer has a residual connection and LayerNorm (Post-LN in the original design).

The original paper stacks six encoder layers.

“Identical layers” means they have the same architecture, not shared weights. Each layer learns its own parameters.

The encoder output contains a contextual vector for each input token. Conceptually, for one example its shape is:

`(sequence_length, d_model)`

It is not automatically one pooled sentence vector.

Each successive layer transforms/refines the token representations. Avoid claiming that every deeper layer must always represent more complex concepts; that is not guaranteed as an absolute rule.

The learner correctly answered that the encoder layers progressively transform contextual representations, have independently learned weights, and output one contextual vector per token.

---

# Part 10 — Decoder architecture and causal masking

The original Transformer decoder layer contains three sublayers:

1. Masked / causal multi-head self-attention
2. Encoder-decoder cross-attention
3. FFN

Each sublayer uses residual connection and LayerNorm.

## Causal masking

Causal masking prevents a target position from attending to future target tokens.

When predicting token 4, the decoder can attend to tokens 1, 2, and 3, but not token 5 or later.

The mask is added to the attention scores before softmax. Allowed positions receive no penalty (often represented by 0); blocked positions receive `-∞`. Since `exp(-∞) = 0`, blocked positions get zero attention probability.

`softmax(QK^T / sqrt(d_k) + Mask) V`

```text
Target sequence positions:
       1   2   3   4
1      ✓   -   -   -
2      ✓   ✓   -   -
3      ✓   ✓   ✓   -
4      ✓   ✓   ✓   ✓

✓ = allowed to attend
- = future position blocked
```

## Causal masking vs autoregressive generation

- Causal masking controls what a position can attend to.
- Autoregressive generation describes generating the next token based on previous tokens.

The learner explained correctly that when generating the fourth token, the model can use the previous three tokens but cannot see future tokens.

## Why not generate the whole output in parallel at inference?

During inference, future tokens are unknown. The next token depends on the prompt and previously generated tokens. The model must generate a token, append it, and then use the updated context to predict the next token.

Causal masking prevents leakage during training, but it does not remove the sequential dependency of autoregressive inference.

---

# Part 11 — Training vs inference and teacher forcing

## Training

During training, the complete target sequence is available. With **teacher forcing**, the model receives the actual previous tokens from the training data rather than its own generated predictions at each position.

Example sentence:

`The cat is sitting on the mat.`

Shifted training examples:

| Context | Target next token |
|---|---|
| The | cat |
| The cat | is |
| The cat is | sitting |
| The cat is sitting | on |
| The cat is sitting on | the |
| The cat is sitting on the | mat |

The model can calculate predictions for multiple positions in parallel because the target sequence is known and causal masking prevents future-token leakage.

## Inference

At inference, the model only has the prompt and generated tokens. It predicts one token, appends it, and repeats.

| Aspect | Training | Inference |
|---|---|---|
| Previous tokens | Actual dataset tokens (teacher forcing) | Prompt + generated tokens |
| Token positions | Processed in parallel | Autoregressive generation |
| Causal mask | Yes | Yes |
| Target | Known | Unknown ahead of time |
| Goal | Minimize prediction loss | Generate output |

**Interview takeaway:** Teacher forcing supplies correct previous tokens during training; causal masking prevents future-token leakage and allows parallel prediction across positions.

A check question was posed: *Why is causal masking still needed during training if the model already receives the correct input tokens?* The key answer is that without masking, a position could attend to future target tokens and leak the answer.

---

# Part 12 — Cross-attention

Cross-attention allows the decoder to retrieve information from the encoder output.

Example: English-to-French translation

Source: `The cat is sitting on the mat.`

Target: `Le chat est assis sur le tapis.`

When generating `chat`, the decoder can attend to the source token `cat`; when generating `assis`, it can attend to `sitting`; when generating `tapis`, it can attend to `mat`.

Formula:

`CrossAttention(Q_d, K_e, V_e) = softmax(Q_d K_e^T / sqrt(d_k)) V_e`

- Q comes from the decoder hidden representation.
- K and V come from the encoder output.

**Self-attention:** Q, K, V come from the same sequence.

**Cross-attention:** decoder Q attends to encoder K/V.

## Does standard GPT use cross-attention?

No. Standard decoder-only GPT-style architecture has no separate encoder output. It uses causal self-attention over the prompt and previously generated tokens.

Specialized multimodal or other architectures may add cross-attention, but standard decoder-only GPT language models do not use encoder-decoder cross-attention.

---

# Part 13 — BERT vs GPT vs BART/T5

| Feature | BERT | GPT / Llama | BART / T5 |
|---|---|---|---|
| Architecture | Encoder-only | Decoder-only | Encoder + decoder |
| Attention | Bidirectional | Causal self-attention | Bidirectional encoder; causal decoder + cross-attention |
| Primary purpose | Understanding | Generation | Input-to-output transformation |
| Cross-attention | No | No in standard decoder-only architecture | Yes |
| Example tasks | Classification, NER | Chat, code/text generation | Summarization, translation |

## Summarization question and correction

The learner's initial answer correctly described the summarization process—understand the source document and then generate a summary—but mistakenly said BERT has both encoder and decoder and that BART is primarily for classification.

Correction:

- **BERT is encoder-only.**
- **BART is encoder-decoder.**

## Interview-ready answer

“BART is suitable for document summarization because it uses an encoder-decoder architecture. The encoder processes the complete source document and creates contextual representations. The decoder uses these representations through cross-attention to generate the summary autoregressively. BERT, on the other hand, is encoder-only and is primarily designed for language understanding tasks rather than autoregressive sequence generation.”

A follow-up question was asked but not answered before moving on: *Why does BART use bidirectional self-attention in the encoder but causal self-attention in the decoder?*

---

# Part 14 — GPT next-token training and cross-entropy loss

GPT is trained primarily to predict the next token given previous tokens.

Example:

`The capital of India is` → expected next token: `New`

The model produces scores over the vocabulary. Cross-entropy loss compares the predicted probability distribution with the expected target token.

If the model assigns a high probability to the correct token, loss is relatively low. If it assigns a low probability to the correct token, loss is high.

Training steps:

1. Tokenize the text.
2. Convert token IDs to embeddings and add positional information.
3. Pass the sequence through Transformer decoder layers.
4. Produce logits for vocabulary tokens.
5. Calculate cross-entropy loss against the target tokens.
6. Backpropagate gradients.
7. The optimizer updates weights to reduce loss.

If the expected token is `New` but the model predicts `Mumbai`, the loss penalizes the low probability assigned to `New`. Backpropagation computes gradients and the optimizer updates parameters to improve future predictions across training examples.

**Important:** The model is not merely told to memorize one answer. It adjusts parameters to improve next-token predictions across a large dataset.

## Interview-ready answer

“During training, if GPT predicts the wrong next token, cross-entropy loss measures how much probability it assigned to the actual target. Backpropagation calculates gradients, and the optimizer updates model weights to minimize the loss. Repeating this across large datasets helps the model learn language patterns.”

---

# Part 15 — Final decoder output: Linear layer, Softmax, next-token selection

The learner asked to complete these stages one by one:

```text
            Linear Layer
                 |
                 v
              Softmax
                 |
                 v
         Next Token Prediction
```

## 15.1 Linear layer / LM Head

The decoder's final hidden representation is passed through a Linear Layer, often called the **LM Head**.

It maps the decoder hidden vector to a score for every token in the vocabulary.

Example:

- Hidden dimension = 768
- Vocabulary size = 50,000

```text
768-dimensional hidden vector
              |
              v
       Linear / LM Head
              |
              v
       50,000 vocabulary scores
```

These raw scores are called **logits**. They are not probabilities.

Illustrative logits:

| Token | Logit |
|---|---:|
| New | 5.2 |
| Delhi | 3.8 |
| Mumbai | 2.1 |
| London | 1.5 |

**Interview takeaway:** The Linear Layer projects the decoder's hidden representation into vocabulary-sized logits, assigning a score to each possible next token.

## 15.2 Softmax

Softmax converts logits into a probability distribution over the vocabulary.

Formula:

`P_i = exp(z_i) / Σ_j exp(z_j)`

Where:

- `z_i` is the logit for a token.
- `exp(z_i)` is the exponentiated logit.
- The denominator sums exponentiated logits across the vocabulary.

Illustrative conversion:

| Token | Logit | Example probability |
|---|---:|---:|
| New | 5.2 | 68% |
| Delhi | 3.8 | 17% |
| Mumbai | 2.1 | 8% |
| London | 1.5 | 5% |

The displayed probabilities are illustrative and rounded; a real softmax distribution includes all vocabulary tokens and sums to 100%.

**Interview takeaway:** Softmax converts vocabulary logits into a probability distribution over possible next tokens.

## 15.3 Next-token prediction / selection

After softmax, the model has probabilities for all vocabulary tokens. A decoding strategy selects the next token.

Example:

| Token | Probability |
|---|---:|
| New | 70% |
| Mumbai | 15% |
| Delhi | 10% |
| London | 5% |

Two basic approaches:

- **Greedy decoding:** choose the highest-probability token (`New` in this example).
- **Sampling:** randomly select according to the probability distribution. A lower-probability token may be selected, but a higher-probability token is more likely.

The selected token is appended to the input. The model runs again to predict the next token, continuing until an end-of-sequence token or generation limit is reached.

## Complete decoder output flow

```text
Decoder hidden representation
          |
          v
      Linear / LM Head
          |
          v
        Logits
          |
          v
       Softmax
          |
          v
Probability distribution
          |
          v
   Decoding strategy
          |
          v
     Next token
          |
          v
  Append token to context
          |
          v
      Repeat generation
```

**Interview takeaway:** A Transformer does not directly generate a complete sentence in one step. It produces vocabulary logits, converts them into probabilities, selects a token, appends it, and repeats autoregressively.

---

# Part 16 — Topics pending for a later session

The learner paused due to mental fatigue and planned to return to these topics when refreshed.

1. **Decoding strategies:** Greedy, Beam Search, Temperature, Top-K, Top-P.
2. **KV Cache:** how inference is optimized.
3. **Positional encoding methods:** Sinusoidal, Learned, RoPE.
4. **Pre-LN vs Post-LN:** differences between original and modern Transformers.
5. **BERT vs GPT training objectives:** Masked Language Modeling (MLM) vs Causal Language Modeling (CLM).
6. **Transformer limitations:** context length and attention complexity.

The next suggested topic after the final decoder stages was decoding strategies, but the learner may choose another topic or take a break.

---

# Interview quick-revision points

- BERT is encoder-only; BART is encoder-decoder.
- Initial token embeddings are static lookups; contextual representations emerge through Transformer layers.
- Positional information represents sequence position; self-attention models token relationships.
- Q and K determine attention compatibility; V supplies content to aggregate.
- Scaling controls attention score magnitude; softmax normalizes scores.
- Attention exchanges information across tokens; FFN transforms each token independently.
- Residual connections add the sublayer input to its output.
- Original Transformer uses Post-LN; many modern models use Pre-LN.
- Encoder output contains contextual representations for each input token.
- Causal masking prevents future-token leakage; it does not itself make inference sequential.
- GPT training can process token positions in parallel with teacher forcing and causal masking; inference is autoregressive.
- Standard decoder-only GPT does not use encoder-decoder cross-attention.
- Linear / LM Head produces logits; Softmax produces probabilities; decoding selects a token.
- The selected token is appended to context and generation repeats.
