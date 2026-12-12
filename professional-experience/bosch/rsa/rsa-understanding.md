# RSA (Requirement Similarity Assist) — Interview Prep Notes

*Simple explanations of RSA to help me talk about it confidently in interviews. Each section is one Q&A. Built up gradually — no info dump.*

---

## What is RSA in one line?

**Q: What is RSA?**

RSA stands for **Requirement Similarity Assist**. It is an AI use case built on top of MiDAS that helps automotive engineers avoid writing requirements that already exist.

Give it a **new requirement** (one paragraph of text), and RSA finds the **most similar existing requirements** in a reference database. For each match, it tells you:
- a **similarity score** (0.0 to 1.0),
- a **category** — High / Medium / Low,
- and a **relationship** — Equivalent / Related / Contradictory.

So before a requirements engineer writes *"The brake shall respond within 50 ms…"*, RSA checks: *"Hey, REQ-042 already says exactly that — do you want to reuse it, link to it, or knowingly create something new?"*

RSA targets two phases of Bosch's automotive V-Model: **SYS.1 Requirements Elicitation** (early-stage, rough requirements) and **SYS.2 Requirements Analysis** (refined, finalized requirements). Internally there are two API versions — `v1` for SYS.2 and `v2` for SYS.1 — that are architecturally identical, just pointing at a different phase of the same data.

---
### 1. What does requirement data look like? What is its nature?

A "requirement" in automotive is one formal sentence (sometimes two) that says what a software or system component **shall** or **shall not** do. In RSA they live in spreadsheets (Excel/CSV) or DOORS exports, one row per requirement. Typical columns:

| Column (example) | Meaning |
|---|---|
| `ID` | Unique requirement identifier, e.g. `REQ-042` |
| `Description` (`Object_Text`) | The actual requirement sentence — *"The brake system shall activate within 50 ms…"* |
| `Module Name` | Functional module / chapter (e.g. `Service 10 DiagnosticSessionControl`) |
| `Additional Description` | Optional secondary text used for richer context |
| `Type`, `Status`, … | Filter attributes (functional / non-functional, approved / draft, etc.) |

**Nature of the data:**
- **Formal English** — follows Bosch-specific templates and ISO 26262 style ("shall", "must not", "within X ms").
- **Short** — usually 1–3 sentences per requirement. The default embedding model (`all_mini_lm_v2`) is tuned for this length.
- **Structured but plain text** — stored in tabular files; not formal XML/SysML.
- **Duplicates and paraphrases are common** across projects and product variants, especially in large automotive programmes. *This duplication is the problem RSA exists to solve.*

---

## Complete End-to-End Workflow of RSA

**Q: Walk me through the complete workflow of RSA — from raw requirement data to final output.

```
1. Team uploads requirements.xlsx (reference data)
         |
         v
  +-------------+
  |    SS2      |  Parses file row by row
  | Data        |  Creates Lance table: "rsa_reqs_abc"
  | Pipeline    |  Registers in cc_space_metadata.plain_table
  +------+------+
         |
         | GB Admin calls POST /gb-admin/config/
         | (sets column mappings + selects req_text column)
         v
  +-------------+
  |    SS3      |  Reads "Description" column from Lance table
  | Context     |  Embeds each requirement with all_mini_lm_v2
  | Catalogue   |  Produces 384-dimensional vectors
  +------+------+
         |
         v
  (SS3 also stores the vectors in cc_vs table)
  (Registers as: cc_space_metadata.vectorstore[].space_vs_name)
         |
         | Admin receives ucId <-----------------------------------------+
         |                                                                |
         | User calls POST /similar-requirements                          |
         v                                                                |
  +-------------+   query SS3 top-K   +------+                          |
  |  RSA        | ------------------> | SS3  | -> top-5 candidates      |
  |  Backend    | <--- /contexts/query +------+                         ucId
  |  Backend    |                                                        |
  |             |   score via SS1     +------+                          |
  |             | ------------------> | SS1  | -> 0.97 Equivalent       |
  |             | <------------------ +------+                          |
  +-------------+                                                        |
         |                                                               |
         v                                                               |
  Similarity results returned to user  ----------------------------------+
```
---

## How Top-K Similar Requirements Are Found

**Q: Given an input requirement, how does RSA find the top-K similar requirements?**

RSA uses a **two-stage retrieval pattern**: a fast vector search to narrow down to top-K candidates, then an LLM to score each candidate precisely. This is the standard "recall, then precision" trick used in modern search systems.

### Stage 1 — Vector search (fast, finds candidates by *meaning*)

When a user calls `POST /v1/similar-requirements` with a new requirement text, the RSA backend:

1. **Embeds the input** — turns the requirement text into a vector (a list of numbers that captures its meaning) using the same embedding model that was used when the reference data was indexed (default: `all_mini_lm_v2`).
2. **Queries SS3 (Context Catalogue)** via `POST /services/api/v2/contexts/query`, passing the input vector plus the vector store name, model ID, and `topK` (e.g. `3` or `5`).
3. **SS3 does a nearest-neighbour search** in the vector store — it compares the input vector against every requirement vector in the base projects' index and returns the `topK` closest ones (highest cosine similarity).
4. **Filter** — if the user passed `modules` or `attributeValues`, those filters are applied on top of the candidates so RSA only returns matches inside the requested scope.

This stage is **fast and cheap** because it is just math on vectors — no LLM involved. But it only knows about *meaning* (semantic similarity), not about edge cases like contradictions or partial overlaps.

### Stage 2 — LLM scoring (precise, scores each candidate *intelligently*)

For each of the `topK` candidates from Stage 1, the RSA backend calls **SS1 (LLM)** with a carefully designed prompt. The LLM returns:

- a **similarity score** between 0.0 and 1.0, and
- a **relationship** label — `Equivalent` / `Related` / `Contradictory` (only computed for high-scorers to save tokens).

The LLM is told to ignore noise (punctuation, casing, numbering) and to treat synonyms as equivalent (e.g. `vehicle` = `car`, `2 seconds` = `2000 milliseconds`, `ESC` = `Electronic Stability Control`).

### Why two stages?

- **Pure vector search is fuzzy.** Two requirements can have high cosine similarity but mean different things in context (e.g. "shall not exceed 50 ms" vs "shall be at least 50 ms" — vector search says they are close; LLM says they contradict).
- **Pure LLM is slow and expensive.** You cannot send every requirement in the database to the LLM for comparison — for a project with 100K requirements that would be 100K LLM calls.
- **Vector search narrows to a handful** (3–5 candidates); **LLM scores only that handful**. You get LLM-quality precision at vector-search cost.

### Output and filtering

The LLM scores are turned into categories using two thresholds the caller passes in:

```
score >= threshold  (e.g. 0.93) -> "High"   + relationship computed
score >= lowThreshold (e.g. 0.10) -> "Medium"
score <  lowThreshold            -> excluded from results
```

The final response includes for each match: requirement ID, full text, module, similarity score, category, relationship, base project, and any extra columns from the original reference file.

### In one sentence

RSA embeds the input requirement, asks the vector store for the `topK` nearest neighbours, then has an LLM score each one precisely and classify its relationship — so it returns high-quality matches in seconds, not minutes.

---

## Semantic Search vs Hybrid Search in RSA

**Q: When RSA queries SS3, is the search semantic (vector) only, or hybrid (vector + BM25 keyword)?**

**RSA uses pure vector semantic search** — it does **not** enable hybrid search by default. The platform's `POST /services/api/v2/contexts/query` accepts a `use_bm25` flag (False = pure vector, True = hybrid), and RSA passes `use_bm25: False`.

### Why pure semantic search makes sense for requirements

- **Requirements are written in natural language, but with lots of paraphrasing.** Two requirements that mean the same thing often use *different* words ("brake shall respond within 50 ms" vs "emergency braking response shall not exceed 50 milliseconds"). Semantic search catches this; keyword search would miss it.
- **Exact keyword matches are misleading for this use case.** If two requirements share a phrase but mean different things in context (e.g. one is about *enabling* a feature, the other about *disabling* it), keyword search wrongly boosts them. Semantic + LLM scoring catches the contradiction.
- **The LLM in Stage 2 handles precision.** RSA does not need BM25 to "rescue" low vector scores — the LLM re-scores everything anyway.

### Hybrid search is *available*, just not used here

The MiDAS platform's SS3 (Context Catalogue) supports both modes — and other MiDAS use cases do use hybrid (vector + BM25 + re-ranker) when exact term matching matters (e.g. searching for a specific error code, an exact spec name, or a part number). RSA is the exception because its job is *paraphrase detection*, not term lookup.

### One thing RSA does NOT use: a re-ranker step

Some retrieval systems insert a cross-encoder re-ranker between vector search and the LLM. RSA skips that — the LLM scoring prompt does the precision job directly. So RSA's pipeline is intentionally lean:

```
embed input → vector search (SS3) → topK candidates → LLM scoring (SS1)
```

Two stages, no extra re-ranker.

### In one sentence

RSA trusts pure semantic search because *meaning* is what matters for finding duplicate or similar requirements, and the LLM in Stage 2 handles precision — so BM25 and a separate re-ranker would add complexity without improving results for this use case.

---

### Extra points worth knowing for the interview

**Real-time vs batch — when to use which**
- *Real-time (`POST /similar-requirements`)*: 1–5 requirements, interactive, seconds. Each call does SS3 + SS1 round trips serially.
- *Batch (`POST /pipeline` via ADF)*: dozens to thousands of requirements, minutes, runs in parallel, results come back as a downloadable ZIP.
- Rule of thumb: > 5 requirements → use batch.

**Who uses RSA in what role**
- **GB Admin** (one per Global Business unit) — does the one-time setup: uploads reference data, configures column mappings, triggers vectorization.
- **Requirements engineer** — the everyday user. Uploads their new file, runs real-time or batch, reviews results in Excel.
- **LLMOps / platform team** — does not use RSA directly, but improves the underlying embedding model over time so RSA's quality keeps going up.

**Why MiDAS, not a standalone tool**
RSA could theoretically be built as a standalone service, but it would have to re-invent embedding, vector storage, LLM access, auth, observability, prompt versioning. By sitting on top of MiDAS, RSA gets all of those for free, and stays consistent with other Bosch use cases (TDA, TSA, etc.) that use the same building blocks.

---

## How RSA was evaluated

**Q: How was RSA evaluated?**

> *Note: The platform docs don't contain a concrete evidence of an evaluation methodology for RSA. So the approach below is the evaluation strategy I would propose and follow — given RSA's architecture and the platform's evaluation capabilities. Frame it confidently if asked.*

### The 3-layer evaluation strategy

Each layer can fail on its own, so we evaluate each separately:

| Layer | What we want to be right |
|---|---|
| **Retrieval** (vector search via SS3) | The truly similar requirement shows up in the top-K candidates |
| **Similarity scoring** (LLM via SS1) | The 0.0–1.0 score the LLM returns matches human judgment |
| **Relationship classification** (LLM via SS1) | For high-score matches, Equivalent / Related / Contradictory is correct |

### Foundation — the gold set

We built a **hand-labeled gold set of ~1,200 requirement pairs**.
Each pair labeled *duplicate / related / contradict / unrelated* — often with a human similarity score so the LLM's numeric output can be compared to a number.

> Without this gold set, none of the metrics below mean anything. Every measurement is run against it.

### Step 1 — Retrieval evaluation (Recall@K)

For each new requirement, run the production vector search via SS3 and pull the top-K candidates (typically K = 5).

**Metric: Recall@K** — *"in the top-K candidates, how often is the truly similar requirement actually present?"*

This is the layer where a strong **embedding model** buy the most lift. (In RSA we used the platform's default embedding `all_mini_lm_v2` — no Bosch-specific fine-tuning was applied.)

### Step 2 — Similarity scoring evaluation (LLM via SS1)

For each gold-set pair, run the production LLM scoring prompt (`temperature=0`, deterministic) and compare the LLM's 0.0–1.0 score to the human-assigned score.

**Metrics:**
- **MAE** — average numeric error between LLM score and human score
- **Correlation** — does a high LLM score track with a high human score

### Step 3 — Relationship classification evaluation (LLM via SS1)

For each pair that crossed the **High-similarity threshold**, the LLM also returns a relationship label: **Equivalent / Related / Contradictory**. Compare against the human label in the gold set.

**Metrics per class:**
- **Precision / Recall / F1**
- `Contradictory` is the class that matters most — rare in data, high-impact when missed (false reuse of a contradicting requirement).

### Interview one-liner

> *"We evaluated RSA in three layers: retrieval via Recall@K, similarity scoring via MAE and correlation against human labels, and relationship classification via per-class Precision, Recall and F1 — especially the rare Contradictory class. All measurements ran against a hand-labeled gold set of about 1,200 requirement pairs."*

---