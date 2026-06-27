# Provenance Guard - Planning Document

## Architecture Narrative

When a creator submits content, the request hits POST /submit with a text field and a creator_id. From there the text goes through two separate detection signals running independently: first an LLM classifier using Groq that looks at the writing holistically, and second a stylometric analyzer that just runs math on the text structure. Both signals spit out a number between 0 and 1 where 1 means "very likely AI." Those two numbers get combined into a single confidence score, which then maps to one of three label texts that would actually be shown to a reader. The full result (content ID, attribution, confidence, and label text) goes back in the response, and every step gets logged to a SQLite audit table.

For appeals, the creator sends a POST /appeal with their content_id and an explanation. The system finds the original submission, flips its status to "under_review," logs the appeal with the reasoning attached, and sends back a confirmation. No automatic re-classification happens at that point.

## Architecture

```
POST /submit
     |
     v
+------------------+
|  Input Validator |  (text, creator_id required)
+--------+---------+
         |
         v
+-------------------------------------+
|         Detection Pipeline          |
|                                     |
|  +------------------+               |
|  | Signal 1: LLM    |  -> llm_score |
|  | (Groq / llama)   |               |
|  +------------------+               |
|                                     |
|  +------------------+               |
|  | Signal 2:        |  -> sty_score |
|  | Stylometrics     |               |
|  +------------------+               |
+--------+----------------------------+
         |  llm_score, sty_score
         v
+---------------------+
|  Confidence Scorer  |  -> combined score (0-1)
+--------+------------+
         |  confidence
         v
+---------------------+
|  Label Generator    |  -> label text (one of 3 variants)
+--------+------------+
         |  all data
         v
+---------------------+
|    Audit Logger     |  -> SQLite entry
+--------+------------+
         |
         v
    JSON Response
  {content_id, attribution, confidence, label, signals}


POST /appeal
     |
     v
+---------------------+
|  Lookup content_id  |
+--------+------------+
         |
         v
+---------------------+
|  Update status to   |  "under_review"
|  "under_review" and |
|  append appeal log  |
+--------+------------+
         |
         v
    JSON Response
  {status: "received", content_id}
```

## Detection Signals

### Signal 1: LLM-Based Classification (Groq)

**What it measures:** The LLM looks at the writing as a whole and tries to figure out if it reads like a human or an AI wrote it. It picks up on things like vocabulary choices, sentence rhythm, whether the tone stays weirdly consistent throughout, and whether the writer uses phrases like "It is important to note" or "Furthermore" that are really common in AI output.

**Output:** Float between 0.0 and 1.0 (1.0 = very likely AI-generated)

**Why human and AI writing differ here:** AI text tends to be balanced and smooth in a way that can actually feel a bit off. It rarely hedges awkwardly or uses informal language naturally. Human writing has more personality and inconsistency, more lived-in feeling to it.

**Blind spots:** Really polished human writing like academic papers or legal briefs can look AI-generated to this signal. Also, AI text that was specifically prompted to sound casual might score low. The model is just guessing based on patterns, so it can be wrong.

### Signal 2: Stylometric Heuristics

**What it measures:** Three statistical properties of the text that I can compute in pure Python without calling any API.

- Sentence length variance: AI writing tends to have sentences that are all similar lengths. Human writing jumps around more.
- Type-token ratio (TTR): This is basically vocabulary diversity. If you divide unique words by total words, AI tends to repeat itself more and score lower.
- Informal punctuation density: Things like exclamation marks and ellipses. AI uses less of that kind of punctuation.

**Output:** Float between 0.0 and 1.0 (1.0 = very likely AI-generated)

**Why human and AI writing differ here:** These are structural properties of the text, completely separate from what the text is actually about. They measure writing mechanics, not meaning. That is what makes this signal genuinely different from the LLM one.

**Blind spots:** Very short texts (under 50 words) give unreliable results because you can not compute meaningful variance on 2 or 3 sentences. Non-native English writers might score higher on the AI side because they tend to use more standard sentence structures.

### Combining Signals

```
confidence = 0.60 * llm_score + 0.40 * sty_score
```

I gave the LLM signal more weight because it is reading the text semantically and the stylometric signal is just doing math on the surface structure. The 40% for stylometrics is still meaningful enough to shift uncertain cases in one direction or another, but it is not overriding the LLM reading.

## Uncertainty Representation

| Score Range | Attribution | What it means |
|---|---|---|
| 0.00 to 0.35 | `likely_human` | Strong enough to call it human |
| 0.36 to 0.64 | `uncertain` | Not confident enough to say either way |
| 0.65 to 1.00 | `likely_ai` | Strong enough to call it AI |

A score of 0.6 means the system leans AI but not enough to say so confidently, so the label says "uncertain." A score of 0.95 is a clear AI signal and the label reflects that.

The thresholds are intentionally asymmetric. The human boundary is 0.35 and the AI boundary is 0.65. That gap in the middle is the uncertain zone. I set it up this way because falsely labeling a human creator's work as AI-generated is a bigger problem than missing some AI-generated content. The system needs more evidence to accuse someone than to clear them.

## Transparency Label Variants

I wrote these out before building anything so I could actually think through what they needed to say.

**High-confidence AI (score >= 0.65):**
```
WARNING: Likely AI-Generated
Our analysis found strong signals that this content was produced with AI assistance.
Confidence: [X]% - If this is your original work, you can submit an appeal.
```

**Uncertain (score 0.36 to 0.64):**
```
NOTICE: Origin Uncertain
We could not determine with confidence whether this content is human- or AI-written.
Confidence: [X]% - This label has no impact on your account. You may appeal if you believe it is inaccurate.
```

**High-confidence Human (score <= 0.35):**
```
VERIFIED: Likely Human-Written
Our analysis found strong signals that this content was written by a person.
Confidence: [X]% - Labels are periodically reviewed for accuracy.
```

## Appeals Workflow

**Who can appeal:** Any creator identified by their creator_id, for any content_id tied to their account.

**What they provide:** Their content_id and a written explanation (creator_reasoning, up to 2000 characters).

**What the system does:** It sets the submission status to "under_review" in the database and appends an appeal event to the audit log that includes the timestamp, content_id, creator_id, and their reasoning.

**What a human reviewer sees:** They can hit GET /log?status=under_review and get back all the pending appeals with the original classification info and the creator's explanation right there in the same record.

**Automated re-classification:** Not implemented. A human reviews it and makes the call.

## Anticipated Edge Cases

1. **Repetitive poetry:** A poem that uses anaphora, like lines that all start the same way, will have very low sentence length variance and low vocabulary diversity. Those are both flags for AI in the stylometric signal, but they are actually deliberate artistic choices. The system will probably mislabel this as uncertain or AI even when it is clearly human work.

2. **Non-native English writers:** Someone who learned formal written English as a second language might write with lower stylistic variance and more standard connective phrases. The stylometric signal will interpret that as AI-like. The LLM signal might push back if the content is personal and specific, but it is a real weak spot in the system.

3. **Very short texts (under 30 words):** You cannot compute meaningful variance on two sentences. The system still returns a result but flags it with short_text_warning in the response. Those confidence scores should not be trusted.

## AI Tool Plan

### M3 - Submission endpoint and Signal 1
- **What I gave the AI:** The detection signals section for Signal 1 and the architecture diagram
- **What I asked for:** The Flask app skeleton with a POST /submit route stub and a classify_with_llm() function that calls Groq and returns a float
- **How I verified it:** Called classify_with_llm() directly on 3 test inputs to confirm it returned a float between 0 and 1, not a string

### M4 - Signal 2 and confidence scoring
- **What I gave the AI:** The detection signals section for Signal 2, the uncertainty representation section, and the diagram
- **What I asked for:** A compute_stylometric_score() function and the combine_signals() scoring logic using 60/40 weighting
- **How I verified it:** Ran both signals on clearly AI text and clearly human text and confirmed the combined scores differed by at least 0.3

### M5 - Production layer
- **What I gave the AI:** The label variants section, the appeals workflow section, and the diagram
- **What I asked for:** A generate_label() function that maps scores to label text and a POST /appeal endpoint
- **How I verified it:** Manually passed scores of 0.2, 0.5, and 0.8 through generate_label() to confirm all three label variants came back correctly, then submitted an appeal and checked GET /log showed the under_review status

## Stretch Features

None planned for this submission.